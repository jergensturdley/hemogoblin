# Usage

[README](../README.md) · **Usage** · [How it works](how-it-works.md) · [Plugins](plugins.md) · [Safety](safety.md)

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

## What the model can use

Read, write, edit, shell, list, search, web fetch, a question to you, skills, agents and MCP tools from plugins, and CodeGraph when the project has an index. Shell commands stop after 60 seconds unless the model asks for more, up to 600.

## Commands

Type `/` to see and filter them.

| Command | What it does |
|---|---|
| `/team <task>` | architect, implementer, security audit, tests, review; only the implementer can change files |
| `/rewind` | put files back to before a turn, including files changed by shell commands; skips any file you edited since |
| `/replay [speed]` | play back a recorded run; nothing is executed |
| `/report`, `/brief`, `/usage` | the last run as HTML; this session turn by turn; tokens per turn and role |
| `/last [n]` | a tool's full output |
| `/default-model [model]` | save the model for future runs |
| `/dir <path>` | change the project folder |
| `/permissions` | skip questions, or ask again |
| `/sandbox [on\|off]`, `/net [on\|off]` | the same as the [buttons](#sandbox-and-network-buttons); alone, they say how things stand |
| `/skills`, `/plugins` | what is installed, and [what plugins may run](plugins.md) |
| `/effects`, `/sidebar`, `/quiet` | how much moves; the side panel; the model's reasoning |
| `/new`, `/clear` | forget the conversation but keep the files; clear the screen |
| `/help`, `/quit` | keys and commands; leave |

## Keys

| Key | What it does |
|---|---|
| `Enter` | send; while a turn runs, queue a follow-up |
| `Shift-Enter`, `Ctrl-J` | new line |
| `Esc` | stop the turn, or jump to the newest line |
| `Ctrl-C` | stop, then clear the line, then leave |
| `Ctrl-O` or a click | open or close a tool's output, or a long receipt |
| `Ctrl-P`, `Ctrl-B` | commands; side panel |
| `Shift-Tab` | skip permission questions, or ask again |
| `PgUp`, `PgDn`, wheel | scroll |
| `↑`, `↓` | earlier messages |

Drag over the conversation or the prompt to select text; letting go copies it. Decoration stays out of the copy and wrapped lines come out whole. For the side panel and dialogs, use your terminal's own selection: hold Option in iTerm2, Fn in Terminal, or Shift in most others.

## Sandbox and network buttons

Two switches sit at the right end of the line above the prompt. Click one to flip it. It counts from the next command on, also in the middle of a turn, and the agent is told.

| Button | On | Off |
|---|---|---|
| `sandbox` | commands are [confined](safety.md#the-sandbox); the default | commands run with your account's full access and ask first unless they only read; turning it off takes a confirmation |
| `network` | commands may use the network | they may not; the default |

`◌` means the click has not taken effect yet. With the sandbox off, commands use the network whatever the second button says. Neither choice is saved: the next start goes by its flags again. In a window under about 50 columns the buttons are hidden and the commands still work.

## Receipts

Each turn ends with what it did, counted from tool results. More than three files or commands fold into a few lines: the first files, the number of commands, and the last failures. Click the receipt or press `Ctrl-O` for the whole list. `/report` opens it with the diffs.

## Flags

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

## Side panel and effects

![The calm look, which is the default: a finished turn with diffs, test output, receipt and side panel](img/turn.png)

The side panel is live data. The heartbeat speeds up with tokens per second and goes flat when a turn fails; bars show how long each tool took.

`/effects full` adds more of both, movement and measurements:

![Full effects: blood cells in the header, and gauges for speed, time and context](img/full.png)

- **Flow:** tokens per second over the last 30 seconds, with the peak. Speeds are estimated at four bytes a token.
- **Time:** where the turn's time went: waiting for the model, thinking, writing, tools, or waiting for you. Next to it, how long the newest request took to its first token.
- **Context:** a vial that fills, runs hot near the limit, and says when only a few steps still fit.
- **Movement:** blood cells run through the header at the pace of the work, amber ones while a tool runs. New text arrives hot and cools, a working tool shimmers, and a finished one lights up green or red.

It costs about as much CPU as the calm look, 1 to 2% of a core.

## Limits

- Only tested on macOS with Apple Silicon. Linux builds are untested and have no sandbox.
- No web search and no parallel tool calls. `/replay` shows a recorded run and does not re-run it.
- With hundreds of skills only part of the list fits in the prompt; the model finds the rest by searching.
