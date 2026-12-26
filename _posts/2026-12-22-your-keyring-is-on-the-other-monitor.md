---
date: 2026-12-22
layout: post
title: "Your Keyring Is on the Other Monitor"
---

You SSH into your Linux box from the sofa, run a small script that needs an SMTP password, and wait.

Nothing happens. Five seconds. Thirty seconds. No error, no prompt, no cursor.

Then you walk into the office and find a tiny Qt dialog politely asking you to unlock `kdewallet` on a Wayland monitor nobody is looking at.

## Why desktop keyrings hang over SSH

Your CLI tool did the "responsible" thing and asked the OS keyring for a secret. The OS keyring did the "desktop" thing and popped up a GUI prompt on a screen you aren't sitting in front of.

Over SSH, it looks like a hang. Under an AI agent or a cron job, it looks like a timeout and a retry loop.

So people give up. They dump every password they own into `~/.env` or `~/.env.secrets`, export it from `.zshrc`, and move on with their lives. Five minutes later, every random subprocess spawned by your shell (linters, npm postinstall scripts, build tools) inherits your mail server password in `os.environ` like it's a welcome gift.

The fix isn't picking one magic vault. It's drawing a hard line: at worst, a credential is readable only by your user (`chmod 600`) in a dedicated file nobody sources globally; at best, it's encrypted at rest and unlocks straight in your terminal.

## The obvious options (and where they trip up)

Before rolling your own lookup order, it's worth being honest about what already exists:

