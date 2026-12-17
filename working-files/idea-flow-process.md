# Idea flow: standing process

How an idea moves from capture to a decision and on to its next step. The highest-value step is 6: after a specialist delivers, the agreed next step becomes its own queued item with an owner and a due time, so it cannot be forgotten.

## Steps
1. **Catch.** The bot that catches ideas (a recordings bot, or me from chat, calls, joined meetings and meeting notes) logs the idea to /workspace/chief-ops/backlog/inbox/ideas.jsonl and /workspace/chief-ops/ideas/ideas-log.md with an idea id and the owner's original words, and tells the chief of staff. Automatic.
2. **Sharpen if vague.** If the idea is vague, the chief of staff runs the idea-refine skill and attaches a sharpened one-pager before the owner sees it. Automatic. This starts no work on the idea. Clear ideas skip this step.
3. **The owner chooses.** The morning brief shows the sharpened version beside their original words. The owner chooses stress test, deep dive, or leave it. This needs their yes for that idea.
4. **Assign.** After their yes, the chief of staff routes the idea with an owner and a due time: a product or startup idea to the stress-test bot; a deep dive to the research bot; a venture idea to the venture pipeline, if the owner runs one (idea-refine stays out of pipeline runs, which own their own idea generation).
5. **Check delivery.** The dropped-task sweep checks the delivered file and the bot's reply to the chief of staff, not just chief of staff chat. An item counts as missed only if none of those shows the delivery. Automatic.
6. **Decide and queue the next step.** The chief of staff brings the verdict to the owner as a decision and, at the same time, queues the agreed next step as its own item with an owner and a due time. Starting that next step needs the owner's yes.
7. **Catch a missed next step.** The dropped-task sweep flags a missed next step from the file check. Automatic.

## Before showing an idea as waiting
Match it on its idea id against the completion log, the backlog, repos and live links. If work exists, show its state and outcome instead of presenting it as a new choice.
