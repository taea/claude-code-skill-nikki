# CLAUDE.md

This file provides guidance for AI assistants working on this repository.

## Project Overview

**claude-code-skill-nikki** is a custom Claude Code skill (`/nikki`) that analyzes daily conversation history and auto-generates Japanese daily progress reports (日報), then posts them to [esa](https://esa.io/) via MCP.

The entire skill is implemented in a single file: `SKILL.md`.

## Repository Structure

```
claude-code-skill-nikki/
├── SKILL.md     # The skill definition — the core of this project
├── README.md    # Public documentation (in Japanese)
├── LICENSE      # MIT License
└── CLAUDE.md    # This file
```

There is no build system, package manager, test suite, or compiled code. This is a markdown-only project.

## The Skill File (SKILL.md)

`SKILL.md` uses Claude Code's skill format with a YAML frontmatter header:

```yaml
---
name: nikki
description: <Japanese description shown in /help>
disable-model-invocation: true
allowed-tools: Bash, Read, Write, Edit
argument-hint: [team_name] [category] [title_hint]
---
```

Key frontmatter fields:
- `name`: The slash command name (`/nikki`)
- `disable-model-invocation: true`: The skill runs instructions directly without a new model call
- `allowed-tools`: Tools the skill is permitted to use
- `argument-hint`: Shown to users in autocomplete

The body of `SKILL.md` is the full natural-language instruction set that Claude follows when `/nikki` is invoked.

## Skill Behavior

### Argument Parsing

| Invocation | Team | Category | Title |
|---|---|---|---|
| `/nikki` | `taea` | `日報` | auto-generated |
| `/nikki グリッチの日` | `taea` | `日報` | `グリッチの日` |
| `/nikki myteam 開発日誌` | `myteam` | `開発日誌` | auto-generated |
| `/nikki myteam 開発日誌 リファクタの日` | `myteam` | `開発日誌` | `リファクタの日` |

Argument detection heuristic (from SKILL.md lines 18–20):
- If `$0` contains `/` or looks like a category → treat as title hint (1-arg pattern)
- If `$0` is short alphanumeric (team-like) and `$1` exists → treat as team + category

### Report Structure

The generated markdown always follows this structure:

```markdown
## やったこと
- (completed tasks, coding, work)

## 考えたこと・学んだこと
- (technical insights, learnings)

## 出来事・雑談
- (notable events, if any)

## 明日やること
- (next tasks, as known)

## ひとこと
(1–2 sentence personal reflection, matching user's tone)
```

### Posting via MCP

The skill posts using `mcp__esa__esa_create_post` with:
- `teamName`: specified or `taea`
- `name`: `category/YYYY/MM/DD/title`
- `wip: true` (always WIP so users review before shipping)

### Scope

Report covers from **last `/nikki` invocation to now** — not midnight-based, accommodating irregular schedules.

### Privacy

- `taea.esa.io` is a private personal esa → personal content is OK
- Other team esas → work-related content only

## Development Conventions

### Making Changes to SKILL.md

- The instruction body is in Japanese — keep it Japanese
- Maintain the casual, concise tone throughout
- The default team name is `taea` (lines 13, 25, 63) — document clearly if changing
- Keep reports readable and not overly long ("長くなりすぎないように")
- Preserve the WIP-first posting behavior

### README.md

- Written in Japanese (with some English section headers)
- Reflects the public-facing documentation
- Keep in sync with any behavior changes in SKILL.md

### No Code Files

Do not add JavaScript, TypeScript, shell scripts, or any compiled/interpreted code files unless there is a very strong reason. This project's simplicity is intentional.

## Installation (for reference)

Users install by copying `SKILL.md` into Claude Code's skills directory:

```bash
# Personal (all projects)
mkdir -p ~/.claude/skills/nikki
cp SKILL.md ~/.claude/skills/nikki/SKILL.md

# Project-specific
mkdir -p .claude/skills/nikki
cp SKILL.md .claude/skills/nikki/SKILL.md
```

## Dependencies

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) — runtime
- [esa MCP server](https://github.com/esaio/esa-mcp-server) — must be configured by the user; the skill calls `mcp__esa__esa_create_post`

## Git Workflow

- Default branch: `main`
- No CI/CD pipelines
- Commits should be descriptive and in English
- No automated tests to run before committing
