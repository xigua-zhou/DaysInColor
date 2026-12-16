# DaysInColor · A 30,000-Day Mood Calendar

Turn your life into 30,000 day-cells. Pick one mood per day and give that day a color.

## What is included

- `demo/DEMO.html` — single-file offline demo (open with Chrome/Edge, no dependencies).
- `demo/` — multi-file source (index.html, app.js, style.css).
- `docs/` — PRD V0.1 / V0.2 (Markdown + Word), usage notes, verification notes.
- `screenshots/` — interface previews.

## Features (V0.2 demo)

- Five distinct mood colors.
- Daily notes (up to 1,000 characters) and up to 3 locally stored, compressed images.
- 30,000-day overview with year / month views and backfill.
- Shared space for two people (simulated in the browser demo).
- Local JSON export and import.

## Download macOS app (3.1.0)

- **Package**: [DaysInColor-v3.1.0-macOS-arm64.zip](https://github.com/xigua-zhou/DaysInColor/releases/download/v3.1.0/DaysInColor-v3.1.0-macOS-arm64.zip) — see [Releases](https://github.com/xigua-zhou/DaysInColor/releases/tag/v3.1.0)
- **Requirements**: macOS 14.0+, Apple Silicon (arm64) only.
- **SHA-256**: `7c16266406dd1e6c57e02e731e8a7bca5d26915bd519e15daf49b20f05487fec`
- **Install**: unzip, drag `日子有颜色.app` to Applications.
- **Not notarized**: the app is ad-hoc signed only and has **not been notarized by Apple**, so Gatekeeper blocks a normal double-click. Right-click → Open on first launch, or run:

```bash
xattr -dr com.apple.quarantine /Applications/日子有颜色.app
```

The package contains only the app bundle (no dSYM debug symbols; re-signed ad-hoc). No source code, personal data or local build paths are included; the Swift source is not public in this repository.

## License / privacy

See [PRIVACY.md](PRIVACY.md). Personal data never leaves the browser in the demo.
