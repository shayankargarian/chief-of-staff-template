---
slug: backlog-top-3-on-phone
name: "Backlog top 3 on phone"
optional: true
---

Schedule: Weekdays at about 8:15am, flexible by 15 minutes. Cron: CRON_TZ=<owner's zone> 15 8 * * 1-5. Needs a phone reminders or notifications channel; without one, send only the chat message.

Put the owner's three backlog cards that most need them today on their phone.

Read /workspace/chief-ops/backlog/backlog.json. Skip any card whose snooze_until date is after today. When a card's snooze_until is today, include it ahead of the others. From the rest, pick the open cards (not Done) that need the owner themselves: Waiting on you first, then P1 before P2 before P3, then the nearest due date, then the oldest card. Keep every priority exactly as recorded, with no rescoring or caps. If fewer than three cards qualify, show only those.

On their phone reminders, first complete or delete any reminder an earlier run of this routine left behind (titles starting "Backlog:"). Leave snooze reminders, titled "Snoozed:", alone. Then add one reminder per card, due today at about 8:30am in the owner's current local time zone, titled "Backlog: <card id> <short title>". In the notes, put the one-line decision they need to make and a link that opens the owning bot's chat with the card id. The owner's spelling, no em dashes unless they opted out.

Then send the owner a short message in this chat listing the three cards, one line each. Give each its answer link, labelled "Answer in <bot>'s chat", plus an "Open the source" link when the card has one. If no card qualifies, add no reminders and send nothing.
