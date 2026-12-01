# Prompts

Reusable prompts, kept separate from the finished documents. Finished documents are the source of truth; prompts only say how to (re)create them or run a stage.

| Prompt | Produces / runs |
|---|---|
| `AGENTS.prompt.md` | `AGENTS.md` |
| `docs/*.prompt.md` | `docs/PRD.md`, `DATA_DICTIONARY.md`, `DATA_PIPELINE.md`, `MATCHING_STRATEGY.md` (duplicate detection), `TECH_STACK.md` (`docs/SOURCE_POLICY.md` is maintained directly; no prompt) |
| `context/*.prompt.md` | `context/project_overview.md`, `research_strategy.md`, `design_reference.md` |
| `workflow/01–06_*.prompt.md` | One prompt per workflow stage; referenced from `docs/DATA_PIPELINE.md` |

History: first written for an MBA-only web application; updated 2026-12-01 to all Master's programmes; updated 2026-12-02 to the Excel-database objective (DAAD only, Glovels workbook as format reference, no matching, no website).
