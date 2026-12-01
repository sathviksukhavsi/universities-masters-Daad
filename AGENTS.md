# Repository Instructions

## Scope
- Build a DAAD-sourced Germany Master's programme dataset and Excel export.
- DAAD is the sole programme discovery and collection source.
- Official university websites are secondary sources for verification/enrichment only.
- A reference workbook may inform column names, order and presentation only. Never scrape, crawl, extract, copy, match or reuse its programme records.
- No web app, public API, database product or applicant-personalization feature unless explicitly requested.

## Data integrity
- Never invent values. Leave unsupported fields blank and track missing-data status.
- Preserve raw source payloads, DAAD identifiers, URLs, retrieval timestamps and provenance.
- Keep raw, normalized and verified values distinguishable.
- Log duplicates, exclusions, inaccessible pages and parsing failures; never silently drop records.
- One distinct DAAD-listed Master's programme per final workbook row.

## Coverage
- Establish actual DAAD Master's result counts and filter semantics before claiming completeness.
- Test pagination, filters, sorting, result limits and detail-page access.
- Do not confuse total catalogue count with Master's count.
- Document collection date, method, filters, coverage and limitations.

## Engineering
- Separate acquisition, parsing, normalization, verification, export and validation.
- Prefer reproducible, resumable and rate-conscious collection.
- Test parsing, deduplication, required fields, row counts and workbook structure.
- Do not commit secrets, personal applicant data or unreviewed raw dumps.
- Read project docs before changes; keep changes focused and avoid duplicated instructions.
