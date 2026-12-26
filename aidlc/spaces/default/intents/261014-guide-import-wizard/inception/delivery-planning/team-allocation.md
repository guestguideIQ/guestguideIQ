# Team Allocation: Guide Import Wizard

A **Bolt** is one build pass over a piece of the work that ends in something that runs; a **mob** is the group that builds it. Sources: `../../ideation/team-formation/team-assessment.md` and `mob-composition.md`, `bolt-plan.md`, and `delivery-planning-questions.md` Q4.

There is one mob: you and Claude (team formation Q1). Construction is staffed solo in this session: every unit is built here, one at a time, with you approving as it goes. Team ownership of units is not available because this intent's code lives in sibling repositories, which must stay solo; it is recorded as a constraint, not offered as a choice.

| Bolt | Unit | Builder | Reviewer | Your part |
|---|---|---|---|---|
| B1 | U1 | Claude (developer, quality) | Quality review | Supply 3 real guides; complete Bedrock access; judge the trial |
| B2 | U1 | Claude (developer, security) | Code review per unit | Approve the build plan; make the one real AI call check with Claude |
| B3 | U1 | Claude (developer, AWS platform) | Code review per unit | Approve the build plan; merge |
| B4 | U2 | Claude (developer, design) | Code review per unit | Approve the build plan; merge |
| B5 | U3 | Claude (developer, design) | Code review per unit | Approve the walking skeleton |
| B6 | U3 | Claude (developer, design) | Code review per unit | Merge |
| B7 | U4 | Claude (product, compliance) | Compliance review | Write the final policy and approve it |

## Assumptions & Open Questions

- Reviews are by separate review agents; they do not replace your approval. [assumption]
