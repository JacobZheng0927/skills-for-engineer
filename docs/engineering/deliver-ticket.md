Quickstart:

```bash
npx skills add mattpocock/skills --skill=deliver-ticket
```

```bash
npx skills update deliver-ticket
```

[Source](https://github.com/mattpocock/skills/tree/main/skills/engineering/deliver-ticket)

## What it does

`deliver-ticket` takes one approved frontier ticket from implementation through TDD, validation, review, commit, MR, and tracker writeback.

It delivers exactly one ticket and first proves that the parent ADR/plan planning MR is merged into the ticket's branch base. Implementation cannot outrun reviewed architecture.

## When to reach for it

You invoke this by typing `/deliver-ticket` — the agent won't reach for it on its own.

Reach for it when [to-tickets](https://aihero.dev/skills-to-tickets) has published an agent-ready ticket whose blockers permit work to start. Use it once per ticket, in a fresh context.

## Prerequisites

The ticket must link its spec issue, merged planning MR, plan, ADR, testing seam, and blockers. The repository needs its normal test, Git, MR, and tracker tooling.

## Two gates before code

The **planning gate** verifies live merge evidence and confirms the plan's merge commit is an ancestor of the implementation branch base. The **frontier gate** then resolves blockers, checkout base, and MR target.

An open planning MR stops the run before claiming the ticket or creating an implementation branch. A needed architecture change returns to `to-spec` for review instead of widening the implementation diff.

## One-ticket delivery

Once both gates pass, the skill uses the approved testing seam to drive the smallest red-green implementation. The main agent owns runtime validation; static reviewers inspect the diff through the configured review loop. The final tracker writeback ties acceptance evidence to the commit and MR without advancing into the next ticket.

If the ticket owns Product Contract IDs, implementation and existing tests must agree with them. A conflict returns to planning; product smoke verifies the untouched default state before required interactions.

Before opening or updating the MR, a title gate checks the repository's naming rules and recent merged history. Without a repository-specific format it falls back to a conventional `<type>(<scope>): <delivered result>` title; ticket ordering such as `T2` or `T4b` and stacked dependencies stay in the tracker and MR description instead of polluting the squash commit history.

## It's working if

- The pre-code line includes planning MR, planning base SHA, blockers, branch base, and MR target.
- Existing dirty work stays outside the ticket worktree.
- The implementation matches the merged plan and contains no adjacent architecture work.
- The MR title describes the delivered behavior and contains no ticket-order or stacked-dependency noise.
- The run ends with one delivered ticket and only reports the next frontier.

## Where it fits

`deliver-ticket` is the implementation step in the gated feature flow:

```txt
grill-with-docs → to-spec → planning MR merge → to-tickets → deliver-ticket
```

It consumes one ticket from [to-tickets](https://aihero.dev/skills-to-tickets). A design deviation returns to [to-spec](https://aihero.dev/skills-to-spec), and [ask-matt](https://aihero.dev/skills-ask-matt) maps the whole chain.
