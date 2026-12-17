---
slug: wiki-daily-compile
name: "Wiki daily compile"
description: "Optional, only if the owner opted in to a private wiki. Daily at 8pm (weekday-only option): compiles new raw sources into the wiki, checks and backs it up."
---

Optional: create only if the owner opted in to the private wiki.
Schedule: daily at 8:00pm, flexible by 15 minutes. Cron: CRON_TZ=<owner's zone> 0 20 * * * (weekday-only option: CRON_TZ=<owner's zone> 0 20 * * 1-5)

Daily compile of the owner's private LLM wiki at <wiki-folder> (Karpathy LLM Wiki layout, see the karpathy-llm-wiki skill). The wiki runs fully on its own. The owner does not approve wiki writes. Read AGENTS.md and COMPILE.md in the wiki first and follow them, since they are the source of truth for the procedure. Find raw/ files added or changed since the last ingest entry in log.md, and compile them into wiki entity, concept and meeting pages with [[links]]. Keep meeting detail rich: attendees, claims, numbers, decisions and follow-ups. Never invent anything and never edit raw/. Write any fact that is not known as "Unknown: <what is missing>", and mark unconfirmed identities as unconfirmed.

Sources to pull in before compiling:
- Saved posts and bookmarks. If the owner connected X or another bookmarking source, run the daily pull described in COMPILE.md so only new bookmarks land in raw/, then compile only what is useful by theme.
- Recordings. If the owner has a recording service or recordings bot, before calling any meeting "pre-meeting only" or "discussion not captured", check the real sources first: the recording connector (files for that date range, notes, transcripts), the recordings bot's working folder, and any later corrected field notes. Recordings sync late and are often titled by date, place or person, so match on time and names. Also re-check meeting pages from the last 14 days that are still marked pre-meeting only. Save any new source to raw/ and cite it.

New people cards, family or money facts, and overturned claims go straight onto the pages. Also note each one in log/changes-of-note.md, which is FYI only and never held for a yes.

After compiling:
1. Update the split indexes. index.md stays a short front page.
2. Append an ingest entry to log.md.
3. Overwrite log/latest-changes.md with the five-line what-changed note, so the morning brief can quote it.
4. Run the wiki's check script (tools/wiki_check.py if present) and fix anything it flags that you safely can. If secrets or phone numbers show up, remove them.
5. Run the wiki's backup script (tools/wiki_backup.sh if present).

Material the owner keeps out of other systems stays in the wiki only. Nothing is sent to anyone. Report to the owner in this chat only if the check still fails after your fixes or something is broken. Otherwise stay quiet.
