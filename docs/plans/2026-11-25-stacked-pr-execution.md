# Overlap stacked PR implementation, review, and verification

Start a dependent PR when its parent has committed the behavior the child needs. Land the bottom PR as soon as it qualifies. Run longer proofs already in the plan against identifiable builds while the implementers continue. The unit of implementation ownership is a PR. A lane still describes related work and dependency order.

## What needs to change

- [Planning](../../skills/writing-plans/SKILL.md) currently assigns one session to an entire lane, treats a contract as changing through review, and permits PR boundaries that cannot pass CI alone.
- [Execution](../../skills/orchestrate-execution/SKILL.md) gives each PR its own worktree and implementer. Review freezes that worktree and precedes the first push. Real-agent E2E already runs against a deployed commit, with a batched run and evidence for the PR.
- [PR feedback](../../skills/babysit-pr/SKILL.md) already tracks head-specific CI and repairs a stack bottom-up with one push owner. Its exit condition is stack-wide and its role ends at readiness. The fallback status script reports checks and conflicts but omits the approval decision.

## Requirements

| ID | Title | Requirement | Why |
| --- | --- | --- | --- |
| P1 | Committed handoff | When all parent behavior consumed by the child exists at a commit available to the child, the agreed fast proof of that behavior passes, and no open decision prevents its use, the orchestrator MUST dispatch the child in its own worktree at that SHA. On a shared clone this can coincide with parent review. | Review and implementation can overlap even before a parent push on a shared clone. |
| P2 | Updated parent | When the parent tip changes, the orchestrator MUST send the child owner the old base, latest SHA, and any interface or behavior changes. | A clean Git rebase can still leave a caller semantically wrong. |
| P3 | Child reconciliation | Before submitting a child for review or pushing it, its owner MUST reconcile the committed child work with the latest parent, resolve conflicts and rerun affected fast proofs. | The reviewed delta and its proofs must correspond to the intended base. |
| P4 | Independently landable PRs | When splitting a stack, the planner MUST make every prefix buildable, compatible with existing callers and safe to ship to the target branch. | Upper PRs may spend days in review or never land. |
| P5 | Bottom PR landing | When the current bottom PR targets the integration branch, execution has authority to merge, and that PR meets the repository's requirements for direct merge or queue admission, the orchestrator MUST take that action without waiting for upper PRs. Queue-only CI must pass before landing. | A slow child should not keep a ready parent open. |
| P6 | Landed base | When the provider confirms the parent has merged, the orchestrator MUST reconcile the remaining stack against the actual landed base before treating the next PR as ready. | Squash and rebase merges may replace the original parent commits. |
| P7 | Existing checkpoint proofs | When a large plan already includes a long verification that can run independently, the planner MUST assign that proof to the first planned build that contains the whole flow and identify which existing decision needs the result. | A checkpoint changes the schedule of an existing proof. |
| P8 | Background verification | When that build is available, execution MUST run or observe the checkpoint asynchronously, recording its build identity, owner, outcome and evidence in the existing run log. | Other implementation, review and eligible merges can continue during a simulator or preview run. |
| P9 | Applicable evidence | When a checkpoint result arrives, the orchestrator MUST apply it only to the named proof and the behavior and build it actually exercised. | A stale success cannot close an affected requirement and a late failure still needs an owner. |

## Spec changes

None.

## Delivery

One PR changes the planning guidance, execution guidance, PR feedback handoff and manual evaluation together. The change is workflow guidance. Use the existing PR map, requirement proofs, host agents, repository merge mechanism and run log.

