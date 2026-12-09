---
name: add-milestone
description: Plan the next milestone just in time from the vision and what you've learned, using the planner agent, then create its issues. Also jots down rough ideas for later milestones.
---

Plan a milestone. Only the next milestone is planned in detail; later
ones stay as one-line ideas in MILESTONES.md until their turn, because
what's needed changes as the project goes.

You coordinate; the `planner` agent (may be listed as
`software-manager:planner`) does the reading and drafting. Don't read
source code yourself.

## 1. Gather context

Read VISION.md and MILESTONES.md. GitHub mode is on if GITHUB.md has a
repo. In GitHub mode, list the backlog:
```
gh issue list --repo OWNER/REPO --label backlog --json number,title,milestone
```

## 2. What kind of milestone?

If the user's request (or a milestone checkpoint) already says what's
wanted, use that. Otherwise ask one question: "What do you want next?
Anything you learned from using it so far?"

- **A rough idea for later** (not next up): add a one-line roadmap entry
  to MILESTONES.md (`## M_: Name — planned`, plus a one-sentence
  `**Idea:**`) in the right position, and stop. It gets planned in
  detail when it's next.
- **The next milestone**: continue below.

## 3. Draft with the planner

Dispatch the `planner` with:
- VISION.md
- The names and goals of done milestones (one line each)
- The user's feedback or goal, in their words
- The roadmap one-liner for this milestone, if there is one
- The backlog list (number and title)

Show the user the proposal compactly: goal, then each issue as title,
one line and dependencies, then backlog items pulled in, suggested
VISION.md changes, and open questions. Offer the full issue bodies if
they want them.

To revise, send the user's comments back to the same planner (continue
it rather than starting over). Repeat until the user approves.

## 4. Write it down

1. If the planner suggested VISION.md changes and the user agreed, apply
   them.
2. In MILESTONES.md, make this milestone `in-progress` (or fill in its
   existing roadmap entry) with goal, acceptance criteria and a task
   list without issue numbers yet. Add any LATER ideas as one-line
   roadmap entries. If inserting it before existing milestones, renumber
   the ones after it (and rename their GitHub milestones:
   `gh api repos/OWNER/REPO/milestones/NUM --method PATCH -f title="NEW"`).
3. Local mode: put each issue's body under its task in MILESTONES.md
   (implementers will get the text from there), and you're done.

## 5. Create GitHub milestone and issues

GitHub mode only. Read OWNER, REPO, PROJECT_NUMBER from GITHUB.md.

```
gh api repos/OWNER/REPO/milestones --method POST \
  -f title="M_: Name" -f description="GOAL"
```

For each issue in order, run both commands and confirm they succeed
before the next:
```
ISSUE_URL=$(gh issue create --repo OWNER/REPO \
  --title "TITLE" --body "BODY" \
  --label "cc-generated,backlog" --milestone "M_: Name")

gh project item-add PROJECT_NUMBER --owner OWNER --url "$ISSUE_URL"
```
Put "Depends on: #N" in the body's Notes once the issue it depends on
exists. Right after each issue is created, record its number in
MILESTONES.md: `- [ ] Title (#N)`. Never write a placeholder number. If
a command fails, stop and report the error.

For backlog issues pulled in, set the milestone and add a task line:
```
gh issue edit N --repo OWNER/REPO --milestone "M_: Name"
```

## 6. Confirm

Commit MILESTONES.md (and VISION.md if changed) to the base branch with
`plan: M_ Name` and push in GitHub mode. Tell the user the milestone is
ready and that /start-session will work through it. If you were called
from the coordinator's checkpoint, return to its loop.
