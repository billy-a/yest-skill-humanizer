# Yest Humanizer

A lightweight AI agent skill that makes AI-sounding text read like a person wrote it. Built for Indonesian and bilingual (Bahasa Indonesia + English) writing.

Ini versi sederhana dari humanizer. Dibuat supaya gampang dipakai, dan supaya tulisan Bahasa Indonesia tidak terdengar kaku seperti robot atau template.

## Who It Is For

- Anyone writing in Bahasa Indonesia (or mixing Indonesian + English) who wants AI drafts to sound natural and direct.
- Teams and solo builders using AI coding/writing agents who want reliable prose cleanup without changing a single fact.

Untuk kamu yang menulis dalam Bahasa Indonesia, lalu ingin hasilnya terdengar seperti orang biasa bicara, bukan seperti template AI.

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
| **Antigravity (`agy`) / Universal** | `.agents/skills/yest-humanizer/` | `~/.gemini/config/skills/yest-humanizer/` |
| **Claude Code** | `.claude/skills/yest-humanizer/` | `~/.claude/skills/yest-humanizer/` |
| **Cursor** | `.cursor/skills/yest-humanizer/` | `~/.cursor/skills/yest-humanizer/` |
| **Other Agents** | Reference `SKILL.md` in your prompt | Paste or load `SKILL.md` directly |

## How to Use (3 Steps)

1. Load or reference `SKILL.md` in your agent.
2. Paste your text or point the agent at a file.
3. Ask the agent to humanize it using `yest-humanizer`—every fact, name, number, date, and link stays unchanged.

Cara pakai: pasang skill ini (atau baca `SKILL.md`), lalu tempel teks kamu atau tunjuk file yang mau diperbaiki. Ikuti 7 aturan di dalam `SKILL.md`.

## Files

- `SKILL.md` — The 7 core rules with Bahasa Indonesia and English before/after examples.
- `examples.md` — Additional Bahasa Indonesia before/after rewrites.
- `LICENSE` — MIT License.

## What It Does Not Do

- It does not change what you said—no added facts, no removed facts. It only improves how the text reads.
- It does not try to game AI detectors. It simply makes writing clearer and easier to read.

## Credit

Inspired by and simplified from [blader/humanizer](https://github.com/blader/humanizer) (MIT License). That skill has 26 rules; this version distills the 7 rules that matter most for Indonesian writing.

## License

MIT © [Billy](https://github.com/billy-a)