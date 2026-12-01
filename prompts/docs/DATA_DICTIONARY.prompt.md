# Data Dictionary (generation prompt → `docs/DATA_DICTIONARY.md`)

Read AGENTS.md, docs/PRD.md and docs/research/DAAD_INVESTIGATION.md. Inspect the reference workbook (`glovels-catalogue-2026-12-01-DE.xlsx`) for **structure and conventions only** — do not copy its programme rows.

Create or refresh docs/DATA_DICTIONARY.md with:
1. Reference workbook facts: sheet, header row, 47 columns, formatting, value conventions, SHA-256.
2. Master's classification rule from DAAD evidence.
3. All 47 `Catalogue` columns in reference order, each with source (DAAD / university / none) and fill rule. Columns without a legitimate source stay blank.
4. Necessary DAAD-specific columns appended after the 47 (ID, URL, raw texts, timestamps, verification, duplicate group) and supporting sheets.
5. Internal processed-record layout (raw / normalized / verified layers, provenance).

Never fabricate records or values. Mark open mapping decisions. Stop after writing.
