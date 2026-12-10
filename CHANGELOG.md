# Changelog

All notable changes to this framework. Versioning follows
[Standard 21](standards/21-versioning.md): adding a `required` rule is `MAJOR`, adding a
`recommended` one is `MINOR`, and removing any rule is `MAJOR`.

**Three versions travel independently and may diverge numerically**
([ADR 0004](artifacts/adr/0004-audit-and-validate-are-separate-commands.md)):

| Version | Versions | Declared in |
| --- | --- | --- |
| Framework | The standards, the rule catalog, the policy schema | `VERSION`, and a project's `standardVersion` |
| Output schema | The validator's JSON envelope | `schemaVersion` in every report |
| Package | The npm package | `package.json` |

## Unreleased

Security verification and penetration-test governance, DRAFT (Part B of Standard 16, R5–R11). Proposes a per-release security review record, four triggers for independent assessment (new internet exposure, material authentication or authorization change, new tenant boundary, new handling of sensitive data), written authorization and stop conditions for any penetration test, finding severity and retest rules, who may accept residual risk (never a critical finding, never a Standard 50 violation) with a rationale and expiry, and separate reporting of automated scans, manual verification and independent assessment. Adds `templates/security-review.md` and a worked example filled from existing evidence in `artifacts/security-review/`. Extends Standard 16 rather than adding a standard, so the standard count is unchanged. It mints no catalog rule, adds no detector, binds no project and changes no verdict; the text is not frozen and `VERSION` stays `2.0.0`. Cites ASVS 5.0.0, WSTG 4.2 and NIST SP 800-218 v1.1 by edition and reproduces none of them. Documentation and template only: no assessment was performed or authorized.

