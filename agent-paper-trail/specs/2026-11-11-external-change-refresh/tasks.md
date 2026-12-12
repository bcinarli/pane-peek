# External change refresh tasks

Scope accepted. See [delivery issue #219](https://github.com/bcinarli/pane-peek/issues/219). The [plan](plan.md) owns dependencies and unit boundaries; [validation](validation.md) owns acceptance verdicts. Ready means specified work, not satisfied dependencies or accepted delivery. Follow [agreed scope/checkpoints and shared review requirements](../../engineering-and-review.md#task-review); no default per-unit approval is required. Manual validation and acceptance of delivered scope remain separate from publication.

| Task | Status | Verdict | Next gate | Manual review | Publication | Evidence |
| --- | --- | --- | --- | --- | --- | --- |
| [change-source-feasibility](plan.md#change-source-feasibility) | Completed | Passed | None | Accepted for local storage | [PR #191](https://github.com/bcinarli/pane-peek/pull/191) merged | [Evidence](evidence/change-source-feasibility.md) |
| [browser-listing-refresh](plan.md#browser-listing-refresh) | Ready | Pending | Agree scope and collect the Release baseline | Pending | Not published | Not started |
| [details-refresh](plan.md#details-refresh) | Ready | Pending | Units 1–2 accepted and published | Pending | Not published | Not started |

Keep an implemented unit Active/Pending until its manual review is accepted.
