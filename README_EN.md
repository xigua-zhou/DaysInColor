# DaysInColor · A 30,000-Day Mood Calendar

![DaysInColor banner](assets/banner.png)

**macOS desktop app 3.1.0**: [Download](https://github.com/xigua-zhou/DaysInColor/releases/download/v3.1.0/DaysInColor-v3.1.0-macOS-arm64.zip) | [Release page](https://github.com/xigua-zhou/DaysInColor/releases/tag/v3.1.0)

Turn your life into 30,000 day-cells. Pick one mood per day and give that day a color.

## Download macOS app (3.1.0)

- **Requirements**: Apple Silicon (arm64) Macs only, macOS 14.0 or later. Intel Macs are not supported.
- **Package**: [DaysInColor-v3.1.0-macOS-arm64.zip](https://github.com/xigua-zhou/DaysInColor/releases/download/v3.1.0/DaysInColor-v3.1.0-macOS-arm64.zip)
- **SHA-256**: `7c16266406dd1e6c57e02e731e8a7bca5d26915bd519e15daf49b20f05487fec`
- **Verification**: download only from this repository's Release and verify the SHA-256 before installing.
- **Signature & notarization**: the app is temporarily signed (ad-hoc) and has **not been notarized by Apple**, so macOS may block it from opening. Confirm the source and verify the SHA-256; if it cannot be opened, use the web demo below.
- **Contents**: the app bundle only (dSYM debug symbols removed and re-signed ad-hoc). No source code, personal data or local build paths are included; the Swift source is not public in this repository.

### Desktop features (3.1.0)

- **Today**: five mood levels, daily notes and photos, life progress
- **Mood calendar**: month / year / 30,000-day views
- **Life track**: life tree, milestones, metric curves
- **Earth Online**: wishes, achievements, first-time experiences
- **Memoir**: timeline, photo wall, history search
- **Desktop card**: a lightweight quick-entry record

## Web demo

No installation required — runs in the browser. The V0.2 demo includes an offline interactive prototype, PRD V0.1 / V0.2 (Markdown + Word) and interface previews. The two-person shared space is simulated within a single browser.

- Five distinct mood colors.
- Daily notes (up to 1,000 characters) and up to 3 locally stored, compressed images.
- 30,000-day overview with year / month views and backfill.
- Shared space for two people (simulated in the browser demo).
- Local JSON export and import.

Open `demo/DEMO.html` with Chrome or Edge. See [docs/使用说明.md](docs/使用说明.md) for details (Chinese).

## License / privacy

See [PRIVACY.md](PRIVACY.md). Personal data never leaves the browser in the demo.
