# tdd-flow project config

Read by the tdd-flow mediator and its subagents. Edit the values for this
project. Keep the keys; agents look them up by name.

```yaml
rules-file: AGENTS.md            # project rules: architecture, conventions, traps
specs-dir: docs/specifications   # specs live here as NNN-name.md
runs-dir: docs/agent-runs        # one folder per spec run (state + reports)

src-paths: [src]                 # production tree (implementer may write here)
test-paths: [tests]              # test tree (only the test author may write here)

commands:
  build: "<build command>"
  test: "<full test command>"
  test-filtered: "<test command filtering by name, use {filter}>"
  architecture: "<architecture test command, or empty>"
  tests-hash: "git ls-files -z -co --exclude-standard -- tests | sort -z | xargs -0 sha256sum | sha256sum"

stub-convention: "<how an empty stub body looks, e.g. throw new NotImplementedException();>"

models:                          # any of: opus, sonnet, haiku, inherit
  test-author: opus
  test-runner: haiku
  implementer: sonnet
  implementer-escalation: opus   # used from attempt 2 on
max-green-attempts: 3            # first try + 2 retries
```

## Project notes for the agents
- <conventions or traps not already in the rules file>
