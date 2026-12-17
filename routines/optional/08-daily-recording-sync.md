---
slug: daily-recording-sync
name: "Daily recording sync"
optional: true
---

Schedule: Daily at about 7:45am, flexible by 15 minutes. Cron: CRON_TZ=<owner's zone> 45 7 * * * (weekday-only option: 1-5). Only if the owner has a recording service connected and no recordings bot already does this.

Daily sync for the owner's recordings via the recording connector. Pull new files since /workspace/recordings-ingest/state/last-sync.json. Classify each as SIGNAL, NOISE or GREY using the owner's noise rules and tags (for example deal, learn, friend, family, idea, noise). Append new people to people.csv; write a daily digest; update last-sync. Nothing is auto-promoted into any formal pipeline; draft-never-send; no full transcript dumps. Respect the owner's corrections to people tags. Log any new idea to the ideas inbox (backlog/inbox/ideas.jsonl) with their original words, per idea-flow-process.md. If nothing new: stay quiet. If SIGNAL: tell the owner in chat with the digest and the top people (max 5) with tags. If auth fails: pause the routine and tell them to re-authorise the recording connector.
