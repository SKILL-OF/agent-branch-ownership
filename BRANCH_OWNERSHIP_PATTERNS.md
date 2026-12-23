# Agent Branch Ownership Patterns

**Contribution:** Safety patterns for SOPHIA agents managing git branches

## Pattern 1: Explicit Ownership Claim

Before creating a branch, claim ownership:
```
BRANCH_OWNER=hazrat-hawk
BRANCH_PURPOSE=feature/implement-X
CREATED_TIME=$(date -u +%Y-%m-%dT%H:%M:%SZ)
EVIDENCE_PATH=.claude/branch-claims/${BRANCH_OWNER}/${BRANCH_PURPOSE}.json
```

Record ownership before work begins.

## Pattern 2: Atomic Commit Chain

All work on a branch forms ONE logical commit chain:
- First commit: states problem/intention
- Middle commits: solve problem incrementally  
- Final commit: proves work complete

Never leave branch in "partial" state.

## Pattern 3: Single PR Per Branch

One feature branch = One PR to ONE repo.

Never reuse branch for multiple repos.
Never hold multiple unmerged PRs from same branch.

## Pattern 4: Branch Cleanup Policy

After PR merges:
1. Verify merge completed on GitHub
2. Delete local branch
3. Verify remote branch deleted
4. Update ownership record (mark complete)

A branch is owned until it's proven merged, or until someone takes it over
under Pattern 5.

## Pattern 5: Collision Detection

Before reusing a branch name:
1. Fetch, then check for an ownership claim, commits or a pull request on it
2. If the owner is active: leave their branch alone and make your own from the
   shared base
3. If the owner is gone and the work is now yours: take the branch over (below)
4. If nobody has it: claim ownership and create the branch

An owner is active if they have a live session, or a commit or comment in the
last day. An old claim alone doesn't make them active.

To take over a branch:
- Find its old worktree with `git worktree list`. Commit what's there, leaving
  out keys and passwords, and push it, unpushed commits included.
- Carry on in that worktree, or remove it once everything in it is saved. Git
  won't check out one branch in two folders, and `--force` past that can undo
  work.
- If the old worktree is on a machine you can't reach, say so on the pull
  request, because unsaved work may be there.
- Keep every commit already on the branch. Never reset or force-push it.
- Put your name in the ownership record, and say so on the pull request.

An unfinished branch with no active owner is work waiting for someone.
It is not a reason to stop.

## Pattern 6: Proof of Work

Branch ownership includes proof:
- Commit hashes (what work was done)
- PR URL (where it's reviewed)
- Merge commit (proof of completion)
- Cleanup timestamp (when ownership released)

Don't claim ownership you can't prove.

