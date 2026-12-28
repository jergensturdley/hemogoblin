# Safety

[README](../README.md) · [Usage](usage.md) · [How it works](how-it-works.md) · [Plugins](plugins.md) · **Safety**

Commands the model writes run as you. What stands between them and your machine is a question before anything that looks risky. This page says what that covers and what it doesn't.

## What commands can reach

- **There is no sandbox.** A command can read, change, delete or send out anything your account can, inside the project or not, and use the network.
- Ordinary commands run without asking. `--ask-at medium` asks before every command that isn't read-only, and before every file change.
- The risk check reads the text of a command. It can't see what a script or a program does once it runs, so a harmless-looking `npm test` can do anything the project's code does.
- For code or tasks you don't trust, run Hemogoblin in a virtual machine or a separate account.
- That includes Hemogoblin's own folder, where a command could change the settings and which plugins may run code.
- File tools are narrower than the shell: they refuse paths outside the project and paths through symlinks.
- Commands are tied to the agent: if it dies, even by `kill -9`, they stop.
- Hooks and MCP servers from plugins run only [after you allow them](plugins.md#allowing-code).

## Approvals

| Risk | Examples | At the default setting |
|---|---|---|
| low | `ls`, `grep`, reading a file | runs |
| medium | `npm test`, `curl`, `cp`, `rm` of single files, editing a file | runs |
| high | `rm -r`, `git push`, `git reset --hard`, `sudo`, web fetches, MCP tools, anything that names a key store | asks; you can allow it once, or for the session |
| critical | deleting the whole project or your home folder, a download piped into a shell, writing to a key store, file edits in `.git` | always asks, even while permissions are skipped |

`--ask-at` moves the line.

- Risk is judged from the call itself, for every command in a line, and never from what the model says about it. With `--print` nobody can answer, so calls that would ask are refused.
- The shell and the tools are judged differently in places. `curl` runs where the web fetch tool asks, and a command can write to `.git/hooks` where a file edit there asks.
- **Skipping permissions:** `Shift-Tab` or `/permissions` stops the questions after a confirmation, also in the middle of a turn, and the status line says so in red. Critical calls still ask. It is never saved, so each start asks again.
- Text from files, web pages and commands reaches the model marked as untrusted data, with an instruction not to follow orders in it. That lowers the risk of prompt injection and does not remove it; the approvals are what hold.

## Keys and logs

- Saved API keys are in `~/.hemogoblin/auth.json`, unencrypted but readable only by you (mode 0600). The model's file tools cannot open it, and keys are removed from the shell's environment. A command that names the file asks first, but one that reaches it another way could read it.
- Requests go through the system `curl`, because Blood's own TLS is unaudited. Keys are passed on curl's stdin, never in its arguments. Plain `http` is allowed for a key only on your local network (private addresses, `.local`, `.lan` and bare host names); anything public needs `https`.
- A picture you attach goes to your model's provider. One taken from the clipboard is first saved in your temp folder, which macOS clears by itself. Replay logs hold only its tag, not the picture.
- Replay logs and reports live in `~/.hemogoblin` (mode 0700, or `HEMO_HOME`) with recognizable secrets masked. Masking is pattern-based, so treat the logs as private.
