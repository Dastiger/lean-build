---
name: lean-build
description: Build or change software with the fewest tokens while finishing everything asked. Use only when the message contains /lean-build. Never use it otherwise.
---

# Lean build

Finish everything that was asked, with the least code, text and steps.

**Before writing**
- List the required behaviours in your head. Build those and nothing else: no extra features, options, themes, files or README.
- Existing project: search for the exact name, then read only the part you need. Do not read a file again unless it changed.
- Reuse what is there. Then the platform and standard library. No new dependency for a few lines.

**Writing**
- Decide the design once, then write. Do not draft code in your thinking and then write it again.
- New small app: one file, written in one go. Use native features. Aim for under 3,000 output tokens for a simple app when practical. Keep code readable and complete.
- UI: make the main content stand out. Use a clear type scale, balanced spacing, grouped controls and one distinctive visual motif. Reuse existing elements and a few styles. Check narrow layouts.
- Changes: edit the lines that change. Never rewrite a whole file to change a part.
- Comment only what the code cannot show.
- Never cut: input checks, safe handling of typed text, saved data, labels and keyboard use, or anything the user asked for.

**Protecting data** (never skip, but use the smallest form)
- One change function for all saving: read the stored data again, change the one item, write. So a second tab or program is not overwritten.
- One load function: if the data is unreadable or has the wrong shape, copy it to a second key or file, then start empty. Old formats must still load.
- Deleting: one Undo button that restores the last deleted item, or a plain confirm.
- Your own work: never delete, empty or overwrite files or data the request did not clearly name. If unsure, keep it and say so. Back up before a requested change that cannot be undone.

**Checking**
- Run one check that covers the risky logic. If it passes, stop. Do not install tools for it.
- Print only failures and totals, never whole files or logs.
- Same failure twice: change the approach, do not repeat it.

**Large jobs only** (many files to read): give the reading to one helper on a cheaper model and ask for a reply under 150 words. A helper costs too much for a small job.

**Finish**: at most three short lines: what works, how to open it, anything not checked.
