---
date: 2026-11-16
layout: post
title: "Every Joplin MCP Server Had the Same Problem, So I Wrote One in Rust"
---

You open three terminal panes to run three concurrent agent sessions. Each session boots its configured MCP servers over `stdio`. Two seconds later, two of them are wedged waiting on the `uv` cache lock while the third spends a second and a half warming up a Python interpreter just to read a note from localhost.

If you run a single agent at a time, `uvx` is lovely. The moment you run parallel sessions across Claude Code, Codex, and Antigravity (`agy`), every new session spawns its own `uvx` wrapper, contends on the same shared cache, and pays the Python startup tax before a single JSON-RPC byte crosses the wire.

Previously, whenever I hit this with `uvx` or `npx` servers, I worked around it by running a shared `launchd` or `systemd` HTTP MCP server on port `8766` so multiple sessions could talk to one long-lived process. It stopped the lock contention, at the cost of yet another daemon to keep alive, another port to manage, and config divergence between machines.

The cleaner fix was to stop wrapping a localhost HTTP API in a Python runtime at all. So I wrote [joplin-mcp](https://github.com/nihilok/joplin-mcp): a standalone, zero-runtime-dependency Rust MCP server for Joplin's local Web Clipper / Data API.

## The `uvx` cache stampede

`uv` and `uvx` are great tools for Python packaging, and nobody misses managing `virtualenv` paths by hand.

But `stdio` MCP servers have an awkward lifecycle: the client spawns a fresh server process for every single session. That works fine when the binary starts in two milliseconds and touches nothing on disk. When the "command" is actually a package runner resolving environments and locking a shared cache directory, parallel agent workflows hit a wall:

1. **Cache lock contention:** Three panes spawning `uvx` simultaneously race on the `uv` cache lock. Two sit blocked waiting for the first to finish checking metadata.
2. **Cold-start overhead:** Every new session pays Python interpreter startup and import time before answering `initialize`.
3. **Daemon drift:** Moving to a shared `launchd` or `systemd` HTTP server on port `8766` solves the lock, but now you have a stateful background service instead of simple `stdio` plumbing.

I already had the single-binary pattern working nicely with my own [Run](https://github.com/nihilok/run) MCP server (`run --serve-mcp`): drop one compiled Rust binary in `~/.local/bin`, point the MCP config at it, and forget it exists. With `joplin-mcp`, I used the same approach and made `stdio` MCP the whole binary.

The MCP config collapses to four lines with zero arguments:

```json
{
  "mcpServers": {
    "joplin-mcp": {
      "command": "joplin-mcp"
    }
  }
}
```

## Five minutes, not "vibe-coded": why Rust + strict hooks worked

From the first prompt to publishing `v0.1.0` on `crates.io`, the project took roughly five minutes.

Mention a five-minute agentic build online and someone will immediately call it "vibe-coded" slop. In a loosely typed language, that criticism is often fair: an agent can sprint through a Python or Node prototype that passes one happy-path check while hiding silent `None`s, swallowed exceptions, and tangled functions.

With Rust and a strict verification harness from commit zero, the compiler does most of the babysitting:

- **Explicit error handling:** `Cargo.toml` enables `clippy::pedantic` and denies both `unwrap_used` and `expect_used`. Every HTTP call, JSON parse, and `stdio` read has to propagate `Result` properly or it doesn't compile.
- **No argument sprawl:** `clippy::pedantic` flags sprawling parameter lists (`too_many_arguments`) immediately, which pushed the tool handlers towards clean option structs rather than 10-argument functions.
- **Pre-commit gates:** A git pre-commit hook runs `cargo fmt --all -- --check`, `cargo clippy --all-targets -- -D warnings`, and `cargo test` before any commit can land, so debt gets caught at the boundary instead of piling up for a cleanup pass later.

## Zero-config profile auto-discovery

A local CLI tool shouldn't force you to copy-paste API tokens into every machine's `~/.claude.json` or agent config just to talk to localhost.

When `JOPLIN_TOKEN` (and `JOPLIN_API_TOKEN`) is unset, `joplin-mcp` automatically probes your local Joplin profiles in priority order:

1. **Joplin Desktop first** (default port `41184`): preferred when open because Desktop syncs faster through the Web Clipper service.
2. **`joplin-cli` second** (`~/.config/joplin/settings.json`, e.g. port `41185` running under a `systemd` user service): automatic fallback when Desktop is closed.

The client probes `/folders?limit=1` with a two-second timeout, finds the active listener, and caches the resolved endpoint in memory. If a request fails because you closed Joplin Desktop and fell back to `joplin-cli` (or vice versa), `joplin-mcp` invalidates its cached endpoint and re-probes on the next call, so you don't have to restart your agent session just because you closed a window.

### Keeping tokens out of plaintext configs

If you do pass an explicit token (for instance, talking to a specific port or remote tunnel), you still don't have to leave secrets sitting in plaintext JSON files. Passing `--token-cmd` (or `JOPLIN_TOKEN_CMD`) runs a shell command and reads the token from `stdout`:

```json
{
  "mcpServers": {
    "joplin-mcp": {
      "command": "joplin-mcp",
      "env": {
        "JOPLIN_TOKEN_CMD": "security find-generic-password -a joplin -s joplin-web-clipper -w"
      }
    }
  }
}
```

## Safety by default, lean by design

Giving an agent access to your personal notes is only comfortable if the blast radius is bounded.

Out of the box, `joplin-mcp` exposes **22 tools** covering `ping`, notebooks (`list_notebooks`, `create_notebook`, `update_notebook`), notes (`get_note`, `get_note_resources`, `get_links`, `create_note`, `update_note`, `edit_note`, `find_notes`, `find_in_note`, `find_notes_with_tag`, `find_notes_in_notebook`, `get_all_notes`), tags (`list_tags`, `create_tag`, `update_tag`, `get_tags_by_note`, `tag_note`, `untag_note`), and `restore_from_trash`.

Deletes are deliberately left off that list: `delete_note`, `delete_notebook`, and `delete_tag` are omitted from `tools/list` and rejected on `tools/call` unless you explicitly opt in with `--allow-delete` or `JOPLIN_ALLOW_DELETE=true`. An agent can organise, edit, and restore from trash without ever having permission to wipe a notebook on a bad prompt.

Under the hood, the binary uses five crates (`clap`, `regex`, `serde`, `serde_json`, and `ureq`), with no async runtime or Tokio thread pools, and speaks `stdio` JSON-RPC 2.0 (`protocolVersion` `2024-11-05`).

## Before and after

```text
Before (uvx + workaround):
  Session 1: uvx joplin-mcp-server   -> acquires uv cache lock, boots Python (~1.2s)
  Session 2: uvx joplin-mcp-server   -> blocks on uv cache lock
  macOS fix: launchd HTTP daemon     -> extra plist, port 8766, separate config

After (joplin-mcp in Rust):
  Session 1: joplin-mcp              -> instant binary start, auto-discovers 41184/41185
  Session 2: joplin-mcp              -> instant binary start, zero shared locks
  Session 3: joplin-mcp              -> instant binary start, zero daemons to babysit
```

It's running across my Linux and macOS machines now (`~/.local/bin/joplin-mcp`), and I've removed the `launchd` HTTP wrapper I used to keep alive on port `8766`.

Available on [crates.io](https://crates.io/crates/joplin-mcp) (`v0.1.0`) and [GitHub](https://github.com/nihilok/joplin-mcp):

```sh
cargo install joplin-mcp
```
