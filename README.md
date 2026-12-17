# Chief of Staff v4.0.0: public release

This is the Chief of Staff skill pack for Grok Bot: a single chief of staff and front door that triages your email, calendar and chat, pushes you the one to three decisions that matter, drafts before anything goes out, hands work to your specialist bots and checks it. It holds 19 skills, 22 routines (10 core, 12 optional) and 18 memories, the same content as the Chief of Staff v4 template plus its setup prompt (update-prompt-cos.md).

## Two ways to install (pick one)

1. Template plus setup prompt (no download). Import the Chief of Staff v4 template, then paste update-prompt-cos.md into it. The setup prompt carries every skill, routine and memory in full, including the 13 skills and 12 optional routines too big for the template. It works on its own, and also works for a chief of staff bot you already have. You don't need the rest of this release at all.
2. This release. If you're comfortable letting your bot fetch files from a public link, paste bootstrap.md into your bot. It fetches this pinned release (tag v4.0.0), checks every file's SHA-256 against manifest.json, and installs from there.

Both paths install the same content. Use whichever you trust more.

## What's in it

- skills/<name>/SKILL.md: 19 skills, each with name and description frontmatter.
- routines/core/<slug>.md: 10 core routines (name, description, schedule and the job text). The two wiki routines are created only if the owner opts in to the wiki.
- routines/optional/<nn>-<slug>.md: 12 optional routines, created only when the owner asks.
- memories.md: 18 generalised memories (17 profile, 1 log).
- description.txt: the template description.
- working-files/idea-flow-process.md: the idea intake process file.
- handoffs/capture-collector.md: the optional handoff to the owner's engineering bot, sent only on the owner's yes.
- update-prompt-cos.md: the full setup prompt, unchanged. It is the source every other content file was split from.
- bootstrap.md: the paste-in install prompt for this path.
- manifest.json: version, counts, and the path, SHA-256 and size of every other file.

## Safety

- Read only. The bot fetches files with plain GET requests. Nothing is sent, posted, published or paid, and no sign-in is needed.
- Pinned. The bootstrap uses tag v4.0.0 only, never a branch or "latest", so the content can't change under you.
- Hash checked. Every file must match manifest.json. One mismatch and the bot stops and installs nothing.
- Asks first. Your bot never overwrites a skill, routine, memory or description you already have without showing you the difference and asking, and creates optional routines only when you ask.
- Nothing personal. The content is generalised: no names, accounts or bot ids from the author's setup. Paths under /workspace/chief-ops/ are defaults your bot can change.
- No code. The release holds text only.

## How to verify it yourself

1. Download the release at tag v4.0.0.
2. Check manifest.json against the SHA-256 published in the release notes, if there is one.
3. From the release folder, run:

   python3 -c "import json,hashlib;m=json.load(open('manifest.json'));bad=[f['path'] for f in m['files'] if hashlib.sha256(open(f['path'],'rb').read()).hexdigest()!=f['sha256']];print('ALL OK' if not bad else 'MISMATCH: '+', '.join(bad))"

   You should see ALL OK. Or check single files with sha256sum (Linux) or shasum -a 256 (macOS).
