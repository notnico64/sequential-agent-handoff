# Server and Deployed Project Guidance

## Contents

1. Identify the project shape
2. Establish the source of truth
3. Separate application from infrastructure
4. Track deployed state
5. Deployment workflow
6. Client/server compatibility
7. Secret handling

## 1. Identify the project shape

Treat a project as `server` when application code is deployed to a persistent runtime/service target. Treat it as `client-server` when two or more independently deployed components communicate through a shared API/protocol.

Common signals include service units, Docker/Compose/Kubernetes manifests, deploy scripts, remote runtime paths, backend entrypoints, API schemas, or separate client/server directories. Signals are evidence, not proof; verify with the user/project.

## 2. Establish the source of truth

Prefer a version-controlled development repository as the long-term source of truth, but do not assume this is already true for legacy systems.

When a live server may contain the newest code:

1. Inventory application files and runtime config locations read-only.
2. Exclude secrets, private keys, tokens, sessions, generated state, databases, logs, caches, and host-specific sensitive material.
3. Compare local and runtime application source by diff/hash.
4. Import only appropriate non-secret source/config templates.
5. Establish a baseline commit.
6. Record the deployed revision or mark it `UNKNOWN` until verified.
7. From then on, prefer repo -> test -> review -> deploy rather than editing production in place.

## 3. Separate application from infrastructure

Use four boundaries:

- **Application**: product-owned source/tests/assets/config templates.
- **Deployment**: packaging, service config, release scripts, runtime paths, restart/health/rollback.
- **Infrastructure**: host networking, firewall, routing, NAT, DNS/DHCP, VPN/proxy, cloud networking, host hardening.
- **Secrets/runtime state**: credentials, private keys, tokens, mutable DB/state, sessions.

A task to add a backend feature normally authorizes only application changes unless the user says otherwise.

Document project-specific protected infrastructure in `AGENTS.md`.

## 4. Track deployed state

Record enough to answer “what is actually running?” without exposing secrets:

- environment/target name;
- runtime/service identifier;
- application runtime path;
- deployed Git commit/tag/build ID when known;
- last deployment/health verification;
- references to secret/config mechanisms by path/name only.

Never silently update the documented deployed revision before deployment succeeds and health is verified.

## 5. Deployment workflow

A safe default is:

1. Modify application in the repo.
2. Run local/unit/protocol tests.
3. Review the diff and create a logical local commit for the deployable change.
4. Ensure the deployment source is a clean, committed revision unless an explicit emergency exception was approved.
5. Produce a deployment plan/dry run.
6. Check whether deployment/service/infrastructure approval is required.
7. Back up or retain a rollback artifact when the project requires it.
8. Deploy only approved files/config.
9. Restart/reload only the intended service.
10. Run health/integration checks.
11. Roll back on clear startup/health failure when an approved rollback path exists.
12. Update `CURRENT_STATE.md`/handoff with the verified deployed revision.

Do not interpret documentation of these steps as authorization to mutate production. A local commit does not authorize `git push`, remote repository mutation, or deployment. Treat those as separate actions.

Avoid production deployments from a dirty working tree. If a user explicitly authorizes an emergency dirty-tree deployment, record the exact uncommitted diff or built-artifact hash, the reason for the exception, and the runtime state after verification.

## 6. Client/server compatibility

Once clients may remain on older versions, avoid accidental lockstep upgrades.

For protocol changes:

- prefer additive fields/messages;
- specify unknown-message/unknown-field behavior;
- document minimum compatible versions when necessary;
- decide server-first vs client-first deployment order;
- introduce capability/version negotiation only when it solves a real compatibility need;
- write contract tests when practical.

Track a feature as one end-to-end unit even when implementation spans client, protocol, server, and deployment.

## 7. Secret handling

Project memory may record where secrets live or how they are provisioned, but never secret values.

Do not commit or hand off:

- passwords or password verifiers when sensitive;
- session values;
- private keys;
- API tokens;
- SSH private keys;
- VPN credentials/state;
- production `.env` containing secrets;
- runtime databases solely to reproduce production state.

Prefer example config files, secret names, environment-variable names, secret-store references, and paths with values omitted.
