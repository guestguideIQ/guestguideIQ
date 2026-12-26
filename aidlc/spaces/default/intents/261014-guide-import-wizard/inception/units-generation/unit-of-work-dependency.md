# Unit Dependencies: Guide Import Wizard

Sources: `unit-of-work.md`, `../domain-design/components.md` dependency edges, and `units-generation-questions.md` Q3.

## Dependency Graph

```yaml
units:
  - name: u1-import-api
    kind: service
    depends_on: []
  - name: u2-import-design-system
    kind: library
    depends_on: []
  - name: u3-import-wizard
    kind: ui
    depends_on: [u1-import-api, u2-import-design-system]
  - name: u4-privacy-policy
    kind: ui
    depends_on: [u1-import-api]
```

```mermaid
flowchart LR
  U1[u1-import-api] --> U3[u3-import-wizard]
  U2[u2-import-design-system] --> U3
  U1 --> U4[u4-privacy-policy]
```

Text version: u3 depends on u1 and u2; u4 depends on u1; u1 and u2 depend on nothing. Arrows point from the unit depended on to the unit that depends on it. The graph has no cycle.

## Integration Points

| From | To | Integration | Source |
|---|---|---|---|
| U3 | U1 | HTTP API: start import (upload or text), status, contents, edit, code check, save, delete, usage left; the error envelope with new codes | components `ApiClient` → `GuideImport` |
| U3 | U2 | Component imports: FilePicker, StepProgressList, extended RadioGroup and CheckboxGroup | components `GuideImportWizard` → `DesignSystem` |
| U4 | U1 | No runtime link; the policy's statements must match U1's behaviour and settings (retention, discard, logs, backups) | US9.1 |
| U3 | U4 | A link from the import screen to the published policy URL | AC2.2.1 |

## Parallel Development

- U1 and U2 have no dependency between them and can be built at the same time.
- U3 needs U1's API contract (contract design) and U2's components; it can start against mocks once the contract is fixed.
- U4 can be drafted at any time but is finished after U1 so its statements are true.

## Assumptions & Open Questions

- U3 depending on U1 means on U1's agreed contract; U3's mocked-network tests can run before U1 is deployed. [assumption]
