# Accessibility Checklist: Guide Import Wizard

Target: **WCAG 2.2 Level AA** on every new screen and dialog (NFR6). Screen and state IDs match `mockups.md`; behaviour is specified in `interaction-spec.md`. Each item names the success criterion (SC) and the story criterion it satisfies. Items marked **manual** are checked by a person in a real browser with a screen reader until a browser test tool is chosen (SR4); the rest are expected to be provable by scenario tests on focus, names and roles.

The team's automated accessibility check is advisory and is **not wired in CI** today (team practices, Testing Posture); nothing below assumes it runs.

## How to read the checklist

- **Focus on arrival** means where focus is when the screen first appears inside the wizard.
- **Masked code reading rules** (MC1–MC7) and **dialog rules** (DR1–DR7) are stated once and referenced per screen.
- Contrast is met by the owner app's existing tokens (`src/design-system/tokens/tokens.css`); no new colour is introduced.

## Shared rules

### Dialog rules (SR3) — apply to D1, D2, D3, D4

| ID | Check | SC | Story |
|---|---|---|---|
| DR1 | The dialog is modal and named by its question (its `h2` title) | 4.1.2, 1.3.1 | SR3; AC1.3.1, AC4.5.1, AC6.5.1 |
| DR2 | Focus starts on the safe option ("Keep my import", "Keep reading", "Keep checking", "Cancel"), which is first in the dialog | 2.4.3, 3.3.4 | SR3 |
| DR3 | Escape chooses the safe option | 2.1.1, 2.1.2 | SR3 |
| DR4 | On closing by the safe option, focus returns to the button that opened the dialog; on the destructive option, focus goes to the landing heading named in `interaction-spec.md` | 2.4.3 | SR3; AC4.5.2, AC6.5.1 |
| DR5 | The destructive option names its effect in its text ("Delete and start from scratch", "Stop and delete", "Delete"), not only by colour | 1.4.1, 2.4.6 | SR3 |
| DR6 | Tab stays inside the dialog and the page behind is inert while it is open | 2.1.2, 2.4.3 | SR3 |
| DR7 | Buttons are at least 24×24px (owner app buttons are 44px tall); on a phone the dialog is one column with no sideways scroll | 2.5.8, 1.4.10 | SR3, SR4 |

### Masked code reading rules — apply to S5 and S6

| ID | Check | SC | Story |
|---|---|---|---|
| MC1 | Before Show, a screen reader hears "hidden" where the code is, never the code; the visual dots are hidden from assistive technology | 1.3.1, 4.1.2 | AC5.1.2 |
| MC2 | Show is a toggle button named "Show <type>" (for example "Show door code") with its pressed state reported, in both states | 4.1.2 | AC5.1.2 |
| MC3 | After Show, the code is readable when the host moves to it, and is never announced on its own: no live region, no announcement, no focus move to it | 4.1.3 (not triggered by design) | AC5.1.2 |
| MC4 | A code never appears in a button name, error message, announcement, page title, address or tooltip | 1.3.1 | AC5.1.2; team Code Style |
| MC5 | The typed field on re-entry is masked, has its own "Show typed <type>" toggle with a pressed state, is not offered for autofill, accepts paste, and is never written to browser storage | 4.1.2, 1.3.5 (purpose deliberately not declared), 3.3.8 (paste allowed) | AC5.2.2 |
| MC6 | Kept-code chips are named by type only ("Door code you chose to keep"), never by value | 4.1.2 | SR1; AC6.1.3 |
| MC7 | The Original text panel shows "[removed]" for every code, so reading the panel never reads a code | 1.3.1 | AC6.2.1 |

## S1. Start step

| Check | SC | Story |
|---|---|---|
| The step's prompt is an `h2` under the existing `h1`, inside `main` | 1.3.1, 2.4.6 | AC1.1.1 |
| Arriving from inside the wizard (Back, after Delete, after D1/D2/D3) puts focus on the `h2` | 2.4.3 | AC6.5.1, AC4.5.2 |
| "Import my existing guide" and "Start from scratch" are real buttons named by their visible text; the card description is not in the name | 2.5.3, 4.1.2 | AC1.1.1 |
| When unavailable (limit, pause), the import button stays focusable and its reason is its description and visible text, not only a dimmed look | 1.4.1, 4.1.2, 3.3.1 | AC1.1.3, AC8.1.1, AC8.2.2 |
| The import notice is announced when the step opens; its region is present before its text arrives | 4.1.3 | AC1.2.5 |
| The notice's actions ("Continue checking", "See progress", "Try again", "Delete this import") are reachable by Tab in reading order | 2.1.1, 2.4.3 | AC1.2.1, AC1.2.3, AC1.2.4 |
| "Delete this import" and "Start from scratch" with an import use DR1–DR7 | see DR | AC1.2.1, AC1.3.1 |
| Notice uses an icon and a hidden word (Information/Warning), not colour alone | 1.4.1 | AC1.2.1 |
| At 320px and 375px the cards stack with no sideways scroll | 1.4.10 | SR4 |

