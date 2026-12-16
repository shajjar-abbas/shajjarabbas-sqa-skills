---
name: regression-check
description: After a code change, fix or release candidate, work out what could have been affected, choose what to retest, run a smoke and targeted regression pass, and report what was verified and what was not. Use when asked to retest after a fix, verify a release, check nothing else broke, or run a smoke test.
---

# Regression check

## 1. Know what changed

Read the diff, the commits or the release notes. List the files, functions, queries, database
objects, configuration and shared components that changed.

## 2. Impact analysis

For each change ask where else it is used:

- shared components, helpers and styles (search for every usage);
- database functions, views and columns read by other screens;
- the same logic duplicated on another platform (web and mobile) or another role's screens;
- things that depend on the output: reports, exports, emails, notifications, scheduled jobs;
- configuration, permissions and feature flags.

Write the list of affected areas. This is the retest scope.

## 3. Choose what to run

- **The fix itself:** the original steps of each fixed bug, plus its edge cases. A fix is
  verified only when the original failing steps now pass.
- **Around the fix:** the same feature with other data, roles and states.
- **Smoke test:** sign in as each role; open each main page; create, edit and delete one test
  record; the money path; sign out. Fast and wide.
- **Risk-based regression:** the affected areas from step 2, deepest where the impact is
  highest and where bugs have appeared before.
- **Automated suite**, if the project has one: run it and read the failures.

## 4. Run it properly

- Test the build that will ship, on an environment like production.
- Hard reload or reinstall first so cached code is not what you are testing.
- Compare before and after where you can: screenshots, numbers, response bodies.
- Check the things changes most often break without anyone noticing: totals and counts, empty
  states, permissions, narrow layouts, loading and error states, page speed.

## 5. Report

- One table: each fixed item and each regression area, with pass or fail and how it was checked.
- New bugs found, written up separately from the fixes.
- **Not verified:** what was skipped and why (no device, no access, out of time). Never fold
  this into a general "all good".
- A clear statement: safe to release, safe with stated risks, or not safe, and the reason.

## 6. Leave it clean

Remove the test records you created, restore any setting you changed, and note anything left
behind on purpose.
