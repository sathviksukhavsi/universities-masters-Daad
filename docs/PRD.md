# Product Requirements Document

## Project
**Name:** Germany Master's Programmes — DAAD Catalogue  
**Deliverable:** `data/exports/Germany_All_Masters_Programmes_DAAD.xlsx`

This is a data collection, quality-control and Excel-export project, not a web application.

## Objective
Create a comprehensive, traceable workbook of Master's programmes listed in the DAAD programme database, across disciplines, institutions, languages and study formats represented by DAAD. The eligible record count is unknown until DAAD filters and result behaviour are investigated and measured.

## Source hierarchy
1. **DAAD:** sole programme discovery and collection source.
2. **Official university/programme websites:** secondary verification/enrichment only.
3. **Reference workbook:** schema and presentation only. Do not use its programme records, data, links, identifiers or derived content.

## Scope
In scope: DAAD-listed Master's programmes; source capture; normalization; duplicate review; official-source verification; missing-data tracking; Excel generation and validation.
Out of scope: non-DAAD catalogue collection/matching; applicant-specific eligibility or ranking; web app, accounts, API or production database; guessed values.

## Output contract
- One distinct programme per row.
- Use the approved reference schema's exact column names/order wherever fields map.
- Unsupported fields remain blank.
- Add only necessary DAAD provenance fields when absent from the reference schema.
- Preserve DAAD ID (if available), DAAD URL, retrieval timestamp and verification status.
- Final filename: `Germany_All_Masters_Programmes_DAAD.xlsx`.
- Inspect the supplied workbook directly before finalizing columns; do not reconstruct its schema from memory.

## Quality and acceptance
- Document Master's filter semantics and actual result count.
- Test pagination, page limits, filters and detail-page completeness.
- Account for every discovered record, including inaccessible/failed records.
- Document deduplication and every exclusion/merge.
- Keep raw, normalized and university-verified values distinguishable.
- Validate row counts, duplicates, required columns, missingness, URLs and workbook readability.
- Report collection date, measured total, captured/exported counts, exceptions and limitations.

## Status
Repository foundation only. No DAAD collection has run and no total has been verified. Technical design and schema finalization follow source investigation and inspection of the reference workbook.
