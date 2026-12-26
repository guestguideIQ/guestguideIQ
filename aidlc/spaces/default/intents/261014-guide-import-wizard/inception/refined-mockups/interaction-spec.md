# Interaction Specification: Guide Import Wizard

How each screen in `mockups.md` behaves: its states, what moves the host between them, where focus goes and what is announced. Screen and state IDs (S1-a, S5-b, D1 and so on) match `mockups.md`. Sources are the same as there: `refined-mockups-questions.md` Q1–Q5, `../user-stories/stories.md` (US1.1–US11.1, SR1–SR7), `../requirements-analysis/requirements.md`, `../practices-discovery/team-practices.md`, and the owner app's design system (`guestguideiq-frontend/src/design-system/`).

This document describes behaviour a host can see. Request shapes, storage and polling mechanics belong to functional design.

## 1. Global rules

These apply on every screen and are not repeated below.

| Rule | Behaviour | Source |
|---|---|---|
| Focus on arrival | Each new screen moves focus to its `h2`, which is made focusable for this purpose only (not part of the Tab order). Exceptions are stated per screen. | AC2.1.1, AC4.3.1, AC4.4.4, AC5.1.1, AC6.1.1 |
| Announcements | Polite only; the design system has no assertive mode. A visible banner is its own announcement; a separate hidden announcement is used only when the visible text is elsewhere or absent. Nothing is announced twice. | design system `LiveRegion`, `StatusBanner` |
| Errors | A form error appears under its control, is linked to it as its error, and is shown on blur or on pressing the screen's main button, never per keystroke. Pressing the main button with errors moves focus to the first one in reading order. Buttons are never disabled to signal "not ready yet". | AC2.2.2, AC5.1.3; design contribution 17 |
| Unavailable actions | When an action truly cannot work (monthly limit, pause), its button stays focusable, does nothing when pressed, and carries the reason as its description and as visible text. | AC1.1.3, AC8.2.2; `Button` `disabledReason` |
| Confirmations | SR3 for every dialog: modal, named by its question, focus starts on the safe option, Escape chooses the safe option, focus returns to the opener, the destructive option names its effect in text. | SR3 |
| One word | Host-facing text says "import", never "draft". | SR5 |
| Codes | A code is never in a page title, address, announcement, error message, button name or browser storage. It is visible only after Show, or while being typed in a masked field. | AC5.1.2, AC5.2.2; team Code Style |
| Tabs | No new tablist. Every view or source switch is a radio group. | project rule (one tablist per page) |
| Motion | Spinners stop under `prefers-reduced-motion`; progress is always also stated in words. | existing primitives CSS |
| Busy actions | A busy button keeps its label, shows a spinner and ignores further presses. | AC2.1.5, AC6.4.6; `Button` `busy` |

## 2. Screens: states and transitions

### S1. How would you like to start your guide?

| State | Shown when | Actions → result |
|---|---|---|
| S1-a No import | The property has no import, limit not reached, not paused | "Import my existing guide" → S2. "Start from scratch" → setup continues as from scratch (existing behaviour). |
| S1-b Ready to check | The import's reading finished | "Continue checking" → S5-b if codes were found, else S6 [AC1.2.2]. "Delete this import" → D3 (start-step variant). "Import my existing guide" → same as "Continue checking" [AC1.1.2]. "Start from scratch" → D1. |
| S1-c Still reading | The import is being read | "See progress" → S3 [AC1.2.3]. "Start from scratch" → D1. "Import my existing guide" → S3. |
| S1-d Reading failed | The reading ended in failure while the host was away | "Try again" → S3 when the import holds the text read, else S2-h [AC1.2.4, AC4.3.5]. "Delete this import" → D3 (start-step variant). "Start from scratch" → D1. |
| S1-e Limit reached | 5 imports used this calendar month (UTC) | "Import my existing guide" unavailable with reason. "Start from scratch" as S1-a [AC1.1.3, AC8.1.1]. |
| S1-f Paused | Product-wide pause at the $20 estimate | As S1-e with the pause wording [AC8.2.2]. |

