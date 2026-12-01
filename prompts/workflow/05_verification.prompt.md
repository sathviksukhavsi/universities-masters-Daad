# Stage 5 — Official university verification and missing-information review

Read AGENTS.md, docs/DATA_DICTIONARY.md §3 (columns marked U) and docs/DATA_PIPELINE.md → Stage 5. Agree the verification scope and sample with the user first.

For each record in scope, open the official programme page (respect robots.txt and rate limits; no access-control bypass). Record values only when clearly stated, with verification URL, date and status; log discrepancies with both values; never overwrite DAAD raw values. Write `data/review/missing_information.csv` and `data/review/discrepancies.csv`.

Report records checked, verified, discrepancies, not found. Stop.
