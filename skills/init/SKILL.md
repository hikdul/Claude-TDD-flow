---
name: init
description: Set up tdd-flow in the current project — creates .claude/tdd-flow.md (commands, paths, models) by inspecting the repo. Use when the user runs /tdd-flow:init or tdd-flow reports a missing config.
disable-model-invocation: true
---

# tdd-flow init

Work in English; answer the user in their language.

1. If `.claude/tdd-flow.md` already exists, show it and ask before changing it.
2. Read `config-template.md` from this skill's base directory.
3. Inspect the repo to fill in the values (do not guess when unsure — ask):
   - rules file: `AGENTS.md` or `CLAUDE.md` (if only AGENTS.md exists, offer to
     create a `CLAUDE.md` containing `@AGENTS.md` so Claude Code loads it);
   - specs folder and runs folder (defaults: `docs/specifications`, `docs/agent-runs`);
   - source and test trees;
   - build / test / filtered test / architecture test commands for the stack
     (e.g. dotnet, npm/pnpm, pytest, go, cargo, maven/gradle);
   - stub convention for the language;
   - set `tests-hash` paths to the test trees.
4. Write `.claude/tdd-flow.md`, then run the build command once to confirm it works.
5. Suggest adding to `.claude/settings.json` an allow-list for the build/test
   commands so the test runner is not blocked by permission prompts
   (show the exact JSON; write it only if the user agrees).
6. Tell the user the next steps: `/tdd-flow:new-spec <title>` then `/tdd-flow:run <id>`.