S1-b to S1-d can combine with S1-e or S1-f: an existing import stays reachable through the notice even when no new import can start (the limit stops new imports, not checking an existing one).

- **Focus:** normal page order on a full load; the `h2` when arriving from inside the wizard.
- **Announcements:** the notice in S1-b, S1-c or S1-d is announced when the step opens [AC1.2.5]. The notice element is placed in the page first and its text filled in a moment later, because a status region that arrives already filled is often not read.
- **Double press:** a second press of "Import my existing guide" or "Continue checking" while the first is opening does nothing [AC1.1.2].

### S2. Import your guide

| State | Shown when | Actions → result |
|---|---|---|
| S2-a Nothing chosen | Opened from S1, S4-a, S4-b | Choose source; choose file or paste text; tick box; "Read my guide"; "Back" → S1. |
| S2-b File accepted | A file was chosen and passed the checks the page can make | "Choose a different file" re-opens the system picker. "Remove" → S2-a, focus on "Choose a file". |
| S2-c Text source | "Text from my listing" chosen | The text box with "Up to 20,000 characters" and a running count. |
| S2-d Refused | A file or text fails a check, before or after upload | Message under the control, announced once; nothing counted. Correcting the input clears the message on the next check. |
| S2-e Box unticked | "Read my guide" pressed with the US box unticked | Nothing sent; focus to the box with "Tick this to continue" [AC2.2.2]. |
| S2-f Uploading | "Read my guide" accepted | Busy button, "Uploading your guide…" announced once, inputs locked [AC2.1.5]. Success → S3. Refused after upload → S2-d. Failure → S2-g. |
| S2-g Upload failed | Upload failed and the page confirmed no import was created | "Your guide didn't upload. Check your connection and try again." [AC2.1.6]. If an import was created after all → S3. |
| S2-h Choose again | Arrived from "Try again" when the file or text is not held | Source pre-chosen; "Choose your file again. We don't keep it."; focus on the file control (or the text box) [AC4.3.5]. |
| S2-i Limit or pause | The limit is reached or imports pause while on S2 | Message beside "Read my guide", which becomes unavailable; "Start from scratch" offered [AC8.1.1, AC8.2.2]. |

- **Focus:** the `h2` on arrival, except S2-h.
- **Order of checks on "Read my guide":** source input first, then the US box. Focus goes to the first problem.
- **Switching source:** changing the radio choice shows the other input without moving focus or changing the page; what was entered in the other source is kept until "Read my guide" is pressed **(proposed)**. Choosing a radio never submits anything (WCAG 3.2.2).
- **Back:** returns to S1 with focus on its `h2`. Nothing was created, so nothing is deleted.

### S3. Reading your guide

| State | Shown when | Actions → result |
|---|---|---|
| S3-a Reading | Reading started, or "See progress" | "Stop and delete" → D2. Reading finished with codes → S5-a (or S5-b after a reload or return). Finished without codes → S6. "Almost nothing" → S4-b. Product failure or 10-minute timeout → S4-c. |
| S3-b Slow | Reading has run for 3 minutes | Adds "This is taking longer than usual. You can leave and come back.", announced once [AC4.3.2]. |
| S3-c Connection lost | A progress check fails on the network | "We lost the connection. Trying again…", announced once; keeps trying; removed on reconnect [AC4.3.4]. |
| S3-d Returned | Host reloads or returns during reading | As S3-a; on finishing with codes, S5-b opens instead of S5-a [AC4.3.3]. |

