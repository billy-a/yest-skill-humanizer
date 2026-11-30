# Yest Humanizer

A lightweight AI agent skill that makes writing sound like a real person wrote it. Built for Bahasa Indonesia and bilingual (Indonesian + English) text.

Ini versi sederhana dari humanizer. Dibuat supaya gampang dipakai untuk caption sosmed, komentar, chat, email, UI copy, atau artikel supaya tidak terdengar kaku seperti robot atau template.

## Who It Is For

- Anyone writing or editing in Bahasa Indonesia (or mixing Indonesian + English) who wants drafts to sound natural and direct.
- Builders, writers, and teams using AI agents for social posts, comments, UI micro-copy, or docs without changing a single fact.

Untuk kamu yang menulis dalam Bahasa Indonesia atau Inggris, lalu ingin hasilnya terdengar seperti orang biasa bicara, bukan seperti template AI.

## Install

Works across AI agents that support the open `SKILL.md` Agent Skills standard (Antigravity, Claude Code, Cursor, Codex, Windsurf, OpenCode, and more).

### Universal CLI (recommended)

```bash
npx skills add billy-a/yest-skill-humanizer
```

### Manual Install by Agent

Clone or download this repository into your agent's skills directory:

| Agent | Workspace Path | Global Path |
| --- | --- | --- |
| **Antigravity (`agy`) / Universal** | `.agents/skills/yest-humanizer/` | `~/.agents/skills/yest-humanizer/` |
| **Claude Code** | `.claude/skills/yest-humanizer/` | `~/.claude/skills/yest-humanizer/` |
| **Cursor** | `.cursor/skills/yest-humanizer/` | `~/.cursor/skills/yest-humanizer/` |
| **Other Agents** | Reference `SKILL.md` in your prompt | Paste or load `SKILL.md` directly |

## How to Use (3 Steps)

1. Install this skill (or reference `SKILL.md` in your agent).
2. Paste your draft, point to a file, or describe the short post or comment you want to write.
3. Ask the agent to write or humanize it with `yest-humanizer`. Every fact, name, number, date, and link stays unchanged.

Contoh prompt singkat:

- "Tulis ulang paragraf ini biar santai, pakai yest-humanizer."
- "Bikin caption Threads pendek tentang fitur baru ini pakai yest-humanizer."

## Files

- `SKILL.md`: The 7 general core rules plus a short section for social media captions and comments.
- `examples.md`: Before and after rewrites split into Part 1 (General: AI responses, docs, copy) and Part 2 (Social Media: captions and comments).
- `LICENSE`: MIT License.

## What It Does Not Do

- It does not change what you said. No added facts, no removed facts. It only improves how the text reads.
- It does not try to game AI detectors. It simply makes writing clearer and easier to read.
- It stays out of source code, JSON/YAML configs, and formal legal contracts.

## Credit

Inspired by and simplified from [blader/humanizer](https://github.com/blader/humanizer) (MIT License). That skill has 26 rules; this version keeps the 7 rules that matter most for Indonesian and bilingual writing.

## More Yest Skills

- [yest-skill-adapter](https://github.com/billy-a/yest-skill-adapter): Audits third-party Agent Skills for security and license rules, then shrinks and compiles them to fit your project stack and coding agent.
- [yest-skill-ui-blueprint](https://github.com/billy-a/yest-skill-ui-blueprint): Research-first per-app UI blueprints (`DESIGN.md` and `tokens.css`) with anti-slop and modern web guardrails.

## License

MIT © [Billy](https://github.com/billy-a)
