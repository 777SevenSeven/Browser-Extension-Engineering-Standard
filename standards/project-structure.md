# Project Structure

Reference layout for a well-organized browser extension. Adapt to project size — a tiny extension doesn't need every folder.

```
extension/
├── manifest.json              # MV3, minimal permissions
├── package.json
├── _locales/                  # i18n — one folder per locale, messages.json each
│   ├── en/messages.json
│   └── <locale>/messages.json
├── src/
│   ├── background/            # service worker: orchestration, storage, messaging
│   ├── content/               # content scripts: page interaction only
│   ├── popup/                 # popup UI (html/css/js)
│   ├── options/               # options page UI
│   ├── shared/                # modules used across contexts
│   │   ├── i18n.js            # getMessage wrapper
│   │   ├── messages.js        # message type constants + schemas
│   │   └── storage.js         # typed storage helpers
│   └── assets/                # icons, fonts, images
├── tests/                     # mirrors src structure
├── CHANGELOG.md
└── audits/                    # dated engineering-audit reports
```

## Rules

- **One responsibility per file**; >400 lines doing multiple jobs → split candidate
- Shared logic lives in `shared/` and is imported — never copy-pasted between contexts
- Contexts communicate only via `chrome.runtime` messages — no shared mutable state assumptions
- Business logic testable without DOM: keep it out of UI files where feasible
- Build output (`dist/`) is never committed
