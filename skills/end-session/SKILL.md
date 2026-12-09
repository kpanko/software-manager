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
   - Work is on a branch or open PR → leave it; the next /start-session
     will pick it up from review. GitHub mode: keep the `in-progress`
     label and add a short comment on where it stands:
     `gh api repos/OWNER/REPO/issues/N/comments -F body=@/path/to/comment.md`
   - Abandoned or deferred → GitHub mode: swap `in-progress` for
     `backlog` (a 404 on the delete just means the label wasn't there):
     ```
     gh api -X DELETE repos/OWNER/REPO/issues/N/labels/in-progress
     gh api repos/OWNER/REPO/issues/N/labels -f "labels[]=backlog"
     ```

3. **Worktrees.** Run `git worktree list` and remove any agent worktrees
   left behind (`git worktree remove --force PATH`), then
   `git worktree prune`. Their commits stay on their branches.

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
