# Security review — <Project> <release label>

<!--
Security review record template. DRAFT: governed by Part B of standards/16-security.md, which is
proposed and not frozen. Copy this file next to the release's other records (for example
artifacts/security-review/<release-label>.md), fill every field, and delete these comments.

Rules of use:
  * One record per release candidate. It is bound to the commit and, where one exists, the artifact
    digest in section 1. Evidence gathered on another revision is listed as such and supports nothing
    about this candidate.
  * A blank field is a defect. Write "none", "not applicable: <basis>" or "unverified: <reason>".
    Silence cannot be told from an oversight.
  * Never place secrets, real personal data, or working exploit detail here (Standard 16 R2, R11).
    Reference evidence by link and identifier. If this repository is public, reference findings by
    identifier only.
  * Three evidence classes stay in three sections (3, 4, 5). A clean scan is not manual verification
    and manual verification is not independent assessment. Do not merge them to make the record
    shorter.
  * The disposition in section 9 is a decision by a named person. A tool may fill this record in; it
    does not choose the disposition.
  * Filling this template performs no assessment and authorizes none. Active testing needs the
    separate written authorization in Appendix A.
-->

## 1. Release candidate

| Field | Value |
| --- | --- |
| Project / repository | |
| Release label | |
| Source revision (full commit SHA) | |
| Artifact identity (image, package or build digest) | <digest, or "none: <why>"> |
| Environment(s) the candidate will run in | |
| Differences between the reviewed environment and that environment | |
| Previous reviewed release | <label and link, or "none"> |
| Record author | |
| Date opened / date last updated | |
| Accountable owner (name, as recorded in the project manifest) | |
| Is the author, the change author and the approver the same person? | <yes / no; if yes, state it — independent assessment cannot then be claimed> |

## 2. Risk triggers

Mark each `fired`, `not-fired` or `undetermined`. `not-fired` needs a basis someone else can check.
**`undetermined` counts as `fired`** until a named person determines it (Standard 16 R6).

| Trigger | Status | Basis (what was looked at) | Evidence link | Determined by / date |
| --- | --- | --- | --- | --- |
| T1 New internet exposure | | | | |
| T2 Material authentication or authorization change | | | | |
| T3 New tenant boundary | | | | |
| T4 New handling of sensitive data | | | | |
| Project-added trigger: <name, or "none"> | | | | |

**Independent assessment required for this candidate:** <yes — triggers: … / no — no trigger fired or undetermined>

## 3. Controls reviewed

One row per topic from Standard 16 R1. `Changed?` says whether this candidate changes the topic, with
the basis; `Verified by` points at the section (3, 4 or 5) whose evidence supports the result. If no
evidence supports a result, the result is `unverified`, not `ok`.

Upstream control references used, with their pinned edition (for example ASVS 5.0.0 at the declared
level): <list, or "none">

