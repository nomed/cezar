# Cross-repository collaboration through native trackers

Status: sponsor-directed contract candidate, live qualification pending. Governing request: [Golden Path #413](https://github.com/retex-iconic/golden-path/issues/413). This repository has Issues disabled, so retain that work item rather than enable Issues. The owner directed on 2026-12-31 that agents can seek answers and assign work by issue handoff in any repository their effective identity can access; implementation remains in the destination's native project.

## Baseline and design

The existing [GitHub tracker](../trackers/github.md) already accepts an explicit owner/repo for issue search, view, creation and comment. Prefer those operations. Use the actor's current credentials, never the destination's elevated reviewer/maintainer identity, never export or copy tokens. Existing project credential binding and permission checks remain. No new portfolio allowlist, new mandatory configuration, code/PR mutation across projects, or automatically broadened GitHub App installation. A denied or unverified operation is reported as such. Avoid disclosing restricted material to less restrictive destinations.

This is not a change to same-project [task dispatch](2026-09-10-dispatch.md): a dispatched child forks the parent's committed branch and returns changes to that branch. Cross-repository work instead uses a native issue and the destination's existing intake/automation, a separate local worktree, and native review/merge. Do not fork another repository through child dispatch. A repository with no configured runner can receive a request but is not assumed to be executing. Source-side monitoring uses existing authorized scheduling and notifications, not a new polling process or uncontrolled fan-out.

## Workflow

1. Read the destination contract and existing issues/PRs at exact revisions; answer directly if possible.
2. Use explicit target in every tracker operation. Search by origin issue link and exact request; reuse or create a single native issue, confirm readback and backlink. Uncertain create outcome is reconciled before retry.
3. Include origin link, exact consumed version/revision, sanitized evidence, scope, acceptance and dependency. Do not add foreign gate/claim/dispatch labels, assign a person without authority, or represent requester as sponsor. Destination PO accepts or declines against its own programme, attaches native parent and dispatches eligible work under local rules.
4. Return a receipt linking reviewed exact head, CI, merge SHA, required artifact/contract version and limitations. Origin checks the receipt and continues when the requirement, not merely issue closure, is satisfied. Continue independent work on existing contracts/stubs.
5. The canonical work state remains in the tracker; no duplicate task register or new cost-accounting scheme. Any need for a new cross-project runtime primitive is a separate implementation decision supported by qualification evidence.

## Executable qualification criteria (not run)

Use actual configured Loyai and RGK agent identities in an isolated synthetic scenario approved by the native owners. Use no production data, no elevated credentials, no new permissions. Record actor, source/destination, run, issue URLs, exact test commands and results. Keep synthetic requests clearly marked and close them truthfully after evidence, through native ownership.

- Permitted cross-repository read/search and issue create/comment with explicit target; verify source remains unchanged and both links resolve.
- Denied repository or issue-write permission fails closed without identity switch or fallback.
- Existing issue and ambiguous create are reconciled without a duplicate.
- Foreign request outside target mandate does not dispatch; eligible request is admitted by destination owner, not the source.
- Destination implementation uses its own task, worktree, budget, identity, CI and independent review. Same-project dispatch behavior unchanged.
- Missing artifact or incompatible receipt does not unblock dependent work; a valid exact contract receipt resumes the origin slice without waiting for sponsor relay. Source remains free to perform unrelated work.
- No leakage across visibility, no protected label mutation, no new permissions, no production or release action.

Run existing tracker and dispatch regressions as appropriate. Record PASS/FAIL/NOT_RUN independently for each criterion. If the installed gh wrapper or app binding forbids the target, capture the exact sanitized denial and diagnose before proposing a narrowly scoped transport change. Do not declare the live capability verified from the descriptor alone.
