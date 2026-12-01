# Stage 6 — Excel generation, formatting and quality validation

Read AGENTS.md, docs/DATA_DICTIONARY.md, context/design_reference.md and docs/DATA_PIPELINE.md → Stage 6. Requires approval to install openpyxl.

Build `data/exports/Germany_All_Masters_Programmes_DAAD.xlsx` from processed data: sheet `Catalogue` with the 47 reference columns in exact order, then the DAAD columns; one programme per row; blanks for unavailable values; frozen header and AutoFilter; `About` and `Issues` sheets. Keep a dated copy per run.

Validate automatically: headers, row count vs in-scope unique IDs, required DAAD columns filled, enum/date formats, no contact data. Do a ≥ 20-row manual sample against sources. Report results honestly. Stop.
