# Design System Mapping: Guide Import Wizard

Which owner-app design-system part builds each element in `mockups.md`. Sources: `refined-mockups-questions.md` Q3 (two new components; everything else reuses existing ones), the design system's exports (`guestguideiq-frontend/src/design-system/index.ts`) and its primitives, and `interaction-spec.md` for the two new components and the two compositions.

Existing primitives used: Button, CheckboxGroup, Chip, ChipRow, CollapsibleSection, Dialog, LiveRegion, RadioGroup, StatusBanner, TextArea, TextInput.
New components (Q3): **FilePicker**, **StepProgressList**.
Feature compositions (live in the import feature, not the design system, because they carry rules about codes): **CodeCheckRow**, **KeptCodeChip**.

**No new tablist.** The PDF/text source switch, the Keep/Discard choice, the house rules and D4's section choice are all radio groups; the review's groups are headings. The guide's Overview/Places/Events tabs remain the only tablist (project rule; the RadioGroup and Chip primitives document the same rule). TabBar is not used anywhere in this feature.

## Facts about the existing primitives this mapping relies on

| Primitive | Behaviour relied on (read from its source) |
|---|---|
| Button | Variants `primary`, `secondary`, `destructive`, `destructive-quiet`. `busy` keeps the label, shows a spinner and ignores presses. `disabled` uses `aria-disabled` so the button stays focusable, and `disabledReason` is linked as its description. Accepts a pressed state through ordinary attributes. |
| Dialog | Modal, named by its title (rendered as `h2`), traps focus, makes the page behind inert, focuses the FIRST focusable element on open, returns focus to the opener on close, Escape calls `onDismiss` by default. `presentation="sheet"` anchors it to the bottom on a phone. |
| RadioGroup | Native radios in a `fieldset` named by a visible legend; one tab stop, arrow keys between options; each option may carry a `hint` read with its label. Requires one value to be chosen. No error message. |
| CheckboxGroup | Native checkboxes in a `fieldset` with a legend; options with hints. No error message. |
| Chip / ChipRow | Chip is a toggle button with `aria-pressed` and a check mark when pressed (not colour alone). ChipRow is a named group that scrolls inside itself on a narrow screen. |
| CollapsibleSection | A button inside a heading (caller sets the level), `aria-expanded`; content rendered only while open. |
| StatusBanner | Tones `success`, `error`, `warning`, `info`, each with a fixed icon and a hidden word ("Error:"), `role="status"`; no auto-dismiss. Its visible text is its own announcement. |
| LiveRegion | Polite only (no assertive mode); present before it speaks. For announcements whose visible text is elsewhere or absent. |
| TextInput / TextArea | Required visible label above the field; description and error linked to the field; validation on blur only. |
| Tokens | Touch targets 44px (48px primary); breakpoints 768px and 1024px; fixed status colours and a fixed focus ring a brand cannot override. |

## Mapping

### S1. Start step

| Element | Built with | Notes |
|---|---|---|
| "How would you like to start your guide?" | heading `h2` (plain markup) | Replaces today's paragraph; made focusable for arrival only |
| "Import my existing guide" card | Button (`primary`) + description text in a card container | The card is layout only; the button is the target |
| "Start from scratch" card | Button (`secondary`) + description text | Existing action, unchanged |
| Card unavailable (limit, pause) | Button with `disabled` and `disabledReason`; visible reason text | Keeps it focusable with its reason (AC1.1.3) |
| Import notice (ready / reading / failed) | StatusBanner (`info`; `warning` for failed) containing Buttons | Banner is the announcement (AC1.2.5) |
| "Continue checking", "See progress", "Try again" | Button (`primary`) | |
| "Delete this import" | Button (`destructive-quiet`) → D3 | Low emphasis; the dialog's confirm carries the weight |

### S2. Import your guide

