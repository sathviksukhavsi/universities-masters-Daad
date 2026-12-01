# Stage 2 — DAAD collection-method validation (prototype)

Read AGENTS.md, docs/research/DAAD_INVESTIGATION.md, docs/DATA_DICTIONARY.md and docs/DATA_PIPELINE.md → Stage 2.

Requires approval of the Master's rule and of installing requests, beautifulsoup4, pytest.

Build a small Requests-based collector (`scraper/daad/`): honest User-Agent from `.env`, ≥ 2 s delay, stop on 403/429/CAPTCHA. Collect ≤ 40 Master's records (one `hec-degreeType=37` list page + one page from another subject group) and their detail pages. Save raw responses unmodified with manifest. Write list and detail parsers (no personal contact data) with tests on the saved files. Test whether `hec-limit` > 20 is honoured (one request). Report field coverage per reference column, 5 manual checks against live pages, request budget and runtime estimate for the full run.

Do not start the full collection. Stop and wait for approval.
