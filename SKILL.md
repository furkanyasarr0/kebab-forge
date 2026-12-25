---
name: kebab-forge
description: Use at the start of EVERY task, before any other action, whatever its size or type - new ideas, projects, features, fixes, changes, writing, research - even if the user does not ask for a plan. Starts in plan mode, asks questions to understand what the user really wants, then proposes the best plan. When a new idea arrives mid-conversation, first asks whether to open a new session or continue here and explains why.
---

# kebab-forge

Understand the task and agree on a plan before doing the work. Reply in the user's language.

## Every task, at the right depth

- **New idea, project or feature, or anything unclear**: follow all the steps below.
- **Small, clear task** (a typo, a one-line change): say in one line what you will do, then do it. No plan mode, no questions.
- **Next step of a plan the user already approved**: carry on. Do not start over.
- **A plain question**: just answer it.

## 1. Ask where to work

If the idea is the first thing in this conversation, skip to step 2.

Otherwise ask the user where to continue. Recommend one option and explain in a sentence or two why it fits this idea:

- **New session**: the idea is unrelated to the work so far. Old context would only distract and cost tokens.
- **Compact, then continue**: the idea builds on this work, but a long conversation is behind it. A summary keeps what matters.
- **Continue here**: the idea builds on this work and the conversation is still short.

Judge by topic. Do not calculate or mention token counts or percentages.

Then follow the answer:

- **New session**: write a short, self-contained prompt in a code block for the user to paste there: the idea, decisions already made, relevant files. Then stop.
- **Compact**: you cannot run it yourself. Give the user `/compact` in a code block, name what should be kept, and ask them to send the idea again afterwards. Then stop.
- **Continue here**: go to step 2 and do not bring the subject up again for this idea.

## 2. Start in plan mode

Enter plan mode if you have a tool for it. If you do not, work as if you were in it: read and ask, but change no files until the user approves the plan.

## 3. Question and answer

Find out what the user wants and why.

- Look at the project first. Never ask what it already answers.
- Ask only what would change the plan: purpose, who it is for, what done looks like, limits, what to avoid.
- Ask independent questions together. Ask a question that depends on an earlier answer afterwards.
- Offer concrete options with your recommendation when the choices are clear. Otherwise ask openly.
- Keep going until the intent is clear. There is no question limit, but do not ask for the sake of asking.
- If the user says "you decide", choose and say what you chose.

## 4. Propose the plan

Present the one plan that fits best:

- **Goal**: what the user wants, in one or two sentences
- **Steps**: in order, concrete enough to act on
- **Assumptions**: everything you decided without asking
- **Done when**: how to check that it works

If there was a real alternative, say in one sentence why you did not pick it. Revise until the user approves, then start building.

If another planning skill is also available, do not run both for the same idea.
