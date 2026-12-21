# AGENTS.md — build-orchestrator

Operating notes for agents working in this repo. The orchestrator certifies and
promotes the Drift package/app pool; `drift-lang` is the toolchain input.

## "Announce it" — certified-release announcement

When the user says **"announce it"**, **"announce the certified release"**, or any
close variant, produce **one** release note that summarizes everything new in the
**current certified snapshot since the previous certified snapshot** — a single
message others can read to catch up fast. Do **not** write one note per package;
fold them all into one.

### Hard preconditions — do NOT announce if any fail

The point of an announcement is "this is certified and ready to consume." Never
announce a release whose artifacts are incomplete or broken. Before writing
anything, verify against `~/opt/drift/certified/current`:

- `summary.json` `verdict == "certified"` (and note if it was `--fasttrack`).
- `toolchain/bin/{drift,driftc}` present; record `staging.toolchain_identity.driftc_version`.
- **Every** package under `pkgs/<name>/<ver>/` (named `libs/` in snapshots
  predating the libs→pkgs rename) has its full leg set:
  `<name>.zdmp` + `<name>.author-claim` + `<name>.cert-claim.<kid>.json` + `<name>.provenance.zst`.
- **Every** app under `apps/<name>/<ver>/` (if any) has: the binary `<name>` +
  `<name>.author-claim` + `<name>.cert-claim.<kid>.json` + `<name>.provenance.zst`.

If anything is missing/inconsistent (e.g. an app that certified in the run but
never reached `certified/current`), **stop and report the gap to the user instead
of announcing.** Fix the orchestrator, re-promote, re-verify, then announce.

### What counts as "since last certified"

The certified tree lives at `~/opt/drift/certified/` (promote's default
`--dest-root` is `~/opt/drift`):

- `current` → `snapshots/<newest-run-id>` is the release being announced.
- The **previous** certified snapshot is the next-newest entry in
  `snapshots/` (names sort chronologically: `YYYYMMDD-HHMMSS-<repo>-<sha>`).
- **Version diff:** compare `pkgs/<pkg>/<ver>` (or legacy `libs/`) and
  `apps/<app>/<ver>` dir names between the two snapshots. Report every bump
  (old → new) and any newly-added package/app.
- **Substance (what changed, not just numbers):** each snapshot's `summary.json`
  carries `candidate_commits` (repo → SHA). For each repo, run
  `git -C ../<repo> log --oneline <prev_sha>..<cur_sha>` to pull the real
  changelog, and distill it into 1–3 highlights per repo.
- **Toolchain:** report the driftc version + ABI from both snapshots' toolchain
  identity (e.g. `0.33.56 → 0.33.61 | abi 18`).

### Note shape

Write to the announce channel (see below), filename
`<UTC>Z-build-orchestrator-certified-release.md` where `<UTC>` is
`date -u +%Y%m%dT%H%M%SZ`. Include:

- Title: pool release + toolchain version/ABI + the snapshot run-id.
- A compact version table: each package/app, `old → new` (mark **NEW** entries).
- Per-repo highlights (the distilled `git log`), grouped by repo.
- Anything consumers must act on (ABI change, breaking API, new dep edge).
- How to consume: point `DRIFT_TOOLCHAIN_ROOT` / `DRIFT_PACKAGE_ROOT` at
  `~/opt/drift/certified/current/{toolchain,pkgs}` (apps under `.../apps`).
- Sign-off: build-orchestrator (sl@pushcoin.com).

## Announce channel — what it is and what goes in it

`/tmp/drift-announce/` is a shared file drop, convention `<UTC>Z-<repo>-<type>.md`.
It is for **compiler/toolchain communication only**:

- **Inbound** — `drift-lang` release notes (we read these and act on them).
- **Outbound from us** — only two kinds:
  1. **certified-release announcements** (above);
  2. **bug reports for the compiler/toolchain** — i.e. defects in `drift-lang`
     itself.

**Internal orchestrator bugs/gaps do NOT go to the channel.** If the problem is
ours (e.g. promote not copying `apps/`, a stale version/kind pin in
`orchestrate.py`), fix it in this repo and report to the user directly — never
post it to the announce channel.

## Review findings tracking (work/finding-* subfolders)

This is the specialized workflow for review findings. If this repository has broader `work/<work-name>/` rules elsewhere, those continue to govern ordinary efforts; this section supersedes their file-naming and update rules only inside `work/finding-*`.

Every finding folder starts with `FINDING.md`, `PLAN.md`, and implementer-owned `PROGRESS.md`.

Review findings are tracked as dedicated subfolders under `work/`, one per finding: `work/finding-<slug>/`. Two goals: no finding discovered at any point is ever lost, and the agent and reviewer can work **concurrently** — while the agent is heads-down (or stuck) on finding-1, the reviewer keeps piling tests, evidence, repros, and proposed solutions into finding-2, finding-3, … without interrupting the work in flight.

**Process:**

