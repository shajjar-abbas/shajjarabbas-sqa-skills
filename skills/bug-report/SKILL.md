---
name: bug-report
description: Write one clear, reproducible bug report from a finding - title, environment, steps, expected, actual, severity, priority and evidence - in the format of the team's tracker (Jira, GitHub Issues, Linear, plain text). Use when asked to log, file, write up or improve a bug.
---

# Bug report

A bug report is done when someone who has never seen the bug can reproduce it in one try and
understands why it matters.

## Before writing

1. **Reproduce it again** from a clean state (hard reload, fresh login). Note whether it happens
   always, sometimes (x of y tries) or once.
2. **Shrink the steps** to the fewest that still trigger it. Remove anything that is not needed.
3. **Find the boundary:** which role, browser, device, data or setting it does and does not
   happen with. One working comparison ("works for Admin, fails for Staff") is worth a lot.
4. **Check it is new:** search the tracker for the same symptom. If it exists, add to that one.
5. **Check it is a bug:** compare with the requirement, the design, or a documented decision.
   If there is none, say "expected behaviour is not specified" instead of inventing one.

## The report

- **Title:** what is wrong, where, under which condition. State the defect, not the task.
  Good: "Checkout: total ignores discount when the basket has more than one item".
  Bad: "Discount bug", "Fix checkout".
- **Environment:** app version or commit, environment (staging, production), browser and
  version, OS or device, account role, date and time with time zone.
- **Preconditions:** data or settings that must exist first.
- **Steps to reproduce:** numbered, one action each, with exact values typed.
- **Expected result:** with the source (requirement, design frame, earlier behaviour).
- **Actual result:** what happened, including the exact error text.
- **Evidence:** a screenshot with the problem marked, or a short recording; console errors;
  the failing request and response (status, body) with secrets removed.
- **Frequency:** always, x of y, once.
- **Severity** (impact on the user) and **priority** (urgency to fix), kept separate:
  - Critical: data loss, security hole, payment wrong, app unusable, no workaround.
  - High: a main feature fails or gives wrong results; workaround is hard.
  - Medium: a feature misbehaves but there is a reasonable workaround.
  - Low: cosmetic, wording, minor layout.
- **Workaround**, if one exists.
- **Scope notes:** where else it does and does not happen.

## Rules

- One bug per report. Two symptoms with one cause may share a report; two causes may not.
- Facts, not blame or guesses. If you suspect a cause, label it "Possible cause".
- Never paste passwords, tokens, card numbers or personal data of real users. Mask them.
- Say how the bug was confirmed: on screen, in the database, or from reading code only.
- If the tracker has a template, use its field names and order.
