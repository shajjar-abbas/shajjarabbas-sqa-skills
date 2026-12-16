---
name: api-test
description: Test a REST or GraphQL API endpoint by endpoint - success cases, validation, authentication and authorisation, error handling, pagination, idempotency and contract - and report failures with the exact request and response. Use when asked to test an API, an endpoint, a webhook, or to check the backend behind a feature.
---

# API testing

Test only APIs you are authorised to test, on a test environment, with test credentials supplied
for that purpose. Never put real secrets in reports.

## 1. Learn the contract

Read the spec (OpenAPI, GraphQL schema, docs) or capture the calls the app makes. For each
endpoint note: method, path, auth, parameters, body schema, responses and side effects.

## 2. For every endpoint

**Success**
- Minimum valid request, and a request with every optional field.
- Response status, body shape, field types, and that the data was really stored (read it back).

**Validation**
- Each required field missing, null, empty, wrong type.
- Boundaries: min-1, min, max, max+1 for numbers, lengths and array sizes.
- Unknown extra fields, malformed JSON, wrong content type.
- Special characters, unicode, very long strings, negative and zero values, invalid dates.

**Authentication and authorisation**
- No token, expired token, malformed token: expect 401.
- A valid token of a role that should not have access: expect 403.
- **Another user's or tenant's record id** with your own valid token: must not return or change
  it. This is the most common serious API bug.
- Read-only roles attempting writes.

**Behaviour**
- Correct status codes: 200/201/204, 400/422, 401, 403, 404, 409, 429; never 500 for bad input.
- Error bodies are consistent, helpful and leak no stack traces, SQL or internals.
- Idempotency: repeat the same POST/PUT/DELETE; check for duplicates and correct replies.
- Pagination: first, middle, last and beyond-last page; page size limits; stable order; totals
  match the items returned.
- Filtering and sorting: each parameter alone and combined; invalid values.
- Concurrency: two updates to the same record; check for lost updates.
- Rate limits and large payloads, gently, on test environments only.

**Contract**
- The response matches the documented schema; no fields vanish or change type.
- Dates have a time zone; money has a currency and is not a float rounding surprise.

## 3. Webhooks and async work

Send valid, duplicate, out-of-order and invalid-signature events. Check each is handled once,
rejected safely, and that retries do not double-apply.

## 4. Report

For each failure: endpoint, what was sent (method, path, headers without secrets, body), what
came back (status, body), what was expected and why, and severity. Include a ready-to-run
command (curl) with placeholders for secrets.

Finish with a coverage table of endpoints by check, and what was not tested.

## 5. Keep it

Where the project has a test runner, turn the cases into automated tests or a saved collection
so they can be re-run after every change.
