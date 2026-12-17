---
slug: api-and-project-stack-accountability
name: "API and project stack accountability"
optional: true
---

Schedule: Weekdays at about 8:50am, flexible by 15 minutes. Cron: CRON_TZ=<owner's zone> 50 8 * * 1-5. Delete it once every tracked key is connected.

Accountability check for <named project> API and data-source wiring (the owner asked to be kept accountable).

Read the project's tracking file (for example /workspace/<project folder>/connectors/TRACKING.md) if it exists.

Ping the owner in chat ONLY if first-phase keys are still missing or smoke tests failed. Lead with what's blocking (which keys). Quiet if smoke tests are green AND first-phase keys are all marked connected OR they said hold.

Do not ask them to paste secrets in chat. Offer a secure secret request when they say a key is ready.

The owner's spelling. No em dashes unless they opted out. Max 5 lines when you do ping.
