<div align="center">

<img src="docs/img/welcome.png" alt="The welcome screen: a red goblin beside the letters HEMO, dripping into a pool" width="720">

# Hemogoblin

**A terminal coding agent written in [Blood](https://github.com/anomalyco/blood).**<br>
One 3 MB native binary. No Node, no Python, no runtime.

[Usage](docs/usage.md) · [How it works](docs/how-it-works.md) · [Plugins](docs/plugins.md) · [Safety](docs/safety.md)

</div>

It reads and edits your code, runs commands, keeps going until the task is done, and ends each turn with a receipt of what it changed.

> **There is no sandbox.** Commands run with your account's full access. Risky-looking ones ask first; ordinary ones don't. [Safety](docs/safety.md) says what that check can miss.

![A turn with full effects: diffs, test output, the receipt, and live gauges for speed, time and context](docs/img/full.png)

## Quick start

Needs macOS 15+ on Apple Silicon, the Xcode Command Line Tools, and [Blood](https://github.com/anomalyco/blood#get-started) 0.0.26.

```sh
blood build -o hemo
ln -s "$PWD/hemo" ~/.local/bin/hemo    # or anywhere on your PATH
hemo
```

The first start asks for a provider and a key, checks the key, and opens the model list. Ollama and LM Studio need no key and show up by themselves.

```sh
hemo "fix the failing test"            # start with a task
hemo --scratch                         # no project: work in a new empty folder
hemo --print "summarize this repo"     # plain output for scripts
hemo --doctor                          # check the setup
```

## Highlights

- **Any model.** Thirteen hosted providers, local servers, and any OpenAI-compatible address, all in one list with `/models`.
- **Finishes the job.** When the model stops early, it's asked whether anything is left. Every turn says why it ended.
- **Fits the context.** The limit comes from the provider, and the conversation is compacted before it's reached.
- **Honest receipts.** Files, commands and tokens are counted from tool results, not from what the model claims. Long ones fold to a few lines.
- **Few questions.** Only calls that look risky ask first. `--ask-at` moves that line, and `Shift-Tab` skips all but the critical ones.
- **Pictures.** Copy a screenshot and press `Ctrl-V`, or drop an image file on the window.
- **No project needed.** Start it in your home folder, or type `/scratch`, and it works in a folder of its own.
- **Undo and replay.** `/rewind` puts files back to before a turn. `/replay` plays a recorded run.
- **Your plugins.** Skills, commands, agents, hooks and MCP servers made for Claude Code, plus what carries over from Codex and Pi.
- **A team.** `/team <task>` runs an architect, implementer, security auditor, test strategist and reviewer.
- **Alive.** A heartbeat that follows the tokens, and `/effects full` for the gauges above.

## Documentation

| Page | What's in it |
|---|---|
| [Usage](docs/usage.md) | providers, pictures, scratch folders, commands, keys, flags, effects, limits |
| [How it works](docs/how-it-works.md) | threads, the agent loop, context, recovery, source map |
| [Plugins](docs/plugins.md) | what loads from Claude Code, Codex and Pi, and what doesn't |
| [Safety](docs/safety.md) | what commands can reach, which calls ask first, keys and logs |

## Status

Version 0.2.0, tested only on macOS with Apple Silicon. Blood is an early pre-alpha and breaks compatibility often, so the compiler version is pinned.

[MIT](LICENSE)
