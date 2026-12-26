# Discovered Rules (re-run, intent 261014-guide-import-wizard)

Only hard constraints the human stated or confirmed are listed. The nine interview answers were selected by the orchestrator and confirmed by the human with "Accept all" on 2026-10-17, then confirmed again in the consolidated summary. Of those, two are hard constraints in `ALWAYS`/`NEVER` form (Q3, Q5). The rest are practices, recorded in `team-practices.md`, not rules. Rules already stamped in `project.md` are not repeated here.

## Mandated

- ALWAYS keep AI-service request logging switched off, team-wide, and verify that it is off with an automated check rather than by the rule alone (Q5).

## Forbidden

- NEVER call the real AI model in automated checks (merge checks or any automated test run); a deterministic fake stands in for it, and reading quality is judged by hand on made-up guides before release (Q3).
- NEVER log guide text, door or other codes, uploaded files, or what is sent to or returned by an AI service, anywhere in the product (Q5).
