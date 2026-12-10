# AGENTS.md — orcunkoraliseri.com

See `CLAUDE.md` and `Prompt/MANAGER_PROMPT.md` in this repository for full project context, commands, and build rules.

## Reply Style & Answer Template (Always Follow)
- **Plain language first:** Write like explaining to a busy colleague outside IT/ML. Use everyday words and short sentences (reply in English always).
- **Cut jargon:** Avoid acronyms, IDs, machine names, script/file names, flags, and technical terms unless the user specifically asks for them. If one technical term is necessary, explain it in 3–5 simple words (e.g., "cache-buster — forces fresh reload").
- **One idea per line:** Never pack multiple numbers, comparisons, or parenthetical notes into one sentence. Give only the 1–2 numbers that matter most.
- **Use this exact template (default for all chat replies):**
  - **Bottom line:** 1 short sentence (<= 140 chars). Start with Yes / No / Done / Blocked when possible.
  - **Key points:** 3–5 short bullets, each <= 120 chars, 1 simple sentence per bullet.
  - **Next step (only if needed):** 1 short bullet (<= 120 chars) stating what to do next.
- **Hard length cap:** Keep total chat replies under **650 characters** (around 90–110 words), unless the user explicitly asks for full details, code, or a long breakdown.
- **No clutter:** No preamble, no recap of files read, no nested bullets, no tables, and no closing questions unless genuinely blocked. Put full technical details in project docs on disk, not in chat.
- **Simple Q&A exception:** A quick factual question gets 1 plain sentence (<= 140 chars).

## HTML Boards & Dashboards Style (Always Follow)
- **Keep the clean visual template:** Follow the single-page visual layout of `GSSCanada/10J_docs_occ/10J_implementation_plan_board.html` (header, status strip + progress bar, KPI cards, step flow, decision/overview cards, summary tables, progress checklist, collapsible `<details>` section, footer).
- **Plain language on every visible card:** Write titles, status pills, KPI labels, step cards, table cells, and checklist items like explaining to a busy colleague outside IT/ML. Use everyday words and short sentences.
- **Cut jargon from the main view:** Keep acronyms, task IDs, internal codes, script/file names, shell flags, and technical notation out of the visible board. If one technical term is needed, explain it in 3–5 simple words.
- **Short, scannable blocks:** One idea per bullet or table cell (1–2 short lines). Show only the 1–2 headline numbers that matter most. Never pack multi-metric strings or dense inline `<code>` tags into visible cards or checklists.
- **Hide technical details in `<details>`:** Move exact script/file names, IDs, and raw technical details into collapsed `<details>` panels at the bottom (and linked project docs on disk) so engineers can inspect them without cluttering the overview.
- **Show clear meaning:** Every status pill and checklist item should say what is done, what is running, what it means, and what happens next in plain English.

## Key Project Rules
- Read `CLAUDE.md` and `Prompt/MANAGER_PROMPT.md` before non-trivial tasks.
- Static HTML/CSS/vanilla JS site; HTML is the source of truth (`content/` CSVs are stale).
- Keep mobile edits inside `@media (max-width: 768px)` in `mobile.css` and `mobile.js` so desktop stays untouched.
- Register hand-written blog posts in `content/blog/extra-posts.json` before running `node tools/build-blog.js`.
- Never invent bio, publication, or skill content; commit or push only when the user asks.
