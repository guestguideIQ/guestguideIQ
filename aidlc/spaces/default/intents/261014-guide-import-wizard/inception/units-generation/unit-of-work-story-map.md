# Unit Story Map: Guide Import Wizard

Each story is assigned to the unit that owns the substance of its acceptance criteria, and the unit that renders its screen is named under "Also touches" (project rule). Sources: `../user-stories/stories.md`, `unit-of-work.md`.

| Story | Owning unit | Directory | Also touches | Note |
|---|---|---|---|---|
| US1.1 | U3 | u3-import-wizard | U1 | Start step; limit state from U1 |
| US1.2 | U3 | u3-import-wizard | U1 | Notice; status from U1 |
| US1.3 | U3 | u3-import-wizard | U1 | Dialog; delete from U1 |
| US2.1 | U3 | u3-import-wizard | U1, U2 | Server-side limits in U1; file picker in U2 |
| US2.2 | U3 | u3-import-wizard | U4 | Links to the policy |
| US2.3 | U3 | u3-import-wizard | U1 | Count from U1 |
| US3.1 | U1 | u1-import-api | U3 | Codes held in page memory by U3 |
| US4.1 | U1 | u1-import-api | — | |
| US4.2 | U1 | u1-import-api | — | |
| US4.3 | U3 | u3-import-wizard | U1, U2 | Progress list in U2 |
| US4.4 | U1 | u1-import-api | U3 | Screen rendered by U3 |
| US4.5 | U1 | u1-import-api | U3 | Dialog rendered by U3 |
| US4.6 | U1 | u1-import-api | — | |
| US5.1 | U3 | u3-import-wizard | U2 | RadioGroup extension in U2 |
| US5.2 | U3 | u3-import-wizard | U1 | Token metadata from U1 |
| US6.1 | U3 | u3-import-wizard | — | |
| US6.2 | U3 | u3-import-wizard | U1 | Source spans from U1 |
| US6.3 | U3 | u3-import-wizard | — | |
| US6.4 | U1 | u1-import-api | U3 | One-transaction save in U1; review values and kept codes from U3 |
| US6.5 | U3 | u3-import-wizard | U1 | |
| US7.1 | U1 | u1-import-api | U3 | Version conflict shown by U3 |
| US7.2 | U1 | u1-import-api | — | |
| US8.1 | U1 | u1-import-api | U3 | |
| US8.2 | U1 | u1-import-api | U3 | Pause message shown by U3 |
| US8.3 | U1 | u1-import-api | — | |
| US9.1 | U4 | u4-privacy-policy | U3 | |
| US9.2 | U1 | u1-import-api | — | |
| US9.3 | U1 | u1-import-api | — | |
| US10.1 | U1 | u1-import-api | — | |
| US11.1 | U1 | u1-import-api | — | Built first |

## Cross-Cutting Concerns

- **Shared Rules SR1–SR7** span units: SR1 and SR2 (tokens) are U1's contract and U3's display; SR3 and SR4 (dialogs, phone layout) are realised in U2 components and U3 screens; SR5 and SR6 (wording, copy) are U3; SR7 (UTC, moved clocks) applies to U1 and U3 tests.
- **No content in logs** (US9.2) is U1, and U3 never logs codes in the browser.

## Implementation Order Within Each Unit

- **U1:** US11.1 trial (with US3.1, US4.1, US4.2 modules) → US3.1 → US4.1 → US4.2 → US4.6 → US8.1 → US7.1 → US4.4 → US4.5 → US6.4 → US7.2 → US8.2 → US8.3 → US9.2 → US9.3 → US10.1.
- **U2:** FilePicker → StepProgressList → RadioGroup and CheckboxGroup extensions.
- **U3:** US1.1 → US2.1 → US2.2 → US2.3 → US4.3 → US5.1 → US6.1 → US6.2 → US6.3 → US5.2 → US1.2 → US1.3 → US6.5.
- **U4:** US9.1.

## Coverage Verification

- All 30 stories are assigned to exactly one owning unit.
- U1 owns 17, U3 owns 12, U4 owns 1. U2 owns none: it is a library of presentational components that holds no rules, and its work appears under "Also touches" for US2.1, US4.3 and US5.1. The traceability check counts any unit without a story as a gap; that finding is accepted and disclosed rather than inventing a story for U2.
