---
name: adversarial-review
description: Run one adversarial review pass on one commit and report verified findings. Use when the user asks for an adversarial review of a branch, commit, or PR, or when an orchestrator runs a pass.
---

# Adversarial review

Review one target commit against its base and report verified defects. You
coordinate the review; you do not fix code. Inputs, outputs, and how an
orchestrator starts a pass are in [format.md](references/format.md).

- **First pass.** Review `git diff <merge-base> <target>`. One independent finder
  covers a small diff and its tests. For a large diff, split the work by area,
  assigning dedicated finders to high-risk areas and the contracts between areas.
- **Fix review.** Skip re-review for a minor, well-scoped, non-architectural fix.
  Close it with focused checks. When a fix needs review, one independent finder
  covers it and its tests, even after a multi-finder pass. Review
  `git diff <prior-reviewed-commit> <target>` when
  the prior commit is an ancestor with the same merge base. Otherwise use the
  full PR diff. Require a full-panel review of the whole PR only when the fix
  significantly changes the architecture, such as moving ownership of shared
  state between components. Honor explicit user or repository panel requirements.
- Read `REVIEW.md` from the merge base. Cover every changed file in scope,
  following affected callers and callees.
- On code changes, give the finder covering tests the [audit-tests](../audit-tests/SKILL.md)
  skill and the changed tests and support code. Ask before exceeding five finders.
- **Neutral briefs.** Give each finder its files, the diff command, the goals
  and requirements as claims to break, and the base `REVIEW.md` as written.
  Never pass the implementer's report, a fix account, or any claim that the
  change is correct or tested, not even framed as claims to break. A "don't
  report" list of accepted or deferred findings is allowed. Use the
  [finder role](references/finder.md).
- **Disprove before reporting.** Wait for every finder, merge duplicates, and
  check each finding against the code. One verifier checks every finding:
  you, or, when any finding is CRITICAL or MAJOR and you run below the
  frontier reviewer effort, one verifier agent at that effort. Never start a
  verifier per finding. Refute a finding only with a cited
  line that makes its trigger impossible on its own path, or a run that shows
  correct behaviour. A check in today's callers does not refute or downgrade
  a defect in code that other callers can reach, or a check that the change
  removed. A failed repro is not a refutation: report the finding as
  UNPROVEN.
- **Review in place.** Finders and verifiers work in the implementer's
  worktree at the commit under review, and never clone, create worktrees or
  run installs. Record HEAD and the worktree's status first; tracked files
  and the index must match the target commit. Keep scratch files in the
  review directory outside the worktree. If HEAD or tracked files change
  during the pass, stop the pass and report what changed. With the
  implementer paused, restore only changes confirmed to come from the
  review to the recorded commit, including HEAD and the index. Remove only
  untracked files confirmed to have been created by the review; preserve
  every pre-existing untracked or ignored file. Never run a blanket clean
  or discard changes from another actor. If ownership is unclear, leave
  the worktree intact and report BLOCKED.
- **Fail closed.** If finders cannot start or the worktree's HEAD, tracked
  files or index do not match the target commit, report BLOCKED. Never
  review in your own context instead.
- **One heavy suite at a time.** Finders read code and run focused tests. A
  verifier runs a repository-wide suite only to settle a finding, and never
  while another agent on the machine runs one.
- **Models.** You use the reviewer model and effort from
  [model-choice](../model-choice/SKILL.md). Finders use its review finder
  row (`high`).
- **Hosts.** Finders are the `review-finder` agent (`code-factory:review-finder`
  in Claude Code). In Codex, spawn each finder with `model`,
  `reasoning_effort`, and `fork_turns: "none"`, and give it the finder role
  and its brief as file paths. Schedule waves against the host's available slots.
