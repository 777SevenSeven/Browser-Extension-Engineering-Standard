# WCAG 2.2 quick reference — extension UI

Scoring criteria for `/accessibility` audits. Full spec: w3.org/TR/WCAG22/

## Perceivable

- 1.1.1 Non-text content: informative images/icons have text alternatives; decorative = `alt=""`/`aria-hidden`
- 1.3.1 Info & relationships: real headings/lists/tables; `th` scope; `<label>` association
- 1.3.2 Meaningful sequence: DOM order = visual/logical order (watch CSS `order`, float tricks in overlays)
- 1.4.1 Use of color: status/errors never color-only
- 1.4.3 Contrast: text ≥4.5:1, large ≥3:1 (AA)
- 1.4.4 Resize: 200% zoom usable, no loss of content/function
- 1.4.10 Reflow: 320px width, no 2D scrolling (except maps/data tables)
- 1.4.11 Non-text contrast: UI components & focus indicators ≥3:1
- 1.4.12 Text spacing: survives user overrides (line-height 1.5×, letter-spacing 0.12em)
- 1.4.13 Content on hover/focus: dismissible, hoverable, persistent

## Operable

- 2.1.1 Keyboard: 100% functionality keyboard-operable
- 2.1.2 No keyboard trap: Escape/standard nav always exits
- 2.4.1 Bypass blocks: skip link or landmark nav for repeated blocks
- 2.4.3 Focus order: logical, matches visual order
- 2.4.7 Focus visible: indicator on every focusable element
- 2.4.11 Focus not obscured (new in 2.2): focused element not fully hidden by sticky UI
- 2.5.7 Dragging movements (new in 2.2): single-pointer alternative for drag interactions
- 2.5.8 Target size (new in 2.2, AA): ≥24×24 CSS px or adequate spacing
- 2.3.1 No flashing; 2.3.3 Animation from interactions: respects `prefers-reduced-motion`

## Understandable

- 3.1.1 Language of page: `lang` attribute on HTML (and per-locale correctness via `/i18n`)
- 3.2.1 On focus / 3.2.2 On input: no unexpected context changes (auto-submit on select = violation)
- 3.3.1 Error identification: errors described in text, not just red border
- 3.3.2 Labels/instructions: required fields and format hints visible
- 3.3.3 Error suggestion: tell user how to fix, not just that it's wrong
- 3.3.7 Redundant entry (new in 2.2): don't re-ask for info already provided in same process

## Robust

- 4.1.2 Name/role/value: every UI component exposes correct ARIA name, role, state (`aria-expanded`, `aria-checked`, `aria-selected` kept in sync)

## Extension-specific traps

- Popup closing on blur: keyboard users tabbing out lose the popup — ensure focus management or acceptable dismissal
- Content-script overlays: must not trap page keyboard; `Escape` should close them
- Shadow DOM: accessibility tree works, but test with real AT — don't assume
- Autofocus in options: moves focus unexpectedly (3.2.1) — use `autofocus` sparingly
