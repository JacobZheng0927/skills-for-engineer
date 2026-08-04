Quickstart:

```bash
npx skills add mattpocock/skills --skill=to-spec
```

```bash
npx skills update to-spec
```

[Source](https://github.com/mattpocock/skills/tree/main/skills/engineering/to-spec)

## What it does

`to-spec` turns settled design discussion into a spec issue and a docs-only planning MR containing the ADR and implementation plan.

It does not interview you again or start implementation. It first runs a **complexity gate**, then stops while the planning MR is reviewed; tickets remain unavailable until that MR is merged into the final base.

## When to reach for it

You invoke this by typing `/to-spec` — the agent won't reach for it on its own.

Reach for it after the product and architecture decisions have been settled and before any implementation ticket exists. If decisions are still open, use [grill-with-docs](https://aihero.dev/skills-grill-with-docs). Once the planning MR has merged, use [to-tickets](https://aihero.dev/skills-to-tickets).

## Prerequisites

[setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) must have configured the issue tracker and repository documentation conventions. The repository also needs a remote branch and MR/PR workflow so the ADR and plan can be reviewed as code.

## Three artifacts, one gate

The spec issue owns the user problem, behavior, and scope. The ADR owns the architectural decision and trade-off. The plan owns implementation direction, complexity evidence, and the testing seam.

When an explicit product or interaction reference exists, the plan also carries a compact Product Contract for implementation-relevant default states, interactions, data sources, and acceptance evidence. It does not inventory decorative details.

`to-spec` links all three and opens one planning MR so reviewers see the ADR and plan atomically without duplicating their contents into the issue. It does not mark the issue `ready-for-agent`; only tickets created after merge receive that role.

The issue title is behavior-first and readable on its own. Repository conventions win; otherwise the title follows `<stable domain>: <user problem or intended outcome>`, while `Spec`, revision numbers, planning phases, and parent links stay in labels or the issue body.

## The complexity gate

Before publishing, `to-spec` compares the proposed design with the smallest viable change supported by the current codebase. Every new abstraction, service, state store, contract, configuration surface, migration, and operational dependency must trace to present scope.

The gate passes only after speculative flexibility and adjacent refactors have been removed. An unresolved trade-off returns to grilling instead of being guessed into the plan.

## It's working if

- The issue, ADR, plan, and planning MR link to one another.
- The issue title identifies the affected domain and owned problem without planning-order prefixes.
- The plan names what complexity was removed, not only what will be built.
- An open or merely approved planning MR yields `wait-for-planning-merge`.
- Required review evidence, the merged MR, and the exact final-base SHA are verified before `ready-for-tickets`.

## Where it fits

`to-spec` is the planning gate in the main build chain:

```txt
grill-with-docs → to-spec → planning MR merge → to-tickets → deliver-ticket
```

It follows [grill-with-docs](https://aihero.dev/skills-grill-with-docs), which settles the decisions, and hands a merged plan to [to-tickets](https://aihero.dev/skills-to-tickets). When you're unsure which flow fits, [ask-matt](https://aihero.dev/skills-ask-matt) routes you.
