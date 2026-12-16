---
name: release-readiness
description: Produce a go / no-go release readiness report from the current state of testing - open bugs by severity, what was and was not tested, regression status, known risks and rollback plan. Use before a release, handover or client demo, or when asked "are we ready to ship", "what is left to test" or "is anything still open".
---

# Release readiness

The output is a decision someone can act on, backed by evidence. Do not soften it.

## 1. Gather the facts

- **Scope:** what is in this release (tickets, commits, features).
- **Testing done:** which features, roles, platforms and environments were tested, and how
  (on screen, automated, database, code reading only).
- **Testing not done:** everything skipped, blocked or only partly covered, with the reason.
- **Bugs:** open, fixed-and-verified, fixed-not-verified, deferred. Group open ones by severity.
- **Regression:** was a smoke or regression pass run on the final build? Result?
- **Non-functional:** performance of main pages, accessibility basics, security smoke,
  narrow-screen layout, browser and device coverage.
- **Data and operations:** migrations applied and reversible, configuration and secrets for
  production set, scheduled jobs, emails and payments in the right mode, monitoring in place.
- **Rollback:** how to go back, how long it takes, and whether it was tried.

Verify claims where it is cheap: re-open a "fixed" bug, check the build number, run the smoke
test again. Mark each fact as verified now or reported earlier.

## 2. Apply the exit criteria

Use the project's own criteria if it has them. Otherwise:

- No open Critical or High bugs without an accepted workaround and a named owner.
- Every fix in the release retested on the final build.
- The main paths for each role pass on the final build.
- Known gaps are listed and accepted by the person who owns the decision.
- A rollback path exists.

## 3. The report

Lead with the verdict in one line: **Go**, **Go with stated risks**, or **No-go**, and the one
or two reasons.

Then:

1. At-a-glance table: area, status (pass, fail, not tested), note.
2. Open bugs by severity, with the impact of each in plain words.
3. Not tested, and what the risk of each gap is.
4. Risks and assumptions, each with likelihood, impact and what would reduce it.
5. Decisions needed from the product owner, each stated as a clear question.
6. After-release checks: what to watch in the first hours and days.

## Rules

- "Not tested" is never reported as "passed".
- A count of bugs fixed is not readiness; the state of the final build is.
- If the evidence is thin, say so and recommend the smallest extra testing that would change
  the decision.
