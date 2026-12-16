---
name: cdd-review
description: Last step of the CDD loop. Check a PR against the project's design log and product requirements (did we build the right thing?), not only for local bugs. When the work is done, append Implementation Results to the design log. Use when the user says "review PR X", "check this against the design", or a PR from the plan was just opened.
---

# CDD review

Check that a PR builds what the design log and the product requirements say, then write back what actually shipped.

## 0. Find the CDD

The CDD is the folder with `AGENTS.md` and `projects/`: this repo, a `/cdd` folder in it, or the path the code repo's `AGENTS.md` points to (for example `../team-cdd/`). Follow the CDD's `AGENTS.md`. Ask the project and the PR, unless the user already said.

## 1. Read the intent before the diff

- The design log the PR links to, and the logs it overrides or that override it.
- The product requirements: `projects/<project>/pm/`. If it only links to a spec in another tool, open the link if you can reach it; if you can't, say so in the review.
- `dev/plan.md`: this PR's scope and "done when".
- Then the PR diff.

## 2. Check it

For each point, say whether it holds, with `file:line` from the diff:

- **Product requirements.** Does the behavior do what the requirements ask? Is any requirement missing, or done differently?
- **Design log.** Does it follow the decisions? Does it bring back an option the log's Trade-offs rejected?
- **Plan.** Are the PR's "done when" items met? Did the scope grow or shrink?

The code and the requirements are what's true now; a doc can be wrong. If they disagree, don't pick one silently: say which, and ask.

## 3. Report

List what doesn't match, most serious first. For each one, say which it is:

- **Built wrong.** The PR should change. Say what.
- **Changed on purpose.** The decision changed. That needs a new design log that overrides the old one, not an edit to the old one.

Update the PR's row in `dev/task-status.md`.

## 4. Write back the results

When the plan's last PR is merged (or the user says the work is done), append to the design log:

```markdown
## Implementation Results

_Appended YYYY-MM-DD. The design above is frozen._

- What shipped, linked PRs.
- What changed from the design, and why.
- Surprises, and follow-ups.
```

Don't edit the sections above it. Keep it short; detail goes in `dev/`, linked.

## Done when

- [ ] The PR is checked against the requirements, the design log and the plan
- [ ] Every mismatch is reported as built wrong or changed on purpose
- [ ] `task-status.md` is updated; Implementation Results appended if the work is done
- [ ] The user is reminded to commit the CDD change
