<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs. Add observations at the review step, not by editing here directly.

## Interpretations
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->
- 2026-10-17T22:30:00Z — resolved mob judgment calls (contact phone, both-values save) as labelled orchestrator assumptions in an Integration Decisions table instead of asking the human mid-stage, per the standing instruction; did not edit the confirmed questions file, which would invalidate its summary receipt.

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->
- 2026-10-17T22:30:00Z — collected cross-story contracts (code tokens, token accounting, dialogs, phone layout, wording, copy, clock) as Shared Rules SR1–SR7 rather than repeating them per story.

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->
- 2026-10-17T22:30:00Z — split reading into extraction, AI reading and a background runner (developer objection), at the cost of three stories where the draft had one.

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->
- 2026-10-17T22:30:00Z — reviewer findings R-01 to R-06 (all Minor) carried to the gate; R-01 (which code choices survive a reload) and R-02 (whether "almost nothing" counts) should be settled in functional design.
