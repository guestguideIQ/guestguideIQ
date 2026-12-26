**Collaborator:** aidlc-developer-agent

## Contribution

Scope: naming, layer boundaries, error handling, file organisation and code style, and where the three new pieces of this intent (Bedrock client, PDF text extraction, import draft store) fit into the layering that exists today. I read the source at backend `80ca393` and frontend `c9bbbf6`, ignoring `.claude/worktrees/`. Section 1 checks the lead draft's assumption that the layout and naming baseline still holds, which the draft's evidence says it did not verify.

### 1. Is the baseline still true? Mostly yes, and the frontend now enforces it
- **Backend layering holds.** Each domain directory has `routes.ts`, `service.ts` and `repository.ts`. `src/wiring.ts` is the only place dependencies are put together. Every external dependency sits behind a port that has a fake in `tests/doubles/`: `fakeChatProvider.ts`, `fakeStripeAdapter.ts`, `fakeGoogleVerifier.ts`, plus `inMemory*Repository.ts` for each repository.
- **The frontend boundary rules are lint-enforced, not just written down.** In `eslint.config.js`:
  - `no-restricted-globals` bans `fetch` outside `src/api/`, and bans `localStorage`/`sessionStorage` outside `src/session/`.
  - The only exceptions are two files named one by one: `src/theme/themePreference.ts` and `src/places/placePreferences.ts`.
  - `no-restricted-syntax` bans `dangerouslySetInnerHTML`.
  - `src/eslintConfig.test.ts` pins these rules in place.
  - So "one module owns the backend" is a real, enforced fact.
- **Diverged: the kebab-case rule for multi-word directories.** `team.md` says to use kebab-case. The backend has gone the other way: it now has six unseparated compound names (`guestaccess`, `chatmodule`, `guestcontext`, `hostnote`, `leadcapture`, plus `ratelimit`). The frontend does follow kebab-case (`places-ui`, `design-system`). The lead draft carries this rule over unchanged without noting that the backend never adopted it. This is the same kind of gap the draft rightly raises for staging.

### 2. Where the new pieces should sit (proposed placement, following existing precedent)
- **Bedrock client: a port with one adapter, chosen by config.**
  - Precedent today: `src/chat/provider.ts` defines `ChatProvider` and a `NullChatProvider` default. `wiring.ts` picks the implementation through `resolveChatProvider(config.chatProvider)`, which fails fast on an unknown value.
  - The import feature should get its **own** port, because structured extraction is a different operation from a chat reply. Suggested shape: `GuideReader` / `readGuide(text) → unknown`.
  - It should follow the same pattern: a Null default, the Bedrock adapter selected by a config value, and a fake in `tests/doubles/fake<Port>.ts`.
  - The AWS SDK client is built once in `wiring.ts`, so a later Bedrock `ChatProvider` can reuse it without importing it from another module.
  - There is a placement choice for design to make. Ports can sit in a top-level directory (as `src/chat/` does) or the adapter can sit inside its domain module (as `subscription/stripeAdapter.ts` does). Both precedents exist; pick one for this intent and state which.
- **Model output parsing: one module, one function.** It turns `unknown` into a typed draft, validated before anything else sees it.
  - The backend has no schema library today (no zod in `package.json`) and validates with hand-written parsers inside its route files.
  - Whether to add a library or write a guard function is a design decision. The practice that matters regardless: nothing outside this module reads the raw response, and the adapter returns `unknown`, never a cast type.
- **Code detection and redaction: a pure module, with a type that enforces the order.**
  - Door codes, alarm codes and Wi-Fi passwords must be removed before any text reaches Bedrock (C-T6, C-T7).
  - Suggested mechanism: the detector returns a branded `RedactedText` type, and the reader port accepts only `RedactedText`. Then "redact before sending" is checked by the compiler, not left to review. This is cheap and fits the existing type-aware lint setup.
- **PDF text extraction: a pure function from a `Buffer` to text and a page count, with no file-system access.**
  - It sits behind a narrow interface so scenario tests can use in-memory fixtures. This adds a new dependency and needs a dependency-audit check.
  - Upload limits (10 MB, 25 pages, type) should be set on the upload route with a per-route `bodyLimit`, plus either a single multipart parser or a raw `application/pdf` content-type parser for that route.
  - Do **not** raise Fastify's global 1 MB limit. That would widen every route in order to serve one.
