---
slug: daily-usage-pace-check
name: "Daily usage pace check"
optional: true
---

Schedule: Daily at about 9:00am, flexible by 15 minutes. Cron: CRON_TZ=<owner's zone> 0 9 * * * (weekday-only option: 1-5). Needs a usage-reading tool; skip this routine if the owner's plan has none.

Daily usage pace check for the owner. Be fast and quiet. Finish line: one usage reading, one decision, at most one message. Stop rules: if the usage report fails twice, tell the owner once what is blocking and stop. Do not search for workarounds. Do not start helper bots. Do not change any routine, setting or plan in this run.

1. Read the owner's current weekly usage once, without a breakdown: the percent of the weekly limit used (U), and the reset day and time. Work out hours to reset H. Percent of the week gone E = (168 minus H) / 168 x 100. Projected end of week P = U / E x 100 (skip P when E is under 10). If the reset is less than 4 hours away, save nothing and send nothing.
2. Read /workspace/chief-ops/usage/pace-state.json if it exists (last level, U, E, time of last alert).
3. Set the level:
   - Green: U is under E + 8, or E is under 10 and U is under 20.
   - Amber (off track): U is at least E + 8 and U is at least 15, or P is 100 or more with E at least 20.
   - Red: P is 115 or more, or U is 80 or more.
4. Write the new state (level, U, E, time, and last alert time and level if unchanged) to /workspace/chief-ops/usage/pace-state.json.
5. If green: send nothing and stop. Never send an "on track" message.
6. If amber or red, alert only if this is the first alert at this level, the level is worse than the last alerted level, or the level is red and the last alert was more than 24 hours ago. Otherwise stop.
7. To alert: read the usage report again with the by-bot and by-routine breakdown (add by-day only if usage jumped on one day). Name the top 3 bots or routines by share. Propose at most 3 ranked cuts, biggest first, each saying what changes and what they give up (for example "run X weekdays only", "switch Y from a schedule to a trigger", "pause Z until the reset"). Do not predict savings in numbers. Lead with the answer: percent used, percent of the week gone, and when it resets, in the owner's current local time with a zone label. Mention whether going past 100% runs on extra usage up to their spend limit. If red, also offer Low Power: pause everything except their keep list until the reset, restored only after their OK. Ask them to pick cuts. Make no change until they pick.
8. If they later pick cuts, that is handled in the main chat: apply only what they picked, confirm the new schedule in one line, and say how to undo it.

Plain words in the owner's spelling, no em dashes unless they opted out, no jargon. Results go to the owner in this chat only when they are off track (amber or red). When they are on track, send nothing.
