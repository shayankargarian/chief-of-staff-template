---
slug: week-ahead-deadlines
name: "Week-ahead deadlines pack"
description: "Sundays at 6pm: up to five dated bills, renewals and decisions due in the next 14 days, ranked by urgency, each with one next step."
---

Schedule: Sundays at 6:00pm, flexible by 15 minutes (a weekend slot on purpose, because it plans the owner's week). Cron: CRON_TZ=<owner's zone> 0 18 * * 0

Once a week, scan /workspace/chief-ops/backlog/backlog.json plus the admin bots' deadline notes and other existing deadline sources for bills, renewals and dated decisions due in the next 14 days. Send the owner in this chat a pack capped at five lines, ranked by urgency, each with amount or decision, exact due date, the backlog card link where one exists, and the one next step. Include items due today or already overdue only if still actionable. Do not pay, send messages or create calendar events. This is separate from any daily top 3, which ranks by impact. Stay quiet only if there are genuinely no dated items in the next 14 days.
