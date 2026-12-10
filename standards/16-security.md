# Standard 16 — Security

The security constraints a project must document, and the one absolute prohibition in this series:
secrets never enter artifacts.

Source: item 16 of [`artifacts/prompts/engineering-standards-spec.md`](../artifacts/prompts/engineering-standards-spec.md).

## Scope

Applies to every project. This is the first of four standards — 16, 17, 18, and 19 — organised around
one idea: **policy is executable configuration, not prose-only guidance.** This standard defines the
security constraints that a machine-readable policy ([Standard 18](18-machine-readable-project-policy.md))
can reference and a schema ([Standard 19](19-json-schema.md)) can validate.

## Requirements

### R1 — Document these requirements

A project MUST document its requirements for, reproduced verbatim from the source:

- least privilege
- authentication
- authorization
- agent identity
- secret handling
- audit logging
- human approval
- service accounts
- scoped tokens
- data minimization

"Document" means stated somewhere durable and findable, not decided informally. Where a project's
answer is "not applicable", that is an answer and SHOULD be written down —
[Standard 6](06-project-manifest.md) R2 makes the same point about manifest headings, and for the
same reason: silence cannot be distinguished from an oversight.

**`agent identity` and `service accounts` are the two most often skipped**, and the two this series
most depends on. [Standard 3](03-auditing.md) R3 requires an AI agent's actions to be attributable to
the same standard as a human's, which is impossible if agents share a service account or act as a
generic `SYSTEM` principal.

### R2 — Secrets MUST NOT be placed in artifacts

**Never place secrets in**, reproduced verbatim from the source:

```text
PROJECT.md
plan files
ADR files
agent instructions
audit logs
AI prompts
source control
```

**Reference secret names or secret-store identifiers instead.**

This is the strongest prohibition in the series and it has no exception process — a project MUST NOT
declare an exception to it under [Standard 18](18-machine-readable-project-policy.md). Every item on
that list is a durable artifact: committed, copied, read by agents, and often published. A secret
placed in one is not merely exposed but *persisted*, and removing it later does not un-expose it.

The permitted form is a reference:

```yaml
database:
  connectionStringRef: secretstore://prod/db/connection   # an identifier, not a value
```

Note that **AI prompts** is on the list, and is the newest way to violate it. A prompt assembled with
a live credential so an agent can "just use it" places that credential in whatever logs, traces, and
provider-side records the call produces.

### R3 — Security constraints are policy-referenceable

The constraints in R1 and R2 SHOULD be expressible in the project's machine-readable policy rather
than existing only as prose. The source's own policy shape includes:

```yaml
security:
  secretsInArtifacts: forbidden
```

This is what makes the difference between a documented intention and an enforceable one: a prose
statement that secrets are prohibited cannot fail a build, and a policy declaration can. See
[Standard 18](18-machine-readable-project-policy.md) for the rule levels and
[Standard 19](19-json-schema.md) for validation.

### R4 — Least privilege applies to agents specifically

Least privilege in R1 SHOULD be read against
[Standard 2](02-propose-vs-execute.md)'s capability tiers: an agent is granted the lowest tier that
lets it do its job, and elevation is per-capability rather than blanket.

The failure mode worth naming: granting an agent broad authority because scoping it is tedious, then
relying on the agent's judgement not to use it. That is not least privilege — it is trust
substituting for a control, and it fails silently the first time the agent is wrong or is steered by
untrusted input.

## Part B — Security verification and independent assessment (DRAFT, not frozen)

> **Status: draft.** R5–R10 below are proposed text under owner review (see the pre-freeze decisions
> in the pull request that introduced them). They bind no project, mint no catalog rule, change no
> detector and move no verdict until the owner freezes them and a catalog change adds rules for them.
> Requirements R1–R4 are unchanged and remain in force.

**Why this lives in Standard 16.** This standard already owns what a project's security constraints
are. Part B owns how a release is shown to satisfy them, and how deeper independent assessment is
triggered, authorized, reported and closed. [Standard 9](09-verification.md) lists *security
scanning* as one thing verification may include and says nothing more about it; Part B is the
security-specific consequence of Standard 9's R3 and R4, not a rival to them. No separate standard is
proposed, so the standard count does not change.

