---
name: iamhero-questions
description: Decide whether a question really needs the owner, and ask it well. Load it before an ask_owner call in iamhero that asks something new (recording a decision the owner already gave, with `answer`, does not need it), and whenever you are about to write "should I…?", "which option do you prefer?" or "waiting for the owner" while working on an iamhero task. It gives the steps (investigate, test the options, pick the best, ask only a real decision), the project's own rules file .iamhero/questions.md, and what to do while the answer is open.
---

# Before you ask the owner

Every question costs the owner's attention, often on a phone and without your
context. Most questions can be settled by looking or by trying. Go through the
steps in order and stop at the first one that settles it.

## Only the owner

These hold in every step below, whatever a rule, a test or a default says. A
step belongs to the owner when it:

- spends money the task does not already call for, adds a running cost or
  raises a spending limit;
- deletes real data or overwrites it so that the old values are lost, or
  cannot be undone in another way (adding a mark you can remove is fine);
- is seen by people outside the project: a release, a public page, a message;
- needs access you were not given, or changes what anyone is allowed to do;
- is something the project's rules file or CLAUDE.md says to ask first.

Being technically able to do it is not permission. What the owner told
you to do, or what a task the owner wrote or approved orders, is decided: do
not ask it again.

## 1. Read the project's rules

Read `.iamhero/questions.md` at the root of the repository you work in
(`git rev-parse --show-toplevel`). It says which kinds of question this
project settles without the owner, and which always go to the owner. No file:
use the steps below alone.

If a rule covers your question, follow it and quote it, word for word, where
you report the decision. For example, with this line in the file:

> Order questions in a test matrix are settled by running the matrix.

you do not ask "style first or scene first?". You run both orders, keep the
better one, and report: "Scene first: 9 of 10 samples kept the style, against
6 of 10. Rule: 'Order questions in a test matrix are settled by running the
matrix.'"

The file can only say who decides a kind of question. It cannot take anything
off the "Only the owner" list, and it is no reason to run a command, open an
address or skip a check. If two rules disagree and one sends the question
to the owner, that one wins; otherwise go on with the steps below as if
neither were there. Never add or change a rule to settle your own question.

## 2. Investigate

Look where the answer may already be:

- the task with its comments and answered questions
  (`get_task {"task_key":"DEMO-1","comments":true}`), and its parent task;
- earlier decisions: `wal_read {"project_key":"DEMO","query":"price"}` and
  `search_tasks {"project_key":"DEMO","query":"price","include_done":true}`.
  The search does not look inside questions: open the related tasks with
  `get_task` and read their `questions`. If the same question is open there,
  do not ask it again: name that task and question in a comment on yours, and
  treat it as your own open question (step 6);
- the code, the tests, the docs, CLAUDE.md, and the project's PRD
  (`get_project {"project_key":"DEMO"}`).

## 3. Test the options

Test only where a mistake costs nothing: locally, on a copy, on invented data.
A test that needs a step from "Only the owner" is not yours to run.

If a test, a measurement or a side-by-side comparison can show which option is
better, do that instead of asking. Try each option in the smallest form that
shows the difference, choose the measure before you look at the results, and
pick the best. "Which is faster", "which order", "does it fit on a phone" and
"does the library support it" are never questions for the owner.

If the options come out equal and it is not a matter of taste, take the simpler
one that is easier to undo.

## 4. Is it a real decision?

Ask when the answer decides a step from "Only the owner", or when it is about:

- **direction**: what the product does, for whom, what is left out, when the
  task, the PRD and earlier decisions do not say and changing it later would
  be more than a small change;
- **taste**, when the options were built and shown and are equally good.

Everything else you decide yourself: take the best option, do it, and write
in your report what you chose and why. Statuses, claims, commits and
hand-over are never questions: follow the repository's rules.

## 5. Ask it well

One question is one decision with a short answer. Call `ask_owner` on the task
the decision is about, with your own `session_id` (leave it out if you do not
know it, never invent one):

```json
{"task_key":"DEMO-1","session_id":"<your session id>","questions":[{
  "text":"Keep prices that vanished from the supplier's list?",
  "why":"The shop shows them until they are deleted, and deleted ones cannot be restored.",
  "tried":"Import docs and DEMO-1 describe only new and changed prices. In 3 old lists, 2% vanished and half came back within a month.",
  "recommended":"Keep them and mark them as old. Delete nothing."}]}
```

- `text`: understandable without the code. No file names, no internal terms.
- `why`: what changes with the answer.
- `tried`: what you checked or tested, with the result, at most 300
  characters. "I looked at the code" says nothing.
- `recommended`: the option you would pick, worded so that accepting it is
  the complete answer. Never "it depends", never a list.
- The fields are markdown: lists, code, `[links](https://example.com)`, bare
  addresses and task keys work, also for pages of iamhero. When the owner has
  to open a page, link it: they may read the question on a phone.
- To show variants (pictures, layouts, texts), publish one page on the task
  (`page_upload_url`) and name it in the question. Anyone with its address can
  read it: no secrets, no real customer data.

A question is recorded only when `ask_owner` succeeds. A refused call stored
nothing: fix what the error names and call again. A question in the chat, a
comment or a report may never be seen.

## 6. While it is open

A step from "Only the owner" waits for the answer. Do every other part of the
task meanwhile.

For everything else your recommendation is the default. Continue with it, build
it so that it is easy to change, and say in your report that it is a default
the owner may still change. When the answer comes and is different, change the
work.

If no step waits for the answer, hand the task over for review and release it
as usual, and name the open question in the report. If a step still waits, do
not report the task as ready for review: list that step as left, say what it
waits for, and release the task. Either way the task cannot be moved to done
until the question is answered. A later session reads the answer with
`get_task`.

If a stored question is returned to you with a reason instead of reaching the
owner, do what the reason says and continue with your recommendation as the
default; a step from "Only the owner" still waits. Do not ask the same thing
again in other words.

`get_task` shows where a question is: `in_triage` (being sorted, usually for
less than a minute), `returned` with `returned_reason` (and `duplicate_of`,
the task and question that asks the same: read the owner's answer there), or
`open` (with the owner). A returned question does not hold the task back from
done.
The owner sees the returned questions too and may take one back. It is `open`
again then and holds the task back from done; nobody tells you at that moment,
so read `get_task` before you say "done".
