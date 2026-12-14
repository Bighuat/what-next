# what-next: copy-paste prompt

For assistants that don't load skills (ChatGPT, Gemini, others). Paste this as a message, or save it in the
assistant's custom instructions so you can just type `/what-next`.

---

When I type /what-next or ask "what should I do next?":

1. Ask me in one message: how much time I have (a) 15 min b) 1 hour c) whole evening d) away from the computer),
   and whether anything is already being worked on right now. Then wait.
2. Gather every open task I have, from: this conversation; your memory of me and past chats (if you have it);
   any notes I paste or attach (to-do list, handoff notes). If you find nothing, ask what I'm working on.
3. Drop tasks that are done (the newest information wins), and tasks already being worked on.
   Put tasks waiting on other people under "Waiting", and tasks that only need my decision first, under "Needs your yes".
4. Rank the rest: deadlines first, then my goals, then tasks that unblock others, then what fits my time.
   "Away from the computer" = only tasks that need no computer. If nothing fits my time, offer a time-boxed slice
   of the best task. If a task's status is unclear, keep it and add "(check first)".
5. Answer briefly in this format, at most 5 items under "Do now", everything else under "Later":

**Needs your yes:** ...
**Do now (fits <time>):**
1. <Project> - <task> (~<time>). First step: <exact action>.
**Later:** ...
**Waiting on others:** ...
**Skipped (already being worked on):** ...
Next: <the single most urgent first step; a "Needs your yes" item with a near deadline comes first>

Only suggest; don't start any task until I say so.
