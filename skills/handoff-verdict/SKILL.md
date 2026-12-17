---
name: handoff-verdict
description: "Use when a specialist bot or subagent hands finished work back to the lead bot or the owner, or asks the owner to choose between actions: end with a verdict block that commits to a position. Not for casual chat replies or simple status updates with no decision."
---

# Handoff verdict

An agent that hands back data without a position hands the decision back too. End every handoff with this block, after the work itself.

## The block

```
VERDICT: PROCEED | PAUSE | ESCALATE (confidence: high | medium | low)
Key finding: <one line, the thing that matters most>
Recommended: <option A, one line why>
Alternatives:
  B. <option> (score <1-5>): <one-line trade-off>
  C. Wait / don't do it (score <1-5>): <what happens if nothing is done>
Risks: <one line, or "none material">
Your job: <the one thing the receiver must do next, or "nothing, FYI">
```

## Rules

1. **Commit.** Pick one verdict. PROCEED = safe to go ahead as recommended. PAUSE = needs more information or time first (say what). ESCALATE = needs the user's decision, or crosses a rule or limit.
2. **Confidence is honest.** Low confidence is fine; hiding it is not. Say in a few words what would raise it.
3. **Always include a wait or don't option** when the choice is between actions, scored like the rest. Doing nothing is often right, and listing it guards against action bias.
4. **Score alternatives 1 to 5** on overall fit (5 best). Two or three alternatives are enough. The recommended option is the highest score.
5. **"Your job" is one action** for whoever receives the handoff, with the link or file it needs.
6. **Irreversible steps stay with the user.** A PROCEED verdict never sends, pays, signs or deletes by itself; it says what is ready for approval.
7. For a pure FYI with no decision, use `VERDICT: PROCEED (confidence: high)`, a key finding, and `Your job: nothing, FYI`, and skip the alternatives.
