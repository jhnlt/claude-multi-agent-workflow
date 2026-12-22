# code-quality-kit notes

## What the plugin does

It checks your uncommitted changes before they can be committed.

| Piece | Name | Job |
|---|---|---|
| Command | `/code-quality-kit:check` | Runs the whole workflow and gives a **Ready** or **Needs work** verdict |
| Agent | `code-reviewer` | Reviews the changes; told never to edit files |
| Agent | `unit-tester` | Writes and runs tests; told to change test files only |
| Skill | `review-rubric` | Defines High, Medium and Low findings and the report format |
| Hook | `quality-gate.js` | Blocks `git add` and `git commit` until the current changes have passed the check |

The hook is a guard rail against committing unchecked work by accident. It reads the command
Claude is about to run, so it is not a security boundary and does not cover git run outside Claude Code.

## Install

The plugin currently lives in `course-api/`. From the repository root, in Claude Code:

```
/plugin marketplace add ./course-api
/plugin install code-quality@code-quality-kit
```

## A scoping decision: the reviewer cannot use Edit or Write

`code-reviewer` gets `Read`, `Grep`, `Glob` and `Bash`. `unit-tester` also gets `Edit` and `Write`.

**Why:** the reviewer judges the code, so it should not be able to quietly change what it is judging.
Fixes happen only after you approve them. It keeps `Bash` because it needs `git diff`, `git status`
and `npm run lint`.

**Limit:** `Bash` can still change files, so "read-only" rests on the agent's instructions and is not
enforced by its tool list. The same is true of the tester staying out of source files.

## Parallel and sequential steps

**In parallel: review and tests.** Neither needs the other's output, so running them together saves
time. It also keeps the two opinions independent, which makes it meaningful when a failing test and a
review finding agree. The one overlap is that the tester may add test files during the review, so the
reviewer is told to treat tests as secondary.

**In sequence: everything after that.**

1. **Combine the results** only once both agents finish, because cross-checking needs both reports.
2. **Unlock git** only after a **Ready** verdict.
3. **Apply fixes** only after a **Needs work** verdict and your approval.
4. **Run tests and lint again, then review again,** because both must see the fixed code before git is unlocked.
