---
date: 2026-12-23
layout: post
title: "Why I Ditched Hermes Agent for Boring Plumbing"
---

I installed Hermes Agent, ran through setup, stared at the config, opened `~/.hermes/.env`, and stopped.

Install friction. Clunky UI and config. Sluggish responses. Memory files piling up in a hidden home directory. And right at the start, a familiar request: paste your API keys into a single `.env` file so one always-on gateway process can talk to Telegram, your model provider, and everything else.

Halfway through wiring up the bot token, I realised I already had the thing I was trying to build. It was quieter, cheaper, synced across two machines, and didn't ask for a single extra API key.

## The problem with an all-in-one daemon

It's tempting to treat every AI workflow as a platform problem. You want an assistant that remembers your setup, works from your phone, and survives between sessions, so you install a sprawling framework to own all of it at once: messaging gateway, memory store, scheduling loop, tool execution, and a pile of raw API tokens inside one long-running process.

It looks neat in a demo, but in daily use it creates three immediate headaches:

1. **Another secret pile to protect.** Just like I wrote in [Your Keyring Is on the Other Monitor](/your-keyring-is-on-the-other-monitor), jamming every token you own into one plaintext `.env` file makes the blast radius bigger than it needs to be.
2. **Paying twice for models.** You already pay for a flat-rate subscription (Antigravity, Claude Code, Codex), yet the gateway wants raw pay-per-token API keys before it will even say hello.
3. **Trapped state.** Your agent's memory lives inside local files and a SQLite database on one machine. Spin up a second laptop and you're suddenly figuring out how to sync an opaque state directory instead of running `git pull`.

## What Hermes Agent actually gets right

Credit where it's due: [Hermes Agent](https://github.com/NousResearch/hermes-agent) earned its popularity by tackling agent amnesia with real engineering rather than vibes:

- **Three-tier memory:** capped `USER.md` and `MEMORY.md` files (around 2,200 characters, failing strictly on overflow instead of silently evicting old facts) plus local SQLite FTS5 search over past session transcripts.
- **Autonomous skill creation:** after completing a multi-step task, it extracts what worked and writes a reusable Markdown skill straight into `~/.hermes/skills/`.
- **Single-process gateway and cron:** Telegram, Discord, Slack, WhatsApp, Signal, and scheduled jobs all live in one daemon.
- **Flexible sandboxes:** local execution, Docker, SSH, Modal, Daytona, and Vercel backends out of the box.

If you want one self-contained box that learns passively without you thinking about it, and you're already living on API keys, Hermes makes a lot of sense.

For how I actually work, the trade-offs ran the wrong way. I didn't want a clever daemon deciding what counted as durable knowledge behind my back. I wanted my existing tools wired together cleanly.

## What I run instead: boring plumbing

Everything I wanted from Hermes Agent already existed as small, composable pieces I understood end to end.

### Memory lives in Git (`context/` + `conf/`)

Instead of local SQLite files and auto-mutating memory caps, state lives in two plain Git repositories:

```text
~/conf/                  # dotfiles, shell, editor, Herdr, skills, AGENTS.md
~/sandbox/context/       # shared operational docs, runbooks, investigations
├── INDEX.md             # single entry point (scope, tags, one-line summary)
├── AGENTS.md            # rules for reading, updating, indexing, and pushing
├── infra/               # server architecture & maintenance notes
├── hosts/               # per-machine quirks and runbooks
└── reports/             # deep dives and ongoing project context
```

Clone those two repos on a fresh machine (Linux or macOS) and you get the exact same environment, skills, and institutional memory in under a minute. Every change is a readable diff. If an agent gets something wrong, `git revert` fixes it immediately.

### "Self-learning" is just an `AGENTS.md` rule

Passive learning is the one genuinely neat trick Hermes ships by default. You trade that automation for something simpler and cleaner: explicit instructions telling your agent *when* to write things down.

```markdown
## Shared Context (`./context`)

- Start with `context/INDEX.md` to locate relevant docs by scope or tags.
- When you solve a non-trivial setup, uncover a host quirk, or confirm a
  durable workflow, write a concise Markdown note in `./context/`, update
  `INDEX.md`, and commit the change.
```

That takes five lines, not a closed-loop memory engine. It's slightly more hands-on (you occasionally nudge it, or review what it commits), and the upside is huge: zero bloated noise, and no hallucinated "facts" silently stuck in a 2,200-character buffer. Signal stays high.

### Remote reach via Tailscale, Herdr, Ovis, and Telegram

You don't need a monolithic multi-platform gateway to talk to your agent from anywhere:

- **At the desk:** Antigravity running straight against the workspace.
- **Away from the desk (laptop):** SSH into **Herdr** over **Tailscale**.
- **On my phone:** **Ovis** over Tailscale when I want full terminal access, or a small Telegram bot hooked directly to Antigravity across two machines when I just want a quick back-and-forth from the sofa.

Every piece does one job. If Telegram goes down or I reboot one machine, the other machine and SSH sessions keep humming along untouched.

### Subscription usage out of the box

This is the underrated win. Connecting Telegram directly to Antigravity means I get my existing subscription usage cleanly out of the box: no juggling OpenRouter balances, no minting separate provider API keys, and no surprise bills from a chatty loop at 3am.

## How the two setups compare

| | Hermes Agent | Git + Boring Plumbing |
| :--- | :--- | :--- |
| **Memory format** | Capped `MEMORY.md`/`USER.md` + SQLite FTS5 | Plain Markdown in Git (`context/` + `INDEX.md`) |
| **Two-machine sync** | Local state (DIY sync) | `git pull` |
| **Secrets surface** | Consolidated in `~/.hermes/.env` | Minimal, per-tool (`0600` or GPG) |
| **Model billing** | API keys required | Flat-rate subscription out of the box |
| **Remote / mobile** | Built-in multi-app gateway | Telegram bot + Herdr/SSH + Ovis over Tailscale |
| **Learning loop** | Automatic (hands-off) | Intentional (`AGENTS.md` + curated commits) |
| **Rollback on bad memory** | Manual file/DB edits | `git revert` |
| **Failure blast radius** | One gateway process holds everything | Isolated tools; nothing takes the rest down |

The honest trade-off is right there in the "Learning loop" row: Hermes captures things automatically without asking, while my setup asks for a bit of intention. In return, I keep full visibility over what the agent remembers, full control over my credentials, two machines in exact sync, and zero API-key tax.

## Where it stands

Both laptops run off the same `conf/` and `context/` repos now, with Antigravity, Herdr, Ovis, and the Telegram bot wired up over Tailscale. I still occasionally have to remind an agent to update `INDEX.md` after a long debugging session, which is fine; I'd rather nudge it once than audit an opaque SQLite store.

If you want to try the same pattern without installing another framework:

```bash
git clone <your-conf-repo> ~/conf
git clone <your-context-repo> ~/sandbox/context
# Add INDEX.md + AGENTS.md, skip the .env sprawl, and keep your subscription.
```
