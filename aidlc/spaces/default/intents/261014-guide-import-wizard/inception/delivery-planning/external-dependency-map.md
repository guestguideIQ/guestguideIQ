# External Dependency Map: Guide Import Wizard

Items outside the build that gate a **Bolt** (one build pass ending in something that runs). Sources: `delivery-planning-questions.md` Q5, the feasibility RAID log (D1–D5), and team practices.

| ID | Dependency | Owner | Lead time | Blocks | If it slips |
|---|---|---|---|---|---|
| X1 | Anthropic use-case form and Bedrock model access in the AWS account (us-east-1), retention mode `none` confirmed for the chosen model | You | Minutes to a day (AWS review) | B1, B2 | B1 runs extraction and code detection only; the AI reading waits |
| X2 | Three real guides with codes and contact details changed | You | Your time | B1 | Trial on public samples only, marked as weaker evidence for your decision |
| X3 | Go-ahead to remove leftover working copies in both repos (one holds an unmerged branch, `ci/real-staging-and-approval-gate`) | You | One reply | B1 (build stages) | Build stages run with the working copies excluded by path where possible |
| X4 | Privacy policy approval | You | Your time | Release (after B7) | The release waits (AC9.1.4) |
| X5 | Budget alert on Bedrock's billing lines, extending the existing account budget | You approve; Claude writes it in infrastructure code | One deploy | B3 | The product's own spend stop still applies |

## Assumptions & Open Questions

- No other team, partner or external API is involved. [assumption]
