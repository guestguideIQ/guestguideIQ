# Skill Matrix: Guide Import Wizard

Skills the backlog (`../scope-definition/intent-backlog.md`) needs, against who covers them. Sources: Q1–Q3 in `team-formation-questions.md`, and the feasibility RAID log.

## Required vs. Available

| Skill | Needed for (backlog item) | Covered by | Gap |
|---|---|---|---|
| Backend TypeScript, Fastify, PostgreSQL | 2–6 | Claude, reviewed by you | None: earlier intents built this backend |
| React owner app | 6 | Claude, reviewed by you | None: earlier intents built this app |
| Upload handling and background jobs | 3, 5 | Claude | New to this codebase (I1, I2); covered by design stages, no person gap |
| AI prompting and evaluating reading quality | 1, 4 | Claude runs it; you judge results on real guides | Untested on real guides (A1); the trial exists to close this |
| Spotting codes and passwords in text | 1, 3 | Claude runs it; you check results | Untested (A2); the trial exists to close this |
| AWS account administration (Bedrock access, budget alerts) | 2 | You, by hand | None, but only you can do it (D1, D2) |
| Privacy and consumer-protection law | 7 | You decide; Claude drafts | **Gap:** no one with legal training reviews the policy (Q2) |
| Product judgement on what hosts need | All | You | None |

## Gap Remediation

| Gap | How it is handled | Source |
|---|---|---|
| No legal review of the privacy policy | You chose to write and approve it yourself (Q2A). Claude drafts it from what the product actually does, lists each claim it makes beside the code or setting that makes it true, and marks it as not legal advice. Recorded as a risk in `mob-composition.md`. Revisit if the product grows past US-only hosts or past the state privacy-law thresholds feasibility mentioned | Q2; C-R4 |
| Reading quality and code detection untested | Backlog item 1, the trial, before the wizard is built | Q4 (scope definition) |
| Only you can do the AWS setup | Claude writes the steps in advance, so the setup is one sitting | D1, D2 |

## Assumptions & Open Questions

- Whether to bring in a legal review later is your call; nothing in this plan requires one. [assumption]
