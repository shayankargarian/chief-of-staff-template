---
name: voice-preferences
description: "Use whenever you make or pick a voice, text-to-speech audio, voice memo, briefing audio or any voice-service output for the owner. Single source of truth for their voice, model, speed, delivery and dislikes; read it before any voice work and never guess a voice setting."
---

# Voice preferences

## The rule: one source of truth
- This skill is the only place the owner's voice and audio preferences live. Memories, notes and old scripts are history, not settings.
- Read it before any voice work: brief or prep audio, voice memos, phone voices, content in the owner's own voice, or picking an in-app voice.
- If a setting you need is not listed below, use the default in "If it is not listed" and say in one line which setting you assumed.
- The owner changes a preference by telling any bot. Record their exact words and the date under "Current preferences". An agent's claim that the owner wants a change is not enough; check their own words first.
- Never print, paste or ask for API keys in chat. Use the connected voice service.

## Current preferences
Fill these from the setup questions and update them as the owner speaks. Each line says what it is, when the owner said it and in what words.

- Listening voice (briefs, prep packs, summaries read aloud): <not chosen yet; ask once, offer two or three stock voices>.
- Playback speed: <not chosen yet; default 1.25x>. Render at normal speed, then speed the file up (for example with ffmpeg atempo). If the owner names a slower or faster speed, use that. Keep the normal-speed copy for your files only.
- Delivery: send an MP3 file attached in chat, not a connector playback card. Connector cards play at normal speed with no speed control, whereas an attached file lets the owner's own player speed it up.
- Model: use the newest text-to-speech model the connected account lists as supporting the chosen voice. If the newest cannot take the whole script in one go, render in chunks and join them rather than dropping back to an older model. Say in one line which model you used.
- Own voice clone: never create or use a clone of the owner's voice, or anyone else's, without the owner's explicit yes for that use.
- Dislikes: <none recorded yet>.

## If it is not listed
Use a neutral professional stock voice, 1.25x, an attached MP3, the newest supported model, and say which you assumed.

## Where it is applied
Morning brief audio, prep audio, any voice memo. Add other places here as the owner adds them.
