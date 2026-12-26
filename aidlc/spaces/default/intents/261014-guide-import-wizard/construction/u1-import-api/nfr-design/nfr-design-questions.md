# NFR Design — u1-import-api — Questions

Context: U1's NFR requirements (`../nfr-requirements/`, including its review findings R-09 to R-12 left for this stage), its functional design, the contract summary and the component catalogue.

On 2026-10-17 you asked me to proceed on documented assumptions, so every answer below was **selected by the orchestrator, not chosen by you**, with its reason. The consolidated summary at the end is where you confirm or change them.

## Q1. Who creates the roles the new checks need? (NFR review R-09)

A. The scheduled daily check gets its own read-only role defined in the backend's infrastructure code, trusted only by the scheduled workflow on the main branch; the existing deploy role, which lives outside the repo, gets the two read permissions by hand through a one-time pre-release checklist you carry out (also: set the "keep nothing" retention setting in each Region, and allow publishing to the alarm topic); checks on roles outside the repo are a by-hand review in that checklist
B. Bring the deploy role into the infrastructure code too
X. Other (please specify)

[Answer]: A. (orchestrator-selected: the new role can be pinned by tests in code; moving the existing deploy role into code is a larger change outside this feature)

## Q2. Two text limits, and telling the host a guide is too long (NFR review R-10)

A. Both limits become design rules: at most 200,000 extracted characters and at most 80,000 characters after codes are removed, the second being the contract's input ceiling. A guide over either limit gets the existing "unreadable" error with an added detail `reason: TEXT_TOO_LONG`, an additive contract change, so the owner app can say "This guide is too long for us to read in one go. Try pasting the main parts as text." The confirmed 20,000-character answer is recorded as amended
B. Keep one generic message
X. Other (please specify)

[Answer]: A. (orchestrator-selected: the story promises a clear reason; an added detail field keeps the contract additive)

## Q3. How is code detection proved fast? (NFR review R-11)

A. A lint rule bans risky pattern shapes; a test times detection on inputs of doubling size and checks the time grows roughly in proportion, with a generous 5-second absolute bound on the 200,000-character case
B. A strict 500 ms wall-clock test
X. Other (please specify)

[Answer]: A. (orchestrator-selected: proportional growth proves the property without failing randomly on a busy CI machine)

## Q4. The spend cap at worst-case prices (NFR review R-12)

A. Accepted as it stands: at the assumed worst case about 80 accounts using all 5 imports could reach the $20 pause in a month; the alert at $15 comes first; real prices and typical costs from the trial are recorded and the thresholds revisited then
B. Lower the per-account limit now
X. Other (please specify)

[Answer]: A. (orchestrator-selected: the typical case is about $10 a month; the pause protects the cap either way, and the trial gives real numbers)

## Q5. Resilience and capacity patterns

A. Each server runs at most 2 readings and 2 PDF extractions at once, so imports cannot crowd out the guest app; throttled model calls retry at most twice with growing, randomised waits (about 1 and 4 seconds), each retry charged; no circuit breaker (the spend pause and the 10-minute limit already bound failure); readings lost to a deploy end through the 10-minute limit
B. Add a circuit breaker and a queue
X. Other (please specify)

[Answer]: A. (orchestrator-selected: bounded concurrency keeps the guest app within its 10% budget; a breaker adds little at about 400 imports a month)

## Q6. Monitoring design

A. Content-free metrics written as structured log metrics to the existing monitoring service; one dashboard page for imports (started, saved, failed by reason, reading time, retries, spend estimate, flagged links); the alarms from the requirements on the existing alarm topic as one tier; a request ID carried through every import log line
B. A separate tracing system
X. Other (please specify)

[Answer]: A. (orchestrator-selected: matches the backend's existing monitoring and the team's single-responder setup)

## Consolidated Summary Confirmation

Here is what I understood. All six answers were selected by me on your instruction:

- **Roles:** the daily check's read-only role lives in the infrastructure code; the existing deploy role gets two read permissions by hand through a one-time checklist for you, which also sets "keep nothing" in each Region and allows alerts.
- **Text limits:** 200,000 characters extracted, 80,000 after codes are removed; over either, the host is told the guide is too long and offered pasting text instead.
- **Detection speed:** a lint rule plus a test that time grows in proportion to input size.
- **Spend:** about 80 accounts could reach the $20 pause at worst-case prices; accepted, revisited with the trial's real prices.
- **Resilience:** at most 2 readings and 2 extractions per server at once; two randomised retries on throttling; no circuit breaker.
- **Monitoring:** content-free metrics, one dashboard, one alert channel, a request ID through every log line.

Does this all look correct before I generate the artifact?

- Looks correct
- Request changes

[Answer]: Looks correct
