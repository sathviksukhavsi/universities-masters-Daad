# Stage 4 — Parsing, normalization and duplicate detection

Read AGENTS.md, docs/DATA_DICTIONARY.md, docs/MATCHING_STRATEGY.md and docs/DATA_PIPELINE.md → Stage 4.

Verify raw files against the manifest. Parse every record into raw values, normalize (ISO dates, seasons, languages, durations, admission mode), keep raw text alongside, exclude personal contact data. Flag duplicates with evidence; delete nothing. Write `data/processed/<run_id>/programmes.jsonl`, `data/review/duplicates.csv` and a field-coverage report. Add tests for normalizers and duplicate rules.

Report counts, parse errors, duplicates and coverage. Stop.
