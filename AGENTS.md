# Agent rules — Browser Extension Engineering Standard

> *Every feature must be measurable. Every release must be recoverable. Every change must preserve the product's integrity.*

## Mandatory Engineering Safety Rules

### 1. Stable baseline
- Never modify `main` directly for features/fixes — branch first (`/git-workflow`)
- Always preserve a known stable baseline (last release tag)
- Never overwrite the only recoverable version; never force-push shared branches or delete published tags without explicit authorization

### 2. Feature isolation
- Large features are decomposed into manageable, independently reviewable branches
- Keep changes scoped; don't mix unrelated modifications
- Use feature flags for experimental/uncertain features (`/feature-management`)

### 3. Rollback readiness
- Every significant change has a documented recovery strategy (`/release-management`)
- Preserve release tags and submission artifacts
- Prefer `git revert` on shared history; `reset` only on local unpushed work
- Data/storage migrations must be reversible or have a documented recovery build
- Test rollback paths before high-risk releases

### 4. Release protection
- `/release-audit` (17 evidence-backed checks) runs before every release; critical failures block
- Release freeze honored: only justified fixes during freeze window
- Validate Chrome, Firefox and Edge — installed ≠ compatible
- Audit permissions and accessibility; verify analytics privacy
- Never publish an unvalidated release; store submission always needs explicit human approval

### 5. Product feedback
- Monitor feature adoption and regressions via VVEs (`/product-analytics`)
- Compare metrics against pre-defined baselines; pre-define rollback criteria before exposure (`/experimentation`)
- Investigate negative signals; recommend retain/improve/revert on evidence
- Low usage ≠ dissatisfaction — check value depth before killing niche features

### 6. Reporting
- Report all failed checks and unresolved risks — never hidden
- Every real-world bug → propose skill improvement (reproducible example + justification)

## Skill routing

1. Unknown scope → `/engineering-audit` first; it produces the scored baseline and identifies which skills apply.
2. Then route by task:

- New feature / refactor / "clean this up" → `/code-quality`
- Large feature, experiment, flag, feature removal → `/feature-management`
- "Should we keep this?" / post-release metrics / experiment results → `/experimentation`
- Manifest permissions, host patterns → `/permission-governance`
- "Add language X" / locale issues → `/i18n`
- "Make it accessible" / a11y issues → `/accessibility`
- HTML/metadata/structured content → `/seo-in-code`
- `chrome.*`/`browser.*` APIs, manifest portability, store prep → `/cross-browser`
- "Track usage" / KPIs / instrumentation / impact reports → `/product-analytics`
- Branches, commits, PRs, merges, git recovery → `/git-workflow`
- Release planning, freeze, rollback, "can we revert?" → `/release-management`
- Release incident, corrupted data, lost artifacts → `/disaster-recovery`
- Before release / after changes / regressions → `/testing`
- "How good is this extension?" → `/engineering-audit`
- "Ready to release?" / version bump → `/release-audit` FIRST, then `/versioning`

## Execution hierarchy

```
code-quality → permission-governance → i18n → accessibility → security
→ cross-browser → seo-in-code → product-analytics → feature-management
→ testing → engineering-audit → release-audit
→ release-management → versioning
```

Parallel/ongoing: `/experimentation` wraps flagged features end-to-end; `/git-workflow` applies to every change; `/disaster-recovery` only during incidents.

Skip skills that don't apply — but **never skip `/release-audit` + `/versioning` before a release**, and never skip rollback planning on MINOR/MAJOR or data-migration releases.
