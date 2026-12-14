# Eng. Nida Al-Shafi SOC Academy · v2

A professional, single-page training platform for the **Cybersecurity Bootcamp for Sectoral Incident Response Teams**: 200 contact hours across 8 domains, 59 modules and 413 syllabus topics, with hands-on SOC labs linked to every module where they fit.

| Domain | Hours | Modules |
|---|---|---|
| 01 Incident Handling | 30 | 8 |
| 02 Network Security Fundamentals | 30 | 15 + Appendices A–C |
| 03 Offensive Security | 32 | 15 |
| 04 Defensive Security | 40 | 6 |
| 05 Threat Intelligence | 18 | 6 |
| 06 IoT and OT Security | 16 | 1 |
| 07 AI Risk Management | 10 | 1 |
| 08 Governance, Risk and Compliance (ISO/IEC 27001) | 24 | 4 |

## What the platform does
- **Docs-style layout**: fixed sidebar with every domain and module, progress per domain, breadcrumbs, numbered sections.
- **Domain pages**: description, duration, a checklist of every syllabus topic, and a **Connected labs & lessons** panel for each module.
- **Hands-on lab track**: the 11 labs from [SOC Foundations](https://yousefelshetry.github.io/SOC-Foundations/) (by Yousef Elshetry, CC BY-NC-SA 4.0), each showing which modules use it, plus the course range and practice platforms per domain. Links open the lab directly (`#lab0` to `#lab10`) or the companion lesson (`#l1-objectives` to `#l21-objectives`). The academy links to that course; it does not copy it.
- **Progress & hours**: topic ticks, lab completion and hours attended per domain, saved in the learner's browser, with CSV export.
- **Search**: press `/` to search every domain, module, topic, lab and platform.
- Works on mobile, prints cleanly and works offline when opened from disk.

## Editing the content
All content lives in `course-data.json`. When the site is served from GitHub Pages it loads that file, so edits there go live on the next commit. A copy is embedded in `index.html` as a fallback for opening the file directly from disk; it can be refreshed from the JSON when you next rebuild.

Each module has:
- `topics`: `{ "code": "2.4", "title": "..." }`
- `labs`: SOC Foundations lab numbers (0–10)
- `lessons`: SOC Foundations lesson numbers (1–21)

Each domain has `platforms`: external practice sites `{ name, what, url }`.

## Publish to GitHub Pages
1. Upload `index.html`, `course-data.json` and `README.md` to the root of the repository (replacing the old files).
2. Commit.
3. Settings → Pages → Deploy from a branch → `main` → `/(root)` → Save.

## Safety
All offensive labs stay inside the authorised training range or explicitly approved platforms. Never scan or exploit production systems or public targets without written authorisation. OT/ICS activities use simulation only.
