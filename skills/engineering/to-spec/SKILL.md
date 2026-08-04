---
name: to-spec
description: Synthesize the current conversation into a spec issue and a reviewable ADR/plan merge request, then stop until that planning MR is merged.
disable-model-invocation: true
---

# To Spec

Turn the current conversation and codebase understanding into two linked planning artifacts:

1. a **spec issue** in the configured issue tracker; and
2. a docs-only **planning MR** containing the ADR and implementation plan.

Do not interview the user again. Synthesize what is already settled. If a material product or architecture decision is still unresolved, return to `/grill-with-docs` instead of inventing an answer.

The issue tracker and repository conventions should have been configured by `/setup-matt-pocock-skills`. Read `AGENTS.md`, `CONTEXT.md` / `CONTEXT-MAP.md`, relevant ADRs, tracker guidance, and the current Git state before writing.

## 1. Establish the planning base

Fetch the final target branch and record its current remote SHA. Protect existing dirty work:

- use an existing clean planning worktree when it belongs to this spec;
- otherwise create a clean sibling worktree and planning branch from the latest final base;
- do not mix implementation code, unrelated edits, or another plan into this MR.

The planning MR will target the final branch directly. It is not stacked on an implementation branch.

## 2. Confirm the testing seam

Find the highest existing seam that can prove the user-visible behavior. Prefer one existing seam over several new seams. Record:

- the observable behavior the seam proves;
- prior art in the repository;
- any necessary new seam and why an existing seam cannot cover it.

If the testing seam would change a public contract or materially alter validation cost and the conversation did not settle it, stop and return that decision to `/grill-with-docs`.

When the request includes a product mockup, screenshot, or other explicit interaction reference, add a compact **Product Contract** to the plan: `ID | observable behavior | default/interaction state | authoritative source or fallback | acceptance evidence`. Include only differences that affect implementation or acceptance. If a data-derived surface has no authoritative source, return to `/grill-with-docs`; do not approve an inferred substitute.

## 3. Run the complexity gate

Before publishing, compare the proposed design with the smallest viable change supported by the current codebase.

Account for every proposed new module, abstraction, service, persisted state, schema/API contract, configuration surface, background process, migration, and operational dependency. Keep an item only when a user story, acceptance behavior, architectural constraint, or testing seam requires it.

The review must answer:

- What existing behavior and seams can be reused?
- What is the smallest design that satisfies the agreed scope?
- Why is each remaining source of complexity necessary now?
- Which speculative flexibility, adjacent refactor, or future use case was removed?
- What simpler alternative was considered, and why is it insufficient?
- What is the resulting blast radius and operational burden?

The gate must also verify every universal or invariant claim the plan makes ("no capability change", "unchanged", "all", "only"):

- enumerate the claim's quantifier domain mechanically — for UI/plan changes spanning projections, that is every projection (desktop / mobile / …) × operation surface — and check each cell before/after, especially cells produced by *combining* individually reasonable statements;
- read the existing test files the change will touch; their assertions are a ready-made invariant checklist to compare against, not something to discover at review time;
- anchor each claim with evidence (code path, test assertion, or contract document line). A claim without an anchor is unverified: remove it or downgrade it to an open question — it cannot support a `pass`;
- when the plan contains implementation steps/slices, cross-check each step's goal against its declared file list: every action in a step's goal must have its production site (the file where that behavior actually lives) listed in that step's slice. Dependency declarations are claims too — steps whose slices touch the same file must not claim independence or arbitrary merge order;
- before introducing any user-visible group or concept name, check the project's domain glossary (`CONTEXT.md` or equivalent). If a matching entry exists, reuse its term — a new name for an existing concept is a parallel source of truth.

Produce one verdict:

- `pass` — the plan is the smallest credible design;
- `simplify` — remove unnecessary complexity, then rerun this gate before publishing;
- `return-to-grill` — a user decision or architectural trade-off remains unresolved.

Only `pass` may proceed to publication.

## 4. Create the spec issue

Publish the spec to the configured issue tracker using the template below. Keep one source of truth per concern:

- the issue owns the user problem, behavior, and scope;
- the ADR owns the architectural decision and trade-off;
- the plan owns implementation direction, complexity evidence, and testing seam.

Do not apply `ready-for-agent`. If the tracker has a human-review role, use it while the planning MR awaits review; otherwise leave the issue unready.

### Issue title gate

