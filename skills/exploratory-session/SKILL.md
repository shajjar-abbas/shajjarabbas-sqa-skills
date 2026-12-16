---
name: exploratory-session
description: Run a time-boxed exploratory testing session with a charter, test tours and heuristics, and return session notes with bugs, questions and coverage. Use when asked to explore an app or feature, "poke around", find what scripted tests miss, or test something with no written requirements.
---

# Exploratory testing session

Exploring is designing and running tests at the same time, guided by what you learn. It is
structured: a charter, a time box and notes.

## 1. Charter

Write one line before starting:

> Explore **<area>** with **<resources: roles, data, tools>** to discover **<information>**.

Set a time box (for example 45 to 90 minutes of work) and stay inside the charter. Things found
outside it go in the notes as "opportunities" for another session.

## 2. Map first

Spend the first part learning: list the screens, the actions on each, the data that moves
between them and the roles involved. This map is part of the result.

## 3. Tours and heuristics

Pick the ones that fit:

- **Feature tour:** touch every control once.
- **Data tour:** follow one record from creation through every screen that shows it, to deletion.
- **Money tour:** the features the business is paid for.
- **Bad-neighbourhood tour:** areas that changed recently or had bugs before.
- **Interruption tour:** refresh, Back, close the tab, lose the network, let the session expire,
  mid-action.
- **Extremes:** nothing, one, many, the maximum, more than the maximum.
- **SFDPOT:** Structure, Function, Data, Platform, Operations, Time. Ask what could go wrong in
  each.
- **CRUD on everything:** create, read, update, delete for each kind of record, as each role.
- **Consistency oracles:** the product should agree with itself, with its past behaviour, with
  comparable products, with its documentation and with what users reasonably expect.

Follow surprises. When something looks odd, vary one thing at a time until you know exactly
when it happens.

## 4. Take notes as you go

Record, with times: what was tried, what was seen, bugs, questions, ideas for more tests, and
anything that blocked testing. Take a screenshot for every oddity before moving on.

## 5. Debrief

Return a session sheet:

- Charter, start and end, environment, build, roles used.
- **Coverage:** what was explored, and what was not reached.
- **Bugs:** each reproduced and written up (use the bug-report skill format).
- **Questions** for the product owner or developers.
- **Risks and observations** that are not bugs.
- **Next charters:** what deserves its own session.
- Rough time split: testing, investigating bugs, setup.

## Rules

- Only use test accounts and test data; do not trigger real emails, payments or deletions of
  real records.
- Do not report something you could not reproduce as a bug; list it as "seen once".
