---
name: sequential-agent-handoff
description: Initialize or retrofit a project for sequential handoff between coding/research agents, including local apps, multi-component client/server repos, and deployed server projects. Use when starting a new project, making an existing repo agent-friendly, switching among agents over time, or setting up durable project memory, proposals, decisions, protocol/operations/deployment docs, and safe production-change boundaries so context survives without prior chat history.
---

# Sequential Agent Handoff

Set up a repository so different agents can take turns on the same project without parallel coordination or dependence on prior chat context.

## Core model

Treat the repository as project memory:

- `AGENTS.md` — how agents must work in this project.
- `docs/CURRENT_STATE.md` — current factual state, not history.
- `handoff/CURRENT_HANDOFF.md` — latest agent-to-agent relay note; rewrite each handoff.
- `docs/CHANGE_PROPOSALS.md` — unapproved future suggestions discovered during work.
- `docs/ROADMAP.md` — work the user has actually decided to pursue.
- `docs/DECISIONS.md` — durable architectural/product/security/operational decisions and rationale.
- Git history — implementation history and durable handoff checkpoints.

The key distinction is: **proposal != requirement != roadmap item != decision**.

For deployed projects, also distinguish: **repository state != deployed runtime state**.

## Classify the project before scaffolding

Choose the lightest profile that matches reality:

- `minimal` — small/local project needing only handoff memory.
- `standard` — normal application/research project with product goals and architecture.
- `server` — application has a deployed backend/runtime or service target.
- `client-server` — multiple cooperating components such as mobile/web client + backend with a shared protocol.

Use `scripts/bootstrap_project.py <project-root> --profile auto` to make a conservative heuristic suggestion, or pass an explicit profile. Auto-detection is only a starting point; verify it from the project and user intent.

For `server` or `client-server`, read `references/server-projects.md` before finalizing docs.

## New project workflow

1. Establish the project's goal, scope, constraints, expected near-term work, and whether it has a deployed runtime.
2. Select the profile.
3. Run `scripts/bootstrap_project.py <project-root> --profile <profile>`.
4. Replace template placeholders with concrete project facts.
5. Keep unknowns explicit; do not invent architecture, deployment targets, security requirements, or roadmap items.
6. Do not create historical documents for a project with no history.

## Existing project workflow

1. Inspect `git status`, recent commits, README/docs, build config, source structure, and deployment/operations material before writing project memory.
2. Determine current capabilities from code/tests/runtime evidence, not only old documentation.
3. Determine whether production/runtime contains code or config newer than the local repo.
4. Run the bootstrap script to add missing workflow files without overwriting existing files.
5. Reconcile stale scope statements such as `prototype-only`, `viewer-only`, `temporary`, or `do not add features`.
6. Preserve valuable investigation material under `docs/history/` and mark it historical if it no longer defines current scope.
7. Do not change business code during workflow initialization unless the user explicitly asks.

### When production may be the only current copy

Do not immediately declare the local repo the source of truth. First inventory the runtime, copy only non-secret application source/config templates as appropriate, compare hashes/diffs, establish a baseline commit, and record the deployed revision. Never import runtime secrets merely to make the repo complete.

## Documentation priority

Use this default precedence unless the project explicitly defines another:

1. Current explicit user instruction
2. `AGENTS.md`
3. `docs/CURRENT_STATE.md`
4. `docs/PRODUCT_GOALS.md`
5. `docs/ARCHITECTURE.md` / `docs/SECURITY.md` / protocol docs
6. `docs/DECISIONS.md`
7. `docs/ROADMAP.md`
8. `docs/CHANGE_PROPOSALS.md`
9. `handoff/CURRENT_HANDOFF.md`
10. `docs/history/**`

A handoff may describe recent context but must not silently override stable architecture/security decisions. Historical docs are evidence, not current scope.

## Starting a work session

Before editing:

1. Run `git status` and `git log -5 --oneline` when Git is available.
2. If the working tree is already dirty, determine whether those changes are explained by the current handoff before editing; do not silently absorb or overwrite unexplained work.
3. Read `AGENTS.md`.
4. Read `docs/CURRENT_STATE.md`.
5. Read `handoff/CURRENT_HANDOFF.md`.
6. Read only stable docs relevant to the task.
7. Inspect the last implementation/commit when the handoff references it.
8. Identify related proposals; do not implement them merely because they exist.
9. For deployed projects, compare the task against the documented deployed revision and change boundary.
10. Surface material conflicts between docs, code, and runtime before relying on them.

## Finishing a work session

Before handing off:

1. Run relevant tests/build/checks.
2. Review the diff for unintended changes and secret leakage.
3. In a Git repository, commit completed modifications before handoff. Treat the handoff boundary as a local Git checkpoint; the user does not need to separately request a commit.
4. Use logical, reviewable commits rather than one commit per trivial edit. For long or risky work, create intermediate checkpoint commits at stable milestones and before switching to a materially different task.
5. Leave completed work uncommitted only when the user explicitly forbids commits, the work is intentionally incomplete, or repository conditions make committing unsafe. Mark that handoff `DIRTY`, state the reason, list changed files, and preserve enough diff/test context for the next agent.
6. Update `CURRENT_STATE.md` only when current project facts changed.
7. Update `DECISIONS.md` only when a durable decision changed.
8. Add a proposal only for a meaningful future improvement that is not part of the current task.
9. For deployed projects, update deployed-state facts only after deployment/verification actually occurred.
10. Rewrite `CURRENT_HANDOFF.md`; do not append an endless agent diary.
11. Report base revision, commits created, final HEAD, clean/dirty working-tree state, push state, deployment state when relevant, and unresolved risks.

