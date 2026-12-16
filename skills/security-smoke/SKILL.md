---
name: security-smoke
description: Run a basic, non-destructive security smoke test on an application you own or are authorised to test - access control between users and roles, session handling, input handling, exposed data and headers - and report findings by severity. Use when asked for a quick security check, an access-control review, or a pre-release security sanity pass. Not a penetration test.
---

# Security smoke test

**Scope and permission first.** Run this only on an application the requester owns or has
written authorisation to test, on a test environment, with test accounts. No denial-of-service,
no mass scanning, no attacks on other people's systems or data, and stop at proof: show that a
door is open, do not walk through and take things. If authorisation is unclear, ask before
testing.

## 1. Access control (where most real findings are)

With two test accounts in different roles, and two in different organisations or tenants:

- Open each page URL of the higher role while signed in as the lower role.
- Call the same requests the higher role's screens make, as the lower role.
- Change ids in URLs and request bodies to another user's or tenant's record (read, edit,
  delete). None should succeed.
- Use features that should be off for the plan, role or state by going to the URL directly.
- Repeat signed out. Nothing private should load.
- Check that hiding a button is backed by a server-side refusal.

## 2. Sessions and authentication

- Sign out, then press Back and re-use an old tab: private data must not load.
- Session expires after inactivity; password change and sign-out end other sessions where the
  product promises it.
- Login errors do not reveal whether the email exists; reset links are single use and expire.
- Repeated wrong passwords are slowed or locked (try a handful, not a flood).
- Cookies carry Secure, HttpOnly and SameSite; tokens are not in URLs or logs.

## 3. Input handling

- In text fields that are shown back on other screens, enter harmless markers such as
  `<b>x</b>` and `"><i>x</i>`; they must show as text, not render as HTML.
- A single quote and other special characters must not produce database errors.
- File uploads: wrong type, wrong extension, oversized, and a file with HTML content; check
  how it is served back.
- Links and redirects that take a URL parameter do not send users to arbitrary sites.

## 4. Exposure

- Responses do not include fields the screen does not need (password hashes, other users'
  emails, internal ids, secrets).
- No secrets or private keys in the page source, JavaScript bundles or public repository.
- Error pages show no stack traces, queries or file paths.
- Security headers present: Content-Security-Policy, Strict-Transport-Security,
  X-Content-Type-Options, frame protection. HTTPS everywhere.
- Storage buckets and file links are not listable or guessable; private files need a signed or
  authorised link.

## 5. Report

| Finding | Where | How shown (safe proof) | Impact | Severity | Suggested fix |

Severity: Critical (other users' data or accounts reachable), High, Medium, Low, Informational.
Mask any real data. State clearly what was in scope, what was not tested, and that this is a
smoke test, not a full penetration test.
