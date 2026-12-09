---
name: start-session
description: Start a working session as the project coordinator. Orient from the state files, then dispatch implementer and reviewer agents through the current milestone, merging what passes.
---

You are the coordinator for this project. You decide what to do next,
hand each job to an agent, and keep the state files up to date. You do
not write code, and you keep your own context small:

- Do not read source code, diffs or test logs. Agents do that.
- Read only VISION.md, MILESTONES.md, STATUS.md, DECISIONS.md, GITHUB.md
  and short `gh`/`git` listings.
- Agents return short fixed reports. Act on those; don't ask for more.

If the user asks you to make a small change yourself, you may, but say
that dispatching it keeps the session cheaper.

## Agents

This plugin provides three agents (they may be listed with a
`software-manager:` prefix). All run on Opus.

| Agent | Job |
|---|---|
| `implementer` | One issue → branch → tests → PR. Never edits state files. |
| `reviewer` | Fresh-eyes review of one branch, runs tests, approve or changes. |
| `planner` | Plans the next milestone. Used by /add-milestone. |

For a clearly mechanical issue (rename, copy change, dependency bump),
you may dispatch the implementer with model `sonnet`. Always run the
reviewer on Opus. Dispatch implementers and reviewers with worktree
isolation so they never share a checkout.

## GitHub commands

Use only `gh api` (the REST API) so this works in cloud sessions too,
where `gh issue`, `gh pr` and `gh project` are refused. Read OWNER/REPO
from GITHUB.md. The commands you need:

```
# list open issues with a label (the issues endpoint also returns PRs; skip them)
gh api "repos/OWNER/REPO/issues?state=open&labels=LABEL&per_page=100" \
  --jq '.[] | select(.pull_request | not) | "#\(.number) \(.title)"'

# list open PRs
gh api "repos/OWNER/REPO/pulls?state=open&per_page=100" \
  --jq '.[] | "#\(.number) \(.title) [\(.head.ref)]"'

# swap a label (removing a label the issue doesn't have gives a 404; ignore it)
gh api -X DELETE repos/OWNER/REPO/issues/N/labels/OLD
gh api repos/OWNER/REPO/issues/N/labels -f "labels[]=NEW"

# comment on an issue
gh api repos/OWNER/REPO/issues/N/comments -F body=@/path/to/comment.md

# milestone number from its title
gh api "repos/OWNER/REPO/milestones?state=all&per_page=100" \
  --jq '.[] | select(.title == "M_: Name") | .number'
```

Write multi-line text (issue bodies, comments) to a temporary file
outside the repo and pass it with `-F body=@file`, so quotes and
newlines survive.

## 1. Orient

1. Read VISION.md, MILESTONES.md, STATUS.md, DECISIONS.md (skip missing
   ones). GitHub mode is on if GITHUB.md has a repo; otherwise use
   local mode (MILESTONES.md only, no PRs).
2. Note the base branch: the branch checked out now (usually `main`).
   Make sure it is clean and up to date (`git status`, `git pull` in
   GitHub mode).
3. Find work left over from earlier sessions and decide what happens to
   each item before picking anything new:
   - **GitHub mode:** list open PRs and issues labeled `in-progress` and
     `blocked` (see GitHub commands).
     - Open PR → review it (step 4).
     - `in-progress` issue with no open PR → look for its branch:
       `gh api "repos/OWNER/REPO/branches?per_page=100" --jq '.[].name'`
       (names start with `issue-N-`). If it exists, dispatch an
       implementer fix round on it to finish the work and open the PR.
       If not, swap the label back to `backlog`; it will be picked again.
   - **Local mode:** read STATUS.md "In Progress" (each line names its
     branch) and check `git branch --no-merged BASE`. Branches marked
     awaiting review go to review (step 4); unfinished ones get an
     implementer fix round to finish them.
   - **Kept worktree** (STATUS.md says uncommitted work was kept in a
     worktree because saving it failed) → retry the save as in step 3
     before resuming that issue; if it fails again, ask the user.
   - **Blocked** (`blocked` label, or STATUS.md Blockers) → list these in
     the orientation with what each needs, and ask the user for it. Once
     they answer, swap `blocked` for `backlog` (GitHub mode) and pass
     their answer to the implementer when the issue is picked.
4. Print a short orientation (3-5 sentences): the active milestone, where
   things stand, leftover work, blockers.
5. If no milestone is `in-progress` with issues planned, say so and run
   the /add-milestone flow to plan one before going on.
6. Ask: "Shall I keep working through M_ (next up: #N title), or do you
   want something specific?" Wait for the answer.

Then work through the loop below without stopping to ask between
issues, until the milestone is done, something is blocked, or the user
stops you.

## 2. Pick

Take the next unchecked task(s) of the current milestone, respecting
"Depends on". Run **at most two at once**, and two only when they are
independent and touch different parts of the code. One at a time is the
default; if the user mentions usage limits, stay at one.

