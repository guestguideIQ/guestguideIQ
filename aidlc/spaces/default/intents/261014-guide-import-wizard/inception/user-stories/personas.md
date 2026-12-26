# Personas: Guide Import Wizard

Sources: the intent statement and stakeholder map (`../../ideation/intent-capture/`), the requirements, and `user-stories-questions.md` Q1.

## P1. Dana, the new host (primary)

- **Role:** a US short-term-rental host signing up to GuestGuideIQ, often with one or two properties.
- **Goals:** get a usable guide published quickly; reuse the house guide PDF or listing text they already wrote; keep door and alarm codes out of anything they did not mean to share.
- **Pain points:** retyping a 10–25 page guide; not knowing what an AI service will do with their content; losing work if they have to stop halfway.
- **Context:** sets up on a laptop, sometimes finishes on a phone; may leave mid-way and come back days later.

## P2. You, the product owner (secondary)

- **Role:** builds, runs and pays for GuestGuideIQ.
- **Goals:** the import costs no more than about $20 a month; nothing sensitive reaches logs or the AI service; you can tell whether the import helps hosts publish sooner.
- **Pain points:** AWS cannot cap Bedrock spend; there is no on-call rota, so alerts must be few and meaningful.

## P3. The guest (affected, not a user of the wizard)

- **Role:** a traveller who opens the host's guide from a stay link.
- **Goals:** accurate check-in details and directions.
- **Why here:** a code the host kept is shown to guests, and a code the host did not mean to keep must never reach them.

## Priority and Relationships

P1 is the user every first-release story serves. P2's stories guard cost and safety around P1's flow. P3 is reached only through what P1 saves.
