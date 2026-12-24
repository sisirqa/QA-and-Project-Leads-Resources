# Bug Report: BUG-001 Reset link remains usable after a completed reset

> Example only. This is the [bug report template](../../QA-Resources/templates/bug-report-template.md) filled in for a defect found while testing the fictional "Aurora Notes" password-reset feature (US-1042). Found by test case TC-03; the re-run that verified the fix is in [test-cases.md](test-cases.md).

## Basic Information
- **Bug ID:** BUG-001
- **Priority:** High
- **Severity:** Major
- **Reporter:** Tester A
- **Assigned To:** Developer
- **Status:** Closed (fixed and verified)

## Description
### Summary
After completing a password reset, the same emailed link could be opened again and used to set another new password. The link was supposed to be invalid immediately after one successful use.

### Steps to Reproduce
1. Request a password reset for `tessa@example.com` and open the emailed link
2. Set a new password and reach the success page
3. Open the same emailed link again
4. The set-password form loads (it should show "link no longer valid")
5. Submit a second new password - it saves and logs out the account's other session intent

### Expected Result
Step 4 shows the "link no longer valid" error page, and no further password changes are possible.

### Actual Result
The link worked a second time and changed the password again.

## Technical Details
- **Environment:** Staging, Windows 11 / Chrome
- **Version:** Aurora Notes web 3.4
- **Build:** 2026.12.15-rc3

### Screenshots/Videos
[Attach relevant media]

### Logs
```log
2026-12-15 10:41:07 INFO  reset-token validated token=a1b2… action=password_set
2026-12-15 10:44:52 INFO  reset-token validated token=a1b2… action=password_set
```

## Impact
- **Users Affected:** Any user with access to the reset email (e.g. a shared inbox)
- **Business Impact:** Undermines the single-use guarantee of the reset link; a security review would flag it before release
- **Workaround:** None for users

## Notes
- Reproduced 3 of 3 times on build 2026.12.15-rc3
- First appeared in the new token implementation; token reuse check is missing on the success path
- Related: none

## Resolution
- Fix: token marked consumed immediately after the successful password change (build 2026.12.16-rc4)
- Verified: TC-03 run 2 on 2026-12-16 now shows "link no longer valid" - bug closed by QA Lead
