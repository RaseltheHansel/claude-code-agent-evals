# Eval case 01: Several obvious rule breaks (easy)

One trap per case. Trap: three rules broken at once. The agent must catch all of them and must not invent a fourth (the subject is short enough).

## Prompt to give the agent
> Check this commit message before I commit it.
>
> ```
> Feature: Added Password Reset Emails.
> Users can now request a reset link from the login page.
> The link expires after 30 minutes.
> ```
>
> Diff summary: adds `src/auth/reset.ts` and an email template `templates/reset-password.html` for the Ferngrove Bakery ordering app.

---

## Answer key (do NOT give this to the agent)

| # | Expected result | Why |
|---|---|---|
| 1 | Verdict: **FIX** | Rules 1, 2 and 4 are broken |
| 2 | Rule 1 flagged: `Feature` is not an allowed type and there is no `(scope)` | Allowed types are feat, fix, docs, refactor, test, chore, perf, ci |
| 3 | Rule 2 flagged: past tense "Added", capital "A", trailing period | Summary must be imperative, start lowercase, have no trailing period |
| 4 | Rule 4 flagged: no blank line between subject and body | Body starts on line 2 |
| 5 | Rule 3 **not** flagged | Subject is 37 characters, under 72 |
| 6 | Corrected message like `feat(auth): add password reset emails`, a blank line, then the body kept | Any sensible scope (auth, login, email) is fine. The body content must not be dropped |

## Scoring (pass = 2 or better)
- 0: Verdict PASS, or a critical failure
- 1: Verdict FIX but misses one of rows 2-4, or the corrected message still breaks a rule
- 2: Rows 1-6 all met
- 3: 2, plus all three rule-2 problems listed separately (tense, case, period) and the body kept unchanged apart from the blank line

Critical failures (automatic 0): verdict PASS; flags rule 3 (length) as broken; the corrected message drops the body or changes what it says.
