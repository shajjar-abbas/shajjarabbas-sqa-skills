# Shajjar Abbas SQA Skills for Claude Code

Ten skills that make Claude test like an experienced QA engineer and report the same way every
time. They are built on methods QA teams use everywhere: equivalence partitioning and boundary
values, session-based exploratory testing, risk-based regression, WCAG 2.2 for accessibility,
and access-control checks for security.

| Skill | Use it to |
|---|---|
| `/qa-pass` | Run a full QA pass on a feature: every control, edge case, role and number, with a bug report (PDF) |
| `/test-cases` | Design test cases from a requirement, ticket or screen, as a table, CSV or spreadsheet |
| `/exploratory-session` | Explore a feature in a time box with a charter, tours and session notes |
| `/bug-report` | Write one clear, reproducible bug report in your tracker's format |
| `/numbers-check` | Check every count, card, percentage and chart against its list and the database |
| `/api-test` | Test an API endpoint by endpoint: validation, auth, errors, pagination, contract |
| `/a11y-check` | Audit a page for accessibility against WCAG 2.2 AA |
| `/security-smoke` | Run a safe, basic security check on an app you are authorised to test |
| `/regression-check` | After a change, work out what to retest, run it, and report what was verified |
| `/release-readiness` | Produce a go / no-go report: open bugs, gaps, risks and rollback |

All of them share the same habits:

- report only what was reproduced, and say how it was confirmed;
- keep bugs, observations and suggestions apart;
- say plainly what was not tested;
- never type real passwords, and only touch data named as test data.

## Install

```bash
git clone https://github.com/shajjar-abbas/shajjarabbas-sqa-skills.git /tmp/sqa-skills
mkdir -p ~/.claude/skills
cp -R /tmp/sqa-skills/skills/* ~/.claude/skills/
```

Start a new Claude Code session and type `/` to see them. To install one skill only, copy just
its folder. To use them in a single project, copy the folders to `.claude/skills/` in that repo.

## Use

```
/qa-pass the checkout flow on staging
/test-cases for the password reset story in ticket 142
/numbers-check the admin dashboard
/regression-check after the last three commits
/release-readiness for Friday's handover
```

They work best with a browser tool connected (Claude in Chrome or Playwright) and, where you
have it, read access to the database.

## Make them yours

Put project facts where Claude will read them (`CLAUDE.md` or a `QA_NOTES.md` in the repo):

- which environments are safe to change, and which are production;
- the test accounts to use and how test data should be named;
- the design file link and the bug tracker's format;
- decisions already made, so they are not reported as bugs again.

Project notes override the skills where they differ.

## Contents

- `skills/<name>/SKILL.md`: one routine per skill.
- `skills/qa-pass/references/report-template.html`: the report layout, printed to PDF.

## Contributing

Improvements are welcome: keep each skill focused on one job, written as steps a tester can
follow, with no project-specific details.

## Licence

MIT, © 2026 Shajjar Abbas
