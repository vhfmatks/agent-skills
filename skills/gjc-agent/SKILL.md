---
name: gjc-agent
description: Delegate coding and analysis tasks to the gjc (gajae-code) CLI as a non-interactive background agent via "gjc -p". gjc is a standalone coding agent with its own tools (bash/edit/write/read/grep/browser) that runs autonomously and prints only the final answer. Use when the user asks to run gjc, delegate work to gjc/가재코드, get a second opinion or cross-check from another model, run a task in parallel with an external agent, or continue a previous gjc session. Triggers - "gjc", "가재코드", "gajae", "gjc로 실행", "gjc에게 시켜", "gjc한테 물어봐", "delegate to gjc", "second opinion".
---

# GJC Agent — delegate to gajae-code

`gjc -p "<prompt>"` runs the gajae-code agent non-interactively: it processes the prompt (executing its own tools with auto-approval — it CAN edit files and run commands in the cwd) and prints only the final answer text to stdout, then exits. Exit code 0 on success, 1 on error (message on stderr).

## Invocation rules (verified behavior)

- Pass the prompt as a CLI argument. **stdin piping is NOT supported** — piped input produces no output.
- Attach files as **separate** `@path` arguments before the prompt: `gjc -p "@src/main.ts" "Review this file"`. Never embed `@path` inside the prompt string — the whole string gets parsed as a file path and fails with exit 1. Always quote `@path` (in PowerShell `@` is special).
- Default text mode prints only the final answer — ideal for capture. Avoid `--mode json` (verbose JSONL event stream, 40KB+ even for trivial prompts) unless per-event data is needed.
- gjc auto-injects a workspace tree of the cwd into its context, so launch it from the directory the task concerns.
- gjc receives NO conversation context. Write self-contained prompts: file paths, constraints, acceptance criteria, expected output format.
- Long prompts: write to a file and attach via `@file` instead of a huge CLI argument (Windows ~8k char command-line limit).

## Background execution (primary pattern)

Run gjc through the Bash tool with `run_in_background: true` — a completion notification arrives automatically; do not poll.

```bash
gjc -p "Analyze the failing tests under client/tests, identify root causes, and list concrete fixes. Do not modify files." --no-session --tools read,grep,find,lsp
```

- Use background for anything nontrivial — tool-using runs take minutes.
- Foreground is fine for quick one-shot questions; set timeout ≥ 120000 (max 600000).
- Parallel agents: launch multiple background calls, each with `--no-session` (or a distinct `--session-dir`) so they don't interfere.
- When the run finishes, relay gjc's output to the user. On exit 1, read stderr for the error.
- If gjc was allowed to edit files, verify its changes afterwards (git diff, run tests) before reporting success.

## Sessions and multi-turn

Sessions are saved by default under `~/.gjc/agent/sessions`.

| goal | command |
|---|---|
| One-shot (default, always for parallel runs) | `gjc -p "..." --no-session` |
| Start a task expecting follow-ups | `gjc -p "..."` (session saved) |
| Continue the **most recent** session | `gjc -p -c "follow-up"` |
| Resume a specific session | `gjc -p -r <id-prefix> "follow-up"` |
| Isolated multi-turn (safe with parallelism) | add `--session-dir <dir>` to every call |

`-c` picks the most recent session globally — never combine it with concurrent gjc runs.

## Key flags

| flag | purpose |
|---|---|
| `--model <fuzzy>` | model selection, e.g. `--model opus`, `--model gpt-5.2` |
| `--thinking low\|medium\|high\|ultra` | reasoning effort |
| `--tools read,grep,find,lsp` | read-only analysis (no file edits / command execution) |
| `--no-tools` | pure LLM answer, no tools at all |
| `--system-prompt <text\|file>` / `--append-system-prompt` | override / extend system prompt |
| `--no-session` | ephemeral run, nothing persisted |

Full flag, command, and environment-variable reference: [references/cli-reference.md](references/cli-reference.md)

## Recipes

**Second opinion on changes (read-only):**
```bash
git diff > "$SCRATCHPAD/review.patch"
gjc -p "@$SCRATCHPAD/review.patch" "Review this diff for bugs, missed edge cases, and simpler alternatives. Be specific with file:line references." --no-session --tools read,grep,find
```

**Delegated implementation (background, file edits allowed):**
```bash
gjc -p "In this repo, implement X. Constraints: ... Acceptance: tests in client/tests pass via 'npx vitest run'. Report what you changed."
```
Run with `run_in_background: true`, then verify the resulting diff and tests yourself.

**Multi-turn investigation:**
```bash
gjc -p "Investigate why the overlay window flickers on drag. Summarize findings."   # session saved
gjc -p -c "Now propose the minimal fix for finding #2."
```

**Usage/cost check:** `gjc stats`