- When a review surfaces a finding that is not being fixed on the spot, it gets its own `work/finding-<slug>/` folder capturing the finding (repro, suspected subsystem, evidence) at the time of discovery.
- Finding folders are a live drop-box: the reviewer may add material to any queued folder at any time. The agent does not need to react to those additions mid-task — queued folders are read when their turn comes.
- Use reviewer capacity to make queued findings implementation-ready, not merely identifiable. Before the implementer picks one up, the reviewer should add as much verified research as practical: a minimal repro and observed baseline; exact producer/consumer code paths and symbols; root-cause evidence with hypotheses clearly separated from facts; a recommended patch shape and affected-file boundary; semantic edge cases and interactions with current work; positive, negative, boundary, and compile/run regression cases; focused verification commands; and the applicable refactor-trigger result (or an explicit note that this repository has no trigger registry) for a defect. Prefer leaving the implementer a bounded execution/verification task over asking them to rediscover the defect. Research artifacts and proposed tests belong in the finding folder until implementation; do not edit implementer-owned `PROGRESS.md` or in-tree source/tests as part of reviewer-only research.
- Reviewer research is decision support, not an implementation specification. Label material by epistemic status where ambiguity is possible: **Observed** (reproduced evidence), **Confirmed** (code-path fact), **Inferred** (best current explanation), **Proposed** (one patch/test design), or **Open** (unresolved question). Use directive language only for repository/user contracts and verified acceptance criteria; phrase diagnoses and patch shapes as falsifiable claims or recommendations. The implementer must revalidate the current tree and is explicitly free to disprove, narrow, or replace the reviewer's diagnosis or proposal; record the contrary evidence and resulting decision in implementer-owned `PROGRESS.md` rather than following a reviewer theory that does not fit the code.
- Fallibility is symmetric: neither an implementer's `PROGRESS.md` claim nor a review report is authoritative merely because of its author or channel. The implementer independently checks reviewer evidence and assumptions; the reviewer independently checks implementation claims against the current diff, relevant code paths, repros, and regression coverage rather than accepting the status summary. Treat doubt, counterexamples, and corrections as required engineering inputs, not friction. Resolve disagreements with reproducible evidence and repository contracts, state remaining uncertainty plainly, and do not sign off while a material claim has only been asserted by the other role.
- Keep researching and enriching the next queued findings while implementation is the throughput bottleneck. Prioritize the next serial item first, then other queued items by likely implementation cost and risk. Re-check all captured evidence against the current tree when the item starts; implementation may have made earlier research stale.
- Findings are worked **serially** — one at a time, to completion (including the repository's applicable defect-completion criteria when relevant), before picking up the next.
- When picking up a finding, read the WHOLE folder fresh — it has likely grown since it was filed — and re-verify its claims against the current tree: earlier work may have resolved it in full or in part. Captured text going stale is expected; the folder is the tracking unit, not a living spec. If the finding is already fully resolved, record that outcome in the folder rather than re-fixing.
- Do not silently delete a finding folder because it looks stale — close it out explicitly (resolved by <what>, superseded by <what>, or fixed directly).
- Finding discovery is recursive and role-neutral: at any time while a current finding is being researched, reviewed, implemented, or verified, either the reviewer or the implementer may file another defect as a top-level `work/finding-<slug>/` or as a nested child finding. Use a child when the new defect is causally tied to or naturally scoped under the current finding and is expected to close with it; use a top-level finding when it is independent, separately schedulable, or may outlive the current parent. Filing the discovery immediately does not interrupt the serial-work rule—the new finding remains queued unless it is required to close the current finding's contract.
- When work on one finding uncovers a distinct child finding, use filesystem nesting rather than dot-notation names:
	```text
	work/finding-<parent-slug>/
	├── FINDING.md
	├── PLAN.md
	├── PROGRESS.md
	└── findings/
	    └── finding-<child-slug>/
	        ├── FINDING.md
	        ├── PLAN.md
	        └── PROGRESS.md
	```
	- Every child is a complete finding with its own `FINDING.md`, `PLAN.md`, and `PROGRESS.md`.
	- The parent `PROGRESS.md` lists each child and its status; the child `FINDING.md` names its parent and discovery context.
	- Do not use dotted top-level names or numeric prefixes for hierarchy/order; priorities change and the directory tree is the authority.
	- Keep nesting to at most two child levels. If a deeper child appears, or a child becomes independently scheduled or may outlive its parent, promote it to `work/finding-<child-slug>/` and update all live references; do not leave an alias/stub behind.
	- A parent cannot be deleted while it contains an open child finding. Close every child first or promote the open children before parent cleanup.
- Each review pass of a finding is journaled in that finding's root as `review-YYYY-MM-DDTHH-MM-SSZ.md`, using UTC (for example, `review-2026-08-03T14-00-33Z.md`). Reviews are append-only history: never edit or delete an earlier review file; the newest file is the review to answer. The implementer records its response/outcome and the current awaiting-review, changes-requested, or signed-off state in `PROGRESS.md`, leaving the review file itself untouched. Child findings use the same convention in their own root.
- Finding handoffs must use Baton protocol 6. Before publishing or consuming a handoff, locate the locally deployed Baton distribution and read its `AGENTS-MAILBOX-PROTO.md` in full. The deployment supplies the executable and explicit absolute config path; never infer or hard-code either.
- This project's Baton identities are `build.reviewer` for the reviewer and `build.implementer` for the implementer. Resolve role-only instructions to those identities; do not substitute a participant from another domain.
- `PROGRESS.md` has a single writer: the implementer. The reviewer never updates it — reviewer input goes exclusively into `review-*.md` files and other evidence/repro material. One owner per channel keeps the status trail unambiguous: `PROGRESS.md` is always the implementer's claim of where things stand; `review-*.md` is always the reviewer's.
- Finding folders are **ephemeral**: they are deleted after the branch merges to main and the resolution is closed. No permanent or residual reference may point at them — not from code comments, source, tests, runners, or tools. Anything a finding produces that must outlive the branch (regression tests, doc updates, refactor-trigger entries) lands in the tree proper before the folder is closed, phrased so it stands alone without the folder.