- **Draft store and background job state: Postgres, not process memory.**
  - Production runs 2 to 6 tasks behind the load balancer, so a host polling for read progress can reach a different task from the one that started the read.
  - `wiring.ts` already records this lesson: the refresh-token store was moved to Prisma because an in-process store does not hold across tasks.
  - So the draft and its status (`reading` / `ready` / `failed`) live in a Prisma-backed repository with an in-memory double. The background read is resumable or failable from what the database holds, never from memory.
  - The existing `ratelimit/memoryStore.ts` per-process pattern is **not** a model to copy here.
- **Fit with onboarding.**
  - `onboarding/service.ts` already has `importFromPdf(propertyId, {succeeded, sections})`, which writes sections as drafts and never publishes them (BR3.5). It only accepts sections that were extracted somewhere else.
  - The import feature should feed that existing service method, or replace it explicitly. It should not run a second, parallel path into the guide repository.
  - If it lives in a new module, name it with one word, or in kebab-case if the interview restates the naming rule. Do not add a seventh unseparated compound name.
- **Frontend.**
  - `src/api/client.ts` is JSON-only today: it always sends `Content-Type: application/json` and passes the body through `JSON.stringify`. An upload needs a `FormData`/binary branch in that file, inside `src/api/`, not a `fetch` call from the wizard.
  - Polling for read status belongs in the API client or a hook, not in components.
  - The wizard's codes must never reach storage. The `localStorage` exceptions are named file by file, and the wizard must not get one. This matches the 2026-10-17 correction: codes are never in a draft, and a resumed draft re-asks for them.
  - The wizard's own screens go in their own directory under `src/owner/`, with pure logic files (draft mapping, code-confirmation state) named in camelCase alongside the components that use them. This matches `owner/property/detailsDraft.ts`.

### 3. Error handling
- **New failures become `AppError` subclasses in `src/lib/errors.ts`, each with a stable `code`.** Examples: unreadable or scanned PDF, too large, model refused, model output invalid, read timed out, spend cap reached.
  - The service turns provider errors (throttling, timeout, access denied) into these domain errors. Raw AWS SDK errors never reach the global error handler, which would otherwise answer with a generic 500.
- **Error messages and logged error objects must never contain model output or extracted text.**
  - A parse failure that does `throw new Error(\`bad output: ${raw}\`)` would leak guide content into logs through the error path, even though `LOG_REDACT_PATHS` is correct.
  - Redaction should stay structural, as `src/lib/logger.ts` already does it. If the new fields are logged at all, add their names to `LOG_REDACT_PATHS`. Do not rely on each call site remembering.
- **New codes reach the frontend through the contract chain the team already uses.**
  1. The backend contract delta (`docs/frontend-contract-delta.md`) is the source.
  2. `src/api/contract/errors.ts` and the discriminated union in `src/api/errors.ts` follow from it.
  3. `src/api/contract/PROVENANCE.md` is updated with the new digest.
  - The defined default for an unrecognised code already exists, so a code the frontend has not caught up with degrades safely rather than crashing.
- **Retries.** The chat service sets a precedent: one retry with backoff (BR7.3). For a billed model call, the retry count should be explicit and counted against the spend cap (C-T4), not inherited unexamined.

## Positions

AGREE: The proposed AI boundary (exactly one module calls Bedrock, exactly one module parses its output) matches the existing `ChatProvider` port pattern. I would add that the port accepts only a redacted-text type, so redaction before sending is checked by the compiler.
AGREE: The proposed upload boundary, specified as a per-route body limit and parser on the upload route only, not a raised global Fastify `bodyLimit`.
AGREE: The proposed AI testing practice. The fake should follow the existing `tests/doubles/fake<Port>.ts` naming and cover malformed output, an empty result, a refusal, a timeout and throttling.
AGREE: Keeping prompt and document content out of logs. I would extend it to error messages and thrown-error payloads and enforce it through `LOG_REDACT_PATHS`, not call-site discipline.
AGREE: The proposed shared-presentational-folder practice. `src/places-ui/` is the existing example.
OBJECT: The Code Style section carries "kebab-case multi-word directories" as unchanged baseline, but the backend has six unseparated compound directory names and has never adopted it. Raise this as an observed divergence, alongside staging, so the interview either restates the rule or confirms that new backend modules follow it.
OBJECT: The draft does not say where the import draft and background-read state live. Given 2 to 6 production tasks and the refresh-token-store precedent, propose as practice that cross-request state is kept in Postgres behind a repository with an in-memory double, never in process memory.
OBJECT: The evidence's "Not read in depth … layout and naming conclusions rely on the baseline" should be replaced with the verified facts in Contribution §1: the boundary rules are lint-enforced in the frontend, and the backend ports-and-adapters layering and `wiring.ts` composition root are intact.
