---
name: session
description: Start a learning session sized to the time available. Use when the user types /session, optionally with minutes (e.g. "/session 30"), or says they want to start today's study.
---

# Start a learning session

1. Read `PROGRESS.md` (current unit, confusions to revisit) and the matching section of `PLAN.md`. Skim the most recent file in `journal/` if one exists.
2. Time available = the argument in minutes (default 45). Fit units by size: `[S]` 15–30, `[M]` about 45, `[L]` about 90. If an `[L]` unit doesn't fit, split it and say where it stops today.
3. If there's an item under "Confusions to revisit", open with a 2-minute recap of it.
4. State in 3 lines: **today's goal**, **what "done" means** (a file, a test, or a measured number), and **which running topic** (🧰 📏 🧩) it advances.
5. Teach following CLAUDE.md: short concept → minimal example → I write the code → you review. Ask 1–2 check questions before moving on.
6. Keep track of time. With about 5 minutes left, suggest `/wrap-up`.

Don't write the full implementation for me unless I explicitly ask.
