# Architecture — `guestguideiq-frontend`

> **Freshness.** Owner onboarding, property details, guide editor, the API boundary, the design-system barrel and CI were re-read on 2026-10-17 at `c9bbbf6`. Guest Places, curation and infra prose is *preserved* from the 2026-09-30 scan at `09edbf7` and was not re-verified; #39 to #42 have since changed the Places area.

## Architecture Analysis

### System Overview

A single-page application (React 19, TypeScript, Vite 7) built into a static bundle. It is served from an S3 site bucket behind a CloudFront distribution with a strict response-headers policy, one stack per environment (`infra/lib/frontend-stack.ts`). The SPA calls the separate `guestguideiq-app` REST API cross-origin with bearer tokens. A second S3 bucket holds media.

Two surfaces share one bundle and one routing function:

- **Owner app**: every path except `/s/<token>`.
- **Guest guide**: `/s/<token>`.

Routing is a regex over `window.location.pathname` in `src/App.tsx` (preserved). `react-router-dom` is declared in `package.json` but was not found imported.

### Architectural Style

A layered modular monolith on the client, organised by the unit decomposition of intent `260907-frontend-app` (u1 to u9). Imports flow downward only:

```
UI (owner/*, guest/*)  ->  view state / pure view modules  ->  api/client.ts  ->  fetch
                                  |                              |
                           design-system (u2)            api/contract (u1, types)
```

Evidence:
- ESLint `no-restricted-globals` bans `fetch` outside `src/api/**` (and `localStorage`/`sessionStorage` outside named files). `src/eslintConfig.test.ts` asserts the ban is in place.
- Raw-HTML sinks are banned by lint (`no-restricted-syntax`).
- Every client method returns `Result<T>` and never throws.
- `errors.ts` is the only module that reads an HTTP status.

### Component Relationships

```mermaid
flowchart TD
  App["App.tsx router (regex on pathname)"]
  OwnerApp["owner/OwnerApp + shell"]
  Onb["owner/guide/OnboardingFlow"]
  GE["owner/guide/GuideEditor"]
  SG["owner/guide/ShrinkGuardDialog"]
  PDF["owner/property/PropertyDetailsForm"]
  DD["owner/property/detailsDraft.ts"]
  Prev["owner/guide/GuestPreviewFrame"]
  LC["owner/billing/LocalityCuration"]
  PP["owner/billing/PlacePicker"]
  Guest["guest/* surface"]
  GGV["guest/guide/GuestGuideView"]
  Client["api/client.ts (only fetch site)"]
  Err["api/errors.ts"]
  Rep["api/replay.ts"]
  Sess["session/ SessionManager"]
  Contract["api/contract (types, paths)"]
  DS["design-system (16 primitives, tokens)"]
  API[("guestguideiq-app REST API")]

  App --> OwnerApp
  App --> Guest
  OwnerApp --> Onb
  OwnerApp --> GE
  OwnerApp --> PDF
  OwnerApp --> LC
  Onb --> PP
  LC --> PP
  GE --> SG
  GE --> Prev
  Prev --> GGV
  Guest --> GGV
  PDF --> DD
  Onb --> Client
  GE --> Client
  PDF --> Client
  LC --> Client
  Guest --> Client
  Client --> Err
  Client --> Rep
  Client --> Sess
  Client --> Contract
  OwnerApp --> DS
  Guest --> DS
  Client --> API
```

Text fallback: `App.tsx` dispatches to the owner tree or the guest tree. The owner tree mounts `OnboardingFlow` (which embeds `PlacePicker` in its review step), `GuideEditor` (which uses `ShrinkGuardDialog` and shows `GuestPreviewFrame`), `PropertyDetailsForm` (which builds its saves with `detailsDraft`) and the curation panel. The preview and the guest surface both render `GuestGuideView`. Every screen reaches the backend only through `api/client.ts`, which uses `errors.ts`, `replay.ts`, the session manager and the contract types.

### Interaction Diagrams

**1. Owner advances an onboarding step (server-driven, forward-only)**

```mermaid
sequenceDiagram
  participant H as Host browser
  participant OA as OwnerApp
  participant OF as OnboardingFlow
  participant C as api/client.ts
  participant B as guestguideiq-app
  H->>OA: open app or switch property
  OA->>C: getOnboarding(propertyId)
  C->>B: GET /v1/properties/:id/onboarding
  B-->>C: OnboardingState with currentStep and completed
  C-->>OA: Result
  OA->>OF: render at currentStep
  H->>OF: Start from scratch (content_source)
  OF->>C: startFromScratch(propertyId)
  C->>B: POST .../onboarding/content-source/scratch with empty body
  B-->>C: new OnboardingState, or 409 if not the current step
  C-->>OF: Result
  OF->>OF: advance() follows result currentStep
```

