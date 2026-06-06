# Milestones

Each GitHub milestone (Phase 1, Phase 2, …) has one doc here holding its richer
context: product requirements, mock/design links, and technical design notes that
don't fit in GitHub's plain-text milestone description. `CLAUDE.md` is the overall
architecture source of truth; these docs hold the per-milestone detail.

## Convention

- File name = milestone title lowercased, kebab-cased: `Phase 1` → `phase-1.md`.
- Create from `_TEMPLATE.md`.
- Commit mock images alongside the doc (e.g. `phase-1/mock-tray.png`) and reference
  them with relative links.
- When working any ticket assigned to a milestone, read that milestone's doc first
  for shared context.

The `milestone-status` skill links here when reporting what's left on a milestone,
and `whats-next` reads the doc when starting a ticket that has a milestone.
