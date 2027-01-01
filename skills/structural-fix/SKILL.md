---
name: structural-fix
description: Choose where to prevent a specific bug from recurring. Respect the requested scope for analysis or edits.
disable-model-invocation: true
---

Trace the bug to the first broken invariant. Try to break the simplest fix with another caller, event order or likely next change.

If the design invites recurrence, reshape the types, API or ownership so ordinary use preserves the rule. Keep meaningful distinctions and remove redundant state.

Show the same regression check failing before and passing after. Preserve nearby valid behavior.
