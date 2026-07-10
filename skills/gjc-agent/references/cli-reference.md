# gjc CLI reference (v0.9.0)

Condensed from `gjc --help` plus locally verified behavior. For subcommand details run `gjc <command> --help`.

## Contents
- [Synopsis](#synopsis)
- [All flags](#all-flags)
- [Subcommands](#subcommands)
- [Built-in tools](#built-in-tools)
- [--mode json event stream](#--mode-json-event-stream)
- [Environment variables](#environment-variables)
- [Verified behaviors](#verified-behaviors)

## Synopsis

```
gjc [MESSAGES...] [FLAGS]
```

`MESSAGES` are sent as the initial user message. Arguments prefixed with `@` are file attachments (text or images) and must be separate arguments: `gjc -p @notes.md @shot.png "What is this?"`.

## All flags

| flag | description |
|---|---|
| `-p, --print` | Non-interactive: process prompt, print final answer, exit |
| `-c, --continue` | Continue previous (most recent) session |
| `-r, --resume=<v>` | Resume session by ID prefix, path, or picker if omitted |
| `--no-session` | Don't save session (ephemeral) |
| `--session-dir=<v>` | Directory for session storage and lookup |
| `--model=<v>` | Model, fuzzy match: `opus`, `gpt-5.2`, `openai/gpt-5.2` |
| `--smol=<v>` / `--slow=<v>` / `--plan=<v>` | Fast / reasoning / planning model overrides |
| `--mpreset=<v>` [`--default`] | Activate model profile preset (persist with `--default`) |
| `--provider=<v>` | Legacy provider selection; prefer `--model` |
| `--api-key=<v>` | API key (defaults to env vars) |
| `--system-prompt=<v>` | Replace system prompt (text or file) |
| `--append-system-prompt=<v>` | Append text or file contents to system prompt |
| `--mode=<v>` | Output mode: `text` (default), `json`, `rpc`, `acp`, `rpc-ui`, `bridge` |
| `--thinking=<v>` | Thinking level: `ultra`, `high`, `medium`, `low` |
| `--tools=<v>` | Comma-separated tool allowlist (default: all) |
| `--no-tools` | Disable all built-in tools |
| `--no-lsp` | Disable LSP tools, formatting, diagnostics |
| `--no-pty` | Disable PTY-based interactive bash |
| `--no-skills` / `--skills=<globs>` | Disable / filter gjc's own skill discovery |
| `--no-rules` | Disable rules discovery |
| `--no-extensions` / `-e, --extension=<file>` / `--hook=<file>` | Extension/hook loading |
| `--models=<v>` | Comma-separated patterns for Alt+N model cycling (interactive) |
| `--list-models=<v>` | List available models (optional fuzzy search) |
| `--export=<session.jsonl>` | Export a session file to HTML and exit |
| `--allow-home` | Allow starting in `~` without auto-switching to temp dir |
| `--tmux` / `--worktree` | Interactive startup in tmux / sibling git worktree |
| `--no-title` | Disable title auto-generation |

## Subcommands

| command | purpose |
|---|---|
| `gjc launch` | Explicit launch/session workflow |
| `gjc setup` | Install defaults or optional deps (e.g. `gjc setup python`) |
| `gjc session` | List/inspect/create/remove/attach sessions |
| `gjc state` | Inspect or manage persisted state |
| `gjc harness` / `gjc coordinator` | Harness control-plane / coordination helpers |
| `gjc team` | tmux-backed multi-worker execution |
| `gjc ultragoal` | Durable goal execution workflow |
| `gjc ralplan` | Consensus planning workflow |
| `gjc deep-interview` | Requirements interview workflow |
| `gjc skills list\|read <name> [--json]` | Embedded workflow skills: `deep-interview`, `ralplan`, `team`, `ultragoal` |
| `gjc config list\|get\|set\|reset\|path` | Configuration (`--json`, `--show-secrets`) |
| `gjc stats` | Token/cost/request usage statistics |
| `gjc notify` / `gjc daemon` | Notifications / background daemon |
| `gjc mcp` / `gjc mcp-serve` | MCP registrations / serve MCP endpoint |
| `gjc web-search` (alias `q`) | Web search from CLI |
| `gjc rlm` | Research/REPL mode |
| `gjc update` / `gjc plugin` / `gjc migrate` / `gjc gc` | Maintenance |

## Built-in tools

Default-enabled: `read`, `bash`, `edit`, `write`, `grep`, `find`, `lsp`, `notebook`, `browser` (Puppeteer), `task` (sub-agents), `todo_write`, `web_search`. Requires setup: `python`. Interactive-only: `ask`.

Read-only combo for analysis tasks: `--tools read,grep,find,lsp`.

## --mode json event stream

JSONL, one event per line. Order: `session` (has `id`, `cwd`) → `agent_start` → `turn_start` → repeated `message_start` / `message_update` / `message_end` → `turn_end` → `agent_end` (contains full message array).

- Final answer text: `message_update` with `assistantMessageEvent.type == "text_end"` → `content`, or the last assistant `message_end`.
- Includes injected context messages (`role: "custom"`, `customType: "volatile-project-context"` with workspace tree), thinking blocks, and token/cost usage per assistant message.
- Very verbose (40KB+ for a trivial prompt) — prefer default text mode; use json only when session id or usage data must be captured programmatically.

## Environment variables

Providers: `ANTHROPIC_API_KEY`, `ANTHROPIC_OAUTH_TOKEN`, `OPENAI_API_KEY`, `GEMINI_API_KEY`, `GITHUB_TOKEN` (Copilot), `AZURE_OPENAI_API_KEY`, `GROQ_API_KEY`, `CEREBRAS_API_KEY`, `XAI_API_KEY`, `OPENROUTER_API_KEY`, `MISTRAL_API_KEY`, `ZAI_API_KEY`, `MINIMAX_API_KEY`, `CURSOR_ACCESS_TOKEN`, `AI_GATEWAY_API_KEY`, AWS Bedrock via `AWS_PROFILE`, Vertex via `GOOGLE_CLOUD_PROJECT`.

Search: `EXA_API_KEY`, `BRAVE_API_KEY`, `PERPLEXITY_API_KEY`, `TAVILY_API_KEY`, `ANTHROPIC_SEARCH_API_KEY`.

Config: `GJC_CODING_AGENT_DIR` (session storage, default `~/.gjc/agent`), `GJC_SMOL_MODEL`, `GJC_SLOW_MODEL`, `GJC_PLAN_MODEL`, `GJC_NO_PTY`.

## Verified behaviors

Tested on Windows 11, gjc v0.9.0 (`~/.bun/bin/gjc.exe`), from both Git Bash and PowerShell:

- `gjc -p "prompt"` prints only the final answer text; exit 0.
- Errors (e.g. attachment file not found) → exit 1, message on stderr.
- stdin piping is ignored: `echo "..." | gjc -p` exits with no output. Prompt must be an argument.
- `@file` inside the prompt string fails (whole string treated as path); as a separate argument it works.
- Tools run auto-approved in `-p` mode (bash execution confirmed) — gjc can modify the working tree.
- Sessions persist by default; `gjc -p -c "..."` successfully recalled facts from the previous `-p` run.
- Default model comes from gjc config `modelRoles` (check with `gjc config list`).
