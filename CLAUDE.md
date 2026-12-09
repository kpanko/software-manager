# Software Manager

This repo is a Claude Code marketplace plugin that provides a
coordinator-and-agents project management workflow.

## Structure

```
.claude-plugin/        Plugin and marketplace manifests
  plugin.json
  marketplace.json

agents/                Subagents the skills dispatch — auto-discovered
  implementer.md       One issue → branch → tests → PR
  reviewer.md          Fresh-context review of one change
  planner.md           Plans the next milestone (read-only)

skills/                One folder per skill — Claude Code auto-discovers these
  vision/              /vision — capture project vision
  start-session/       /start-session — the coordinator loop
  end-session/         /end-session
  add-milestone/       /add-milestone — just-in-time milestone planning
  create-issue/        /create-issue
  setup-github/        /setup-github
  setup-project/       /setup-project — bootstrap a new managed project
    templates/         Scaffold files copied by /setup-project
```

## Workflow

- Bootstrap a managed project with `/setup-project`
- Plan the next milestone with `/add-milestone`
- Begin each session with `/start-session` (the main session coordinates;
  agents do the work)
- End each session with `/end-session`
- Only the coordinator edits the state files; agents report back