## S2. Import your guide

| Check | SC | Story |
|---|---|---|
| Focus on arrival is the `h2` "Import your guide"; from "Try again" when the file must be chosen again, focus is the file control | 2.4.3 | AC2.1.1, AC4.3.5 |
| The source choice is a radio group named "What do you have?", not a tablist; arrow keys move the choice; choosing never submits or changes context | 1.3.1, 4.1.2, 3.2.2 | AC2.1.1 |
| The file picker is fully keyboard-operable through "Choose a file"; dropping a file is never the only way | 2.1.1, 2.5.7 | AC2.1.2 |
| On a touch device the control says "Choose a file" only; the drop wording appears only where dropping is possible | 3.3.2 | AC2.1.2 |
| The picker's label and "Up to 25 pages and 10 MB." are linked to the button; the text box shows "Up to 20,000 characters" as its linked description before any input | 3.3.2 | AC2.1.2 |
| The running character count is visible and not announced per keystroke | 4.1.3 (deliberately quiet) | AC2.1.2 |
| Every refusal appears under its control, is linked to it as its error, is announced once, and says what to do next | 3.3.1, 3.3.3, 4.1.3 | AC2.1.3, AC2.1.4 |
| Refusals are text with an error icon and hidden word, not a red border alone | 1.4.1 | AC2.1.3 |
| Pressing "Read my guide" with the US box unticked sends nothing and moves focus to the box with "Tick this to continue" linked as its error | 3.3.1, 2.4.3 | AC2.2.2 |
| "Read my guide" is never disabled to mean "not ready"; it stays focusable | 2.1.1 | AC2.2.2 |
| While uploading, the button keeps its name, reports busy, ignores a second press; "Uploading your guide…" is announced once | 4.1.2, 4.1.3 | AC2.1.5 |
| "Your guide didn't upload. Check your connection and try again." is announced once and focus is not moved | 4.1.3 | AC2.1.6 |
| "How we handle your guide" is an `h3` with a list; the privacy policy is a link with a meaningful name | 1.3.1, 2.4.4 | AC2.2.1 |
| The not-in-the-US line is plain text before its "Start from scratch" button | 1.3.2 | AC2.2.3 |
| The imports-left line is text, readable in order after the heading | 1.3.2 | AC2.3.1 |
| Targets: radio rows, checkbox row, "Choose a file", "Remove", "Read my guide" are at least 24×24px (44px in the owner app) | 2.5.8 | SR3 (size), SR4 |
| At 320px and 375px: one column, no sideways scroll, long file names wrap | 1.4.10 | AC2.1.7, SR4 |

## S3. Reading your guide

| Check | SC | Story |
|---|---|---|
| Focus on arrival is the `h2` "Reading your guide" | 2.4.3 | AC4.3.1 |
| The step list is an ordered list; each step's state is written as a word ("Done", "In progress"), not shown by icon or colour alone | 1.3.1, 1.4.1 | AC4.3.1 |
| "Reading sections and details" finishing is announced once; no repeated progress announcements | 4.1.3 | AC4.3.1 |
| "This is taking longer than usual. You can leave and come back." is announced once at 3 minutes and does not move focus | 4.1.3 | AC4.3.2 |
| "We lost the connection. Trying again…" is announced once, not on each retry, and does not move focus | 4.1.3 | AC4.3.4 |
| No time limit applies to the host: they may leave and return at any time | 2.2.1 | AC4.3.3, US4.6 |
| The spinner stops under reduced motion; the state word remains | 2.2.2, 2.3.3 | AC4.3.1 |
| "Stop and delete" uses DR1–DR7; the "still counts" line in D2 appears only once the AI service was called | see DR | AC4.5.1 |
| At 320px and 375px, state words move under each step with no sideways scroll | 1.4.10 | SR4 |

## S4. We couldn't read this guide

| Check | SC | Story |
|---|---|---|
| Focus on arrival is the `h2` "We couldn't read this guide"; the message is next in reading order | 2.4.3, 1.3.2 | AC4.4.4 |
| Each variant's message is the exact story text; the almost-nothing variant adds "This still counted as one of your 5 imports this month." | 3.3.3 | AC4.4.1, AC4.4.2, AC4.4.3, Q2 |
| Every variant offers a way forward by keyboard ("Try another file", "Paste listing text", "Try again", "Start from scratch") | 2.1.1, 3.3.3 | AC4.4.1–AC4.4.3 |
| "Try another file" and "Paste listing text" land with focus on the matching input on S2 | 2.4.3 | AC4.4.1 |
| "Start from scratch" with an import uses DR1–DR7 | see DR | AC1.3.1 |
| At 320px and 375px the buttons stack full width | 1.4.10 | SR4 |

