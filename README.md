# claude-code-skill-nikki

[Claude Code](https://docs.anthropic.com/en/docs/claude-code) の custom skill（スラッシュコマンド）です。
その日の会話内容から日報を自動生成し、[esa](https://esa.io/) に投稿します。

## Why?

Claude Code との1日の会話には、やったこと・考えたこと・学んだことが詰まっています。
でも会話は流れていくので、振り返りが難しい。

この skill を使うと、1日の終わりに `/nikki` と打つだけで、会話内容から日報を自動生成して esa に投稿できます。

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code)
- [esa MCP server](https://github.com/esaio/esa-mcp-server) が設定済みであること

## Install

`SKILL.md` を Claude Code の skills ディレクトリにコピーしてください。

### Personal skill（全プロジェクト共通）

```bash
mkdir -p ~/.claude/skills/nikki
cp SKILL.md ~/.claude/skills/nikki/SKILL.md
```

### Project skill（特定プロジェクトのみ）

```bash
mkdir -p .claude/skills/nikki
cp SKILL.md .claude/skills/nikki/SKILL.md
```

## Usage

```
/nikki [team_name] [category] [title_hint]
```

### Examples

```bash
# Default: your team, 日報/ category, auto-generated title
/nikki

# Specify title
/nikki グリッチの日

# Post to a specific team with custom category
/nikki myteam 開発日誌

# Full specification
/nikki myteam 開発日誌 リファクタの日
```

### What gets generated

```markdown
## やったこと
- タスク完了、コーディング、作業など

## 考えたこと・学んだこと
- 技術的な気づき、発見など

## 出来事・雑談
- 印象的だった出来事

## 明日やること
- わかる範囲で

## ひとこと
その日の感想を1〜2文で。
```

## Configuration

By default, the skill posts to the `taea` team on esa. To change your default team, edit the `SKILL.md` file and replace `taea` with your team name.

## Notes

- Posts are created as **WIP** so you can review before shipping
- The scope of each report is from the **last `/nikki` invocation to now** (not midnight-based), which works well for irregular schedules
- When posting to your private esa, personal topics are included. When posting to a team esa, only work-related content is included
- Titles are auto-generated to capture the essence of the day, or you can specify your own

## License

MIT
