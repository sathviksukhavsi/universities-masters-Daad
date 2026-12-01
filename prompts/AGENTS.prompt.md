# Agent Instructions (generation prompt → `AGENTS.md`)

Create or refresh the root AGENTS.md for Germany Master's Programmes — DAAD Catalogue.

Objective: an Excel database of EVERY Master's programme listed in the DAAD database for Germany — `data/exports/Germany_All_Masters_Programmes_DAAD.xlsx`. No website, API or database server in the current project.

Include, concisely:
- Scope: all DAAD Master's programmes (`hec-degreeType=37`), all disciplines, languages, formats; no personal applicant eligibility.
- Sources: DAAD (primary, exclusive discovery); official university websites (verification); Glovels reference workbook (Excel structure only — never extract, scrape or copy Glovels records; no matching).
- The 6-stage workflow, pointing to `docs/DATA_PIPELINE.md` for per-stage instructions and to `docs/ROADMAP.md` for status.
- Data integrity: no fabricated values (blank instead); raw DAAD data preserved; IDs, URLs, timestamps kept; raw/normalized/verified distinct; duplicates flagged not deleted; missing/inaccessible records reported; completeness only claimed with evidence.
- Source rules: robots.txt, crawl delay, rate limits; no bypassing access controls; no personal contact data; prototype before full collection.
- Development and agent working rules (small milestones, approval, no fabricated tests, report changes).

Keep it short; do not duplicate content from docs/. Stop after writing the file.
