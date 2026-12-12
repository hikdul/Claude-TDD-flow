---
name: new-spec
description: Create a new tdd-flow spec file (NNN-name.md) from the template, written in English, together with the user. Use when the user runs /tdd-flow:new-spec or asks to write a new spec for tdd-flow.
argument-hint: <short title or description of the feature>
disable-model-invocation: true
---

# tdd-flow new spec

Request: `$ARGUMENTS`

1. Read `.claude/tdd-flow.md` (missing -> tell the user to run `/tdd-flow:init`).
2. The spec is written in **English**. If the request is in another language,
   translate it; talk to the user in their language.
3. Next number: highest `NNN-` prefix in `specs-dir` + 1, three digits.
   File name: `NNN-kebab-case-title.md`.
4. Read `spec-template.md` from this skill's base directory, the project rules
   file and the code related to the feature, then fill every section. Acceptance
   criteria are behavior statements whose ids read like test names.
5. Anything you cannot determine from the request or the code (business rules,
   edge cases, out of scope) -> ask the user, in one round of questions, before writing.
6. Write the file, show the acceptance criteria, and tell the user:
   review/edit it, then run `/tdd-flow:run NNN`.
Do not write tests or code here.
