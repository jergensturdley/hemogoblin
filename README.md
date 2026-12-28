# Hemogoblin

A terminal coding agent written in [Blood](https://github.com/anomalyco/blood). One 2.8 MB native binary: no Node, no Python, no runtime.

![The Hemogoblin welcome screen: a red goblin beside the letters HEMO, dripping into a pool](docs/img/welcome.png)

It reads and edits your code, runs commands in a sandbox, and shows what it did. It works with the common model providers, with Ollama and LM Studio, and with any OpenAI-compatible server.

![A finished turn: diffs, test output, receipt and side panel](docs/img/turn.png)

> Blood is early pre-alpha and breaks compatibility often. This project pins compiler 0.0.24.

## Why Blood

- **Effects are in the signature.** A function that touches the disk, a process or the model says so with `needs { .. }`. The agent loop only knows two services of its own, `Hub` (whoever is watching) and `Llm` (whoever is answering), so the same loop drives the interface, `--print` and the tests.
- **Tests swap the world out.** Whole turns, sign-ins and screens are tested against an in-memory file system, a scripted model and a headless terminal.
- **Threads that cannot leak.** The interface, the agent and the model poller run in one scope, which does not close until all three have stopped.
- **Graphics without a graphics library.** The goblin, the heartbeat and the charts are half-blocks and braille on Blood's `tui` package.

## Build and run

Needs macOS 15+ on Apple Silicon with the Xcode Command Line Tools, and [Blood](https://github.com/anomalyco/blood#get-started).

```sh
blood build -o hemo
ln -s "$PWD/hemo" ~/.local/bin/hemo    # or anywhere on your PATH

hemo                                   # interface
hemo "fix the failing test"            # interface, starting with a task
hemo --print "summarize this repo"     # plain output for scripts
hemo --doctor                          # check the setup
```

## Connect a model

Start it and pick a provider. Paste the key when asked: it is checked with the provider first, then saved, and the model list opens. The first model you pick becomes the default, so the next start asks nothing.

| Command | What it does |
|---|---|
| `/login` | connect a provider or a custom endpoint; `/login openai` goes straight to one |
| `/models` | pick from every connected provider in one list; type to filter |
| `/logout` | forget a saved key |

- **Hosted:** Anthropic, OpenAI, OpenRouter, Google Gemini, Groq, DeepSeek, Mistral, xAI, Together, Fireworks, Cerebras, Moonshot, Z.ai. All use an API key; none use a browser sign-in. Anthropic is reached through its OpenAI-compatible API, which has no prompt caching.
- **Local:** Ollama and LM Studio need no key and show up on their own when they start.
- **Custom:** give the address (`localhost:8000` is enough; a missing `/v1` is found for you) and a key if it needs one.
- **Keys you already have** in variables such as `OPENAI_API_KEY` are used without signing in. A saved key wins over a variable.

Model lists refresh by themselves: local servers every 20 seconds, hosted ones every 5 minutes. Changes are announced between turns. `--poll 60` changes the pace and `--poll 0` turns it off.

| Flag | Meaning |
|---|---|
| `-p, --provider` | provider for this run, such as `openai`, or a custom endpoint's host |
| `--url` | an address for this run only; its key comes from `HEMO_KEY` |
| `--poll` | seconds between checks of local models; hosted ones are checked 15 times less often |
| `-m, --model` | model name |
| `-d, --dir` | project folder |
| `--team` | run the task through the team pipeline |
| `--ask-at` | ask before calls at this risk or above: `medium`, `high` (default), `critical` |
| `--net` | let sandboxed commands use the network |
| `--no-sandbox` | no sandbox; every command that is not read-only then asks first |
| `--no-plugins` | load nothing made for Claude Code, Codex or Pi |
| `--effects` | how much moves: `off`, `calm` (default) or `full`; `/effects` changes and remembers it |
| `--no-motion` | the same as `--effects off` (`NO_COLOR` does this too) |
| `--context` | cap on prompt tokens; by default the model's own limit is used |
| `--max-steps`, `--no-report`, `--keep-reports` | limits and reports |

## What it does

- **Tools:** read, write, edit, shell, list, search, web fetch, ask you a question, skills, and CodeGraph when the project has an index.
- **Receipts:** each turn ends with files changed, commands run and tokens used, counted from tool results and not from what the model says.
- **`/rewind`:** puts files back to before a turn, including files changed or deleted by shell commands. It skips any file you edited since.
- **`/replay`:** plays a recorded run back. Nothing is executed.
- **`/team <task>`:** architect, implementer, security auditor, test strategist, reviewer. Only the implementer can change files.
- **Keeps going:** a turn doesn't end just because the model stopped calling tools. After work with tools it's asked, off screen, whether anything is left, and goes on if so, up to 10 times a turn. Its answer is the line above the receipt. Empty replies, replies cut off at the output limit and tool calls written as text are asked for again. The question costs one more request per turn; plain talk skips it.
- **Recovery:** retries with backoff (about a minute once work is under way), a circuit breaker after three hard failures, and compaction from recorded facts when the context fills up.
- **Context:** the limit comes from the provider: its model list, or for Ollama, LM Studio and llama.cpp the size the model is loaded with. Where nothing is advertised, as with OpenAI, 120k is assumed, and a refusal for length sets the real limit and the turn continues. With a very large window a long conversation is sent whole each step, which costs more; `--context` caps it.

Type `/` for all commands, or `/help` for keys.

Drag over the conversation or the prompt to select text; letting go copies it. Decoration stays out of the copy and wrapped lines come out whole. For the side panel and dialogs, use your terminal's own selection: hold Option in iTerm2, Fn in Terminal, or Shift in most others.

The side panel is live data. The heartbeat speeds up with tokens per second and goes flat when a turn fails; bars show how long each tool took.

`/effects full` adds more of both, movement and measurements:

![Full effects: blood cells in the header, and gauges for speed, time and context](docs/img/full.png)

- **Flow:** tokens per second over the last 30 seconds, with the peak. Speeds are estimated at four bytes a token.
- **Time:** where the turn's time went: waiting for the model, thinking, writing, tools, or waiting for you. Next to it, how long the newest request took to its first token.
- **Context:** a vial that fills, runs hot near the limit, and says when only a few steps still fit.
- **Movement:** blood cells run through the header at the pace of the work, amber ones while a tool runs. New text arrives hot and cools, a working tool shimmers, and a finished one lights up green or red.

It costs about as much CPU as the calm look, 1 to 2% of a core.

## Plugins

Hemogoblin uses the plugins you already installed with Claude Code, Codex and Pi, where those programs keep them and with their on/off settings. It also reads your loose skills, commands and agents in `~/.claude`, `~/.codex`, `~/.pi/agent`, `~/.agents/skills` and `~/.hemogoblin`, and the ones in the project. To add a plugin by hand, put its folder in `~/.hemogoblin/plugins`.

| Part | Claude Code | Codex | Pi | How it works here |
|---|---|---|---|---|
| Skills | yes | yes | yes | the model loads them when they fit, or type `/name` |
| Commands and prompts | yes | yes | yes | type `/name arguments`; `` !`command` `` marks run like any other command |
| Agents | yes | | | the model hands them tasks with `run_agent` |
| Hooks | yes | yes | | command hooks for session start and end, prompt, before and after a tool, compaction, agent start and stop |
| MCP servers | yes | yes | | programs over stdio, and HTTP with a key from the plugin's settings |

`/plugins` lists them all. Skills, commands and agents work at once. Hooks and MCP servers are programs that run **outside the sandbox with your account's access**, so they stay off until you open the plugin there, see what it would run, and allow it. That yes covers the files as they are: after an update you are asked again. Packages inside a plugin's `node_modules` or `.venv` are not part of that check, and neither is what a server downloads when it starts, as with `npx`.

- A hook can block a call, change it, or make it ask you. It cannot skip an approval, even if it answers "allow".
- MCP calls ask first; "allow this tool for the session" covers later ones.
- Hooks and servers do not get your API keys. A server's settings can name a variable, such as `${GITHUB_TOKEN}`; the dialog shows which.
- Plugins inside the project, or anywhere else the sandbox can write, cannot have their code allowed.

What does not work: Pi extensions, OpenCode plugins and Claude Code mods, which are TypeScript that runs inside those programs; servers that need a browser sign-in; HTTP, prompt and agent hooks; language servers; output styles and themes; Codex's bundled plugins, which drive its own app. A project's own `.mcp.json` and the hooks in your settings files are not read, only those of plugins.

## Safety

- Commands run under macOS `sandbox-exec`. They can write only in the project and temp folders, cannot read key stores such as `~/.ssh` and `~/.aws`, cannot reach the macOS Keychain, cannot change git hooks or config, and have no network unless you allow it.
- Saved API keys are in `~/.hemogoblin/auth.json`, unencrypted but readable only by you (mode 0600). The model's file tools and sandboxed shell cannot open it, and keys are removed from the shell's environment. With `--no-sandbox` a command you approve could read it.
- Everything else in your home folder is readable, and a command can change anything inside the project without asking unless you use `--ask-at medium`.
- File tools refuse paths outside the project and paths through symlinks.
- Risk is judged from the call itself, for every command in a line. Web fetches, pushes, recursive deletes, `sudo` and similar always ask at the default setting. With `--print` nobody can answer, so they are refused.
- **Skipping permissions:** `Shift-Tab` or `/permissions` stops the questions after a confirmation, also in the middle of a turn, and the status line says so in red. The sandbox stays as it is. Critical calls still ask: writing to `.git` or to key stores, piping a download into a shell, deleting the whole project. It is never saved, so each start asks again.
- Commands are tied to the agent: if it dies, even by `kill -9`, they stop.
- Requests go through the system `curl`, because Blood's own TLS is unaudited. Keys are passed on curl's stdin, never in its arguments. Plain `http` is allowed for a key only on your local network (private addresses, `.local`, `.lan` and bare host names); anything public needs `https`.
- Replay logs and reports live in `~/.hemogoblin` (mode 0700, or `HEMO_HOME`) with recognizable secrets masked. Masking is pattern-based, so treat the logs as private.

## Limits

- Only tested on macOS with Apple Silicon. Linux builds are untested and have no sandbox.
- No web search and no parallel tool calls. `/replay` shows a recorded run and does not re-run it.
- With hundreds of skills only part of the list fits in the prompt; the model finds the rest by searching.

## Code

| File | Contents |
|---|---|
| `types.blood` | shared types and the `Hub` and `Llm` services |
| `llm.blood`, `window.blood` | requests and streaming through curl; how much a model holds |
| `auth.blood`, `signin.blood` | providers and saved keys; the sign-in screens and model list |
| `agent.blood`, `team.blood` | the loop, and the team pipeline |
| `tools.blood`, `proc.blood`, `risk.blood` | tools, sandboxed processes, risk rules |
| `store.blood`, `redact.blood`, `diff.blood` | logs, reports, rewind; secret masking; diffs |
| `plugins.blood`, `hooks.blood`, `mcp.blood` | finding plugins, skills and commands; running hooks; MCP servers |
| `ui.blood`, `view.blood`, `host.blood` | interface state, drawing, terminal loop and threads |
| `select.blood` | mouse selection, the clipboard, prompt wrapping |
| `telemetry.blood` | what a turn is measured by, and the full effects |
| `gfx.blood`, `layout.blood` | pixels, braille plots; markdown and code layout |

```sh
blood test     # needs no network, model or terminal
blood lint
```

## License

[MIT](LICENSE)
