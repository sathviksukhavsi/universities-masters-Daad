# Development Log

## 2026-12-02 — Repository reconciliation with GitHub `project-foundation`

**Done:** fetched `origin/project-foundation` (PR #1); attached the local workspace to that branch without overwriting files. Merged GitHub content into the more detailed local docs: project name "Germany Master's Programmes — DAAD Catalogue"; kept `docs/SOURCE_POLICY.md` as the single home of source rules (extended with DAAD access and contact-data rules); merged `docs/WORKFLOW.md` into `docs/DATA_PIPELINE.md` and removed it as a duplicate; added missing-data states, schema version and checklist to DATA_DICTIONARY; merged `.gitignore` (fixed the `logs/` rule that hid `data/logs/`). Condensed superseded log entries.
**Not committed (local only):** web-app placeholder folders (`backend/`, `frontend/`, `matching/`, `scraper/glovels/`, `tests/backend|frontend|matching/`) and the historical Glovels access investigation (`docs/research/GLOVELS_INVESTIGATION.md`, git-ignored).
**Not done:** no collection, no workbook, no installs.

## 2026-12-02 — Final scope: Excel database of all DAAD Master's programmes

**Decision (user):** deliverable is `data/exports/Germany_All_Masters_Programmes_DAAD.xlsx` with every DAAD-listed Master's programme. DAAD = exclusive discovery source; university sites = verification; Glovels = Excel format reference only (no extraction, comparison or matching). Web application deprioritised.
**Done:** inspected the reference workbook structure with Python stdlib (one sheet `Catalogue`, 47 columns, no AutoFilter/frozen panes/custom styles; SHA-256 recorded; no records copied). Rewrote AGENTS, CLAUDE, README, PRD, DATA_DICTIONARY (47-column mapping + DAAD columns), DATA_PIPELINE (6 stages with prompt/output/completion criteria), TECH_STACK, MATCHING_STRATEGY (now DAAD-internal duplicate detection), ROADMAP, context/*, prompts/*; added `prompts/workflow/01–06`.
**Open:** Master's rule + prototype approval; `field` vocabulary mapping; deadline applicant group; row `id` format.

## 2026-12-01 — DAAD source investigation

**Done:** robots.txt checks; Chrome inspection (Degree filter, Master selection, one detail page); 4 API requests; DAAD imprint read. Wrote `docs/research/DAAD_INVESTIGATION.md`; updated DAAD section of `context/data_sources.md`. Evidence in `data/raw/daad/*_investigation/` (git-ignored).
**Findings:** HRK Hochschulkompass data; Master = `hec-degreeType=37` (10,598 on the filter, not a verified collection total); JSON list endpoint + HTML detail pages; Requests/BeautifulSoup sufficient.
**Not done:** no collection run, no code, no installs.
**Open:** approve Master's rule and ≤ 40-record prototype; HRK/DAAD reuse rights.

## 2026-12-01 — Superseded scopes (summary)

- Initial scope: MBA programmes only, as a web application, with DAAD-to-Glovels overlap matching.
- Widened to all Master's programmes open to non-EU applicants (tri-state eligibility field) — withdrawn: no personal or applicant-group eligibility filtering.
- Then "Germany Master's Programme Finder": all DAAD Master's programmes, all disciplines, still a web application with Glovels comparison.
- Glovels access was investigated (read-only; no records collected); the conclusion was that its catalogue cannot be used without the operator's written permission. Glovels is now only the Excel format reference.
- All of these are superseded by the 2026-12-02 entries above.
