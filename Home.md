# agy-open: README vs Codebase Comparison

## 1. Fully Implemented Features

- <strong style="color: #0d7377;">Authentication & OAuth:</strong> Google consumer OAuth flow (`agy login`).
- <strong style="color: #0d7377;">Model Transport & Discovery:</strong> Antigravity-compatible model discovery and `v1internal` transport.
- <strong style="color: #0d7377;">Terminal UI (TUI):</strong> Interactive UI, scrollable viewport (PageUp/PageDown, Shift+Arrow, mouse wheel), streaming responses, typeahead slash-commands.
- <strong style="color: #0d7377;">Workspace Tools:</strong> `list_files`, `read_file`, `search`, `write_file`, `edit_file`, and `shell` with permission approval controls.
- <strong style="color: #0d7377;">Modes:</strong> Interactive TUI mode, headless/one-shot mode (`agy -p`).
- <strong style="color: #0d7377;">Installation:</strong> User-local installation via `install.sh` under `~/.local/bin`.

## 2. Unimplemented / Stubbed Features (Acknowledged in README)

- <strong style="color: #b71c1c;">Browser Research:</strong> Automated browser-based web searching/scraping services.
- <strong style="color: #b71c1c;">Scheduled Tasks:</strong> Background task scheduling and execution engine.
- <strong style="color: #b71c1c;">Full Plugin / MCP Managers:</strong> Advanced plugin loading and Model Context Protocol (MCP) server managers.

*Note:* Slash commands for these unimplemented features remain available for completion in the TUI, but return a message stating that the local capability is unavailable.