Text fallback: `OwnerApp` reads the onboarding state on mount and on every property switch (`OwnerApp.tsx:155-174`, skimmed). `OnboardingFlow` renders whatever step the server reports. Each button posts a JSON body to the step's endpoint and then follows the step the server returns. Out-of-order calls return 409. Nothing the host submitted can be read back, only `currentStep` and `completed`. The `content-source/pdf` endpoint is defined in `paths.ts` but has no caller.

**2. Owner saves the guide (full replace, shrink guard)**

```mermaid
sequenceDiagram
  participant H as Host browser
  participant GE as GuideEditor
  participant SG as ShrinkGuardDialog
  participant C as api/client.ts
  participant B as guestguideiq-app
  GE->>C: getGuide(propertyId)
  C->>B: GET /v1/guides/:propertyId
  B-->>C: OwnerGuideView (creates an empty draft on first read)
  C-->>GE: Result, kept as the baseline
  H->>GE: edit sections and save
  GE->>GE: removedSections compares titles with the baseline
  alt sections would be removed
    GE->>SG: ask the host to confirm
    SG-->>GE: confirm or cancel
  end
  GE->>C: saveGuide(propertyId, sections)
  C->>C: guard: body is an object, sections is an array
  C->>B: PATCH /v1/guides/:propertyId with the full section list
  B-->>C: OwnerGuideView or error envelope
  C-->>GE: Result
```

Text fallback: the editor loads the guide (whose first read creates an empty draft) and keeps it as a baseline. On save it compares section titles with the baseline (`GuideEditor.tsx:179-183`). If any would disappear, `ShrinkGuardDialog` asks the host to confirm. The client checks the outgoing body (BR3.1, BR3.2) and sends the full list, replacing what the server holds. If the session expires mid-save, the guide save is classified `replay-write-fresh` and the editor supplies fresh bytes through a registered handler (`GuideEditor.tsx:153-168`).

**3. Owner saves property details (partial update)**

```mermaid
sequenceDiagram
  participant H as Host browser
  participant F as PropertyDetailsForm
  participant D as detailsDraft.ts
  participant C as api/client.ts
  participant B as guestguideiq-app
  F->>C: getPropertyDetails(propertyId)
  C->>B: GET /v1/properties/:id
  B-->>C: PropertyDetails
  F->>D: draftFromDetails
  H->>F: edit fields and save
  F->>D: validateDraft, then buildUpdate
  D-->>F: only changed keys, null for cleared
  F->>C: updatePropertyDetails(propertyId, update)
  C->>B: PATCH /v1/properties/:id
  B-->>C: PropertyDetails or VALIDATION_FAILED with field details
  C-->>F: Result
```

Text fallback: the form offers no save until the saved values have loaded. It turns them into a draft, validates the draft with rules that mirror the server, and sends only the fields that changed (absent means leave, `null` means clear). Field-level `details` from a validation error stay attached to their fields.

**4. Authenticated owner request with an expired token** (preserved)

```mermaid
sequenceDiagram
  participant UI as Owner component
  participant C as api/client.ts
  participant S as SessionManager
  participant R as api/replay.ts
  participant B as guestguideiq-app
  UI->>C: any owner call
  C->>B: request with bearer token
  B-->>C: 401
  C->>S: refresh (single flight, shared by concurrent 401s)
  S->>B: refresh token
  alt refresh succeeds
    B-->>S: new tokens
    C->>B: retry original request once (guards re-run)
    B-->>C: response
  else session ended
    C->>R: classifyReplay(method, path)
    R-->>C: reissue-read, replay-write-fresh or no-replay
  end
  C-->>UI: Result
```

Text fallback: concurrent 401s collapse into one refresh, and the original request is retried once with its body guards re-run. If the session has ended, `replay.ts` decides what happens after sign-in: reads are reissued, guide saves are replayed with fresh bytes, and onboarding writes and unclassified writes are not replayed.

**5. Guest opens a stay link and views the Places tab** (preserved, not re-verified)

```mermaid
sequenceDiagram
  participant G as Guest browser
  participant App as App.tsx
  participant GS as GuestSurface
  participant C as api/client.ts
  participant B as guestguideiq-app
  participant V as GuestGuideView
  G->>App: load /s/token
  App->>GS: render guest surface
  GS->>C: getStay(token)
  C->>B: GET stay view (X-Locality-Domain)
  B-->>C: GuestStayView or error envelope
  C-->>GS: Result
  GS->>V: favoritedPOIs, property, stay, locality
  V-->>G: tabs with grouped PlaceCards
```

