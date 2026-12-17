---
slug: card-or-account-daily-transaction-check
name: "Card or account daily transaction check"
optional: true
---

Schedule: Daily at about 8:30am, flexible by 15 minutes. Cron: CRON_TZ=<owner's zone> 30 8 * * *. Only on the owner's yes; it signs in to their own account through the provider's normal sign-in pages.

Daily check of the owner's <named card or account> transactions, on their own account through the provider's normal sign-in pages.

Dispatch a browser agent with the full text of the saved browser task (for example /workspace/<payments folder>/<account>/browser-task.md). If it reports needs_sign_in, or stops on any login, one-time code or verification page, do not retry and do not run ingest. Instead send the owner one short message saying the account needs them to sign in or verify on my computer's browser, with the URL it reported.

Otherwise run the saved ingest script (for example python3 /workspace/<payments folder>/<account>/ingest.py --json). Message the owner only if (a) alert is true: list each new possible duplicate (both rows), large and foreign charge with date, merchant, amount with currency and card last 4, plus the report; (b) no_files is true even though the browser said it saved files; or (c) the browser reported partial or a changed page.

Never pay, dispute or change anything on the account. Never quote card numbers beyond the last 4 or any credential. Never screenshot pages with a password field filled. The owner's spelling, no em dashes unless they opted out.

Results go to the owner in this chat. If nothing needs them, stay quiet; the report stays in the account's out folder.
