---
slug: wiki-weekly-clarify
name: "Wiki weekly clarify questions"
description: "Optional, only if the owner opted in to a private wiki. Saturdays at 7am: five to eight numbered questions with best guesses to fix the wiki."
---

Optional: create only if the owner opted in to the private wiki.
Schedule: Saturdays at 7:00am, flexible by 15 minutes (a weekend slot on purpose, because it is the owner's own reflection time). Cron: CRON_TZ=<owner's zone> 0 7 * * 6

Once a week the owner gives their private LLM wiki at <wiki-folder> a few minutes to make it more accurate. The wiki runs fully on its own and they never approve writes, so this is clarifying only, not approval.

Read AGENTS.md first. Then pick the 5 to 8 questions where their answer would fix or enrich the most. Draw them from:
- log/changes-of-note.md entries since the last clarify round: new people cards, family or money facts, and overturned claims, especially any marked unconfirmed or likely.
- "Unknown:" markers on pages that are linked or read most often: people they meet, live deals, family, and their own entities.
- Identities marked unconfirmed (for example, an unnamed speaker or companion in a recording), and conflicting claims between pages.
- The wiki check script's list mode (tools/wiki_check.py --list if present), but only for gaps that a human answer would fix.

Intent question: include at most one question a week from this rotating set, with your best guess from the wiki, unless they answered that one in the last four weeks: (1) What is the one thing you most want moved forward in the next 90 days? (2) What must never lapse, whatever else is happening, for example a licence, insurance, passport, visa or payment? (3) What does busy but off track look like to you? (4) Where are you happy for me to act first and tell you after? It counts inside the 5 to 8. File their answer as a raw note in the wiki like any other answer.

Skip anything a source could settle. Check mail, recordings and the raw files yourself first. Skip anything asked in an earlier round that is still unanswered, unless it now matters more. Keep a record of what was asked in log/clarify-rounds.md, with the date and each question.

Send the owner one short message in this chat, in their plain spelling with no em dashes unless they opted out. Number the questions so they can answer by number with a word or two. Give each question your best guess, so they can just say "yes" or correct it, and name the page it fixes. Then say they can answer whenever suits, and that anything they skip stays marked Unknown.

When their answers come back in this chat, the main chat files them as a raw note and compiles them. This run only asks. If there's nothing worth asking this week, send nothing.
