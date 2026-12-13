# Agent rules — Browser Extension Engineering Standard

> *Every feature must be measurable. Every release must be recoverable. Every change must preserve the product's integrity.*

## Checklist chain (mandatory handoff)

Work in this repo follows `CHECKLIST.md` at the repo root — run it top to bottom for engineering tasks. **When the checklist completes, continue to the next repo's checklist** — the chain is:

`Growth → Browser-Extension-Engineering → Browser-Extension-QA → Release-Safety → README-Engineering → (loop to Growth)`

Do not stop at this repo's boundary if the user's goal spans the full product lifecycle — the checklist's Handoff section names the next repo. Each repo's checklist prescribes its own verification standards; finishing one without starting the next is an incomplete task unless the user scoped the work to this repo only.

This repo covers **build quality and product measurement**. The delivery-safety layer (git workflow, feature flags, experimentation, release management, disaster recovery) lives in the sibling repo **Release-Safety-Standard** — its skills are referenced below where relevant.

## Mandatory Engineering Safety Rules

### 1. Stable baseline
- Never modify `main` directly for features/fixes — branch first (Release-Safety-Standard `/git-workflow`)
- Always preserve a known stable baseline (last release tag)
- Never overwrite the only recoverable version; never force-push shared branches or delete published tags without explicit authorization

### 2. Feature isolation
- Large features are decomposed into manageable, independently reviewable branches (Release-Safety-Standard `/feature-management`)
- Keep changes scoped; don't mix unrelated modifications
- Use feature flags for experimental/uncertain features

### 3. Rollback readiness
- Every significant change has a documented recovery strategy (Release-Safety-Standard `/release-management`)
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
- Publication to stores is orchestrated exclusively by Release-Safety-Standard `/release-governance` — skills here produce evidence and artifacts, they never submit packages or flip listings live on their own initiative

### 5. Product feedback
- Monitor feature adoption and regressions via VVEs (`/product-analytics` + Release-Safety-Standard `/experimentation`)
- Compare metrics against pre-defined baselines; pre-define rollback criteria before exposure
- Investigate negative signals; recommend retain/improve/revert on evidence
- Low usage ≠ dissatisfaction — check value depth before killing niche features

### 6. Reporting
- Report all failed checks and unresolved risks — never hidden
- Every real-world bug → propose skill improvement (reproducible example + justification)

## Skill routing

1. Unknown scope → `/engineering-audit` first; it produces the scored baseline and identifies which skills apply.
2. Then route by task:

- New feature / refactor / "clean this up" → `/code-quality`
- Manifest permissions, host patterns → `/permission-governance`
- "Add language X" / locale issues → `/i18n`
- "Make it accessible" / a11y issues → `/accessibility`
- HTML/metadata/structured content → `/seo-in-code`
- `chrome.*`/`browser.*` APIs, manifest portability, store prep → `/cross-browser`
- "Track usage" / KPIs / instrumentation / impact reports → `/product-analytics`
- Install/update page, onboarding, what's-new, review CTA, lifecycle surfaces → `/onboarding`
- Before release / after changes / regressions → `/testing`
- "How good is this extension?" → `/engineering-audit`
- "Ready to release?" / version bump → `/release-audit` FIRST, then `/versioning`

**Release-Safety-Standard** (sibling repo):

- Branches, commits, PRs, merges → `/git-workflow`
- Large feature, flag, feature removal → `/feature-management`
- Experiment, adoption metrics, keep/kill → `/experimentation`
- Release planning, freeze, rollback → `/release-management`
- Release incident, recovery → `/disaster-recovery`

## Execution hierarchy

```
code-quality → permission-governance → i18n → accessibility → security
→ cross-browser → seo-in-code → product-analytics → testing
→ engineering-audit → release-audit → versioning
```

Full lifecycle (spanning both repos):

```
git-workflow → feature-management → experimentation → [this repo's gate]
→ release-management → versioning → publish → measure → recover
```

Skip skills that don't apply — but **never skip `/release-audit` + `/versioning` before a release**, and never skip rollback planning on MINOR/MAJOR or data-migration releases.
