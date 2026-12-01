# Research Strategy

Generation prompt: `prompts/context/research_strategy.prompt.md`. Results are claimed only where logged in `docs/DEVELOPMENT_LOG.md`.

| # | Question | Evidence needed | Status |
|---|---|---|---|
| 1 | How does DAAD serve Master's data (filters, pagination, fields)? | Network inspection, robots.txt | **Done 2026-12-01** (`docs/research/DAAD_INVESTIGATION.md`) |
| 2 | Is `hec-degreeType=37` a complete, reliable Master's definition? | Filter counts; edge cases (14 Undergraduate-typed) | Proposed; awaiting approval |
| 3 | Does pagination return every ID exactly once? Is `hec-limit` > 20 honoured? | Prototype run | Open (stage 2) |
| 4 | Which reference columns can DAAD fill? | Field coverage on prototype records | Open (stage 2) |
| 5 | Are counts stable during a ~6 h run? | Count at start/end of collection | Open (stage 3) |
| 6 | Which columns need university verification, and how much is feasible? | Coverage report, sample verification | Open (stage 5) |
| 7 | HRK/DAAD reuse terms for the workbook | HRK/DAAD statement | Open |

Glovels research is closed: its catalogue is not used as a data source; only the user-provided workbook's structure is used.