## S5. Check codes and passwords

| Check | SC | Story |
|---|---|---|
| Focus on arrival is the `h2` "Check codes and passwords" (first pass and re-entry) | 2.4.3 | AC5.1.1 |
| Each code is a `fieldset` whose legend is its type; Keep/Discard is a radio group named "What happens to this <type>?" | 1.3.1, 4.1.2 | AC5.1.1 |
| MC1–MC4 hold for every code on the first pass | see MC | AC5.1.2 |
| Neither Keep nor Discard is chosen in advance on the first pass | 3.3.4 | AC5.1.3 |
| "Guests with your link will see it." is part of Keep's description for door and alarm codes, read with the option before it is chosen | 3.3.2 | AC5.1.5 |
| "Continue to review" stays enabled; with a code unanswered it moves focus to that group with "Choose Keep or Discard" linked as its error | 3.3.1, 2.4.3 | AC5.1.3 |
| A code whose place was lost shows "We couldn't tell where this went" in text | 1.3.1 | SR2 |
| Re-entry: the AC5.2.1 notice is announced once on arrival, after the heading | 4.1.3 | AC5.2.1 |
| Re-entry: earlier Discard choices are shown chosen; earlier Keep choices are shown chosen with an empty typed field (Q1) | 3.3.7 (choices kept, not re-asked) | AC5.2.3, Q1 |
| Re-entry: MC5 holds for every typed field; choosing Keep reveals it without moving focus, and it is next in Tab order | see MC; 2.4.3 | AC5.2.2 |
| **3.3.7 Redundant Entry exception:** asking for a kept code again after a reload or return is the security exception in SC 3.3.7 (re-entering the information is essential to security). Record it in the audit so it is not counted as a failure. Discard choices, which hold no secret, are not asked again (Q1) | 3.3.7 | AC5.2.4 |
| **3.3.8 Accessible Authentication** does not apply (typing a code here is not signing in), but paste is allowed in the typed field anyway, so the host can paste from a password manager or note | 3.3.8 | AC5.2.2 |
| Targets: Show, each radio row and the typed field's Show are at least 24×24px | 2.5.8 | SR3 (size) |
| At 320px and 375px, Show moves under the surrounding words and options stack, no sideways scroll | 1.4.10 | SR4 |

## S6. Check what we read

| Check | SC | Story |
|---|---|---|
| Focus on arrival is the `h2` "Check what we read" | 2.4.3 | AC6.1.1 |
| Groups are `h3` headings in order: Arriving, Wi-Fi, House rules, Your contact, Guide sections, Didn't fit anywhere; "Original text" is an `h3` inside an `aside` named "Original text" | 1.3.1, 2.4.6, 2.4.10 | AC6.1.1 |
| Every field has a visible label above it; house rules are radio groups named Pets, Smoking, Parties with "Not stated", "Allowed", "Not allowed" | 3.3.2, 1.3.1 | AC6.1.1, AC4.2.3 |
| The lead line and the missed-codes warning (or the no-codes line) are text before the first group | 1.3.2 | AC6.1.2, AC5.1.6 |
| "Includes a door code you chose to keep. Guests see it." is text in the section's description, not colour or icon alone | 1.4.1, 1.3.1 | AC6.1.3 |
| MC6 and MC7 hold | see MC | SR1, AC6.2.1 |
| Kept-code chip: a toggle with its pressed state reported and a check mark when kept; "The door code will be left out." is announced once when it appears, and focus stays on the chip | 4.1.2, 1.4.1, 4.1.3 | AC6.4.9 |
| "Currently: <existing value>" is the field's linked description | 3.3.2 | AC6.4.3 |
| "Add the network name to keep this password" is the network field's linked error; Save moves focus there while it is empty | 3.3.1, 3.3.3 | AC5.1.4 |
| 768px and wider: selecting a field highlights its passage without moving focus; "Matching text highlighted in Original text" is the field's description only while the panel is open; nothing is announced while the panel is closed | 2.4.3, 4.1.3 (deliberately quiet) | AC6.2.2 |
| The highlight is shown by an outline as well as a background, not colour alone | 1.4.1, 1.4.11 | AC6.2.2 |
| Under 768px: "Show where this came from" opens the panel, scrolls to and highlights the passage and moves focus to it; "Back to <field>" returns focus to the field; the panel starts collapsed | 2.4.3, 2.1.1 | AC6.2.3 |
| A field with no known source has no "Show where this came from" and highlights nothing | 3.2.4 | AC6.2.4 |
| "Didn't fit anywhere" explains itself in text; after "Add to a section" or "Leave out", focus moves to the next item, or to the group heading when none is left | 3.3.2, 2.4.3 | AC6.3.1 |
| Saving: the button keeps its name and reports busy; "Saving to your guide…" is announced once; on success focus moves to the next step's heading | 4.1.2, 4.1.3, 2.4.3 | AC6.4.1, AC6.4.6 |
| "We couldn't save. Your changes are still here; try again." is announced once; focus stays on "Save to my guide" | 4.1.3, 3.3.1 | AC6.4.7 |
| "This import changed in another tab." is announced once; the page does not reload or move focus on its own | 3.2.5, 4.1.3 | AC7.1.5 |
| **2.4.11 Focus Not Obscured:** there is no sticky Save bar or fixed header added by this feature, so a focused field is never covered; scrolling the Original text panel on desktop scrolls the panel, not the page | 2.4.11 | design contribution 23; AC6.1.4 |
| "Delete this import" uses DR1–DR7 | see DR | AC6.5.1 |
| Targets: chips, "Remove section", "Add to a section", "Leave out", "Show where this came from", "Back to <field>" are at least 24×24px | 2.5.8 | SR3 (size) |
| At 320px and 375px: one column, Original text below the form, no sideways scroll | 1.4.10 | AC6.1.4, SR4 |

