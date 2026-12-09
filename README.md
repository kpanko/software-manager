# Software Manager

A workflow system for managing personal software projects with Claude Code.
Keeps context alive across sessions and supports autonomous execution.

---

## The core idea

Claude Code is great at one task at a time but loses the plot on bigger
projects. This system gives it the structure to manage a full project:
a vision, milestones, saved state, and a coordinator that hands small,
well-defined jobs to agents.

---

## How it works

```
/vision          → guided conversation → VISION.md
/add-milestone   → planner agent drafts the NEXT milestone → you approve
/start-session   → the coordinator works through the milestone:
                     implementer → reviewer → merge → record → repeat
                   then stops at the milestone checkpoint:
                     you try the app → your feedback plans the next one
/end-session     → tidy up and save state
```

### Plan as you go

Only the next milestone is planned in detail. Later milestones stay as
one-line ideas, because what's needed becomes clear as you use what's
been built. The milestone checkpoint, where you try the app and say
what's wrong or missing, is your main input.

### Small jobs, small contexts

The main session is the **coordinator**. It never reads code. It reads
only the state files and short reports, so it can run a long session
cheaply. Real work goes to agents, each with one job and a fresh context
that ends when the job does:

| Agent | Job |
|---|---|
| `implementer` | One issue → own branch and worktree → tests → PR |
| `reviewer` | Reviews one change with fresh eyes, runs tests, approves or lists required changes |
| `planner` | Turns the vision, your feedback and the backlog into the next milestone's issues |

All three run on Opus. The coordinator may use Sonnet for clearly
mechanical issues. At most two implementers run at once, and only on
independent issues. Running in parallel finishes sooner but costs the
same quota, so one at a time is the default.

### No human code review

The agent reviewer is the gate. A change merges only when the reviewer
approves and the tests (and CI, if any) pass. Implementers must add
tests for each acceptance criterion, and the reviewer checks that the
tests exercise them. After two failed fix rounds, an issue is marked
blocked and the coordinator asks you.

### Only the coordinator writes state

Agents never edit VISION.md, MILESTONES.md, STATUS.md or DECISIONS.md.
They report decisions, newly found work and blockers, and the
coordinator records them. This keeps parallel branches free of merge
conflicts. Found work goes to the backlog for the next planning round.

---

## The four documents

These live in the managed project root and are the system's memory.

| File | What it holds | How often it changes |
|------|--------------|----------------------|
| `VISION.md` | Goals, non-goals, principles, tech constraints, architecture | Rarely |
| `MILESTONES.md` | Major phases, tasks, acceptance criteria, status | Per phase |
| `STATUS.md` | In-progress work, next up, blockers, key context | Per session |
| `DECISIONS.md` | Architectural decisions with context and rationale | Append-only |

**STATUS.md is the most important one.** It's the handoff document that
lets you pick up exactly where you left off after any gap.

---

## Setup

### Install the plugin (once)

```
/plugin marketplace add kpanko/software-manager
/plugin install software-manager
```

Restart Claude Code if the new skills don't appear in the `/` menu.

#### Upgrading from 0.1

`/kickoff` is gone: plan with `/add-milestone` and build with
`/start-session`. In existing projects, update CLAUDE.md with the
"Roles" section from `skills/setup-project/templates/project-CLAUDE.md`,
so agents know not to edit the state files.

#### Migrating from the old install.sh

If you previously installed via `install.sh`, remove the leftover
command files from Git Bash:

```bash
rm ~/.claude/commands/{vision,kickoff,start-session,end-session,add-milestone,create-issue,setup-github}.md
```

### Start a new managed project

In the new project directory, run:

```
/setup-project
```

This copies the scaffolding files (`VISION.md`, `MILESTONES.md`,
`STATUS.md`, `DECISIONS.md`, `GITHUB.md`) into the current directory
and sets up `CLAUDE.md`. Re-running it is safe — existing files are
never overwritten.

Then run `/vision`, then `/add-milestone` to plan the first milestone.

---

## GitHub integration (optional)

When a project has a GitHub repo, the system can use issues, labels and
milestones as the task layer instead of just MILESTONES.md.

### Why bother

- Issues outlive context resets — a task filed to the backlog can be picked
  up by an agent in a future session without re-explaining what it is
- Each issue body is the implementation plan the agent works from
- PRs reference and close issues automatically

### Setup (once per project)

```bash
# After creating the repo, in the project directory:
/setup-github
```

This creates the labels (`cc-generated`, `backlog`, `in-progress`,
`blocked`) and writes the repo to GITHUB.md.

All GitHub calls use `gh api` (the REST API), so the workflow runs the
same on your machine and in a cloud session, where `gh issue`, `gh pr`
and `gh project` are not available. There is no project board.

### How it fits the workflow

```
/add-milestone
  → creates a GitHub milestone and an issue per task (labeled backlog)

/start-session (coordinator)
  → labels an issue in-progress and dispatches an implementer
  → the implementer opens a PR with "closes #N"
  → the reviewer approves, CI passes, and the coordinator squash-merges
  → found work becomes new backlog issues

/create-issue
  → file a task to the backlog without implementing it now
```

### Without GitHub

Everything still works. Tasks live in MILESTONES.md, agents work on
local branches, and the coordinator merges them locally. Found work
goes under "Unscheduled" in MILESTONES.md.

---

## Realistic expectations

The quality of the output depends on the quality of VISION.md. A vague
vision produces a plausible-sounding plan that may not match
what you actually wanted. The `/vision` command is designed to pull out
enough detail to avoid this — but the more specific you are in that
conversation, the better.

Things that work well autonomously:
- Projects with clear requirements and standard patterns (CRUD apps,
  CLI tools, data pipelines, API integrations)
- Milestones where "done" has an objective definition

Things that need more user involvement:
- Projects where the design is the hard part (novel algorithms, UX-heavy
  interfaces)
- Anything requiring external credentials or services to be set up
- Decisions that depend on your personal taste

---

## Commands reference

| Command | When to use |
|---------|-------------|
| `/setup-project` | Starting a new managed project — copies scaffolding templates into the current directory |
| `/vision` | Starting a new project — generates VISION.md |
| `/add-milestone` | Plan the next milestone (or jot down a later idea) |
| `/start-session` | Start the coordinator on the current milestone |
| `/end-session` | Tidy up and save state |
| `/setup-github` | One-time GitHub label setup |
| `/create-issue` | File a task to the backlog without implementing it |
