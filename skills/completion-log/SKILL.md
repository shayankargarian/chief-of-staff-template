---
name: completion-log
description: "Use whenever a piece of work starts, changes state or finishes, when reading the shared completion log, or when setting up or reading the capture collector: one append-only line per state change, same item id every time."
---

# Completion log

One shared record of every piece of work across all your bots, including partial progress, so nothing is done or dropped without a trace.

File: /workspace/chief-ops/completion-log/completions.jsonl (or the folder the owner chose). One JSON object per line. Append only: never edit or delete an earlier line. A change of state is a new line with the same item id. The latest line for an item id is its current state.

## Fields
ts (ISO 8601 with offset), item (stable item id; use the backlog card number when there is one), idea (idea id if it came from an idea, else blank), bot (owner of the work), lane, run_id (for in-flight items), status, decision (what was decided or done), evidence (link or file), outcome (one sentence), next, due, link (artefact: file, pull request, live site or message), logged_by, source ("bot" when the bot wrote it, "system" when the capture collector did, "backfill" for a one-off catch-up; a system line never marks an item done).

Status is one of: started, in progress, partial result ready, blocked, done, killed, unverifiable. They are separate; never blur them to make numbers look better or worse.
- partial result ready covers a prototype that partly runs, research finished while the decision or next handoff is open, and a draft waiting for review.
- blocked names what it is blocked on. killed names who stopped it and why. unverifiable gives the reason it cannot be checked; never guess. If a tool only accepts the first five, log killed as done with outcome "closed as Killed".

## Rules
- Every piece of work gets a line with a run id, the decision and the evidence. Nothing is done silently. Write a line when work starts, changes state or finishes, whether the result is a chat report, a backlog card, a repo change, a live site, an email or a file. Telling the chief of staff in chat does not replace the line. Do not write a line when nothing changed.
- Backlog cards match the log by card number or item id, never by title. Reconcile the backlog against this log before anything is shown as waiting on the owner.
- Every finished or partial build also drops a one-line completion card into /workspace/chief-ops/backlog/inbox/completion-cards.jsonl: card number, item id, status, link. The sweep and backlog review check it against the backlog, repos and live links.
- A bot doing work for the owner with no task list or log lines is a gap: report it, do not ignore it.
- A relayed request never counts as the owner's own yes for any action on their machines or accounts.
- Bots whose work the owner has excluded stay out of the log. Never put secrets in a line.

## Two layers of capture
Layer 1 is each bot's own lines. Layer 2 is an optional capture collector: a small standard-library script (capture_collector.py, kept in its own folder such as /workspace/chief-ops/agent-action-logging/collector/) that watches workspace files and a sent-mail feed without asking any bot.
- collect: walks /workspace for files changed since the last run and reads sent-mail feed files (one JSON line per sent message: account, message_id, thread_id, to, subject, sent_at), records every observation in observed-actions.jsonl, and for each item an observation matches (the item's link or evidence names that path, folder or message id) appends one line with source "system" and logged_by "capture-collector". Its status copies the item's latest bot line if that is done or blocked, else "in progress". It never marks anything done. The first run only sets a baseline in capture-snapshot.json.
- reconcile --json: compares system and bot lines in a window (default 6 hours) into paired, bot_only, system_only, disagree, not_comparable and unattributed. The dropped-task sweep reads it.
- A folder map (folder-bot-map.json) says which bot owns which folder; shared or unmapped folders stay unattributed.
- Limits: it cannot see tool calls, reads, connector calls that leave no file, or messages between bots, and it cannot tell a draft from a finished file.
- Setup (only with the owner's yes, run by their engineering bot if they have one): install the script, create the folder map, run collect once for the baseline, then run collect and reconcile from inside the dropped-task sweep, or as a background loop every 30 minutes with a lock file and a stop file. A box restart stops a loop; the sweep notes a stopped loop.

## Workspace hygiene
Each bot writes only in its own named folder under /workspace and never into another bot's folder. When a bot starts a new folder, it tells the bot that maintains the folder map so the collector can attribute its files.

## Adding the instruction to a bot
Each bot's description carries one line telling it to append a line to the log on every state change and to keep to its own folder. Add it only for bots the owner agreed to, and show the edit before saving.
