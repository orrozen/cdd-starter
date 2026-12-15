---
name: cdd-execute
description: Third step of the CDD loop. Implement the next PR from the project's dev/plan.md in the code repo, with tests, and keep dev/task-status.md in the CDD up to date. Use when the user says "execute the plan", "start PR 2", "continue X", or a plan was just approved.
---

# CDD execute

Build the plan one PR at a time, and keep the status in the CDD so the next session (or the next person) can pick it up.

## 0. Find the CDD

The CDD is the folder with `AGENTS.md` and `projects/`: this repo, a `/cdd` folder in it, or the path the code repo's `AGENTS.md` points to (for example `../team-cdd/`). Follow the CDD's `AGENTS.md`. Ask the project, unless the user already said.

## 1. Read

- `projects/<project>/dev/plan.md`. If there's no approved plan, stop: run `cdd-plan` first.
- `projects/<project>/dev/task-status.md`, if it exists. It says what's done.
- The design log the plan links to. The PR must follow it.

Ask which PR to work on; suggest the first one that isn't done and whose base is ready.

## 2. Build one PR

In the code repo, on a new branch from the PR's base:

- Write the tests from the plan's "done when" first, then the code.
- Stay inside the PR's scope. Something else needs fixing? Note it in the status file; don't fold it in.
- Run the tests. Don't open the PR until they pass.
- Open the PR. In its description, link the design log.

If the code shows the design was wrong, stop and tell the user. Don't drift from the log quietly: the fix is a new question in the log or a new log.

## 3. Update `projects/<project>/dev/task-status.md`

```markdown
| # | PR | Branch | Status | Link | Notes |
|---|----|--------|--------|------|-------|
| 1 | <short title> | <branch> | Open | <PR URL> | |
```

Status: Not started, In progress, Open, Merged. The code host is the source of truth: check it before you mark anything Merged.

## Done when

- [ ] The PR's tests pass and the PR is open, linked to the design log
- [ ] `task-status.md` is up to date
- [ ] The user is reminded to commit the CDD change, and that `cdd-review` is next
