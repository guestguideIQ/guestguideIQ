# Infrastructure Design — u1-import-api — Questions

Context: U1's NFR design (`../nfr-design/`, including its review findings R-07 to R-10 left for this stage and code generation), NFR requirements, functional design, and the backend's existing infrastructure: one AWS CDK stack (`guestguideiq-app/infra/lib/backend-api-stack.ts`) with ECS Fargate behind a load balancer, PostgreSQL on RDS, the alarm topic, a dashboard and a migration task; CI and deploy in `.github/workflows/ci.yml`, production deployed by a hand-started workflow with no staging environment (your recorded override).

On 2026-10-17 you asked me to proceed on documented assumptions, so every answer below was **selected by the orchestrator, not chosen by you**, with its reason. The consolidated summary at the end is where you confirm or change them.

## Q1. Where does the new infrastructure live?

A. In the existing backend stack: the Bedrock permission on the task role, the customer-managed key for the alarm topic, the AWS budget alert, the daily check's read-only role, new alarms and dashboard rows, and the new configuration values; no new stack
B. A separate stack for the import
X. Other (please specify)

[Answer]: A. In the existing backend stack (orchestrator-selected: every piece attaches to resources that stack already owns; a second stack would add cross-stack references for no isolation benefit)

## Q2. How do the new database tables arrive?

A. One Prisma migration adding the import, usage, account-month, month-spend and model-call-charge tables and the first-published date, applied by the existing migration task before the new code is deployed; the migration only adds, so the running version keeps working while it runs
B. Apply by hand
X. Other (please specify)

[Answer]: A. (orchestrator-selected: the existing release path already runs migrations first; an add-only migration is safe for the old version still serving)

## Q3. What changes in the pipeline?

A. The pull-request checks gain the infrastructure assertion tests and the stricter lint rules for the new module, and semgrep is pinned to a version; the production deploy gains the blocking Bedrock settings check (retention `none`, invocation logging off) before and after rollout; a new scheduled workflow runs the same check daily; rollback stays the existing ECS circuit breaker plus the runbook
B. Only add the deploy check
X. Other (please specify)

[Answer]: A. (orchestrator-selected: each item is a requirement from the NFR stages; rollback does not change)

## Q4. Configuration and secrets

A. The model's inference profile ID, prices per token, the spend thresholds ($15 alert, $20 pause), the monthly import limit, and the concurrency limits are non-secret settings in the task definition with the documented defaults; nothing new is a secret, because Bedrock is reached through the task role
B. Store them in Secrets Manager
X. Other (please specify)

[Answer]: A. (orchestrator-selected: none of these values authenticates anything; the team rule keeps secrets for credentials only)

## Q5. The NFR design's leftover points (R-07 to R-10)

A. Carried into the build plan as fixed requirements: no route-level body limit on the start route (multipart limits and the JSON parser's 64 KB apply); all content-type parsers removed in the import plugin, multipart only on the start route, and an import-specific error handler that never logs error objects; test synthesis passes the availability-zones value for the dummy account; the provider ARN derived from the stack's account, and the daily workflow reads the alarm topic's ARN from a stack output copied to a repository variable
B. Revisit them in a new design round
X. Other (please specify)

[Answer]: A. (orchestrator-selected: each finding names its fix; none changes the design's shape)

## Consolidated Summary Confirmation

Here is what I understood. All five answers were selected by me on your instruction:

- **Where:** everything new goes in the existing backend stack.
- **Database:** one add-only migration, run by the existing migration task before the new code deploys.
- **Pipeline:** assertion tests, stricter lint and pinned semgrep on pull requests; a blocking Bedrock settings check on deploy; the same check daily; rollback unchanged.
- **Configuration:** model ID, prices, thresholds, limits as ordinary settings with defaults; no new secrets.
- **Review leftovers:** fixed in the build plan as stated.

Does this all look correct before I generate the artifact?

- Looks correct
- Request changes

[Answer]: Looks correct
