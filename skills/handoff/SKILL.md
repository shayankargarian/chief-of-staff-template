---
name: handoff
description: "Only when the owner or a workflow asks for a handoff: compact the current conversation into a handoff document so a coding agent or a fresh chat can pick up the work."
---

Write a handoff document summarising the current conversation so a fresh agent can continue the work. Save to the temporary directory of the user's OS (`$TMPDIR`, else `/tmp`; `%TEMP%` on Windows), not the current workspace.

Include a "suggested skills" section in the document, naming which skills or workflows (by slug) the next agent should load before starting.

Do not duplicate content already captured in other artifacts (specs, plans, ADRs, issues, commits, diffs). Reference them by path or URL instead.

Redact any sensitive information, such as API keys, passwords, or personally identifiable information.

If the user passed arguments, treat them as a description of what the next session will focus on and tailor the doc accordingly.

Attribution: adapted from mattpocock/skills (skills/productivity/handoff), MIT licence.
