---
slug: security-and-password-hygiene-reminder
name: "Security and password hygiene reminder"
optional: true
---

Schedule: Daily at about 10:00am, flexible by 15 minutes. Cron: CRON_TZ=<owner's zone> 0 10 * * *. Deletes itself when the task is done.

Daily reminder for the owner about the security task in /workspace/chief-ops/password-security-task.md (create it with the owner: Part A moves bot logins and API keys into a password manager with scoped service accounts; Part B rotates leaked or reused passwords, most exposed account first; each part has a "Done when" line).

First, work out whether it's done from the actual state. Use the file's Status section and rotation log, memory, this conversation, and whether the password manager is connected (check the credential provider status).

If both parts meet the file's "Done when" criteria, or they say it's finished, send one short final note that it's complete and this is the last reminder, then delete this routine.

Otherwise, do any autonomous prep that needs no approval, such as audits, lists and drafting the next batch. Update the Status section.

Quiet after 3 days with no answer: read /workspace/chief-ops/reminders/paused-reminders.json (create it if missing). If the owner has not answered or acted on this task in the last 3 days, and nothing in it has a dated deadline within 48 hours, do not send a reminder. The first time this happens, add or refresh an entry for "Password security" in that file (the single next thing they need to do, paused_since date) and send one short line: "I've paused my separate password pings until you answer; it stays as one line in the morning brief." After that, keep doing the prep but stay silent while paused. As soon as they answer or act, or a dated deadline is within 48 hours, remove the entry and go back to normal reminders.

Otherwise, send one short chat reminder with progress and the single next thing they need to approve or do. The owner's spelling, no em dashes unless they opted out.

Never change a password or account setting, or make a payment, without their explicit yes. Never put a password or secret in chat, voice or a file; use the secure box or the password manager. Password-reset code emails stay log-only noise.