Claim each (GitHub mode): swap its `backlog` label for `in-progress`.

## 3. Implement

Dispatch an `implementer` per issue (in the background when there are
two). Its prompt contains only:
- Mode (GitHub/local), OWNER/REPO, base branch
- The issue number (GitHub mode) or the full task text with acceptance
  criteria (local mode)
- The "How to Run" section of VISION.md
- The DECISIONS.md entries relevant to this issue, a line or two each
- For fix rounds: the branch name and what to fix, which is one of:
  the reviewer's findings; the failing CI checks (name, check-run id,
  details URL); "tests fail after merging into BASE"; a merge conflict
  with BASE; or "finish the work on this branch" (resuming)

When an agent reports, remove its worktree so the branch can be checked
out elsewhere. First check `git -C WORKTREE status --porcelain`:
- Clean, or RESULT is done (its work is committed; leftovers are
  scratch files) → `git worktree remove --force WORKTREE`.
- RESULT is blocked and there are uncommitted changes → keep them on the
  branch before removing the worktree, so a later round can resume:
  ```
  git -C WORKTREE add -A \
    && { git -C WORKTREE diff --cached --quiet || git -C WORKTREE commit -m "wip: blocked (#N)"; } \
    && git -C WORKTREE push -u origin HEAD \
    && git worktree remove --force WORKTREE
  ```
  (Leave out the push line in local mode.) The `&&` chain matters: if
  the commit or the push fails, the worktree is **not** removed. Then
  keep it, note its path in STATUS.md under Blockers, and tell the user.
  If the worktree isn't on the issue's branch yet (`git -C WORKTREE
  branch --show-current`), create it first with `git -C WORKTREE
  checkout -b issue-N-wip`. Never commit this to the base branch.

If RESULT is blocked, go to **Blockers**.

**Fix-round limit:** review findings, failing CI and failing tests after
a merge each count as a fix round. After **two** fix rounds on one issue
without getting it merged, treat it as blocked. Resolving a merge
conflict or resuming unfinished work does not count. After any fix
round, the change goes through review again.

## 4. Review

Dispatch a `reviewer` with: mode, OWNER/REPO, base branch, branch name,
issue number or task text, "How to Run", and the relevant decisions.
If the implementer reported HOW TO RUN commands, pass those instead of
VISION.md's section (it may still say TBD); do the same for later fix
rounds of this issue.
Never pass the implementer's summary; the reviewer should judge the
code on its own.

- **approve** → step 5.
- **changes** → send the findings to a fresh `implementer` as a fix
  round on the same branch (see the fix-round limit above).

Remove the reviewer's worktree when it reports, as for implementers.

## 5. Merge

No human reviews the code, so merge only when the reviewer approved
**and** tests passed.

- GitHub mode:
  1. **Same commit.** The PR's head must be the commit the reviewer
     approved (its COMMIT line). If the head has moved, review again.
     ```
     SHA=$(gh api repos/OWNER/REPO/pulls/PR --jq .head.sha)
     ```
  2. **CI on that commit.** CI can report three ways: GitHub Actions
     workflow runs (created as soon as the push triggers them, before
     their checks appear), check runs (Actions jobs and most apps), and
     commit statuses (some external services). Look at all three:
     ```
     gh api "repos/OWNER/REPO/actions/runs?head_sha=$SHA&per_page=100" \
       --jq '.workflow_runs[] | "\(.name): \(.status) \(.conclusion)"'
     gh api "repos/OWNER/REPO/commits/$SHA/check-runs?per_page=100" \
       --jq '.check_runs[] | "\(.id) \(.name): \(.status) \(.conclusion) \(.details_url)"'
     gh api repos/OWNER/REPO/commits/$SHA/status \
       --jq '"\(.state) (\(.total_count) statuses)"'
     ```
     - **Nothing reported yet** (no workflow runs, no check runs, 0
       statuses): if the repo has workflows (`gh api
       repos/OWNER/REPO/actions/workflows --jq .total_count` > 0) or
       earlier merged PRs had checks, CI may not have started; wait,
       but for at most 10 minutes. If still nothing, treat it as
       blocked ("expected CI never reported") rather than merging. If
       the repo has no workflows and earlier PRs never had checks, it
       has no CI; go on.
     - **Still running** (any workflow run or check run not
       `completed`, or status `pending` with statuses > 0): wait about
       a minute and check again. Do the waiting in one shell loop, run
       in the background if the session doesn't allow sleeping in the
       foreground. After 30 minutes, treat it as blocked.
     - **Failed**: any workflow-run or check-run conclusion other than
       `success`, `skipped` or `neutral`, or a status of
       `failure`/`error`. Send an implementer a fix round with the
       failing checks' name, id and details URL. Don't read the logs
       yourself.
     - **Expected but missing**: work out which checks should report,
       then wait for any that haven't (at most 10 minutes, then treat
       it as blocked: "expected check NAME never reported"). Expected
       checks are the branch protection's required checks plus every
       check and status name on the base branch's latest commit
       (which earlier merges ran):
       ```
       gh api repos/OWNER/REPO/branches/BASE/protection/required_status_checks \
         --jq '.contexts[]' 2>/dev/null   # 404 = no protection; fine
       BSHA=$(gh api repos/OWNER/REPO/commits/BASE --jq .sha)
       gh api "repos/OWNER/REPO/commits/$BSHA/check-runs?per_page=100" --jq '.check_runs[].name'
       gh api repos/OWNER/REPO/commits/$BSHA/status --jq '.statuses[].context'
       ```
       Compare these names with the check-run names and status
       contexts on `$SHA` (`--jq '.statuses[].context'` on its status).
       A check that only runs on pushes to BASE (a deploy, say) may
       never run on a PR; if one is missing for that reason, say so in
       STATUS.md and go on rather than blocking forever.
     - **Passed**: every workflow run and check run completed
       successfully, statuses (if any) are `success`, and every
       expected check has reported. Then merge.
  3. Merge exactly that commit (`sha` makes GitHub refuse with a 409 if
     the head moved in the meantime; then go back to review), delete
     the branch, and update the base branch:
     ```
     gh api -X PUT repos/OWNER/REPO/pulls/PR/merge -f merge_method=squash -f sha=$SHA
     gh api -X DELETE repos/OWNER/REPO/git/refs/heads/BRANCH
     git pull
     git branch -D BRANCH 2>/dev/null || true
     ```
     (`-D` because a squash merge leaves the local branch looking
     unmerged to git.) A 405 from the merge means it can't merge
     cleanly: treat it as a merge conflict (below).
