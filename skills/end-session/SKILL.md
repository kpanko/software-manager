---
name: end-session
description: Wrap up the session - settle in-flight work, clean up worktrees, make sure the state files are current, and commit them.
---

Wrap up the session. The coordinator keeps the state files current as it
goes, so this is mostly about loose ends.

1. **In-flight agents.** If an implementer or reviewer is still running,
   tell the user and ask whether to wait for it or stop it. Don't leave
   one running unmentioned.

2. **Unfinished issues.** For each issue that was started but not merged:
   - Work is on a branch or open PR → leave it, and list it under In
     Progress in STATUS.md with its branch and state (awaiting review,
     or unfinished), so the next /start-session resumes it. GitHub
     mode: also keep the `in-progress`
     label and add a short comment on where it stands:
     `gh api repos/OWNER/REPO/issues/N/comments -F body=@/path/to/comment.md`
   - Abandoned or deferred → GitHub mode: swap `in-progress` for
     `backlog` (a 404 on the delete just means the label wasn't there):
     ```
     gh api -X DELETE repos/OWNER/REPO/issues/N/labels/in-progress
     gh api repos/OWNER/REPO/issues/N/labels -f "labels[]=backlog"
     ```

3. **Worktrees and branches.** Run `git worktree list`. For each agent
   worktree left behind, check `git -C PATH status --porcelain` first:
   - Clean → `git worktree remove PATH`. Its commits stay on its branch.
   - Uncommitted changes (an agent was interrupted) → don't discard
     them. Commit them to that worktree's branch as work in progress,
     push in GitHub mode, then remove the worktree, so the next session
     can resume from the branch:
     ```
     git -C PATH add -A \
       && { git -C PATH diff --cached --quiet || git -C PATH commit -m "wip: interrupted (#N)"; } \
       && git -C PATH push -u origin HEAD \
       && git worktree remove --force PATH
     ```
     (Leave out the push line in local mode.) If it isn't on an issue
     branch yet, `git -C PATH checkout -b issue-N-wip` first. Never
     commit this to the base branch. List the branch in STATUS.md In
     Progress as unfinished.

     If the commit or push fails, the chain stops and the worktree is
     kept, which is what you want: nothing is lost. The same chain is
     safe to run again later: it skips the commit when there's nothing
     left to commit and just retries the push. Record its path in
     STATUS.md In Progress ("uncommitted work kept in worktree PATH")
     and tell the user. The next /start-session retries the save before
     resuming that issue.

   Then `git worktree prune`, and delete agent branches (`issue-*`,
   `task-*`, and `worktree-*` ones Claude Code made for agent
   worktrees) that are already merged into the base branch. Leave every
   other branch alone; it may be yours. `git branch -d` refuses anything
   unmerged:
   ```
   git branch --merged BASE --format='%(refname:short)' \
     | grep -E '^(issue-|task-|worktree-)' | xargs -r git branch -d
   ```

4. **STATUS.md.** Bring it up to date: In Progress, Recently Completed
   (trim old ones), Next Up from MILESTONES.md, Blockers / Open
   Questions, and Key Context (anything non-obvious the next session
   needs; remove stale context). Set "Last updated" to today.

5. **Check the other files.** Make sure merged tasks are checked off in
   MILESTONES.md and decisions from this session are in DECISIONS.md.
   If a milestone finished, it should already be closed; if not, close
   it as the coordinator's checkpoint does.

6. **Commit.** On the base branch, stage only the state files that
   changed (VISION.md, MILESTONES.md, STATUS.md, DECISIONS.md), commit
   as `chore: end of session`, and push in GitHub mode. Skip if nothing
   changed. If other uncommitted files are lying around, ask the user
   instead of committing them; agent work belongs on its own branch.

7. **Report** in a few lines: what got merged, what is in flight or
   blocked, and what's next.
