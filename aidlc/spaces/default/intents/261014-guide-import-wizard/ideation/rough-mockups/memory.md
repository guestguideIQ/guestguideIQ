<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs. Add observations at the review step, not by editing here directly.

## Interpretations
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->
- 2026-10-17T12:00:00Z — read the existing onboarding steps and property details form before asking, so every question named what is already on screen; did not ask about accessibility or brand, which are settled.

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->
- 2026-10-17T12:00:00Z — asked a follow-up (Q7) because "Keep" for a door or alarm code had no field to go into.
- 2026-10-17T12:00:00Z — the advisory review returned NOT-READY; the wireframes are frozen once the verdict is recorded, so the fixes were brought to the gate rather than applied.

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->
- 2026-10-17T12:00:00Z — resuming a draft cannot bring back codes, since codes are never in a draft; the proposed fix makes the host re-enter a kept code after leaving.

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->
- 2026-10-17T12:00:00Z — how the product knows a host is in the US, and the monthly import limit, are for requirements.
