# 🧠 Memory

> Canonical memory store for Ganesh. Read this first in any session.
> Durable facts live here; project detail lives in the relevant project note or in `1_Projects/`.

## 👤 About

- **Name:** Ganesh Nayak (GitHub: [@3132Ganesh](https://github.com/3132Ganesh))
- **Focus:** AI / data engineering and full-stack product building — he likes to move from idea to working software fast.
- **Tools he works in:** Obsidian (this vault), VS Code / Git, Windows 11, Chrome.
- **Style:** prefers concrete artifacts over abstract plans — build it, show it, then refine.

## 🗂 Projects

| Project | What it is | Status |
| :--- | :--- | :--- |
| **Mood-Aware** | Wellness & mood-tracking SaaS: gamified mood garden, 432Hz breathwork, voice journaling, sleep tracking, adaptive AI planning. React 18 + TypeScript + Vite + Tailwind, Node/Express, Drizzle, Supabase (Postgres). Deploy: Render. | Active / production — [[MoodAware_Documentation]] |
| **Verse Clock** | Minimalist Braun-style clock that shows an AI poem every minute; single self-contained HTML + PowerShell launcher/monitor (idle hide/show, app mode). | Active — see `Downloads/verse-clock.html` |
| **Recruit CRM (AI sourcing)** | Sourcing/recruiting automation work with n8n; included a SWOT and task improvement write-up. | Completed / reference |

## 🔑 Notes that keep re-coming up

- **Memory convention:** durable facts → this note. Anything task-specific → a note under the relevant folder. Nothing important should exist only in chat.
- **Repo/root warning:** the git root is the Windows home directory (`C:\Users\Ganeshnayak`), so never `git add .` / `git add -A` — stage explicit paths only.
- **Hardcoded paths:** several PowerShell scripts and docs assume `C:\Users\Ganeshnayak\Downloads\...` and the default Chrome path — keep those in sync when moving files.
- **Content caution:** the Verse Clock poem generation is deliberately offline (no API key in the client HTML); if live AI generation is revived, key handling must not be hardcoded into that file.

## 🧭 How memory is used

1. Session start: skim this note for context; read project notes only when the work touches them.
2. When something durable is learned (preference, decision, constraint, working relationship), add or update the relevant section here.
3. When a project completes or changes status, update its row and consider `4_Archives`.
4. This file is the index — link out, don't duplicate bulk detail.