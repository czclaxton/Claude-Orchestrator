# Claude Orchestrator

[![Tests](https://github.com/czclaxton/Claude-Orchestrator/actions/workflows/test.yml/badge.svg)](https://github.com/czclaxton/Claude-Orchestrator/actions/workflows/test.yml)

Claude Orchestrator is a Claude Code plugin. The main session acts as the *architect*: it writes a five-part spec for each implementation task and routes it to one of three model lanes. Before the session reports done, a read-only `reviewer` checks the accumulated diff against the spec.

| Lane | Model | Invocation | Route here when |
|---|---|---|---|
| Routine | **Sonnet** | `routine` agent (default) | The spec fully determines the outcome: boilerplate, wiring, CRUD, mechanical edits |
| Complex | **Opus** | `complex` agent | Judgment the spec can't capture decides the outcome, but a wrong call is cheap to catch: non-trivial algorithms, hard debugging, real design choices |
| Critical | **Fable** | `critical` agent | That, **and** mistakes are expensive or hard to reverse: concurrency, security-sensitive paths, data migrations, wide refactors |
| Review | **Opus** | `reviewer` agent | Before commitment boundaries, and always once at the end of a deliverable |

> Unofficial personal tool. Not affiliated with or endorsed by Anthropic. "Claude", "Opus", "Sonnet", and "Fable" are Anthropic's model names, used here only to describe which model each lane runs on.

**Status** — v1.0.38. The author still uses it daily. No further work is planned.

## What is code here?

- [hooks/session-start.js](hooks/session-start.js) reports testing mode and missed session handoffs. It calls [hooks/version-check.js](hooks/version-check.js) to check for plugin updates.
- [scripts/file-lesson-records.js](scripts/file-lesson-records.js) scans, commits and pushes lesson records. Its [23 `node:test` cases](scripts/file-lesson-records.test.js) include a rejected push between two Git clones and unstaging a record after a failed commit.
- [scripts/check.sh](scripts/check.sh) runs structural checks. [scripts/sync-plugin.sh](scripts/sync-plugin.sh) syncs the local plugin installation.

Run the tests from the repo root:

```sh
node --test scripts/file-lesson-records.test.js
```

The agents, commands and skills are Markdown instructions that Claude Code loads. Where they talk about cost, they state design intent; nothing has been measured. An unquoted colon followed by a space in one agent's frontmatter silently disabled its model and tool settings. A controlled comparison with another agent in the same session isolated the cause. [Read the debugging account.](CONTRIBUTING.md#3-bump-the-plugin-version-every-time)

## Origin

This project started in August 2026 from the MIT-licensed [DannyMac180/fable-advisor](https://github.com/DannyMac180/fable-advisor) plugin, which supplied the lane-routing pattern, the reviewer agent and the core of the orchestration skill. Later commits added the lesson-filing script and tests, session hooks, the `/wrap-up`, `/catch-up` and `/plan` commands, opt-in testing mode, and instructions for using external engines. They also changed the final review's default model from Fable to Opus.

## The five-part spec

Each implementation lane starts without the session's conversation, so the session includes all five parts in the handoff:

1. **Objective** — what to build or change, one paragraph
2. **Files** — exact paths to create or modify
3. **Interfaces** — signatures, types, or API shapes the code must match
4. **Constraints** — project conventions, things not to touch
5. **Verification** — the command(s) that prove it works

## Install

```
claude plugin marketplace add czclaxton/Claude-Orchestrator
claude plugin install claude-orchestrator@claude-orchestrator
```

Then, in a Claude Code session, set up short command names (one-time):

```
/claude-orchestrator:setup
```

This creates two small relay files in `~/.claude/commands/` so `/wrap-up` and `/catch-up` work
directly instead of needing the full `/claude-orchestrator:` prefix. Safe to re-run — it never
overwrites a file you've customized yourself.

Updating an existing installation to the latest release:

```
claude plugin marketplace update claude-orchestrator
claude plugin update claude-orchestrator@claude-orchestrator
```

Then start your session as the architect:

```
/model opus
```

## Requirements

- **Claude Code**, with access to at least one Claude model. Set the model in each agent's frontmatter to one your account can use.
- If a pinned model is unavailable, Claude Code falls back to the session model. Check the session's agent listing to see which model a lane uses.
- Heads-up, separately: a global `"model": "opusplan"` setting in `~/.claude/settings.json` (Opus while planning, Sonnet during execution) silently demotes the architect to Sonnet the moment it starts delegating — the exact opposite of what this pattern assumes. Use a plain `"model": "opus"` instead if you're running this plugin.

Model resolution order in Claude Code: `CLAUDE_CODE_SUBAGENT_MODEL` env var → per-invocation `model` parameter → agent frontmatter → session model.

**Local artifacts:** this plugin runs across many different projects, most of which aren't its own repo. Any file it creates to support the process itself (plans, phase notes) rather than the deliverable you asked for defaults to local-only via `.git/info/exclude` — never committed, never added to your project's own `.gitignore`. The actual deliverable files go through normal review and version control like anything else.

## Use it

With the session on Opus, ask for work. To write a spec first, run:

```
/claude-orchestrator:plan
```

The planning command asks about unresolved decisions and writes the five-part spec. When you ask for implementation, the session selects a lane, reads its diff and checks its verification evidence.

To make the doctrine always-on, add one line to your project's `CLAUDE.md`:

```
You are the architect — minimize your own token volume. Delegate all
implementation through the orchestration skill's routing table (never
type code yourself), delegate broad codebase exploration to
read-only agents, verify evidence before accepting any lane's report,
and ask a reviewer to check the diff before reporting any deliverable done.
```

## Starting and ending a session: /wrap-up and /catch-up

(These short names come from the one-time `/claude-orchestrator:setup` step in Install, above.)

- **`/wrap-up`** — run before `/clear`. Writes a local `RESUME-PROMPT.md` so a fresh session can
  pick up where you left off, sweeps plugin friction/findings into your notes if testing mode is
  on (below), and ends by telling you to `/clear`.
- **`/catch-up`** — a deliberate "catch me up" for the current project: reads `RESUME-PROMPT.md`,
  checks real git state, and summarizes what's open and what's next.

A `SessionStart` hook backs `/wrap-up` up automatically: if the previous session was cleared
without running it, the next session opens with a reminder — a nudge, not a guarantee, since
nothing can intercept `/clear` before it happens. `/wrap-up` is the one manual habit this plugin
asks of you.

**Testing mode** (opt-in, off by default): `/claude-orchestrator:testing-mode on`, `off`, or
`status`. This manages a one-line file at `~/.claude/orchestrator-testing.md`: the absolute path to
`lessons.md` in your Notes directory. Use a **private, dedicated Notes repo**. `/wrap-up` writes
anonymized records with receipts to `records/<YYYYMMDD-HHMMSS>.md` beside that file, scans them,
then commits and **pushes directly to the repo's default branch**; it does not open lesson PRs or
append to `lessons.md`. This applies to existing testing-mode configurations after updating too.
Before first use, create a private `records/.scan-terms` with one client/project name per line for
the local scan; never publish that list. You can create or delete the config file by hand.

## Commitment boundaries and the final review

The session consults the `reviewer` before architecture decisions, migrations and API designs, and when a problem has resisted two attempts. At the end of every deliverable, the reviewer reads the accumulated diff in a fresh context and returns one of three verdicts: ship, fix first or rethink.

All four agents use Claude models by default, so the final review is a fresh-context check, not an independent one: it catches assumptions the session built up, not blind spots that all Claude models share. To add another vendor's coding agent, name it and its role in your `CLAUDE.md`. The session can ask it for a second review or give it a fully specified implementation task. [External engine instructions](skills/orchestration/SKILL.md#external-engines-optional)

## Choosing your models

To change a lane's model, edit the `model:` line in its file under `agents/`. For example, to use Fable for final review, set this line in `agents/reviewer.md`:

```
model: fable
```

Sessions load agent files from `~/.claude/plugins/cache/`. A plugin update replaces edits made there. To keep your settings across updates, fork this repo, edit the agent files in your fork and point your marketplace at it.

## FAQ

**Does this work on claude.ai?** No — subagent model routing is Claude Code only (CLI, desktop, VS Code, web).

**Why does final review default to Opus?** Every deliverable gets a review, and on plans where Fable is pay-as-you-go a Fable pin would bill for each one. Opus is included in every current plan. Raise the pin if yours includes Fable. The author has not measured the cost or quality of these model assignments.

## License

MIT
