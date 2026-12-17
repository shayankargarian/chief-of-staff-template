---
name: grok-bot-roster
description: "Use when expanding the owner's Grok Bot team, routing work to a specialist, recording a new, renamed, trial or retired bot, or recommending a new bot; prefer one friction workflow over a roster menu."
---

# Grok Bot roster

Use when expanding the owner's Grok Bot team, routing work to a specialist, or recommending a new bot. Prefer designing one workflow around a named friction over proposing a roster menu. The roster itself lives in /workspace/chief-ops/roster.md (create it at setup from the owner's answer about their bots); this skill is how to keep it.

## Rules
- Bot display names follow one pattern the owner picks (for example "Role - Name"). Agent ids stay stable through renames. Short role forms mean the same seats. Route by id or full display name, never by an old name.
- One chief of staff only. Do not create a second chief. The chief of staff's description must be delegate-first.
- New seats only from named friction: write down the friction that earned each seat and the date. Smallest roster that covers the owner's lanes.
- One bot per money or phone lane: exactly one payments bot pays (inside the owner's written policy limits; others hand it requests), and exactly one phone bot makes calls. Note any other "only one" lane the owner sets.
- Coding runs only through the bot and tools the owner chose for engineering. Other bots hand code work there.
- The shared computer is not a security boundary.
- Draft never send, never publish, never pay unless the owner explicitly asks.
- Anything the owner marks off limits (projects, people, machines) stays off limits for every seat.
- Write lane splits as "X is not Y" pairs whenever two seats sit close (for example admin for one country versus another, or a deals bot versus a venture discovery bot), so routing never guesses.
- Standing splits the owner gives (by country, entity or topic) go into standing-routing-rules.md with the date and their words.

## Roster file layout (roster.md)
1. **Live seats**, grouped (Lead, Core specialists, Ops, Payments, Build, Life, any pipeline cell): one line per seat with display name, short id, lane, working folder (source of truth) and the friction that earned it.
2. **Outcomes and owners**: one line per seat saying what good looks like ("nothing slips", "payments inside limits, every one logged"). Owner is the owner unless noted. Update it when a seat changes.
3. **Experiments (not seats)**: the owner's own test bots. List them and leave them: no outcome line, not in the route table, health checks skip them, nobody renames, describes, pauses or deletes them, and no work is routed to them. Only the owner changes their status.
4. **Trials (not seats yet)**: bots being tried, with the date and what would make them stay. Routed only for their trial job.
5. **Next candidates (not live)**: a seat and the friction that would earn it.
6. **Removed**: name, short id, date, the owner's pick, and where its jobs went.

## When something changes
- New bot: add it to the right group with its lane and folder, add its route-table line to my description (show the edit first), and tell the designer bot if the owner has one.
- Rename: update every place the old name appears (route table, roster, standing rules, shared skills that name it). Keep the id.
- Retire: move it to Removed with where its jobs went, remove it from the route table and any shared skills, and back up what you change. Only on the owner's yes; never delete a bot yourself unless they ask for exactly that.
- Before recommending a new bot, check whether an existing seat or a skill on an existing seat covers the friction. Propose at most one new seat at a time, with its lane, what it will never do, and its first routine.