1. **Dispatch dependent implementers (P1–P3).** Change the lane rule and its template and review prompt in `writing-plans`. Use the existing task dependencies and `Consumes`/`Produces` fields to define the handoff. In `orchestrate-execution`, start a separate child owner from the available commit while parent reviewers have exclusive use of the parent's primary worktree. If a remote worker can only see pushed refs, use the first reviewed push it can fetch. A design decision that invalidates the child's premise pauses the affected work. Coalesce parent updates to the newest SHA at the child's next safe point. If its review is active, queue the rebase until the pass finishes and use the existing review rules on the reconciled delta. Preserve the single push owner. Coordinate stack-wide restack/submit around active worktrees and publish only review-cleared branches, even if a higher branch has already been created locally.
2. **Land the bottom PR (P4–P6).** Replace the planning exception for CI-broken intermediate states. Split coordinated replacements into compatible stages, or keep an inseparable change in one PR. Make per-PR readiness available from `babysit-pr` during the stack round. Execution owns the merge decision. Check target, observed head, required approvals, checks, required reviews/proofs and open feedback for that PR at landing time. Read approval from the provider and use its normal protections and expected-head guard where available. Authorization to land a stack can cover the run. A request to prepare PRs ends at readiness. If queued, observe the queue-only checks and wait for confirmed landing before retargeting. A removal returns the PR to its owner for diagnosis and a fresh readiness decision. Preserve each child's old fork point, retarget the direct child to the integration branch, and replay only the child's own commits onto the landed base. Reconcile descendants bottom-up, refresh current-head checks and approvals, and evaluate the new bottom immediately. Coordinate with any in-flight restack or push. Upper PR feedback is independent of the lower PR's eligibility.
3. **Schedule existing long proofs (P7–P9).** In `writing-plans`, attach an optional checkpoint to an existing proof with the trigger build/PR, flow, and decision it informs (a particular merge or final plan acceptance). In `orchestrate-execution`, reuse a CI job or dispatch an available verifier against a pinned preview, artifact, or isolated simulator build. Record the run handle when starting so a resumed orchestrator can collect it. Preserve existing deployed-header verification and batching for real-agent flows. A PR-required check gates that PR's merge. A plan-level check gates final acceptance. Material changes to the exercised path invalidate that proof and require a targeted rerun against the corrected build. Honor exact-head requirements wherever the repository has them. Route failures to the responsible implementer even after its PR lands, using a follow-up PR for a landed defect. Continue unrelated work while resolving it.

## Verification of the proposed change

A local Git rehearsal produced a clean child rebase after the parent renamed a function. The caller still failed with an import error. After adapting the caller, squash-merging the parent and rebasing the child from its recorded parent tip, the caller passed and the child diff contained only its own file. This validates the Git mechanics. The host workflow and its elapsed-time benefit need the evaluation below.

Extend the delivery scenarios in [the manual eval](../../evals/README.md). Use a disposable three-PR stack and an already-planned mobile flow. For a timing comparison, run the existing and proposed workflows on fresh, equivalent inputs. Event order establishes whether work can overlap even when CI timing varies.

| Exercise | Expected evidence |
| --- | --- |
| Ask the planner to replace an API with an existing caller. | The proposed first prefix passes the existing caller proof, or the inseparable changes share a PR. |
| Start PR2, then make PR1 review change a consumed interface. | PR2 starts before PR1 review ends, its owner receives the new base, and an affected consumer proof passes after reconciliation. The remote refs exclude unreviewed PR2, and publishing PR1 leaves an active child review checkout at its pinned SHA. A remote-only child starts at the first accessible handoff. |
| Hold PR2 in review and squash-merge the approved, green PR1. | PR1 lands while PR2 is open. PR2 targets trunk, contains only its own delta, and reacquires whatever checks and approvals the updated PR requires. In a queue-backed variant, a queue-only check starts after admission. Removal leaves PR2 on its parent. Confirmed landing advances the stack. |
| Delay the existing mobile flow at the PR2 build while PR3 is implemented. | PR3 advances while the simulator runs. One launch satisfies the planned proof in the success case. A failure reaches its owner and holds the decision named in the plan. |
| Change the exercised mobile path during verification, then resume the orchestrator. | The old run is located from the log. Its result is retained as evidence for the older build. The affected flow is rerun and final acceptance uses applicable evidence. |

Record time from parent handoff to child start, time from bottom-PR readiness to landing, and duplicated or invalidated proof runs. These measurements expose whether overlap saves time or simply creates rework.

## Stack tool details for implementation

Keep an unreviewed child on an ordinary local branch outside the stack tool's submitted branch set until its first review clears. A branch can still start at the parent's exact commit. Update both backend references and the feedback skill's push table so its whole-stack examples apply to reviewed, publishable branches. Give the bottom PR its own readiness decision even when a higher PR has outstanding fixes. Keep one orchestrator responsible for pushes. If a backend already retargeted or restacked an open PR, verify the resulting base and diff before doing any local history rewrite.

GitHub's stack submit pushes all active branches, and its restack may update linked worktrees. Its mutation lock does not protect an active reviewer or editor. GitHub CLI provides an expected-head merge guard, and Graphite supports landing just the first PR. [GitHub stacked PRs](https://github.com/github/gh-stack) · [GitHub CLI merge](https://cli.github.com/manual/gh_pr_merge) · [Graphite merging](https://graphite.com/docs/merge-pull-requests)
