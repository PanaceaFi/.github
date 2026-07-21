# PanaceaFi GitHub Governance Baseline (v0.1, 2026-07-20)

> Owner: Data & AI Ops (Ben Bykowski). Status: DRAFT pending ratification.
> This document is the org's declared GitHub posture. It is enforced by
> audit, not by hand-memory: `github-posture-audit` (weekly, see § Drift
> audit) diffs live settings against this baseline and reports divergence.
> Applying a change is always an explicit, human-gated act.
>
> Why now: Data & AI Ops is effectively the org's only active team. The
> defaults hardened here are what future teams (including FiSense, on
> their eventual migration from Azure DevOps) inherit on day one.
> Reference posture: `semantic-data-mcp`, hardened through real incidents;
> each control below was validated there first.

## 1. Org-wide settings

| Setting | Baseline | Current (2026-07-20 audit) |
|---|---|---|
| Two-factor authentication | Required | Compliant |
| Secret scanning + push protection | Enabled on every non-archived repo | Compliant (the one exception was archived 2026-07-20) |
| New-repo security defaults (secret scanning, push protection, Dependabot alerts) | Enabled org-wide | NOT SET - ring-3 apply |
| Member repo creation | Restrict (owners/admins create; requests via Data & AI Ops) | Open - ring-3 decision |
| Actions allowed | Allowlist: GitHub-authored + verified creators + pinned third-party as needed | All allowed - ring-3 apply |
| Dependabot org-level "Enable all" security updates | NEVER click (re-arms main-targeted robot PRs org-wide) | Standing rule, documented |

## 2. Repo classes and required posture

Every repo is assigned a class; the weekly audit walks the table.

### Class R - release/serving repos (deploy to production)

`semantic-data-mcp` (reference), `panacea-dbt`,
`pfh-data-ops-infra-terraform` (Terraform variant, below).

- Branch rulesets on `dev`, `qa`, `main`: PR-only (no direct push), no
  deletion, no force push, required status checks (the repo's Test/CI
  suite).
- `prod` environment: required reviewers = the two-team pair
  (**IT Security and Compliance** + **Data & Analytics Engineering**),
  `prevent_self_review = true`. No solo-user reviewers, ever (the
  2026-07-17 incident class). Reviewer sets must be IDENTICAL across
  all repos in the same release train (approver parity - a manifest row
  at CR time and an audit assertion always).
- Deploy policy: label-gated deploy-on-merge for non-prod;
  `<env>-stable` rollback pins recorded before any prod act;
  digest-equality promotion gate (prod deploys only the
  staging-validated digest); `change_request` input recorded on prod
  dispatches.
- Dependabot: alerts ON, robot security PRs OFF (triage runbook:
  semantic-data-mcp `docs/runbooks/security-alert-triage.md`); version
  updates via per-branch config triples (`dev`/`qa`/`main`), grouped.
- CodeQL enabled (default setup or workflow).

**Terraform variant** (`pfh-data-ops-infra-terraform`, Ben's direction
2026-07-20): infrastructure code gates on the PLAN, not a test suite.

