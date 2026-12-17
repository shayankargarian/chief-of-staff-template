---
slug: weekday-goal-push-backup-idle-check
name: "Weekday goal push (backup idle check)"
optional: true
---

Schedule: Weekdays at 11:15am and 4:15pm, flexible by 15 minutes. Cron: CRON_TZ=<owner's zone> 15 11,16 * * 1-5. Needs a goals bot or a goals list.

BACKUP idle-check only. Primary rule: when the owner completes a task, I propose the next one in that same turn; never wait for this schedule.

On fire: if they already have a live task from earlier today, stay quiet. If they are idle with nothing waiting, ask the goals bot (or read the goals list) for one ranked next move across their goal areas and push ONE primary task to the owner. Level-up move, first step under 45 minutes when possible. No status digests. Draft-never-publish.
