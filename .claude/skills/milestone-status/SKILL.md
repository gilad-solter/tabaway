---
name: milestone-status
description: Report what's left on a GitHub milestone for Tabaway — open issues grouped by their Project board status, plus a link to the milestone's context doc. Use when the user asks "what's left on <milestone>", "milestone status", "how's <phase> going", or "what's remaining for launch".
---

# Milestone Status — what's left

Mechanics are in the `github-projects-integration` memory.

## Step 1 — Resolve the milestone

List milestones and match the user's wording:

```
gh api repos/gilad-solter/tabaway/milestones --jq '.[] | {title, number, open: .open_issues, closed: .closed_issues, due: .due_on}'
```

## Step 2 — List its issues with board status

```
gh issue list --repo gilad-solter/tabaway --milestone "<title>" --state all --json number,title,state,labels --limit 100
```

Cross-reference each with its Project status:

```
gh project item-list 1 --owner gilad-solter --format json
```

## Step 3 — Report

Group **open** issues by Project status (Backlog / Ready / In progress), show
counts, and list Done/closed separately as completed. Lead with the headline:
"X of Y done, Z in flight". Note any open issue NOT on the board (untracked) and
its type (`feature`/`bug` label).

End with a pointer to the milestone's context doc:
`docs/milestones/<kebab-slug-of-title>.md` (read it if the user wants the
requirements/design recap, or note it's missing if the file doesn't exist).
