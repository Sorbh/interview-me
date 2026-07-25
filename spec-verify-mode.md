# Spec: Drift Detection — `--verify` Mode

**Source issue:** [Sorbh/interview-me#4](https://github.com/Sorbh/interview-me/issues/4)
**Preview:** https://claude.ai/code/artifact/a751a899-9505-4dcb-8cd1-fc613439e696
**Date:** 2026-07-25
**Status:** Draft, ready for implementation

---

## Overview / Problem Statement

Specs rot the moment implementation starts. Nothing in the `interview-me` skill tells you which parts of a spec went stale, so a spec's credibility decays silently until nobody trusts it enough to open it.

`--verify` is a **read-only audit mode**: it diffs a spec against the code that was actually written, reports where reality diverged with file-level evidence, and offers a short reconciliation that touches only the drifted areas.

### The issue's premise needed correcting

Issue #4 states the spec's state file *"already stores the codebase-analysis summary from interview time."* Technically true, practically false. This is the entire `codebaseAnalysis` object from the only real state file in the repo:

```json
"codebaseAnalysis": {
  "skillLocation": "~/.claude/skills/interview-me/SKILL.md",
  "skillSize":     "150 lines, 7028 bytes",
  "dependencies":  "None - uses built-in Claude Code tools only",
  "referenceRepo": "https://github.com/ussumant/cache-audit",
  "targetRepo":    "https://github.com/Sorbh/interview-me.git"
}
```

Five improvised strings. No component inventory, no endpoint list, no data model — nothing a diff can join against. `skillSize` is already wrong by 139 lines. The shape is unconstrained anywhere: SKILL.md specifies only the bullet `- Codebase analysis summary`, so the next run invents different keys.

Three further pre-analysis findings shaped the design:

- **No flag parsing exists.** Today's dispatch matches argument shape. `--verify spec-x.md` contains `.md`, so rule 2 fires and the whole string is read as a file path.
- **Resume already claims this job.** SKILL.md:268 promises *"Re-validate against current codebase — Check if code changes invalidate any previous answers."* That single sentence is `--verify` in miniature; two drift mechanisms would diverge.
- **This repo's own spec is already drifted.** `spec-open-source-publish.md` says the skill lives at `interview-me/SKILL.md`; it has been at `skills/interview-me/SKILL.md` since commit `a14962e`. A free acceptance test.

---

## Goals & Non-Goals

### Goals

- Detect claims **specified but never built**, code that **grew beyond the spec**, and decisions **silently reversed**.
- Ground every finding in `file:line` evidence, or drop it.
- Make accepted drift **stay accepted** — across runs, and across teammates.
- Offer a targeted re-interview that touches only the drifted coverage areas.
- Work on specs written before this feature existed, without requiring a re-interview first.

### Non-Goals

- **Judging code quality.** Drift is divergence from the spec, not whether the code is good.
- **Auto-fixing code.** `--verify` never edits source. The only files it may write are the spec, its state, and the cache.
- **Proving absence.** A `not-found` verdict means specific searches missed, and the report says so in those words.
- **Continuous or CI verification.** On-demand, human-in-the-loop audit only.

---

## Invocation & Dispatch

A new **dispatch rule 0** in SKILL.md, ahead of the GitHub-issue check (a bare `--verify` argument would otherwise be shape-matched as a path):

```
Determine input type (check in this order):

0. --verify <spec-path>        -> read VERIFY.md, run drift protocol   [NEW]
   --verify --full <spec-path> -> same, forcing a full scan            [NEW]
1. GitHub issue reference       -> gh issue view
2. File path                    -> Read
3. Free text                    -> verbal requirement
```

SKILL.md keeps only the rule and a one-line handoff. The full protocol lives in a new `skills/interview-me/VERIFY.md` resource file, read on demand — the same pattern `STYLE_PRESETS.md` already uses. Verify prose never loads into an interview context, and SKILL.md stays lean.

### Frontmatter changes (load-bearing, not cosmetic)

- `description` — must advertise the audit job. The skill router matches on this field; without it, `--verify` invocations may not route here at all.
- `argument-hint` — becomes `<file-path-or-requirement> | --verify <spec-path>`.
- `allowed-tools` — remove the duplicated `Artifact, Artifact` entry.

### Resume delegates rather than duplicating

SKILL.md's Resume step 2 ("Re-validate against current codebase") stops being an independent, unspecified mechanism and delegates into the same `VERIFY.md` protocol. One implementation, one behavior.

---

## The Baseline: claims, not prose

Because the existing `codebaseAnalysis` cannot support a diff, the specified view is a **claim table**.

Phase 1 and Phase 5 start persisting it for new specs. For every spec that predates this feature — and every greenfield spec, which by design has no codebase analysis at all — the first `--verify` run derives claims from spec prose and **backfills** them into the state file. The feature works on day one and sharpens with use.

```jsonc
"baseline": {
  "capturedAtCommit": "1feea3b",
  "derivedFrom": "spec-prose",          // or "phase-1-scan"
  "claims": [
    {
      "id": "C1",
      "type": "component",              // component | endpoint | data-model | decision | constraint
      "area": "Repo Structure",         // joins to coverageMap
      "quote": "the skill lives at interview-me/SKILL.md",
      "expectedPaths": ["interview-me/SKILL.md"],
      "searchTerms": ["interview-me", "SKILL.md"]
    }
  ]
}
```

Two properties are load-bearing:

- **`quote` is verbatim spec text.** Requiring a real quote is what stops an agent from inventing requirements the spec never made.
- **`area` is tagged at extraction time**, joined against `qaLog` (whose entries already carry an `area`). This makes "which coverage areas drifted" a lookup rather than an inference — which is the only thing that makes the short re-interview possible.

Claim IDs are stable and never renumbered on insert.

---

## Detection: two blind forks

An agent that has just read the spec is primed and cannot reliably notice what the spec **omits**. Since "code that grew beyond the spec" is half of what issue #4 asks for, the reverse direction gets its own agent that never sees the spec.

```
claim table ──► Fork A · primed ──► verdicts + evidence ─┐
                (verifies claims only, adds none)         ├──► diff
repo @ HEAD ──► Fork B · blind  ──► inventory ────────────┘
                (never sees the spec)
```

**Fork A** receives the claim table and is forbidden from adding claims. One verdict per claim:

| Verdict | Meaning | Required evidence |
|---|---|---|
| `implemented` | Claim satisfied in code | `file:line` |
| `partial` | Partially satisfied | `file:line` + what is missing |
| `contradicted` | Evidence the opposite decision was made | `file:line` |
| `not-found` | Searches returned nothing | the literal searches that missed |

**Fork B** inventories what actually exists — modules, endpoints, data models, config, top-level structure — and is never shown the spec. Subtracting the claim table from its inventory surfaces unspecified growth. A single agent doing both jobs anchors on the spec's vocabulary and systematically under-reports genuine omissions.

Both forks use `subagent_type: Explore` with `Read`, `Grep`, `Glob`, `Bash`, and return structured JSON — the same mechanism Phase 3's red-team pass already proves works.

### Renames are adjudicated by git, not by inference

Left alone, a two-fork subtract reports one file move **twice**: Fork A says `not-found`, Fork B reports an unmatched artifact. Relocations are the dominant false-positive class, and a report that is mostly noise gets used exactly once.

Before classification, the main agent asks git directly:

```
$ git diff --name-status -M 1feea3b..HEAD
R092  interview-me/SKILL.md  skills/interview-me/SKILL.md

claim C1 (not-found)  +  unmatched skills/interview-me/SKILL.md
  =  ONE finding: kind=relocated, severity=minor, similarity 92%
```

Git's similarity scoring is real evidence and is identical on every run, which also keeps the finding fingerprint stable.

**Fallback:** when there is no git, no reachable baseline commit, or a squashed history, the main agent correlates not-found claims against unmatched inventory by filename, symbol name, and content similarity. This is a model judgment and is labelled as one in the report.

---

## Classification

Two orthogonal axes. The issue proposed two buckets ("spec-violating vs. benign additions"), which has nowhere to put a claim like *"the README is the entire pitch"* — no code artifact, reported as unimplemented forever — and introduces a second severity system next to Phase 3's `critical | major | minor`.

| Kind | Trigger | Typical severity |
|---|---|---|
| `missing` | Claim `not-found`, no rename explains it | major |
| `relocated` | Matched to a git rename or confident correlation | minor |
| `exceeded` | Inventory artifact with no claim behind it | minor |
| `contradicted` | Evidence the opposite decision was made in code | major |
| `unverifiable` | Claim has no code artifact by nature — process, prose, intent | minor |

### Finding schema

```jsonc
{
  "id": "D3",
  "fp": "C7:contradicted:.claude-plugin/",     // stable fingerprint
  "kind": "contradicted",
  "severity": "major",
  "claimId": "C7",
  "area": "Repo Structure",
  "quote": "Minimal — match cache-audit",
  "evidence": ".claude-plugin/plugin.json:1, STYLE_PRESETS.md:1",
  "confidence": "needs-human",                 // or "confident"
  "searchesTried": []                          // required when kind = missing
}
```

`contradicted` is explicitly **best-effort**. Deciding that *"Minimal — match cache-audit"* was reversed the day `.claude-plugin/` appeared requires reasoning over the intent behind a one-line rationale; no grep detects it. These findings carry `confidence: "needs-human"`, are never auto-recorded, and are always adjudicated by an `AskUserQuestion`.

### The evidence rule is absolute

Every finding carries `file:line` evidence — or, for `missing`, the literal searches that returned nothing — **or it is dropped before the report is assembled.** This mirrors Phase 3's finding schema and is the only defense against plausible-but-wrong findings.

---

## Security Considerations

An interview-time hard block gates a *hypothesis*. A verify-time hard block confirms a *live gap in shipped code*, so it is strictly stricter.

```
finding ──► hard-block category? ──no──► normal triage
                    │
                   yes
                    ▼
         force critical ──► no batch-dismiss ──► follow-up writes blocked
```

When a finding lands in one of SKILL.md's six existing hard-block categories — PII without encryption or access controls, authn/authz bypass, injection surfaces, plaintext secrets, missing rate limiting on public endpoints, retention without a deletion path — then:

1. **Severity is forced to `critical`** regardless of kind.
2. **Batch-dismiss is disabled** for that finding.
3. **All follow-up writes are blocked** until every such finding is addressed or explicitly risk-accepted.
4. **Accepting requires a written rationale**, recorded in both the drift ledger and the Decisions Log.

"Accept" still exists — the risk is the user's to take — but the loudest failure mode must never be one keystroke from silence with no record of why.

**The report always prints in full.** Reading is always safe, and halting the scan on the first security hit would let a single false positive brick the feature.

---

## Reporting

Terminal first, so the follow-up flow is immediate and free.

```
DRIFT REPORT · spec-open-source-publish.md
baseline 1feea3b → HEAD  ·  11 claims  ·  3 findings  ·  incremental

⚠ major   contradicted  C7   "Minimal — match cache-audit"
                             .claude-plugin/, STYLE_PRESETS.md   [needs-human]
○ minor   relocated     C1   interview-me/ → skills/interview-me/   (R092)
○ minor   exceeded      —    .claude-plugin/marketplace.json

8 claims unchanged since last verify (skipped)

> Publish as a shareable Artifact?          [y/N]
> Post summary to Sorbh/interview-me#4?     [y/N]
```

Findings sort by severity, then kind. The header always states baseline commit, claim count, finding count, and whether the run was `incremental` or `full`.

Two existing state keys are reused rather than reinvented:

- **`previewUrl`** — a diagram-first Artifact drift report built from the existing Phase 4 machinery and `STYLE_PRESETS.md`.
- **`sourceIssue`** — lets Phase 6 post the summary back to the GitHub issue the spec came from.

Neither happens without asking.

---

## Follow-up Actions

### Accepting drift, and making it stick

Sequential IDs are useless as suppression keys: insert one finding and every later ID shifts, so run three re-litigates what was accepted in run two. Each finding is keyed by a **content fingerprint** over `claimId + kind + normalized evidence path`.

Acceptance writes in two places:

```jsonc
// machine filter — checked before anything is reported
"driftLedger": [
  {
    "fp": "C1:relocated:skills/interview-me/SKILL.md",
    "status": "accepted",                  // accepted | risk-accepted | acknowledged
    "acceptedAt": "2026-07-25",
    "rationale": null,                     // required when severity = critical
    "decisionId": "D11"
  }
]
```

```markdown
| D11 | Repo layout | skills/ subdirectory | plugin convention | Drift Accepted | 2026-07-25 |
```

- A **fingerprint match** is suppressed silently on later runs.
- A **fingerprint change** means the drift genuinely moved, so it is re-raised as new.
- The ledger is the machine filter; the log row is what a human reads six months later.

Skipped and batch-dismissed findings are logged as `acknowledged` with their severity preserved.

### The short re-interview rewrites the drifted sections

Because every claim carries its coverage `area`, the re-interview resets exactly those areas to `pending` and asks only about them. What it produces is the whole point — appending a decision row does not fix a wrong sentence:

```diff
  ## Repository Structure          <- rewritten in place
- interview-me/SKILL.md
+ skills/interview-me/SKILL.md

  ## Decisions Log                 <- appended
+ | D11 | Repo layout | skills/ subdirectory | ... | Drift Accepted | 2026-07-25 |

  coverageMap["Repo Structure"]:  pending -> done
```

Because this mutates prose a human wrote, **the rewrite is shown as a diff and confirmed before saving.** Sections that did not drift are never touched, which keeps the diff reviewable and preserves hand-edits — including the ~45 lines of marketing copy currently trailing the Decisions Log in `spec-open-source-publish.md`.

### Write safety

The report phase is **strictly read-only**. No `Write` or `Edit` call is permitted until the user explicitly picks a follow-up.

---

## Performance Considerations

Two full forked scans per run is the real cost, and it is paid whether or not anything drifted. The issue promises "minutes instead of a full session," but the re-interview was never the expensive part.

With `capturedAtCommit` and `lastVerifiedCommit` persisted, later runs scope themselves:

```
$ git diff --name-only 1feea3b..HEAD
→ 14 files changed

re-verify     3 of 11 claims  (evidence files touched)
skip          8 claims        (implemented, untouched)
re-inventory  14 paths, merged into the cached inventory
```

One subtlety keeps this honest: **Fork A cannot simply scan changed files**, because a claim that was never implemented has no file to appear in a diff. What is safely skippable is re-verifying claims that came back `implemented` last run whose evidence files are untouched since. Everything else is re-verified.

A **full scan is forced automatically** when:

- the working directory is not a git repository,
- the baseline commit is unreachable (rebase, squash, shallow clone),
- the spec file changed since the last verify,
- or the cache is absent or malformed.

`--verify --full` forces it on demand.

**Early exit:** if fewer than 20% of claims turn up any evidence, the run reports *"this spec appears unimplemented"* and stops. Enumerating a wall of violations for a spec nobody has started is worse than useless.

---

## Data Model: state file split & migration

Today's `.gitignore` hides `spec-*.md` and `.*.interview-state.json`, so a teammate who clones inherits neither the spec nor a single accepted-drift decision — they re-litigate all of it. That directly undercuts the issue's stated *"gives teams a reason to return to it."*

The state file splits by **lifetime and audience**:

| File | Tracked | Contents |
|---|---|---|
| `.<spec-name>.interview.json` | **yes** | `claims`, `qaLog`, `coverageMap`, `driftLedger`, `capturedAtCommit`, `previewUrl`, `sourceIssue`, `redTeamStatus`, `redTeamFindings`, `feedbackRounds` |
| `.<spec-name>.verify-cache.json` | no | `inventory`, per-claim `evidencePaths`, `lastVerifiedCommit`, verdict cache |

```diff
  # .gitignore
- spec-*.md
- .*.interview-state.json
+ .*.verify-cache.json
  .preview-*.html
```

Committing the whole state file unchanged would have been simpler, but every run dirties it with cache churn and absolute paths — noisy diffs and merge conflicts on a file nobody reads. Splitting keeps the tracked half small, human-meaningful, and stable between runs.

### Migration Strategy

`--verify` and resume both **read either filename**. On the first run against a legacy `.<spec-name>.interview-state.json`:

1. Durable keys are written to the new tracked `.interview.json`.
2. Cache-shaped keys are written to the new ignored `.verify-cache.json`.
3. The legacy file is **left in place untouched** — no destructive migration.

Note that the one real state file in this repo predates `previewUrl`, `sourceIssue`, `feedbackRounds`, `redTeamStatus`, and `redTeamFindings` despite SKILL.md documenting all five. State files are never migrated today and go stale silently; read-both is the minimum defense.

---

## Decisions Log normalization (prerequisite)

The log has no stable schema to write into. Three documents disagree:

| Source of truth | Columns today |
|---|---|
| `SKILL.md:227` | mandates a **Source** column (Interview / Red Team) |
| `spec-open-source-publish.md:149` | `# \| Topic \| Decision \| Rationale` — no Source |
| `STYLE_PRESETS.md:204` | `# \| Topic \| Decision \| Rationale` — no Source |

The generator demonstrably fails to emit the column its own instructions require, so `--verify` would be building on a column that does not exist. One schema is pinned across all three files:

```
| ID | Topic | Decision | Rationale | Source | Date |

Source ∈ { Interview, Red Team, Drift Accepted }
ID is stable — never renumbered on insert
```

### The two fixed sections

This declares the one exception to SKILL.md:213's *"Do NOT use a fixed template."* Exactly two sections become a parseable contract:

- `## Decisions Log`
- `## Dependency Graph & Implementation Order`

Every other section stays dynamic, as designed.

Parsers must be **defensive about content after the last recognized section** — the shipped spec has pasted marketing copy trailing the Decisions Log, so append logic cannot assume the log is last in file.

> Shipping this normalization also unblocks issue #5 (generate ADRs from the Decisions Log), which hits the identical wall. It lands in milestone P1 and can ship on its own, ahead of any drift detection.

---

## Edge Cases

| Case | Behavior |
|---|---|
| No state file at all | Derive claims from prose, backfill a new tracked state file, warn that this run has no baseline commit and is therefore a full scan |
| Greenfield spec (no `codebaseAnalysis` by design) | Same as above. Greenfield specs are the most likely to drift, so they are supported rather than rejected |
| Spec never implemented | Under 20% evidence → report "appears unimplemented" and stop |
| Baseline commit unreachable (rebase, squash, shallow clone) | Full scan, correlation-based rename detection, stated in the report header |
| Not a git repository | Full scan every run, correlation-only renames, no incremental mode |
| Tests, mocks, examples, dead code matching a claim | Fork A reports the path; the report marks non-production evidence so a fixture is not mistaken for an implementation |
| Spec edited since last verify | Cache invalidated, claims re-extracted, full scan forced |
| Finding returns after acceptance | Fingerprint changed → the drift moved → correctly re-raised as new, not suppressed |
| Multiple specs in one repo | One `--verify` invocation targets exactly one spec; no auto-discovery |
| Security finding present | Report prints in full; follow-up writes blocked until addressed or risk-accepted with rationale |

---

## Testing Strategy

The repo has no test harness (markdown prompts, not code), so verification is behavioral and dogfooded:

1. **The free acceptance test.** Run `--verify spec-open-source-publish.md` against this repo. It must produce exactly one `relocated` finding for `interview-me/SKILL.md → skills/interview-me/SKILL.md` — **not** a `missing` plus an `exceeded` pair. This single case validates git rename reconciliation, the evidence rule, and de-duplication together.
2. **Contradiction detection.** The same run should surface Decision #3 ("Minimal — match cache-audit") as `contradicted` with `confidence: needs-human`, given `.claude-plugin/` and `STYLE_PRESETS.md` now exist.
3. **Idempotence.** Accept both findings, re-run. The report must come back clean, with both suppressed by fingerprint.
4. **Fingerprint invalidation.** Move `SKILL.md` again, re-run. The `relocated` finding must re-raise rather than stay suppressed.
5. **Legacy state read.** Confirm the run reads the existing `.spec-open-source-publish.interview-state.json`, backfills claims, writes both new files, and leaves the legacy file untouched.
6. **Unimplemented bail-out.** Point `--verify` at a spec for an unstarted feature and confirm it stops instead of enumerating.

---

## Packaging

- **New file** `skills/interview-me/VERIFY.md`. README's manual-install path gains a third `curl` line beside `SKILL.md` and `STYLE_PRESETS.md` — without it, manual installers get a skill that dispatches into a missing file.
- **README usage block** gains the `--verify` invocation form.
- **Version bump:** `plugin.json` 1.5.0 → **1.6.0**; `marketplace.json` 1.4.0 → **1.6.0**, closing the drift left by commit `1feea3b`, which bumped only one of the two.
- **SKILL.md frontmatter:** `description` advertises the audit mode, `argument-hint` gains `--verify`, duplicated `Artifact` entry removed from `allowed-tools`.

---

## Risks

| Risk | Mitigation |
|---|---|
| **False positives dominate.** On a real codebase, most `not-found` findings are renames or relocations | Git rename adjudication before classification; correlation fallback; evidence rule drops unsupported findings |
| **Non-determinism across runs.** Two runs on an unchanged repo produce different wording and different finding sets | Content fingerprints, not sequence IDs; claims backfilled once and reused; git-derived evidence is identical every run |
| **Cost.** Two forked scans per run, paid even when nothing drifted | Incremental scoping via `capturedAtCommit`/`lastVerifiedCommit`; inventory and verdict caching |
| **Untracked baseline.** The spec and ledger never travel with the repo | State file split; the durable half becomes tracked |
| **`contradicted` is inference, not detection.** No grep proves intent was reversed | `confidence: needs-human`, never auto-recorded, always adjudicated by `AskUserQuestion` |
| **Prose claims with no artifact** reported as unimplemented forever | The `unverifiable` kind names them explicitly |
| **Mode identity conflict.** The skill is an interviewer; `--verify` is report-first and may ask zero questions | Protocol isolated in `VERIFY.md`; `description` frontmatter updated so routing works |
| **Security drift silently accepted** | Hard-block escalation: forced critical, no batch-dismiss, writes blocked, written rationale required |

---

## Decisions Log

| ID | Topic | Decision | Rationale | Source | Date |
|----|-------|----------|-----------|--------|------|
| D1 | Baseline source | Hybrid with backfill | Existing `codebaseAnalysis` is five unstructured strings; prose extraction works on day one, backfill makes run two deterministic | Interview | 2026-07-25 |
| D2 | Surface | Separate `VERIFY.md` resource file | Mirrors the `STYLE_PRESETS.md` pattern; keeps SKILL.md lean and verify prose out of interview context | Interview | 2026-07-25 |
| D3 | Fork design | Two blind forks, opposite directions | An agent primed on the spec cannot reliably notice what the spec omits; priming prevented structurally, not by instruction | Interview | 2026-07-25 |
| D4 | Rename handling | Git `diff --name-status -M`, correlation fallback | Git similarity scoring is real evidence and identical every run, which also stabilizes fingerprints | Interview | 2026-07-25 |
| D5 | Classification | Kind + severity, reusing Phase 3 vocabulary | Avoids a second severity system; names the `unverifiable` class instead of force-fitting it | Interview | 2026-07-25 |
| D6 | Evidence rule | No `file:line` (or the exact failed searches) → dropped | Mirrors the red-team finding schema; the only defense against plausible-but-wrong findings | Interview | 2026-07-25 |
| D7 | Decisions Log schema | Normalize in this spec: ID, Topic, Decision, Rationale, Source, Date | Three documents disagree today and the mandated Source column is never emitted; unblocks issue #5 | Interview | 2026-07-25 |
| D8 | Fixed sections | Decisions Log and Dependency Graph & Implementation Order become a parseable contract | Narrowest possible exception to "do NOT use a fixed template"; everything else stays dynamic | Interview | 2026-07-25 |
| D9 | Idempotence | Fingerprint ledger in state + Drift Accepted row in the log | Sequential IDs shift on insert; ledger is the machine filter, the log row is the human audit trail | Interview | 2026-07-25 |
| D10 | Re-interview output | Rewrite drifted sections in place, diff-previewed before saving | Appending a decision row does not fix a wrong sentence; the spec becoming true again is the point | Interview | 2026-07-25 |
| D11 | Area mapping | Claims carry `area`, tagged at extraction from `qaLog` | Makes "which areas drifted" a lookup, not an inference. Asserted, unchallenged | Interview | 2026-07-25 |
| D12 | Write safety | Report phase is strictly read-only | No Write or Edit until a follow-up is explicitly chosen. Asserted, unchallenged | Interview | 2026-07-25 |
| D13 | Security composition | Escalate to critical, disable batch-dismiss, block follow-up writes; accept requires written rationale | Verify-time findings are confirmed live gaps, not hypotheses — strictly stricter than the interview-time block | Interview | 2026-07-25 |
| D14 | Reporting surface | Terminal first; Artifact and issue comment both opt-in | Immediate and zero-cost follow-up flow; reuses `previewUrl` and `sourceIssue` rather than reinventing them | Interview | 2026-07-25 |
| D15 | Scan scope | Incremental by default, automatic full fallback, `--verify --full` escape hatch | Two full forked scans per run dominate cost; a rarely-run audit cannot keep a spec honest | Interview | 2026-07-25 |
| D16 | Unimplemented bail-out | Under 20% claim evidence → report and stop | A wall of violations for an unstarted spec is worse than useless. Asserted, unchallenged | Interview | 2026-07-25 |
| D17 | Portability | Track spec + `.interview.json`; ignore `.verify-cache.json` | Teammates must inherit accepted drift, but nobody should diff a cache blob | Interview | 2026-07-25 |
| D18 | Resume integration | SKILL.md resume step 2 delegates into `VERIFY.md` | "Re-validate against current codebase" already claimed this job; two mechanisms would diverge. Asserted, unchallenged | Interview | 2026-07-25 |
| D19 | Spec split | One spec, three phased milestones | Coverage reached 10 areas, past the auto-split threshold — but three files would duplicate the finding, state, and log schemas and drift apart | Interview | 2026-07-25 |

**Red-team pass:** skipped by choice before spec generation (`redTeamStatus: "skipped"`).

---

## Dependency Graph & Implementation Order

```
P1 · FOUNDATIONS              P2 · DETECTION                 P3 · WRITES

Decisions Log schema ──────►  Claim extraction ──────────►  Drift ledger
        │
        └─(unblocks)─► issue #5 · ADR export

Structured baseline ───────►  Two-fork scan + git ───────►  Drift ledger

State file split ──────────►  Classify + report ─────────►  Re-interview writes
```

Build left to right. **P1 ships standalone and is independently useful.** **P2 ends at a working read-only audit** — usable without any of P3.

### P1 — Foundations

1. **Normalize the Decisions Log.** Pin `ID | Topic | Decision | Rationale | Source | Date` across SKILL.md, STYLE_PRESETS.md, and the generator instructions. Declare the two fixed sections. Ships alone; unblocks issue #5.
2. **Persist a structured baseline.** Phase 1 and Phase 5 write `baseline.claims[]` with `capturedAtCommit`, replacing the improvised `codebaseAnalysis` strings.
3. **Split and migrate the state file.** Tracked `.interview.json` plus ignored `.verify-cache.json`; read-both, write-new migration; `.gitignore` updated.

### P2 — Detection (read-only audit)

4. **Dispatch rule 0 and the `VERIFY.md` skeleton.** Flag parsing ahead of the issue check, frontmatter updates, README curl line, version bump in both plugin files.
5. **Claim extraction with prose backfill.** Verbatim quotes, typed claims, area tags joined from `qaLog`; derived claims written back to state.
6. **Two-fork scan and git rename reconciliation.** Fork A verdicts with evidence, blind Fork B inventory, `git diff -M` pass, correlation fallback.
7. **Classification, security escalation, terminal report.** Kind plus severity, evidence rule enforced, hard-block escalation, unimplemented bail-out. **End of the read-only milestone.**

### P3 — Follow-up writes

8. **Fingerprint ledger and accept flow.** Suppression across runs, Drift Accepted rows, written rationale required for security findings.
9. **Targeted re-interview and section rewrite.** Reset drifted areas, re-ask only those, diff-preview the rewrite, then opt-in Artifact and issue comment.