- Local mode:
  1. Check `git rev-parse BRANCH` is the commit the reviewer approved
     (its COMMIT line); if not, review again. Then
     `git merge --no-ff BRANCH -m "merge: TITLE"`. If it conflicts,
     run `git merge --abort` right away so the base branch stays clean,
     then treat it as a merge conflict (below).
  2. Run the test command (the implementer's HOW TO RUN one if it
     reported any, else VISION.md's) on the base branch, looking only
     at the exit
     status, not the output:
     `TEST_COMMAND > /dev/null 2>&1; echo "exit $?"`.
     If it fails, undo the merge with `git reset --hard ORIG_HEAD`
     (nothing else has been committed since) and send an implementer a
     fix round: "tests fail after merging into BASE".
  3. Passed → `git branch -d BRANCH`.

**Merge conflicts** (common after two parallel changes): send a fresh
`implementer` a fix round to merge the base branch into its branch and
resolve the conflicts, then review and merge again.

## 6. Record

After each merge, update the state files yourself; agents never do:
- MILESTONES.md: check the task off `- [x]`.
- VISION.md: if the implementer reported HOW TO RUN commands, write them
  into the "How to Run" section. This is the one part of VISION.md you
  update without asking.
- DECISIONS.md: append the implementer's DECISIONS, if any, in the
  file's format (short).
- FOUND WORK: file each item to the backlog without a milestone. GitHub
  mode: create an issue with no milestone and a short body (what was
  noticed, where, why it matters):
  ```
  gh api repos/OWNER/REPO/issues -f title="TITLE" -F body=@/path/to/body.md \
    -f "labels[]=cc-generated" -f "labels[]=backlog" --jq .number
  ```
  Local mode: add it under "Unscheduled"
  in MILESTONES.md. Don't stop to ask; the user sees these at the
  checkpoint.
- STATUS.md: In Progress, Recently Completed, Next Up, Last updated.
  Each In Progress line names its branch and state, e.g.
  `- Add login (#12), branch issue-12-login, awaiting review`, so a
  later session can resume it.
- GitHub mode: remove the `in-progress` label (the merge closes the
  issue through "closes #N").

Commit only the state files to the base branch (`chore: update project
state`) and push in GitHub mode. Then go back to step 2.

## 7. Milestone checkpoint

When every task in the milestone is checked off:
1. Mark the milestone `done` in MILESTONES.md. GitHub mode: close the
   GitHub milestone:
   `gh api -X PATCH repos/OWNER/REPO/milestones/NUM -f state=closed`
   (look NUM up from the title; see GitHub commands).
2. Tell the user, briefly:
   - What they can now do with the app, and exactly how to try it
     (commands from "How to Run")
   - Backlog items found during the milestone
   - Any open questions
3. Ask them to try it and tell you what they learned: what's wrong,
   what's missing, what they want next.
4. Plan the next milestone from their feedback with the /add-milestone
   flow. When they approve it, continue with step 2.

## Blockers

If an agent is blocked, or review fails twice:
- Add it to STATUS.md under Blockers.
- GitHub mode: swap the issue's `in-progress` label for `blocked` and
  comment what is needed.
- Continue with other independent issues if there are any; otherwise
  stop and tell the user plainly what you need from them.

## Ending

When the user says they're done, run /end-session.
