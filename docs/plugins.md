# Plugins

[README](../README.md) · [Usage](usage.md) · [How it works](how-it-works.md) · **Plugins** · [Safety](safety.md)

Hemogoblin uses the plugins you already installed with Claude Code, Codex and Pi, where those programs keep them and with their on/off settings. It also reads your loose skills, commands and agents in `~/.claude`, `~/.codex`, `~/.pi/agent`, `~/.agents/skills` and `~/.hemogoblin`, and the ones in the project. To add a plugin by hand, put its folder in `~/.hemogoblin/plugins`.

| Part | Claude Code | Codex | Pi | How it works here |
|---|---|---|---|---|
| Skills | yes | yes | yes | the model loads them when they fit, or type `/name` |
| Commands and prompts | yes | yes | yes | type `/name arguments`; `` !`command` `` marks run like any other command |
| Agents | yes | | | the model hands them tasks with `run_agent` |
| Hooks | yes | yes | | command hooks for session start and end, prompt, before and after a tool, compaction, agent start and stop |
| MCP servers | yes | yes | | programs over stdio, and HTTP with a key from the plugin's settings |

## Allowing code

`/plugins` lists them all. Skills, commands and agents work at once. Hooks and MCP servers are programs that run **outside the sandbox with your account's access**, so they stay off until you open the plugin there, see what it would run, and allow it. That yes covers the files as they are: after an update you are asked again. Packages inside a plugin's `node_modules` or `.venv` are not part of that check, and neither is what a server downloads when it starts, as with `npx`.

- A hook can block a call, change it, or make it ask you. It cannot skip an approval, even if it answers "allow".
- MCP calls ask first; "allow this tool for the session" covers later ones.
- Hooks and servers do not get your API keys. A server's settings can name a variable, such as `${GITHUB_TOKEN}`; the dialog shows which.
- Plugins inside the project, or anywhere else the sandbox can write, cannot have their code allowed.

## What doesn't work

- Pi extensions, OpenCode plugins and Claude Code mods, which are TypeScript that runs inside those programs.
- Servers that need a browser sign-in.
- HTTP, prompt and agent hooks.
- Language servers, output styles and themes.
- Codex's bundled plugins, which drive its own app.

A project's own `.mcp.json` and the hooks in your settings files are not read, only those of plugins.
