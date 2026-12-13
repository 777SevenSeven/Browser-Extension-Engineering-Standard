# Contributing — Browser Extension Engineering Standard

This repo evolves through real extension work. Skills are not static documentation — they encode lessons learned from actual bugs, audits and releases.

## How skills improve

1. **Trigger**: an agent finds a real problem in an extension (bug, a11y barrier, security hole, i18n breakage) that the current skill didn't catch.
2. **Proposal**: the agent documents the failure — what was asked, what happened, root cause, reproducible example.
3. **Update**: add the lesson to the relevant skill (workflow step, anti-pattern, validation check) or a reference file.
4. **Validation**: the update is checked against at least one real extension before becoming part of the standard.

## Rules for skill changes

- Keep `SKILL.md` concise — push deep detail into `references/` files (loaded on demand).
- Frontmatter `description` must say **when to use** the skill — routing depends on it.
- Every skill follows the standard structure: Objective · When to use · When not to use · Workflow · Rules · Validation · References.
- Never weaken a binding rule to make a task pass.
- Update `README.md` skill table and `AGENTS.md` routing when adding/removing skills.

## Repo layout

```
skills/<name>/SKILL.md          — agent-facing skill definition (+ references/ as needed)
standards/                      — shared conventions all skills defer to
templates/                      — report formats (audit, release notes)
examples/                       — real before/after cases (good-practices/, anti-patterns/)
```
