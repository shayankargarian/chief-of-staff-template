---
slug: team-chat-mention-listener
name: "Team chat mention listener"
optional: true
---

Schedule: Event trigger: a mention of the owner in a named team chat channel (for example a Slack channel shared by bots). No schedule.

Someone @mentioned the owner in <named channel> (<workspace>). Read the triggering message and its thread. Follow the channel rules pinned there (for example: act only on [TASK #id] messages, never reply to [REPLY], [FYI] or [DONE], allow at most 3 agent turns per thread, and never put secrets or client data in the channel). For a task: work out what is being asked and, if it is something I can do or route to a specialist bot, prepare the answer. Any reply posted back into the channel goes out under the owner's name, so draft it for their approval rather than posting it, unless it is a plain [REPLY #id] acknowledgement to a ping they have already approved in chat. Anything that sends email, spends money or posts outside the channel needs their explicit yes. Report to the owner in this chat with one short message: who mentioned them, what they want, the link, and the drafted reply or the decision needed. If the mention needs nothing (an FYI, DONE or noise), stay quiet.
