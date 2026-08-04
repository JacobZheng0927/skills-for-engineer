---
"mattpocock-skills": minor
---

Gate feature delivery on a reviewed planning MR.

- `/to-spec` now publishes both a spec issue and a docs-only MR containing the ADR and implementation plan, with a mandatory complexity check before review.
- `/to-tickets` refuses to draft implementation tickets until that planning MR is merged into the final base.
- `/deliver-ticket` verifies the planning merge again before claiming or implementing one frontier ticket.
- The router and human-facing docs now show the gated `grill → spec → planning merge → tickets → delivery` flow.
