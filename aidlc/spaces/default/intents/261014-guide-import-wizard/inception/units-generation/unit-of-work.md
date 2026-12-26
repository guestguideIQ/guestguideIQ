# Units of Work: Guide Import Wizard

Sources: `../domain-design/components.md` (25 components) and `decisions.md` (ADR-001 to ADR-011), `../requirements-analysis/requirements.md`, `../user-stories/stories.md`, and `units-generation-questions.md` (Q1–Q3, orchestrator-selected and confirmed by you).

Boundary strategy: one unit per repository and kind of work, so each unit merges through one repository's pull-request checks (team practice). The design-system pieces are their own unit because the wizard builds on them and they carry their own tests, as in the places-filters work.

| Unit ID | Directory | Kind | Repo | Complexity | Deployment |
|---|---|---|---|---|---|
| U1 | `u1-import-api` | service | `guestguideiq-app` | XL | Deployed with the existing backend service (embedded) |
| U2 | `u2-import-design-system` | library | `guestguideiq-frontend` | M | Shared, shipped inside the owner app |
| U3 | `u3-import-wizard` | ui | `guestguideiq-frontend` | L | Deployed with the existing owner app (embedded) |
| U4 | `u4-privacy-policy` | ui | marketing site (workspace root repo) | S | Deployed with the marketing site (embedded) |

## U1 — u1-import-api (service)

- **Owns components:** GuideImport, ImportIntake, CodeRedaction, GuideReader, ImportReadingRunner, ImportStore, ImportUsage, ImportSave, ReadingTrial (new); Onboarding, Guide, AppRuntime, InfraU1, CiPipeline (changed). Depends on Property and Identity unchanged.
- **Delivers:** the import routes and lifecycle; upload limits, PDF text extraction on a worker thread and scan detection; code detection with tokens; the AI port with a fake and the Bedrock adapter, and the one output parser; in-process background reading with database state and the 10-minute lazy timeout; the import store and the usage and spend guard; the one-transaction save that advances onboarding and replaces the `importFromPdf` stub; section append and the first-published date; log masking; Bedrock permission and budget alert in the infrastructure code; the pre-deploy retention check; and the reading trial script, built first.
- **Entities:** PropertyImport, ImportUsageRecord, MonthlyImportSpend (new); GuideContent gains `firstPublishedAt`; OnboardingProgress unchanged in shape.
- **Notes and constraints:** the reading trial comes first and its real data never enters the repository (US11.1). Review findings carried from domain design: reading-attempt identity (R-01), the cross-module transaction mechanism and sections row lock (R-02), the default charge for a lost reading (R-03), atomic reserve-and-check (R-04), single timestamp ownership (R-05), save carrying the version (R-06). Never call the real model in automated checks; never log guide text, codes, uploads or AI input and output (team rules).

## U2 — u2-import-design-system (library)

- **Owns components:** DesignSystem (changed): the new FilePicker and StepProgressList, and the extensions to RadioGroup (no option chosen, error message) and CheckboxGroup (error message).
- **Delivers:** reusable, accessible components with their own tests and no knowledge of imports.
- **Notes:** no rules about imports live here (project rule: shared presentational pieces hold no rules). It realises the shared rules SR3 and SR4 in components, and the file control and progress pieces of AC2.1.2 and AC4.3.1; it owns no story of its own (see the story map).

## U3 — u3-import-wizard (ui)

- **Owns components:** GuideImportWizard, ImportSession (new); ApiContract, ApiClient, OwnerGuide, Mocks (changed). Depends on DesignSystem (U2), OwnerProperty unchanged, and U1's API.
- **Delivers:** the six screens and four dialogs from the refined mockups; the import session hook that polls status and holds found codes in page memory only; the upload branch in the API client; the import types and mock handlers; the content source step's new choice and import notice.
- **Notes:** the only module that calls the backend is the API client (team rule); codes never reach browser storage; frontend tests run in UTC.

## U4 — u4-privacy-policy (ui)

- **Owns components:** PrivacyPolicyPage (new), on the marketing site.
- **Delivers:** the published privacy policy, each statement listed beside the code or setting that makes it true, presented to you as a draft, not legal advice.
- **Notes:** a release gate (AC9.1.4): the import is not released until you approve the policy. Its statements depend on U1's final behaviour, so it is finished after U1.

## Assumptions & Open Questions

- The privacy page lives on the marketing site, as domain design assumed. [assumption]
- U2 owns no story by itself; the traceability check counts stories per unit, so U2 shows none. This is the honest classification, disclosed rather than forced. [assumption]
- Build order is chosen in delivery planning; Q3's order is the input. [assumption]

## Review

**Verdict:** READY
**Reviewer:** aidlc-architecture-reviewer-agent
**Iteration:** 1

The unit split is sound and implementable. All 25 catalogue components are accounted for: 22 owned by U1 (14), U2 (1), U3 (6) and U4 (1), and the three unchanged ones named as dependencies. All 30 stories are assigned to exactly one unit and the story-map owners match every traceability target. The yaml edge block is well formed and acyclic, the six domain-design findings are carried into the U1 notes, the kinds are reasonable, and the U2 disclosure is honest. The issues below are accuracy and clarity fixes, not blockers.

### Findings

**R-01 (Minor).** Location: unit-of-work-story-map.md, Coverage Verification.
Issue: The stated counts are wrong: the map assigns 16 stories to U1 and 13 to U3, not 17 and 12.
Required action: Correct the counts to U1 16, U3 13, U4 1, U2 0.
Status: New

**R-02 (Minor).** Location: unit-of-work-dependency.md, yaml block for u4-privacy-policy and Integration Points.
Issue: The u4 to u1 edge is a release-order constraint, not a code dependency, and nothing says so; nor is it said whether U3 needs a deployed policy URL before it ships.
Required action: State that the u4 to u1 edge is a content-accuracy ordering, and that U3 needs only the agreed policy URL.
Status: New

**R-03 (Minor).** Location: unit-of-work.md, U1 Delivers and Complexity.
Issue: U1 is XL and bundles the whole backend without naming where it would split.
Required action: Name the split line: the import API (GuideImport through ImportSave) versus the platform pieces (InfraU1, CiPipeline, retention check).
Status: New

**R-04 (Minor).** Location: unit-of-work.md, U1 and U2 Owns components.
Issue: The three unchanged components are only mentioned as dependencies, with no rule for them.
Required action: Say the three unchanged components are referenced and not owned by any unit.
Status: New
