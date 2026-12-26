<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs. Add observations at the review step, not by editing here directly.

## Interpretations
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->
- 2026-10-13T12:00:00Z — before comparing build-or-buy options, read the backend to see what AI service it already uses: it has a placeholder chat provider and no live service, so every option adds the product's first live AI service. Stated in the build-vs-buy artifact.
- 2026-10-13T12:00:00Z — added two findings the human had not asked to test (reading a PDF of an existing guide, and per-item choice over existing content) to the differentiation table, marked as not hypothesised, because the research showed no guidebook product doing either.

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->
- 2026-10-13T12:00:00Z — Vrbo's terms were read from a third-party copy because the official page refused the request; marked to be checked before it is relied on, rather than treated as confirmed.

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->
- 2026-10-13T12:00:00Z — recommended free text extraction plus an AI model over sending the whole file to the AI service, mainly because it is the only option that lets door codes be removed before anything leaves the product; the cost is weaker handling of scanned PDFs, covered by a fallback.

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->
- 2026-10-13T12:00:00Z — how many hosts' guides are scanned rather than text-based is unknown, and decides how much the scanned-PDF fallback matters.
- 2026-10-13T12:00:00Z — no reading quality was tested on real house guides; a small trial would settle the build-or-buy recommendation.