| Element | Built with | Notes |
|---|---|---|
| Heading "Import your guide" | heading `h2` | Focus on arrival |
| "You have 3 of 5 imports left this month." | plain text | Not a banner: it is information, not a status change |
| "A PDF of my guide" / "Text from my listing" | RadioGroup, legend "What do you have?" | Not a tablist (AC2.1.1) |
| PDF chooser and drop area | **FilePicker** (new) | Label "Your guide PDF", description "Up to 25 pages and 10 MB." |
| Listing text box | TextArea with description "Up to 20,000 characters" | Running count is plain text under the box, not a live region |
| Refusal messages | the control's own error (FilePicker `error`, TextArea `error`) | Linked to the control and announced once |
| US box | CheckboxGroup, legend "Where your property is", one option | Needs the error extension below for "Tick this to continue" |
| Not-in-the-US line and its "Start from scratch" | plain text + Button (`secondary`) | |
| "How we handle your guide" | heading `h3` + list | |
| "Privacy policy" | link (plain markup) | A link, because it goes to a page |
| "Read my guide" | Button (`primary`, `busy` while uploading) | |
| "Uploading your guide…" | visible text + LiveRegion | One announcement |
| Upload failed, limit or pause on S2, "Choose your file again" | StatusBanner (`error`, `warning`, `info`) | |
| "Back" | Button (`secondary`) | |

### S3. Reading your guide

| Element | Built with | Notes |
|---|---|---|
| Heading | heading `h2` | Focus on arrival |
| Step list | **StepProgressList** (new) | States in words; no percentage bar |
| Step finished announcement | LiveRegion (one per screen) | The list itself announces nothing |
| "This can take a minute or two…" | plain text | |
| "This is taking longer than usual…" | StatusBanner (`info`) | Appears at 3 minutes |
| "We lost the connection. Trying again…" | StatusBanner (`warning`) | |
| "Stop and delete" | Button (`secondary`) → D2 | |

### S4. We couldn't read this guide

| Element | Built with | Notes |
|---|---|---|
| Heading | heading `h2` | Focus on arrival |
| Message and the "still counted" line | plain text | Focus on the heading already brings them next; a banner would announce them a second time |
| "Try another file", "Paste listing text", "Try again" | Button (`primary` for the first, `secondary` for the rest) | |
| "Start from scratch" | Button (`secondary`) → D1 when an import exists | |

### S5. Check codes and passwords

| Element | Built with | Notes |
|---|---|---|
| Heading and lead line | heading `h2` + plain text | |
| Re-entry notice | StatusBanner (`info`) | AC5.2.1 copy |
| One code | **CodeCheckRow** (composition) | `fieldset` named by type |
| Show / hide a code | Button (`secondary`) with a pressed state | Named "Show <type>" in both states |
| Keep / Discard | RadioGroup with option hints | Needs the "nothing chosen" and error extensions below |
| Typed code (re-entry) | TextInput (masked, no autofill) + Button with pressed state for Show | Never written to browser storage |
| "Continue to review" | Button (`primary`) | Always enabled; moves focus to the first unanswered code |

### S6. Check what we read

