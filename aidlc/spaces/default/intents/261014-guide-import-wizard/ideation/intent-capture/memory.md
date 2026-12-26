<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs. Add observations at the review step, not by editing here directly.

## Interpretations
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->
- 2026-10-13T10:00:00Z — before writing questions, checked what already exists: the onboarding wizard has a "content source: PDF" step in the backend that only accepts already-extracted sections, and the owner app does not offer it. Put that in the first question so the human answered knowing half the feature partly exists.
- 2026-10-13T10:00:00Z — added three follow-up questions (unmatched recommendations, importing into an existing guide, what happens to the PDF) because the first answers left those choices open in ways that would change behaviour.

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->
- 2026-10-13T10:00:00Z — the human's answer to the link question replaced part of the original request (an Airbnb or Vrbo URL) with pasted listing text, after being told both platforms restrict automated reading of their pages.

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->
- 2026-10-13T10:00:00Z — the reviewer's minor findings were left for the human at the approval step rather than applied after a READY verdict, so the reviewed text and the approved text stay the same.

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->
- 2026-10-13T10:00:00Z — what happens to pasted listing text and to extracted details before the host confirms them is not covered by the answer about the PDF.
- 2026-10-13T10:00:00Z — success measures have no targets, baseline or defined start and end events.
