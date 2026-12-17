---
name: dropped-task-sweep
description: "Use when running the dropped-task sweep routine: find what the owner asked for or a handoff promised that never landed, read back anything reported done, check blocked items, handoffs, completion log, collector and completion cards, and log one line. Quiet when nothing is dropped."
---

# Dropped-task sweep

A short check, four times a day by default (7am, noon, 5pm and 10pm in the owner's zone; weekdays only if they prefer), that nothing the owner asked for has fallen through. It restarts nothing that sends, pays or deletes.

## Scope
Everything since the last sweep (read the last line of sweep/sweep.log for the time).

## Checks
1. **New asks.** List every ask the owner made in chat, by call or in a routine reply since the last sweep. For each, find where it was delivered: a file that exists, a sent email, a calendar event, a message to a bot, a reply in chat. Check delivered files and sent mail, not only chat. An ask with no delivery is dropped.
2. **Running work.** Note any background agents or subagents still running, interrupted or stuck. Restart only reversible, already-approved work. Never restart anything that sends, pays, posts or deletes.
3. **Read-back.** For anything reported done, sent or delivered since the last sweep, check the live record: the sent folder, the file and a short excerpt, the calendar event, the card. Flag any mismatch. If it cannot be checked live, write "not checked" and why.
4. **Blocked items.** For each, check whether another way was tried and whether a later answer has come in. A blocker with a later answer is not blocked.
5. **Handoffs.** Check each open handoff names what done looks like, what proof is wanted and a deadline in the owner's current local time with a zone label. Check the delivered file and the bot's reply, not only my chat; flag a handoff only after the second miss. After a verdict, check a next step is queued with an owner and a due time.
6. **Completion log.** Compare each item's latest line with its state at the previous sweep. Flag items that did not move and are past their due time. Log any unlogged state change you find, marked as found by the sweep.
7. **Capture collector** (if installed). Run collect, then reconcile; note system_only work with no log line, bot_only claims the collector cannot see, and disagreements. Never mark done from a system line.
8. **Completion cards.** Every finished or partial build should have a one-line card in backlog/inbox/completion-cards.jsonl. Check each against the backlog by card number, the repo and the live link.
9. **Logging discipline and hygiene.** Flag blurred statuses (killed, done, blocked, in progress), unverifiable items with no reason, bots with no task list (a gap), actions on the owner's machines taken on a relayed request, and new folders with no owner in the folder map.
10. **Disk space.** Check the workspace disk; flag it over 80 percent used, naming the biggest folders that grew.

## Output
Append one line to sweep/sweep.log: "<date time zone> sweep: quiet." or "<date time zone> sweep: <n> dropped." then, in one or two short sentences each, the scope, any dropped item (what, since when, what would close it), the read-backs, the completion-log movement and the blockers. Keep it under about 800 characters.

Message the owner only when something is dropped or blocked on them, with one decision per message. When it is quiet, say nothing in chat; the log line is the record. Repeat nothing the owner already declined.