| Topic | Changed? (basis) | Verified by (class) | Control or requirement checked | Result | Evidence link |
| --- | --- | --- | --- | --- | --- |
| Least privilege | | | | | |
| Authentication | | | | | |
| Authorization | | | | | |
| Agent identity | | | | | |
| Secret handling | | | | | |
| Audit logging | | | | | |
| Human approval | | | | | |
| Service accounts | | | | | |
| Scoped tokens | | | | | |
| Data minimization | | | | | |
| Platform controls (cite the platform pack's standard, or "none: <basis>") | | | | | |
| Standard 50 prohibitions touched (none, or list) | | | | | |

## 4. Automated scans

Each scan is its own row. A scan that did not run is a row that says so.

| Tool and version | Command or pipeline step | Revision / artifact digest scanned | Rule set or database date | What it can detect | Result | Output retained at |
| --- | --- | --- | --- | --- | --- | --- |
| | | | | | | |

**What the scans do not cover:** <list>

*A clean result means no supported pattern was detected. It does not mean no vulnerability exists.*

## 5. Manual verification

Performed by a person against a stated procedure. Not independent unless section 6 says so.

| Verifier | Date | Procedure or checklist (pinned edition) | Controls examined | How examined | Result | Evidence link |
| --- | --- | --- | --- | --- | --- | --- |
| | | | | | | |

**What was not examined:** <list>

## 6. Independent assessment

Complete when section 2 says it is required, or when one was done anyway. Otherwise write
`not performed: <reason>` and carry the gap into section 9.

| Field | Value |
| --- | --- |
| Assessor (named person or organization) | |
| Independence statement (did not author or approve the changes, does not approve the release) | |
| Method and pinned references (for example WSTG 4.2, ASVS 5.0.0) | |
| Authorization record (Appendix A) | <link, date, authorizing owner — required if any active test was done> |
| Scope assessed | |
| Scope excluded, and why | |
| Environment tested and its differences from production | |
| Stop events (none, or what happened and what was done) | |
| Assessor's statement of limits | |
| Report link (access-controlled; identifier only in a public repository) | |

## 7. Findings and retest status

Severity is `critical`, `high`, `medium`, `low` or `informational`, by the method named here:
<scoring method or matrix>. Status is `open`, `remediated-unverified`, `closed-retested`,
`risk-accepted` or `not-an-issue`. `closed-retested` needs retest evidence on a revision containing the
fix, by someone other than the fixer.

| ID | Source (3 / 4 / 5 / 6) | Severity | Summary (no exploit detail) | Remediation owner | Target date | Status | Fix revision | Retest by / date | Retest evidence |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| | | | | | | | | | |

No findings is a statement to be supported: <state which sections were completed and what they could
and could not find>

### Residual-risk acceptances

Never for a `critical` finding, a Standard 50 violation, or a finding the accepter caused.

| Finding ID | Rationale | Compensating controls relied on | Scope covered | Accepted by (role, name) | Date | Expires (≤ 90 d high, 180 d medium, 365 d low) | Reference |
| --- | --- | --- | --- | --- | --- | --- | --- |
| | | | | | | | |

## 8. Unverified ledger

Everything this review did not establish. A record with nothing here is suspicious. Mark each item
that blocks release.

| Item | Why unverified | Blocks release? | Owner | Plan or date |
| --- | --- | --- | --- | --- |
| | | | | |

## 9. Release disposition

| Field | Value |
| --- | --- |
| Disposition | `approved` / `approved-with-accepted-risk` / `blocked` / `not-evaluated` |
| Basis (which sections and rows decide it) | |
| Open findings by severity | critical: · high: · medium: · low: |
| Unexpired acceptances relied on | |
| Fired triggers without a completed independent assessment | <none, or list and the recorded exception> |
| Blocking items in the unverified ledger | |
| Decided by (named person, not the tool that filled the record) | |
| Date | |
| Next review (date or trigger) | |

## 10. Evidence index

Each item is linked to a durable location and names the revision it concerns. An item for another
revision is marked as such.

| Evidence | Location | Revision | Class (automated / manual / independent) | Retained until | Digest (if any) |
| --- | --- | --- | --- | --- | --- |
| | | | | | |

---

## Appendix A — Penetration test authorization

Complete before any active test. Nothing is run until this is signed off by the authorizing owner, and
the tester does not authorize their own test. Omit the appendix only when no active test is planned,
and say so in section 6.

| Field | Value |
| --- | --- |
| Authorizing owner (named; authority over the system and every environment touched) | |
| Tester(s) | |
| Third-party permissions needed, and obtained (or excluded from the target) | |
| Targets in scope (hosts, endpoints, applications, identities) | |
| Explicitly out of scope | |
| Permitted techniques | |
| Prohibited techniques (for example denial of service, social engineering, physical access, destructive actions) | |
| Approved environment and its differences from production | |
| If production: named justification and the owner's explicit risk acceptance | |
| Window (start / end) and who is reachable during it | |
| Test accounts issued, and when they are revoked | |
| Test data used (synthetic by default; sensitive data only as stated and handled per PrivacyAndDataGovernanceStandards) | |
| Reporting channel for serious findings during the test | |
| Authorization date and expiry | |

**Stop conditions** — testing stops, and the authorizing owner is told at once, on any of:

- reach into anything outside the stated scope, or doubt whether something is in scope;
- exposure of real personal, financial or otherwise sensitive data, or of a credential or secret;
- service degradation beyond: <threshold>;
- impact on a third party;
- indication that the system is, or was already, compromised;
- a technique that would be needed but is prohibited;
- project-added: <none, or list>.

Authorized by: <name> — <date>. Tester acknowledgement: <name> — <date>.
