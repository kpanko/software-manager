---
name: create-issue
description: Draft and file a GitHub issue for a task, adding it to the project backlog.
---

Draft and file a GitHub issue for a task, adding it to the project backlog.
Use this when you want to capture an idea or task without implementing it immediately.

## Steps

1. If the user provided a description as an argument, use it as the starting
   point. Otherwise ask: "What's the task? Describe it briefly."

2. Draft the issue:

   **Title:** short, imperative ("Add user auth", "Fix race condition in cache")

   **Body:**
   ```markdown
   ## Context
   [Why this needs to be done. What problem it solves.]

   ## Approach
   [How to implement it — enough detail that an agent can pick this up cold
    and know where to start. Reference specific files, functions, or patterns
    if relevant.]

   ## Acceptance criteria
   - [ ] [concrete, testable criterion]
   - [ ] [...]

   ## Notes
   [Constraints, references, related issues, or anything else relevant.]
   ```

3. Show the draft to the user. Ask: "Does this look right?"
   Revise until approved.

4. Read GITHUB.md for the repo. If it isn't configured (local mode), add
   the task under "Unscheduled" in MILESTONES.md instead, with its body
   indented under it, then stop: tell the user it will be considered
   when /add-milestone plans the next milestone.

5. Check which GitHub milestones exist (use only `gh api`; `gh issue`
   isn't available in cloud sessions):
   ```
   gh api repos/OWNER/REPO/milestones --jq '.[] | "\(.number) \(.title)"'
   ```
   If milestones exist, ask the user which one this issue belongs to
   (or "none / backlog" if it's not tied to a milestone yet).

6. Write the body to a temporary file outside the repo, then create the
   issue:
   ```
   gh api repos/OWNER/REPO/issues -X POST \
     -f title="TITLE" -F body=@/path/to/body.md \
     -f "labels[]=cc-generated" -f "labels[]=backlog" \
     -F milestone=NUMBER \
     --jq .html_url
   ```
   Leave out the `-F milestone=NUMBER` line for no milestone.

   If you gave it a milestone, add it as a task under that milestone in
   MILESTONES.md, `- [ ] Title (#N)`, so the coordinator picks it up,
   and commit MILESTONES.md (`plan: add #N`).

7. Output the issue URL. Issues without a milestone wait in the backlog;
   /add-milestone pulls them into a milestone when they fit, or the user
   can ask the coordinator (/start-session) to do it next.
