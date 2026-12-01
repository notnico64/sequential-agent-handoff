# Document Model

## Contents

1. File roles
2. Proposal template
3. Decision template
4. Handoff template
5. Server/deployment fields
6. Historical-document marker

## 1. File roles

### AGENTS.md
Defines agent operating rules, document precedence, start/finish procedure, Git checkpoint policy, protected areas, deployment/change gates, and project-specific approval boundaries. Keep it stable and concise.

### docs/CURRENT_STATE.md
Current facts only: phase, working capabilities, active priorities, unresolved issues, environment/infrastructure facts, and deployed revision/state when relevant. Do not retain resolved investigations here.

### handoff/CURRENT_HANDOFF.md
Latest relay note only. Rewrite each time. Include the just-completed task, changes, tests, unresolved items, recommended next task, proposal IDs, Git state, and deployment state when relevant.

### docs/CHANGE_PROPOSALS.md
Potential future changes discovered during work. These are suggestions, not approved requirements.

### docs/ROADMAP.md
Approved future direction. A proposal should enter the roadmap only after user/current-task approval.

### docs/DECISIONS.md
Durable decisions and rationale. Use stable IDs such as `D-001`.

### docs/OPERATIONS.md
For deployed projects: runtime/service identity, observability, health checks, logs, backups, recovery, and operational boundaries. Do not store credentials or private keys.

### docs/DEPLOYMENT.md
For deployed projects: source-of-truth rules, target environments, deployment procedure, change gates, verification, and rollback. A documented procedure is not permission to execute deployment.

### docs/PROTOCOL.md
For multi-component systems: shared messages/API/contracts, compatibility expectations, and versioning behavior. Keep it aligned with real code/tests.

## 2. Proposal template

```markdown
## P-XXX — Short title

Status: PROPOSED
Created: YYYY-MM-DD
Updated: YYYY-MM-DD
Source: task/commit/agent if known
Category: PRODUCT | UI_UX | FEATURE | BUG | RELIABILITY | PERFORMANCE | SECURITY | ARCHITECTURE | PROTOCOL | DEPLOYMENT | OPERATIONS | INFRASTRUCTURE | TECH_DEBT | TESTING | OTHER
Affected components: [component names]
Compatibility impact: NONE | BACKWARD_COMPATIBLE | BREAKING | UNKNOWN
Runtime impact: NONE | APP_RESTART | SERVICE_CONFIG | HOST_CONFIG | NETWORK_INFRA | UNKNOWN
Deployment required: YES | NO | UNKNOWN

### Observation
What was actually observed?

### Why this matters
Why is this worth future attention?

### Suggested direction
A possible direction, not an approved implementation.

### Benefits
- ...

### Risks / trade-offs
- ...

### Dependencies
- ...

### Evidence
Files, tests, logs, runtime evidence, or docs that support the proposal.

### Recommended next step
Research, design options, ask user, prototype, or implement after approval.

### User decision required
YES | NO

### Follow-up history
- YYYY-MM-DD: ...
```

## 3. Decision template

```markdown
## D-XXX — Decision title

Status: ACTIVE | SUPERSEDED
Date: YYYY-MM-DD
Related proposal: P-XXX if applicable
Affected components: ...

### Context
What problem required a durable decision?

### Decision
What was chosen?

### Consequences
What does this enable or constrain?

### Compatibility / deployment implications
Only when relevant.

### Security / operational implications
Only when relevant.
```

## 4. Handoff template

```markdown
# Current Handoff

## Task just completed

## What changed

## Files changed

## Important implementation details

## Tests/build performed

## Current working state

## Known problems

## What was intentionally not changed

## Recommended next task

## Related change proposals

## Things the next agent must not assume

## Git checkpoint
- Base revision: <revision or N/A>
- Commits created:
  - <hash> <subject>
- Final HEAD: <revision or N/A>
- Working tree: CLEAN | DIRTY | N/A
- If DIRTY, reason: N/A or ...
- Uncommitted files if DIRTY: N/A or ...
- Remote push performed: YES | NO | N/A

## Deployment state
- Deployment performed: YES | NO
- Target/environment: N/A or ...
- Deployed revision: N/A | UNKNOWN | <revision>
- Runtime verification: N/A or ...
```

Normal Git handoffs should be `CLEAN`. A dirty handoff is an exception and must explain why the changes were intentionally not committed or why committing was unsafe. Do not infer push or deployment from the existence of a local commit.

## 5. Server/deployment fields

For a deployed project, `CURRENT_STATE.md` should include only verified facts such as:

```markdown
## Runtime / deployment state
- Source-of-truth repository: ...
- Production target: ...
- Runtime path: ...
- Service/process: ...
- Deployed revision: UNKNOWN | <git commit/tag/build id>
- Last verified health: ...
- Secrets/config locations: paths or mechanism only; never secret values

## Change boundaries
- Application layer: ...
- Deployment layer: ...
- Host/infrastructure layer: ...
- Secrets/runtime-state layer: ...
```

If the runtime contains code not yet represented in Git, state that explicitly. Do not claim a source-of-truth relationship until it has been reconciled.

## 6. Historical-document marker

Use at the top of stale but valuable investigation/specification material:

```markdown
> **STATUS: HISTORICAL REFERENCE**
> This document records an earlier project stage or investigation. It does not define the current project scope. Consult `AGENTS.md` and `docs/CURRENT_STATE.md` for current requirements.
```
