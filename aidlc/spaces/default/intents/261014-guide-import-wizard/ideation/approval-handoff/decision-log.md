# Decision Log: Guide Import Wizard — Ideation

Every decision made during Ideation, in order, with where it is recorded. "You" is the product owner; answers marked *orchestrator-selected* were chosen by Claude on your instruction and confirmed by you in that stage's summary.

## Intent Capture (`../intent-capture/intent-capture-questions.md`)

| ID | Decision | Source |
|---|---|---|
| D-IC1 | The feature solves both retyping effort and slow onboarding | Q1 |
| D-IC2 | It is for all hosts: new, with existing guides, with listings elsewhere | Q2 |
| D-IC3 | Success: more hosts finish onboarding with a published guide, and faster | Q3 |
| D-IC4 | Trigger: needed to sign up hosts who already have guides or listings elsewhere | Q4 |
| D-IC5 | You are the only stakeholder, decide scope alone, and need no progress reports | Q5–Q7 |
| D-IC6 | Scope `feature` is right | Q8 |
| D-IC7 | The Airbnb/Vrbo link route is dropped; PDF upload and pasted listing text instead | Q9 |
| D-IC8 | Fill in sections, property details and local recommendations matched to the catalogue | Q10 |
| D-IC9 | Door codes, alarm codes and Wi-Fi passwords are detected, flagged and confirmed one by one | Q11 |
| D-IC10 | Offered in onboarding and the guide editor | Q12 |
| D-IC11 | Unmatched recommendations become the host's own places, reviewed first | Q13 |
| D-IC12 | On existing content, each item is shown beside what is there; the host chooses | Q14 |
| D-IC13 | The uploaded PDF is discarded once read | Q15 |

## Market Research (`../market-research/market-research-questions.md`)

| ID | Decision | Source |
|---|---|---|
| D-MR1 | Compare guidebook products, listing platforms' own tools and general document AI | Q1 |
| D-MR2 | Research everything: patterns, pricing, gaps, reading quality | Q2 |
| D-MR3 | Evidence from Mobbin plus the products' public pages and help docs | Q3 |
| D-MR4 | Market sizing stated as not relevant | Q4 |
| D-MR5 | The research recommends build, buy or partner; it recommended free text extraction plus an AI service on the text, Bedrock | Q5 |
| D-MR6 | Check both platforms' terms and privacy rules | Q6 |
| D-MR7 | Code handling and catalogue matching treated as likely differentiators | Q7 |

## Feasibility (`../feasibility/feasibility-questions.md`)

| ID | Decision | Source |
|---|---|---|
| D-F1 | US hosts only for now | Q1 |
| D-F2 | Amazon Bedrock in the existing AWS account | Q2 |
| D-F3 | AI spend about $20 a month, alert before the cap | Q3 |
| D-F4 | Text-based PDFs only; scanned PDFs get a message and the manual route | Q4 |
| D-F5 | Up to 25 pages and 10 MB | Q5 |
| D-F6 | Read results kept as a draft, codes left out | Q6 |
| D-F7 | No deadline; nothing blocks the work | Q7, Q8 |
| D-F8 | Drafts kept until the host finishes, starts again or deletes, no time limit | Q9 |
| D-F9 | Wi-Fi passwords count as codes for the draft | Q10 |
| D-F10 | Processing stays in US regions | Q11 |
| D-F11 | Staging rule overridden for this release: deploy by hand with your approval | Q12 |

## Scope Definition (`../scope-definition/scope-definition-questions.md`)

| ID | Decision | Source |
|---|---|---|
| D-S1 | First release: C1–C5, C8–C12, new hosts in onboarding | Q1 |
| D-S2 | Catalogue matching (C7) and import into an existing guide (C6) are Should Have, right after | Q2, Q3 |
| D-S3 | Risk-first order: trial reading and code detection first | Q4 |
| D-S4 | Privacy policy is part of this work; the release waits for it | Q5 |
| D-S5 | Trial on your real guides (codes and contacts changed) and public samples | Q6 |
| D-S6 | Local tips in a PDF come in as an ordinary section in the first release | Q7 |

## Team Formation (`../team-formation/team-formation-questions.md`)

| ID | Decision | Source |
|---|---|---|
| D-T1 | Team: you and Claude only | Q1 |
| D-T2 | No outside help: you approve the privacy policy and do the AWS setup | Q2 |
| D-T3 | Most of your working time until it ships | Q3 |

## Rough Mockups (`../rough-mockups/rough-mockups-questions.md`)

| ID | Decision | Source |
|---|---|---|
| D-RM1 | Import sits on the content source step beside "Start from scratch" | Q1 |
| D-RM2 | Progress screen the host can leave; the draft waits | Q2 |
| D-RM3 | One review page grouped in property-details order | Q3 |
| D-RM4 | Codes confirmed on their own step before review | Q4 |
| D-RM5 | Collapsible Original text panel with highlighting | Q5 |
| D-RM6 | Desktop first, fully usable on a phone | Q6 |
| D-RM7 | A kept Wi-Fi password goes in the Wi-Fi field; a kept door or alarm code goes back into its section | Q7 |
| D-RM8 | Mockups approved with eight review findings open, carried into Inception | Gate, 2026-10-17 |

## Approval & Handoff (`approval-handoff-questions.md`)

| ID | Decision | Source |
|---|---|---|
| D-AH1 | You asked Claude to proceed on documented assumptions rather than asking at every step | Your instruction, 2026-10-17 |
| D-AH2 | Go, starting with the trial (orchestrator-selected, confirmed in the summary) | Q1–Q6 |

## Assumptions & Open Questions

- Decision IDs here are for this log only; later stages cite the source question. [assumption]