| Element | Built with | Notes |
|---|---|---|
| Heading, lead line | heading `h2` + plain text | |
| Missed-codes warning / no-codes line | StatusBanner (`warning` / `info`) | |
| Group headings (Arriving … Didn't fit anywhere) | headings `h3` | Not CollapsibleSection: every group is always open, so the review can be scanned |
| Address, times, network name, password, name, email | TextInput | Same labels and types as the property details screen |
| "Currently: <existing value>" | TextInput `description` | |
| "Add the network name to keep this password" | TextInput `error` on the network field | |
| Pets, Smoking, Parties | RadioGroup each, options "Not stated", "Allowed", "Not allowed" | Same options and order as the property details screen |
| Section title | TextInput | |
| Section text | TextArea | Contains the kept code's place as "[door code]" |
| "Includes a door code you chose to keep. Guests see it." | TextArea `description` for that section | |
| Kept code | **KeptCodeChip** (composition: ChipRow + Chip) | Pressed = kept |
| "The door code will be left out." | plain text + LiveRegion | Inline, not a banner, so it sits by the chip |
| Placeholder warning and "Type it in the code check" | plain text + Button (`secondary`) | |
| "Remove section" | Button (`destructive-quiet`) | |
| "Didn't fit anywhere" item | TextArea ("Item 1 of 2") | Editable (AC6.1.1) |
| "Add to a section" | Button (`secondary`) → D4 | |
| "Leave out" | Button (`destructive-quiet`) | |
| "Show where this came from", "Back to <field>" | Button (`secondary`), under 768px only | |
| Highlighted passage | `mark` element styled with existing tokens (info surface plus an outline, not colour alone) | No new token |
| Original text panel | CollapsibleSection (`headingLevel` 3) inside an `aside` named "Original text" | Open by default at 768px and wider, closed under 768px |
| "Save to my guide" | Button (`primary`, `busy` while saving) | |
| "Saving to your guide…" | visible text + LiveRegion | |
| "Delete this import" | Button (`destructive-quiet`) → D3 | |
| Save failed, other tab | StatusBanner (`error` / `warning`) + Button "Load the latest version" | |

### Dialogs

| Element | Built with | Notes |
|---|---|---|
| D1, D2, D3 | Dialog, `presentation="sheet"` | Title = the question. Safe option placed FIRST in the footer, because Dialog focuses the first focusable element. `onDismiss` = the safe option, so Escape chooses it with Dialog's default; no override is needed. No `closeLabel` |
| Safe options ("Keep my import", "Keep reading", "Keep checking") | Button (`secondary`) | |
| Destructive options ("Delete and start from scratch", "Stop and delete", "Delete") | Button (`destructive`) | Filled destructive is the weight reserved for a confirm that loses work; its text names the effect |
| D4 | Dialog + RadioGroup (sections) + Buttons ("Cancel" `secondary` first, "Add to section" `primary`) | Not destructive; same focus and Escape rules |

## Extensions to existing primitives

Q3 says everything other than the two new components reuses existing components. These four changes extend existing primitives without making new ones. Each is generic (it carries no rule about imports or codes) and must keep today's callers unchanged.

| Primitive | Extension | Needed by | Why it cannot be avoided |
|---|---|---|---|
| RadioGroup | Allow no option chosen | CodeCheckRow (AC5.1.3: neither chosen in advance) | Today a value is required |
| RadioGroup | An error message linked to the group | CodeCheckRow ("Choose Keep or Discard"), D4 ("Choose a section") | Today it has none |
| CheckboxGroup | An error message linked to the group | S2 US box ("Tick this to continue", AC2.2.2) | Today it has none |
| (heading focus) | A way to move focus to a screen's heading without adding it to the Tab order | Every screen | Existing screens do not move focus on arrival; this is a small shared helper, not a primitive |

## New components

| Component | Where | Why existing parts do not cover it |
|---|---|---|
| FilePicker | S2, S2-h | The design system has no file input; a dropped file and a keyboard-operable picker need one tested part (Q3) |
| StepProgressList | S3 | The design system has no progress indicator; a list with states in words is needed because there is no meaningful percentage (Q3) |

## Assumptions & Open Questions

- The four extensions above are within Q3's reuse answer, not new components. If you count them as new, Q3 needs revisiting. [assumption]
- The highlighted passage uses existing info-surface and outline tokens; a dedicated highlight token is not proposed. [assumption]
- CodeCheckRow and KeptCodeChip belong in the import feature's folder, not in the design system, because they carry code-handling rules; if a later screen (import into an existing guide, C6) needs them, where they live is decided then; the team's shared-folder practice covers only presentational pieces with no rules, so it does not apply to them as they stand. [assumption]