- **Focus:** the `h2` on arrival [AC4.3.1]. Focus never moves while the host stays on S3; the step that finishes is announced, and focus moves only when the next screen opens.
- **Announcements:** "Reading sections and details" done, once [AC4.3.1]. "Finding codes and passwords" is already done on arrival and is not announced separately (the screen's heading and list are read on arrival).
- **Leaving:** the host may navigate anywhere in the owner app; reading carries on [US4.6]. Polling stops once reading reaches a final state [AC4.3.4].

### S4. We couldn't read this guide

| State | Shown when | Actions → result |
|---|---|---|
| S4-a Scan | Under 100 characters per page on average | "Try another file" → S2, PDF chosen, focus on the file control. "Paste listing text" → S2, text chosen, focus on the text box. "Start from scratch" → setup continues as from scratch (no import exists). [AC4.4.1] |
| S4-b Almost nothing | No section and no property detail | Same actions; "Start from scratch" → D1. Shows "This still counted as one of your 5 imports this month." [AC4.4.2, Q2] |
| S4-c Product failure | Failure on the product's side, or the 10-minute timeout | "Try again" → S3 or S2-h per AC4.3.5. "Start from scratch" → D1. [AC4.4.3, AC4.6.2] |

- **Focus:** the `h2` on arrival [AC4.4.4]. The message is the first thing after the heading, so it is read next.
- **Limit:** if "Try another file" or "Paste listing text" would exceed the month's limit, S2 opens in S2-i rather than refusing after upload.

### S5. Check codes and passwords

| State | Shown when | Actions → result |
|---|---|---|
| S5-a First pass | Reading finished with codes, on the page that uploaded | Show/hide each code; choose Keep or Discard for each; "Continue to review" → S6, or focus to the first unanswered group with "Choose Keep or Discard" [AC5.1.3]. |
| S5-b Re-entry | Any return or reload after codes were found (Q1) | Discard choices shown chosen; earlier Keep choices shown chosen with an empty typed field; never-answered codes have neither. Keep reveals the masked field. "Continue to review" → S6; a Keep with nothing typed becomes a placeholder chip (Q1). |

- **Focus:** the `h2` on arrival [AC5.1.1].
- **Show:** a toggle button per code, named "Show <type>" (for example "Show door code"), reporting pressed or not pressed. Pressing it reveals the code in place; focus stays on the button; nothing is announced. Moving to the revealed text with a screen reader reads it [AC5.1.2].
- **Keep/Discard:** native radios, one tab stop per code group, arrow keys move between Keep and Discard. Choosing never moves focus.
- **Typed field (S5-b):** appears directly under the radio group when Keep is chosen, and is next in Tab order. Choosing Discard hides and clears it. Masked, with its own Show toggle ("Show typed door code"), no autofill, paste allowed, never written to browser storage [AC5.2.2].
- **Leaving S5:** the codes held by this page are lost; returning lands on S5-b [AC4.3.3].

### S6. Check what we read

| State | Shown when | Actions → result |
|---|---|---|
| S6-a Review | Reading finished; after S5, or directly when no codes | Edit any field; select a field to highlight its source; "Save to my guide" → S6-g; "Delete this import" → D3. |
| S6-b No codes | No codes were found | The AC5.1.6 line replaces the missed-codes warning. |
| S6-c Wi-Fi name missing | A Wi-Fi password was kept and no network name was read | Message on the network field from arrival; Save moves focus there and does not save while it is empty **(proposed)** [AC5.1.4]. |
| S6-d Existing value | The property already has a value for a field | "Currently: <existing value>" as the field's description [AC6.4.3]. |
| S6-e Kept-code chips | A section holds a kept code | Chip pressed = kept; press to leave out ("The door code will be left out."), press again to keep. Placeholder after reload: warning with "Type it in the code check" → S5-b, focus on that code's group. |
| S6-f Didn't fit anywhere | Leftover items exist | "Add to a section" → D4. "Leave out" removes the item. Either way focus moves to the next item, or the group heading when none is left [AC6.3.1]. |
| S6-g Saving | "Save to my guide" pressed | Busy; "Saving to your guide…" announced once. Success → "Choose your recommended places", focus on its heading [AC6.4.1]. Failure → S6-h. |
| S6-h Save failed | Save failed | "We couldn't save. Your changes are still here; try again." [AC6.4.7]. Focus stays on "Save to my guide". |
| S6-i Other tab | A change from this tab was refused as out of date | "This import changed in another tab." with "Load the latest version"; no automatic reload [AC7.1.5]. Loading moves focus to the `h2`. |

- **Focus:** the `h2` on arrival [AC6.1.1].
- **Saving edits:** edits are kept in the import as they are made, except the Wi-Fi password and any code, which stay on the open page only (FR7.6, AC7.1.1). There is no "Saved" chatter per field; the lead line states the rule once.
- **Source highlighting, 768px and wider:** selecting (focusing) a field highlights its passage in the open Original text panel and scrolls the panel, not the page, so the passage is visible; focus stays in the field; the field's description "Matching text highlighted in Original text" is present only while the panel is open and the field has a source [AC6.2.2]. A field with no known source highlights nothing [AC6.2.4].
- **Source highlighting, under 768px:** each field with a known source has "Show where this came from". Pressing it opens the panel if closed, scrolls the page to the passage, highlights it, and moves focus to the passage; "Back to <field name>" follows the passage and returns focus to the field [AC6.2.3].
- **Kept-code place in a section's text:** the bracketed type (for example "[door code]") behaves as one unit: an edit that would change part of it removes all of it and leaves the code out, with the same notice as pressing the chip (SR1, AC6.4.9). Pressing the chip again to keep the code puts the bracketed place back where it was if the surrounding text still exists, otherwise at the end of the section's text **(proposed)**.
- **Remove section:** removes the section from the import without a dialog; "Section removed." is announced and focus moves to the next section's title, or the "Guide sections" heading **(proposed)**.

### Dialogs

| Dialog | Opened from | Safe option (focused first, Escape) | Destructive option → result |
|---|---|---|---|
| D1 Start from scratch? | S1 "Start from scratch" with an import; S4-b, S4-c | "Keep my import" → close, nothing deleted [AC1.3.2] | "Delete and start from scratch" → import deleted, setup continues as from scratch [AC1.3.3] |
| D2 Stop reading and delete this import? | S3 "Stop and delete" | "Keep reading" → back to S3 | "Stop and delete" → import deleted, S1 with focus on `h2` [AC4.5.2] |
| D3 Delete this import? (review) | S6 "Delete this import" | "Keep checking" → back to S6 | "Delete" → import deleted, S1 with focus on `h2` [AC6.5.1] |
| D3 Delete this import? (start step) | S1-b, S1-d "Delete this import" | "Keep my import" **(proposed)** | "Delete" → notice removed, focus on S1 `h2` |
| D4 Add this text to which section? | S6 "Add to a section" | "Cancel" → back to the item | "Add to section" (not destructive) → text appended, focus to next item [AC6.3.1] |

On close by the safe option, focus returns to the opener (SR3). On the destructive option the opener is gone, so focus goes where the table says.

## 3. Flow

```mermaid
flowchart TD
  P["Onboarding: property name"] --> S1["S1 Start step"]
  S1 -->|"Start from scratch, no import"| CR["Onboarding: recommended places"]
  S1 -->|"Start from scratch, import exists"| D1{"D1 Start from scratch?"}
  D1 -->|"Keep my import"| S1
  D1 -->|"Delete and start from scratch"| CR
  S1 -->|"Import my existing guide"| S2["S2 Import your guide"]
  S1 -->|"Continue checking, codes found"| S5B["S5-b Re-enter codes"]
  S1 -->|"Continue checking, no codes"| S6["S6 Check what we read"]
  S1 -->|"See progress"| S3["S3 Reading your guide"]
  S1 -->|"Try again"| S3
  S1 -->|"Delete this import"| D3{"D3 Delete this import?"}
  S2 -->|"Back"| S1
  S2 -->|"Refused or upload failed"| S2
  S2 -->|"Read my guide, accepted"| S3
  S3 -->|"Stop and delete"| D2{"D2 Stop reading?"}
  D2 -->|"Keep reading"| S3
  D2 -->|"Stop and delete"| S1
  S3 -->|"Scan, almost nothing or failure"| S4["S4 We could not read this guide"]
  S3 -->|"Codes found, same page"| S5A["S5-a Check codes"]
  S3 -->|"Codes found, after a reload"| S5B
  S3 -->|"No codes"| S6
  S4 -->|"Try another file or Paste listing text"| S2
  S4 -->|"Try again"| S3
  S4 -->|"Start from scratch"| D1
  S5A -->|"Continue to review"| S6
  S5B -->|"Continue to review"| S6
  S6 -->|"Type it in the code check"| S5B
  S6 -->|"Delete this import"| D3
  D3 -->|"Keep"| S6
  D3 -->|"Delete"| S1
  S6 -->|"Save to my guide"| CR
  CR --> C["Onboarding: Finish setup"]
```

Text version: after naming the property the host reaches the start step (S1). "Start from scratch" goes straight on when there is no import, or through D1 when there is. "Import my existing guide" opens S2, or the existing import when there is one. On S2 the host picks a PDF or pastes text, ticks the US box and presses "Read my guide"; refusals and upload failures stay on S2. Reading (S3) can be stopped through D2, which deletes the import and returns to S1. A scan, an almost-empty result or a product failure goes to S4, which leads back to S2, retries the reading, or starts from scratch through D1. When codes were found, the code check opens: S5-a on the page that uploaded, S5-b after any reload or return. Both lead to the review (S6), which can return to S5-b to type a kept code. On S6 "Delete this import" goes through D3 back to S1, and "Save to my guide" moves onboarding on to choosing recommended places and then finishing setup. From S1, an existing import is resumed with "Continue checking" (S5-b or S6), "See progress" (S3), "Try again" (S3 or S2), or deleted through D3.

## 4. Component specifications

Two new design-system components (Q3) and two compositions of existing primitives. The compositions live in the import feature, not the design system, because they carry rules about codes the design system must not know (the design system's own rule: primitives carry no domain rule).

---

## FilePicker

| Field | Value |
|---|---|
| Component | FilePicker |
| Description | Lets the host choose one file with the keyboard, a pointer or, on desktop, by dropping it; shows the chosen file and any error. |
| Category | input |

### States

| State | Description | Trigger |
|---|---|---|
| default | Label, description, "Choose a file" button; on desktop a drop area around it with "Drop your PDF here, or" | page load; "Remove" |
| hover | Drop area border strengthens (desktop only); the button shows its normal hover | pointer over |
| drag-over | Drop area highlighted with a heavier border and the text "Drop to choose this file" **(proposed)**; not colour alone | a file is dragged over the area |
| focus | Focus ring on the "Choose a file" button (the only focusable part of an empty picker) | Tab, or programmatic focus (S2-h) |
| chosen | File name and size as text; "Choose a different file" and "Remove" | a file is chosen or dropped |
| error | The message under the picker, linked to the button as its error | a refusal (S2-d) |
| disabled | Not used for the limit or pause (those block "Read my guide", not the picker). During upload the buttons ignore presses and report busy | upload in progress (S2-f) |
| loading | As disabled; the picker itself shows no spinner (the "Read my guide" button carries it) | upload in progress |
| empty | Same as default | no file |

### Props / Inputs

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| label | string | yes | — | Visible label above the picker, also the group's name: "Your guide PDF" |
| description | string | no | — | Visible guidance linked to the button: "Up to 25 pages and 10 MB." |
| accept | string | no | — | File types the system picker shows first. A hint only; the real check is on content (AC2.1.3) |
| file | object (name, size) \| null | yes | — | The chosen file, shown as text |
| onChoose | function | yes | — | Called with the chosen or dropped file |
| onRemove | function | yes | — | Called by "Remove" |
| error | string \| undefined | no | undefined | The current refusal message |
| allowDrop | boolean | no | true | Whether the drop area may appear; it still appears only on a device with a fine pointer and hover |
| busy | boolean | no | false | Ignores presses and drops during upload |
| chooseLabel | string | no | "Choose a file" | Button text when empty |

### Responsive Behaviour

Two breakpoints, matching the owner app (Q4).

| Breakpoint | Behaviour |
|---|---|
| under 768px | One column. The drop area is not drawn on a touch device; the button reads "Choose a file" only [AC2.1.2]. Buttons are full width. File names wrap rather than truncate. |
| 768px and wider | Drop area spans the form column on a device with a fine pointer and hover; the button sits inside it. On a touch tablet the drop area is not drawn. |

### Accessibility

| Requirement | Implementation |
|---|---|
| ARIA role | A labelled group containing a native file input operated through a real button; the drop area is not focusable and has no role of its own |
| Keyboard interaction | Tab to "Choose a file"; Enter or Space opens the system picker. In the chosen state, Tab reaches "Choose a different file" then "Remove" |
| Label / aria-label | Visible label names the group and the button's description; the button's name is its text. "Remove" is named "Remove beach-house-guide.pdf" for screen readers **(proposed)** |
| Contrast ratio | Existing tokens: text on surface, `--ggiq-border-strong` for the drop-area border (3:1 against the surface), focus ring `--ggiq-focus-ring` |
| Screen reader | Choosing a file announces "<name> chosen" once; an error is announced once when it appears; the description is read with the button |
| Focus management | After choosing, focus stays on (or returns to) the button that opened the picker, now "Choose a different file". After "Remove", focus moves to "Choose a file". Dragging is never the only way (WCAG 2.5.7) |

### Usage Example

```
<FilePicker
  label="Your guide PDF"
  description="Up to 25 pages and 10 MB."
  file={chosenFile}
  error={refusalMessage}
  onChoose={handleChoose}
  onRemove={handleRemove}
/>
```

---

## StepProgressList

| Field | Value |
|---|---|
| Component | StepProgressList |
| Description | An ordered list of the steps of a long task, each with its state written in words. |
| Category | feedback |

### States

| State | Description | Trigger |
|---|---|---|
| default | Every step listed with its state | page load |
| hover | None; the list is not interactive | — |
| focus | None; nothing in the list is focusable | — |
| disabled | Not applicable | — |
| loading | One step "In progress" with a decorative spinner (stopped under reduced motion) | a step is running |
| error | A step shown as "Didn't finish" **(proposed)** with the error icon; the screen around it explains | a step fails (not used on S3, which moves to S4) |
| empty | Not applicable: the list always has at least one step | — |
| done | A step shown as "Done" with a check mark | a step finishes |
| not started | A step shown as "Not started" | before a step begins |

### Props / Inputs

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| label | string | yes | — | The list's accessible name: "Progress" |
| steps | array of { label: string, state: "not-started" \| "in-progress" \| "done" \| "failed" } | yes | — | The steps in order |

### Responsive Behaviour

| Breakpoint | Behaviour |
|---|---|
| under 768px | Each step's state word moves under its label; nothing scrolls sideways at 320px |
| 768px and wider | Label and state word on one line, state word right-aligned |

### Accessibility

| Requirement | Implementation |
|---|---|
| ARIA role | An ordered list (native `ol`) named by `label`; the running step is marked as the current step. Not a progress bar (there is no percentage) and not a tablist |
| Keyboard interaction | None; nothing is focusable |
| Label / aria-label | `label` names the list; each item's text is "<step> — <state>" so the state is read with the step, not given by icon or colour |
| Contrast ratio | Text tokens on surface; icons use the status tokens and are decorative |
| Screen reader | The list itself announces nothing. The screen announces a step finishing once, through one polite announcement, so the list and the screen cannot announce it twice [AC4.3.1] |
| Focus management | Never takes or moves focus |

### Usage Example

```
<StepProgressList
  label="Progress"
  steps={[
    { label: "Finding codes and passwords", state: "done" },
    { label: "Reading sections and details", state: "in-progress" },
  ]}
/>
```

---

## CodeCheckRow (composition)

| Field | Value |
|---|---|
| Component | CodeCheckRow |
| Description | One detected code on the code check: its type, the surrounding words, a hidden value with Show, the Keep/Discard choice and, on re-entry, the typed field. Built from existing primitives. |
| Category | input |

Built from: a native `fieldset` whose legend is the code's type; `Button` with a pressed state for Show; `RadioGroup` for Keep/Discard with each option's hint as its description; `TextInput` (masked) plus `Button` (pressed state) for the typed field.

### States

| State | Description | Trigger |
|---|---|---|
| default | Type, surrounding words with the code hidden ("hidden" for a screen reader), Show, Keep and Discard with neither chosen | S5-a opens |
| hover | Normal hover on Show and on each radio row | pointer |
| focus | Focus ring on Show, on the radio group, or on the typed field | Tab |
| shown | Show pressed; the code visible in place | Show pressed |
| kept | Keep chosen | Keep chosen |
| discarded | Discard chosen | Discard chosen |
| error | "Choose Keep or Discard" linked to the group | "Continue to review" with no choice [AC5.1.3] |
| re-entry | No Show; surrounding words show "[removed]"; earlier Discard or Keep shown chosen; Keep reveals the typed field | S5-b [AC5.2.1] |
| lost place | "We couldn't tell where this went" in place of the surrounding words | reading lost the code's place (SR2) |
| disabled | Not used | — |
| loading | Not used | — |
| empty | Not used: a row exists only for a detected code | — |

### Props / Inputs

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| typeLabel | string | yes | — | "Door code", "Alarm code", "Wi-Fi password"; the group's legend |
| context | string \| null | yes | — | Surrounding words from the text with codes removed; null when the place was lost |
| destination | string | yes | — | Where a kept code goes, for Keep's description |
| guestVisible | boolean | yes | — | Adds "Guests with your link will see it." to Keep's description (door and alarm codes) |
| value | string \| null | yes | — | The code, held by the open page on the first pass; null on re-entry |
| choice | "keep" \| "discard" \| null | yes | — | The current choice; null means not answered |
| typedValue | string | no | "" | Re-entry only |
| error | string \| undefined | no | undefined | "Choose Keep or Discard" |
| onChoose, onType, onToggleShow | function | yes | — | Change handlers |

### Responsive Behaviour

| Breakpoint | Behaviour |
|---|---|
| under 768px | Show drops under the surrounding words; Keep and Discard stack, each the full row width; the typed field and its Show toggle stack |
| 768px and wider | Show sits beside the surrounding words; options stack inside the group; typed field and Show on one line |

### Accessibility

| Requirement | Implementation |
|---|---|
| ARIA role | `fieldset` named by the type; inside it a radio group named "What happens to this <type>?"; Show is a toggle button |
| Keyboard interaction | Tab: Show → radio group (arrows between Keep and Discard) → typed field → its Show. Enter or Space on Show toggles |
| Label / aria-label | Show is named "Show <type>" in both states with its pressed state reported [AC5.1.2]. The typed field is labelled "Type the <type>" |
| Contrast ratio | Existing tokens; the masked dots use body text colour |
| Screen reader | Before Show the code position reads "hidden". After Show the code is readable on reaching it and never announced by itself. The code never appears in a button name, error or announcement. "Guests with your link will see it." is read with the Keep option |
| Focus management | Toggling Show keeps focus on Show. Choosing Keep on re-entry reveals the typed field without moving focus; it is next in Tab order. Choosing Discard hides and clears it, focus stays on the radio |

### Usage Example

```
<CodeCheckRow
  typeLabel="Door code"
  context="...the front door keypad code is {code} ..."
  destination="Getting in"
  guestVisible
  value={heldCode}
  choice={choice}
  onChoose={setChoice}
  onToggleShow={toggleShow}
/>
```

The `RadioGroup` primitive today requires one option to be chosen and has no error message. This row needs both "nothing chosen yet" and an error; that is a small extension of the existing primitive, not a new component, and it also serves the US box on S2 (`CheckboxGroup` needs the same error). See `design-system-mapping.md`.

---

## KeptCodeChip (composition)

| Field | Value |
|---|---|
| Component | KeptCodeChip |
| Description | Shows, in a section on the review, that a kept code will be put into that section on Save, and lets the host leave it out or keep it again. Built from existing primitives. |
| Category | input |

Built from: `ChipRow` named "Codes in this section"; `Chip` with its pressed state meaning "kept"; inline text for the notices; `Button` for "Type it in the code check".

### States

| State | Description | Trigger |
|---|---|---|
| default (kept) | Chip pressed, check mark, label "Door code you chose to keep" | Keep chosen with the code held on the page |
| hover | Chip hover | pointer |
| focus | Focus ring on the chip | Tab |
| left out | Chip not pressed, no check mark; "The door code will be left out." beside the row | chip pressed, or "[door code]" edited in the text [AC6.4.9] |
| placeholder | Chip not pressed; "Not typed in yet, so it will be left out when you save." with "Type it in the code check" | after a reload, Keep chosen and nothing typed (Q1) |
| disabled | Not used | — |
| loading | Not used | — |
| error | Not used: a left-out code is a choice, not an error | — |
| removed | The chip is gone | Discard chosen in the code check [AC5.2.3] |

### Props / Inputs

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| typeLabel | string | yes | — | "Door code" or "Alarm code" |
| state | "kept" \| "left-out" \| "placeholder" | yes | — | Current state |
| onToggle | function | yes | — | Leave out or keep again |
| onGoToCodeCheck | function | yes | — | Placeholder only |

### Responsive Behaviour

| Breakpoint | Behaviour |
|---|---|
| under 768px | The chip row scrolls inside itself if it ever overflows (existing ChipRow behaviour); the notice and its button sit under the row, full width |
| 768px and wider | Chip row under the section's text; notice beside or under the row |

### Accessibility

| Requirement | Implementation |
|---|---|
| ARIA role | A named group of toggle buttons (existing ChipRow and Chip) |
| Keyboard interaction | Tab to the chip; Enter or Space toggles |
| Label / aria-label | The chip's name is "Door code you chose to keep" with its pressed state; the state is also shown by the check mark, not colour alone. The section also says in text "Includes a door code you chose to keep. Guests see it." [AC6.1.3] |
| Contrast ratio | Existing Chip tokens |
| Screen reader | "The door code will be left out." is announced once when it appears [AC6.4.9]. The code itself is never part of the chip's name or any announcement |
| Focus management | Toggling keeps focus on the chip. "Type it in the code check" opens S5-b with focus on that code's group |

### Usage Example

```
<KeptCodeChip
  typeLabel="Door code"
  state="kept"
  onToggle={toggleKept}
  onGoToCodeCheck={openCodeCheck}
/>
```

## 5. Responsive behaviour

Two breakpoints (Q4), matching the owner app's existing 768px breakpoint token. The design system also defines 1024px for its navigation; the import screens do not change at 1024px.

| Screen | Under 768px | 768px and wider |
|---|---|---|
| S1 | Cards stack, import first; notice buttons stack full width | Cards side by side; notice buttons in a row |
| S2 | One column; no drop area on touch devices; buttons full width, "Read my guide" first | One column of form with a readable measure; drop area on devices with a fine pointer |
| S3 | Step state words under each label | Label and state on one line |
| S4 | Buttons stack full width | Buttons in a row |
| S5 | Show under the surrounding words; options and typed field stacked | Show beside the words |
| S6 | One column: form, then Save and Delete, then the Original text panel collapsed below; "Show where this came from" on each field with a source; "Back to <field>" after the passage | Form and Original text side by side; the panel open by default **(proposed)**; selecting a field highlights its passage without moving focus |
| Dialogs | Anchored to the bottom (existing "sheet" presentation), buttons stacked, safe option on top | Centred panel, buttons in a row, safe option first |

Every screen works at 320px wide and 375px wide with no sideways page scrolling, and at 200% and 400% zoom (WCAG 1.4.10) [SR4, NFR7]. There is no sticky bar at either size.

## Assumptions & Open Questions

- Proposed interaction details in this document (marked **(proposed)**) are listed with the proposed copy under Assumptions & Open Questions in `mockups.md`, which is the single list for the gate. [assumption]
- The kept-code place inside a section's text ("[door code]") is assumed buildable on a plain text field by treating the bracketed text as one unit; functional design must confirm or choose the fallback named in `mockups.md`. [assumption]
- `RadioGroup` needs a "nothing chosen" state and an error message, and `CheckboxGroup` needs an error message; these are treated as extensions of existing primitives, within Q3's "everything else reuses existing components". [assumption]
- Whether a resumed import's S6 should also offer a way back to S5-b when there is no placeholder (to change a choice) is not covered by the stories and is not drawn. [open question]
- The S1 notice announcement on load depends on the notice's region being in the page before its text arrives; functional design owns the mechanism. [assumption]
