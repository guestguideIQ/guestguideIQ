# User Stories — Story Plan and Questions

Context: `../requirements-analysis/requirements.md` (FR1–FR13, NFR1–NFR10, and its `## Review` findings R-01 to R-08, which you chose to carry into design with the fixes proposed at that gate), the code knowledge bases, and `../practices-discovery/team-practices.md`.

On 2026-10-17 you asked me to proceed on documented assumptions, so every answer below was **selected by the orchestrator, not chosen by you**, with its reason. The consolidated summary at the end is where you confirm or change them.

## Plan

- **Format:** "As a [persona], I want [goal], so that [benefit]", INVEST-checked, with Given/When/Then acceptance criteria (inception rule), IDs `US{group}.{seq}` and `AC{group}.{seq}.{n}`.
- **Prioritisation:** MoSCoW from the scope: first-release items Must Have.
- **Ensemble:** I draft; a designer, a developer and a quality engineer review independently; a product reviewer checks afterwards.

## Q1. Who are the personas?

A. Three: the new host setting up their first guide (primary); you, as the product owner who watches AI spend and limits (secondary); the guest who later reads the guide (affected, not a user of the wizard)
B. Only the new host
X. Other (please specify)

[Answer]: A. Three: the new host setting up their first guide (primary); you, as the product owner who watches AI spend and limits (secondary); the guest who later reads the guide (affected, not a user of the wizard) (orchestrator-selected: the spend alert and limits act for you, and the guest is who a leaked code would reach)

## Q2. How are stories broken down?

A. By the wizard's workflow (start, choose, codes removed, reading, code check, review and save, drafts), plus cross-cutting groups for limits, privacy and logs, the reading trial and measurement
B. By persona
C. By repo
X. Other (please specify)

[Answer]: A. By the wizard's workflow (start, choose, codes removed, reading, code check, review and save, drafts), plus cross-cutting groups for limits, privacy and logs, the reading trial and measurement (orchestrator-selected: mirrors FR1–FR13 one group to one, which keeps traceability simple)

## Q3. How big is a story?

A. One host-visible behaviour per story, small enough to build and test on its own, with the acceptance criteria carrying the edge cases
B. One story per screen
X. Other (please specify)

[Answer]: A. One host-visible behaviour per story, small enough to build and test on its own, with the acceptance criteria carrying the edge cases (orchestrator-selected: INVEST's Small and Testable; one story per screen would make the review page a single unbuildable story)

## Q4. Are the "right after" items written as stories now?

A. No: catalogue matching (C7) and importing into an existing guide (C6) get stories in their own later work
B. Yes, as Should Have
X. Other (please specify)

[Answer]: A. No: catalogue matching (C7) and importing into an existing guide (C6) get stories in their own later work (orchestrator-selected: the requirements leave them out of scope, so stories now would have nothing to trace to)

## Q5. How do the stories handle the requirements review findings?

A. Their acceptance criteria use the fixes proposed at the requirements gate: codes found at upload and returned only to the host's open page, re-entered after reload or resume; a placeholder in the draft instead of a kept code; the counting table; a 10-minute reading limit; save once; empty fields never overwrite; the retention release gate; focus and screen-reader rules; a 10% tolerance on guest app speed
B. Leave the findings to functional design
X. Other (please specify)

[Answer]: A. Their acceptance criteria use the fixes proposed at the requirements gate: codes found at upload and returned only to the host's open page, re-entered after reload or resume; a placeholder in the draft instead of a kept code; the counting table; a 10-minute reading limit; save once; empty fields never overwrite; the retention release gate; focus and screen-reader rules; a 10% tolerance on guest app speed (orchestrator-selected: you approved the requirements with those fixes as design's starting point, and acceptance criteria must be testable now)

## Consolidated Summary Confirmation

Here is what I understood. All five answers were selected by me on your instruction:

- **Personas:** the new host (primary), you as product owner (spend and limits), and the guest (affected).
- **Breakdown:** by the wizard's workflow plus cross-cutting groups for limits, privacy and logs, the trial and measurement, one group per requirement group.
- **Size:** one host-visible behaviour per story, Given/When/Then criteria carrying the edge cases.
- **Not written now:** catalogue matching and importing into an existing guide.
- **Review findings:** resolved inside the acceptance criteria using the fixes proposed at the requirements gate.

Does this all look correct before I generate the artifact?

- Looks correct
- Request changes

[Answer]: Looks correct
