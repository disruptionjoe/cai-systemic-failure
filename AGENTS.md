# CAI Systemic Failure Agent Instructions

This public repository owns the evidence-bearing Failure Topology, prior art,
source-preserving synthesis, inquiry formation, and owner routing. It does not
own CAI strategy, other repositories' claims, interventions, participation, or
field operations.

Load `GOVERNANCE.md`, `STATUS.md`, `ROADMAP.md`, and `LANES.yaml` before work.
For CapacityOS routing, load `../../private/system-operations/stewards/README.md`.
A direct mount remains sufficient for state interpretation and explicitly
human-directed non-System work. System may narrow local authority and never
broaden it.

Only public, licensed, safely shareable, or synthetic material belongs here.
Claims keep source provenance, counterevidence, alternatives, falsifiers, and
explicit status. Human or field research, sensitive data, consequential action,
accounts, posting, sending, spending, and deployment are closed.

CapacityOS writes follow the central claim and envelope rules in the System
Execution Boundary below. Never discard user work.

## Purpose, Passion, and Practice

- **Purpose:** Make systemic failure legible without manufacturing certainty,
  turning credible signals, evidence, prior art, and contradiction into
  source-preserving models and answerable inquiries.
- **Passion:** Test whether agents can help people see complex systemic failure
  clearly enough to respond without collapsing complexity into blame,
  ideology, or false certainty.
- **Practice:** Map contested systems, preserve evidence and contradiction,
  form the right questions, and route action without acting from premature
  certainty.

## Current Research Priority

Prioritize recognizable current and historical failure cases over further
synthetic control-surface elaboration. The main research job is to determine
when an apparent fluke is an instance of a recurring systemic pattern, why the
pattern recurs, and at what scales it appears.

Use provisional lenses rather than a universal taxonomy: information spread
and correction; resource control and allocation; authority, delegation, and
decision weighting; coercive or material power; participation and standing;
scale, recursion, and centralization; and feedback, enforcement, recovery, and
adaptation. Prefer one source-backed bounded case, cross-case comparison, or
pattern hypothesis that can produce an answerable Mechanism Design inquiry.
Use a synthetic fixture only when it discriminates a named uncertainty raised
by real evidence. Do not extend the current review-chain schema or its test
matrix merely to keep automation active.

## Local-Model Launch Eligibility

Prompt hashes are immutable provenance for receipts, replay, and like-content
comparison. They are not launch eligibility, lineage lifecycle, or scheduling
authority, and a new hash never resets family history.

Retiring a weak lineage closes only that family. It frees the reusable packet
slot for the next highest-value work selected from the repository's complete
purpose and current state. Frontier Stewardship must refill every completed
slot with a simpler, materially different successor before close; a family-
local continuation or evidence gate cannot block unrelated successor work.

Declining local-output quality is evidence to simplify, diversify, or
reprioritize the next prompt, not a reason to turn off local capacity. Disable
or unload a host job only for an exact safety, authority, machine-health, or
owner-wide repository blocker that prevents all separable successor work. A
temporary unload used to prevent rerunning stale bytes is containment only and
must carry the exact wake to refill the slot and restore its job. Before
treating a slot as active, verify both an eligible current prompt and actual
host launcher state.

## System Execution Boundary

This repository owns its purpose, governance, authoritative work and Lane
state, domain methods, code and artifacts, evidence, validation, and acceptance
decisions. Those surfaces are repository state; System execution does not copy
or overrule their truth.

A governed CapacityOS execution starts from the Brain or CapacityOS entrypoint.
System Runtime owns its complete execution envelope, working Run Plan,
lifecycle trace, central owner claim, receipt, execution history, and transport
under `repos/private/system-runtime/`. Before the first owner write, validate
the closed envelope and acquire the owner key through
`repository-execution-claim.sh`; hold it through owner commit and push
verification, then release it before final Runtime integration.

A direct repository mount may inspect state or perform explicitly
human-directed non-System work under this repository's governance. It is not a
governed CapacityOS Run and must not create repository-local CapacityOS plans,
receipts, claims, or execution memory. Runtime records execution and returns a
result to the named owner; it cannot decide domain truth, method validity, or
acceptance.

Pre-cutover execution-like files retained in this repository are frozen domain
or publication evidence only when listed by checksum in the Runtime migration
manifest. New or changed CapacityOS execution records belong in Runtime.

## Git workflow (shared, v1)
Canonical: system-canon#contracts/execution/git-workflow.md. This block is
identical in every repo. Repo-specific rules go only in "Repo override".

- `main` on GitHub is the single source of truth. Start from a fresh
  `origin/main`; push when you finish. Never leave work only on a machine.
- Roles. Claude Code (Mac or cloud) executes. Chat sessions read freely and
  write nothing, unless Joe says "make this change here": make exactly that
  change, then return to read-only. Other findings go in a markdown
  directive box for Claude Code.
- Mac: commit directly to `main` (a fresh worktree from `origin/main` is
  fine) and push non-force.
- Cloud (interactive sessions): work on your own branch if useful, then merge
  onto a fresh `origin/main` and push `main` non-force yourself; delete the
  branch when done. No pull request or review is required (Joe, 2026-12-13).
- Unattended scheduled runs write only from the Mac launcher (see
  system-runtime `kernel/automation/shared-rules.md`).
- Agents may commit, push and merge to `main` without approval, after every
  coherent change. This is versioning, not publishing. CapacityOS governance
  still applies: owner claims, session-sync, approval stops and
  external-action gates.
- Before pushing `main`: fetch. If `main` moved, put your work on top
  locally. Clean → push. Same-line conflict → stop, push your work to
  `conflict/<topic>`, and tell Joe what conflicts, what each side wanted,
  and your recommendation.
- Never force-push. Never rewrite `main`'s history.
- Commit messages: an imperative summary naming the card (`WI-123: …`).
  Commits made from a cloud session add the trailer `Surface: cloud`.
- At session end, remove the branches and worktrees you created. Anything
  left is named with its owner and reason.

## Repo override
None. A card that needs different rules for this repo writes them here, with
the card ID and reason. This section wins for this repo only.

