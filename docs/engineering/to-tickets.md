Quickstart:

```bash
npx skills add mattpocock/skills --skill=to-tickets
```

```bash
npx skills update to-tickets
```

[Source](https://github.com/mattpocock/skills/tree/main/skills/engineering/to-tickets)

## What it does

`to-tickets` splits an approved plan into **tracer-bullet tickets**, each declaring its blocking edges and delivering a verifiable path through the required layers.

It accepts only a plan whose ADR/plan planning MR is already merged into the final base. Conversation agreement, an open MR, or a tracker label cannot start ticketing.

## When to reach for it

You invoke this by typing `/to-tickets` — the agent won't reach for it on its own.

Reach for it after [to-spec](https://aihero.dev/skills-to-spec) reports `ready-for-tickets` with the merged MR and final-base SHA. If the planning MR is still under review, stay in `to-spec`.

## Prerequisites

[setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) must have configured the issue tracker. The parent spec issue must link a merged planning MR, ADR, plan, complexity verdict, and testing seam.

## The planning merge gate

Before drafting anything, `to-tickets` checks required approvals, unresolved discussions, and the live MR state, then proves its merge commit is present in the latest remote final base. It reads the ADR and plan from that base, so tickets come from reviewed repository truth rather than conversation memory.

If slicing exposes a new architecture choice or operational dependency, the work returns to `to-spec` for another planning MR. A ticket cannot smuggle an unreviewed design change into implementation.

## Tracer bullets and blocking edges

Each ticket is a thin vertical slice: independently demoable or verifiable, sized for one fresh context, and traceable to the merged plan's testing seam. Blocking edges identify the current **frontier** without inventing dependencies.

When the plan has a Product Contract, every contract ID gets one primary ticket. A final integrate-and-verify ticket is added only when several tickets change the same user flow and no single ticket proves the composed default state.

Wide mechanical refactors use the plan-approved expand–migrate–contract sequence so intermediate states remain green.

Ticket numbers belong to the proposed order and local filenames, not real issue titles. Repository conventions win; otherwise each issue uses `<stable domain>: <observable deliverable>`, while `T1`, `T2a`, phase names, parent references, and blockers stay in issue relationships and the body.

## It's working if

- No ticket is drafted while the planning MR is open or absent from the final base.
- Every ticket links the spec issue, merged planning MR, plan, and ADR.
- Every issue title remains understandable without its sequence number or parent context.
- Acceptance criteria trace to the approved testing seam.
- `ready-for-agent` appears only after the user approves the breakdown.

## Where it fits

`to-tickets` begins only after the planning gate:

```txt
grill-with-docs → to-spec → planning MR merge → to-tickets → deliver-ticket
```

It consumes [to-spec](https://aihero.dev/skills-to-spec)'s merged plan and feeds one frontier ticket at a time to [deliver-ticket](https://aihero.dev/skills-deliver-ticket). [ask-matt](https://aihero.dev/skills-ask-matt) maps the full flow.
