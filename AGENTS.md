# AGENTS.md

## Working from a parent workspace

This fork remains an independent repository and a browser-facing application. When checked out
under an integration workspace, read the parent's `../../AGENTS.md` and locate the matching
interface by this repository's directory name. Use the parent only to review its workspace rules,
UI integration and paired contract. In a standalone checkout the public documents below are the
starting point. Keep all private downstream names, links and integration instructions outside
this public repository. Commit upstream-facing changes separately from downstream coordination.

Check `git status -sb` in both checkouts. Use a disposable working copy and review inherited
task definitions. This repository has no local mise tasks. Never start the parent setup from here.
Respect the owner's hook policy and preserve unrelated hooks.

## Test and document the fork

Keep custom service work in `backend/open_webui/gateway_bridge/`. Follow the portal and notes-tree
routes under `src/routes/(app)/` to their component owners. Check the real diff against the upstream
integration checklist. In a prepared environment run `ruff check backend/open_webui/gateway_bridge/`,
`npm run check` and the affected browser cases. A full `npm run build` can fetch browser dependencies.
Use synthetic accounts and a disposable database for a real two-user access and update conflict check.
Never use a real user's session or data. Record scope, actual results and cleanup in
[the fork work plan](docs/fork/WORKPLAN.md). Update both interface documents when the contract changes.
Keep downstream evidence private.

This repository is a public, upstream-rebaseable fork of Open WebUI used as a browser-facing chat, RAG, and workspace companion. All custom integration logic is isolated from upstream modules so upstream releases remain easy to merge.

Read in order for fork changes:
- [docs/fork/ARCHITECTURE.md](docs/fork/ARCHITECTURE.md) -- fork isolation, authoritative owners, and `GB-IF-*` interface inventory.
- [docs/fork/WORKPLAN.md](docs/fork/WORKPLAN.md) -- fork deliverables, dependencies, and open backlog (`GB-TODO-*`).
- [docs/UPSTREAM_INTEGRATION.md](docs/UPSTREAM_INTEGRATION.md) -- module inventory and upstream hook checklist.
- [.agents/skills/open-webui-development/SKILL.md](.agents/skills/open-webui-development/SKILL.md) -- developer skill (public-repository hygiene, Ruff/Pydantic rules, proof and rebase routine).

## Access path and public-repository rules

- Open WebUI is a browser-facing service: browsers reach it through the deployment's HTTPS reverse-proxy ingress, and the backend reaches configured OpenAI-compatible gateways and MCP servers using the signed-in user's own OAuth token (`system_oauth`). It is not a host-side agent or a conduit for host processes.
- Because this fork repository is public, never commit secrets, private hostnames, deployment infrastructure details, policy manifests, or internal downstream project/component/audit identifiers anywhere in code, UI, docs, or skills.
