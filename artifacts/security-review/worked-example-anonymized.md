# Security review — ExampleApp, commit <candidate-sha> (WORKED EXAMPLE)

> **This is a worked example, not an assessment and not a decision.** It shows how
> [`templates/security-review.md`](../../templates/security-review.md) is filled from evidence that
> already exists. Nothing was re-run, no test was performed or authorized, and no person has chosen the
> disposition in section 9. It was filled on 2026-12-04 by reading existing records, and it is public:
> findings are referenced by identifier only and no weakness is described. Part B of
> [Standard 16](../../standards/16-security.md) is a draft; this example binds nothing.
>
> The adopter and revision are proposed in the pull request that introduced this file. Replace this
> banner and every `EXAMPLE` marker when a real review is made.

## 1. Release candidate

| Field | Value |
| --- | --- |
| Project / repository | ExampleApp (`example-org/example-app`) |
| Release label | EXAMPLE: `develop` at the merge of PR NNN (no release tag exists in evidence read) |
| Source revision (full commit SHA) | `<full-40-hex-candidate-sha>` (merged 2026-12-01) |
| Artifact identity | none: no built image or package digest was found in the evidence read; the Docker image is built on the host from this revision |
| Environment(s) the candidate will run in | self-hosted Docker with a scheduler sidecar and a host-run SQL Server (per the project's deployment document) |
| Differences between the reviewed environment and that environment | unverified: CI and the local gate ran on Linux runners and a throwaway SQL Server container, not the self-hosted host |
| Previous reviewed release | none recorded |
| Record author | EXAMPLE |
| Date opened / date last updated | 2026-12-04 |
| Accountable owner | the repository owner (single-user project) |
| Is the author, the change author and the approver the same person? | EXAMPLE: yes, as far as the project record shows (single-user project) — independent assessment cannot be claimed from within the project |

## 2. Risk triggers

| Trigger | Status | Basis (what was looked at) | Evidence link | Determined by / date |
| --- | --- | --- | --- | --- |
| T1 New internet exposure | `undetermined` → treated as fired | The candidate's diff changes no routing or network configuration, but the evidence read does not say whether the deployed instance is reachable from outside its network, so reachability is unknown, not absent. | `git show --stat <candidate-sha>` (13 files; none is routing, middleware or deployment configuration); deployment document | EXAMPLE: unassigned |
| T2 Material authentication or authorization change | `not-fired` | The 13 changed files are the a third-party financial-data provider provider mapping, the sync runner, one migration, tests, fixtures and documentation. None is the authentication middleware, the request-authorization helper or any session code. | `git show --stat <candidate-sha>` | EXAMPLE: unassigned |
| T3 New tenant boundary | `not-fired` | The project documents a single-user model with no user table; the candidate adds no user or tenant concept. | project authentication document | EXAMPLE: unassigned |
| T4 New handling of sensitive data | `undetermined` → treated as fired | The candidate adds a nullable column that stores broker-supplied security names (migration 021) and changes how provider identifiers map to symbols. Whether broker names fall in a sensitive class needs the project's data classification, and none was found. | migration `db/migrations/021_holdings_display_name.sql` in the candidate | EXAMPLE: unassigned |

**Independent assessment required for this candidate:** yes — T1 and T4 are undetermined and are treated as fired until a named person determines them.

## 3. Controls reviewed

Upstream control references used: none recorded. A real review would declare an ASVS 5.0.0 level here.

| Topic | Changed? (basis) | Verified by (class) | Control or requirement checked | Result | Evidence link |
| --- | --- | --- | --- | --- | --- |
| Least privilege | not by this diff (file list) | none | — | unverified | — |
| Authentication | no (T2 basis) | none | — | unverified | — |
| Authorization | no (T2 basis) | none | — | unverified | — |
| Agent identity | not examined | none | — | unverified | — |
| Secret handling | no new secret is read by the diff; not examined line by line | automated (section 4) | tracked files contain no private-key block, AWS key id or committed `.env` | no supported pattern detected | CI run <run-id> |
| Audit logging | not examined | none | — | unverified | — |
| Human approval | not examined | none | — | unverified | — |
| Service accounts | not examined | none | — | unverified | — |
| Scoped tokens | not examined | none | — | unverified | — |
| Data minimization | yes: migration 021 adds a column holding broker names | none | whether the name is needed and how long it is kept | unverified | — |
| Platform controls | no platform pack applies: none of the Azure, Apple or Android packs governs a self-hosted Docker deployment | — | — | not applicable: no applicable platform pack | — |
| Standard 50 prohibitions touched | none observed in the file list | none | — | unverified | — |

## 4. Automated scans

| Tool and version | Command or pipeline step | Revision / artifact digest scanned | Rule set or database date | What it can detect | Result | Output retained at |
| --- | --- | --- | --- | --- | --- | --- |
| Shell `git grep` | CI step "Secret scan (tracked files)" | `<candidate-sha>…` (push run <run-id>) | patterns in the workflow file at that revision | private-key block headers, AWS access key ids, a committed `.env` file | success | GitHub Actions run <run-id> (retention per the repository's Actions settings) |
| `npm audit` | CI step "Audit production dependencies": `npm audit --omit=dev --audit-level=high` | `<candidate-sha>…` (same run) | npm advisory database as of the run, 2026-12-01 | known high or critical advisories in production dependencies; moderate advisories are tolerated by design | success | same run |

**What the scans do not cover:** other credential shapes; secrets in history or untracked files;
dependency advisories published after the run; vulnerabilities in the project's own code; the Python
service's dependencies (not covered by `npm audit`); the container image and base image; configuration
of the running deployment.

*A clean result means no supported pattern was detected. It does not mean no vulnerability exists.*

## 5. Manual verification

| Verifier | Date | Procedure or checklist (pinned edition) | Controls examined | How examined | Result | Evidence link |
| --- | --- | --- | --- | --- | --- | --- |
| none for this candidate | — | — | — | — | — | — |

An earlier manual local gate and a live a third-party financial-data provider sandbox reconciliation exist for the **ST-21 work on a
different revision** (PR 261 head `<full-40-hex-other-sha>`, evidence folder
`evidence-260`). They test correctness of holdings, not security, and are for another revision, so they
are listed in section 10 and support nothing here.

**What was not examined:** everything in section 3 marked `unverified`.

## 6. Independent assessment

`not performed: no assessor and no authorization exist.` Required by section 2, so the gap is carried
into sections 8 and 9. No active test is planned by this example; Appendix A of the template is therefore
not completed.

## 7. Findings and retest status

Method: not applicable (nothing was assessed).

| ID | Source | Severity | Summary | Remediation owner | Target date | Status | Fix revision | Retest by / date | Retest evidence |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| — | — | — | — | — | — | — | — | — | — |

No findings is **not** a statement that the candidate is secure: only section 4's two scans ran, and
both are narrow. Residual-risk acceptances: none.

## 8. Unverified ledger

| Item | Why unverified | Blocks release? | Owner | Plan or date |
| --- | --- | --- | --- | --- |
| External reachability of the deployed instance (T1) | not recorded anywhere read | yes, until determined | EXAMPLE: unassigned | determine, then re-evaluate T1 |
| Sensitivity class of broker names stored by migration 021 (T4) | no data classification found | yes, until determined | EXAMPLE: unassigned | classify under the privacy pack's convention |
| Independent assessment (R6) | no independent person in a single-owner project | yes while T1 or T4 stays fired | EXAMPLE: unassigned | obtain, or record an exception naming the unassessed scope |
| Authentication, authorization, session and token controls | not examined this cycle | yes if T2 fires later; otherwise no | EXAMPLE: unassigned | manual verification against a declared ASVS level |
| Secret handling beyond tracked-file patterns | scans are narrow | no | EXAMPLE: unassigned | add secret detection of history and other credential shapes |
| Container image and base image | not scanned | no | EXAMPLE: unassigned | scan the built image and record its digest |
| Candidate-bound test evidence | the one recorded local gate is for another revision | no | EXAMPLE: unassigned | rerun the gate on this revision |
| Failing scheduled browser smoke runs on this revision | three scheduled E2E Smoke runs concluded `failure` between 2026-12-02 and 2026-12-04; cause not examined and not known to be security-related | EXAMPLE: owner to decide | EXAMPLE: unassigned | triage; record result |

## 9. Release disposition

| Field | Value |
| --- | --- |
| Disposition | **undecided.** Computed from this record by Standard 16 R10: `blocked` (T1 and T4 are undetermined with no independent assessment and no recorded exception). No person has made this decision. |
| Basis | sections 2, 6 and 8 |
| Open findings by severity | critical: 0 · high: 0 · medium: 0 · low: 0 — **none were looked for beyond two narrow scans** |
| Unexpired acceptances relied on | none |
| Fired triggers without a completed independent assessment | T1, T4 (both `undetermined`) |
| Blocking items in the unverified ledger | four, see section 8 |
| Decided by | not yet |
| Date | — |
| Next review | when T1 and T4 are determined |

What would move it: determine T1 and T4. If both turn out `not-fired` with a checkable basis, the
disposition becomes `approved` only if the owner accepts the remaining unverified items as non-blocking;
if either is fired, an independent assessment or a recorded exception is needed first.

## 10. Evidence index

| Evidence | Location | Revision | Class | Retained until | Digest |
| --- | --- | --- | --- | --- | --- |
| CI run "CI" (secret scan and dependency audit steps, with build, unit, integration and Python-service jobs) | GitHub Actions run <run-id>, ExampleApp repository | `<candidate-sha>…` | automated | repository Actions retention | none |
| Workflow definition | `.github/workflows/ci.yml` at the candidate | `<candidate-sha>…` | — | in source control | commit SHA |
| Candidate diff | `git show --stat <candidate-sha>` | `<candidate-sha>…` | — | in source control | commit SHA |
| Local gate and a third-party financial-data provider sandbox reconciliation (**for another revision**) | `<local evidence folder>` | `<other-sha>…` (PR 261 head) | manual and automated, not security | local | none |
| Scheduled E2E Smoke runs | GitHub Actions runs <run-id>, <run-id>, <run-id> | `<candidate-sha>…` | automated | repository Actions retention | none |
