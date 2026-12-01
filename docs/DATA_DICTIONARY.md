# Data Dictionary and Schema

## Status
Schema is not finalized. Inspect the reference workbook directly for exact sheet names, column names and order. It is a schema/presentation reference only; do not use its programme records.

## Record layers
- **Raw:** immutable DAAD capture, source URL, identifier if present, retrieval timestamp and search context.
- **Normalized:** parsed and standardized fields, retaining original source values.
- **Verified:** field-level evidence from an official university/programme page, including URL, date, value and outcome.

## Candidate field groups
Identity (DAAD ID, title, DAAD URL); institution (name, city); programme (degree, subject, format); language; duration; costs (tuition, semester contribution, other fees separately); admissions; dates/intakes; provenance.

These groups are conceptual, not a replacement for the reference workbook schema. Populate only evidence-backed values.

## Missing data
Empty means no reliable value. Do not use zero, N/A, free or not required unless explicitly supported. Track unavailable, inaccessible, ambiguous, conflicting and not-applicable states where relevant.

## Finalization checklist
- [ ] Inspect exact reference workbook sheets and columns.
- [ ] Preserve column order wherever mapped.
- [ ] Map each column to source and normalization rule.
- [ ] Leave unsupported fields blank.
- [ ] Add only necessary DAAD provenance columns.
- [ ] Record schema version and changes.
