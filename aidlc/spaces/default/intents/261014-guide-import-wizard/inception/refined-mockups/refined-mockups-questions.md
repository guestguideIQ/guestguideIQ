# Refined Mockups — Questions

Context: the approved wireframes and user flow (`../../ideation/rough-mockups/`), the stories (`../user-stories/stories.md`, including Shared Rules SR1–SR7 and its review findings R-01 to R-06), the requirements, and the team practices. The owner app's design system (`guestguideiq-frontend/src/design-system/index.ts`) already has Button, CheckboxGroup, Chip, ChipRow, CollapsibleSection, Dialog, LiveRegion, RadioGroup, StatusBanner, TextArea and TextInput. It has no file input and no progress indicator.

On 2026-10-17 you asked me to proceed on documented assumptions, so every answer below was **selected by the orchestrator, not chosen by you**, with its reason. The consolidated summary at the end is where you confirm or change them.

## Q1. Which of the host's code choices survive a reload? (stories review R-01)

A. Discard choices are kept; every Keep needs the code typed again; a section's chip for a kept code stays as a placeholder until the code is typed or the host chooses Discard
B. Every choice is asked again
X. Other (please specify)

[Answer]: A. Discard choices are kept; every Keep needs the code typed again; a section's chip for a kept code stays as a placeholder until the code is typed or the host chooses Discard (orchestrator-selected: a Discard holds no secret, so re-asking it is needless; a Keep cannot survive because the code is never stored)

## Q2. Does an "almost nothing" result count as an import? (stories review R-02)

A. Yes, as the counting table says, and the screen says "This still counted as one of your 5 imports this month."
B. No, it does not count
X. Other (please specify)

[Answer]: A. Yes, as the counting table says, and the screen says "This still counted as one of your 5 imports this month." (orchestrator-selected: the AI service was paid for, and not counting it would let a host use it repeatedly for free; telling them keeps it honest)

## Q3. What new components are needed?

A. Two new design-system components, a file picker (keyboard-operable, drop area on desktop only) and a step progress list; everything else reuses existing components: Dialog for confirmations, RadioGroup for the source and Keep/Discard choices, Chip for a kept code in a section, CollapsibleSection for the Original text panel, StatusBanner for notices and warnings, LiveRegion for announcements
B. Build every screen from scratch
X. Other (please specify)

[Answer]: A. Two new design-system components, a file picker (keyboard-operable, drop area on desktop only) and a step progress list; everything else reuses existing components: Dialog for confirmations, RadioGroup for the source and Keep/Discard choices, Chip for a kept code in a section, CollapsibleSection for the Original text panel, StatusBanner for notices and warnings, LiveRegion for announcements (orchestrator-selected: matches the code scan's finding that only these two are missing)

## Q4. Breakpoints

A. Two: under 768px one column, with the Original text panel below the form and "Show where this came from" links; 768px and wider, the Original text panel as a side column beside the review form
B. Three breakpoints
X. Other (please specify)

[Answer]: A. Two: under 768px one column, with the Original text panel below the form and "Show where this came from" links; 768px and wider, the Original text panel as a side column beside the review form (orchestrator-selected: matches the stories' AC6.2.3 and the owner app's existing layout)

## Q5. How do the mockups handle the departures from the wireframes? (stories review R-05)

A. The mockups follow the stories, and a "Departures from the wireframes" list records each change: "Start again" dropped, no pre-selected Keep, "Not placed" renamed "Didn't fit anywhere", "Discard" renamed "Leave out" for leftover text, size and limit messages moved, the US checkbox added, "draft" renamed "import"
B. Follow the wireframes where they differ
X. Other (please specify)

[Answer]: A. The mockups follow the stories, and a "Departures from the wireframes" list records each change: "Start again" dropped, no pre-selected Keep, "Not placed" renamed "Didn't fit anywhere", "Discard" renamed "Leave out" for leftover text, size and limit messages moved, the US checkbox added, "draft" renamed "import" (orchestrator-selected: the stories are the later, reviewed source)

## Consolidated Summary Confirmation

Here is what I understood. All five answers were selected by me on your instruction:

- **After a reload:** Discard choices are kept; a kept code must be typed again; its chip stays as a placeholder until then.
- **"Almost nothing":** it counts, and the screen says so.
- **Components:** two new ones, a file picker and a step progress list; everything else reuses the existing design system.
- **Breakpoints:** one column under 768px with "Show where this came from" links; a side column for the original text at 768px and wider.
- **Wireframe departures:** the mockups follow the stories, with every change listed.
- **Already settled:** WCAG 2.2 AA, focus and announcement rules from the stories, exact copy from the stories.

Does this all look correct before I generate the artifact?

- Looks correct
- Request changes

[Answer]: Looks correct
