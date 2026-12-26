# Practices Discovery — Questions

This is a re-run: `aidlc/spaces/default/memory/team.md` holds the practices you affirmed for earlier work, and they stay unless an answer below changes them. On 2026-10-17 you asked me to proceed on documented assumptions, so every answer below was **selected by the orchestrator, not chosen by you**, with its reason. You confirm or change them in one reply.

Evidence: the lead draft (`team-practices.md`, `discovered-rules.md`, `evidence.md`) and the three reviews in `contributions/`.

## Q1. Production releases without a staging environment

Neither repo has a real staging environment. Production is released by a hand-started workflow followed by a real post-release check. You have released without staging twice, each time as a recorded override.

A. Keep the rule "release through staging with manual approval" as the goal, and record each release without staging as an explicit, costed override, as now
B. Change the rule to "hand-started release plus a real post-release check"
C. Build a real staging environment before this feature ships
X. Other (please specify)

[Answer]: A. Keep the rule "release through staging with manual approval" as the goal, and record each release without staging as an explicit, costed override, as now (orchestrator-selected: matches your feasibility Q12 decision for this release; changing a stamped rule is a bigger step than this feature needs)

## Q2. Build a thin end-to-end slice first? A walking skeleton is a minimal version that runs the whole way through, built first to prove the pieces connect before the real features go in.

A. Yes: after the reading trial, the first build is pasted text through code removal, one real call to the AI service, the review page and saving, before PDFs and drafts
B. No: build the pieces in backlog order
X. Other (please specify)

[Answer]: A. Yes: after the reading trial, the first build is pasted text through code removal, one real call to the AI service, the review page and saving, before PDFs and drafts (orchestrator-selected: the AI service and upload are both new to the product; the team chose a skeleton for the same reason on both earlier builds)

## Q3. How is code that calls the AI service tested?

A. The real model is never called in automated checks. One fake stands in for it and covers good, empty, broken, refused, slow and throttled replies, plus an instruction hidden in a guide. Recorded real replies are used only if made from made-up guides, kept beside the reply. Reading quality is judged on a set of made-up guides, run by hand before release, never as a merge check. Tests prove that a code never reaches the model, never appears in logs, and that the PDF is never stored
B. Also call the real model in a scheduled check
X. Other (please specify)

[Answer]: A. The real model is never called in automated checks. One fake stands in for it and covers good, empty, broken, refused, slow and throttled replies, plus an instruction hidden in a guide. Recorded real replies are used only if made from made-up guides, kept beside the reply. Reading quality is judged on a set of made-up guides, run by hand before release, never as a merge check. Tests prove that a code never reaches the model, never appears in logs, and that the PDF is never stored (orchestrator-selected: keeps checks free and deterministic and within the $20 cap; all three reviewers agreed)

## Q4. Run frontend tests in UTC everywhere?

A. Yes: set the clock zone to UTC in the test runner's own config, so local and CI runs match
B. No
X. Other (please specify)

[Answer]: A. Yes: set the clock zone to UTC in the test runner's own config, so local and CI runs match (orchestrator-selected: a scenario that passed only locally failed in CI on 2026-10-11)

## Q5. Keep guide content and codes out of logs, team-wide?

A. Yes, team-wide: never log guide text, codes, uploaded files, or what is sent to or returned by an AI service; AI-service request logging stays off, with an automated check that it is off
B. Only for this feature
X. Other (please specify)

[Answer]: A. Yes, team-wide: never log guide text, codes, uploaded files, or what is sent to or returned by an AI service; AI-service request logging stays off, with an automated check that it is off (orchestrator-selected: any later AI feature, such as the guest chat, carries the same risk; the security review asked for a check so the rule is enforced, not just stated)

## Q6. Housekeeping before building

A. Yes: remove leftover working copies from a repo before a build stage starts, with your go-ahead when one holds unmerged work; and every build plan states the merge order across the two repos
B. No
X. Other (please specify)

[Answer]: A. Yes: remove leftover working copies from a repo before a build stage starts, with your go-ahead when one holds unmerged work; and every build plan states the merge order across the two repos (orchestrator-selected: both caused failures in the places-filters build)

## Q7. The automated accessibility check

A. Keep it advisory for now, with the recorded intent to make it blocking once the baseline is clean; note that it is not yet wired into CI
B. Make it blocking now
X. Other (please specify)

[Answer]: A. Keep it advisory for now, with the recorded intent to make it blocking once the baseline is clean; note that it is not yet wired into CI (orchestrator-selected: unchanged from your earlier decision; wiring it is outside this feature)

## Q8. Naming folders with more than one word

The affirmed rule says kebab-case; the backend has six existing folders that run the words together.

A. New folders use kebab-case; existing folders are left as they are
B. Rename the existing folders
X. Other (please specify)

[Answer]: A. New folders use kebab-case; existing folders are left as they are (orchestrator-selected: renaming is churn unrelated to this feature)

## Q9. Where the import's draft and reading progress live

A. In the database, behind one repository module, never in a server's memory, since production runs several servers
B. In server memory
X. Other (please specify)

[Answer]: A. In the database, behind one repository module, never in a server's memory, since production runs several servers (orchestrator-selected: the developer review; the sign-in refresh store was moved to the database for the same reason)

## Confirmation

These nine answers were selected by the orchestrator. Do they stand?

- Accept all
- Change some (say which)

[Answer]: Accept all

## Consolidated Summary Confirmation

Here is what I understood. The team practices stay as affirmed, with these changes from Q1–Q9 (orchestrator-selected, accepted by you):

- Staging stays the goal; each release without it is a recorded, costed override.
- A thin end-to-end slice comes first after the reading trial: pasted text, code removal, one real AI call, review, save.
- The real AI model is never called in automated checks; a fake covers failure cases; reading quality is judged by hand on made-up guides before release; tests prove codes never reach the model or the logs and the PDF is never stored.
- Frontend tests run in UTC, set in the test runner config.
- Team-wide: never log guide text, codes, uploads or AI-service input and output; AI-service request logging stays off, checked automatically.
- Leftover working copies are removed before build stages, with your go-ahead if one holds unmerged work; build plans state the merge order across repos.
- The accessibility check stays advisory and is not yet wired.
- New folders use kebab-case; existing names stay.
- The import's draft and reading progress live in the database, never in a server's memory.
- Factual corrections from the reviews: the live-backend suite is not wired, the frontend has no code security scan, the backend's scanner version is unpinned.

Does this all look correct before I generate the artifact?

- Looks correct
- Request changes

[Answer]: Looks correct