- Required PR check: `terraform plan` runs on every PR with the plan
  output posted to the PR (the plan IS the review object; plan-on-PR
  readability work already exists in that repo's history).
- Production applies move behind a `prod` environment gate with the same
  two-team pair + `prevent_self_review = true`, replacing the current
  single-user gate (`terraform-approval-admin` = one human). Same shape
  as the MCP and dbt prod gates.
- Note the repo is owned by FiSense DevOps (Akshay Rathi); this posture
  is applied WITH him, ring 2, not around him. Context that motivates
  it: the 2026-06-17 incident where a subscription-scope apply deleted
  Snowflake PrivateLink endpoints.

### Class A - active development repos (internal apps, infra, data)

`panacea-illuminate-lab`, `panacea-ai-observability`,
`panacea-snowflake-apps` (partially compliant already),
`pan-snow-infra`, `panacea-data-ai-infra`, `panacea-data-pipelines`,
`panacea-data-project`, `PanaceaEmpower`, `panacea-financial-access`,
`prospectus_knowledge_management`, `snowflake-semantic-mcp`,
`snowflake-terraform`, `dc-product-agent-v3` (flagged: experiment,
archive candidate - confirm with owner).

- `main` protected by ruleset: PR-only, 1 approving review OR the
  agent-gate check (below) where agent-authored PRs are the norm.
- Secret scanning + push protection ON; Dependabot alerts ON, robot
  PRs OFF; CodeQL default setup.
- Repos that gain a deploy surface graduate to Class R posture for the
  deploying environments.

### Class T - templates and meta

`base-agentic`, `agent-workspace-template`,
`it-admin-agent-workspace-template`, `.github` (this repo).

- `main` PR-only. Template content changes are reviewable history;
  templates propagate posture to every repo scaffolded from them, so
  they carry the baseline's documentation stanza.

**Mirror-repo variant** (added 2026-07-21, learned on
`agent-workspace-template`): a repo that is a READ-ONLY MIRROR of a
source-of-truth repo elsewhere keeps the Class T ruleset but adds a
Repository-admin bypass actor (`bypass_mode: always`) so the sync
process can push directly; PRs are NOT opened on the mirror (mirror-side
merge commits diverge its history from the source - the 2026-07-21
reconciliation is the case study). Divergence reconciliation: merge the
mirror history into the source (pure history join), then fast-forward -
never force-push. Sync procedure of record: the template repo's
`.pi/prompts/sync-mirror.md`.

### Archived (read-only; no posture requirements)

`pan-snowflake-mcp-app` (legacy MCP server; was the org's only
push-protection-off repo and only main-targeted Dependabot config),
`pan-anakit` (experiment; archived 2026-07-20). Archiving is the
preferred end-state for dead repos: it freezes the risk surface without
destroying history and reverses in one click.

## 3. Agent-authored PR gating (org standard)

Agents operate through their operators' human GitHub accounts, so
gating is SIGNAL-based, not identity-based: the `agent-gate` required
check detects the `Co-Authored-By` trailer and applies the stricter
path to agent-authored PRs while humans auto-pass
(`panacea-snowflake-apps` is the working precedent: qa gated, humans
unaffected). Class A repos adopting agent workflows add this check
rather than raising human review counts.

## 4. Environment-gate standard

- Production-shaped environments (`prod`): two-team reviewer pair +
  `prevent_self_review = true`. Never a single user.
- Non-prod environments may be ungated.
- No stale environments: an environment that no workflow references is
  removed (current cleanup item: `semantic-data-mcp` carries a legacy
  `production` environment beside the real `prod`; the audit flags any
  recurrence).
- Reviewer teams are org Teams, not individuals, so membership changes
  do not silently break gates.

## 5. Drift audit

`github-posture-audit` (today: workspace `scripts/github-posture-audit.sh`;
P3 moves it here as a weekly scheduled workflow) walks: org settings,
per-repo branch rules (classic AND rulesets - the classic API cannot
see rulesets), environments + reviewer sets + `prevent_self_review`,
secret scanning + push protection, Dependabot config placement, CodeQL.
Output diffs against this document's tables; divergence opens a report
(issue) - it never auto-applies. Known probe limits: some enterprise
and UI-only surfaces need manual check rows.

## 6. Change process and rollout

This document changes by PR with Ben's approval. Posture changes roll
out in rings, each Ben-gated: ring 1 = validate on `semantic-data-mcp`;
ring 2 = org sweep with before/after audit evidence (repo-specific
applies dispatched to the owning lane/owner - the Terraform repo goes
through Akshay); ring 3 = org/enterprise defaults (§1 rows marked
ring-3). Evidence for every apply: the audit rows before and after.