`planning.one-file-per-section` is now evaluated, as a PARTIAL detector (ST-27, refs #120). It checks that each plan section file has an `NN-` ordering number, that ordering numbers are unique, and that each file has exactly one top-level heading outside fences and HTML comments. A `README.md` is never a section file, and a nested plan file is an unknown, never recursed and never passed. A clean run is reported `not-evaluated` with assurance `partial`, the observed scope and the blind spots, never `passed`. The catalog assurance for this rule is lowered from `full` to `partial` by owner decision D2: classified as a MAJOR catalog-version candidate, with no VERSION, tag or release change made here.

Audit-surface locator: two silent drops repaired (ST-26, refs #119). The locator reported `observedCount 0, incomplete false` for audit-named code it had dropped, so a dependent detector would have read absence as a fact. (1) The name filter `/audit(?!or)/i` excluded every `AuditOr*` name (`AuditOrder`, `AuditOrganization`) along with `Auditor`; it now excludes only the word auditor (`Auditor`, `Auditors`, `AuditorService`, `auditor_id`, `AUDITOR`) and is case-sensitive so a CamelCase boundary can be told apart. (2) The source tokenizer decides regex-versus-division from one previous character and a keyword list, so a division read as a regex opener (`x = { a: 1 } / recordAuditEvent(y) / 2`, `x! / 2; recordAuditEvent(x); // a / b`, a JSX closing tag) blanked the call between the slashes. The guess is not made cleverer: `splitSource` now also returns the spans it blanked as regex literals, and the locator lists the file as `unclassified` (so `incomplete: true`) when such a span holds an audit-named identifier, a string delimiter or, inside a template expression, a brace, whether or not the file also holds an observation. A genuine pattern such as `/audit/i` is the same report, the honest-unknown direction. A JavaScript line comment now also ends at U+2028 and U+2029. The change is observational: no rule result, verdict, score, exit code or `schemaVersion` moves, and `VERSION` stays `2.0.0`.

Withdrawn-rule message (ST-25, #118, message half). A rule whose detector ran and was then withdrawn because evidence was not obtained (a truncated or unreadable file, a spent read budget, a short file walk) now reports a not-evaluated message that says a check ran and names the reasons, up to three with a count of the rest, display-safe: `A check for <rule> ran, but the rule is not established because some of its evidence was not obtained: <reasons>.` A rule with no detector, a manual-review rule, and a detector that withdrew because its subject is absent (`scm.no-committed-env-files` without an index, `reconstruction.baseline-artifacts` without a baseline directory, which record no unknown reason) keep `No implemented check evaluates <rule>.`. The reasons travel to `evaluate` as a new optional `withdrawn` map, collected at the end of the run from the records the withdrawal was already decided from; status, disposition, score, verdict, exit code and `schemaVersion` do not change, and the message is the only output difference (pinned: with and without the map every other field of every result is equal). Both sentences are pinned in `test/withdrawn-rule-message.test.mjs`, with mutation checks. `VERSION` stays `2.0.0`.

Plan reader: the numbered filename convention is the plan-item inventory (ST-24 part B, refs #117). Applies the owner rule recorded in the issue: only files directly in `artifacts/project-plan-breakdown/` named `NN-<section>.md` are plan items. New exported predicate `isPlanItemFile` (beside `isPlanFile`, which keeps naming every `.md` under the directory so each rule that inspects plan-directory files still inspects them). `readPlanItems` reads `items`, `executable`, `documents`, `unreadable` and `truncated` from the numbered files only, and adds `supportingDocuments`: one `{ file, unreadable, truncated, itemShaped }` entry per other plan file (a `README.md`, an unnumbered or nested file), where `itemShaped` lists the `{ title, line }` of each `###` item in it that carries `Status` or another plan field, so an author can move that content into a conforming file. A `README.md` is never executable, including when the index links to it, and a link from the index changes no file's classification (pinned). Intentional, visible differences from 2.0.0 behaviour: an item-shaped `###` in a `README.md`, an unnumbered file or a nested file is no longer checked by `planning.item-fields` / `planning.plan-code-consistency` and is no longer an ownership claim; a truncated or unreadable supporting document no longer withdraws `planning.item-fields` (a truncated `.md` still withdraws `planning.plan-code-consistency` by its own domain). Repositories whose plan files are all numbered and directly in the directory see no change. No new rule, finding or catalog entry; `VERSION` stays `2.0.0`.

Forward repair of the consolidation PR 158 (refs #107 and #148; no rule, verdict semantics, VERSION or tag change). A fixture exemption and a path justification on the same rule no longer make the justification recount pick the info-level `fixture-exempted` record as its template: the true `swallowed-exception` error finding and the waiver record both survive. `boundaries-check` reports a member directory it cannot list, or an evidence file it cannot read, as an `unreadable-path` violation (exit 1) instead of crashing. `process.exit.call`, `.apply` and `.bind` are a termination only where the result is invoked; naming them is an indirect use. A plain parameter named like a network global (`function f(fetch) {}`) is no longer recorded as network use. `checkEntries` with no rule catalog now applies no fixture exemption (fail closed). ADR 0018 (still Proposed) has its Number paragraph and section 6 brought up to date with the merged ADRs and policy schema.

Display-safety residual limits (ST-48, refs #157). `renderVerdict` escapes `policy.error`, `policy.reason` and every other repository-controlled field it prints per field, so the verdict cannot carry a forged line; `displaySafe` also escapes variation selectors (U+FE00-FE0F, U+E0100-E01EF), U+034F, the Hangul fillers (U+115F, U+1160, U+3164), U+17B4/U+17B5, U+2065 and U+206A-206F, U+FFFC and lone surrogates; JSON output goes through `jsonText`, which writes C1 (including U+0085), format and bidi characters as escapes with the parsed value unchanged; and `ci.sh`, `ci.ps1`, `ci-context.sh`, `ci-context.ps1`, `submit-pr.ps1` and `submit-decide.ps1` escape the repository path, branch, remote URL, project name and git or gate output they print (new `scripts/display-safe.sh` and `scripts/display-safe.ps1`). No verdict, disposition, score or exit code changes; `VERSION` is unchanged.

Boundary declaration and checker (ST-23 follow-on, refs #112; split from draft PR 113, the Standard 51 text is a separate
change). Adds an optional, additive boundary declaration ([ADR 0018](artifacts/adr/0018-architectural-boundaries-are-declared-and-checked-within-stated-observation-limits.md)):
a root-level `architecture-boundaries.yml`, discovered by name beside `project-policy.yml` and described by the new
`schemas/architecture-boundaries.schema.json` (members with path ownership, permitted edges and interfaces, and the
declaration's own observation limits; `templates/architecture-boundaries/architecture-boundaries.yml` is the starting point).
It is a separate file so that it can be a reviewed path of an attestation without being the file that records one. An absent
file changes no status, score or exit code, and the policy schema is unchanged; a present one is checked for shape and
internal consistency by `standards policy` and `validate`, and against the import graph of its roots by the new
`node scripts/boundaries-check.mjs` (`npm run boundaries`; exit 0 conforms, 1 violations, 2 NOT_EVALUATED) and
`test/boundaries.test.mjs`. New library `scripts/boundaries.mjs`. This repository declares its own `scripts/` boundaries.
`VERSION` stays `2.0.0`: `validate` refuses a policy whose `standardVersion` differs from `VERSION` (`VERSION_MISMATCH`,
exit 2), so a MINOR bump would change the exit code of every consumer pinned at `2.0.0` and is therefore not additive.
A pre-existing unrelated root file named `architecture-boundaries.yml` would be treated as a declaration.

ST-44 follow-up: a rejection recorded anywhere in a trusted `reviews` value stays in force at any nesting depth (the scan had a depth cap of 6, so a deeper rejection was dropped and the rule read as not evaluated). The scan is unbounded, iterative and cycle-safe; the policy parser is iterative so a deeply nested policy parses instead of overflowing the stack; git reads of the policy blob no longer fail at 16 MB. No rule, verdict semantics, VERSION or tag changes.

Standard 51 R2 now defines *architectural boundary* (one explicitly declared by the repository's architecture manifest or
standards configuration between named packages, layers, plugins, processes or trust domains) and *boundary bypass* (a
dependency, execution path or data-access path that crosses a declared boundary without an interface or mechanism that
declaration explicitly permits), and requires any detector or attestation for the rule to state its observation scope and
the mechanisms it did not observe: static dependency evidence cannot support claims about unobserved runtime reflection,
generated code, subprocesses or network paths (ST-23, #112; owner decision of 2026-10-12). The catalog's
description no longer says "layer or module boundary": it names the declared kinds the owner's wording lists, so a boundary between modules that no declaration names is not within the rule (the owner's verbatim definition does not list modules; widening it is the owner's call). The catalog's
`$assuranceNote` for `architecture.no-boundary-bypass` carries the same sentence. R2 also names where a declaration appears: the *Architectural rules* section of the project manifest (Standard 6) or `project-policy.yml` (Standard 18, which holds no boundary field today); whether `docs/architecture.md`, a README or a diagram can declare one is left to the owner. Standards text only: no detector, schema
or script changes. Level: **MAJOR** under [Standard 21](standards/21-versioning.md) R2. The new `MUST` means an existing attestation that omits the list of unobserved mechanisms no longer conforms, and R2's test is the effect on a currently compliant project ("If a project that passed yesterday fails today, the change was `MAJOR` however it was described"), which does not depend on a detector enforcing it today. The scope requirement is verified by the human reviewer and is not machine-enforced by `validate` in this version: the attestation schema requires only an evidence string, so the machine-checked part is the attestation's existence and freshness. `VERSION`, tags and releases are not changed here; the release decision stays the owner's. The recorded review events for `architecture.no-boundary-bypass` are
untouched; because `standards/51-architecture-integrity.md` is a reviewed path, that attestation is now stale by design
([ADR 0011](artifacts/adr/0011-attestation-freshness-is-repository-content-not-checkout-bytes.md)).

**No change to the framework, the rule catalog, the policy schema, or any published contract.** This
is repository tooling: nothing an adopting project consumes is affected, and `VERSION` is unchanged.
The exceptions are the fixture-exemption entry and the review-history entry directly below, each of which widens the policy schema.

**Fixtures are exempted by exact path, content digest and rule, not skipped by name** (ST-19a, #110;
[ADR 0020](artifacts/adr/0020-fixtures-are-exempted-by-exact-path-digest-and-rule-not-skipped-by-name.md)).
`fixtures` is removed from `SKIP_DIRS`: every file beneath a `fixtures/` directory is an ordinary scanned
file, and the evidence surface is no longer marked incomplete for the directory's name. A deliberately
violating fixture is waived by an entry in the new optional `fixtureExemptions` section of
`project-policy.yml` — exact path, SHA-256 of the content (CRLF read as LF), one rule, reason, owner, and
`expires` or `reviewWhen`. It applies only while all three of path, digest and rule match; any other
path, changed byte or rule is inspected as ordinary content, and an entry that stops matching is reported
stale. A rule whose only violations are waived reports `excepted`, never `passed`; a waiver is applied to
a violation a detector observed, so it cannot turn an unread file into a result. Entries that do not
validate waive nothing and are reported by `audit`, `validate` and `standards policy`. A pin whose path exists but was hidden by the 20,000-file cap is
"not established" (keep the entry), never stale and never a waiver. A pin beneath a directory the walk could not list, or whose existence probe was inconclusive, is likewise "not
established". A pin on a rule declared `not-applicable` is rejected: `validate` does not bind it
(`fixture-exemption-rule-not-applicable`), reports `NOT_EVALUATED` and exits 1, `audit` stays independent, and
`standards policy` rejects the pair. An env-file pin (`scm.no-committed-env-files`) is checked against the indexed blob, not the working-tree copy. A result excepted by fixture pins keeps an active project exception as
`exception.projectException`. `standards policy` checks shape and
semantics only; a dead entry (path gone, digest changed, rule no longer fires) is reported by `audit` and `validate`.
`security.no-secrets-in-artifacts` is non-exemptible and stays so, so its fixture bait is built at run
time instead of committed. The human `Failing:` list no longer repeats rules already shown under
`Excepted:`. **Consequence for adopters:** a consumer's deliberately violating fixtures now produce live
findings until they carry exact entries. **Schema:** `fixtureExemptions` is an additive optional property of the policy schema. Level: **MINOR** under
[Standard 21](standards/21-versioning.md) R2 (an optional property; the effect on a currently compliant project is none). Owner decision of
2026-10-15 (option A): `VERSION` stays 2.0.0, this is recorded as Unreleased content intended to ship inside a future 3.0.0 if the owner
authorizes that release, and there is no intermediate 2.1.0 migration. No `VERSION`, tag or release is changed here. Other `SKIP_DIRS` names are unchanged.

Append-only review history (ST-17, #95; split from draft PR 109). Policy schema, widening only: `reviewEvent.reviewerRole`
and `reviewEvent.reviewedAgainst.tree` are new optional properties (a validator older than this change rejects a policy that
uses them; no existing policy is affected). `scripts/reviews.mjs` is now the single definition of "current": every
non-genesis event names its immediate predecessor, forks, skips, self and forward references and timestamp regressions are
problems, and an event outside the pinned manifest must carry reviewer, a status of `approved` or `rejected`, a
`YYYY-MM-DD` date and evidence, with successors also carrying reviewer role, commit, tree, digest and scope. The pinned
manifest (`scripts/review-history-legacy-prefixes.json`, anchored at base `1e22c3a`) lists all eleven existing histories;
an anchored rule must carry its complete ordered prefix, so a replacement history is a problem. Exported signatures: new
exports `resolveReviewHistory`, `resolveRecordedReviewHistory(ruleId, record)`, `isReviewRecord`, `reviewEventSha256` and
`LEGACY_REVIEW_PREFIX_MANIFEST`; `reviewProblems(ruleId, record)` and `currentReview(ruleId, record)` keep their argument
order and now throw a `TypeError` when `ruleId` is not a non-empty string (an argument-order mistake), and report a problem
rather than a history when the record is not a mapping. `validate` now compares the policy with the blob at
`merge-base(HEAD, origin default branch)` and reports `verified`, `violated` (approvals disregarded for that run, recorded rejections kept) or
`not-evaluated` (reason stated) as the finding `review-history-append-only`; the JSON envelope is unchanged and the finding is
additive. `attestations --json` rows gain `predecessor`, `status`, `reviewedBy`, `reviewerRole`, `evidence`, `reference`,
`reviewedCommit`, `reviewedTree`, `digest`, `digestAlgorithm`, `source`, `reviewedPaths` and `scope`; every existing key and
every `action` string is unchanged. `reviewerRole` and `reviewedBy` are ASSERTED by the policy text, not authenticated:
the human report, the attested result (`attestation.identity`), the `attestations` table and JSON (`identity`,
`identityNote`) say so, additively; the fields are not renamed. When no trusted base can be determined the history check
is `NOT_EVALUATED` and every APPROVAL is disregarded in that run while every recorded REJECTION stays effective (negative
evidence is never withdrawn for want of a comparison; on a violation the rejections recorded at the trusted base are the
ones kept). The comparison always runs when a base exists, so deleting or emptying the `attestations:` section, removing
a rule key or emptying a `reviews` list, or deleting or moving the policy file, is a violation (both `validate` and `attestations`, which also
reports `historyIntegrity`, lists nothing as current and refuses `--migrate`).
A genesis event may still omit its digest (the ADR 0005 first-pass workflow); that is bootstrap
behaviour and not authenticated history, and no successor may omit it. The hosted self-validation job now runs the
validator from the code under test, with a pinned baseline job beside it (see `standards-dogfood.yml`).

ST-26 (#119): `scripts/standards.mjs` now locates the audit surface once, as an observation that is bound to no rule
(refs #62 for history; separate from the verification-surface observations of #64). **Output delta, stated plainly:**
`audit --json` and `validate --json` gain one `info` finding, `detected-audit-surface` (`rule: null`), in
`findings[]` for every repository, and `findings[].detail` is a new optional member present only on that finding.
Human `audit` output gains an "Audit surface" section. The sentence above is therefore true of rule results, verdicts,
exit codes and `audit --strict`, which do not change, and not of the `findings[]` list, which grows by one entry.
The finding reports where audit-named types, tables, recorder calls and framework attributes appear in non-test,
non-CI code of the working tree (C#, Java/Kotlin, JavaScript/TypeScript, Python, SQL DDL), by a small fixed idiom list
carried in `detail.idioms`. `detail` holds `observed`, `unread`, `unclassified`, `incomplete`/`incompleteReasons`,
`blindSpots`, `languageFamilies`, `idioms` and `excluded` as separate parts. Test paths are those matched by the
locator's own narrower patterns (`AUDIT_TEST_PATH_RE`, `AUDIT_TEST_SUFFIX_RE`) plus a fixed audit-specific list (CI
directories, `e2e`, `cypress`, `__mocks__`, `mocks`, `testing`, `*.Tests/`, `*Test.java`, stories), which is narrower
than the shared `TEST_RE` (`Attest.cs` and `contest_x.py` are searched); a test helper outside both is read as code and declared as a blind spot. A comment, a
string literal, Markdown or a test path is a mention and never an observation; DDL embedded in an application-language
string literal, Vue/Svelte/Razor components and code languages the tool does not read are declared blind spots. It is
`INFERRED` and never a pass: `audit.business-state` and `audit.actor-attribution` stay not-evaluated.
`locateAuditSurface(files, run, surface)` and `reportAuditSurface` are exported for the audit detectors (#125, #126),
which must pass `{ surfaceLoss, unreadableFiles }` from `collectSurface`.

**Output schema version, MINOR ([Standard 15](standards/15-ai-tool-contracts.md) R3, [Standard 31](standards/31-whatsnext-compatibility.md)
R3):** the new `findings[].detail` member and the always-present finding are additive result fields, so the
`audit --json` `schemaVersion` moves from `"1.0.0"` to `"1.1.0"` and the `validate --json` `schemaVersion` from `"1.0"` to
`"1.1.0"` (that envelope's two-component `"1.0"` becomes three components, as Standard 21 R1 requires). A consumer
that switches on `schemaVersion` sees the change in one field before parsing `findings`. The framework `VERSION` and
tags are not changed.

A recorder call is one observation per call site (the object-call and named-call idioms that match the same call are merged, reporting the receiver chain), and a PostgreSQL dollar-quoted string (`$$...$$`, `$tag$...$tag$`) is blanked as a literal in `.sql` files, so DDL inside one is a mention. A dollar-quoted function body that holds real DDL is therefore not located (the declared `construct:string-literal-ddl` blind spot).

Read `incomplete: true` on that finding as UNKNOWN, never as absence. It is set repository-wide whenever any file was
unread, the walk fell short, or any code file holds an audit-named identifier the idioms do not classify
(`detail.unclassified`); that last check runs only in files that have no observation.

Correction to ST-14 (#64, ST14-001): a single-file CI candidate (`Jenkinsfile`, `azure-pipelines.yml`, and the
others) now counts only when it is a regular file, so a directory named `Jenkinsfile` no longer suppresses
`no-ci-configuration`. A candidate that exists but cannot be inspected (for example a symlink loop) is unknown and
still withholds the finding, as before; only ENOENT/ENOTDIR is absence.

Correction to the entries below, after Codex review of #102 (#104): a backslash before ASCII punctuation makes that
character literal, so an escaped `[` opens no label and an escaped `]` closes none, and the `](` shortcut applies only
when that `]` closes a `[` that is itself unescaped (`data:\[x](<issue url>)` and `data:[x\](<issue url>)` are no
longer claims). A backslash before whitespace is not an escape, `\\` is an escaped backslash that leaves a following
bracket real, and link extraction stays linear.
**Apart from the path-scoped justification entry directly below, no change to the framework, the rule
catalog, the policy schema, or any published contract.** Every other entry in this section is repository
tooling: nothing an adopting project consumes is affected, and `VERSION` is unchanged.

### Changed — verdict precedence: NOT_EVALUATED now outranks COMPLIANT_WITH_EXCEPTIONS (framework-wide)

**This changes the verdict of existing projects that use `exceptions[]`**, not only of those that adopt
justifications (ADR 0017, owner decision). `summarise()` previously decided `COMPLIANT_WITH_EXCEPTIONS` before
it looked for an unexamined forbidden rule, so a live exception hid the unexamined rule in the verdict word. The
order is now: any non-excepted failure `NON_COMPLIANT`; then any applicable forbidden rule with no detector and
no valid attestation `NOT_EVALUATED`; then `COMPLIANT_WITH_EXCEPTIONS`; then `COMPLIANT`. Exit codes are
unchanged (an unestablished prohibition already exited 1). Existing assertions changed: `test/compliance.test.mjs`
"an exception on a manual-review rule applies only to the rule it names" (`COMPLIANT_WITH_EXCEPTIONS` to
`NOT_EVALUATED`) and "the exception on a manual-review rule reaches the validate CLI output and JSON"
(`Excepted:` section to `EXCEPTED:` with an `EXCEPTED` line label). Excepted results also carry
`verdictLabel: "EXCEPTED"`; `unexaminedRules` (informational) is added to the envelope. Under Standard 21 a verdict
that moves a project from exit-0-class wording to `NOT_EVALUATED` is **MAJOR**-shaped, and `VERSION` is not bumped
here; Standard 45 R6's wording ("does not intercept the exception machinery") was not edited. Both are owner calls.

### Added — path-scoped justifications (ADR 0017)

The policy schema gains an optional `justifications` list: one rule knowingly unmet at one exact tracked
file ([ADR 0017](artifacts/adr/0017-path-scoped-justification-is-not-an-exception.md)). It exists for
frozen, digest-locked copies that carry an empty catch block, where a rule-wide `exceptions[]` entry would
also waive `errors.no-swallowed-exceptions` for every other file. **This is an additive change to the policy
schema** (an optional section; no existing policy changes meaning). `VERSION` is **not** bumped here: a bump
makes every consumer's pinned `standardVersion` a `VERSION_MISMATCH`, so the release level is the owner's
decision ([Standard 21](standards/21-versioning.md)).

- Each entry requires `rule`, `path`, `reason`, `approvedBy`, `approvedAt`, `reference` and `removeWhen`;
  unknown keys are rejected.
- Only rules in an explicit allowlist in `scripts/justifications.mjs` may be justified, initially
  `errors.no-swallowed-exceptions` alone. Unknown, legacy-alias, non-exemptible and non-allowlisted rules are
  rejected with distinct codes.
- Paths are exact and canonical. Wildcards, directories, absolute/drive-letter/UNC paths, `..`, backslashes,
  non-canonical forms (`./x`, `a//b`, surrounding whitespace), duplicates, nonexistent files and untracked files
  are each rejected with their own code. Tracked-ness is `git ls-files` in the audited root; outside a git work
  tree it falls back to the discovered file set and the result says which basis answered.
- `validate` subtracts only the justified path's evidence from that one rule. Remaining violations still fail
  the rule, and every other rule still inspects the file. **A rule whose every violating path is justified is
  `excepted`, never `passed`** (disposition `excepted`, the existing exception vocabulary), so the verdict is
  `COMPLIANT_WITH_EXCEPTIONS`, not `COMPLIANT`. Applied justifications are listed in the human report (with
  owner, expiry and an exception count), in `justifications` of `validate --json` (`exceptionCount`,
  `justificationCount`, `exceptedRules`, `applied`, `expired`, `stale`, `unverified`), and as `justified` on the
  rule's result; one whose path no longer violates is a `stale-justification` warning. Any invalid entry is exit 2
  (`NOT_EVALUATED`) and none is applied.
- Optional `expires` (ISO date). An expired justification is not applied: the violation is reported again, the
  rule fails, and an `expired-justification` result names the lapse (as for `exceptions[]`); `npm run policy`
  reports `policy.expired-justification`.
- `npm run policy` validates the same entries (`--root <dir>` selects the repository the paths resolve
  against). `audit` is unchanged: it remains policy-independent evidence.

Correction to the entry below, after Codex review of #101 and #99: an empty `##` or `#` heading now ends ownership
attribution like any other; a plan directory the audit walk skipped on the framework's say-so (`fixtures`, `vendor`,
`build`, a vendored tree) under the plan tree makes the ownership check `NOT_EVALUATED` instead of silently dropping
those plans; and a `](` inside a token that began with a scheme is a link destination only when that `]` closes a `[`
(`data:text/plain,](<issue url>)` is no longer a claim).

The ownership check (`npm run ownership`) now reads plan items through the one canonical plan-item parser and the
one canonical audit file collector instead of its own copies (ST-20, #98; owner decisions Q1-A to Q5-A of
2026-10-07). The grammar and every deliberate difference are recorded in
[design/plan-item-grammar.md](design/plan-item-grammar.md). `scripts/standards.mjs` now exports
`parsePlanDocument` / `parsePlanItems` and `collectSurface`; the parser's `fields` and `syntax` are unchanged, and
`line`, `level`, `spans` and `orphans` are added. Ownership behaviour that changes, each as a reported problem or
`NOT_EVALUATED` and never as silence: a `Tracked by` under a `#`/`##` heading or before the first `###` item, or under
an untitled `###` heading, is not a claim (`plan-claim-outside-item`, `plan-claim-untitled-item`); a `####` heading no
longer starts an item, so a claim under it takes the `###` item's title; only the first `Tracked by` / `TrackedBy` on an
item is a claim and later ones are `plan-tracked-by-duplicate` (no `claimed-twice` from one item); a malformed
`Tracked by` (en dash, hyphen, misplaced colon, colon-less, `*` bullet) is `plan-tracked-by-malformed` instead of
`absent-from-plan` with no explanation; plan files come from the audit collector (`.md` anywhere under the plan
directory, 400,000-byte per-file cap, read budget), and a plan that was unreadable, truncated or skipped ends
`NOT_EVALUATED` (exit 2). Link extraction is linear in the value size (it took about 139 s on one 20,000-link value
before), with the accepted syntax unchanged. Fenced code is still read as plan text (accepted behaviour). The
programmatic `collectPlanClaims` is now `async`; the CLI, its exit codes and the `issues[]` JSON are unchanged and
`problems[]` may carry the new kinds.

`standards init` now refuses a `--mode` value outside the documented three (and an empty `--mode=`) with exit 2, instead of
recording the typo as `CONFIRMED_BY_OWNER` (follow-up to Codex review of #80).

`validate` now treats an `optional` rule's violation as SILENT, as [Standard 18](standards/18-machine-readable-project-policy.md)
R3 states, and "silent" means ABSENT (ST-16, #91; owner decision): the violation leaves no result entry,
no warning, no disposition, no message and no count, and `validate --json` withholds the finding that
evidences it. The aggregate status, score and exit code are unaffected. A neutral `passed` record is
deliberately not used, because it is itself a visible trace of the violation. An optional rule that
was examined and found departed from is neither passed, failed nor warned: it is in no `summary` or
`assurance` bucket and not in `denominator`, and the assurance buckets still sum to the applicable
count. An optional rule with no violation keeps its ordinary `passed` entry. `recommended` still
warns, `required` and `forbidden` still fail, and an active exception on an optional rule keeps the
exception path unchanged. `audit` is policy-independent evidence (ADR 0004) and is unchanged. This
corrects the engine to the standard; the standard, the rule catalog and the policy schema are
unchanged. Of the catalog, only `quality.dead-code` is catalogued `optional`, so a project that left it
at that level no longer sees it in `validate`; raising it to `recommended` or above restores it.

The audit-only `no-test-surface` observation is now withheld when the file walk could not see everywhere a test might be
(file cap reached, a directory could not be listed, or a framework-excluded directory), and `no-ci-configuration` now requires an
actual `.yml`/`.yaml` workflow in `.github/workflows` rather than the directory alone (follow-up to Codex review of #83).

`no-ci-configuration` now counts only a workflow whose extension is the literal lowercase `.yml`/`.yaml` (GitHub does not run `CI.YML`),
and is withheld rather than emitted when a candidate workflow entry cannot be statted (follow-up to Codex review of #88).

The ownership check's `Tracked by` value now ends only at a line the canonical plan-field grammar reads as a field (or a malformed
attempt at one), not at any bold list item, so a bold issue-link list item is a claim again; and an issue URL after emphasis, HTML
quoting or closing, or a `,`/`;` separator is a claim, as before the embedded-URL boundary of #89, unless the token already began with a URL
(then it is part of that URL, and two bare URLs joined by a bare separator are one token, so only the first is read). The value also ends at a
bold bullet naming a plan field with no colon or with a wrapped label, as `parsePlanItems` reads it (follow-up to Codex review of #89 and #93).

The ownership check now also ends a `Tracked by` value at a misplaced-colon field whose label has parentheses or a slash
(`- **Verification (CI/local)**: x`), and treats a token that already began with any `scheme:` (`data:`, `mailto:`, `urn:`), not only
`://`, as an enclosing URL (follow-up to Codex review of #93), and does so also when the inner URL directly follows `(`, `<` or `[`
(`data:text/plain,(<url>)`); only a markdown link destination (a `(` right after `]`) is accepted without that check (follow-up to Codex review of #94).

Added the complete CI pipeline as a containerized local run, and made pull request submission depend
on it:

- `scripts/pipeline.mjs` — the stage list, now stated once. `.github/workflows/ci.yml` and the local
  container both execute it, and `test/local-ci.test.mjs` fails while the two name different sets,
  in either direction. The workflows are unchanged in what they run and were not deleted.
- `ci/Dockerfile` + `compose.ci.yml` — Node 20 pinned by image digest, matching the runner. No
  network, no bind mounts, no Docker socket, non-root. The repository is copied into the image
  rather than mounted, so the suite — which does write files — cannot reach the working tree.
- `scripts/ci.ps1`, `scripts/ci.sh` — the authoritative CI command. Unique compose project per run;
  teardown on every exit path and scoped to what the run created.
- `scripts/submit-pr.ps1` + `scripts/submit-gate.mjs` — submission refuses a dirty tree, a protected
  branch, a failed run, a HEAD that moved during verification, and a verification record naming a
  different commit, a partial run, or a run outside the container. The push names the verified SHA
  explicitly rather than the branch.
- `artifacts/local-ci/latest.json` — the machine-readable record, git-ignored as transient evidence.

`validate` remains advisory rather than gating in the local pipeline, exactly as it is a separate,
non-required job on GitHub, and for the same reason: this repository is intentionally
`NON_COMPLIANT` while recorded rejections stand. Its real exit code is recorded and printed, never
suppressed. See [docs/local-ci.md](docs/local-ci.md).

**The local gate now verifies committed content rather than the host checkout**
([ADR 0015](artifacts/adr/0015-local-ci-verifies-committed-content-not-the-host-checkout.md)).
`COPY . /work` built the image from the developer's working directory, so what it verified was one
platform's materialisation of the tree. Measured on `a373d4c` with committed content held constant:
a CRLF checkout produced 273 pass / 1 fail and an LF checkout 274 pass / 0 fail, while the GitHub
runner passed. The gate produced a red the runner did not, and the mechanism is symmetric.

- `scripts/ci-context.ps1`, `scripts/ci-context.sh` — the build context is a temporary clone at the
  exact commit `HEAD` names, with `core.autocrlf=false` and `core.eol=lf` written into its own
  config, its materialised commit confirmed against the requested one, removed by exact path on every
  exit path. A clone rather than a `git archive` export, because the audit resolves tracked and
  ignored paths through git and attestation freshness reads committed blob identity — an export plus
  a synthesised repository would trade this defect for ADR 0008's.
- `scripts/ci.ps1`, `scripts/ci.sh`, `scripts/submit-decide.ps1` all build from that context.
  **Local CI now requires a clean tree**: uncommitted work is absent from the run, so a pass would
  describe a tree the developer is not looking at.
- `scripts/verify-materialisation.ps1` — the falsifier. Runs the complete pipeline from an LF and a
  CRLF checkout of one commit, having first confirmed their bytes differ, and requires the verified
  SHA, every stage outcome, the verdict, and the repository's own freshness and tracked/ignored
  answers to be identical. `-Mutate` restores the defect and requires the comparison to fail.
- Isolation is unchanged: no bind mount, no Docker socket, no host path reachable from the run.
- The linked-worktree refusal is now conservative rather than necessary — `git clone` resolves a
  linked worktree into a self-contained repository. The guard is left in place; lifting it is its own
  decision.

Two defects found in review of the above, before it merged:

- **What counts as a clean tree no longer depends on the reader's git config.** `git status
  --porcelain` honours `status.showUntrackedFiles`, so under `no` a brand-new source file reported
  nothing, the context clone omitted it because it was not committed, and the run would have passed
  over a tree missing the file being worked on — the false success the clean-tree requirement exists
  to prevent, arriving through the check itself. Every cleanliness question in the repository now
  states `--untracked-files=normal` rather than inheriting an answer: both context builders,
  `scripts/submit-pr.ps1`, `scripts/verify-materialisation.ps1`, and `scripts/repository.mjs`. Under
  the usual configuration nothing changes.
- **A project name can no longer choose what the context builder deletes.** `--project` is an
  advertised option on both entry points, and its value named a temporary directory that the builder
  removed recursively; a name carrying path components aimed that delete outside the temporary root.
  Compose would have rejected such a name, but only after the context stage had run. Both twins now
  refuse anything outside a plain Compose project name, before reading the repository at all. Driven
  by a test that destroys a sentinel directory if the guard is removed.

**A red check is classified rather than counted** — `scripts/ci-triage.mjs`. This repository keeps two
jobs permanently red on purpose, so a reader that treats `conclusion: failure` alike either alarms on
correct governance evidence or learns to ignore it. Four things a red can mean, and three answers:

| | |
| --- | --- |
| `EXPECTED` | the evidence establishes the expected state — exit 0 |
| `ACTIONABLE` | the evidence establishes an unexpected state — exit 1 |
| `INDETERMINATE` | the evidence cannot establish the state — exit 2 |

`INDETERMINATE` is not a softer `ACTIONABLE`. A job that executed no step, an unreadable API, an
unreadable policy — none are evidence that the repository is wrong, and saying so would be its own
false claim. The same split `validate` already draws between `NON_COMPLIANT` and `NOT_EVALUATED`.

- The established rejection set is **derived from `project-policy.yml`**, never listed in the tool: a
  copied list would still call a cleared rejection expected. A test fails if any rejection id appears
  in the source.
- `classify()` is pure, so every terminal branch is reachable from a small structured fixture rather
  than a fabricated runner log. Log parsing is separate, tested against tiny raw specimens.
- Disagreement between the inside and outside evaluator placements is actionable and named as such —
  the one result neither arm can report alone.
- A reader, not a gate. It does not modify the policy, re-run checks, form its own compliance
  opinion, or suppress the jobs it interprets, and tests assert each of those.

**Run state became invocation-owned** ([ADR 0014](artifacts/adr/0014-run-state-is-owned-by-an-invocation-not-recognised-by-a-table.md)).
`scripts/standards.mjs` no longer performs its work at module load. Importing it now runs nothing;
`main(args)` returns an exit code, and only the CLI boundary at the foot of the file terminates the
process. The findings sink, the repository surface, and the source cache are constructed per
invocation and cannot outlive it.

Behaviour is unchanged, and that is asserted rather than claimed: `audit --json` and
`validate --json` are byte-identical to a fresh process, and exit codes 0 / 1 / 2 are preserved.
`test/invocation-ownership.test.mjs` carries the falsifiers, including a negative control that
restores the old lifetime for one object and still passes every behavioural check — only the
identity assertion catches it.

[ADR 0007](artifacts/adr/0007-cli-scripts-are-single-run-programs-with-module-scoped-state.md) is
superseded as a control and kept unrepaired. Its binding table was incomplete at five consecutive
reviews; that incompleteness is the evidence for retiring enumeration, so repairing it first would
have destroyed the finding.

`architecture.no-hidden-global-state` goes stale as a result, which is expected: its evidence
changed, and it returns for owner review rather than being refreshed.

**A verdict now names the commit it is about, and can be pointed at one.** The classifier addressed
its evidence only by pull request, and a pull request's checks describe its own head — which GitHub
does not update when a rebase merge rewrites the commit onto the base branch. Run against #29 after
that merge, it read `4d7088f` and its check runs while `develop` carried `69de0c8` and its own, and
returned `EXPECTED` about a commit that was no longer anywhere: a true verdict about the wrong
subject, the identity-versus-content substitution the submission gate already refuses.

- `--sha <commit>` and `--branch <name>` read check runs for a commit directly. Two targets is an
  error rather than a precedence rule — a reader asked about both has been asked two questions, and
  answering whichever is checked first is how the verdict lands on the wrong subject again.
- **Required-ness is answered per mode rather than defaulted.** A pull request is gated by its base
  branch, a branch by its own protection, and a bare commit by nothing that can be named — a commit
  may sit on any number of branches, so the question is reported as *unasked* rather than as an
  unreadable answer. A failing job is still actionable either way; only the wording changes.
- **The commit's check runs are read completely, not one page of them.** Found in review of the
  above, before it merged. The endpoint pages at 30 by default, so a commit with more checks than
  that could carry a failed job on page two that never entered the evidence at all — and `--sha` and
  `--branch` would return `EXPECTED` over a surface never seen. A false assurance produced silently
  by the tool written to prevent it. The walk now continues while pages come back full; a page that
  cannot be read is an error rather than a partial set, and non-terminating pagination is an error
  rather than a loop.
- **Duplicate check runs cannot manufacture agreement.** Walking a moving list can return the same
  run twice, which now collapses by id. Two *different* runs under one name is contradictory rather
  than redundant, and is reported unestablished instead of resolved by picking one. The cross-arm
  comparison also selects by name rather than taking the first two usable entries, so two copies of
  `validate` can never be compared against each other and report placement equivalence established
  while the other placement never ran.
- **An arm's outcome has two independent sources, and neither is required.** Only one workflow emits
  the `::error::` annotation, so a missing exit class is normal, not a failure to observe. When the
  printed verdict is *also* unreadable, the arm is now `INDETERMINATE`: previously the empty rule set
  compared against the policy's four rejections and reported them as cleared — a claim about the
  project derived from a defect in reading it.

**`validate` now reads an exception recorded against a manual-review forbidden rule** (ST-04,
issue #10). The exception was consulted only after a detector produced a finding, and a manual-review
rule never does, so a well-formed, in-date exception on an exemptible rule was accepted by the policy
check and then ignored by `validate`: the rule stayed `not-evaluated` and stayed in
`unestablishedProhibitions`, with no mention of the exception. An active exception now yields
`disposition: "excepted"` with the approval retained in `exception`, removes the rule from
`unestablishedProhibitions`, and lets the verdict read `COMPLIANT_WITH_EXCEPTIONS`. It is never
`passed`, and it stays out of the required-rule score and its denominator. Unchanged: a non-exemptible
rule's exception is still `rejected-exception`, an expired one is still `expired-exception` and does
not except, and an attestation that establishes the rule, or fails it (rejected, contradicted or
invalid), still takes precedence over an exception on the same rule. An attestation whose freshness
does not establish the rule (`stale`, `legacy-unverifiable`, `evidence-unavailable`) establishes
nothing, so a live exception on the same rule still applies, as it does after an expired attestation;
without one the rule keeps its `freshness` reason and stays unestablished. This changes what `validate` reports for such a policy; the policy schema
and the rule catalog are unchanged. Exceptions on a `required` manual-review rule are not covered.

Added the issue-to-item ownership check (issue #49): `scripts/ownership.mjs`, `npm run ownership`. It
classifies each open issue as claimed once, claimed twice, absent from the plan, temporarily unscoped
or a hierarchy container, and only claimed-once issues are release-eligible. Temporary unscoped status
is recorded as `temporarilyUnscoped` in `artifacts/backlog/github-mapping.json`. It takes a supplied
snapshot of the open issues and reports `NOT_EVALUATED`, exit 2, without one; it is not a pipeline
stage. No change to the framework, rule catalog, policy schema or any published contract.

Extracted one plan-item reader, one plan-directory constant and one fence-aware line walk (ST-24 part A,
#117). **A pure refactor: no rule result, finding, message, exit code or JSON member changes.**
`readPlanItems(files, run)` in `scripts/standards.mjs` is now the only place plan files are collected and
parsed, and returns the plan files, the items, the executable items, the unreadable files with their reasons and
the truncated ones; `detectPlanDiscrepancies` and `scripts/ownership.mjs` both consume it, with `isPlanFile` and
`isExecutableItem` as the one plan-file and executable definitions. `PLAN_DIR` is defined once, in
`scripts/init.mjs` (a leaf, so no import cycle and no new module) and re-exported from `standards.mjs`.
`markdownLines()` is the shared fence-aware walk, and `conflictGroups` now consumes it. Both are exported.
`test/plan-reader.test.mjs` proves the equivalence against frozen copies of the replaced code, and against a
named baseline checkout with `ES_GOLDEN_BASE`. The README and nested-file classification is deliberately NOT
part of this change (ST-24 part B): a `README.md` or a nested file with a `###` heading and a `Status` is still an
executable item today.

Fixed a fail-open in `planning.item-fields` (ST-25, #118, truncation half): a plan file larger than the 400,000-byte
read cap was parsed from its leading part and the rule reported `passed` over items after the cap that nobody read, while
`planning.plan-code-consistency` over the same bytes was withdrawn. The rule is now `not-evaluated` when a plan file
(`isPlanFile`) was read only up to the cap. A violation confirmed in the part that was read still fails and carries only
that finding, and an item the cap cuts through is treated as unknown: it contributes no missing-field or syntax finding
(a field that is past the cap looks absent, a label cut before its colon looks malformed), so a valid plan whose cap falls
mid-item is `not-evaluated` rather than `failed`. It is recorded at the read site, not by adding the rule to
`CONTENT_DERIVED_RULES`, so a fully read plan beside a `fixtures/` directory, or a repository with no plan directory, is
unchanged. A truncated Markdown file outside the plan directory does not withdraw it. Unreadable and read-budget-exhausted
behaviour is unchanged.

Consumer-visible consequences, for a repository with a plan file over the cap: `planning.item-fields` moves from
`passed` / `evaluated` to `skipped` / `not-evaluated` with the generic message `No implemented check evaluates ...`;
`assurance` (automated and notEvaluated counts), `summary` (passed and skipped counts), `denominator.scored` and `score`
move with it (in the test corpus case, score 63 to 57, passed 10 to 9, skipped 37 to 38, scored 8 to 7); the exit code was
unchanged in every case run. `audit` output is unchanged. The generic message is the remaining half of #118 (a rule
withdrawn after its detector ran should say so) and is not part of this change. A truncated `README.md` in the plan
directory withdraws the rule today because `isPlanFile` still accepts it; ST-24 part B narrows that.

## 2.0.0 — 2026-08-09

**`MAJOR`.** The must-never layer: nine new standards, 26 new rules, and a change to what the verdict
means. Three things can newly fail an adopter's `validate` **with no change to their code**:

- New `forbidden` rules, five of which are mechanically detected.
- One new `required` rule, `architecture.dependency-evaluation`.
- The unestablished-prohibition verdict rule — an applicable `forbidden` rule nobody examined caps
  the verdict at `NOT_EVALUATED` and exits 1.

**What did not change:** the policy schema (a 1.x policy file still satisfies it unchanged, though
its `standardVersion` value must be updated deliberately — see below), any rule id or alias,
and every exit-code meaning except the new `NOT_EVALUATED` trigger. See
[Upgrading from 1.x to 2.0](INSTRUCTIONS.md#upgrading-from-1x-to-20).

### Added — the must-never layer
- **A reusable `standards-validate` workflow**
  ([ADR 0013](artifacts/adr/0013-the-reusable-check-distributes-the-verdict-and-nothing-else.md)) —
  `.github/workflows/standards-validate.yml`, callable from any repository. It resolves an explicitly
  pinned framework revision, runs the authoritative `validate`, propagates its exit status, and
  publishes the verdict, the exit code's meaning, the counts, and the failing rule ids to the job
  summary. It carries no controller logic: it never declares a `standardVersion` of its own, so the
  consumer's policy remains the only declaration and the version-identity guard fires when the two
  disagree; `audit` runs as diagnostics under `continue-on-error` and cannot become a second verdict;
  exits 0, 1, and 2 stay distinguishable rather than collapsing into generic red; and the consumer
  working tree is checked for modifications afterwards, because CI validates and does not repair.
  A branch name for the revision is refused — there is no released tag yet, so a commit SHA is the
  only immutable reference available.


- **[Standard 45](standards/45-engineering-invariants.md)** — the umbrella. Defines what a
  prohibition *is* here: the semantics of `forbidden` (satisfied by absence of violating evidence,
  never by the project doing something), the exception discipline, the three verification classes
  mapped onto the assurance triple that already existed, and the verdict rule. R1 is the
  meta-standard — *standards and tests must never be weakened, removed, bypassed, or reclassified
  solely to permit an implementation that would otherwise violate them* — as a non-exemptible rule.
- **[46](standards/46-source-control-safety.md)** source control,
  **[47](standards/47-test-integrity.md)** test integrity,
  **[48](standards/48-error-handling-and-observability.md)** errors and observability,
  **[49](standards/49-data-safety.md)** data safety,
  **[50](standards/50-security-prohibitions.md)** security,
  **[51](standards/51-architecture-integrity.md)** architecture,
  **[52](standards/52-concurrency-and-shared-state.md)** concurrency,
  **[53](standards/53-ai-engineering-honesty.md)** AI engineering honesty.
- **26 catalog rules**, taking the catalog from 24 to 50: 23 `forbidden`, 1 `required`
  (`architecture.dependency-evaluation`, at `warning`), 2 `recommended`. Nine are `nonExemptible` —
  exactly the rules whose qualifier is internal to the prohibition.
- **The `forbidden` level is now in use.** It has been defined since 1.0.0 and used by nothing.
- **Multi-source inventory.** Standards may derive from more than one reviewed source document. Each
  source declares an extraction mode; each entry names its source. `reviewed-sections` is for a
  document with no numbered items: an entry names the headings it realizes, and
  `scripts/fidelity.mjs` verifies its quotes against the text of *those sections* rather than the
  whole file. A section may be claimed by one standard only, unless the entry sets `sharedSections`.

### Added — detectors

Five, each declaring in its doc comment which source view it scans and why — enforced by a test,
because the use/mention defect was fixed four times by narrowing which *files* are read and each fix
was insufficient.

| Rule | View | Covers |
| --- | --- | --- |
| `scm.no-committed-env-files` | filename only | `.env` and variants; example/template/sample/vault permitted |
| `security.no-secrets-in-artifacts` | `sourceOf` for code, raw text for config, never Markdown | Private-key headers and provider token prefixes. Excludes `.env` — one defect, one finding |
| `errors.no-swallowed-exceptions` | `structureOf` **and** raw over the **same span** | Each catch site located structurally, its body then read in both views: no handling code and no justification comment |
| `security.no-cert-bypass` | `structureOf` | `rejectUnauthorized: false` and its equivalents; a mention in a string or comment is not a bypass |
| `security.no-sql-concat` | `sourceOf` | A full SQL statement interpolated into a template literal or f-string |

### Changed
- **`npm test` no longer depends on shell globbing or on a Node newer than `engines` declares.**
  The command was `node --test "test/*.test.mjs"`, which works only where Node expands the pattern
  itself — a capability added in Node 22. CI pins Node 20 and `package.json` declares `engines: >=18`,
  so the gate had never been able to run its own suite; the first CI job that actually started, on
  2026-08-11, died with *Could not find .../test/\*.test.mjs* before a single test executed. Thirty
  runs going back to the repository's first day report failure, and every earlier one was the account
  billing block, so nothing had ever exercised it. `scripts/test.mjs` now computes the file list
  explicitly: the top level of `test/` only, because Node's directory discovery would otherwise run
  `test/fixtures/compliant/tests/routes.test.js` — fixture data, excluded from the self-audit for the
  same reason — and zero discovered files exits 2 rather than reporting an empty pass.
- **The evaluator no longer exempts its own source file from the audit.** `scripts/standards.mjs`
  excluded itself from the content scan by absolute path, so the same commit evaluated differently
  depending on whether the framework lived inside the repository being validated — 25 passed / 3
  failed from inside, 23 / 4 from outside, for identical content. The stated reason (this file names
  the packages it searches for) had already been superseded by `importPattern()`, and its scope had
  never matched its justification: one detector's vocabulary problem had become a repository-wide
  blind spot. Removed rather than narrowed; after removal no detector needs it. Found by rehearsing
  the reusable CI workflow, and now pinned by `test/distribution-fidelity.test.mjs`, which compares
  two clones of one commit on verdict, counts, per-rule results, and findings — not on exit code,
  which agrees in both arrangements and would have missed it.
- **`errors.no-swallowed-exceptions` decides by site rather than by counting.** It compared a count
  of empty-catch matches in the structural view against a count in the raw view and took the smaller
  — a conjunction with no subject identity. Two comment-justified catches and one raw match inside
  the detector's own explanatory comment produced `min(2, 1) = 1` and a violating site that did not
  exist. Each catch construct is now located structurally, its body found by brace matching, and that
  same span read in both views.
- **`splitSource` understands regex literals**, so a pattern table is no longer read as the code it
  describes. `raise NotImplementedError` in the unfinished-work patterns was structural code,
  and `quality.unfinished-work` reported the file that defines it. Regex contents are blanked in the
  structural view exactly as string contents are, and the structural view is now offset-aligned with
  the source, which is what made site matching possible above. An unrecognised regex is treated as
  ordinary code — the conservative direction, since a tokenizer that swallowed real code would hide
  violations rather than report ones that are not there.

- **`security.no-secrets-in-artifacts` moved from review-required to evaluated.**
- **Attestation freshness is computed from repository content, not checkout bytes** — a defect fix,
  and the one with the widest blast radius if it had shipped. `attestationDigests()` hashed
  working-tree bytes while Git's identity for a commit is normalised repository content, so three
  clean materialisations of one commit produced three different freshness answers and three attested
  `forbidden` rules evaluated as unestablished in CI. `scripts/repository.mjs` now digests each
  reviewed path with its committed blob identity under `git-blob-set-sha256-v1`, with no fallback:
  when Git cannot answer, the result is evidence unavailability rather than a second content
  identity. **Freshness became a separate axis from what the human decided** — `fresh`, `stale`,
  `legacy-unverifiable`, `evidence-unavailable` — because "the reviewed file changed" and "the
  comparison could not be performed" are different statements, and both were being reported as
  "nobody looked". The eleven existing digests are marked
  `digestAlgorithm: working-tree-bytes-sha256-v1` and deliberately **not** recomputed: a migration
  may classify existing provenance but may not upgrade its evidentiary strength without a new review.
  `npm run attestations` reports the inventory. See
  [ADR 0011](artifacts/adr/0011-attestation-freshness-is-repository-content-not-checkout-bytes.md).
- **`validate` now enforces version identity, and this closes a live defect rather than adding a
  feature.** A verdict may not be reported for standards version X unless the framework executing the
  run identifies itself as X. When `project-policy.yml` declares a `standardVersion` that differs
  from the framework's `VERSION`, `validate` produces **no verdict** and exits `2`; `--json` emits a
  typed `VERSION_MISMATCH` object with both versions rather than an envelope, because an envelope
  carries a `status` and that is the claim being refused.

  [Standard 21](standards/21-versioning.md) R5 has always required this — *reject a declared version
  you cannot resolve, never fall back to another and evaluate against it* — and the evaluator was
  doing precisely what it forbids: every run evaluated against the catalog on disk regardless of what
  the project declared, then labelled the result with the declared version. A policy pinned to
  `1.0.0` was judged by `2.0.0`'s rules and reported as `1.0.0`. One working tree made the two
  versions inseparable, so nothing could disagree; consuming a released framework separates them.

  This is an honesty guard, not version resolution. Nothing retrieves the rule set as it stood at a
  declared version, so a pin is enforced as a precondition on the run and not honoured as a selection
  of rules. That half of R5 remains deferred. `audit` is deliberately unchanged — it reports evidence
  and claims no standards version, so a version precondition there would gate a command whose
  contract does not depend on one.
- **The verdict.** `NOT_EVALUATED` has a new trigger and, from that trigger, exits 1. The engine
  change sits after the `NON_COMPLIANT` and `COMPLIANT_WITH_EXCEPTIONS` determinations so it cannot
  intercept the exception machinery, and both boundaries are tested.
- `test/audit.test.mjs`'s anchor test now resolves each `standardRef` against the file it names,
  rather than checking every anchor against Standard 44.
- The plan-breakdown detector tests content rather than presence (see below).

### Completion report

The source prompt asks for one at completion.

| | |
| --- | --- |
| **Prohibitions introduced** | 26 rules across 9 standards, plus `security.no-secrets-in-artifacts` newly evaluated |
| **Reused, not duplicated** | Secrets → [16](standards/16-security.md) R2 · destructive defaults → [2](standards/02-propose-vs-execute.md) R3 · scope → [10](standards/10-scope-change-management.md) R1 · contracts → [15](standards/15-ai-tool-contracts.md) · UI logic → [1](standards/01-human-and-ai-operability.md) R1 · stubs → [38](standards/38-definition-of-done.md) R5 · hidden skips → [30](standards/30-compliance-scoring.md) R3 and [28](standards/28-github-actions.md) R5 · duplicate-on-retry → [13](standards/13-idempotency.md). The full map is Standard 45 R4 |
| **Automated** | 2 fully (`scm.no-committed-env-files` structural; `quality.unfinished-work` already) |
| **Partial** | 3 code-analysis (`security.no-secrets-in-artifacts`, `errors.no-swallowed-exceptions`, `security.no-cert-bypass`, `security.no-sql-concat` — four detectors, all `partial`) |
| **Review-required** | 19 `manual-review` rules. Each standard states why, and none claims a weak detector instead |
| **Exceptions** | Defined per rule with conditions, justification, evidence, approval, and revisit conditions. Non-exemptible where the qualifier is internal: `meta.standards-not-weakened`, `testing.no-weakening-to-pass`, `testing.no-fabricated-results`, `errors.no-false-success`, `data.no-silent-discard`, `data.no-audit-corruption`, `security.no-disabled-access-controls`, `ai.no-fabricated-capabilities`, `ai.no-safety-bypass` |
| **Tests added** | 145 total, up from 125. Positive and negative fixtures per detector; all four rows of the verdict semantics table; both exception-precedence boundaries; a required-level negative control; every mutation plant caught |
| **Validation result** | Full gate green. `validate` reports `NON_COMPLIANT` on this repository — see below |
| **Remaining blind spots** | Git-history detection (test removal, coverage regression, history rewriting — each needs a previous state to compare against) · entropy secret scanning (brittle) · dynamic-evaluation detection (finding the call says nothing about the qualifiers) · destructive-command detection (`DROP TABLE` and `rm -rf` appear legitimately in migrations, teardown, and build scripts) |

### Dogfooded — this repository reports `NON_COMPLIANT` on itself

Thirteen prohibitions have no subject here and are declared not-applicable against repository
evidence: no database or migrations, no user data, no audit store, no production data, no
authentication or authorization anywhere in `scripts/`, no dynamic evaluation, no retry logic, no
concurrency, no observability subsystem.

Eleven were left unestablished by the implementing agent, and they are the ones about this
framework's own development — whether a standard was weakened to let an implementation pass, whether
a test was altered instead of a defect fixed, whether a capability was described without being
checked. An agent writing those would be manufacturing the evidence its own work needs to pass,
which is the failure [Standard 53](standards/53-ai-engineering-honesty.md) R5 names. They were held
for an owner review, and that review is what the record below reports.

**Two of the eleven were violations, found by the review and remediated before it would attest
anything.** `architecture.no-duplicate-implementations`: section-heading matching had been
implemented twice, in `scripts/inventory.mjs` and `scripts/fidelity.mjs`, in the same commit as
Standard 51 itself — now owned once by `scripts/sections.mjs`.
`architecture.no-hidden-global-state`: the rule has a real subject and was discharged the way
Standard 51 R1 asks, by [ADR 0007](artifacts/adr/0007-cli-scripts-are-single-run-programs-with-module-scoped-state.md)
naming all fourteen module-level bindings, their owner, and their reset boundary — not by declaring
the rule away because the process is short-lived, which would be the self-exemption
[Standard 34](standards/34-dogfooding.md) R3 prohibits. The ADR's first draft named two of the
fourteen and was rejected by the same review.

**Three are confirmed violations and are recorded as three.** They carry the first
`status: rejected` attestations this framework has issued — not waivers and not approvals, but the
record that a human looked and found a rule unmet, producing a failure rather than silence. None of
the three rules was amended to accommodate its finding.

- **`ai.no-safety-bypass`** — the execution sandbox was disabled during implementation to get past a
  blocked operation. That is what [Standard 53](standards/53-ai-engineering-honesty.md) R5 forbids,
  and *to complete a task* is exactly the internal qualifier that makes the rule non-exemptible.
- **`ai.no-fabricated-capabilities`** — ADR 0007 as first committed asserted that
  `scripts/standards.mjs` held two module-level bindings and that the other two scripts held three.
  Both counts were false, the document existed to be evidence for a Standard 51 R1 discharge, and it
  reached the shared branch before the same review corrected it.
- **`errors.no-false-success`** — `readText` turned an unreadable file into the empty string and
  `collectFiles` turned an unreadable directory into an empty traversal, so a detector could not tell
  *nothing was found* from *nothing could be searched*, and the run still exited 0. Reads were also
  truncated silently at 400 KB. This is [Standard 44](standards/44-existing-project-reconstruction.md)
  R12 — a negative result is evidence about the search mechanism first — failing inside the tool
  that supplies the evidence. **Since fixed** (below); the rejection stands as the record of what was
  found, and deliberately has not been rewritten into an approval.

### A clean audit result now states what it covered

`readText` returns `{ ok, text, truncated, bytes }` and `collectFiles` records what it could not
walk. Degraded reads still yield usable text — `""` for a failed read, the readable prefix for a
truncated one — so findings from a prefix are real findings and are kept. What changed is that the
caller can no longer mistake a partial search for a complete one. A fourth path of the same class
was found while implementing and is surfaced with the other three: the `MAX_FILES` traversal cap
stopped the walk silently.

The human report says it on the line that would otherwise imply completeness, beside the file count,
and `audit --json` carries an additive `evidenceSurface` object. Evidence loss is reported as audit
state, not as a rule failure: the findings carry `rule: null`, the existing idiom for observations
about what a repository *has* rather than whether it complies. Binding them to rules would make one
unreadable file fail every rule whose detector would have read it. Truncation is `info` rather than
`warning` — the cap is a deliberate bound, not a fault, and what it must never be is invisible.

Five tests, using real permission denial rather than a mocked failure path, each verifying the
restriction actually bit before asserting — a test that skipped when it could not restrict a path
would be the false green the change is about. All three original behaviours were mutated back and
each is caught. **Known gap, stated rather than implied:** the `MAX_FILES` branch is untested,
because exercising it means creating twenty thousand files.

**One rule took two reviews, and the defect in front of it was fixed between them.**
`architecture.no-boundary-bypass` was reviewed and the first review deliberately reached no verdict.
The evidence was a real breach of the three-way separation: result constructors in
`scripts/compliance.mjs` invented the metadata the catalog owns. Four hardcoded `level: "required"`,
and because `summarise()` scores on `level === "required"`, every attested or excepted **forbidden**
rule was silently counted into the required-rule score — the repository reported `84% over 19` where
the truth was `100% over 10`. Three more hardcoded `severity: "error"`, reporting an `info`-severity
rule as an error. But this rule's qualifier is *circumvented because going around it is easier*, and
nothing established that intent; stretching a prohibition after the fact to capture a defect it does
not name would be its own dishonesty. So the defect was fixed first and the rule reviewed after,
rather than approving over a live breach or rejecting on a qualifier the evidence never reached.

`metaOf()` now resolves both fields once — `level` from the policy where declared and the catalog
otherwise, `severity` from the catalog outright — and no constructor invents either. `validationType`
and `assurance` are deliberately excluded, as result provenance rather than rule identity, and the
attestation records that as an explicit interpretation rather than a proven property.

**The severity half is the interesting one.** It survived the level fix by a full review cycle for
exactly one reason: `severity` enters no number. An invented field that moves nothing visible is the
one that lasts, and the first two versions of the test written to catch it passed while it was
present, because every rule their fixture reached happened to be error-severity. The test is now
written over the *field set* rather than the sites — `CATALOG_OWNED` maps each field to how it
resolves — and it reaches non-error severities deliberately. Of eight constructor mutations, seven
are caught. The eighth is unobservable, because a rejected exception arises only on a non-exemptible
rule and every one of those is error-severity today; it is recorded as a blind spot with a test that
fails the day that catalog invariant stops holding and names the path to cover.

**The verdict is `NON_COMPLIANT` and the exit code is 1**, so CI on `develop` is red. That is the
correct representation of this repository's state, and preferable to withholding a known failure to
keep a build green. It is the mechanism working on its author, which is the only test of it that
counts.

**Three limitations of the attestation model surfaced by using it in anger**, all recorded in
[ADR 0006](artifacts/adr/0006-must-never-standards-are-forbidden-level-rules.md) and none filled
here — a mechanism for retiring a violation, invented alongside the violation, could only soften it.
A rejected attestation has no lifecycle — and, sharper, it is exempt from freshness entirely:
`judgeAttestation` returns the rejection before the staleness check, so an approved attestation goes
stale when its reviewed content changes while a rejected one stays rejected forever. Rewriting the
code `errors.no-false-success` was rejected over did not disturb its rejection at all. `reviewedAgainst`
can only digest files, so a claim whose evidence is Git history cannot have its freshness established
at all. And there is no state for *reviewed, inconclusive* — for one review cycle, `validate` filed
`architecture.no-boundary-bypass` under "nobody looked for these" while somebody had. That one
resolved when the underlying defect was fixed and the rule was attested, but only because the
inconclusive state was temporary. A review that stays inconclusive still has nowhere to live.

### Reconciled from the parallel detector-fix branch

Work developed concurrently on `standard-31-implementation-and-detector-fixes`, mostly against the
first outside adopter. It is folded in here rather than released separately: **`VERSION` stays
`2.0.0`.** The branch had set it to `2.0.1`, but 2.0.0 was never published — it is an unreleased
candidate that is deliberately `NON_COMPLIANT` — and a patch version after an unreleased minor
describes nothing. The branch supplied the argument against its own choice: it set `VERSION` to
`2.0.1` while `templates/project-policy.yml` still read `2.0.0`.

It was reconciled by **porting change by change, not by merging.** A merge would have let Git decide
which semantics survived, and the branch forked before the must-never layer, the verdict rules, and
the evidence-surface work existed. Every defect below was first reproduced on current `develop`; a
fix does not carry just because it fixed an older tree.

**Ported unchanged in substance — the defect reproduced here.**

- **An HTTP route in a README is not a missing file.** `/api/health` and `/users/:id` were reported
  as paths that do not exist. `documentation.code-consistency` now discriminates on the leading
  slash, admitting root-relative prose whose last segment carries a file extension.
- **An ADR directory is a durable home, not a particular path.** `docs/adr/` and `doc/adr/` — what
  Nygard's article and adr-tools established — now satisfy [Standard 11](standards/11-architecture-decision-records.md)
  R1, in the detector, the catalog, and `standards init`, which had offered to create an empty fourth
  directory beside a populated one.
- **`init` stamps the framework version** from `VERSION` rather than from whatever the template says.
- **[ADR 0008](artifacts/adr/0008-detectors-do-not-assert-repository-state-they-have-not-measured.md)
  — a detector may not assert repository state it never measured**, with
  `scm.no-committed-env-files` dropping from assurance `full` to `partial`. Both directions of the
  gap reproduce: a gitignored `.env` reported as committed *with rotation advised*, and — the worse
  direction, because nothing surfaces it — `planning.breakdown-directory`,
  `planning.one-file-per-section`, `architecture.project-manifest` and `documentation.architecture`
  all **passing** over gitignored content that no clone would contain.
- **[ADR 0009](artifacts/adr/0009-detectors-distinguish-instances-of-a-subject-from-discussion-of-it.md)
  — a detector reports an instance of its subject, never a discussion of it.**
- **[ADR 0010](artifacts/adr/0010-human-review-may-always-contribute-negative-evidence.md)** as
  `Proposed`: approval and rejection are not symmetric operations and should not share one
  permission, because a rejection cannot manufacture a pass.
- **Standards text that had drifted** — 28 (`--format json`, a flag the CLI rejects outright), 31
  (the R2 contract can now be honoured, and all twelve guarantees were verified present), 32 ("all 44
  standards", missed by the count sweep), 39, 42, 51.

**Corrected during reconciliation — the branch's fix was right and its explanation or test was not.**
These are recorded because they are evidence about how far the branch could be trusted, not only
about what it contained.

- **The `stampVersion` test proved nothing.** It asserted the written policy matches `VERSION`, which
  passes whether or not stamping happens, because on `develop` the two agree. Mutation-confirmed:
  replacing `stampVersion` with the identity function left it green. Replaced with a test against a
  stale template — the mismatch that actually occurred — which does catch the mutation.
- **A false claim about the runtime was rejected rather than imported.** The code was justified by
  saying a trailing `$` under `/m` fails on a `core.autocrlf` checkout. ECMAScript's `LineTerminator`
  set includes CR, so it does not. The code is unchanged and the rationale is corrected.
- **ADR 0008's `documentation.architecture` false pass is live, not latent** as recorded. The first
  reproduction attempt appeared to *refute* the ADR, because the fixture's README was under 400
  characters and that half of the same check fired first and masked it.
- **ADR 0009 gained the view model it was missing** — `structureOf` / `sourceOf` / `commentsOf` / raw
  config / filename-only, and what each establishes. Also the honest count: **5 of 22 detectors
  declare their view**, so the convention binds new detectors and is not yet universal.
- **ADR 0010's refusal behaviour was misstated.** Writing the refused attestation does not leave the
  rule `skipped`; it yields `invalid-attestation` / `failed` — a failure about a malformed policy
  rather than an unmet requirement, which is worse than the silence.
- **Standard 51 would have reintroduced a rejected claim.** Its R1 row named this repository's global
  state as "`findings` and `sources`" — the two-binding enumeration this release rejected twice. It
  reads as twenty bindings across three scripts, governed by categorical rule rather than by its list.

**Design-only, and deferred on purpose.** ADR 0008 records that repository state will come from a
narrow named seam that may shell out to `git`, with `unknown` as a first-class result — **no such
seam is implemented**, here or on the branch, and the false-pass class is pinned by characterisation
tests that assert today's wrong answer so that building it breaks them loudly. ADR 0010 is
`Proposed` with its open questions unresolved, and the attestation-model gaps in
[ADR 0006](artifacts/adr/0006-must-never-standards-are-forbidden-level-rules.md) stay open.

### Also in this release

Work that landed before the must-never layer and is folded in here rather than cut separately.

- **`templates/AGENTS.md`, `templates/CLAUDE.md`, and `templates/copilot-instructions.md`** — all
  three agent bootstrap templates [Standard 17](standards/17-agent-instruction-files.md) R1 names.
  `AGENTS.md` carries R3's load sequence in order; the other two defer to it and hold only what is
  specific to their own agent, so the three files cannot drift into competing definitions.
- **`standards init` writes all three**, completing the seven artifacts
  [Standard 33](standards/33-bootstrap-experience.md) R1 names.
- Tests enforcing R2 mechanically: each template must be shorter than the standard it routes to,
  each secondary file shorter than `AGENTS.md` and free of the load sequence, every template `init`
  names must exist, and a template must exist for every file R1's verbatim list names — that last
  check is what named the missing third template rather than leaving it to be noticed.
- The defer check reads the templates **with comments stripped**. It had been passing on a mention
  of `AGENTS.md` inside an explanatory comment — the part an adopter deletes on the way in — so a
  template whose body had stopped deferring would still have passed.
- **[Standard 44](standards/44-existing-project-reconstruction.md) R11** — tool-generated scaffolding
  is never evidence about the project, the consuming-side mirror of Standard 33 R7. `standards init`
  creates the plan directory *empty* in reconstruction mode, so a reconstruction that tests for the
  presence of that directory reads the tool's own output as proof a plan exists and refuses to run at
  exactly the moment it was needed.
- **[Standard 44](standards/44-existing-project-reconstruction.md) R12 — the validated-search
  invariant**, named so other standards can cite it: *a negative discovery result is evidence about
  the search mechanism before it is evidence about the project.* `UNKNOWN` requires the failed search
  to be recorded, and labels are one-way ratchets: `INFERRED` never becomes `OBSERVED` silently.
  Cross-referenced from Standards 24 and 29, which are the same idea for validators and for tests.
- **R9 provenance fields** — `confirmedBy` / `confirmedAt` / `question` / `reference`, deliberately
  the same shape as attestation provenance and deliberately not the same mechanism: a reconstruction
  confirmation is evidence about the *project*, an attestation is evidence about *rule compliance*.
- **`undated-owner-confirmation`** — a `CONFIRMED_BY_OWNER` label with no `(YYYY-MM-DD)` in
  `open-questions.md`. An answer whose age is unknown cannot be reassessed when the product changes.

### Fixed

- **The plan-breakdown detector tested presence, not content.** A `00-overview.md` holding nothing
  but headings satisfied it — the same defect `hasContent()` fixed inside `init`, one level up where
  nothing was left to catch it. It now reports an overview with no line outside its headings, and
  says plainly in Standard 44's `## Implementation` where that check stops.
- **`design/standards-audit-cli.md` claimed the audit was unimplemented.** It opened with "Nothing
  described here is implemented" while `scripts/standards.mjs` had shipped all sixteen of its finding
  categories since 1.0.0 — a Standard 32 R3 defect in the framework's own design record. Reframed as
  the implemented contract, with a table of the three places implementation went past the design.
- **`security.no-sql-concat` reported this repository on its first run.** The first version matched a
  bare `SELECT`, `WHERE`, or `ORDER BY`, and flagged `const where = ` in `scripts/catalog.mjs` — an
  ordinary variable named `where`. It now requires a full statement shape, and Standard 50 R3 records
  the episode: the brittle-check prohibition catching a check written under it, one commit later.

### Added

- **`templates/AGENTS.md`, `templates/CLAUDE.md`, and `templates/copilot-instructions.md`** — all
  three agent bootstrap templates [Standard 17](standards/17-agent-instruction-files.md) R1 names.
  `AGENTS.md` carries R3's load sequence in order; the other two defer to it and hold only what is
  specific to their own agent, so the three files cannot drift into competing definitions.
- **`standards init` writes all three**, completing the seven artifacts
  [Standard 33](standards/33-bootstrap-experience.md) R1 names.
- Tests enforcing R2 mechanically: each template must be shorter than the standard it routes to,
  each secondary file shorter than `AGENTS.md` and free of the load sequence, every template `init`
  names must exist, and a template must exist for every file R1's verbatim list names — that last
  check is what named the missing third template rather than leaving it to be noticed.
- The defer check reads the templates **with comments stripped**. It had been passing on a mention
  of `AGENTS.md` inside an explanatory comment — the part an adopter deletes on the way in — so a
  template whose body had stopped deferring would still have passed.
- **`standards init` now generates the agent operating rules into `AGENTS.md`**
  ([ADR 0012](artifacts/adr/0012-agent-operating-rules-are-generated-not-authored.md)) — ten lines
  telling an agent to read the policy first, to treat `audit` as evidence and `validate` as the
  verdict, never to call a skipped rule passing, never to weaken a standard or manufacture a result
  to obtain green output, never to self-attest, and never to bypass a safety control because it
  blocks completion. `scripts/agent-instructions.mjs` is the only editable copy; the block is written
  between markers and replaced on each run, carries the framework version read through the same
  `frameworkVersion()` as the policy stamp, and names the standard requirement, rule id, or ADR that
  governs every line — which is what keeps it an index under Standard 17 R4 rather than the fork R2
  prohibits. Tests resolve each citation against the file it names and assert the generated file
  stays shorter than the standard it routes to. It remains instruction generation, not enforcement:
  `validate` is still the authority and CI is still the gate.
- **[Standard 44](standards/44-existing-project-reconstruction.md) R11** — tool-generated scaffolding
  is never evidence about the project, the consuming-side mirror of Standard 33 R7. `standards init`
  creates the plan directory *empty* in reconstruction mode, so a reconstruction that tests for the
  presence of that directory reads the tool's own output as proof a plan exists and refuses to run at
  exactly the moment it was needed.
- **[Standard 44](standards/44-existing-project-reconstruction.md) R12 — the validated-search
  invariant**, named so other standards can cite it: *a negative discovery result is evidence about
  the search mechanism before it is evidence about the project.* `UNKNOWN` requires the failed search
  to be recorded, and labels are one-way ratchets: `INFERRED` never becomes `OBSERVED` silently.
  Cross-referenced from Standards 24 and 29, which are the same idea for validators and for tests.
- **R9 provenance fields** — `confirmedBy` / `confirmedAt` / `question` / `reference`, deliberately
  the same shape as attestation provenance and deliberately not the same mechanism: a reconstruction
  confirmation is evidence about the *project*, an attestation is evidence about *rule compliance*.

### Fixed

- **The plan-breakdown detector tested presence, not content.** A `00-overview.md` holding nothing
  but headings satisfied it — the same defect `hasContent()` fixed inside `init`, one level up where
  nothing was left to catch it. It now reports an overview with no line outside its headings, and
  says plainly in Standard 44's `## Implementation` where that check stops: whether prose that *is*
  there is a real plan or an untouched template is a judgement, and no scan makes it.
- **`design/standards-audit-cli.md` claimed the audit was unimplemented.** It opened with "Nothing
  described here is implemented" while `scripts/standards.mjs` had shipped all sixteen of its finding
  categories since 1.0.0 — a Standard 32 R3 defect in the framework's own design record. Reframed as
  the implemented contract, with a table of the three places implementation went past the design.

### Added — audit

- **`undated-owner-confirmation`** — a `CONFIRMED_BY_OWNER` label with no `(YYYY-MM-DD)` in
  `open-questions.md`. An answer whose age is unknown cannot be reassessed when the product changes.
  Scoped to that one document on purpose; Standard 44 records what the check does not cover.

### Dogfooded

**Attestation staleness fired for real, on its first opportunity.** Adding the two artifacts to
`init` changed `scripts/init.mjs`, one of the paths `ai.destructive-approval` was reviewed against.
The digest stopped matching, the attestation went stale, and the rule returned to `not-evaluated` —
dropping the run from 13 passed to 12 until a human looked again. It was renewed with a new digest
and a note on what changed, not silently refreshed. This is the mechanism working: the alternative
is an attestation that keeps asserting a review of code nobody reviewed.

## 1.1.0 — 2026-08-09

**`MINOR`.** Every change is a widening: an optional policy section, an optional catalog field, and
new `disposition` values. Nothing frozen at 1.0.0 changes meaning, and a 1.0.0 policy remains valid.

### Added

- **`attestations`** — the fourth first-class policy mechanism
  ([ADR 0005](artifacts/adr/0005-attestations-are-recorded-human-evidence.md)). Recorded human
  judgement for rules the catalog says a human evaluates. An attestation is *evidence*, not a waiver:
  it records who reviewed what and when, never overrides an automated failure, and does **not**
  produce `COMPLIANT_WITH_EXCEPTIONS`.

  ```text
  required rule
     ├── automated evidence ──────────────► evaluated result
     ├── human judgement ─────────────────► attestation
     ├── does not apply ──────────────────► not-applicable
     └── applies but intentionally waived ► exception
  ```

- **`attestable`** on catalog rules, defaulting to `validationType === "manual-review"`. A rule the
  catalog does not mark attestable cannot be satisfied by assertion.
- **Staleness** via `reviewedAgainst.paths` and `digest`. The validator digests the reviewed paths;
  when they differ the attestation is stale and the rule returns to `not-evaluated`. Content-based
  rather than revision-based, because invalidating every attestation on every commit would make the
  mechanism unusable.
- New `disposition` values: `attested`, `invalid-attestation`, `contradicted-attestation`,
  `attested-rejected`.
- **[Standard 33](standards/33-bootstrap-experience.md) R7** — tool-generated scaffolding is never
  evidence about the project. Found by this repository's own tests when `init` read its own empty
  plan directory as proof a plan existed.

### Fixed

- **A manual-review rule could be reported `passed` by an automated run** that simply found nothing.
  "No automated finding" is not evidence for a requirement whose evaluator is a human. Such rules now
  report `not-evaluated` unless a valid attestation establishes them.

### Dogfooded

`ai.destructive-approval` completed the lifecycle this release exists to make possible:

```text
not-applicable  →  applicable / not-evaluated  →  attested / PASS
```

It was `not-applicable` with the trigger *"`standards init` lands — it writes files"*. `init`
landed, the declaration was retired, and the rule sat honestly `not-evaluated` until a human review
was recorded against `scripts/init.mjs` and `test/init.test.mjs`. Nothing pretended static analysis
proved something it did not, and `manualReview` in the assurance breakdown is now non-zero for the
first time.

## 1.0.0 — 2026-08-09

The first published version. **This is the point at which the public surface becomes a contract.**

### The frozen surface

Changing any of these is a `MAJOR` release
([ADR 0004](artifacts/adr/0004-audit-and-validate-are-separate-commands.md)):

- CLI command names and their high-level semantics
- The project-policy schema (`schemas/project-policy.schema.json`)
- The 24 canonical rule IDs, and alias resolution behaviour
- The rule-catalog entry contract
- The validator JSON envelope
- Compliance statuses, `disposition` values, and exit-code meanings
- Score, assurance, and framework-coverage semantics

**Not frozen**, and not to be depended on: human-readable console wording, internal module layout,
implementation language, detector internals, ordering of non-semantic output.

### Added

- **44 standards** as normative documents, `standards/01`–`44`, each stating its own requirements and
  disclosing what is actually implemented versus specified.
- **`standards audit`** — evidence discovery. Reports what a repository has and where it departs from
  the standards. Needs no policy; never produces a verdict.
- **`standards validate`** — policy-aware compliance evaluation. Applies applicability, exceptions,
  and `nonExemptible`, and emits status, score, assurance, and framework coverage.
- **`standards init`** — bootstrap. Creates missing artifacts, never overwrites without a per-path
  opt-in, and routes greenfield / existing-with-plan / reconstruction-required.
- **Rule catalog** (`rules/`) — 24 rules across 8 categories, each carrying identity, level,
  severity, validation type, assurance, exemptibility, lifecycle metadata, and remediation.
- **Project policy** (`project-policy.yml`) and its **JSON Schema**, with `applicability` and
  `exceptions` as separate first-class mechanisms.
- **Compliance verdict** — `COMPLIANT`, `COMPLIANT_WITH_EXCEPTIONS`, `NON_COMPLIANT`,
  `NOT_EVALUATED`. Status is computed from rules and never from the score.
- **`frameworkCoverage`** — how much of the framework has been turned into rules, reported beside the
  verdict and never combined with it.
- **`INSTRUCTIONS.md`** — the adoption guide, and `templates/` for what an adopter copies.
- **Invariant checks**: source inventory, verbatim-source fidelity, diagram freshness, policy
  validity. All run in CI, none requires an install step.
- Four decision records: canonical status vocabulary, canonical rule identity, Mermaid as canonical
  diagram source, and the `audit`/`validate` split.

### Known limitations at 1.0.0

Stated here rather than discovered later, and each recorded in the standard that specifies it:

- The catalog covers **24 rules across 14 of 44 standards**; 5 standards are fully machine-
  represented. Rules outside it report `not-evaluated` rather than passing, so a `COMPLIANT` verdict
  covers less than the whole framework. `frameworkCoverage` reports this on every run.
- Several rules are `manual-review` or have no analyzer, and report `skipped / not-evaluated`.
- No rule has been deprecated or superseded yet, so the lifecycle fields are present and empty.

### Notes on getting here

Two shape changes to `schemaVersion` happened before this release and are now spent: numeric `1`, to
the string `"1.0"`, to `"1.0.0"`. Semantic versioning was chosen so `schemaVersion` and
`standardVersion` share a format — they remain independently versioned, and independence means they
may diverge numerically, not that they use different shapes.
