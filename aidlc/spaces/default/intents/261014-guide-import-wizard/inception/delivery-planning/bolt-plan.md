# Bolt Plan: Guide Import Wizard

A **Bolt** is one build pass over a piece of the work that ends in something that runs. A **walking skeleton** is a minimal version that runs the whole way through, built early to prove the pieces connect. Sources: `delivery-planning-questions.md` (Q1–Q5, orchestrator-selected and confirmed by you), `../units-generation/` (units U1–U4 and their dependency graph), `../user-stories/stories.md`, `../contract-design/contract-summary.md`, and the team practices.

Construction runs **one unit at a time** (each unit designed and built completely before the next), solo in this session, in the unit order U1 → U2 → U3 → U4. The Bolt numbers below are build order.

| Bolt | Unit | Stories | Skeleton | Merge order |
|---|---|---|---|---|
| B1 | U1 u1-import-api | US11.1 (with US3.1, US4.1, US4.2 modules) | Precondition | — (trial script; real data never committed) |
| B2 | U1 u1-import-api | US3.1, US4.2, US6.4 (text path only), US9.2, US9.3 | **Walking skeleton, backend half** | Backend PR first |
| B3 | U1 u1-import-api | US4.1, US4.4, US4.5, US4.6, US7.1, US7.2, US8.1, US8.2, US8.3, US10.1, remainder of US6.4 | — | Backend PR |
| B4 | U2 u2-import-design-system | (components for US2.1, US4.3, US5.1) | — | Frontend PR |
| B5 | U3 u3-import-wizard | US1.1, US2.1 (text only), US5.1, US6.1, US6.4 (screen) | **Walking skeleton, owner-app half** | Frontend PR, after B2 and B4 are merged |
| B6 | U3 u3-import-wizard | US1.2, US1.3, US2.1 (PDF), US2.2, US2.3, US4.3, US5.2, US6.2, US6.3, US6.5 | — | Frontend PR |
| B7 | U4 u4-privacy-policy | US9.1 | — | Marketing-site PR, before release |

The engine builds each unit as one Construction pass; the Bolts within a unit are the order its build plan follows and the points at which it demonstrates progress.

## B1 — Reading trial

- **Definition of Done:** the code removal, PDF extraction and AI reading modules run from a script on at least 5 guides (your 3 with codes and contact details changed, 2 public samples, plus 1 made-up guide with instructions aimed at the AI service); results recorded against the bar; no real details committed.
- **Confidence hypothesis:** every door code, alarm code and Wi-Fi password is found; at least 8 in 10 items land in the right place; injected instructions are not followed; each guide reads within 3 minutes.
- **Expected demo:** a trial report you judge.
- **Stop rule:** a missed code means improve and repeat; if one is still missed, the plan stops for your decision (AC11.1.2).

## B2 — Walking skeleton, backend half

- **Definition of Done:** pasted text → code removal → one real AI call made by hand → validated result → save through the API writes property details and sections and advances onboarding; automated checks use the fake; canary log test passes; the retention check runs.
- **Confidence hypothesis:** the AI integration, the code-removal boundary and the one-transaction save work together on real infrastructure.
- **Expected demo:** an API call sequence against the deployed backend with a made-up guide.

## B3 — Backend complete

- **Definition of Done:** PDF upload and extraction, background reading with the 10-minute timeout and attempt identity, the import store with versions, limits and the spend pause and alert, the AWS budget alert, first-published dates and import records; all U1 stories' criteria pass.
- **Confidence hypothesis:** the import holds up across several servers, retries and stops, and spend stays bounded.
- **Expected demo:** scenario tests and a PDF import through the API.

## B4 — Shared components

- **Definition of Done:** FilePicker, StepProgressList and the RadioGroup and CheckboxGroup extensions, with tests, holding no import rules.
- **Confidence hypothesis:** the components meet the accessibility checklist on their own.
- **Expected demo:** components in the owner app's existing test harness.

## B5 — Walking skeleton, owner-app half

- **Definition of Done:** a host in onboarding chooses "Import my existing guide", pastes text, sees found codes, reviews and saves; setup continues to recommended places.
- **Confidence hypothesis:** the full thin slice runs end to end for a real host.
- **Expected demo:** the slice in the deployed owner app with a made-up guide. **This is the walking-skeleton approval point.**

## B6 — Owner app complete

- **Definition of Done:** PDF path, progress and failure screens, re-entry after reload, original-text panel, didn't-fit items, delete and resume; all U3 stories' criteria pass.
- **Confidence hypothesis:** every host-facing state in the mockups works on desktop and phone.
- **Expected demo:** the full wizard.

## B7 — Privacy policy

- **Definition of Done:** the policy published on the marketing site, each statement beside the code or setting that makes it true, approved by you.
- **Confidence hypothesis:** every promise on the upload screen is true.
- **Expected demo:** the published page.

## Assumptions & Open Questions

- Leftover working copies in both repos are removed, with your go-ahead, before B1 starts. [assumption]
- Release waits for B7 and your approval; it is deployed by hand without staging, your recorded override (C-O6). [assumption]
