# Product Requirements — Germany Master's Programmes — DAAD Catalogue

Status: v2 (2026-12-02). Generation prompt: `prompts/docs/PRD.prompt.md`.

## 1. Objective
Produce a comprehensive Excel database containing **every Master's programme listed in the DAAD database for Germany**.

**Deliverable:** `data/exports/Germany_All_Masters_Programmes_DAAD.xlsx`

## 2. Problem
DAAD lists about 10,600 Master's programmes (10,598 on 2026-12-01) but offers no complete, structured export. Programme details (fees, requirements, deadlines) are partly free text and must be checked against official university pages.

## 3. Users
The project team, using the workbook for programme research, counselling and catalogue maintenance. Not a public website.

## 4. Requirements

### A. Coverage
- All records with DAAD degree class Master (`hec-degreeType=37`), every discipline, university, language and study format.
- The 10,598 figure (2026-12-01) is DAAD's filter count, not a verified collection total; the actual count is measured at collection time.
- Completeness evidenced: discovered → captured → parsed → deduplicated → exported counts reconciled against DAAD's Master's count; every difference explained; inaccessible/failed records listed.

### B. Workbook
- Sheet `Catalogue`: the reference workbook's **47 columns, same names and order**, one programme per row.
- DAAD-specific columns appended **after** the 47 (source ID, URL, timestamps, verification) — only those listed in `docs/DATA_DICTIONARY.md`.
- Reference conventions preserved: lowercase values (`yes`/`no`, `master`, `winter`/`summer`), ISO dates `YYYY-MM-DD`, numbers stored as numbers, blank for unavailable.
- AutoFilter on the header row and frozen header row (requested; the reference file itself has neither).
- Supporting sheets for run metadata and data issues (see DATA_DICTIONARY §4).

### C. Data integrity
- Never fabricate admission requirements, tuition, deadlines or other details; blanks are correct.
- Raw DAAD responses preserved; every row traceable to its DAAD ID, URL and collection time.
- Raw, normalized and verified values distinguished; verification date and URL recorded; discrepancies kept.
- Duplicates flagged, not deleted. Inaccessible or failed records reported.

### D. Verification
Official university pages verify official URL and the requirement/fee columns DAAD does not provide in structured form. Verification is prioritised and sampled; each row shows its verification status.

## 5. Non-goals (current project)
Website, frontend, accounts, API, database server; non-DAAD catalogue collection; Glovels data extraction, matching or comparison; personal applicant eligibility or ranking; guessed values; deployment. Source rules: `docs/SOURCE_POLICY.md`.

## 6. Acceptance criteria
- Workbook opens in Excel; `Catalogue` columns 1–47 exactly match the reference header names and order.
- Row count = in-scope unique DAAD Master's records collected; reconciliation against DAAD's count documented.
- Every row has DAAD ID, DAAD URL and collection timestamp.
- Random sample (≥ 20 rows) matches DAAD/official pages; no invented values.
- Duplicate and missing-information reports exist in `data/review/`.
- Automated tests pass for parsers, normalization and workbook validation (required columns, uniqueness, types, URLs, missingness, readability).
- A coverage report states collection date, measured DAAD count, captured/exported counts, exceptions and limitations.

## 7. Risks
| Risk | Mitigation |
|---|---|
| DAAD site/API changes | Raw snapshots, parser tests, resumable runs |
| Long run (~10,600 detail pages at 2 s ≈ 6 h) | Resumable, logged collection; off-peak runs |
| Counts change during collection | Record count at start and end; document difference |
| Free-text fees/requirements | Leave reference columns blank unless clearly stated; keep raw text in DAAD columns |
| Large verification effort | Prioritise; record status per row |
| HRK/DAAD reuse rights unclear | Internal use until clarified |

## 8. Open decisions
- Mapping of DAAD subject groups to the reference `field` vocabulary.
- Which applicant-group deadline fills `intake … deadline` (DAAD lists Germans/EU/non-EU separately).
- Row `id` format (proposed `daad-<DAAD ID>`).
- Verification depth and sampling.
