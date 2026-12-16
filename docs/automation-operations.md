# Automation And Agent Operations

This guide owns repository automation, agent, connector, and external-write
boundaries. Executable workflows, scripts, and live provider settings remain
the source of truth.

## Operating Principles

- Use local files and deterministic scripts for repository work.
- Use connectors or CLIs for live pull requests, checks, issues, and provider
  state that the checkout cannot answer.
- External writes require explicit user intent. Reads and requested publication
  steps do not authorize unrelated comments, labels, reruns, settings changes,
  or issue mutations.
- Never send personal financial values, database rows, ignored JSON, exports,
  traces, screenshots, credentials, or raw secret-bearing logs to a connector.
- Hosted AI and maintenance packets provide context; they never replace tests,
  security gates, or human judgment.

## GitHub Workflow

Implementation requests normally include publication and cleanup, following
the standing completion instructions in `AGENTS.md`. Read-only reviews,
planning, and explicit local-only or draft-only requests keep their scope.

1. Inspect the branch, status, diff, and intended base.
2. Stage only the intended files and run relevant local verification.
3. Commit on a topic branch and push with tracking.
4. Use `.github/PULL_REQUEST_TEMPLATE.md` and open a ready pull request unless
   the user requested a draft.
5. Inspect hosted checks and diagnose failures from their actual logs.
6. Merge after required checks pass; never bypass repository protection.
7. Verify the merged commit and applicable deployments. Synchronize local main
   and remove the completed task's local and remote branches. Confirm its
   merged PR and reviewed head after a squash merge; preserve active work and
   unexplained unique commits.

Publication defaults do not authorize unrelated profile updates, social posts,
Drive edits, messages, or financial-data operations. Follow the selected task's
scope and report the exact step when completion is blocked.

Prefer the GitHub connector for structured reads and supported pull-request
operations. Use authenticated `gh` when the connector lacks repository
permission or when Actions logs, merge operations, or branch cleanup require
CLI coverage. Do not use GitHub APIs to edit files that are available locally.

Issue forms under `.github/ISSUE_TEMPLATE/` define intake fields. Before
implementation, confirm the objective, acceptance criteria, affected surface,
verification, dependencies, owner, and data-safety state. An issue defines scope; it does not grant
permission for deployment, data mutation, or unrelated repository writes.

Use Bug report for a reproducible defect, Feature request for a proposed
capability, and Engineering task for understood implementation, maintenance,
or investigation. For an investigation, define the question, time limit and
expected evidence instead of promising a code change. PostgreSQL is runtime
storage; JSON backup/export is a separate affected area.

Ready means objective, scope/non-goals, observable acceptance, verification,
dependencies and owner are identified. Keep one primary item active. A merged
PR remains in Review / Verification until main and applicable deployment/live
checks pass and task-branch cleanup is complete; then close the issue and mark
Done. Draft-only and read-only work keep their selected scope.

For example, a synthetic maintenance task can name “remove an obsolete command
from an issue-form placeholder” as its objective, limit scope to that form,
require that the replacement matches the current setup guide, and verify YAML
parsing, spelling and the rendered form. Record “no dependencies” explicitly;
exclude application/data changes. Do not invent runtime test results for an
intake-only change.

## Hosted Automation

The repository currently uses:

- `ci.yml` for application checks, PostgreSQL integration, browser smoke,
  and container smoke on main.
- `browser.yml` for browser verification using the backend JAR from the build.
- `codeql.yml` and `dependency-review.yml` for source and dependency security.
- `dependabot-auto-merge.yml` for eligible patch updates after required checks.
- `weekly-maintenance.yml` for the full browser suite and dependency security scan.

Third-party and GitHub-owned actions are pinned to immutable full commit SHAs,
with release comments retained for Dependabot maintenance. Pull-request
workflows use concurrency groups to cancel superseded runs without canceling
protected `main` verification.

Review generated advisory packets against code, tests, ADRs, and data-safety rules.

## Connector Boundaries

### PostgreSQL

Use `financial_app_reader` or another dedicated read-only role for external
inspection. Confirm `transaction_read_only` is enabled and limit investigation
to metadata, counts, catalog queries, and minimal synthetic reproductions.
Never connect an external tool with the application-owner credential.

Run `scripts/setup-postgres-readonly-role.ps1` only for an explicitly requested
setup task. Ordinary diagnosis must not grant privileges or mutate data.

### Browser And Playwright

Use the browser for visible interaction or manual checks and Playwright scripts
for repeatable workflow, accessibility, and responsive evidence. Browser tests
must use synthetic accounts and isolated PostgreSQL schemas. Keep generated
reports, traces, and screenshots in ignored paths unless an explicit synthetic
portfolio capture is requested.

### Snyk And Security Providers

Keep tokens user-scoped or CI-scoped and never commit them. The pinned Snyk CLI
version is stored in `.snyk-cli-version`. A missing token, skipped job, or npm
audit result is not equivalent to an authenticated Snyk pass. CodeQL,
Dependency Review, GitGuardian, and Snyk provide different evidence and should
be reported separately.

## Project Skills And Reviewers

Repository skills are reserved for workflows that need project-specific
commands or domain knowledge:

- bootstrap local development;
- run the complete verification gate;
- inspect PostgreSQL read-only;
- triage hosted CI failures;
- audit documentation against executable sources;
- perform a cross-layer findings-first review.

Four optional reviewers cover frontend/UX, backend/data, security/CI, and
documentation/architecture. Use only those relevant to a change. The parent
agent consolidates findings and owns the final severity and release judgment.

## Weekly Verification

The Monday workflow runs the full Playwright suite, including accessibility
and responsive checks, and scans all dependency projects with the pinned
Snyk CLI. It packages the backend once and shares the JAR with the browser job.
The schedule uses America/Los_Angeles. Manual dispatch is also available.
A missing Snyk token or an unavailable scanner fails the security job.

Documentation drift and maintenance packets can still be generated locally
with the scripts in `scripts/` when needed.

Dependabot auto-queueing is narrower than update discovery: only allowlisted
npm development-tool patch updates with matching manifest/lockfile scope and
unchanged other manifest fields qualify. Mixed minor/patch groups remain manual
because metadata reports their highest change. Runtime/framework/security,
Maven and Actions updates remain manual. The privileged workflow loads only
its trusted base revision's eligibility helper, never PR code; provider gaps
fail closed and the queue request matches the event head. Existing required
checks still govern the merge. Run the helper's synthetic negative cases with
`node --test .github/scripts/dependabot-eligibility.test.mjs`; fixtures are not
evidence of a real eligible update being merged.

## Configuration Audit

Useful read-only checks include:

```powershell
gh auth status
gh repo view --json nameWithOwner,defaultBranchRef,url
gh api repos/{owner}/{repository}/rulesets
gh workflow list
.\scripts\generate-engineering-status.ps1
.\scripts\check-documentation-drift.ps1
```

Live GitHub settings and installed-app permissions can change independently of
the repository. Treat this guide as policy and routing, not a cached statement
that a provider permission is currently enabled.
