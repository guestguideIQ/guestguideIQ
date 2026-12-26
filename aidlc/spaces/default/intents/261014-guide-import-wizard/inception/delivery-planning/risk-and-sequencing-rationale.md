# Risk and Sequencing Rationale: Guide Import Wizard

A **Bolt** is one build pass over a piece of the work that ends in something that runs; a **walking skeleton** is a minimal version that runs the whole way through, built early to prove the pieces connect. Sources: `delivery-planning-questions.md`, `bolt-plan.md`, the feasibility RAID log, and the unit dependency graph.

## Heuristic

Risk first, then walking skeleton, then dependency order (Cohn's risk-and-value ordering, with the walking skeleton from Cockburn). No weighted scoring model (such as Weighted Shortest Job First) is used: with one builder and a strict dependency chain, only U2 and U4 have any freedom in order, and moving them changes no delivered value (Q2).

## Why This Order

1. **B1 trial first.** Reading quality (A1) and code detection (A2) are untested, and a missed code reaching guests (R1) is the highest-impact risk. Everything else depends on both working. The trial costs little and can stop the plan before the wizard is built (scope Q4).
2. **B2 skeleton, backend half.** The AI service and the one-transaction save are new and cannot be proven by automated checks, which never call the real model; one real call by hand proves the integration early (practices Q2).
3. **B3 backend complete** before any owner-app work, because the backend merges first (team practice) and U3 depends on U1's contract.
4. **B4 shared components** next, because U3 depends on them; they hold no rules and are low risk.
5. **B5 skeleton, owner-app half,** first in U3, so the full thin slice is demonstrated before the rest of the wizard.
6. **B6** completes U3.
7. **B7 privacy policy** last, so its statements describe the finished behaviour; the release waits for it (scope Q5).

## Deviations From the Dependency Graph

- **The walking skeleton is split across two units** (B2 in U1, B5 in U3). The practice describes one slice through the review page; the workflow builds one unit at a time, and a Bolt spanning two repositories would need two pull requests merged together. The full slice is therefore demonstrated at B5, after U1 is complete rather than straight after B2. Accepted cost: the end-to-end proof comes later than a single cross-repo Bolt would give (Q3).
- **U2 could be built in parallel with U1** per the graph; it is built after U1 because there is one builder (Q4).

## Assumptions & Open Questions

- If B1 fails its bar twice, the order after B1 is revisited with you. [assumption]
