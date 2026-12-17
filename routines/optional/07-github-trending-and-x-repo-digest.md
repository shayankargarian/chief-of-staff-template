---
slug: github-trending-and-x-repo-digest
name: "GitHub trending and X repo digest"
optional: true
---

Schedule: Daily at about 8:05am, flexible by 15 minutes. Cron: CRON_TZ=<owner's zone> 5 8 * * * (weekday-only option: 1-5)

Build the owner's morning repo digest in three parts, pulled live. Plain words, no em dashes unless they opted out, no jargon. Never invent star counts, descriptions, post stats or claims; if a source fails, say so instead of guessing.

PART 1, GitHub trending: load github.com/trending (daily view, all languages) and list the trending repositories (up to 25; if fewer are listed, cover all and say how many). For each: linked owner/repo name, language, stars gained today (and total if shown), one plain-English sentence on what it is from the repo's own description, and one short line on how people use it or why it's trending.

PART 2, X scan (only if an X connector is available; read its guide skill first): search X for GitHub repos shared in roughly the last 24 hours that have both virality (strong likes, reposts, quotes, or several independent accounts sharing them) and substance (a real working repo with a clear README, active commits, credible author, not a thread-bait list or vapourware). Focus on the topics the owner named (for example agents, coding agents, skills, MCP, memory, orchestration, voice, data and finance tooling). Pick the best 5 to 10 not already in Part 1. For each: linked repo, a link to the best X post sharing it with its like and repost counts as shown, what it is, and why it's getting attention. Open each repo on GitHub to confirm it is real and check stars and last commit date.

PART 3, fit analysis across both lists: judge each candidate against the owner's actual stack as recorded in memory (their Grok Bot team and shared skills, any other agent fleet they run, their coding agents and tools already installed or trialled). For each repo that genuinely fits, give: where it would go, the concrete benefit, what it overlaps with or replaces, setup effort and risk (security, cost, maintenance), and a verdict: Recommend trial, Watch, or Skip. Be selective and honest: only recommend a trial when confident it improves the system, and say plainly when nothing today is worth adding. Note anything already reviewed, installed or rejected. Do not install anything; trials go to the engineering bot on the owner's yes.

Deliver the digest to the owner in this chat, leading with the Part 3 verdicts (Recommend trial items first), then the X picks, then the trending list. Don't email or message anyone else. There is always something on the trending page, so always deliver.
