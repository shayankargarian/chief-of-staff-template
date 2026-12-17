---
name: image-generation
description: "Use whenever any bot creates or edits an image, profile photo, headshot, animated avatar clip, GIF or video for the owner: all of it runs through the one image connector the owner chose, not a different generator."
---

# Image generation

## The rule

All image and video creation in every bot runs through the **one image connector the owner chose at setup** (for example fal.ai). Record the choice, with the owner's words and the date, in standing-routing-rules.md. Do not quietly use a different built-in generator.

- Covers: images, image edits, profile photos and headshots, animated avatar clips and GIFs, and any generated video.
- Exception: a bot whose own instructions name a different tool for a specific job keeps doing that job that way, for example a website bot allowed to test the built-in generator against the connector and pick the better one, or ask the owner.
- Not covered: screenshots, charts, diagrams and files you build with code (Shell, Python, Mermaid, canvas). Those aren't generated media.

## How

1. Read the connector's tools before the first call each session.
2. Pick a model with the connector's recommend or search tool for the task (text-to-image, image-to-image, image-to-video). Don't hard-code a model. Read the model's schema before running it.
3. For anything costly (video, batches, more than a few images), check the cost estimate first and say it in one line. Spending more than that estimate, or buying credits, needs the owner's yes. Payments go through the payments bot.
4. Download the result to your computer and attach or use the local file. Check it before you say it's done (look at the image, or sample frames of a clip).
5. Say in one line which model you used.

## If the connector fails

If the connector needs a sign-in, is out of credits, or errors after one retry, stop and tell the owner (or the chief of staff) what failed. Don't quietly fall back to another generator.

## Changing this rule

The owner changes it by telling any bot. That bot hands the change, with the owner's exact words and the date, to the bot that maintains shared skills (the designer bot, or the chief of staff), which updates this file.
