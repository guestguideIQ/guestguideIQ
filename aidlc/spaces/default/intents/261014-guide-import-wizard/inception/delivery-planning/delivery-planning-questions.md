# Delivery Planning — Questions

Context: four units (`../units-generation/`): U1 u1-import-api (backend, XL), U2 u2-import-design-system (shared components), U3 u3-import-wizard (owner-app screens), U4 u4-privacy-policy (marketing site page); U3 depends on U1 and U2, U4 on U1 for content accuracy. A **Bolt** is one build pass over a piece of the work that ends in something that runs. Affirmed practices (`team.md`, 2026-10-17): risk first; a thin end-to-end slice first (a **walking skeleton**: a minimal version that runs the whole way through, proving the pieces connect), "pasted text through code removal, one real call to the AI service, the review page and saving, before PDFs and drafts"; backend merges first across repos; leftover working copies removed before building. Team: you and Claude only.

On 2026-10-17 you asked me to proceed on documented assumptions, so every answer below was **selected by the orchestrator, not chosen by you**, with its reason. The consolidated summary at the end is where you confirm or change them.

## Q1. What is built first?

A. Risk first, then the thin slice: Bolt 1 is the reading trial on your real and sample guides; Bolt 2 is the walking skeleton; then the remaining work by dependency. If the trial misses a code, the plan stops for your decision (US11.1)
B. Value first
X. Other (please specify)

[Answer]: A. Risk first, then the thin slice (orchestrator-selected: scope Q4 chose risk first and practices Q2 chose the skeleton after the trial)

## Q2. Score the work with a formal model?

A. No: with one builder and a strict dependency order, the order follows risk and dependencies; a value-and-size score would not change it
B. Yes, a weighted score of value and urgency against size
X. Other (please specify)

[Answer]: A. No (orchestrator-selected: only U2 and U4 have any freedom in order, and neither changes value delivered)

## Q3. How is the walking skeleton cut across units?

A. In two halves that follow the unit order: U1's first Bolts deliver the trial and the backend half of the slice (pasted text, code removal, one real AI call made by hand, save through the API); U3's first Bolt delivers the review page and save on top of it. The full slice is demonstrated end to end once U3's first Bolt lands
B. One Bolt spanning U1 and U3 together
X. Other (please specify)

[Answer]: A. In two halves that follow the unit order (orchestrator-selected: the workflow builds one unit at a time, and a Bolt spanning two repos would need two pull requests merged together; the halves keep "backend merges first")

## Q4. One at a time, or in parallel?

A. One at a time, each unit designed and built completely before the next, in the order U1, U2, U3, U4; Construction is staffed solo in this session
B. Parallel units
X. Other (please specify)

[Answer]: A. One at a time, each unit designed and built completely before the next (orchestrator-selected: one builder; the project rule says unit-at-a-time order suits a skeleton-first plan; units with a recorded sibling repo must stay solo)

## Q5. What outside things could hold the work up?

A. Four, all on you: (1) the Anthropic use-case form and Bedrock model access in the AWS account, before the trial; (2) three real guides with codes and contact details changed, before the trial; (3) your approval of the privacy policy, before release; (4) your go-ahead to remove leftover working copies in both repos, before building starts
B. None
X. Other (please specify)

[Answer]: A. Four, all on you (orchestrator-selected: from the feasibility dependencies D1, D3, D5 and the team practice on working copies)

## Consolidated Summary Confirmation

Here is what I understood. All five answers were selected by me on your instruction:

- **Order:** Bolt 1 the reading trial; then the walking skeleton; then the rest by dependency. A code missed in the trial stops the plan for your decision.
- **No scoring model;** the order follows risk and dependencies.
- **Skeleton in two halves:** U1 delivers the backend half (pasted text, code removal, one real AI call by hand, save through the API); U3's first Bolt adds the review page and save.
- **One unit at a time:** U1, U2, U3, U4, each designed and built before the next, solo in this session.
- **Outside dependencies, all on you:** Bedrock access, three real guides, privacy-policy approval, and a go-ahead to remove leftover working copies.

Does this all look correct before I generate the artifact?

- Looks correct
- Request changes

[Answer]: Looks correct