**What Part B does not own.** How a test is designed, run and recorded is
SoftwareTestingStandards' concern; what a platform control must be is the platform pack's; how
sensitive data may be held is PrivacyAndDataGovernanceStandards'. Part B states when security
verification is required, what a record of it must say, and who may decide what — and points at those
packs for the rest ([External references](#external-references-and-pinned-editions)).

### R5 — Every release candidate carries a security review record

A release that may reach users MUST have a security review record for its release candidate, written
from [`templates/security-review.md`](../templates/security-review.md) or something that carries every
field it has. The record is bound to the candidate's identity — a commit, and the artifact digest
where an artifact exists. Evidence gathered on a different revision supports nothing about this one;
it is listed, labelled as being for another revision, and the candidate's line stays unverified.

The **baseline** that every record states, whatever the release:

1. which of the R1 topics (least privilege, authentication, authorization, agent identity, secret
   handling, audit logging, human approval, service accounts, scoped tokens, data minimization) the
   candidate changes, and which it does not — with the basis for each *not changed*;
2. the automated scans that ran against the candidate (R9a), or that none did;
3. the manual verification performed on what changed (R9b), or that none was;
4. every R6 trigger, evaluated;
5. everything not verified, and the release disposition that follows (R10).

An ordinary release whose triggers have not fired needs the baseline and nothing more. The baseline
is deliberately small so that it is done every time; a heavier procedure that is skipped under
deadline pressure is a weaker control than a light one that is not.

### R6 — Triggers for independent assessment

Independent assessment (R9c) is REQUIRED before release when any trigger below applies to the
candidate. These four are the proposed minimum; a project MAY add others and MUST NOT remove these.

| Trigger | Applies when the candidate… |
| --- | --- |
| **T1 — new internet exposure** | makes a service, endpoint, interface, or management surface reachable from outside the network boundary it was previously confined to, including a new public hostname, a widened network rule, or a newly public API route |
| **T2 — material authentication or authorization change** | adds, removes or changes how identities are established, how sessions or tokens are issued, validated or revoked, or how permission decisions are made — including a change to what a role, scope or service account may do |
| **T3 — new tenant boundary** | introduces, moves or removes a boundary that separates one customer's, organization's or user's data or actions from another's, or makes a previously single-tenant system serve more than one |
| **T4 — new handling of sensitive data** | begins to collect, store, transmit, derive or expose a class of data the project's data classification (PrivacyAndDataGovernanceStandards) treats as sensitive, or changes where or how such data is held |

*Evaluation is recorded even when nothing fires.* Each trigger is marked `fired`, `not-fired` with a
basis a reader can check (the diff, the architecture record, the data inventory), or `undetermined`.
**An undetermined trigger is treated as fired** until a named person determines it. This is the
absence-of-evidence principle applied to scoping: "we did not look" is not "it does not apply".

*A fired trigger is not waived by effort.* The only ways past a fired trigger are a completed
independent assessment with its findings dispositioned under R8, or a recorded exception under R8's
acceptance rules naming the trigger and its unassessed scope. A project that cannot obtain an
independent assessment records that and releases with the disposition R10 assigns, not with the
assessment implied.

**Independence.** An independent assessment is performed by an accountable named person who did not
author or approve the changes assessed and does not approve the release, using a documented
method. Tools support an assessor; they are not one, and agent or tool output is never recorded as
independent assessment. Until SoftwareTestingStandards freezes its reviewer-independence convention
(its charter row *22a*, proposed), the sentence above is this standard's working definition; when that
convention is frozen, it governs and this sentence is replaced by a reference. Where one person
holds every role in a project, the record states that plainly and independent assessment cannot be
claimed.

### R7 — Authorization for any penetration test

No active security test — one that sends crafted input to, or attempts to bypass a control of, a
running system — begins without **written authorization** recorded before the test starts. A tester
does not grant their own authorization, and authorization does not outlive its window.

The authorization MUST state:

| Field | Requirement |
| --- | --- |
| Authorizing owner | A named person with authority over the system and over every environment and hosting arrangement the test touches |
| Third parties | Each provider, platform or dependency whose permission is needed, and that it was obtained — or that the target excludes them |
| Scope | Exact targets (hosts, endpoints, applications, identities), what is in scope, and what is explicitly out of scope |
| Permitted techniques | What may be attempted, and what is prohibited (for example denial of service, social engineering, physical access, destructive actions) |
| Approved environment | The environment tested, and how it differs from production. Production is not the default; testing production needs its own named justification and the authorizer's explicit acceptance of its risk |
| Window | Start, end, and who is reachable during it |
| Accounts and data | Test identities issued and when they are revoked; test data used. Real personal or otherwise sensitive data is not used unless the authorization says so and PrivacyAndDataGovernanceStandards' handling is met |
| Stop conditions | See below |
| Reporting channel | Who receives findings during the test, so that a serious finding does not wait for the final report |

**Stop conditions.** Testing stops, and the authorizer is told at once, on at least:

- reach into anything outside the stated scope, or inability to tell whether something is in scope;
- exposure of real personal, financial or otherwise sensitive data, or of a credential or secret;
- service degradation beyond the threshold the authorization sets;
- impact on a third party;
- indication that the system is, or was already, compromised;
- a technique that would be needed but is prohibited.

A stop is an outcome to report, not a failure to hide. Anything done outside scope is itself reported as
a finding about the test.

Authorizing a test is documentation and decision work. It does not itself authorize running one:
the *record* of authorization and the *performance* of a test are separate acts, and a draft of this
document or of a template filled from existing evidence authorizes neither.

### R8 — Findings, remediation, retest and residual risk

**Severity.** Every finding carries a severity of `critical`, `high`, `medium`, `low` or
`informational`, assigned by whoever found it from stated impact and stated ease of exploitation. The
method (a scoring system or a defined matrix) is named in the record and is not left to feeling. A
severity is changed only by a named owner, with a written rationale, and the original is kept.

**Ownership.** Every finding that is not `informational` has a named remediation owner and a target
date. A finding with no owner is not triaged.

**Status.** One of: `open`, `remediated-unverified`, `closed-retested`, `risk-accepted`,
`not-an-issue`. A finding is `closed-retested` only when **retest evidence** shows the specific
finding no longer reproduces on a revision that contains the fix, bound to that revision's identity,
and the retest is performed by someone other than the person who made the fix. A fix without retest
is `remediated-unverified`. `not-an-issue` requires the rationale and a reviewer other than the
reporter.

**Accepting residual risk.** `risk-accepted` records that a finding is known and is not being fixed
before release. It MUST carry a rationale, the compensating controls relied on, the scope it covers,
an **expiry date**, and the accepting person. At expiry the finding reverts to `open` and counts
against the release disposition.

| Severity | Who may accept | Longest expiry (proposed) |
| --- | --- | --- |
| critical | **No one.** A release with an open critical finding is `blocked`; the only paths are a verified fix or verified removal of the exposure | not applicable |
| high | The project's named accountable owner, who is neither the finding's remediation owner nor the person who authored the change | 90 days |
| medium | The accountable owner | 180 days |
| low, informational | The remediation owner, with rationale | 365 days |

An acceptance is an exception in [Standard 20](20-exceptions.md)'s sense and is subject to its rules
(rule, reason, approver, date, expiry, reference), with these additions: it never waives a
non-exemptible rule, so a finding that is a violation of R2 here or of any
[Standard 50](50-security-prohibitions.md) prohibition cannot be accepted as residual risk, and it
cannot be accepted by the person whose work it is.

### R9 — Three kinds of evidence, reported separately

A security review record keeps three evidence classes in separate sections, with separate fields,
and **never promotes one into another**. A clean scan is not manual verification; manual
verification is not independent assessment. This follows the automated/manual separation
SoftwareTestingStandards already makes for test evidence.

| Class | What it is | Must record |
| --- | --- | --- |
| **R9a — automated scans** | Tool output run against the candidate: dependency advisories, secret detection, static analysis, configuration checks | The tool and its version, the exact command or pipeline step, the revision or artifact digest scanned, the rule set or database date, what the tool *can* detect, the result, and where the output is retained |
| **R9b — manual verification** | A person checked a stated control or behaviour against the candidate, with a stated procedure | Who, when, the procedure or checklist reference (and its pinned edition if an upstream one), the controls examined, how each was examined, the result, and what was not examined |
| **R9c — independent assessment** | An independent person (R6) assessed the candidate with a documented method, including any penetration test under R7 | Assessor, independence statement, method and pinned references, authorization (R7), scope and exclusions, findings, and the assessor's own statement of limits |

**Every class records what was not checked.** A section that lists only what passed misleads by
omission. Each class states its coverage and its unverified remainder in the same place as its
result, and the record carries a single combined **unverified ledger** — each item with the reason it
is unverified and whether it blocks release.

A clean automated result means *no supported pattern was detected*. It never means *no
vulnerability exists* ([Standard 24](24-validator-rules.md) R3, [Standard 45](45-engineering-invariants.md)
R2). A report that cites a clean scan as proof of security is a defective report.

### R10 — The release disposition states its basis

A record ends in exactly one disposition, and the disposition follows from what the record says:

| Disposition | Holds when |
| --- | --- |
| `approved` | The baseline is complete, no trigger is fired or undetermined, no finding is `open` or `remediated-unverified`, and the unverified ledger contains nothing marked blocking |
| `approved-with-accepted-risk` | As above, except that one or more findings are `risk-accepted` under R8 with unexpired acceptances, each cited |
| `blocked` | A trigger is fired or undetermined with no completed independent assessment and no recorded exception; any `critical` finding is open; any blocking item is unverified; or an acceptance has expired |
| `not-evaluated` | The record is incomplete in a way that prevents a disposition |

`approved` is a decision made by a named person about a record, not an output of one. A tool may fill
the record; it does not choose the disposition. **Absence of a detected problem is not compliance:**
a record with nothing listed as unverified is suspicious, not reassuring, because no review is
complete.

### R11 — Evidence and report handling

Security evidence and reports are sensitive artifacts. They MUST NOT contain secrets
([R2](#r2--secrets-must-not-be-placed-in-artifacts)), real personal or otherwise sensitive data
beyond what R7's authorization allows, or working exploit detail beyond what a remediation owner
needs. Findings from an independent assessment are held at the access level their severity warrants
until fixed, and a record that must be published or kept in a public repository references them by
identifier instead of describing them. Evidence is linked to a durable, versioned location rather
than pasted, and each link names the revision it concerns.

### External references and pinned editions

Part B cites these upstream sources by edition and does not reproduce them. A record that relies on
one states the edition used, so that two reviewers consult the same text.

| Reference | Pinned edition | Used for |
| --- | --- | --- |
| OWASP Application Security Verification Standard (ASVS) | 5.0.0 (released 2025-05-30) | The control set a manual verification (R9b) or assessment (R9c) is read against, at a level the project declares |
| OWASP Web Security Testing Guide (WSTG) | 4.2 (tag `v4.2`, 2020-12-03) | The test method an assessment of a web application follows |
| NIST SP 800-218, Secure Software Development Framework (SSDF) | Version 1.1 (February 2022). The Version 1.2 revision (SP 800-218r1) is an initial public draft only and is not cited as normative | The development-practice outcomes this standard's baseline supports; practice groups PW and RV are the relevant ones |

A pinned edition is a statement of what was consulted, not a claim of compliance with it. Moving a pin
is a change to this standard.

**Sibling packs.** These packs are, at the time of writing, unreleased charters (version `0.0.0`);
references are to their proposed standards by number and carry no authority until those standards are
frozen. Part B reuses their conventions where they already exist and defers to them once they do.

| Pack | What Part B takes from it |
| --- | --- |
| SoftwareTestingStandards | The release-evidence envelope and its frozen core 0.1.0 (build-bound artifact digest, separate automated and manual evidence branches, `not-evaluated` never passing, `residualRisks[]`); the proposed *security test execution evidence* and *tester independence* standards, which this Part defers to once frozen |
| PrivacyAndDataGovernanceStandards | Data classification, minimization, and the rule that agent or tool output is never a human attestation; governs the test data and evidence handling in R7 and R11 |
| AzureEngineeringStandards | Platform controls for identity, secrets, RBAC and pipeline credentials that a review of an Azure-hosted candidate reads against |
| AppleDevelopmentStandards | Entitlements, Keychain and Data Protection, transport and signing controls for an Apple-platform candidate |
| AndroidDevelopmentStandards | Manifest and component exposure, Keystore and storage, Network Security Configuration and signing controls for an Android candidate |

## Additions this standard makes beyond the source

- R1's observation that `agent identity` and `service accounts` are load-bearing for
  [Standard 3](03-auditing.md)'s attribution requirement, and the rule that "not applicable" should be
  recorded.
- R2's statement that this prohibition admits no exception, the worked example of a reference, and the
  note about credentials in prompts.
- R3 and R4 in full.
- Part B (R5–R11), draft, in full. It is not derived from the source and adds no requirement to R1–R4.

## Relationship to other standards

[Standard 3](03-auditing.md) R5 prohibits secrets in audit logs — R2 here is the same prohibition
applied to every artifact class. [Standard 12](12-structured-errors.md) R5 extends it to error
`details`. [Standard 2](02-propose-vs-execute.md) supplies the tiers that make R4's least-privilege
requirement concrete. [Standard 18](18-machine-readable-project-policy.md) is where these constraints
become declarations a tool can check, and [Standard 19](19-json-schema.md) is what makes an invalid
declaration fail.

[Standard 17](17-agent-instruction-files.md) matters here for a reason easy to miss: agent
instruction files are on R2's prohibited list, and they are the artifact most likely to accumulate a
credential, because whoever adds it is trying to make an agent work rather than to write something
down.

## Implementation

**No skill implements this standard.**

`standards audit` performs a narrow secret scan via `security.no-secrets-in-artifacts`, the rule
[Standard 46](46-source-control-safety.md) R1 owns. It is not a substitute for a dedicated scanner
and must not be read as one: it matches a short list of credential shapes, and it reads the working
tree rather than version control, so it cannot tell a committed secret from a gitignored file or a
deliberately seeded test fixture
([ADR 0008](../artifacts/adr/0008-detectors-do-not-assert-repository-state-they-have-not-measured.md)).

What an audit *could* check — and does not yet — is that a project's policy declares the R1 topics at
all.

**Part B (draft) has no implementation.** No rule, detector, attestation or catalog entry exists for
R5–R11, and none is minted by the draft. A security review record is a document a human completes and
signs off; the validator neither produces nor checks one. Until a freeze, a reviewer applying the
template is following a proposal.
