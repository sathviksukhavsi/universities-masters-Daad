# Stage 3 — Complete DAAD Master's collection

Read AGENTS.md and docs/DATA_PIPELINE.md → Stage 3. Requires approval of the stage 2 prototype report.

Record DAAD's reported Master's count, then collect every list page and detail page with the validated collector (≥ 2 s delay, resumable, logged, new run_id, raw never overwritten). Retry failures with backoff; record any record that stays inaccessible with its reason. Record the count again at the end.

Report: count at start/end, unique IDs collected, duplicates across pages, failures, runtime. Do not claim completeness unless the reconciliation shows it. Stop.
