---
name: what-next
description: "What should I do next?" Use when the user types /what-next or says "what should I do next", "I don't know what to do", "I'm bored", "what's still open". Gathers every open task from this chat, the assistant's own memory and an optional notes file, then gives a ranked list that fits the time the user has, each task with its exact first step.
---

# what-next

Read only: suggest, never start the work, edit files, commit or post.

## 1. Ask (one message, then wait)
"How much time do you have? a) 15 min  b) 1 hour  c) whole evening  d) away from the computer.
Is anything already being worked on right now (another chat, another person)? Name it, or say 'none'."
Skip any part the user already answered.

## 2. Gather open tasks (use every source you can reach, in this order)
1. **This conversation:** tasks the user mentioned or you suggested that are not done yet.
2. **Your own memory:** whatever this assistant can access, for example saved memories, past-chat search,
   project instructions, or memory files (Claude Code: the project's `memory/` folder and `CLAUDE.md`).
   Only read; never write memory here.
3. **Notes files (optional):** if the user keeps one, read it. Look for, in this order:
   - a path the user gave (e.g. "my notes are in ~/notes/"),
   - `TODO.md`, `NEXT.md`, `HANDOFF.md` or `*handoff*.md` in the current folder or project root.
   Read handoffs fully; for long notes, read only the top summary / "next steps" part.

If no source has anything, ask: "What are you working on at the moment?" and rank what the user says.

## 3. Build the list
1. For each open task note: project, task, where to do it, its exact first step, a time estimate
   (15 min / 1 hour / evening / away).
2. **Newest wins:** if a newer source says a task is done, drop it, even if an older note still lists it.
3. Drop tasks of anything the user said is already being worked on; list them under "Skipped".
4. Tasks waiting on someone else go under "Waiting". Tasks that only need the user's decision or OK
   (publish, push, send, pay, pick an option) go first, under "Needs your yes".
5. Rank: (1) deadlines and dates coming soon; (2) the user's stated goals, if known; (3) tasks that unblock
   other work; (4) fits the time given. "Away from the computer" = only tasks needing no computer
   (talking to people, play-testing, sketching, thinking through a decision).
6. Mark tasks from notes older than 14 days "(old, check first)".
7. If nothing fits the time, offer a time-boxed slice of the best task ("15 min of the F chord, then stop").
8. If a task's status is unclear (e.g. a review may be done since a related change shipped), keep it and add "(check first)".

## 4. Answer (short, no preamble)
```
**Needs your yes:** <one line each, if any>
**Do now (fits <time>):**
1. <Project> - <task> (~<time>). First step: <exact action>.
2. ...
**Later (needs more time):**
- <Project> - <task> (~<time>)
**Waiting on others:** <one line each>
**Skipped (already being worked on):** <names>
Next: <the single most urgent first step>
```
- At most 5 items under "Do now"; everything else goes under "Later". Never drop an open task.
- Every task says where to do it and its first step.
- `Next:` points at the single most urgent thing overall: a "Needs your yes" item with a near deadline beats "Do now" #1.
- Sources that simply don't exist (no memory feature, no notes file) are not mentioned. Only a source that exists but
  failed to open gets one line: "Couldn't read: <source>".
