# Acceptance Criteria: Password Reset by Email

> Example only. This is the [acceptance criteria template](../../QA-Resources/templates/acceptance-criteria-template.md) filled in for the fictional "Aurora Notes" password-reset feature. Test cases for every criterion are in [test-cases.md](test-cases.md).

## Feature / Story: Password reset by email
- **Related Story ID:** US-1042
- **Author:** Product Owner
- **Last Updated:** 2026-12-24

## Format: Given / When / Then

### AC-01: Reset request for a registered email
- **Given** the user is on the "Forgot password?" page
- **When** the user submits a validly formatted email that matches a registered account
- **Then** a confirmation page appears saying an email will be sent if the account exists, and a reset email containing a single-use link valid for 24 hours is sent to that address

### AC-02: Set a new password from a valid link
- **Given** the user opened an unused reset link less than 24 hours old
- **When** the user submits a new password that meets the password policy and a matching confirmation
- **Then** the password is saved, a success page shows, and logging in with the new password succeeds

### AC-03: Reset request for an unregistered email
- **Given** the user is on the "Forgot password?" page
- **When** the user submits a validly formatted email that matches no account
- **Then** the same confirmation page appears, no email is sent, and the response does not reveal whether the account exists

### AC-04: Expired or already-used link
- **Given** a reset link is older than 24 hours or has already been used successfully
- **When** the user opens the link
- **Then** an error page explains the link is no longer valid and offers a way to request a new one, and the account password is unchanged

### AC-05: Password policy and confirmation checks
- **Given** the user opened an unused, unexpired reset link
- **When** the user submits a password shorter than the policy minimum, or a confirmation that does not match the first entry
- **Then** the form shows an error naming the exact problem, nothing is saved, and the link remains usable

### AC-06: Old password no longer works
- **Given** the user completed a password reset for an account
- **When** login is attempted with the previous password
- **Then** login is rejected with the standard invalid-credentials message

## Coverage checklist
- [x] Happy path - AC-01, AC-02
- [x] Negative cases - AC-03, AC-05
- [x] Edge cases - AC-04 (expiry, reuse)
- [x] Error handling - AC-04, AC-05
- [x] Permissions - n/a for this story (any authenticated-state user can request; covered in story US-1105)
- [x] State transitions - AC-02 (link consumed), AC-06 (old password rejected)

## Out of Scope (for this story)
- Rate limiting of reset requests (tracked as US-1106)
- MFA-protected accounts (US-1103)

## Sign-off
| Role | Name | Approved / Date |
|------|------|-----------------|
| Product Owner | Product Owner | 2026-12-18 |
| QA Lead | QA Lead | 2026-12-18 |
| Developer | Developer | 2026-12-18 |
