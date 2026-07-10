# agent-skills

Agent skills by [@vhfmatks](https://github.com/vhfmatks), installable with the [skills CLI](https://github.com/vercel-labs/skills).

## Install

```bash
# Install a skill into the current project (pick agent interactively)
npx skills add vhfmatks/agent-skills --skill gjc-agent

# Claude Code, user-wide (~/.claude/skills)
npx skills add vhfmatks/agent-skills --skill gjc-agent -a claude-code -g -y
```

## Skills

| skill | description |
|---|---|
| [gjc-agent](skills/gjc-agent/SKILL.md) | Delegate coding/analysis tasks to the [gjc (gajae-code)](https://github.com/Yeachan-Heo/gajae-code) CLI as a non-interactive background agent via `gjc -p`. Supports background execution, session continuation, file attachments, and read-only tool restriction. |

### Prerequisites

`gjc-agent` requires the gajae-code CLI on PATH:

```bash
bun install -g gajae-code
```
