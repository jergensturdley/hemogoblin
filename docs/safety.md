# Safety

[README](../README.md) · [Usage](usage.md) · [How it works](how-it-works.md) · [Plugins](plugins.md) · **Safety**

Two things stand between the model and your machine: a sandbox around every command, and a question before anything risky. This page says what each one covers and what it doesn't.

## The sandbox

- Commands run under macOS `sandbox-exec`. They can write only in the project and temp folders, cannot read key stores such as `~/.ssh` and `~/.aws`, cannot reach the macOS Keychain, cannot change git hooks or config, and have no network unless you allow it.
- The [sandbox and network buttons](usage.md#sandbox-and-network-buttons) change this while you work. Turning the sandbox off takes a confirmation, and commands you had allowed for the session are asked about again.
- Everything else in your home folder is readable, and a command can change anything inside the project without asking unless you use `--ask-at medium`.
- File tools refuse paths outside the project and paths through symlinks.
- Commands are tied to the agent: if it dies, even by `kill -9`, they stop.
- Hooks and MCP servers from plugins run outside the sandbox, and only [after you allow them](plugins.md#allowing-code).

## Approvals

| Risk | At the default setting |
|---|---|
| low, medium | runs without asking |
| high | asks; you can allow it once, or that exact call for the session |
| critical | always asks, even while permissions are skipped |

`--ask-at` moves the line. With `--no-sandbox`, every command that isn't read-only counts as high.

- Risk is judged from the call itself, for every command in a line. Web fetches, pushes, recursive deletes, `sudo` and similar always ask at the default setting. With `--print` nobody can answer, so they are refused.
- **Skipping permissions:** `Shift-Tab` or `/permissions` stops the questions after a confirmation, also in the middle of a turn, and the status line says so in red. The sandbox stays as it is. Critical calls still ask: writing to `.git` or to key stores, piping a download into a shell, deleting the whole project. It is never saved, so each start asks again.
- Text from files, web pages and commands reaches the model marked as untrusted data, with an instruction not to follow orders in it. That lowers the risk of prompt injection and does not remove it; the sandbox and the approvals are what hold.

## Keys and logs

- Saved API keys are in `~/.hemogoblin/auth.json`, unencrypted but readable only by you (mode 0600). The model's file tools and sandboxed shell cannot open it, and keys are removed from the shell's environment. With `--no-sandbox` a command you approve could read it.
- Requests go through the system `curl`, because Blood's own TLS is unaudited. Keys are passed on curl's stdin, never in its arguments. Plain `http` is allowed for a key only on your local network (private addresses, `.local`, `.lan` and bare host names); anything public needs `https`.
- Replay logs and reports live in `~/.hemogoblin` (mode 0700, or `HEMO_HOME`) with recognizable secrets masked. Masking is pattern-based, so treat the logs as private.
