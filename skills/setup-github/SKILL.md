---
name: setup-github
description: One-time setup - create the GitHub labels the workflow uses and record the repo in GITHUB.md.
---

One-time setup for GitHub mode: create the labels the workflow uses and
record the repo. Run it once after creating the repo. Use only `gh api`
(REST), so it works in cloud sessions too.

## Steps

1. Detect the repo from git remote:
   ```
   git remote get-url origin
   ```
   Parse `owner/repo` from the URL. Confirm with the user.

2. Create the labels. A 422 error means the label already exists; that's
   fine, go on:
   ```
   gh api repos/OWNER/REPO/labels -f name=cc-generated -f color=0075ca -f description="Created by automated agent"
   gh api repos/OWNER/REPO/labels -f name=backlog      -f color=e4e669 -f description="Not yet started"
   gh api repos/OWNER/REPO/labels -f name=in-progress  -f color=0052cc -f description="Being worked on"
   gh api repos/OWNER/REPO/labels -f name=blocked      -f color=d93f0b -f description="Blocked, needs input"
   ```

3. Write the config to GITHUB.md:
   ```
   repo: owner/repo
   ```

4. Tell the user setup is done. Status lives in the issue labels
   (backlog, in-progress, blocked) and in GitHub milestones; there is no
   project board.
