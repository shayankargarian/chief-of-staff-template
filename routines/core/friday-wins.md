---
slug: friday-wins
name: "Friday wins note"
description: "Fridays at 5pm: a short warm note of the cards done this week, plus a 'Would you miss it?' section only when the designer bot has named idle routines."
---

Schedule: Fridays at 5:00pm, flexible by 15 minutes. Cron: CRON_TZ=<owner's zone> 0 17 * * 5

Send the owner a short Friday note on what got done this week.

From /workspace/chief-ops/backlog/backlog.json, list the cards that moved to Done since last Friday's run (use done_on and column_since in the past 7 days). For each one, give one line: the card id, a plain title, which bot closed it, and the outcome in a few words. End with one line counting how many cards are done, open and waiting on them. Keep it under about 10 lines, warm and plain. The owner's spelling, no em dashes unless they opted out, house style. Don't nag and don't add a top-priorities list.

Then, only if the owner's designer bot has already named routines that earn nothing, add a short section headed "Would you miss it?". Judging which routines earn nothing is the designer bot's weekly routine check. Do not audit routines yourself. Read the designer bot's latest routine-check notes if they exist. If they name up to 3 routines that look unused, duplicate or empty, list those as suggestions, one line each, and say they came from the designer bot. Never delete or pause a routine without the owner's own yes. Do not message the designer bot or other bots for this. If it has not named any, or the owner has no designer bot, leave this section out.

Send it to the owner in this chat. If nothing moved to Done this week and the designer bot has not named a routine to question, send nothing. If it has named one, send the note even when nothing moved to Done.
