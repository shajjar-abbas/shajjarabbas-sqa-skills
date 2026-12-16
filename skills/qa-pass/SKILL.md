---
name: qa-pass
description: Run a thorough manual-style QA pass on a web or mobile app feature - test every action and edge case in the real UI, compare with the design, cross-check every number against its list and the database, then report with a pass/fail table and an annotated bug report (PDF). Use when asked to test, retest, QA, verify a fix, or "check everything" on a module, ticket or whole app.
---

# QA pass

A fixed routine for testing a module, a ticket, or a round of fixes the way an experienced QA
engineer would. Follow the steps in order. Cover everything in one go and report at the end;
do not stop after each screen to ask whether to continue.

Project-specific facts (test accounts, environments, design file links, decisions already made)
belong in the project's own notes: `CLAUDE.md`, memory, or a `QA_NOTES.md` in the repo. Read them
before starting. Where those notes and this file disagree, the project notes win.

## 0. Before touching anything

- **Know the environment.** Is this local, staging or production? Does the local build share a
  database with production? On anything real, only create and change records that are clearly
  marked as test data (for example, names starting with "QA").
- **Credentials.** Never type a real password, one-time code or payment detail. Show the login
  page with the right account's email filled in and let the human sign in. Test credentials for
  the app under test on a local or staging host are fine when they come from the project's own
  seed or example config.
- **Test data naming.** Name every record you create so it can be found and removed later
  ("QA <what> <date>"). Use a dedicated test email pattern if the project defines one.
- **Ask what is by design.** Check the project notes for decisions already made so they are not
  reported as bugs again.

## 1. Test each flow to its real end

Drive every flow to the final screen, not halfway: the email link, the success screen, the first
login afterwards, and what the other roles then see.

For each screen cover:

- **Every control:** buttons, tabs, filters, sorts, search, date ranges, pagination, menu items.
  Click nearby counts, labels and badges before reporting something as missing.
- **Every field:** empty, the longest realistic value, invalid values, duplicates, case variants,
  leading and trailing spaces. Fill every field and option at least once (including conditional
  ones), then check the saved data appears everywhere it should.
- **Negative tests:** after each blocked or forced action, screenshot and read every message.
  Repeated, missing or wrong text is a bug.
- **Backward navigation** in multi-step flows: Back on every step, step indicators, the browser
  Back button, the logo link, and whether entered data is kept.
- **Mixed states:** tab and mode combinations, actions without Save, the same action twice,
  removing what was just added, optional fields left empty, carry-over between records.
- **Fresh and legacy states:** a brand-new user with no data, an unsaved change followed by a
  refresh, and old records opened in Edit.
- **Plans, permissions and roles:** every tier or role that changes what the screen shows, and
  every role the data flows to. If a tier has to be switched in the database to test it, record
  the original value and restore it afterwards.
- **Destructive and one-way actions** (delete, suspend, merge, cancel): test them, on test data
  only. Do not trigger actions that email or notify real people.

Hard reload before reading any value, and compare before and after each save.

## 2. Numbers

Every number on screen is a claim. Match each card, tile, badge, tab count, percentage and chart
tooltip against:

1. the list or table shown directly beside it,
2. the page it links to,
3. the database, where you have access.

Check specifically that:

- the count and the list use the same date range, status rule and filters;
- the header label ("All dates", a range, "Today") describes what the numbers actually cover;
- a percentage shown next to "x / y" equals x divided by y;
- search and filters either change both the count and the list, or clearly neither;
- "today" is the same day for the tester and for the app's time zone;
- totals still hold past any row limit the data layer may apply (often 1,000 rows).

## 3. Design and copy

- Compare with the design file for every module: every frame, including detail views, dropdowns
  and modals, and read the comments on the frames. If the design file cannot be opened, stop and
  say so rather than guessing. The design is the scope: do not ask for things it does not have.
- Read every line of visible text: brand casing, terminology, wording, typos.
- Zoom into every icon and image; blurry or pixelated is a bug.
- With the longest value in every field, check overlap, cut-off text and edge alignment.
- Check narrow and wide layouts (for example 320px, 375px, 768px and desktop): no horizontal
  scroll, nothing clipped, every control reachable.
- Basic accessibility: keyboard reach, visible focus, labels on icon-only controls.

## 4. Decide what is a bug

- Report only defects you reproduced. Trigger the state and retest before reporting.
- Label how each bug was confirmed: on screen, in the database, or from code only.
- Never claim "X cannot work" from a synthetic test; check the real element on the real screen.
- Product decisions, code-only risks and nitpicks are not bugs. Put them in a separate
  Observations section. Ideas that would improve the product go under UX Improvements.

## 5. Report

**In the chat reply:** lead with the outcome in one sentence, then a table with one row per check
and a pass or fail mark, then what was not tested and why. Keep it short.

**Then build the report document** (see `references/report-template.html`) and open it:

- an at-a-glance green/red table at the top;
- **Bugs:** title, severity, steps, expected, actual, how confirmed, annotated screenshot;
- **Observations** (non-bugs);
- **UX Improvements**;
- for a fix round: Before and After screenshots side by side for each bug, or a code snippet
  when there is no screen.

Screenshots are full size or zoomed crops, never downscaled. Mark the exact element with a box.
Name the file with the project, subject and date.

## 6. Fix rounds (only when asked to fix)

- Before any push, merge or database change, create a way back: a git tag and the old SQL or
  data saved outside the repo.
- Keep fixes minimal and consistent across platforms (web and mobile together). Do not add
  features that were not asked for.
- Commit and push only when the human says so, and build first.
- After the fixes: retest on screen, re-check the numbers, check the speed of the pages touched,
  and remove test data that is no longer needed.
- State plainly what changed that was not asked for, what test data was left behind, and what
  could not be verified (for example, mobile changes not run on a device).

## 7. What a good pass is not

- Not a list of everything that was clicked. Report findings, not activity.
- Not a claim of "no bugs" when parts were skipped. Say what was not covered.
- Not a second opinion on product decisions. Flag them once, in Observations.
