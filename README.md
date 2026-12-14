# what-next

**Type `/what-next` when you don't know what to do.** Your AI assistant gathers every open task it knows about,
asks how much time you have, and gives you a ranked list where each task comes with its exact first step.

It reads (never writes):
1. the current chat,
2. the assistant's own memory (saved memories, past chats, memory files), when it has any,
3. an optional notes file: `TODO.md`, `NEXT.md` or handoff notes in your project.

## Example

```
You:  /what-next
AI:   How much time do you have? a) 15 min b) 1 hour c) whole evening d) away from the computer
      Is anything already being worked on right now?
You:  b, the Blog is being worked on in another chat

AI:   **Needs your yes:**
      - Space Shooter - pick one of the 3 cover designs (~5 min). First step: open covers/ and choose.
      **Do now (fits 1 hour):**
      1. Space Shooter - fix the boss not dropping coins (~30 min). First step: open boss.gd, find drop_loot().
      2. Portfolio site - add the Space Shooter page (~20 min). First step: copy projects/template.md.
      3. Study app - answer the 2 beta-tester emails (~10 min). First step: open the "beta" inbox label.
      **Later (needs more time):**
      - Space Shooter - level 4 design (evening)
      **Waiting on others:** Study app - app store review (submitted 3 days ago)
      **Skipped (already being worked on):** Blog
      Next: open covers/ and choose a cover.
```

## Install

**Claude Code** (skill): copy the `skills/what-next` folder into `~/.claude/skills/` (all projects) or
`.claude/skills/` (one project). Start a new chat and type `/what-next`.

```
git clone https://github.com/Bighuat/what-next
cp -r what-next/skills/what-next ~/.claude/skills/
```

**Claude.ai / Claude desktop:** zip the `skills/what-next` folder and upload it under Settings > Capabilities > Skills.

**Other tools that support Agent Skills (`SKILL.md`):** put `skills/what-next` in that tool's skills folder.

**ChatGPT, Gemini or anything else:** paste [`prompt.md`](prompt.md) into the chat or your custom instructions.

## Tips
- Works best when the assistant has memory turned on, or when you keep a `TODO.md` / handoff note per project.
- Tell it where your notes live ("my notes are in ~/notes/") and it will read them too.
- It only suggests. Nothing starts until you say so.

## License
MIT
