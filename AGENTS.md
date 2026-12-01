# Agent Instructions

Persistent instructions for any AI coding agent working in this repository.
(Generation prompt: `prompts/AGENTS.prompt.md`.)

## Project

**Germany Master's Programmes — DAAD Catalogue** (formerly "Germany Master's Programme Finder") — build a comprehensive, traceable **Excel database of every Master's programme listed in the DAAD database for Germany**.

Primary deliverable: **`data/exports/Germany_All_Masters_Programmes_DAAD.xlsx`**

Current focus: data discovery, collection, processing, verification and Excel generation. A website, database server or API is **not** part of the current project. The repository folder is still named `Germany-MBA-Finder` (historical).

## Scope

- Every DAAD-listed Master's programme: all disciplines, subjects, universities, cities, languages and study formats. No subject, language or location narrowing.
- "Master's" = DAAD degree class **Master** (`hec-degreeType=37`); see `docs/DATA_DICTIONARY.md` → Master's classification.
- Admission requirements are programme information only. Never assess, score or filter by any individual applicant's background, and never store personal applicant data.
- Out-of-scope or duplicate records are kept with a reason, never silently deleted.

## Sources

| Source | Role |
|---|---|
| **DAAD** | Primary and exclusive discovery source: all Master's records, IDs, source URLs, completeness evidence |
| **Official university websites** | Verification of programme details; official URLs; verification dates and discrepancies |
| **Glovels** | **Excel format reference only**: the `Catalogue` sheet of `glovels-catalogue-2026-12-01-DE.xlsx` defines the 47-column schema and conventions. Do **not** extract, scrape, crawl or copy Glovels programme records; no Glovels comparison or matching |

## Workflow

Each stage's instructions, prompt, expected output and completion criteria: `docs/DATA_PIPELINE.md`. Status: `docs/ROADMAP.md`.

1. Project setup and documentation.
2. DAAD source investigation and collection-method validation.
3. Complete DAAD Master's programme collection.
4. Raw data preservation, parsing, normalization and duplicate detection.
5. Official university verification and missing-information review.
6. Excel workbook generation, formatting and quality validation.

## Data integrity

- Never invent programme names, universities, fees, requirements, deadlines, counts or statistics. Unavailable values stay **blank** — blank never means zero, free, not applicable or "no requirement".
- Preserve raw DAAD responses unmodified, with source identifiers, URLs, search context and collection timestamps.
- Keep raw, normalized and verified values distinct; record verification URL and date; keep discrepancies with their sources.
- One distinct DAAD-listed Master's programme per workbook row. Identify duplicates without deleting records; log every merge or exclusion.
- Report inaccessible, failed or malformed records.
- Never claim complete collection without evidence: reconcile discovered, captured, parsed, deduplicated and exported counts against DAAD's Master's count at collection time. Do not confuse the total catalogue count with the Master's count.

## Source rules

Full policy: `docs/SOURCE_POLICY.md`. In short: DAAD only for discovery; university pages only to verify DAAD-discovered records; the reference workbook only for schema and formatting; respect `robots.txt` and rate limits; never bypass access controls; no personal contact data; an approved prototype before full collection.

## Development

- Python scripts only; minimal dependencies, installed per stage (`docs/TECH_STACK.md`).
- Keep acquisition, parsing, normalization, verification, export and validation as separate, reproducible, resumable steps.
- Tests for parsers, normalization, duplicate detection, required fields, row counts and workbook structure.
- Secrets only via environment variables. Never commit secrets, personal applicant data, raw dumps or the reference workbook.

## Agent working rules

- Read this file and the relevant docs; inspect files before editing.
- One milestone at a time; explain the plan before substantial work; stop at the requested milestone.
- Do not overwrite or delete files without permission; no destructive or publishing actions without approval.
- Never fabricate test results. Report files changed, commands run, errors, tests and open issues.

When instructions conflict, prioritise data integrity, user approval, source compliance and the current milestone.