A local commit does **not** authorize a remote push or a deployment. Treat `commit`, `push`, and `deploy` as separate actions with separate authorization.

For detailed checkpoint and dirty-handoff rules, read `references/git-checkpoints.md`.

## Server and production boundaries

For server/deployed projects, explicitly classify changes into four layers:

1. **Application layer** — source code, tests, application-owned assets/config templates.
2. **Deployment layer** — packaging, service unit/drop-ins, deploy scripts, runtime paths, restart/health/rollback procedure.
3. **Host/infrastructure layer** — firewall, routing, NAT, DNS/DHCP, VPN/proxy, OS networking, cloud/network infrastructure, host security policy.
4. **Secrets/runtime-state layer** — credentials, private keys, tokens, mutable runtime databases/state, generated sessions.

Do not collapse these layers into “server changes.” Application work does not imply permission to alter host infrastructure. Never commit secrets/runtime-state merely because a server project needs them at runtime.

For production deployment, prefer a clean, committed source revision so the deployed state can be identified and rolled back. Do not deploy a dirty working tree by default. A dirty-tree emergency deployment requires explicit approval and must record the exact uncommitted diff or artifact hash in the handoff/deployment record.

For change gates, use project-specific policy in `AGENTS.md`. A safe default is:

- application code: normal task scope;
- deployment/service configuration: review impact before applying;
- host/network/infrastructure: explicit user approval before mutation;
- secrets/private keys: do not copy into repo or handoff docs.

## Client/server and protocol changes

For multi-component features, manage the feature end-to-end rather than as unrelated client/server edits.

Before changing a shared protocol:

1. Define the contract/schema/behavior first.
2. Identify affected components and compatibility impact.
3. Decide deployment order and old-client/old-server behavior.
4. Prefer additive/backward-compatible changes once users may run different versions.
5. Record durable protocol/versioning choices in `DECISIONS.md` when appropriate.

Do not require client and server to upgrade in lockstep unless the project explicitly accepts that constraint.

## Change proposal lifecycle

Use stable IDs: `P-001`, `P-002`, ... Never renumber existing proposals.

Allowed statuses:

- `PROPOSED`
- `NEEDS_RESEARCH`
- `NEEDS_USER_DECISION`
- `ACCEPTED`
- `DEFERRED`
- `REJECTED`
- `IMPLEMENTED`
- `SUPERSEDED`

Agents may create, investigate, refine, defer with evidence, or link duplicate proposals. An agent must not mark its own idea `ACCEPTED` unless the user/current task explicitly approves it.

For deployed/multi-component projects, proposals should also state affected components, compatibility impact, deployment/runtime impact, and whether explicit approval is required before applying to production.

When the user approves a proposal:

1. Mark it `ACCEPTED`.
2. Add approved work to `ROADMAP.md` when appropriate.
3. If it creates a durable architectural/product/security/operational decision, record it in `DECISIONS.md`.
4. After implementation, mark it `IMPLEMENTED` and update `CURRENT_STATE.md` if capabilities changed.

For templates and document semantics, read `references/document-model.md`.

## Keep memory layers clean

- `CURRENT_STATE` is not a changelog. Remove resolved issues from it.
- `CURRENT_HANDOFF` is not permanent history. Rewrite it each relay.
- `CHANGE_PROPOSALS` is not a brainstorming dump. Record only evidence-backed or clearly useful future changes.
- `ROADMAP` is not a suggestion list. It contains approved direction.
- `DECISIONS` records why durable choices exist.
- `OPERATIONS` describes how a deployed service is observed/operated, not its secrets.
- `DEPLOYMENT` describes safe deployment/rollback and source-of-truth rules, not an implicit authorization to deploy.
- Git/history docs preserve the past.

## Bootstrap script

Run:

```bash
python scripts/bootstrap_project.py /path/to/project --profile auto
```

Useful options:

```bash
python scripts/bootstrap_project.py /path/to/project --profile server --dry-run
python scripts/bootstrap_project.py /path/to/project --profile client-server
```

The script creates missing workflow files and directories but does not overwrite existing files by default. Use `--force` only when the user explicitly wants template replacement.

After running it, inspect and replace placeholders with facts from the project. The script provides structure; it does not infer project truth.

## Quality checks

Before completing initialization or handoff:

- Confirm active docs do not contain stale phase constraints that conflict with current goals.
- Confirm proposals are not presented as approved requirements.
- Confirm `CURRENT_STATE` reflects code/tests/runtime evidence, not only prose.
- For deployed projects, confirm deployed revision/state is recorded or explicitly `UNKNOWN`.
- Confirm application/deployment/infrastructure/secrets boundaries are explicit.
- Confirm client/server protocol changes account for compatibility and deployment order.
- Confirm no secrets were copied into project-memory docs or commits.
- In Git repos, confirm completed work is committed unless a documented exception applies.
- Confirm a normal handoff ends with a clean working tree; if dirty, ensure the handoff records why and exactly what remains uncommitted.
- Confirm push/deploy status is explicit and is not inferred from local commits.
- Confirm the next agent can understand current state and next task without access to prior chats.
