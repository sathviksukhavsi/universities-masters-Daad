# PRD (generation prompt → `docs/PRD.md`)

Read AGENTS.md, CLAUDE.md and context/. Create or refresh docs/PRD.md.

Objective: a comprehensive Excel database of every DAAD-listed Master's programme in Germany — `data/exports/Germany_All_Masters_Programmes_DAAD.xlsx`.

Cover:
1. Objective and deliverable.
2. Problem (no complete structured DAAD export; free-text details need verification).
3. Users (project team; not a public website).
4. Requirements: coverage and completeness evidence; workbook format (reference `Catalogue` sheet, 47 columns, same names and order, one programme per row, DAAD columns appended, filters and frozen header); data integrity; verification.
5. Non-goals: website, API, database server, Glovels extraction or matching, applicant eligibility.
6. Measurable acceptance criteria.
7. Risks and mitigations.
8. Open decisions.

Do not invent data or counts beyond documented evidence. Report unresolved decisions and stop.
