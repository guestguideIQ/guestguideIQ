# Mob Composition: Guide Import Wizard

Sources: Q1–Q3 in `team-formation-questions.md`, the intent backlog (`../scope-definition/intent-backlog.md`), and the feasibility RAID log.

## How the Work Runs

There is no mob of people: the team is you and Claude (Q1). Work runs as the earlier GuestGuideIQ intents did. Claude leads each stage in the specialist role it calls for and sends reviewer passes to separate review agents. You answer questions and approve at every gate. Construction builds one piece of work at a time, each on a short-lived branch, merged by pull request once every check is green (C-O4).

| Backlog item | Lead role (Claude) | Review | Your part |
|---|---|---|---|
| 1. Reading trial | Developer, with quality | Quality review of results | Supply real guides; judge the results |
| 2. AI connection and spend guardrails | Architect, AWS platform | Architecture review | AWS setup by hand (D1, D2) |
| 3. Upload and text intake | Developer | Architecture review | Approve plan and merge |
| 4. Code detection and log masking | Developer, security | Security and quality review | Approve plan and merge |
| 5. Background reading and drafts | Developer | Architecture review | Approve plan and merge |
| 6. Review screen and onboarding step | Design, developer | Product and design review | Approve plan and merge |
| 7. Privacy policy and upload-screen wording | Product, compliance | Compliance review | Write the final version and approve it |

## Onboarding Checklist

Nobody new joins, so onboarding is the set-up you do before the work needs it:

- [ ] Sign in to AWS when a stage needs production or Bedrock access (`aws login`).
- [ ] Before item 1: gather at least three real guides, with codes and contact details changed.
- [ ] Before item 2: complete the Anthropic use-case form and Marketplace subscription for Bedrock in the AWS account; Claude provides the steps (D1).
- [ ] Before item 2: confirm the budget alert to extend or create (D2).
- [ ] Before release: approve the privacy policy (C11).

## Risks from the Team Shape

| ID | Risk | Response | Source |
|---|---|---|---|
| T1 | The privacy policy has no legal review, so a mistaken or missing statement may go unnoticed | Claude lists each claim beside the code or setting that makes it true; the policy is presented as a draft, not legal advice; you decide | Q2 |
| T2 | You are the only approver, so every gate waits on you | Accepted: there is no deadline, and you have most of your working time for this | Q3; C-O2 |
| T3 | The same person decides, approves and deploys, with no staging (C-O6) | Reviewer agents check each stage; deployments follow the smoke test used for earlier releases | C-O6, R10 |

## Assumptions & Open Questions

- Reviewer agents stand in for a second person's review; they do not replace your approval. [assumption]