The issue title must remain understandable outside its planning chain. It names the user problem or intended outcome; it does not encode the artifact role, revision, delivery order, or dependency graph.

- Follow explicit repository or tracker title conventions first, then check recent comparable issues for the current vocabulary.
- Without a repository-specific format, use `<stable domain>: <user problem or intended outcome>`. Use the repository's normal language and glossary terms.
- Do not prefix the title with `Spec`, `T1`, `T2a`, `T4b`, `Rev 3`, a parent issue number, or a planning phase. Put artifact role, revision, parent links, and review state in labels or the issue body.
- Do not copy an implementation plan or MR title. Avoid file paths, class names, proposed solution details, and blocker references unless they are themselves the user-facing subject.
- Read the title by itself before publishing: a maintainer should understand what area is affected and what problem or outcome the issue owns without opening its parent or description.

<spec-template>

## Problem Statement

The problem from the user's perspective.

## Solution

The smallest user-visible solution that passed the complexity gate.

## User Stories

A complete, non-duplicative numbered list:

1. As an <actor>, I want <behavior>, so that <benefit>.

## Implementation Constraints

Only constraints that affect user-visible scope or acceptance. Link the ADR and plan after opening the planning MR instead of copying their contents here.

## Complexity Review

- Verdict: `pass`
- Simplest viable design: <one-sentence summary>
- Evidence: <plan link, added after the planning MR opens>

## Testing Decisions

The observable testing seam, repository prior art, and the behavior it proves.

## Out of Scope

Explicit exclusions that keep the plan bounded.

## Further Notes

Only information that materially affects review or delivery.

</spec-template>

## 5. Write the ADR and plan

In the planning branch:

- create or update the relevant ADR under the repository's configured ADR location;
- write the implementation plan under the repository's plan convention, defaulting to `docs/plan/<feature-slug>.md`;
- link both documents to the spec issue and cross-reference the ADR from the plan.

The planning MR must contain the plan and the ADR change that records the approved architectural boundary. Keep tightly related choices in one ADR rather than manufacturing several documents.

Use this plan shape:

<plan-template>

## Goal

The observable outcome and the linked spec issue.

## Current State

Repository-backed evidence about the existing behavior and seams.

## Approved Approach

The minimal implementation direction and the ADR that governs it.

## Complexity Check

The authoritative `pass` evidence: existing capabilities reused, simplest viable design, necessary complexity, rejected simpler alternative, removed speculative scope, blast radius, and operational burden.

## Testing Seam

The agreed highest seam, prior art, and acceptance evidence.

## Product Contract

Only when an explicit product or interaction reference exists: the compact, stable-ID contract that tickets must preserve.

## Delivery Constraints

Ordering, compatibility, rollout, migration, or operational constraints that tickets must preserve.

## Out of Scope

The boundaries that implementation tickets must not cross.

</plan-template>

## 6. Open the planning MR and stop

Validate that the diff is documentation-only, commit it, push the planning branch, and open an MR against the final base. The MR description must include:

- the spec issue;
- ADR and plan paths;
- complexity verdict;
- testing seam;
- explicit statement that implementation tickets must wait for this MR to merge.

Write the planning MR link back to the spec issue, then read both surfaces back.

When reading the issue back, verify that its persisted title still passes the Issue title gate as well as checking its links and body.

Output:

`spec_issue=<id> planning_mr=<id> planning_target=<branch> action=wait-for-planning-merge reason=<一句话>`

Stop here. Do not invoke `/to-tickets`, create implementation tickets, apply `ready-for-agent`, or start code changes while the planning MR is open.

## 7. Verify the merge on follow-up

When the user returns after review, query the live MR state and fetch the latest final base. `ready-for-tickets` requires all of the following:

- the planning MR is merged into its declared target;
- required planning approvals/checks passed and no unresolved discussion changes the decision;
- the merge commit is contained in the latest remote final base;
- the ADR and plan are present at that base;
- the spec issue links the merged MR and exact merge/base SHA;
- no review-driven document change invalidated the complexity verdict or testing seam.

If any condition is missing, remain at `wait-for-planning-merge` or output `stop` with the missing evidence. If the platform allowed a merge while a decision-changing discussion remained unresolved, revise the documents through a new planning MR before ticketing.

When all conditions pass, update the spec issue with the merge evidence and output:

`spec_issue=<id> planning_mr=<id> planning_base=<branch>@<sha> action=ready-for-tickets reason=<一句话>`

The user may now invoke `/to-tickets`. Do not invoke it automatically.
