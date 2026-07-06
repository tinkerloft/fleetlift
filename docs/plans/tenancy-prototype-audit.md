# Fleetlift Prototype Audit — Team Tenancy & Secrets Segregation

> Continuation of the July 2026 design discussion *"Hosted Coding Agent Platform — Team
> Tenancy & Secrets Segregation."* This document closes **Section 6, Open item #1**:
> reviewing the prior internal prototype `tinkerloft/fleetlift` and mapping its reality
> against the convergent industry model and the two-tier brokered-credentials proposal.

## Context

The design discussion surveyed five hosted coding-agent platforms (Devin, GitHub Copilot,
Cursor, OpenAI Codex, OpenHands) and found they independently converged on a **three-layer
model** — *tenant → environment → run* — with two universal decisions: secrets attach to
**environments** (team × repo scope), not to agents or globally; and the agent is an
**untrusted actor** with no implicit inheritance of org-wide credentials. The proposal was a
**two-tier brokered-credentials** architecture (Tier 0 platform-brokered / zero-config; Tier 1
team opt-in) layered on an existing **secrets-aware proxy**, and it has since been decided
that *the control plane will act as a credentials-broker proxy so agent sandboxes never see
real secrets*.

Before designing that broker, we need to know what the fleetlift prototype actually built,
so we reuse what works and don't relitigate what was already tried. **This document is the
audit; it produces no code changes.** Its output feeds Open items #2 (k8s broker shape) and
#3 (on-behalf-of MCP identity), which are explicitly out of scope here.

The findings below were verified directly against the source (file:line references
throughout), not inferred from docs.

---

## The five questions (Open item #1), answered

### Q1. What did a tenant object contain?

The tenant unit is a **`Team`**, and it is deliberately minimal — `internal/model/team.go:5-16`:

```go
type Team struct {
    ID        string    // UUID
    Name      string
    Slug      string    // UNIQUE
    CreatedAt time.Time
}
type TeamMember struct { TeamID, UserID, Role string } // role: "member" | "admin"
```

There is **no budget, no model policy, no secrets slot, and no environment reference** on the
team object. Everything tenant-related lives in *separate tables keyed by `team_id`*
(`credentials`, `runs`, `workflow_templates`, `knowledge_items`, `api_keys`, `inbox_items`).
Membership is in `team_members` with a `member`/`admin` role (`internal/db/schema.sql:5-31`).
Later migrations add a "personal space" / personal-team notion
(`014_personal_space_and_run_model.up.sql`, `018_user_repos_drop_team.up.sql`).

