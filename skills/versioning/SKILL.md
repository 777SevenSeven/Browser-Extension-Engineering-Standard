---
name: versioning
description: Manage browser extension versioning and releases — semantic versioning, manifest.json version field, changelog, git tags, release notes, rollback strategy, breaking-change detection. Use when bumping versions, preparing a release, writing changelogs, or deciding MAJOR/MINOR/PATCH. Never bump without a documented semver reason.
---

# Versioning & Release Management

## Objective

Every release is deliberate: correct semver bump, accurate changelog, manifest version in sync, release notes users can act on.

## When to use

- "Bump version" / "prepare release" / "new version"
- Writing or updating CHANGELOG
- Deciding whether a change is PATCH/MINOR/MAJOR
- After `/testing` passes and `/engineering-audit` gate is satisfied

## When not to use

- Deciding what to build (that's upstream)
- Store submission itself (human approval gate — see README rules)

## Semver for extensions

| Bump | Trigger | Examples |
|---|---|---|
| PATCH (x.y.Z) | Bug fix, no behavior/API change | Fix crash, correct typo, perf tweak |
| MINOR (x.Y.0) | Backward-compatible feature | New option, new locale, new content-script rule |
| MAJOR (X.0.0) | Breaking change | Removed setting, changed data format, dropped browser support, permission model change |

Extension-specific rules:

- **Store review reality**: every version goes through store review — batch compatible changes into MINOR releases rather than spamming PATCHes
- **manifest `version` must match** the release version (and obey store limits: 1-4 dot-separated ints, each 0-65535)
- **Breaking for users ≠ breaking for API**: removing a user-facing setting is MAJOR even though no code API changed
- **Data migrations**: if stored data format changes incompatibly, that's MAJOR regardless of feature size

## Workflow

### 1. Determine the bump

Review the diff since last tag. Classify each change; the highest classification wins. Write the justification — "PATCH because X" — before touching files.

### 2. Update version surfaces

- `manifest.json` → `version`
- `package.json` → `version` (keep in sync)
- Any in-UI version display
- Check for hardcoded version strings elsewhere (grep the old version)

### 3. Changelog

Append to `CHANGELOG.md` under `## [x.y.z] - YYYY-MM-DD`:

- `Added` / `Changed` / `Fixed` / `Security` / `Deprecated` / `Removed`
- User-facing language, not commit-log language
- Credit nothing internal; note locale coverage changes ("Added Romanian (ro) locale")

### 4. Git hygiene

- Tag: `git tag -a vX.Y.Z -m "..."` on the release commit
- Commit message style follows repo convention
- Never rewrite published tags

### 5. Release notes

Draft notes for store listing "what's new" field: concise, benefit-first, under store character limits. Flag any new permissions prominently — stores review permission changes harder.

### 6. Rollback plan

Know the previous version's tag before releasing. For MINOR/MAJOR or any data-migration release, produce `templates/rollback-plan.md` from **Release-Safety-Standard** (`/release-management` there) — full procedure lives in the sibling repo. For data-migration releases, document whether downgrade is safe (schema versioning).

## Rules

- No version bump without a changelog entry explaining it
- Manifest version and package.json version must match
- Never skip versions silently; never reuse a published version number
- Breaking changes require migration notes or explicit deprecation path
- Store submission requires explicit human approval — this skill prepares, never submits

## Validation

- `manifest.json` version parses and matches package.json
- Changelog entry exists and is accurate vs. the actual diff
- Tag created; release notes drafted
- `engineering-audit` run before MAJOR releases
