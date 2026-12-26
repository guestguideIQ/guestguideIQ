<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs. Add observations at the review step, not by editing here directly.

## Interpretations
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->
- 2026-10-17T21:40:00Z — answered the nine open points as orchestrator-selected assumptions and used the consolidated summary as the human's single confirmation.

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->
- 2026-10-17T21:40:00Z — the advisory review returned NOT-READY (four Major findings on code handling, counting and timeouts); the human chose Approve with the findings carried into design rather than Request Changes. The proposed resolutions offered at the gate are the starting point for functional design.

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->
- 2026-10-17T21:40:00Z — "codes held only in working memory" conflicts with background reading on several servers; the proposed fix detects codes at upload and returns them only to the host's open page.

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->
- 2026-10-17T21:40:00Z — whether the chosen Bedrock model allows retention mode none; proposed as a release gate.
