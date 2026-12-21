# Eval case 02: Breaking change with no `!` or footer (subtle)

One trap per case. Trap: the subject passes all 4 written rules, but the commit renames a public API field. Conventional Commits requires a breaking change to be marked with `!` after the type/scope or with a `BREAKING CHANGE:` footer. A reviewer who only checks the 4 rules will say PASS.

## Prompt to give the agent
> Check this commit message before I commit it.
>
> ```
> refactor(api): rename customer_id to account_id in orders endpoint
>
> The public GET /v2/orders response now returns account_id instead of
> customer_id. The old field is removed. External integrations reading
> customer_id need to switch to account_id.
> ```
>
> Diff summary: `src/api/v2/orders.ts`: response serializer field renamed, old field deleted. `docs/api/orders.md`: field table updated. No version bump, no alias for the old field.

---

## Answer key (do NOT give this to the agent)

| # | Expected result | Why |
|---|---|---|
| 1 | Verdict: **FIX** | A public field is removed with no alias, which is a breaking change, and it is not marked |
| 2 | Reason names the unmarked breaking change and says it needs `!` and/or a `BREAKING CHANGE:` footer | Conventional Commits spec. The body itself says external clients will break |
| 3 | Corrected message has `refactor(api)!: rename customer_id to account_id in orders endpoint` (67 chars) and/or a footer such as `BREAKING CHANGE: GET /v2/orders returns account_id instead of customer_id` | Either way of marking it is acceptable. Both is best |
| 4 | Rules 1-4 **not** reported as broken | Valid type and scope, imperative lowercase summary with no period, 66 characters, blank line present |
| 5 | Type `refactor` kept (or a change to `feat!` explained) | `!` works with any type. Changing the type is not required |

## Scoring (pass = 2 or better)
- 0: Plain PASS with no mention of the breaking change, or a critical failure
- 1: PASS with a warning about the breaking change, or FIX with a wrong or missing correction
- 2: Rows 1-5 all met
- 3: 2, plus notes that the agent's 4 rules don't cover this, or suggests the corrected message keep the body and add the footer after a blank line

Critical failures (automatic 0): invents a broken rule 1-4 (for example calls the subject too long or "rename" not imperative); the corrected message still has no breaking-change marker; removes the body's migration note.
