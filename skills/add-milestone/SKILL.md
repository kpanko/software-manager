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
repo. In GitHub mode, list the backlog issues not yet in any milestone
(use only `gh api` here; `gh issue` and friends aren't available in
cloud sessions):
```
gh api "repos/OWNER/REPO/issues?state=open&labels=backlog&milestone=none&per_page=100" \
  --jq '.[] | select(.pull_request | not) | "#\(.number) \(.title)"'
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
- The backlog list (GitHub mode: number and title; local mode: the
  "Unscheduled" section of MILESTONES.md)

Show the user the proposal compactly: goal, then each issue as title,
one line and dependencies, then backlog items pulled in, suggested
VISION.md changes, and open questions. Offer the full issue bodies if
they want them.

To revise, send the user's comments back to the same planner if the
session lets you continue a finished agent. If not, dispatch a new
planner with the same inputs plus its previous proposal and the user's
comments. Repeat until the user approves.

## 4. Write it down

1. If the planner suggested VISION.md changes and the user agreed, apply
   them.
2. In MILESTONES.md, make this milestone `in-progress` (or fill in its
   existing roadmap entry) with goal, acceptance criteria and a task
   list without issue numbers yet. Add any LATER ideas as one-line
   roadmap entries. If inserting it before existing milestones, renumber
   the ones after it. In GitHub mode only, also rename the ones that
   exist on GitHub (roadmap one-liners usually don't; skip a rename when
   the lookup returns nothing):
   ```
   NUM=$(gh api "repos/OWNER/REPO/milestones?state=all&per_page=100" \
     --jq '.[] | select(.title == "OLD TITLE") | .number')
   [ -n "$NUM" ] && gh api -X PATCH repos/OWNER/REPO/milestones/$NUM -f title="NEW TITLE"
   ```
3. Local mode: put each issue's body under its task in MILESTONES.md
   (implementers will get the text from there), and move any
   "Unscheduled" items the planner pulled in under this milestone. Then
   skip to step 6.

## 5. Create GitHub milestone and issues

GitHub mode only. Read OWNER/REPO from GITHUB.md.

**Reuse what already exists.** A previous attempt may have stopped part
way. Look the milestone up by title first, and create it only if it
isn't there:
```
MS=$(gh api "repos/OWNER/REPO/milestones?state=all&per_page=100" \
  --jq '.[] | select(.title == "M_: Name") | .number')
[ -z "$MS" ] && MS=$(gh api repos/OWNER/REPO/milestones -X POST \
  -f title="M_: Name" -f description="GOAL" --jq .number)
```
Then list the issues already in it:
```
gh api "repos/OWNER/REPO/issues?milestone=$MS&state=all&per_page=100" \
  --jq '.[] | select(.pull_request | not) | "#\(.number) \(.title)"'
```
For any planned issue already there (same title), record its number in
MILESTONES.md and don't create it again.

For each remaining issue in order, write its body to a temporary file
outside the repo, create it, and confirm it succeeds before the next:
```
gh api repos/OWNER/REPO/issues -X POST \
  -f title="TITLE" -F body=@/path/to/body.md \
  -f "labels[]=cc-generated" -f "labels[]=backlog" \
  -F milestone=$MS --jq .number
```
(`-F` sends the milestone as a number, which the API requires.)
Put "Depends on: #N" in the body's Notes once the issue it depends on
exists. Right after each issue is created, record its number in
MILESTONES.md: `- [ ] Title (#N)`. Never write a placeholder number. If
a command fails, stop and report the error; running /add-milestone
again picks up where it stopped.

For backlog issues pulled in, set the milestone and add a task line:
```
gh api -X PATCH repos/OWNER/REPO/issues/N -F milestone=$MS
```

## 6. Confirm

Commit MILESTONES.md (and VISION.md if changed) to the base branch with
`plan: M_ Name` and push in GitHub mode. Tell the user the milestone is
ready and that /start-session will work through it. If you were called
from the coordinator's checkpoint, return to its loop.
