---
date: 2026-11-01
layout: post
title: "The Edge-and-Node Trap: Why Makefiles Were Never Meant for Tasks"
---

There is a particular flavour of quiet resignation that settles over an engineering team when someone types this into CI:

```bash
make -j$(nproc) all || make -j$(nproc) all || make -j$(nproc) all
```

We laugh because it's absurd. We keep typing it because it passes the build. And we keep using Make because of sheer institutional inertia.

Thibaud recently published a crisp, surgical post titled [*The case against Makefiles*](https://thibaud.space/2026/10/the-case-against-makefiles.html). His thesis is straightforward: Make was built in 1976 for C code; modern build systems (like CMake, Meson, or Cargo) have superseded it for compilation; and for everything else, Make is an archaic, brittle square peg forced into a round hole.

He is spot on. Looking closely at why Make breaks down in everyday developer workflows also shows where task runners need to go next.

## The edge-and-node trap

Thibaud nails Make's fundamental architectural mistake in one sentence: Make describes the *edges* of the build graph, not the *nodes*.

It describes the transformation required to turn one file into another:

```makefile
%.o: %.c
	$(CC) $(CFLAGS) -c -o $@ $<
```

It says: *if `foo.c` exists and is newer than `foo.o`, run this compiler command.* It has no concept of what an executable is, or what the end goal is. It only understands timestamps on physical files on disk.

In 1976, that made complete sense. Modern developer workflows, though, are rarely about transforming file extensions. We run database migrations, spin up Docker containers, run linters, sync S3 buckets, and kick off deployments. None of those things are files.

To make Make work for tasks, you have to lie to it with `.PHONY`:

```makefile
.PHONY: publish-docker
publish-docker: build-docker
	docker image push my-image:latest
```

You're explicitly telling Make: *"Ignore your file-timestamp engine. This target isn't a file on disk. Just run it."*

And then you hit the wall that every team eventually hits: **parameters**.

Thibaud uses the exact scenario I've watched derail a dozen Slack channels. You want to build two Docker images. In Make, you cannot pass arguments into a target cleanly, so you either copy-paste the rule:

```makefile
.PHONY: build-docker-foo
build-docker-foo:
	docker image build -t my-foo-image docker/my-foo-image

.PHONY: build-docker-bar
build-docker-bar:
	docker image build -t my-bar-image docker/my-bar-image
```

Or you summon an in-house Make wizard who reaches for string substitution hacks:

```makefile
build-docker-%:
	docker image build -t $(subst build-docker-,,$@) docker/$(subst build-docker-,,$@)
```

If someone on your team can read `$(subst build-docker-,,$@)` at 4:30 PM on a Friday without a headache, offer them a cup of tea and ask for their autograph. For the rest of us, it is brittle, unreadable faffing.

## What about `just`?

Thibaud's recommendation for tasks is [**`just`**](https://github.com/casey/just), and he's right to praise it.

Casey Rodarmor's `just` is great. It banished tabs-versus-spaces syntax errors, gave us `--list` out of the box, and introduced clean recipe arguments:

```just
build-docker image:
    docker image build -t {{ image }} docker/{{ image }}
```

If the choice is strictly between a Makefile and a justfile for developer commands, pick `just` every single time. It's a huge ergonomic leap forward.

So why did I spend my weekends building [`run`](https://runtool.dev)? Because `just` was designed when only humans ran tasks in terminals, and even for humans, it leaves two annoying gaps.

### 1. The polyglot wall

Recipes in `just` are fundamentally shell scripts. That is fine when you are chaining two `docker` or `cargo` commands together. The moment you need real logic (parsing a JSON response from a remote registry, manipulating dates, checking semver boundaries, or reading a configuration file), you are thrown right back into bash's string manipulation quirks:

```bash
# Fragile, unreadable, and behaves differently on macOS vs Linux
VERSION=$(cat package.json | grep '"version"' | cut -d '"' -f 4)
```

In `just`, your only escape hatch is writing a standalone script in a `scripts/` folder or using a shebang recipe that dumps the body into a temporary file. Your project's command layer quickly fragments across three different directories.

### 2. Agents in the terminal

Humans aren't the only ones running commands in our terminals anymore. AI coding agents (Claude Code, Antigravity, Cursor, Codex) pair with us all day long.

When an agent enters a repository governed by a `Makefile` or a `justfile`, it doesn't have interactive shell intuition. It has to act like a bewildered junior developer on their first morning:

1. It greps the `Makefile` or `justfile`.
2. It tries to figure out what arguments are accepted (positional? flags? environment variables?).
3. It guesses, fails, inspects the error, and tries again.

In practice, that means burning 2,000 prompt tokens and four round trips just to run `cargo test` with a package filter.

## Treating tasks as functions

When I built `run`, I started from a simpler premise: **tasks are functions, not files.**

A task has a name, typed arguments, defaults, and optional documentation attributes. And because real automation often needs more than bash, you can write shell, Python, or Node right inside the same file:

```bash
# @desc Build and push a container image
# @arg image Target container name
# @arg tag Release tag (defaults to "latest")
publish(image: str, tag = "latest") {
    docker image build -t "$image:$tag" "docker/$image"
    docker image push "$image:$tag"
}

# @desc Verify API payload against schema
validate-spec(file) {
    #!/usr/bin/env python
    import json, sys
    with open(file) as f:
        data = json.load(f)
    print(f"Validated {len(data['routes'])} routes")
}
```

That clears up Thibaud's Docker dilemma straight away: no `.PHONY` declarations, no duplicated rules, no `$(subst ...)` macro sorcery, and first-class parameter names with defaults and types. A human just types `run publish api` or `run publish worker v2.1.0`.

### What that looks like over MCP

Because `run` treats tasks as typed functions, it can expose them directly over the Model Context Protocol (MCP) via `run --serve-mcp`.

Compare what happens when you tell an agent *"build and test the worker service"*:

| Metric | Make / Just | Run (with MCP) |
| :--- | :--- | :--- |
| **Discovery Mechanism** | Agent runs `cat Makefile`, `cat README.md`, or guesses flags | Deterministic tool schema (`tools/list`) |
| **Type Safety** | None (untyped string interpolation) | Strict JSON Schema types (`string`, `int`, defaults) |
| **Context Window Cost** | ~1,800 to 2,500 tokens of shell exploration | ~80 tokens of tool metadata |
| **Failure Rate** | High (missing env vars, syntax quirks, tab issues) | Near-zero (parameter validation happens before execution) |
| **Tool Calls** | 3 to 6 exploratory calls | 1 atomic call |

```text
Before (Make / Just):
  [tool] cat README.md                         -> 950 tokens
  [tool] cat Makefile                          -> 620 tokens
  [tool] make test-worker                      -> fails (target doesn't exist)
  [tool] make test SERVICE=worker              -> passes
  Total: 4 tool calls, ~2,100 tokens consumed

After (run via MCP):
  [tool] mcp:run test(service: "worker")       -> passes
  Total: 1 tool call, ~90 tokens consumed
```

## Where it stands

Make had a good run, and for compiled C/C++ builds, dedicated build systems have long since taken over. For developer tasks, `just` proved people wanted a cleaner syntax, and `run` takes the next step by making tasks polyglot, typed, and discoverable by both the human at the keyboard and the agent in the loop.

I use `run` across my own repos now (including publishing posts on this blog). If you want to try it:

```bash
# Cargo
cargo install run

# macOS / Homebrew
brew install nihilok/tap/runtool

# Arch Linux (AUR)
yay -S runtool
```

*Source on GitHub: [github.com/nihilok/run](https://github.com/nihilok/run) | Documentation: [runtool.dev](https://runtool.dev)*