**Verdict vs. the convergent model:** the team is *identity + a policy scope only* — which is
actually the lightweight shape the proposal wants ("the team tenant reduces to metadata plus a
policy scope"). But it is missing the budget and model-policy fields the market treats as
first-class tenant attributes.

### Q2. Did secrets bind to teams or to environments?

**Teams. There is no environment abstraction at all.** Secrets live in a single `credentials`
table, AES-256-GCM encrypted at rest (`value_enc BYTEA`), scoped by `team_id`
(`internal/db/schema.sql:44-52`; crypto in `internal/crypto/aes.go`; key from
`CREDENTIAL_ENCRYPTION_KEY`, validated to exactly 32 bytes). A later migration
(`002_post_initial.up.sql`) relaxed `team_id NOT NULL` to allow `team_id IS NULL` = *system*
credentials, with two partial unique indexes (team-scoped vs. system-scoped).

The three things the market binds into a single **environment** object (repo(s) + secrets +
network policy + MCP config) are, in fleetlift, **three disconnected mechanisms**:

| Environment facet | Fleetlift reality | Where |
|---|---|---|
| Secrets | Team-global `credentials` rows | `credentials` table; `internal/activity/credential.go` |
| Network policy | **Per-step, ephemeral** egress rules declared in workflow YAML | `internal/model/workflow.go:85`; `internal/activity/provision.go:115-124` |
| Repos | Saved per-team/user, not bound to secrets or network | `saved_repos.go`, `user_repos` |
| MCP config | Platform sidecar, run-scoped (see Q4) | `cmd/mcp-sidecar/`, `internal/auth/mcp.go` |

There is **no durable, reusable object** that binds a repo set to a secret set to a network
policy. This is the single biggest structural gap versus the convergent model.

### Q3. How were runs launched and attributed?

Runs are created at `internal/server/handlers/runs.go:50` (`RunsHandler.Create`):

- **User identity** comes from JWT claims minted by **GitHub OAuth login**
  (`internal/auth/github.go`, scope `user:email`) → `claims.UserID`.
- **Team scope** is resolved by `teamIDFromRequest` (`internal/server/handlers/helpers.go:48-68`):
  reads `X-Team-ID` header (or `?team_id=`), then **validates it against `claims.TeamRoles`**
  — a token scoped to team-A requesting team-B gets `403` (enforced by
  `internal/server/handlers/isolation_test.go`).
- The run row records `{team_id, workflow_id, workflow_title, triggered_by=UserID, ...}` and
  starts a Temporal `DAGWorkflow` carrying the same attribution
  (`runs.go:109-133`; `internal/model/run.go:16-31`).

**Attribution recorded = `{user, team, workflow}`.** Notably, **repo is NOT a run-level
attribute** — repos are resolved per *step* (`ResolvedOpts.Repos`), so the market's canonical
`{user, team, repo, workflow}` attribution tuple is missing its repo dimension at the run level.

**Cost** is accounting-only: per-step `cost_usd` is parsed from the Claude CLI result event
(`internal/activity/execute.go:552`) and summed into `runs.total_cost_usd` at terminal
transition (`internal/activity/status.go:78-83`; migration `003_cost_tracking.up.sql`). There
is **no budget enforcement / pre-run quota gate** — budgets are aspirational (`docs/plans/ROADMAP.md`).

### Q4. Did the proxy do destination binding?

**There is no secrets-aware proxy in fleetlift, so there is no destination binding.** This is
the most important correction to any assumption carried over from the design doc: the doc's
premise ("a secrets-aware proxy already exists: agents never see real secret values") describes
the *target platform*, **not fleetlift**. Fleetlift hands the agent the **real secrets as raw
environment variables**:

- `ProvisionSandbox` batch-fetches team credentials and injects them verbatim as
  `env[NAME]=value` (`internal/activity/provision.go:39-57`).
- Claude auth (`CLAUDE_CODE_OAUTH_TOKEN` / `ANTHROPIC_API_KEY`) is injected raw via
  `resolveClaudeAuth` (`provision.go:69`, `:351-363`).
- `GITHUB_TOKEN` is injected raw, then wired into a git credential helper that echoes
  `password=$GITHUB_TOKEN` (`provision.go:156-164`).

The agent process can read all of these from its own environment. The **only** containment is
**network egress policy** (per-step deny-by-default allowlist sent to the OpenSandbox `egress`
sidecar, `provision.go:115-124`) — which restricts *which hosts the sandbox reaches* but does
not gate a secret on its destination. A prompt-injected run cannot be stopped from exfiltrating
`$GITHUB_TOKEN` to any host the egress policy happens to allow.

**GitHub auth is a static team PAT, not a GitHub App** — no installation-token minting, no
short-lived per-run tokens (`internal/activity/github.go:50`; `provision.go:158,323`). This is
the exact opposite of the proposal's Tier 0 (a GitHub App minting ~1h repo-scoped tokens per run).

**The one exception — and the reusable seed for the broker.** The **MCP sidecar** path *is*
brokered and is a near-perfect template for the target architecture
(`internal/auth/mcp.go`, `provision.go:178-301`):

- The control plane mints a **run-scoped capability JWT** `{team_id, run_id}`, audience `mcp`,
  24h expiry (`IssueMCPToken`, `mcp.go:26-38`) — the sandbox gets a *token*, not a standing
  secret.
- Backend middleware validates the signature **and checks the run is not terminal**, so the
  token's authority **auto-expires with the run** (`MCPAuth`, `mcp.go:63-99`).
- Every backend handler **re-scopes its queries** by `claims.TeamID` / `claims.RunID`
  (`internal/server/handlers/mcp.go:33-40`).
- The token is passed via env only (kept out of `/proc/cmdline`), and the sidecar dials back
  to the control-plane API rather than holding third-party creds.

This is exactly the "control plane mints a run identity and attaches it to every proxied
request" shape from Section 5 of the design doc — but today it covers only *first-party
platform tools*, not GitHub / Anthropic egress.

### Q5. Where did per-team admin burden bite?

**Fleetlift is per-team self-service secrets — the opposite of the "it just works" default the
proposal wants.** Every team must set its own `GITHUB_TOKEN`, Claude auth, and any workflow
secrets via the team credentials API, because the runtime read path is *strictly* team-scoped
with **no system fallback**: `DBCredentialStore.Get/GetBatch` query `WHERE team_id = $1` only
(`internal/activity/credential.go:38-72`), and `resolveClaudeAuth` is likewise per-team.

A system/global credential tier technically exists (`system_credentials.go`, gated on
`PlatformAdmin`, writing `team_id IS NULL` rows) — **but it is dormant for secrets**: because
the runtime never queries `team_id IS NULL`, system credentials are never injected into a
team's runs. The `team_id IS NULL OR team_id = $1` fallback pattern *is* used, but only for
**agent profiles and marketplace config** (`internal/activity/profiles_db.go:19-40`,
`preflight.go:28-31`) — not secrets. So the platform already knows how to express
"central default, team override"; it just never applied it to the credential path.

At 30 teams, this model means **30 copies of the same GitHub and Anthropic setup**, each
rotated independently — precisely the Mercari-scale pain the design doc cites ("per-org
credential configuration and manual rotation across 10+ orgs did not scale").

---

## Mapping fleetlift onto the convergent three-layer model

| Layer | Convergent model | Fleetlift today | Gap |
|---|---|---|---|
| **Tenant** | Identity, membership, **budget, model policy**, admin surface | `Team` = id/name/slug + `team_members` roles; JWT `TeamRoles`; cost is *recorded* not *enforced* | No budget/model-policy fields; no budget gate |
| **Environment** | Durable binding of repo(s) + secrets + network + MCP config; **secrets live here** | **Does not exist.** Secrets are team-global; network is per-step; repos are separate | Entire layer missing — the core structural gap |
| **Run** | Attributed `{user, team, repo, workflow}`; per-run scoped credential injection | Attributed `{user, team, workflow}`; **raw** secret injection | Repo not a run attribute; injection is raw, not scoped/brokered |

**Two universal decisions — scorecard:**

- *Secrets attach to environments, untrusted by default* → **fleetlift fails this.** Secrets
  attach to teams and are handed to the agent raw. Egress policy is the only guardrail.
- *Personas/skills stay shared in git* → **fleetlift matches this.** Personas live in shared
  git and agent profiles already support a central-default/team-override pattern; tenancy need
  not touch this layer. ✅

**What's directly reusable for the broker (don't rebuild):**

1. **The MCP capability-token pattern** (`internal/auth/mcp.go`) — run-scoped, signature-
   validated, terminal-state-revoked, query-re-scoping. This is the architectural template for
   brokering GitHub/Anthropic/Tier-1 creds; the broker generalizes it from first-party tools to
   all credentialed egress.
2. **The `team_id IS NULL OR team_id = $1` override pattern** (`profiles_db.go`) — already the
   right shape for Tier 0 (platform default) + Tier 1 (team override); apply it to credentials.
3. **JWT-claim team validation** (`helpers.go:48-68`) — the isolation boundary the run-identity
   minting will attach to.
4. **The `sandbox.Client` egress `NetworkPolicy` plumbing** (`provision.go:115-124`,
   `internal/sandbox/opensandbox/client.go:111-125`) — the enforcement point a destination-
   binding proxy would sit alongside.

**What must change to reach the decided broker-proxy end state** (design work for Open items
#2/#3, noted here only to close the loop — *not* part of this audit):

- Introduce an **Environment** object (repo set + secret refs + network policy) as the secret-
  binding layer.
- Replace raw env injection with **brokered, per-run credential access** — generalize the MCP
  token into a run identity attached to every proxied credentialed request; add **destination
  binding** and **verb/scope constraints** (the two hardening checks from Section 5).
- Move GitHub from a static PAT to a **GitHub App** minting short-lived repo-scoped tokens
  (Tier 0), so no team configures GitHub auth.
- Add **`repo`** to run attribution and turn recorded cost into an **enforceable budget**.

---

## How the findings were verified (evidence, not inference)

- Team/credential model read directly: `internal/model/team.go`, `internal/db/schema.sql`,
  `internal/db/migrations/002_post_initial.up.sql`, `internal/activity/credential.go`.
- Raw-secret injection confirmed in `internal/activity/provision.go:39-176` (batch fetch →
  `env[k]=v`; git cred helper echoing `$GITHUB_TOKEN`).
- No-proxy claim confirmed by absence: searches for `placeholder`/`substitut`/`redact` in
  `internal/` return only unrelated prompt-schema examples; the only "proxy" is the MCP sidecar.
- MCP broker template read in full: `internal/auth/mcp.go` (mint/validate/revoke) and
  `internal/server/handlers/mcp.go` (query re-scoping).
- Run attribution traced through `internal/server/handlers/runs.go:50-133` →
  `internal/workflow/dag.go` / `step.go`; cost roll-up in `internal/activity/status.go:78-83`.

Individual claims can be re-confirmed with `git grep` on the cited symbols, e.g.
`git grep -n "team_id = \$1" internal/activity/credential.go`.
