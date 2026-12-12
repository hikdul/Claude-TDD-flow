# tdd-flow — spec-driven TDD for Claude Code

A Claude Code plugin that runs your feature work as:

```
spec ─▶ 1 test author writes tests + empty stubs        (opus)
     ─▶ 2 test runner confirms RED                      (haiku)
     ─▶ 3 implementer writes code, respecting arch rules (sonnet)
     ─▶ 4 test runner: build + tests + arch tests        (haiku)
          └─ failed? back to 3 (max 2 retries, escalates to opus)
     ─▶ 5 you review; type `close` to close the spec
```

The **mediator** is your main Claude session, driven by the `/tdd-flow:run`
skill (subagents cannot launch subagents, so the coordinator has to be the main
session). Each step is a separate subagent with its own model and permissions:

| Agent | Step | Default model | Can write |
|---|---|---|---|
| `tdd-test-author` | 1 | opus | tests + empty stubs |
| `tdd-test-runner` | 2, 4 | haiku | nothing (Bash/Read only) |
| `tdd-implementer` | 3 | sonnet → opus on retries | production code only |

The implementer cannot quietly change tests: the runner hashes the test tree
after RED and fails the attempt with `TESTS_TAMPERED` if it changed.

Everything is written in English. You can talk to Claude in any language; it
translates and works in English.

## Install (once per machine)

Inside Claude Code:

```
/plugin marketplace add ~/Workspace/claude-tdd-flow
/plugin install tdd-flow@tdd-flow-marketplace
```

(Or push this repo to GitHub and use `/plugin marketplace add <user>/claude-tdd-flow`.)
After editing the plugin, run `/plugin marketplace update tdd-flow-marketplace`
and restart Claude Code.

## Use in a project

```
/tdd-flow:init                       # once: creates .claude/tdd-flow.md
/tdd-flow:new-spec <what you want>   # writes docs/specifications/NNN-*.md
/tdd-flow:run NNN                    # runs steps 1–4, stops for your review
close                                # closes the spec after you approve
```

Not happy at step 5? Just describe what is wrong; the mediator routes it to the
test author (requirement change) or the implementer (code change).

Runs are resumable: state lives in `docs/agent-runs/<spec>/state.md`, so
`/tdd-flow:run NNN` in a new session continues where it stopped.

## Choosing models

Edit the `models:` block in the project's `.claude/tdd-flow.md`:

```yaml
models:
  test-author: opus
  test-runner: haiku
  implementer: sonnet
  implementer-escalation: opus
max-green-attempts: 3
```

Values: `opus`, `sonnet`, `haiku`, `inherit` (same as your session).

## What is project-specific

Only `.claude/tdd-flow.md` (commands, paths, stub convention, models) and your
rules file (`AGENTS.md`/`CLAUDE.md`). The plugin itself contains no project
knowledge, so the same install works for .NET, Node, Python, etc.

## Layout

```
.claude-plugin/plugin.json, marketplace.json
agents/   tdd-test-author.md  tdd-test-runner.md  tdd-implementer.md
skills/   run/ (mediator)  new-spec/ (+ template)  init/ (+ config template)
```
