# RAID Log: Guide Import Wizard

Risks, assumptions, issues and dependencies, with their sources. See `feasibility-assessment.md` §3 for how each risk is reduced.

## Risks

| ID | Risk | Likelihood | Impact | Owner | Source |
|---|---|---|---|---|---|
| R1 | A door code or password is not spotted, skips the host's confirmation, can reach a section guests see, and stays in the draft | Medium | High | Design stages | Intent capture Q11; compliance review |
| R2 | The reading misplaces content, so the host has to fix much of it | Medium | Medium | Design stages | Market research: reading quality untested |
| R3 | Abandoned drafts keep host contact details and guide text indefinitely. Deleted drafts remain in database backups for up to 30 days | High | Low to medium | You | Q9; platform review (`backend-api-stack.ts`: 30-day backups) |
| R4 | Many hosts have scanned guides, which the first release cannot read | Unknown | Medium | You | Q4 |
| R5 | AI spend passes about $20 a month, from repeated imports or throwaway sign-ups, before a delayed alert arrives | Medium | Low to medium | Design stages | Q3; platform review |
| R6 | The import writes to the wrong one of the two section stores | Medium | Medium | Design stages | Code: `GuideContent.sections` and `GuideSection` |
| R7 | Competitors close the gap: Touch Stay lists PDF import as coming soon | Medium | Low | You | Market research |
| R8 | Guide text holds other people's details (a co-host, a cleaner, a neighbour), which are sent to the AI service and kept in drafts | High | Low | You | Compliance review |
| R9 | Imports slow the guest app, which runs on the same service | Low | Medium | Design stages | Platform review |
| R10 | Released without staging, so production is the first real environment the code meets | Certain | Medium | You | Q12, a deliberate override |

## Assumptions

| ID | Assumption | Source |
|---|---|---|
| A1 | Reading a text-based guide works well enough that reviewing is quicker than typing | Market research; untested |
| A2 | Door codes and passwords can be spotted in guide text reliably enough to remove them before the AI service | Market research; untested |
| A3 | Under 5 cents per guide on a low-cost model | Market research estimate |
| A4 | Hosts may reuse their own listing text | Market research §2; Vrbo's terms unchecked |
| A5 | The cheaper Claude models allow Bedrock's `none` retention mode | Platform review; unconfirmed |

## Issues

| ID | Issue | Source |
|---|---|---|
| I1 | The backend refuses requests over 1 MB by default and has no file-upload handling | `src/app.ts`, `package.json` |
| I2 | The load balancer drops requests after 60 seconds; a 25-page read may take longer, so the reading may need to run in the background | `infra/lib/backend-api-stack.ts`; platform review |
| I3 | The backend has no live AI service and no way to call AWS services | `src/chat/provider.ts`, `package.json` |
| I4 | The onboarding wizard's PDF route exists in the backend but reads nothing and is not offered in the owner app | `src/onboarding/service.ts` |
| I5 | No privacy policy found in the marketing site or the owner app | Compliance review |
| I6 | The log masking list does not cover the Wi-Fi password, guide text or request bodies | `src/lib/logger.ts`; compliance review |

## Dependencies

| ID | Dependency | Source |
|---|---|---|
| D1 | The one-time Anthropic use-case form and Marketplace subscription in the AWS account, done by hand by an admin; permission for the backend service to call one model through the US inference profile; retention mode `none` | Q2, Q11; platform review |
| D2 | A budget alert in AWS on the billing lines Bedrock usage actually appears under. An account budget and anomaly alerts already exist, made outside the infrastructure code; whether to extend them was not confirmed | Q3; platform review |
| D3 | A few real host guides to trial the reading and code detection on | Market research |
| D4 | Bedrock request and token limits in us-east-1 checked before the trial; new accounts can start low (unconfirmed) | Platform review |
| D5 | A privacy policy, published before launch | Compliance review |

## Assumptions & Open Questions

- The likelihood ratings are judgements, not measurements. [assumption]
