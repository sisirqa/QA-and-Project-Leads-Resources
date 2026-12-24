# Raw AI Output: First-Draft Test Cases

> Example only, fictional "Aurora Notes" data throughout. This is the AI's response to the [prompt](prompt.md), reproduced to show its typical strengths and flaws. Do not use it: the usable version is the [human-edited final](human-edited-final.md).

The output below is unedited, in the form such tools typically return: fluent, fast, and wrong in quiet ways - an invented feature, vague steps, a missing edge case, and length no one would keep.

---

**US-1042 Password Reset — Test Cases (Draft)**

Great story! Below are comprehensive test cases covering all criteria, plus some additional scenarios I recommend.

**TC-01: Verify password reset via email with registered email (AC-01)**
Preconditions: User is on the Forgot Password page
Steps:
1. Navigate to the Forgot Password page
2. Enter the registered email address
3. Click Submit
4. Check that a confirmation page is displayed
5. Verify the reset email is received
Expected Result: The user receives a password reset email with a link that allows them to successfully reset their password, and the confirmation page is shown.

**TC-02: Verify complete password reset flow end to end (AC-01, AC-02)**
Preconditions: User has received a reset email
Steps:
1. Open the reset link from the email
2. Set a new valid password
3. Verify success
Expected Result: Password reset is successful and the user can login with the new password.

**TC-03: Verify reset link security best practices**
Preconditions: A used reset link exists
Steps:
1. Open the previously used link
2. Attempt to set another new password
Expected Result: The system should prevent reuse of the link, ideally showing an appropriate error message per industry standards.

**TC-04: Verify MFA-protected account reset flow**
Preconditions: User account has MFA enabled
Steps:
1. Request password reset for the MFA account
2. Complete the reset flow
Expected Result: The flow completes and MFA challenges are appropriately handled.

**TC-05: Verify password strength validation feedback**
Preconditions: An unused reset link is available
Steps:
1. Open the link
2. Enter a weak password
3. Observe behavior
Expected Result: An appropriate error is displayed and the password is saved successfully if valid.

**TC-06: Verify old password no longer works**
Preconditions: Reset completed
Steps:
1. Log in with the previous password
Expected Result: Login fails.

**Needs clarity:** none identified.
