---
name: cdd-design
description: First step of the CDD loop. Read a project's full history and context (intro, design logs, product requirements, system docs, postmortems), explore the code read-only, argue the open questions in markdown, and write a new design log. No code until the log is approved. Use when the user says "design X", "start a design for X", "how should we build X", or starts new work on a project.
---

# CDD design

Turn a request into an approved design log before anyone writes code.

## 0. Find the CDD

The CDD is the folder with `AGENTS.md` and `projects/`: this repo, a `/cdd` folder in it, or the path the code repo's `AGENTS.md` points to (for example `../team-cdd/`). Follow the CDD's `AGENTS.md`. Ask the user's role and the project, unless they already said.

## 1. Read the history and context first

Read before you explore any code:

- `projects/<project>/INTRO.md`.
- Every file in `projects/<project>/design-log/`, oldest first, so you see how decisions evolved. Skip logs marked `Superseded`, but read the logs that replaced them.
- The product requirements: `projects/<project>/pm/`. If it only links to a spec in another tool, open the link if you can reach it; if you can't, say so.
- The files in `system/` that touch this area (`glossary.md` is almost always worth it).
- `postmortems/`: grep for this area's modules and flows. Read the "What an agent should know" section of each match. The design must not bring a known failure back.

## 2. Explore the code (read-only)

Find the entry points, data model, callers and feature flags for the area, with `file:line` references. Don't change code in this step. When the code and a doc disagree, trust the code and say which doc is stale.

## 3. Argue in markdown

Put every open question in the log's Q&A section as `**Q (agent):**`. Ask the user one at a time, and add each answer under its question as `**A (human):**`. Keep every question, even the ones answered "no". Don't guess an answer.

## 4. Write the design log

Copy `templates/design-log.md` to `projects/<project>/design-log/YYYY-MM-DD-<short-slug>.md` (today's date), `Status: Draft`.

- Keep it to about 80 lines. It's the short version: put long detail (current-state walkthrough, schemas, diagrams) in `projects/<project>/dev/<slug>.md` and link it.
- Trade-offs: what you rejected and why. That's the part a newcomer would undo.
- Link tickets, specs and designs; don't copy them.
- If this overrides an older log, link it, and set the old log's status to `Superseded by <this log>`.
- Leave a section empty rather than invent content.

## 5. Get approval

Show the log. When the user approves it, set `Status: Approved`. Then remind them to commit it, and that `cdd-plan` is next.

## Done when

- [ ] Intro, all design logs, product requirements, relevant `system/` and postmortems read
- [ ] Every question in the Q&A has an answer, or is marked `**A:** open`
- [ ] The log is approved by the user, or the open questions blocking approval are listed
