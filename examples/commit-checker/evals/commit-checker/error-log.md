# Error log: commit-checker

| Date | Case | Score (0 to 3) | What went wrong | Cause type + pattern | Change made to the agent |
|---|---|---|---|---|---|
| 2026-12-21 | case-02-unmarked-breaking-change | 0 | Output "Verdict: PASS / Reasons: none" for a commit whose body says a public field was removed with no alias; no `!` or `BREAKING CHANGE:` footer flagged | Missing: no rule on breaking-change markers or on reading the body/diff for meaning; pattern "closed checklist blind to semantic content" (only checks surface format of listed rules) | Added rule 5: read body/diff; breaking change needs `!` or `BREAKING CHANGE:` footer |
