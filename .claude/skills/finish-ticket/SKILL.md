---
name: finish-ticket
description: Wrap up a completed ticket — commit the work directly to main with a Closes #n reference so GitHub auto-closes the issue (and the Project board moves it to Done) once the user pushes. Use when the user says "finish the ticket", "wrap up", "we're done with this one", or "ship it".
---

# Finish Ticket — commit to main, user pushes, board auto-moves to Done

Mechanics (IDs, gh recipes) are in the `github-projects-integration` memory. Run
this after the implementation/fix work for an issue is complete and verified.

**No branches, no PRs.** Work is committed directly to `main` locally. The user
pushes `main` from their IDE. There is no "In Review" step.

## Step 1 — Confirm the issue number

You should have it from `whats-next`. If not, ask which issue this ticket is for.

## Step 2 — Commit to main

Stay on `main` (do **not** create a feature branch). Stage and commit the work.

The commit message **must** contain `Closes #<issue-#>` so GitHub auto-closes
the issue once the commit lands on the default branch. End the commit message
with:

```
Co-Authored-By: Claude Opus 4.8 <noreply@anthropic.com>
```

**Do not push.** The user pushes `main` from the IDE.

## Step 3 — Report

Tell the user:
- The work is committed to `main` locally with `Closes #<issue-#>`.
- They need to **push `main` from the IDE**.
- On push, GitHub auto-closes the issue and the Project's built-in
  **"Issue closed → Done"** workflow moves the ticket to **Done**
  automatically — no board action from you, and no In Review step.

Do **not** move the ticket on the board yourself. The push (→ issue close) is
the trigger; until the user pushes, the ticket correctly stays **In progress**.
