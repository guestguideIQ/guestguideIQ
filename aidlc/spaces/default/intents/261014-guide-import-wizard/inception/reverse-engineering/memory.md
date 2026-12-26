<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs. Add observations at the review step, not by editing here directly.

## Interpretations
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->
- 2026-10-17T12:00:00Z — on the human's standing instruction to proceed on documented assumptions, chose a focused scan for both repos (backend STALE, frontend UNVERIFIED) without putting the rescan question to them; focus paths were the areas the import touches.

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->
- 2026-10-17T12:00:00Z — codekb-publish compares snapshot paths to the candidate's analyzed paths literally, so `src/owner/guide` did not cover `src/owner/guide/`; re-snapshotted with the candidate's exact spelling (same store generation and source fingerprint) and published.

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->
- 2026-10-17T12:00:00Z — both compares returned NARROWER, as expected for a focused merge into a stale or unverified store: the places-filters areas were demoted to shallow, their prose kept.

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->
- 2026-10-17T12:00:00Z — six leftover working copies in guestguideiq-frontend/.claude/worktrees and four in guestguideiq-app/.claude/worktrees, one on branch ci/real-staging-and-approval-gate; need the human's decision before Construction.
