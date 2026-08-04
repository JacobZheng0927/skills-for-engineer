---
name: to-tickets
description: Break an approved plan into tracer-bullet tickets only after its ADR/plan merge request is merged into the final base.
disable-model-invocation: true
---

# To Tickets

Break an approved plan into **tickets** — tracer-bullet vertical slices, each declaring the tickets that **block** it.

This skill starts only after `/to-spec` has produced a spec issue and a planning MR containing the ADR and plan, and that MR has merged into the final base. Conversation context or an open planning MR is not an implementation authority.

The issue tracker and triage label vocabulary should have been provided by `/setup-matt-pocock-skills`.

## 1. Pass the planning merge gate

Resolve the spec issue, planning MR, plan path, ADR path, final target branch, and merge SHA from the user's reference and tracker links. Read the complete issue, comments, MR, plan, and ADR.

Fetch the latest remote final base and verify live evidence:

- the planning MR state is merged;
- required approvals/checks passed and no unresolved discussion changes the approved plan;
- its declared target is the final base;
- the merge commit is an ancestor of the latest remote final base;
- the linked ADR and plan exist at that base;
- the plan still carries a `pass` complexity verdict and a confirmed testing seam.

Output before drafting:

`spec_issue=<id> planning_mr=<id> planning_base=<branch>@<sha> action=<draft-tickets|stop> reason=<一句话>`

Use `action=stop` when the MR is open, closed without merge, missing required review evidence, merged to another target, absent from the latest final base, missing its ADR/plan, or no longer has a valid complexity/testing decision. Do not draft or publish tickets before this gate passes.

## 2. Explore the approved implementation surface

Read the current codebase to understand the implementation surface without reopening the approved architecture. Use the project's glossary vocabulary and the merged ADR/plan.

Look for prefactoring that makes the approved change easier: "make the change easy, then make the easy change." Prefactoring must preserve the plan's boundaries and remain independently verifiable.

If ticketing reveals a new architectural choice, public contract, operational dependency, or abstraction not approved by the merged plan, stop and return to `/to-spec` for a new planning MR. Do not hide a design change inside a ticket.

## 3. Draft vertical slices

Break the work into **tracer bullet** tickets.

<vertical-slice-rules>

- Each slice cuts a narrow but COMPLETE path through every required layer — vertical, not a horizontal slice of one layer.
- A completed slice is demoable or verifiable on its own.
- Each slice fits in a single fresh context window.
- Each acceptance criterion traces to the merged plan and testing seam.
- Any approved prefactoring comes first.

</vertical-slice-rules>

Give each ticket its **blocking edges**. A ticket with no blockers can start immediately.

If the plan has a Product Contract, assign every contract ID to one primary ticket and verify there are no omissions before asking for approval. Put the owned IDs in that ticket's plan trace. When several tickets change the same user flow and no single ticket's testing seam proves the composed default state, add one final integrate-and-verify ticket; otherwise do not add one.

**Wide refactors are the exception to vertical slicing.** Sequence a single mechanical change with a wide blast radius as expand–migrate–contract: add the new form beside the old, migrate callers in green batches, then delete the old form after every migration completes. If batches cannot stay green independently, use the integration branch already approved by the plan and add a final integrate-and-verify ticket.

### Ticket title gate

The numbered breakdown already communicates sequence. A ticket title instead names the independently deliverable behavior, so it stays useful in search results, notifications, commit/MR references, and a future backlog where the original ordering is no longer visible.

- Follow explicit repository or tracker title conventions first, then check recent comparable issues for stable domain vocabulary.
- Without a repository-specific format, use `<stable domain>: <observable deliverable>`. Use one concrete result that can be traced to the merged plan.
- Do not prefix a real issue title with `T1`, `T2a`, `T4b`, a list number, `Phase`, a parent issue number, or a blocker. Keep ordering and blocking edges in the numbered proposal, native issue relationships, and the `Blocked by` section.
- Do not use MR-style `feat(scope):` / `fix(scope):` prefixes unless the repository explicitly requires them for issues. Issue labels and the body carry work type; the title carries the problem or outcome.
- Avoid titles that only name an implementation layer, file, class, migration step, or internal codename. Read each title without its parent context and confirm that a maintainer can tell what area changes and what becomes possible.

## 4. Quiz the user

Present the proposed breakdown as a numbered list. For each ticket, show:

- **Title** — the exact behavior-first issue title, without the list number or dependency prefix
- **Blocked by**
- **What it delivers**
- **Plan trace** — the approved behavior, Product Contract IDs if present, and testing seam it satisfies

Ask whether the granularity and blocking edges are correct and whether any tickets should merge or split. Iterate until the user approves.

Approval may refine slicing, but it cannot broaden the merged plan. A scope or architecture change returns to `/to-spec`.

## 5. Publish the tickets

Publish approved tickets in dependency order:

- **Local files** → one file per ticket under `.scratch/<feature-slug>/issues/<NN>-<slug>.md`; the number belongs to the filename and dependency proposal, not the document title.
- **A real issue tracker** → one issue per ticket using the exact approved behavior-first title, with native blocking relationships when available and textual blocker references otherwise.

Each ticket must link the parent spec issue, merged planning MR, plan, and relevant ADR. Apply `ready-for-agent` only now: the planning merge gate and ticket review have both passed.

**Tickets must be linked back to the parent spec issue.** When the tracker supports native issue links, create them so the parent issue's linked-issues section lists every ticket. Otherwise add a "Related tickets" or "Implementation tickets" section to the parent issue body listing each ticket. Do not leave the parent issue unaware of its children.

Do not close or modify the parent spec issue's core scope; adding the ticket list is allowed and required.

After publishing, read every issue back and verify its persisted title, parent links, blocking edges, and `ready-for-agent` state. Also verify the parent issue's linked-issues section or body references all published tickets. Correct title drift before reporting the frontier.

<local-ticket-template>

# <Ticket title>

**Parent plan:** <spec issue, merged planning MR, plan, and ADR references>

**What to build:** the end-to-end behavior this ticket makes work.

**Blocked by:** the tickets that genuinely gate this one, or "None — can start immediately".

**Status:** ready-for-agent

- [ ] Acceptance criterion traced to the merged plan
- [ ] Owned Product Contract IDs covered, if present
- [ ] Acceptance evidence at the approved testing seam

</local-ticket-template>

<issue-template>

## Parent

The spec issue, merged planning MR, plan, and relevant ADR.

## What to build

The end-to-end behavior this ticket makes work.

## Acceptance criteria

- [ ] Criterion traced to the merged plan
- [ ] Owned Product Contract IDs covered, if present
- [ ] Acceptance evidence at the approved testing seam

## Blocked by

- Each blocking ticket, or "None — can start immediately".

</issue-template>

Avoid implementation file paths or working code snippets that will age quickly. A short prototype-derived decision shape may be included only when it is already part of the merged plan.
