# Contract Design — Questions

Context: the units (`../units-generation/`: U1 backend, U2 design system, U3 owner-app wizard, U4 privacy page), the dependency graph (U3 depends on U1 and U2; U4 on U1 for content accuracy only), the component catalogue and decision log, and the requirements. Existing practice from the code: the backend's HTTP API under `/v1/` with one error envelope `{ code, message, details? }`; the owner app's hand-written types in one API contract module (`src/api/contract/`), with no OpenAPI document or generated client (team practice).

On 2026-10-17 you asked me to proceed on documented assumptions, so every answer below was **selected by the orchestrator, not chosen by you**, with its reason. The consolidated summary at the end is where you confirm or change them.

## Q1. Which boundaries get a contract?

A. Three: (1) U1's import HTTP API consumed by U3 (the main contract); (2) U2's component interfaces consumed by U3; (3) U1's dependence on the outside AI service, Amazon Bedrock, through the AI port. U4 has no code contract, only the agreed policy URL U3 links to
B. Only the U1 → U3 API
X. Other (please specify)

[Answer]: A. Three (orchestrator-selected: every edge in the unit graph plus the one external service U1 calls; the U4 edge is content ordering, not code, as the units review noted)

## Q2. What is the import API's shape?

A. REST under `/v1/properties/:propertyId/import`, owner-only: start (multipart PDF or JSON text, returns the import id, status and the codes found, the only response that ever carries codes), status, contents, edit (with version), stop, delete, save (with version and kept codes), and imports left; errors use the existing envelope with new stable codes; the onboarding state is returned after save
B. A new top-level `/v1/imports` resource
X. Other (please specify)

[Answer]: A. REST under `/v1/properties/:propertyId/import`, owner-only (orchestrator-selected: one import per property, so it nests under the property like the existing onboarding and guide routes; reusing the error envelope keeps the owner app's single error module unchanged in shape)

## Q3. Versioning and breaking changes

A. Additive changes only within `/v1`; consumers ignore unknown fields; a breaking change needs a new path and both units changed in the same release; U1 owns the API spec and U3 mirrors it in its hand-written contract module, checked against U1's spec in review
B. Publish an OpenAPI document and generate the client
X. Other (please specify)

[Answer]: A. Additive changes only within `/v1`; consumers ignore unknown fields; a breaking change needs a new path and both units changed in the same release; U1 owns the API spec and U3 mirrors it in its hand-written contract module, checked against U1's spec in review (orchestrator-selected: matches the team's current practice; generating a client is an open team decision outside this feature)

## Q4. Timeouts and retries at each boundary

A. Owner app to API: upload times out after 60 seconds, other calls after 15; status polled every 2 seconds, backing off to 10 seconds after a minute, stopping at a final state; no automatic retry of writes. API to Bedrock: 120-second call timeout, at most 2 retries on throttling with backoff, each counted towards spend; whole reading bounded by the 10-minute limit
B. Leave timeouts to NFR design
X. Other (please specify)

[Answer]: A. (orchestrator-selected: the load balancer drops requests after 60 seconds, so upload must finish inside it; the 2-retry limit is the stories' AC4.2.6; polling backs off so a long reading does not flood the API)

## Consolidated Summary Confirmation

Here is what I understood. All four answers were selected by me on your instruction:

- **Three contracts:** U1's import API for U3; U2's component interfaces for U3; U1's AI port to Amazon Bedrock. U4 only agrees a policy URL.
- **Import API:** REST under `/v1/properties/:propertyId/import`, owner-only, with start, status, contents, edit, stop, delete, save and imports-left; codes appear only in the start response; the existing error envelope with new codes.
- **Versioning:** additive within `/v1`; U1 owns the spec, U3 mirrors it by hand and it is checked in review.
- **Timeouts:** upload 60 s, other calls 15 s, polling every 2 s backing off to 10 s; Bedrock 120 s with at most 2 throttling retries; the whole reading within 10 minutes.

Does this all look correct before I generate the artifact?

- Looks correct
- Request changes

[Answer]: Looks correct
