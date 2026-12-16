---
name: test-cases
description: Design test cases from a requirement, user story, ticket, design or existing screen using standard techniques (equivalence partitioning, boundary values, decision tables, state transitions, error guessing) and output them as a table, CSV or spreadsheet. Use when asked to write test cases, a test plan, scenarios or a coverage checklist.
---

# Test case design

## 1. Understand what is being tested

Read the requirement, the acceptance criteria and the design. List:

- the actors (roles) and what each may do;
- the inputs, with their type, limits and whether they are required;
- the rules ("if A and B then C");
- the states an item moves through (draft, submitted, approved, cancelled);
- what is stored, what is sent (emails, notifications) and what other screens show it.

Write down every question the requirement does not answer. Unanswered questions are findings;
list them at the end instead of guessing.

## 2. Apply the techniques

- **Equivalence partitioning:** split each input into groups that should behave the same
  (valid, too short, too long, wrong type, empty). One case per group.
- **Boundary values:** for every limit, test just below, exactly on, and just above
  (min-1, min, max, max+1). Include zero, one, and the first and last item of a list.
- **Decision table:** for rules with several conditions, list the combinations and the expected
  outcome of each. Cover every outcome at least once.
- **State transitions:** every allowed move between states, and the moves that must be refused.
- **Pairwise** for many independent options (browser x role x plan) instead of all combinations.
- **Error guessing:** double submit, Back after submit, refresh mid-flow, two tabs, session
  expiry, slow or lost network, special characters, emoji, very long text, leading and trailing
  spaces, pasted text, time zone and daylight-saving edges, the same record edited by two users.

## 3. Cover every type

For each feature include cases for: the main success path; alternative paths; validation and
error handling; permissions (each role, and no login); data integrity (saved, shown everywhere,
survives reload); integrations (email, payment, files); layout at narrow and wide widths;
accessibility basics; and regression of nearby features.

## 4. Write the cases

One row per case, with these columns:

| ID | Area | Title | Preconditions | Steps | Test data | Expected result | Priority | Type |

- Title states the condition and the expected outcome ("Reject password shorter than 8").
- Steps are numbered and exact. Expected results are observable and specific.
- One check per case; do not chain unrelated checks.
- Priority: P1 must pass for release, P2 important, P3 nice to have.
- Type: positive, negative, boundary, permission, UI, integration, regression.

## 5. Deliver

- Output in the format asked for (Markdown table, CSV, or a spreadsheet file).
- Add a short coverage summary: number of cases by area and by type.
- List the open questions and the assumptions made.
- Mark which cases are good candidates for automation (stable, repeated often, data-driven).
