# Scope Document: Guide Import Wizard

Sources: the intent statement (`../intent-capture/intent-statement.md`), the market research (`../market-research/`), the feasibility assessment, constraint register and RAID log (`../feasibility/`), and the answers in `scope-definition-questions.md` (Q1–Q7, confirmed in the consolidated summary).

## Goal

New hosts start their guide from the guide they already have, a PDF or their listing text, instead of typing it in again. Reviewing what was read must be quicker than typing it. Success is measured as the intent statement sets out: more hosts who start onboarding finish it with a published guide, and they get there faster. Target values and a baseline are still to be set.

## In Scope (first release)

| ID | Capability | What it covers | Source |
|---|---|---|---|
| C1 | Upload and read a PDF | Text-based PDFs up to 25 pages and 10 MB, held in memory and discarded once read. A scanned PDF gets a clear message and the manual route | Q1; C-T2, C-T3, C-T5 |
| C2 | Paste listing text | The host pastes the text of their own Airbnb or Vrbo listing. Listing pages are never fetched from a link | Q1; C-T1 |
| C3 | Find codes and passwords | Door codes, alarm codes and Wi-Fi passwords are found and removed before anything goes to the AI service; the host confirms each one, and none is ever in a draft | Q1; C-T6, C-T7 |
| C4 | AI reading | The text is read into guide sections and property details (check-in and check-out times, Wi-Fi network, house rules, host contact details, address) on Amazon Bedrock, US regions only, keeping nothing, running in the background | Q1; C-T4, C-T12, C-T13 |
| C5 | Review screen | Every item is editable and the full text is shown; nothing is saved until the host confirms | Q1 |
| C8 | Drafts | One per property, resumable, deletable, deleted with the property or the account | Q1; C-T6 |
| C9 | Spend guardrails | A usage counter and a per-host import limit in the product, plus a budget alert, keeping AI spend to about $20 a month | Q1; C-F1 |
| C10 | Onboarding integration | The wizard becomes onboarding's "content source" step, for new hosts | Q1 |
| C11 | Privacy policy and upload-screen wording | A published privacy policy, and an upload screen stating what is processed, by what, what is removed and how long things are kept. The release waits for it | Q1, Q5; C-R4 |
| C12 | Secrets and guide text kept out of logs | Request bodies, extracted text and the Wi-Fi password are never logged | Q1; C-R5 |

**Recommendations in a PDF.** A "local tips" page in a PDF comes in as an ordinary guide section of text, which the host can edit. It is not matched to the place catalogue in the first release. [Q7]

**The trial.** Before the wizard is built around them, the reading (C4) and the code detection (C3) are tried on a few real host guides you supply, with codes and contact details changed, and on publicly available sample guides. [Q4, Q6]

## Should Have (right after the first release)

| ID | Capability | Source |
|---|---|---|
| C7 | Recommendations matched to the place catalogue; unmatched ones become the host's own places, reviewed before guests see them | Q2; C-T9 |
| C6 | Importing into a guide that already has content, offered from the guide editor; each item is shown beside what is there and the host chooses per item | Q3; C-T8, C-T10 |

## Out of Scope

- Reading scanned PDFs (no text layer). [C-T2]
- Fetching Airbnb or Vrbo listing pages from a link. [C-T1, C-R3]
- Hosts outside the United States. [C-R1]
- Importing from the guide editor into an existing guide, until C6. [Q3]
- Matching recommendations to the catalogue, until C7. [Q2]

## Changes from the Intent Statement

The intent statement offers the wizard in onboarding and from the guide editor, and fills in recommendations matched to the place catalogue. The first release narrows both: onboarding only, and recommendations as plain text. Both return as Should Have items, C6 and C7, right after the first release. [Q1–Q3, Q7]

## Constraints

Carried from the constraint register (`../feasibility/constraint-register.md`), which holds the full wording and sources:

- **Data handling:** the PDF is discarded once read (C-T5); codes and passwords never reach the AI service or a draft (C-T6, C-T7); Bedrock in US regions with retention mode `none` and no invocation logging (C-T12, C-T13); secrets and guide text kept out of logs (C-R5).
- **Platform:** fits the existing TypeScript/Fastify/PostgreSQL backend on ECS and the React owner app (C-T11). The backend refuses requests over 1 MB and the load balancer drops requests after 60 seconds, so upload handling and background reading are part of this work (I1, I2).
- **Cost:** about $20 a month on AI, enforced in the product, with an alert before the cap (C-F1).
- **Legal:** US hosts only (C-R1); a privacy policy and truthful upload-screen wording before launch (C-R4). Not legal advice.
- **Team practices:** short-lived branches and pull requests merged only on green build, lint, test and coverage; blocking dependency and secret scanning (C-O4, C-O5).
- **Deliberate override:** this release is deployed by hand with your approval, without staging, by your decision; production is the first real environment the code meets (C-O6, R10).
- **Timing:** no deadline (C-O2).

## Value Stream

```mermaid
flowchart LR
  A[Host starts onboarding] --> B{Has a guide?}
  B -- PDF --> C[Upload PDF]
  B -- Listing text --> D[Paste text]
  B -- No --> M[Manual route]
  C --> E[Find codes and remove them]
  D --> E
  E --> F[AI reads text in background]
  F --> G[Draft saved]
  G --> H[Host reviews and edits]
  H --> I[Host confirms each code]
  I --> J[Guide content saved]
  J --> K[Guide published]
```

Text version: the host starts onboarding and chooses a PDF, pasted listing text or the manual route. For a PDF or text, codes are found and removed, the AI service reads the rest in the background, and a draft is saved. The host reviews and edits it, confirms each code, saves, and publishes. The wait is the background reading; the effort is the review, which must be quicker than typing the guide in.

## Sequencing

Risk first [Q4]: the trial of reading and code detection on real and sample guides comes first, because both are untested (A1, A2) and every later step depends on them. Then the foundations (upload handling, the AI connection, spend guardrails, log masking), then the wizard itself (drafts, review screen, onboarding step), with the privacy policy written alongside and finished before release. The backlog (`intent-backlog.md`) gives the order.

## Assumptions & Open Questions

- Target values and a baseline for the two success metrics are not yet set (carried from intent capture). [assumption]
- The trial's pass mark, meaning how good the reading and code detection must be to go ahead, is not set; it is proposed for requirements analysis. [assumption]
- If the trial shows code detection is not reliable enough, the first release may need a fallback, such as asking the host to remove codes before uploading. Not decided. [assumption]
- How many real guides you can supply is not known; the trial plan should work with as few as three. [assumption]
