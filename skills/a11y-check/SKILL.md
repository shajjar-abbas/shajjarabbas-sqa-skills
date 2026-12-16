---
name: a11y-check
description: Check a page or flow for accessibility problems against WCAG 2.2 AA - keyboard use, focus, names and labels, contrast, structure, forms, zoom and reflow, motion - and report each issue with the element, the criterion and a fix. Use when asked for an accessibility audit, a11y check, WCAG review or screen-reader readiness.
---

# Accessibility check (WCAG 2.2 AA)

Automated tools find roughly a third of accessibility problems. Run one if available (axe,
Lighthouse), then do the manual checks below; they find the rest.

## 1. Keyboard

- Reach and operate every control with Tab, Shift+Tab, Enter, Space, arrow keys and Escape.
- Focus order follows the visual order. No keyboard traps.
- A visible focus indicator on every control; it is not hidden behind sticky headers.
- Menus, dialogs and popovers: focus moves in when opened, stays inside, and returns to the
  trigger when closed. Escape closes them.
- A "skip to content" link on pages with long navigation.

## 2. Names, roles and states

- Every control has an accessible name. Icon-only buttons have a label.
- Images that carry meaning have alt text; decorative ones have empty alt.
- Custom widgets expose the right role and state (expanded, selected, checked, disabled).
- Status messages (saved, error, loading) are announced without moving focus.

## 3. Structure

- One h1; headings in order with no skipped levels used for styling.
- Landmarks: header, nav, main, footer. Lists and tables marked up as such; data tables have
  header cells.
- Page title is unique and describes the page. The page language is set.

## 4. Forms

- Every field has a visible label tied to it; placeholder text is not the label.
- Required fields and formats are stated before submission.
- Errors: identified in text next to the field, explained, and focus moves to the first error
  or a summary. Not shown by colour alone.
- Autocomplete attributes on personal data fields. No blocking of paste in password fields.
- Enough time: warn before time-outs and allow extending them.

## 5. Visual

- Text contrast at least 4.5:1 (3:1 for large text); controls and focus indicators 3:1.
- Information is not conveyed by colour alone.
- Zoom to 200% and reflow at 320px width: no loss of content, no two-way scrolling.
- Text spacing can be increased without clipping.
- Touch targets at least 24 by 24 CSS pixels.
- Animation respects "reduce motion"; nothing flashes more than three times a second.

## 6. Media and documents

- Captions for video with speech; transcripts for audio.
- Generated PDFs are tagged and readable in order.

## Report

One row per issue:

| Page | Element | Problem | WCAG criterion | Severity | Suggested fix |

Severity: Blocker (a task cannot be completed), Serious (hard to complete), Moderate, Minor.
Add a screenshot marking the element. List what was checked and passed, and what was not checked
(for example, not tested with a real screen reader).
