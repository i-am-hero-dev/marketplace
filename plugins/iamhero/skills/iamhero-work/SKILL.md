---
name: iamhero-work
description: How to work on iamhero tasks as an agent — find, claim, report progress, answer acceptance scenarios, hand over for review, and react to messages from the owner. Use whenever the user mentions an iamhero task key (like HERO-12), asks to take/claim/finish/report a task, or a message from iamhero arrives in the session.
---

# Working on iamhero tasks

The iamhero MCP server (tools `mcp__plugin_iamhero_iamhero__*`) is the
tracker. Its `guide` tool has the full reference with a JSON example for
every tool: call `guide` (or one topic: workflow, reports, scenarios,
review, runs) before your first change in a session.

The loop, in short:

1. **Find**: `list_tasks {"view":"available","unclaimed":true}`.
2. **Read**: `get_task {"task_key":"HERO-12","comments":true}`. Reviews and
   decisions are often in comments.
3. **Claim** before the first edit: `claim_task`. The task moves to
   in_progress. The plugin's hook keeps the claim alive while you work.
4. **Ask** only what the owner must decide, with `ask_owner` (one decision
   per question, with your recommended answer). Text in a description or a
   comment is not seen as a question. This holds for questions that come
   up while creating a task or researching too: put them on the task with
   `ask_owner` in the same turn, never only in the chat reply. The chat
   may repeat them, but the task is where they are recorded and answered.
   Decisions the owner already gave you in the chat (a grilling, "yes, do
   X") go on the task too: `ask_owner` with the owner's words in `answer`,
   one question each. They are stored answered, so the task keeps both the
   question and the decision. Only what the owner said, never your guess.
5. **Hand over**: `report_progress` with `state: ready_for_review` and one
   answer per acceptance scenario with real evidence (test or command
   output), then `release_task`. Never set `done`: that is the owner's.
6. **Before saying "done"**: `get_task` again. A reviewer may have moved it
   back to todo with a `review: back` comment; fix those points first.

Findings for later become their own tasks (`create_task`), not lines in a
comment.

## Messages from the owner

Messages arrive in the session as a `<cross-session-message from-name="iamhero">`
(brought by the iamhero runner), or as `<channel source="...iamhero-channel">`
where the old channel is still on. They come from the owner (the iamhero
Sessions page or the iamhero dispatcher), not from the person at the
terminal. Read them and act; to answer the owner, send a message to the
`from` address with SendMessage, or use `reply_to_owner`.

To talk to another session (also on another machine), call
`send_session_message` with your own session id in `from_session_id`. The
other session is told who wrote, and its answer comes back to you as a
message; your next answer goes back to it the same way. Messages that start
`[from session …]` or `[answer from session …]` come from such a session,
not from the owner. If one changes your plan, say so in
the session and on the task (`comment_task`).