## Dialogs

| Dialog | Check | Story |
|---|---|---|
| D1 Start from scratch? | DR1–DR7; copy "Start from scratch? Your import will be deleted." with "Keep my import" and "Delete and start from scratch" | AC1.3.1–AC1.3.3 |
| D2 Stop reading and delete this import? | DR1–DR7; copy as AC4.5.1, including the conditional "still counts" line | AC4.5.1, AC4.5.2 |
| D3 Delete this import? (review) | DR1–DR7; copy as AC6.5.1 | AC6.5.1 |
| D3 Delete this import? (start step) | DR1–DR7; proposed copy, uses "import" | AC1.2.1, SR5 |
| D4 Add this text to which section? | DR1–DR4, DR6, DR7 (not destructive); the section choice is a radio group with a linked error when none is chosen; on "Add to section" focus moves per AC6.3.1 | AC6.3.1 |

## Contrast (existing tokens)

| Use | Token | Requirement |
|---|---|---|
| Body text, labels | `--ggiq-text` on `--ggiq-surface` | 4.5:1 (SC 1.4.3) |
| Descriptions, counts, state words | `--ggiq-text-muted` on `--ggiq-surface` | 4.5:1, to be confirmed against the token pair in both light and dark schemes **(manual)** |
| Banners | `--ggiq-status-*` text on `--ggiq-status-*-surface`, with icon and hidden word | 4.5:1 text; meaning not by colour (1.4.1) |
| Destructive buttons | existing `destructive` / `destructive-quiet` treatments | 4.5:1 text, 3:1 boundary (1.4.11) |
| Focus ring | `--ggiq-focus-ring`, 3px with 2px offset; not derived from any brand colour | 3:1 against adjacent colours (1.4.11, 2.4.7) |
| Drop-area border, field borders | `--ggiq-border-strong` | 3:1 (1.4.11) |
| Highlighted passage | info surface background plus an outline in `--ggiq-status-info` | text 4.5:1 on the highlight; outline 3:1 (1.4.11) |

## Reflow and zoom (all screens)

| Check | SC | Story |
|---|---|---|
| Every screen and dialog works at 320px wide with no sideways page scroll **(manual)** | 1.4.10 | SR4, NFR7 |
| Every screen and dialog is one column at 375px, checked in a real browser **(manual)** | 1.4.10 | SR4; AC2.1.7, AC6.1.4 |
| Text spacing overrides do not clip labels, chips or banners **(manual)** | 1.4.12 | NFR6 |
| 200% and 400% zoom keep all content and actions reachable **(manual)** | 1.4.4, 1.4.10 | NFR6 |

## Screen-reader and keyboard walkthrough (manual, release)

Run once per release with NVDA (Windows) and VoiceOver (iOS), keyboard only on desktop:

1. S1 → S2 → refusal → corrected → upload → S3 → S5-a → S6 → Save.
2. Reload on S6 → S1-b → "Continue checking" → S5-b → type one code, keep one Discard → S6 → Save.
3. Each dialog: open, Escape, check focus returned; open, confirm, check landing focus.
4. On the code check, confirm by ear that no code is spoken until the host moves onto a shown code, and that no announcement contains a code.

## Assumptions & Open Questions

- The muted-text token pair is assumed to meet 4.5:1 in both colour schemes; it is listed as a manual check because this stage did not measure it. [assumption]
- The SC 3.3.7 exception is recorded here and in AC5.2.4; whoever runs an accessibility audit needs to be pointed at it. [assumption]
- Not declaring an input purpose on the typed code field (so autofill does not offer it) is deliberate; SC 1.3.5 applies only to fields collecting information about the user, which a door code is not. [assumption]
