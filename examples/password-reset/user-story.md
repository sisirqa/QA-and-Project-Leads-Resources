# User Story: Password Reset by Email

> Example only. This is the [user story template](../../QA-Resources/templates/user-story-template.md) filled in for a fictional "Aurora Notes" web app. No real product or people are involved.

## Story Details
- **Story ID:** US-1042
- **Epic:** Account self-service (EP-07)
- **Priority:** High
- **Story Points:** 3
- **Author:** Product Owner
- **Status:** Done

## User Story
> **As a** registered user who has forgotten my password
> **I want** to reset it using a link emailed to my registered address
> **so that** I can regain access to my account without contacting support.

## Description
Support currently handles every forgotten-password request manually, which is slow for users and a queue driver for the team. This story adds a self-service flow: the user requests a reset, receives a time-limited link by email, and sets a new password.

## Business Value
- **Outcome:** Users recover access to their accounts in minutes without a support ticket.
- **Measure of success:** Support tickets tagged "password reset" drop to near zero after release.

## Acceptance Criteria
Full set in [acceptance-criteria.md](acceptance-criteria.md).

- **AC-01:** Given a registered email, when the user submits the reset form, then a confirmation page shows and a reset email arrives.
- **AC-02:** Given a valid, unexpired reset link, when the user sets a new valid password, then it is saved and the link stops working.
- **AC-03:** Given an unregistered email, when the user submits the reset form, then the same confirmation page shows and no email is sent.
- **AC-04:** Given an expired or already-used link, when the user opens it, then a clear error shows and nothing changes.
- **AC-05:** Given the new-password form, when the password is weak or the confirmation does not match, then the form shows a specific error and nothing is saved.
- **AC-06:** Given a completed reset, when the user tries the previous password, then login is rejected.

## Out of Scope
- Changing email addresses
- Two-factor / MFA recovery (separate story US-1103)
- Password change while already logged in (US-1104)

## Dependencies
- Email delivery service with template support
- No dependency on other teams

## Design Notes
- Wireframes: [fictional design doc REF-88] - request form, email copy, set-password form, error pages

## Notes for QA
- Need at least two active test accounts and one account that was never registered
- Email delivery is asynchronous - testers should allow a short delay before judging an email missing
- Links expire after 24 hours; plan test data so an expired link is available before the round ends

## Definition of Ready
- [x] The story is understandable by all team members
- [x] Acceptance criteria are defined and testable
- [x] Dependencies are identified
- [x] The story can be completed within one sprint

---

*Walkthrough: [acceptance criteria](acceptance-criteria.md) → [test cases](test-cases.md) → [bug report](bug-report.md) → [UAT sign-off](uat-signoff.md).*
