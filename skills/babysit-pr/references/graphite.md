# Graphite (gt) backend

Detection: `.git/.graphite_repo_config` exists, or `gt ls` succeeds.

## Stack model

`gt ls` prints the stack; parse bottom (closest to trunk) → top. A standalone branch is a one-branch stack — the same flow applies.

## The fix cycle (per branch with issues, bottom → top)

Start an unreviewed child as an ordinary Git branch at its parent's handoff
SHA. Track it in Graphite when the child clears first-push review. Coordinate
with owners before `gt modify` or `gt restack` can rewrite descendants. Run
the fix in its owner's worktree.

```bash
gt checkout <branch>          # switch to the branch that owns the fix
# ...fix, verify locally...
git add <specific files>
gt modify --commit -m "<fix description>"   # commit onto this branch
gt restack --only             # update this branch from its owning worktree
```

When every included tip is cleared, the push owner submits the stack once:

```bash
gt submit --stack
```

## Rules

- `gt modify --commit` + `gt restack` is the stack-native amend path — allowed here even though the generic hard rule says new-commits-only; Graphite manages the rewritten history and force-pushes safely via submit.
- If only a lower prefix is cleared, use `gt submit --branch <highest-cleared-branch> --no-stack --no-interactive`. Preview the branch list with `--dry-run`. Have each affected child owner restack in its own worktree at a safe point before evaluating it.
- After a restack, re-check all higher PRs from scratch: the restack itself can introduce new conflicts or CI failures upstack.
- Merge conflicts during restack: resolve markers, `git add <files>`, then `gt continue`. Abort with `gt abort` if unresolvable and report.
- Finding each branch's PR: `gh pr view <branch> --json number,url,headRefOid` works per branch; `gt ls` shows PR associations too.
- For authorized landing, target the bottom PR. After confirmation, inspect its child's base and diff before applying any additional local restack.
