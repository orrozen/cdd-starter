---
name: cdd-plan
description: Second step of the CDD loop. Turn an approved design log into a plan of small PRs, in merge order, with a risk level and a definition of done for each, saved to the project's dev/plan.md. Use when the user says "plan X", "break this into PRs", or a design log was just approved.
---

# CDD plan

Turn an approved design log into small PRs that can be reviewed and merged one at a time.

## 0. Find the CDD

The CDD is the folder with `AGENTS.md` and `projects/`: this repo, a `/cdd` folder in it, or the path the code repo's `AGENTS.md` points to (for example `../team-cdd/`). Follow the CDD's `AGENTS.md`. Ask the project, unless the user already said.

## 1. Read

- The project's design logs, newest first. Find the approved one for this work. If it's still `Draft`, stop: run `cdd-design` first.
- Anything in `dev/` the log links to.
- `dev/plan.md`, if it exists: continue it instead of starting over.
- In the code: similar past changes, to copy their shape and test style.

## 2. Break it down

Rules for each PR:

- **Small.** One focus, reviewable in one sitting. If it grows, split it.
- **Safe alone.** It builds and passes tests on its own, and can be merged without the next one.
- **In order.** Schema and API changes first, then logic, then wiring. If PRs stack, name each one's base branch.
- **Tested.** Tests go in the same PR as the code they cover.
- **Risk named.** LOW / MEDIUM / HIGH, with one line saying why. Risky changes go behind a feature flag where the codebase has them.

## 3. Write `projects/<project>/dev/plan.md`

```markdown
# <Project>: plan for <design log title>

Design log: [YYYY-MM-DD-<slug>](../design-log/YYYY-MM-DD-<slug>.md)

| # | PR | Repo | Base | Risk |
|---|----|------|------|------|
| 1 | <short title> | <repo> | main | LOW |

## PR 1: <short title>
- Scope: ...
- Done when: tests for ..., ...
- Risk: LOW, because ...
- Look at: `<file>` for the existing pattern
```

If the plan reveals a gap in the design, don't patch the design silently: add the question to the log's Q&A (if it's still a draft), or tell the user it needs a new log.

## 4. Get approval

Show the plan. When the user approves it, remind them to commit, and that `cdd-execute` is next.

## Done when

- [ ] Every PR has scope, done-when, risk and base
- [ ] The plan links to its design log
- [ ] The user approved the plan
