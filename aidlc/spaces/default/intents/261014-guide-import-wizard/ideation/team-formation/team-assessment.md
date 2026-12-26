# Team Assessment: Guide Import Wizard

Sources: `team-formation-questions.md` (Q1–Q3, confirmed in the consolidated summary), the scope document and intent backlog (`../scope-definition/`), and the feasibility assessment, constraint register and RAID log (`../feasibility/`).

## Team and Availability

| Who | Role | Availability | Source |
|---|---|---|---|
| You | Product owner and sole decision-maker: decides scope, answers questions, reviews and approves every stage, approves every production deployment, does the AWS setup by hand, approves the privacy policy | Most of your working time, until it ships | Q1, Q2, Q3; C-O1 |
| Claude | Builder: drafts, designs, writes code and tests, taking on each specialist role (product, design, architecture, security, quality, release) as the stage calls for it | Whenever you run the workflow | Q1 |

No other people, teams, contractors or outside reviewers are involved. [Q1, Q2]

## Competing Work

None recorded. The places-filters work is finished and deployed, so nothing else currently draws on your time. [assumption]

## RACI

R = does the work, A = accountable (approves), C = consulted, I = informed.

| Activity | You | Claude |
|---|---|---|
| Scope and requirements decisions | A, R | C (drafts questions and options) |
| Design artifacts | A | R |
| Reading trial (backlog item 1) | A, R (supplies real guides with codes and contact details changed) | R (runs the trial, reports results) |
| Code, tests, pull requests | A (approves plans and merges) | R |
| AWS setup: Bedrock use-case form, model access, budget alert (D1, D2) | A, R | C (writes the steps) |
| Privacy policy and upload-screen wording (C11) | A, R (final judgement) | R (drafts) |
| Production deployment (by hand, no staging, C-O6) | A, R | C (prepares and verifies) |

## Capacity Allocation

You give this work most of your working time until it ships (Q3). There is no deadline (C-O2), so capacity sets the pace rather than a date. The steps that wait on you are the questions and approvals at each stage, supplying the trial guides, the AWS setup, and approving the privacy policy. Those are where the work can stall. [Q3]

## Assumptions & Open Questions

- You can supply at least three real guides for the trial; the number is still not known (carried from scope definition). [assumption]
- The places-filters intent needs no further work from you during this one. [assumption]
