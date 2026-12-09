# Project Management

This project uses a coordinator-and-agents workflow. These files hold
its state:

| File | Purpose | Stability |
|------|---------|-----------|
| `VISION.md` | Goals, non-goals, architecture, how to run | Changes as you learn |
| `MILESTONES.md` | Current milestone in detail, later ones as ideas | Changes per milestone |
| `STATUS.md` | In-progress work, next steps, blockers | Changes per session |
| `DECISIONS.md` | Architectural decision log | Append-only |
| `GITHUB.md` | GitHub repo config (optional) | Set once |

## Roles

- **Coordinator** (the main session, via `/start-session`): picks work,
  dispatches agents, merges what passes review, and is the **only** one
  that edits the files above.
- **Agents** (`implementer`, `reviewer`, `planner`): each does one small
  job and reports back. Agents must **not** edit VISION.md,
  MILESTONES.md, STATUS.md, DECISIONS.md or GITHUB.md; they report
  decisions, found work and blockers to the coordinator instead.

## Sessions

- `/start-session` — orient, then work through the current milestone.
- `/end-session` — tidy up and save state. Skip it only if nothing changed.
- `/add-milestone` — plan the next milestone from what you've learned.
- `/create-issue` — file a task to the backlog without doing it now.

Do not modify VISION.md without discussing it with the user, except
its "How to Run" section, which the coordinator keeps current from what
implementers report.

## GitHub Integration (optional)

If `GITHUB.md` is configured (run `/setup-github` once), tasks are
GitHub issues, each implemented on its own branch and PR, reviewed by
an agent and merged automatically when tests pass. Status lives in
issue labels and GitHub milestones.

Use only `gh api` (the REST API) for GitHub. `gh issue`, `gh pr` and
`gh project` are not available in cloud sessions.
