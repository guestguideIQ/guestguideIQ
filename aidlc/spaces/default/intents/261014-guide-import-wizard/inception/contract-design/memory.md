<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs. Add observations at the review step, not by editing here directly.

## Interpretations
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->
- 2026-10-19T09:00:00Z — settled contract boundaries, API shape, versioning and timeouts as orchestrator-selected answers confirmed in one summary; the architect wrote the OpenAPI, component and AI-port contracts and parsed the YAML.

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->
- 2026-10-19T09:00:00Z — the contract answers 403 for another owner's import, using the existing ownership guard, where AC7.1.4 says "not found"; orchestrator assumption carried to the gate: keep 403, because the guard answers 403 for a missing property too, so it reveals nothing, which preserves the criterion's intent.

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->
- 2026-10-19T09:00:00Z — the version travels in the request body rather than an If-Match header, because CORS allows only three request headers and a header would need a CORS change.

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->
- 2026-10-19T09:00:00Z — for functional and NFR design: lazy timeout on every read (R-02), concurrent save serialisation (R-03), a server-side extraction deadline below 60 s (R-04), RATE_LIMITED on the import routes (R-05); the privacy URL proposed as https://guestguideiq.com/privacy.
