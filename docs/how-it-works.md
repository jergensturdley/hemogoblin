# How it works

[README](../README.md) · [Usage](usage.md) · **How it works** · [Plugins](plugins.md) · [Safety](safety.md)

## Threads

Four threads run in one scope, which doesn't close until all of them have stopped. They share no conversation state; everything passes through channels.

```mermaid
flowchart LR
    UI["Interface<br>draws, reads keys"] -- jobs, answers --> A["Agent<br>the loop below"]
    A -- events, questions --> UI
    A -- calls --> M["MCP switchboard<br>holds server connections"]
    M -- replies --> A
    A -- endpoints --> P["Poller<br>watches model lists"]
    P -- model lists --> UI
    A -. curl .-> L[("Model provider")]
    A -. sh .-> S[("Shell commands")]
```

## Why Blood fits

Blood puts effects in the signature: a function that touches the disk, a process or the clock says so with `needs { .. }`. Hemogoblin adds three services of its own.

| Service | Stands for | Used as |
|---|---|---|
| `Hub` | whoever is watching | the interface, `--print`, or a silent test |
| `Llm` | whoever answers | curl, or a scripted model |
| `Mcp` | plugin servers | the switchboard thread, or nothing |

The same agent loop runs in all of them. Tests swap the world out, so whole turns, sign-ins and screens run against an in-memory file system, a scripted model and a headless terminal.

The graphics are half-blocks and braille on Blood's `tui` package.

## One turn

```mermaid
flowchart TD
    T([Task]) --> F{Fits the context?}
    F -- no --> C[Compact] --> R
    F -- yes --> R[Ask the model]
    R --> K{Tool calls?}
    K -- yes --> P[Judge risk, maybe ask you, run] --> F
    K -- no --> B{Broken reply?}
    B -- yes --> N[Ask again] --> F
    B -- no --> W{Used tools since the last check?}
    W -- no --> D([Receipt])
    W -- yes --> Q[Anything left?] --> F
```

**Stopping.** A reply without a tool call can be a real end, a pause to ask "shall I go on?", or a failure. After work with tools the model is asked, off screen, whether anything is left. If it calls a tool, the turn goes on; if not, its one-line answer is shown above the receipt and the exchange is dropped from the conversation. This happens at most 10 times a turn. It costs one more request per turn, which plain talk skips.

**Broken replies.** Empty replies, replies cut off at the output limit and tool calls written as text are asked for again, up to 4 times in a row. A tool call that was cut off isn't run; the model is told to send smaller pieces.

**Steps.** After 100 steps (`--max-steps`) the conversation is compacted and goes on, for up to 20 more rounds.

## Running a command

The command goes to `/bin/sh` in the project folder, in a process group of its own, with variables that look like keys or tokens removed. Its output and errors are read together, up to 40 KB. A small watcher sits beside it, blocked on a pipe the agent holds open: if the agent dies, even by `kill -9`, the pipe closes and the watcher kills the group.

Before that, `risk.blood` rates the command from its text, looking at every part of a line such as `a && b | c`. The rating only decides [whether to ask](safety.md#approvals). Once it runs, only the time limit holds it back.

## Context

The limit comes from the provider: its model list, or for Ollama, LM Studio and llama.cpp the size the model is loaded with. Where nothing is advertised, as with OpenAI, a budget of 120k prompt tokens is assumed. A refusal for length sets the real limit, and the turn continues.

A local server is asked again every turn, since it can load a model with another size. If it has renamed the model, the entry with the same file name counts, so `/models/Qwen.gguf` and `Qwen` are the same. If it lists only other models, the old size is dropped with a warning.

- **Budget:** the window minus a quarter of it, at most 16k, which is kept for the reply. `--context` sets a lower cap.
- **Counting:** the provider's own count for what it has seen, plus an estimate on the high side (3 bytes a token) for what is new.
- **Large results:** a tool result keeps its start and end when it's too long: about a quarter of the budget for one, and half for all of them together.
- **Compaction:** the old conversation is replaced by facts the program recorded itself (the task, files changed, commands run, git status) and the latest messages. No model writes the summary.
- **Pictures:** each counts as about 2,000 tokens until the provider has counted it. Compaction keeps those of the latest message that had any.

A long conversation is sent whole at each step, so a very large window costs more.

## Recovery

| What happens | What it does |
|---|---|
| rate limit, timeout, server error, lost connection | retries after 1, 2, 4 seconds; up to 32 seconds, about a minute in all, once work is under way |
| wrong key, unknown model, bad certificate | ends the turn and says why |
| three hard failures in a row | stops asking for a minute |
| too long for the model | learns the limit, compacts, tries again |

## Records

Each turn is written to `~/.hemogoblin/runs` as it happens, which is what `/replay` plays and the HTML report shows. The receipt and `/rewind` use the files as they were before and after each tool, including shell commands, so they don't depend on what the model says it did.

## Source map

| File | Contents |
|---|---|
| `main.blood`, `cli.blood` | start-up; flags, `--print`, `--doctor` |
| `types.blood` | shared types and the `Hub` and `Llm` services (`Mcp` is in `mcp.blood`) |
| `llm.blood`, `window.blood` | requests and streaming through curl; how much a model holds |
| `auth.blood`, `signin.blood` | providers and saved keys; the sign-in screens and model list |
| `agent.blood`, `team.blood` | the loop, and the team pipeline |
| `image.blood` | pictures from the clipboard and dropped files |
| `tools.blood`, `proc.blood`, `risk.blood` | tools, running commands, risk rules |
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
