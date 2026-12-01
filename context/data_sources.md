# Data Sources

Facts and status per source. Rules: `docs/SOURCE_POLICY.md`.

## DAAD — primary and exclusive discovery source
- **URL:** https://www.daad.de/en/studying-in-germany/universities/all-degree-programmes/
- **Role:** discover and collect every Master's programme; establish the actual record count; verify filters, pagination and completeness.
- **Investigated 2026-12-01** — `docs/research/DAAD_INVESTIGATION.md`:
  - Data is the **HRK Higher Education Compass**, provided to DAAD by HRK.
  - Master's = `hec-degreeType=37`: **10,598** of 22,606 programmes (2026-12-01).
  - List via public JSON endpoint `api.daad.de/api/ajax/hsk/list/en` (paginated, `hec-limit` default 20); detail pages are server-rendered HTML. No Playwright needed.
  - `robots.txt`: `Crawl-delay: 2`; do not use `hec-fetch-offset`.
  - Do not collect personal contact data from detail pages.
  - Reuse/publication rights (HRK/DAAD) unresolved → internal use until clarified.
- **Status:** investigation done; 20 evidence records stored; no collection run.

## Official university websites — verification
- **Role:** verify official URL, fees and admission requirements; record verification URL, date and discrepancies.
- **Rules:** missing stays blank; conflicting values kept with sources; respect each site's robots and rate limits.
- **Status:** not started.

## Glovels — Excel format reference only
- **Use:** the user-provided `glovels-catalogue-2026-12-01-DE.xlsx` defines the 47-column `Catalogue` schema (`docs/DATA_DICTIONARY.md`).
- **Not used:** Glovels website, endpoints or programme records; no comparison or matching. An earlier access investigation is kept locally only (historical, not committed).
