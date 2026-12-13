# Coding Conventions

Baseline conventions for extension code. Project-specific style (formatter config, lint rules) overrides these.

## General

- ES modules; no global namespace pollution
- `const` by default, `let` when reassignment needed, never `var`
- Async/await over raw promise chains; consistent `chrome.*` vs `browser.*` namespace per `/compatibility`
- Early returns over deep nesting
- Errors: catch at boundaries (message handlers, event listeners, async entry points); log with context, never swallow silently

## Naming

- camelCase functions/variables, PascalCase classes/components, UPPER_SNAKE for true constants
- Message types: `domain.action` dot-notation (`settings.updateTheme`) — matches `/security` schema validation
- i18n keys: semantic, hierarchical (`popup.exportButton.label`)

## Extension-specific

- No DOM access in service worker/background — it has no DOM
- Content scripts: defensive against hostile pages; never assume page globals exist
- All user-facing strings via i18n (`/i18n`) — zero hardcoded UI text
- All interactive UI meets a11y baseline (`/accessibility`)
- Permissions and manifest fields change only through `/security` + `/compatibility` review
