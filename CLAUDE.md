# Germany Master's Programmes — DAAD Catalogue — Claude Instructions

Read AGENTS.md first. It contains the primary project rules, scope, sources and workflow.

## Project

Build an Excel database of every Master's programme listed by DAAD for Germany: `data/exports/Germany_All_Masters_Programmes_DAAD.xlsx`, in the 47-column Catalogue format of the Glovels reference workbook. No website, database server or API in the current project. (Folder name `Germany-MBA-Finder` is historical.)

## Sources

- DAAD: primary and exclusive discovery source.
- Official university websites: verification.
- Glovels: Excel format reference only — never access its site or extract, copy or match its programme records.
- Full source rules: `docs/SOURCE_POLICY.md`. Measure actual DAAD Master's results; never assume totals.

## Project priorities

1. Complete, evidenced DAAD Master's coverage.
2. Reliable values; blanks instead of guesses.
3. Transparent provenance (DAAD IDs, URLs, timestamps, verification).
4. Accurate duplicate detection without deletion.
5. A clean workbook matching the reference schema.

## Development behaviour

- Read relevant docs before starting; inspect files before changing them.
- Work in small, approved milestones (`docs/ROADMAP.md`); follow the stage instructions and prompts in `docs/DATA_PIPELINE.md`.
- Do not run full collection before an approved prototype.
- Keep raw, processed, review and export data separate.
- Update documentation and `docs/DEVELOPMENT_LOG.md` as work progresses.
- Ask before destructive or major changes. Report exactly what was implemented and tested.

## Token and Context Efficiency

- Keep responses concise and task-focused.
- Do not repeat project information already documented.
- Read only files relevant to the current task.
- Avoid loading entire directories or large files unnecessarily.
- Do not generate lengthy explanations unless requested.
- Prefer short summaries, tables and actionable instructions.
- Perform one milestone at a time.
- Do not explore unrelated technologies or features.
- Limit output to approximately 500 words unless the task requires more.
- For research, prioritize relevant evidence rather than collecting excessive information.
- Before ending a task, provide a short summary of changes, tests and next steps.
- Never sacrifice accuracy or necessary technical detail just to save tokens.

## Current project status

Stage 1 done; stage 2 (DAAD investigation) done, collection-method validation (prototype) awaiting approval. No collection, processing or workbook code exists. Do not assume functionality unless it is confirmed in the repository.

## Required completion report

After each task, report:

- Summary
- Files created or modified
- Commands executed
- Tests and results
- Issues or limitations
- Recommended next milestone

Do not start a new milestone unless requested.
