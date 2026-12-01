# Duplicate Detection Strategy (DAAD-internal)

Status: v2 (2026-12-02). Generation prompt: `prompts/docs/MATCHING_STRATEGY.prompt.md`. Glovels comparison/matching is **not** part of the project; this file now covers duplicates within the DAAD dataset only. No code or results exist yet.

## Objective
Flag records that may describe the same programme so the workbook does not count a programme twice — without deleting any record.

## Duplicate types
| Type | Example | Handling |
|---|---|---|
| Same DAAD ID seen twice (pagination overlap) | ID appears on two list pages | Keep one processed record; log the overlap |
| Distinct IDs, identical programme | Same title, institution, degree, location, language, URL | `duplicate group` set; both rows kept; review |
| Listing variants | Same title, different language, campus or study mode | Not duplicates unless sources show one programme |

## Evidence (in order)
1. DAAD ID (exact).
2. Normalized official programme URL + institution.
3. Normalized title + institution + specific degree + location + teaching language + study mode.
4. Title similarity (stdlib `difflib`) at the same institution → review only, never automatic.

Normalization: lowercase, Unicode-normalize, unify punctuation/spacing; URLs without scheme, `www`, tracking parameters and trailing slash.

## Rules
- Same university alone is never evidence. Different degree, specialisation, language, campus or study mode → separate programmes unless sources show otherwise.
- Suspected duplicates stay in the workbook with a shared `duplicate group` and a reason in `data/review/duplicates.csv`; a reviewer decides.
- Thresholds for similarity are set after the prototype; none are fixed.
