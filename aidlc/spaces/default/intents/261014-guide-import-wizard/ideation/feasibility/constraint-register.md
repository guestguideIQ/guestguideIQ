# Constraint Register: Guide Import Wizard

Every constraint here comes from a confirmed answer, an earlier stage, a recorded team rule, the code, or the specialist reviews. Its source is given.

## Technical

| ID | Constraint | Source |
|---|---|---|
| C-T1 | Sources are an uploaded PDF or the host's pasted listing text. Listing pages are never fetched from a link | Intent capture Q9 |
| C-T2 | First release reads text-based PDFs only. A scanned PDF gets a clear message and the manual route | Q4 |
| C-T3 | Largest guide accepted: 25 pages and 10 MB | Q5 |
| C-T4 | The AI service is Amazon Bedrock, in the existing AWS account | Q2 |
| C-T5 | The uploaded PDF is discarded as soon as its content has been read | Intent capture Q15 |
| C-T6 | Read results are kept as a draft until the host finishes, starts again or deletes it, with no time limit. Detected door codes, alarm codes and Wi-Fi passwords are never in the draft. Whether the draft holds the full extracted text or only the structured results is for design | Q6, Q9, Q10; compliance review |
| C-T7 | Door codes, alarm codes and Wi-Fi passwords are flagged, and none is saved until the host confirms each one | Intent capture Q11 |
| C-T8 | On a guide with existing content, each imported item is shown beside what is there and the host chooses per item; nothing is overwritten without that choice | Intent capture Q14 |
| C-T9 | A recommendation not in the place catalogue becomes one of the host's own places, reviewed by the host before guests see it | Intent capture Q13 |
| C-T10 | The wizard is offered inside onboarding and from the guide editor | Intent capture Q12 |
| C-T11 | The backend is TypeScript on Fastify with PostgreSQL, running on AWS ECS behind a load balancer in us-east-1; the owner app is React. The work fits these | Code, `package.json` in both repositories; `infra/` |
| C-T12 | Reading stays in US regions: model calls use the US inference profile, never the global one | Q11; platform review |
| C-T13 | Bedrock keeps nothing: the account's data-retention mode is `none` in us-east-1, and model invocation logging stays off | Q2; market research §3; platform review |

## Organisational

| ID | Constraint | Source |
|---|---|---|
| C-O1 | You decide scope alone; the workflow's approval steps are the only reporting | Intent capture Q6, Q7 |
| C-O2 | No deadline | Q7 |
| C-O3 | Nothing blocks the work itself | Q8 |
| C-O4 | Changes go through short-lived branches and pull requests, merged only when build, lint, test and coverage checks are green | `project.md`, Mandated and Forbidden |
| C-O5 | Dependency and secret scanning are blocking checks | `project.md`, Mandated |
| C-O6 | **Deliberate override, by your decision:** this feature's release is deployed by hand with your approval without passing through staging, because the frontend has no staging environment. The overridden rule: "never deploy without first passing through staging and receiving manual approval". The cost: production is the first real environment the code meets. The backend defines a staging stack in its infrastructure code; whether it is deployed was not confirmed | Q12; `project.md`, Forbidden; `infra/bin/backend-api.ts` |

## Regulatory and Financial

| ID | Constraint | Source |
|---|---|---|
| C-R1 | Hosts are in the United States only for this release. EU and UK privacy rules are out of scope only while sign-up or the import is limited to US hosts; how that is enforced is for design | Q1; compliance review |
| C-R2 | No credential or secret is committed to the repositories | `project.md`, Forbidden |
| C-R3 | Hosts may very likely reuse their own listing text; automated reading of listing pages is prohibited by both platforms. Vrbo's terms are still to be checked on its own site | Market research, `market-trends.md` §2 |
| C-R4 | Before launch, a published privacy policy and the upload screen state that content is processed by an AI service on AWS, what is detected and removed, and how long the file, the draft and anything held by the AI service are kept. Every statement must match what the product actually does. The California Online Privacy Protection Act requires a posted policy, and the FTC Act prohibits deceptive claims (feasibility-level reading, not legal advice) | Compliance review |
| C-R5 | Request bodies, extracted text and the Wi-Fi password are kept out of logs | Compliance review; `src/lib/logger.ts` |
| C-F1 | AI spending is capped at about $20 a month, with an alert before the cap. AWS provides alerts, not a cap, so enforcing the cap is product work. The alert must watch the billing lines Bedrock usage actually appears under; third-party models may bill as Marketplace items | Q3; platform review |

## Assumptions & Open Questions

- A compliance scan on 2026-10-13 found comprehensive state privacy laws probably not triggered at the product's current size; the thresholds were not confirmed. The privacy-policy and truthful-disclosure duties apply now. Not legal advice. [assumption]