Text fallback: the guest surface loads the stay once and hands the host-picked places to `GuestGuideView`, which renders the tabs and the grouped place cards. #39 to #42 added filters and a property-time-zone "today" after this was recorded.

### Data Flow

- **Read path**: backend JSON -> `client.ts` (typed by `api/contract`) -> `Result<T>` -> screen -> pure view modules -> presentational components.
- **Write path** (owner only): screen -> client method -> outgoing guards -> `fetch` with a JSON body -> `Result<T>`. Writes never auto-retry. No cache layer exists; screens hold state locally and re-read after a change.
- **Request encoding**: `send()` sets `Content-Type: application/json` whenever a body is present and `JSON.stringify`s it (`client.ts:463-514`). There is no multipart, `FormData`, `Blob` or `File` path, and no `AbortController` or timeout in `src/api/`. A `FormData` would type-check (body is `unknown`) but serialise to `{}`.
- **Long-running work**: none today. No owner screen polls. The only timer patterns are guest-side (`src/guest/guide/useMomentRefresh.ts`) and in the session refresh lock.
- **Theming** (preserved): locality brand -> typed design tokens as CSS custom properties, never injected style tags.

### Security posture

Deployed headers (`infra/lib/frontend-stack.ts`, CSP directives re-checked 2026-10-17):

- CSP: `default-src 'self'`, `script-src 'self'` (no hashes, no nonces), `connect-src 'self' <api origin>`, `img-src 'self' data:`, `style-src 'self'`, `font-src 'self'`, `object-src 'none'`, `frame-ancestors 'none'`. **No `worker-src`**, so workers fall back to `script-src 'self'`. `modulePreload.polyfill: false` keeps inline scripts out of the build.
- `Referrer-Policy: no-referrer` globally, because the guest URL carries a live credential (preserved).
- `Permissions-Policy: geolocation=()` (preserved).

Consequences for the guide-import intent:

1. **Client-side PDF reading is constrained.** A library such as pdf.js needs a worker. It must be bundled and served from `'self'`; a blob or CDN worker would be blocked in production but not in local development, where no CSP applies.
2. **Uploads go to the API origin only.** `connect-src` allows `'self'` and the API origin, so a direct browser upload to a third-party or presigned storage origin would need a CSP change.
3. **Codes are secrets.** Door and alarm codes found by an import need the same never-log handling as the wifi password.

Consequences for Google Maps (preserved from the places-filters scan): the Maps JS API cannot load under this CSP; a referrer-restricted key conflicts with `no-referrer`; a `VITE_*` key would trip the built-output secret scan.

### Key Design Decisions (observed)

| Decision | Evidence | Implication |
|---|---|---|
| One API client, `Result<T>`, never throws | `client.ts`, ESLint globals ban | New import endpoints land in `api/contract` + `client.ts` only |
| JSON-only transport | `client.ts:463-514` | A file upload needs a deliberate new branch in `send()`; pasted text fits the existing path |
| Outgoing body guards | `client.ts:147-208` (BR3.1-BR3.3) | Non-GET writes must carry an object body; guards re-run after refresh |
| Writes never auto-retry | BR3.4 in `client.ts` | A slow upload that times out becomes an indeterminate `TRANSPORT_FAILURE` the UI must explain |
| Replay classified by path | `replay.ts:87-90` | Anything under `/onboarding/` is never replayed; a draft endpoint elsewhere is unclassified unless a rule is added |
| Server-held, forward-only onboarding | `entities.ts:152-162`, `OnboardingFlow.tsx` comments | New UI goes inside an existing step; resume needs server state |
| Hand-written contract with provenance digests | `api/contract/PROVENANCE.md` | Every contract change also updates `PROVENANCE.md` |
| One shared guide renderer for guest and preview | `GuestPreviewFrame.tsx` | Imported sections preview with the real guest component |
| Strict static CSP | `frontend-stack.ts` | Any worker or third-party origin is a security decision |

### Improvement Opportunities

- Give `OnboardingFlow.advance()` the client's `Result<OnboardingState>` type instead of an ad-hoc cast union, and show field `details` for every field rather than only `'name'`.
- Add a request timeout and cancellation in `send()` before adding long-running calls.
- Converge the two test styles on network-boundary (MSW) substitution for flows.
- Preserved: unify `placeGroups.ts` and `curationView.ts` (may be resolved by #39 to #41, not re-verified); remove the unused `react-router-dom`; restore the staging stack and an enforced production reviewer.
