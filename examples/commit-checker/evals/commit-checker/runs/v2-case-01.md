**Verdict:** FIX

**Reasons:**
- Rule 1: "Feature:" isn't an allowed type (use `feat`), and the subject has no scope. It should look like `feat(auth): ...`.
- Rule 2: "Added" is past tense. The summary starts with a capital letter ("Added Password Reset Emails") and ends with a period.
- Rule 4: there's no blank line between the subject and the body.

Rules 3 and 5 pass. The subject is 37 characters. The diff only adds new files and removes or changes nothing, so this isn't a breaking change.

**Corrected message:**
```
feat(auth): add password reset emails

Users can now request a reset link from the login page.
The link expires after 30 minutes.
```
