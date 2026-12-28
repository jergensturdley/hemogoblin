<div align="center">

<img src="docs/img/welcome.png" alt="The welcome screen: a red goblin beside the letters HEMO, dripping into a pool" width="720">

# Hemogoblin

**A terminal coding agent written in [Blood](https://github.com/anomalyco/blood).**<br>
One 2.9 MB native binary. No Node, no Python, no runtime.

[Usage](docs/usage.md) · [How it works](docs/how-it-works.md) · [Plugins](docs/plugins.md) · [Safety](docs/safety.md)

</div>

It reads and edits your code, runs commands in a sandbox, keeps going until the task is done, and ends each turn with a receipt of what it changed.

![A turn with full effects: diffs, test output, the receipt, and live gauges for speed, time and context](docs/img/full.png)

## Quick start

Needs macOS 15+ on Apple Silicon, the Xcode Command Line Tools, and [Blood](https://github.com/anomalyco/blood#get-started) 0.0.24.

```sh
blood build -o hemo
ln -s "$PWD/hemo" ~/.local/bin/hemo    # or anywhere on your PATH
hemo
```

The first start asks for a provider and a key, checks the key, and opens the model list. Ollama and LM Studio need no key and show up by themselves.

```sh
hemo "fix the failing test"            # start with a task
hemo --print "summarize this repo"     # plain output for scripts
hemo --doctor                          # check the setup
```

## Highlights

- **Any model.** Thirteen hosted providers, local servers, and any OpenAI-compatible address, all in one list with `/models`.
- **Finishes the job.** When the model stops early, it's asked whether anything is left. Every turn says why it ended.
- **Fits the context.** The limit comes from the provider, and the conversation is compacted before it's reached.
- **Honest receipts.** Files, commands and tokens are counted from tool results, not from what the model claims. Long ones fold to a few lines.
- **Switches where you need them.** Click the sandbox and network buttons above the prompt, even in the middle of a turn.
- **Undo and replay.** `/rewind` puts files back to before a turn. `/replay` plays a recorded run.
- **Your plugins.** Skills, commands, agents, hooks and MCP servers made for Claude Code, plus what carries over from Codex and Pi.
- **A team.** `/team <task>` runs an architect, implementer, security auditor, test strategist and reviewer.
- **Alive.** A heartbeat that follows the tokens, and `/effects full` for the gauges above.

## Documentation

| Page | What's in it |
|---|---|
| [Usage](docs/usage.md) | providers, commands, keys, flags, effects, limits |
| [How it works](docs/how-it-works.md) | threads, the agent loop, context, recovery, source map |
| [Plugins](docs/plugins.md) | what loads from Claude Code, Codex and Pi, and what doesn't |
| [Safety](docs/safety.md) | the sandbox, approvals, keys, and what they don't cover |

## Status

Version 0.2.0, tested only on macOS with Apple Silicon. Blood is an early pre-alpha and breaks compatibility often, so the compiler version is pinned.

[MIT](LICENSE)
