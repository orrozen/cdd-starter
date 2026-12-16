# cdd-starter

**Give your AI agent the history and context, not just the how.** A minimal Context-Driven Development (CDD) starter.

Talk: AiDevTLV 2026 — "Why our agents got worse… and the repo structure that fixed it"

## The idea

An agent only gets it when it has your **history and context**, not just the **how**. The code already holds the how. What is missing is the onboarding a new teammate would get: the decisions, the trade-offs, the things you tried and dropped.

CDD puts that onboarding in a repo of decisions next to your code (or a folder inside it), in git.

- **Cheap on tokens.** The agent greps the slice it needs instead of loading whole wiki pages.
- **Stays up to date.** Your dev workflow (design → plan → execute → review) writes back to it, so it changes when the code changes. The four skills for that loop are in this repo.

## The four rules

1. **Newcomer test.** Log only what a smart newcomer, human or agent, would undo without knowing why.
2. **Read before code.** The agent reads the project intro and the design log before any source file.
3. **Argue in markdown.** No code before an approved design log. Questions stay in the file, with their answers.
4. **Frozen in time.** Once implementation starts, the design freezes. Add an "Implementation Results" section below it. If the decision changes, write a new log that overrides it. Keep each log to about 80 lines and put the detail in `dev/`, linked.

## Layout

```
AGENTS.md                  how agents work in this repo (CLAUDE.md points here)
projects/<name>/
  INTRO.md                 what the project is, status, links
  design-log/              dated decisions: YYYY-MM-DD-<slug>.md
  dev/                     deep technical detail, plan and task status, linked from the design log
  pm/ qa/ ux/ data/        product, test, UX and data notes
system/                    architecture and glossary, verified against the code
postmortems/               one dated entry per incident
templates/                 design-log and postmortem templates
.claude/skills/
  cdd-design/              loop 1: write a design log before any code
  cdd-plan/                loop 2: break the approved log into small PRs
  cdd-execute/             loop 3: build one PR at a time, keep task status
  cdd-review/              loop 4: check the PR against the log and the product requirements
  update-design-log/       turn a discussion from outside the loop into a log entry
```

## Quickstart (one Sunday)

1. **Copy it.** Click "Use this template", or copy the files into a `/cdd` folder.
2. **Write one project.** Copy `projects/_example` to `projects/<your-project>`, fill in `INTRO.md`, and write one design log for the decision your team re-explains most often.
3. **Point your agent at it.** Keep `AGENTS.md` (and `CLAUDE.md`) at the root, and add the line below to each code repo's `AGENTS.md`. Start your next task with `/cdd-design`. After the task, commit the CDD change.

## How to adopt

- **Separate repo.** Best when one team's decisions span several code repos. Clone it next to the code and add the path to each code repo's `AGENTS.md`.
- **A `/cdd` folder in a monorepo.** Best when the code lives in one place. Decisions get reviewed in the same PR as the code.

Either way: it's markdown in git. Review it like code.

The line for each code repo's `AGENTS.md` (change the path to where your CDD is):

```markdown
Before you write any code, read the project's INTRO.md and design log in ../team-cdd/. Follow ../team-cdd/AGENTS.md.
```

## Using the skills

The skills are in `.claude/skills/`, so Claude Code finds them when you work in this repo. You usually work in a code repo, though: copy the folders into that repo's `.claude/skills/`, or into `~/.claude/skills/` to have them everywhere. They find the CDD through the line in the code repo's `AGENTS.md`.

- `/cdd-design <project>`: reads the project's history and context, asks its questions in the log, and writes a design log. No code until you approve it.
- `/cdd-plan`, `/cdd-execute`, `/cdd-review`: the rest of the loop. Each reads the logs first and writes back what it learned.
- `update-design-log`: paste a meeting summary, chat thread or PR discussion and ask Claude to log the decision.

## License

MIT, see [LICENSE](LICENSE).
