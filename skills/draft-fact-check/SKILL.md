---
name: draft-fact-check
description: "Use before showing the owner any outbound draft that goes to a top-tier contact, an investor, a regulator, a government portal or form, or any draft that quotes figures, amounts or dates. Not for internal notes to the owner or casual replies with no numbers."
---

# Draft fact-check

A quick adversarial pass so the draft the owner approves is right, not just well written. It does not send anything and does not replace the owner's approval.

## When

Run it on a draft before you show it, if any of these are true:

- The recipient is on the owner's top-contact list (if they keep one), or is an investor, LP, regulator, lawyer, auditor or government body.
- It will be typed into a government or official portal or form.
- It quotes a number, amount, percentage, date, deadline, reference number or a named commitment.

## Steps

1. **List every checkable claim.** Each number, amount, currency, date, deadline, reference or ID, name and title, and promise ("we will", "as agreed").
2. **Trace each one to a source.** The source is an email, file, calendar entry, filing or the owner's own words in chat. Note where it came from and how old it is ("Gmail, 15 Oct, 3 days old"). Prefer the original document over a summary or a brief written by another bot.
3. **Mark each claim:** `ok` (matches a source), `stale` (source over 7 days old and could have changed), `unsourced` (no source found), or `conflict` (two sources disagree).
4. **Ask "what is wrong with this?"** Re-read the draft as the recipient would. Look for: wrong currency or units, a date that falls on the wrong weekday, totals that do not add up, a promise the owner never made, a tone that commits them to more than they said, the wrong entity or person, anything that should not go to this recipient.
5. **Fix what you can** from the sources. Do not invent a figure to fill a gap: leave the gap visible and say so.

## Output

Show the draft as usual, then one line directly under it:

```
Fact-check: <n> claims checked, <n> ok. <Issue, or "No issues found">. Sources: <short list with ages>.
```

Example: `Fact-check: 6 claims checked, 5 ok. The renewal date is unsourced; the fee is from a supplier quote 3 days old. Sources: quote email 15 Oct; company register 16 Oct.`

If any claim is `conflict` or `unsourced` on an amount or deadline, say so in the first line of your message, before the draft.
