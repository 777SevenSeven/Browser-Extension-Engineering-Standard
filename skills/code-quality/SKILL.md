---
name: code-quality
description: Review and improve architecture, modularity and maintainability of browser extension code — service workers, content scripts, popup/options pages, shared modules. Use when asked to refactor, "clean up", review architecture, or before a large change. Produces a structural assessment, not a style nitpick pass.
---

# Code Quality

## Objective

Ensure the extension's code is organized so that every other skill (i18n, a11y, security, testing) can operate on it predictably.

## When to use

- New feature touching multiple files
- "This is getting messy" / refactor requests
- Before a major version bump
- When other skills report scattered violations (e.g., hardcoded strings everywhere → structural fix, not string-by-string patch)

## When not to use

- Single-line bug fixes
- Store listing/docs work (that's the sibling repos)

## Workflow

### 1. Map the architecture

Identify the extension's layers and boundaries:

- `manifest.json` entry points: background/service worker, content scripts, popup, options, side panel
- Shared modules vs. page-specific code
- Message-passing surface (`chrome.runtime.onMessage` handlers)
- Storage access patterns (`chrome.storage` vs `localStorage` vs variables)

### 2. Assess against standards

Check `standards/project-structure.md` and `standards/coding-conventions.md`. Key questions:

- Is logic separated from UI? (no DOM manipulation in service worker, no business logic buried in popup HTML)
- Are there god-files (> ~400 lines doing multiple jobs)?
- Is shared code duplicated across contexts?
- Are errors handled at the right boundary, or swallowed silently?
- Are there dead files, unused permissions-adjacent code, commented-out blocks?

### 3. Report before changing

Present findings as: **Area · Finding · Severity · Suggested fix · Effort**. For non-trivial refactors, propose a plan and get approval before restructuring — architecture changes are high-blast-radius.

### 4. Apply incrementally

Prefer small, verifiable steps: extract module → update imports → run `/testing`. Never combine a refactor with a behavior change in the same step.

## Rules

- Match the project's existing conventions — don't import a new framework for a two-line problem
- No new dependency without checking bundle impact (extensions have size/time limits)
- Keep `manifest.json` changes minimal and justified — they belong to `/security` and `/compatibility`
- Every refactor must preserve behavior; verify with `/testing` before and after

## Validation

- `/testing` passes with no regressions
- `engineering-audit` code-quality score improves or stays stable
- No circular imports, no new lint/type errors

## References

- `standards/coding-conventions.md`
- `standards/project-structure.md`
