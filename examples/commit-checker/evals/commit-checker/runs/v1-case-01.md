**Verdict:** FIX
**Reasons:**
- Rule 1: "Feature:" is not an allowed type and there is no scope. It should be `feat(auth):`.
- Rule 2: "Added" is past tense and should be the imperative "add". The summary should start lowercase and has a trailing period.
- Rule 4: there is no blank line between the subject and the body.

**Corrected message:**
```
feat(auth): add password reset emails

Users can now request a reset link from the login page.
The link expires after 30 minutes.
```