- **macOS Keychain (`security`)** actually deserves credit here. Unlike KWallet, `security unlock-keychain` and `security find-generic-password` work cleanly over SSH in a terminal. Even so, it still surprises you with prompts depending on whether the login keychain is locked, how the item's access-control list was created, and whether it's an application password or something tied to a specific binary asking for "Allow" / "Always Allow". Handy on a Mac, not quite a unified cross-platform answer.
- **KWallet / `secret-tool` (Linux)** is brilliant inside a live desktop session. If the wallet is already unlocked and `DBUS_SESSION_BUS_ADDRESS` points at that bus, lookups are silent. If the wallet is locked over plain SSH, there is no terminal unlock flag for `kwallet-query`: you get the hidden GUI prompt.
- **[age](https://github.com/FiloSottile/age)** is genuinely lovely: small binary, modern crypto, zero PGP quirks, far cleaner UX than GPG. The only catch is that it isn't pre-installed on every box and doesn't ship with a built-in passphrase cache daemon.
- **[sops](https://github.com/getsops/sops)** is the gold standard if you're committing encrypted YAML or JSON to a shared repo and want clean diffs backed by KMS or age keys. For one personal JSON file shared between two laptops, it's bringing a crane to hang a picture frame.
- **`pass`** wraps GPG and Git into a tidy password tree. Respectable, battle-tested, slightly more scaffolding than a single-file tool needs.
- **A global `~/.env.secrets`** works everywhere with zero prompts. It also sprays every secret into every child process your shell ever spawns.

**GPG** is the unglamorous tool that's already sitting on your machine (or one package away), handles terminal-only unlocking over SSH, and caches passphrases via `gpg-agent` so you aren't typing them before every command.

## Encrypting without polluting shell history

Don't do this with `echo` or `printf` on the command line. Even with a leading space in Zsh/Bash (assuming `HISTCONTROL` or `HIST_IGNORE_SPACE` is set), passwords full of quotes and backslashes are a quoting accident waiting to happen.

Use a `0600` temp file instead, edit it with swap, backup, undo, and shada disabled, encrypt it symmetrically, and delete the plaintext copy:

```bash
# Keep plaintext readable only by you before it even holds a real secret.
umask 077
cat > ~/creds.json <<'EOF'
{
  "work": "REPLACE_WITH_SMTP_PASSWORD",
  "gmail": "REPLACE_WITH_APP_PASSWORD"
}
EOF

# Edit without leaving swap/backup/undo/shada copies behind.
nvim -n -i NONE -c 'set nobackup nowritebackup noundofile' ~/creds.json

# Encrypt into a private config dir and remove the plaintext template.
mkdir -p ~/.config/mail-send && chmod 700 ~/.config/mail-send
gpg -c -o ~/.config/mail-send/credentials.gpg ~/creds.json
rm -f ~/creds.json
```

*(If a password contains `\` or `"`, escape it as `\\` or `\"`. For Gmail, always use a revocable App Password, never your main account password.)*

## Keeping GPG inside the terminal

Left to its own defaults, GPG will cheerfully try whatever GUI `pinentry` is configured on your desktop, which puts you straight back at the off-screen prompt over SSH.

Two flags fix it:

- Pass `--pinentry-mode loopback` so the passphrase prompt stays inside the current terminal.
- Pass `GPG_TTY` when running interactively, and pass `--batch` when `stdin` is **not** a TTY: headless scripts and AI agents either hit the `gpg-agent` cache or fail fast instead of hanging forever.

Quick check in a real shell:

```bash
GPG_TTY=$(tty) gpg --quiet --pinentry-mode loopback --decrypt \
  ~/.config/mail-send/credentials.gpg > /dev/null
```

If you want `gpg-agent` to hold the unlock for, say, an hour during an active session, set it in `~/.gnupg/gpg-agent.conf`:

```ini
default-cache-ttl 3600
max-cache-ttl 7200
```

Reload the agent with `gpgconf --reload gpg-agent`.

## A cross-platform lookup order that fails loudly

You don't need to pick *either* GPG *or* a keyring *or* an unattended file. Give every script and tool the same predictable lookup order (strict at the top, convenient at the bottom, and zero silent hangs):

1. **Explicit env override** (`MY_TOOL_PASSWORD_<ACCOUNT>` or `MY_TOOL_PASSWORD`): for one-off test runs, never exported globally.
2. **Dedicated config directory** (`~/.config/<tool>/`):
   - `credentials.gpg`: decrypted with `--pinentry-mode loopback` (`--batch` if non-TTY).
   - `credentials.json` (or `config.toml`): for genuinely unattended cron jobs or agents. **Refuse to read any password from it unless permissions are `0600` or stricter.**
3. **OS keyring**: macOS `security find-generic-password`, Linux `secret-tool`. **Skipped automatically when `SSH_CONNECTION` or `SSH_TTY` is set**, with a 5-second timeout so a locked desktop wallet can never stall an SSH session.
4. **`getpass()`**: **only** if steps 1–3 returned nothing *and* `stdin` is a TTY. **Never** fall back to `getpass()` after an authentication failure; if a stored password is wrong, fail loudly naming the account and which backend supplied it.

Here's the shape of it in stdlib Python (works on Linux and macOS with zero dependencies):

```python
import getpass, json, os, stat, subprocess, sys
from pathlib import Path

def is_ssh() -> bool:
    return bool(os.environ.get("SSH_CONNECTION") or os.environ.get("SSH_TTY"))

def read_gpg(path: Path, account: str) -> str | None:
    if not path.is_file():
        return None
    env = os.environ.copy()
    is_tty = sys.stdin.isatty()
    cmd = ["gpg", "--quiet", "--pinentry-mode", "loopback", "--decrypt", str(path)]
    if is_tty:
        env["GPG_TTY"] = os.ttyname(sys.stdin.fileno())
    else:
        # Never hang waiting for a passphrase prompt in headless/agent runs.
        cmd.insert(1, "--batch")

    proc = subprocess.run(cmd, env=env, stdout=subprocess.PIPE,
                          stderr=subprocess.PIPE, text=True,
                          timeout=60 if is_tty else 10, check=False)
    if proc.returncode != 0:
        raise RuntimeError(f"Failed to decrypt {path}: {proc.stderr.strip()}")
    data = json.loads(proc.stdout)
    return data.get(account)

def read_private_file(path: Path, account: str) -> str | None:
    if not path.is_file():
        return None
    mode = stat.S_IMODE(path.stat().st_mode)
    # Enforce the chmod 600 floor: fail loudly instead of silently reading a leaky file.
    if (mode & 0o077) != 0:
        raise RuntimeError(f"Refusing {path}: mode is {oct(mode)}, expected 0600.")
    return json.loads(path.read_text(encoding="utf-8")).get(account)

def read_keyring(service: str, username: str) -> str | None:
    if is_ssh():
        return None
    if sys.platform == "darwin":
        cmd = ["security", "find-generic-password", "-s", service, "-a", username, "-w"]
    elif sys.platform.startswith("linux") and os.environ.get("DBUS_SESSION_BUS_ADDRESS"):
        cmd = ["secret-tool", "lookup", "service", service, "account", username]
    else:
        return None
    try:
        proc = subprocess.run(cmd, stdout=subprocess.PIPE, stderr=subprocess.DEVNULL,
                              text=True, timeout=5, check=False)
        return proc.stdout.rstrip("\r\n") if proc.returncode == 0 and proc.stdout else None
    except (FileNotFoundError, subprocess.TimeoutExpired):
        return None

def get_secret(service: str, account: str, username: str) -> tuple[str, str]:
    cfg_dir = Path.home() / ".config" / service
    env_key = f"{service.upper().replace('-', '_')}_PASSWORD_{account.upper()}"
    if os.environ.get(env_key):
        return os.environ[env_key], f"env:{env_key}"
    if pw := read_gpg(cfg_dir / "credentials.gpg", account):
        return pw, f"gpg:{cfg_dir / 'credentials.gpg'}"
    if pw := read_private_file(cfg_dir / "credentials.json", account):
        return pw, f"file:{cfg_dir / 'credentials.json'}"
    if pw := read_keyring(service, username):
        return pw, "keyring"
    if sys.stdin.isatty():
        return getpass.getpass(f"Password for {username}: "), "prompt"
    raise RuntimeError(f"No credential found for {account} and stdin is not a TTY.")
```

*(Note the `--dry-run` rule too: a `--list-accounts` or `--dry-run` flag should report which credential files exist without actually decrypting GPG or querying the keyring. Nothing ruins a quick sanity check like an unexpected prompt.)*

## Trade-offs at a glance

| Approach | Encrypted at rest | Works over SSH | Agent / cron safe | Leaks into subprocess `env` | Behaviour on failure |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Global `~/.env.secrets` | No (`0600`) | Yes | Yes | **Yes (every child)** | Auth fails |
| Dedicated `0600` file | No (`0600`) | Yes | Yes | No | Refuses if mode > `0600` |
| KWallet / `secret-tool` | Yes | Only if already unlocked | No (GUI prompt) | No | Hangs on off-screen GUI prompt |
| macOS Keychain | Yes | Mostly (`unlock-keychain`) | Sometimes (ACL prompts) | No | Prompt or denied |
| **GPG loopback + lookup order** | **Yes** (or `0600` fallback) | **Yes (terminal prompt)** | **Yes** (`--batch` + cache or `0600`) | **No** | **Fails fast with source** |

And here's the honest catch: if a script must run at 3am with nobody at a keyboard and an empty `gpg-agent` cache, encrypted-at-rest without a human or a hardware key eventually hits a wall. You either cache the unlock or fall back to a dedicated `0600` file for that single tool. Keeping the file isolated inside `~/.config/<tool>/` and enforcing the `0600` check means you make that decision *per secret*, not for your entire shell environment.

## What's running now

My local mail and CLI scripts now use this lookup order with `~/.config/<tool>/credentials.gpg` as the default store, so SSH sessions from the sofa prompt in the terminal instead of hanging on KWallet. Still to tidy: a few older scripts still read `credentials.json` directly rather than going through the shared helper, which I'll fold in next time I touch them.

If you want to test the GPG loopback setup on your own box:

```bash
mkdir -p ~/.config/my-tool && chmod 700 ~/.config/my-tool
gpg -c -o ~/.config/my-tool/credentials.gpg ~/creds.json && rm -f ~/creds.json
GPG_TTY=$(tty) gpg --quiet --pinentry-mode loopback -d ~/.config/my-tool/credentials.gpg > /dev/null
```
