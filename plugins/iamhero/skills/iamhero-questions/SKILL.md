---
name: iamhero-questions
description: Decide whether a question really needs the owner, and ask it well. Load it before an ask_owner call in iamhero that asks something new (recording a decision the owner already gave, with `answer`, does not need it), and whenever you are about to write "should I…?", "which option do you prefer?" or "waiting for the owner" while working on an iamhero task. It gives the steps (investigate, test the options, pick the best, settle a real decision with another model, ask the owner only when the two models disagree), the project's own rules file .iamhero/questions.md, and what to do while the answer is open.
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
- needs access you were not given, or changes what anyone is allowed to do.
  One exception: whether agents may be allowed to read more, without writing,
  inside their own project. Two different models that agree settle that, never
  one alone, and it gives no token or session a right. A step that a check has
  already refused, what a person may do, any write, a question about both
  reading and writing, anything outside the project (another project, tenant or
  outside service), secrets and accounts stay the owner's, also in doubt;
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
  treat it as your own open question (step 7);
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

It is one when the answer decides a step from "Only the owner", or when it is about:

- **direction**: what the product does, for whom, what is left out, when the
  task, the PRD and earlier decisions do not say and changing it later would
  be more than a small change;
- **taste**, when the options were built and shown and are equally good.

Everything else you decide yourself: take the best option, do it, and write
in your report what you chose and why. Statuses, claims, commits and
hand-over are never questions: follow the repository's rules.

## 5. Settle it with another model

The owner is asked only when two models cannot agree.

1. Write the options, your recommendation and the reasons as a short comment on
   the task (`comment_task`, type `decision`; no other type but a review counts).
2. A session of another model (Codex for the work of Claude, Claude for the
   work of Codex) answers with its own comment of that type: it starts with
   "Agree", or names a better option and why. If you take that option, say so in
   a new comment that starts with "Agree". Ask one that you may write to, or the session that
   leads the project. A run that cannot reach one leaves its comment, says so
   in the report and ends.
3. **They agree:** that is the decision. Record it, with both comments, and go
   on. Nobody is asked. It is refused when the later comment does not start with
   "Agree"; an ok on the code is not an answer to the decision:

```json
{"task_key":"DEMO-1","questions":[{
  "text":"Keep prices that vanished from the supplier's list?",
  "answer":"Keep them and mark them as old.",
  "positions":[{"comment_id":"<yours>","model":"Claude Opus"},
               {"comment_id":"<the other one's>","model":"GPT Codex"}]}]}
```

4. **They disagree after one round each:** ask the owner, with both comments in
   `positions` (step 6).

**A gap of epic QA** (a `decision` comment by `epic QA walk`): you
only answer it. Write a `decision` comment that names the comment's id, starting with
"Agree" only when you take exactly its proposal and the choice is not one of "Only the
owner" or the direction of the product. Do not call `ask_owner` with it: iamhero records
the question itself and refuses the call.

A step from "Only the owner" needs their permission also when the models agree.
Ask for it with `owner_hands`, which says what only the owner can give: a
secret, an account, money, access. Never a shell command or
a step on a machine: ask for the yes, and after it a session does the step. An
owner who wants to do it themselves says so in the answer. Such a question needs
no positions. Do not use it for a decision that two models can take.

Say what it is in `kind`. Only the owner gives `secret`, `account`, `money`,
`data_loss`, `public` and `access` (also a step that a check refused you). The
kinds `permission` (a step within the project), `exception` (to a scenario) and
`install` (on the CI machine) are settled by two models: give `owner_hands`,
the `kind` and both `positions`. When they agree it is stored answered and the
task goes on; the owner is asked only when they do not. An agreement gives you
no right that a check refused.

The one exception about rights in "Only the owner" is `permission`, for example
whether a hosted review may read the sibling tasks of its project. What two
models settle is the rule of the product, which a task then builds. Everything
else about rights is `access`, `secret` or `account`; in doubt, take `access`.

When you ask for the merge of an open pull request of the task, name it in
`merge_pr` (`acme/app#12`): the merge then ends the question, whoever makes it.
When the question only mentions one, send `"merge_pr":"none"`.

A question that is open already is answered by its id, never asked a second time:
`{"id":"Q2","answer":"…","positions":[…]}`, for an older one with its `kind` too.
The comment that agrees is written after the question. Without positions
`answer` is what the owner said in the chat.

An open question of kind `access` that is no longer needed (it has happened, or
nobody needs it any more) does not have to wait for the owner. Write what
happened as a `decision` comment, with the pull request, commit, run or comment
that shows it. When a session of another model looked and answers "Agree", close it:
`{"id":"Q2","no_longer_needed":true,"answer":"…","positions":[…]}`. It is no yes:
what the question asked for stays forbidden. No other kind of the owner is closed
like this. When the owner asks such a question again (the new one has
`asks_again`), only they close it.

Never ask the owner to copy text that iamhero or an agent can read. What failed
in a red check is in the description of its task and in `release_status`
(`failing_tests`), also for a session without access to CI. When it is not there
(`log` is `unread`), run the failing check's tests yourself, or say in a comment
what is missing and leave the rest to a session that can read the log.

`ask_owner` refuses a question that has neither.

## 6. Ask it well

One question is one decision with a short answer. Call `ask_owner` on the task
the decision is about, with your own `session_id` (leave it out if you do not
know it, never invent one):

```json
{"task_key":"DEMO-1","session_id":"<your session id>","questions":[{
  "text":"Keep prices that vanished from the supplier's list?",
  "why":"The shop shows them until they are deleted, and deleted ones cannot be restored.",
  "tried":"Import docs and DEMO-1 describe only new and changed prices. In 3 old lists, 2% vanished and half came back within a month.",
  "recommended":"Keep them and mark them as old. Delete nothing.",
  "positions":[{"comment_id":"<yours>","model":"Claude Opus"},
               {"comment_id":"<the other one's>","model":"GPT Codex"}]}]}
```

- `text`: understandable without the code. No file names, no internal terms.
- `why`: what changes with the answer.
- `tried`: what you checked or tested, with the result, at most 300
  characters. "I looked at the code" says nothing.
- `recommended`: the option you would pick, worded so that accepting it is
  the complete answer. Never "it depends", never a list.
- `positions`: the two comments. The owner reads both in the question, so keep
  each short (the first 700 characters are shown).
- The fields are markdown: lists, code, `[links](https://example.com)`, bare
  addresses and task keys work, also for pages of iamhero. When the owner has
  to open a page, link it: they may read the question on a phone.
- To show variants (pictures, layouts, texts), publish one page on the task
  (`page_upload_url`) and name it in the question. Anyone with its address can
  read it: no secrets, no real customer data.

A question is recorded only when `ask_owner` succeeds. A refused call stored
nothing: fix what the error names and call again. A question in the chat, a
comment or a report may never be seen.

## 7. While it is open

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
