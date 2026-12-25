<p align="center">
  <img src="assets/logo.svg" width="160" alt="kebab-forge logo: a glowing kebab skewer on an anvil">
</p>

<h1 align="center">kebab-forge</h1>

<p align="center">
  An agent skill that asks before it builds.<br>
  For Claude Code, Codex and Antigravity.
</p>

You share an idea, and your coding agent starts writing code before it knows what you want. kebab-forge makes it stop, ask, and agree on a plan with you first.

It is a single `SKILL.md` file: no scripts, no dependencies, no other skills required.

## What it does

1. **Asks where to work.** When a new idea comes up mid-conversation, it recommends a new session, compacting, or continuing where you are, and explains why.
2. **Starts in plan mode.** If the agent cannot switch by itself, it changes no files until you approve the plan.
3. **Asks questions.** It looks at your project, says in one sentence what it understood, then asks only what would change the plan.
4. **Proposes one plan.** You get the goal, the steps, the assumptions it made, and how to tell when it is done.
5. **Checks before it says done.** It tries each "done when" item itself, fixes what fails, and tells you the result.

It stays out of the way when there is nothing to plan: plain questions, small clear tasks and the next steps of an approved plan are not meant to load it.

## Example

An illustration of the flow, not a recorded session:

```text
You:    I want to build a habit tracker.

Agent:  You want a simple way to keep up daily habits. Three questions before I plan:
        1. Is it just for you, or will other people use it?
        2. Phone, web, or both? I would start with web, since it is quicker to try.
        3. What made you stop using the trackers you have tried?

You:    Just me. Web is fine. They all had too many screens.

Agent:  Goal:         a one-page habit tracker that takes seconds a day
        Steps:        1. ...  2. ...  3. ...
        Assumptions:  no login, data stays in your browser
        Done when:    you can add a habit and tick it off without leaving the page

        Shall I start?
```

## Install

These commands work in PowerShell, macOS and Linux terminals.

**Claude Code**

```sh
git clone https://github.com/furkanyasarr0/kebab-forge.git "$HOME/.claude/skills/kebab-forge"
```

**Codex and Antigravity** (both read the same folder)

```sh
git clone https://github.com/furkanyasarr0/kebab-forge.git "$HOME/.agents/skills/kebab-forge"
```

Then open a new session. To update later, run `git pull` inside that folder.

## Make it start more reliably

The agent decides when to load a skill, so it can sometimes skip one. To make that less likely, add this line to the file your agent reads in every session:

```text
Before starting on a new idea, project, feature or unclear request, use the kebab-forge skill first. Do not load it for questions, small clear tasks or steps of an approved plan. Do not run another planning skill for the same task.
```

| Agent | File |
|---|---|
| Claude Code | `~/.claude/CLAUDE.md` |
| Codex | `~/.codex/AGENTS.md` |
| Antigravity | `~/.gemini/GEMINI.md` |

You can also start it yourself with `/kebab-forge` in Claude Code or `$kebab-forge` in Codex.

## Good to know

- **It cannot compact for you.** When compacting makes sense, it gives you the `/compact` command to send yourself.
- **It is light on tokens.** The skill is about 600 words and is meant to load only when there is something to plan. It keeps itself short, not the questions it needs to ask.
- **It replies in your language.** The skill file is in English, the conversation does not have to be.
- **It is new.** If it behaves oddly in your agent, please [open an issue](https://github.com/furkanyasarr0/kebab-forge/issues) and say which agent you use.

## License

[MIT](LICENSE)
