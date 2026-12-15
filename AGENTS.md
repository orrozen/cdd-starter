# AGENTS.md

This repo holds the **history and context** behind our code: decisions, trade-offs and incidents. Read it before you read source.

## Session start

1. Ask the user their role (dev, PM, QA, UX, data) and which project this session is about, unless they already said. The role decides where you write: PM in `pm/`, QA in `qa/`, UX in `ux/`, data in `data/`, dev in `design-log/` and `dev/`.
2. Read `projects/<project>/INTRO.md`.
3. Before you write any code, read the project's design log in `projects/<project>/design-log/`, newest first. Grep for the topic at hand instead of loading everything.
4. Only then open source files. If the code and a design log disagree, say so; don't silently pick one.

## Conventions

- **Newcomer test.** Log only what a smart newcomer would undo without knowing why.
- **Read before code.** Intro and design log come before any source file.
- **Argue in markdown.** No code before an approved design log. Ask your questions in the file; when answering, keep the question and add the answer.
- **Frozen in time.** A design log stays true to the time it was written. Once implementation starts, never rewrite it: append `## Implementation Results` below the design. If the decision changes, write a new log that overrides it, and set the old one's status to `Superseded by <new log>`.
- **Short logs.** About 80 lines per log at most. Deep detail goes in `dev/`, linked.
- **Link, don't copy.** Tickets, designs and dashboards live in their own tools. Link to them.
- Design-log file names: `YYYY-MM-DD-<short-slug>.md`. Structure: see `templates/design-log.md`.

## The loop

Skills in `.claude/skills/` run the work and write back to this repo, so it stays up to date:

| Skill | Reads | Writes |
|-------|-------|--------|
| `cdd-design` | Intro, design logs, `pm/`, `system/`, `postmortems/`, code | A new design log, with open questions |
| `cdd-plan` | The approved design log | `dev/plan.md`: small PRs, in order |
| `cdd-execute` | `dev/plan.md` | Code in the code repo, `dev/task-status.md` |
| `cdd-review` | Design log, product requirements, plan, PR diff | Findings; `## Implementation Results` in the log |
| `update-design-log` | A pasted discussion | A log entry for a decision made outside the loop |

## After work

Before you finish, remind the user to:
1. Update the design log (new entry, or append Implementation Results).
2. Commit the change to this repo.

## Boundaries

Never:
- Copy ticket, spec or design-tool content into this repo. Link to it.
- Rewrite a design section after implementation has started. Append, or write a new log that overrides it.
- Edit `system/` without first verifying the change against the code.
- Delete a question from a design log, even if it was answered "no".

## Doc index

| Path | What's there |
|------|--------------|
| `projects/<p>/INTRO.md` | What the project is, status, links |
| `projects/<p>/design-log/` | Dated decisions, with Q&A and results |
| `projects/<p>/dev/` | Deep technical detail, plan and task status, linked from logs |
| `projects/<p>/pm/`, `qa/`, `ux/`, `data/` | Product, test, UX and data notes |
| `system/` | Architecture and glossary |
| `postmortems/` | One dated entry per incident |
| `templates/` | Design-log and postmortem templates |
| `.claude/skills/` | The loop skills and `update-design-log` |
