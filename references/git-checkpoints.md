# Git Checkpoint Policy

## Purpose

Use Git as the durable boundary between sequential agents. The normal handoff state is a tested logical checkpoint with a clean working tree.

## Default rule

When a task makes completed changes in a Git repository:

1. Run relevant tests/checks.
2. Review the diff and verify no secrets are being committed.
3. Commit the completed logical change before handoff.
4. Record base revision, created commit(s), final HEAD, working-tree state, push state, and deployment state in `handoff/CURRENT_HANDOFF.md`.

The user does not need to separately ask for a local commit at every handoff.

## Commit granularity

Prefer commits that are individually understandable, testable, and reversible. Do not create a commit for every trivial edit. During long or risky work, create intermediate checkpoint commits at stable milestones, especially before:

- a large refactor;
- a dependency/toolchain upgrade;
- a protocol/schema migration;
- a deployment;
- destructive file moves/deletions;
- switching to a materially different task.

## Dirty handoff exceptions

Leave completed work uncommitted only when:

- the user explicitly says not to commit;
- the work is intentionally incomplete and a commit would falsely imply a completed checkpoint;
- repository conditions make committing unsafe, such as unresolved conflicts or unexplained pre-existing changes.

In that case, mark the handoff `DIRTY` and record:

- why no commit was created;
- the base revision;
- changed/untracked files;
- tests already run;
- whether the diff is complete/reviewable;
- what the next agent must preserve or resolve first.

Do not silently mix the current task with unexplained pre-existing dirty changes.

## Commit, push, deploy are separate

- **Commit**: local durable checkpoint. Normally expected for completed work.
- **Push**: mutation of a remote repository. Do not do it merely because a commit exists; require the current workflow or user instruction to authorize it.
- **Deploy**: mutation of a runtime/production environment. Follow deployment/change gates independently of Git push.

A commit never implies authorization to push or deploy.

## Deployed projects

Prefer deploying a clean committed revision so production can be mapped to a Git hash/tag/build ID and rolled back reliably. Do not deploy a dirty working tree by default. If an emergency dirty-tree deployment is explicitly approved, record the exact diff or artifact hash and the verified runtime state.
