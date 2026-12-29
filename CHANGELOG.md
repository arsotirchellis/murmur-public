# Changelog

All notable public releases of **Murmur** for macOS (Apple Silicon, macOS 14.4+).
Download the latest notarized build from [Releases](https://github.com/arsotirchellis/murmur-public/releases/latest).

## [0.4.0] — 2026-12-29

- **Solo Left and Right Option dictation shortcuts:** Bind **Left ⌥ Option** or **Right ⌥ Option** on its own for both **Toggle** (tap once to start, tap again to finish) and **Hold to speak** — even using one Option key for toggle and the other for hold simultaneously. Clean tap detection ignores `⌥+Arrow`, `⌥+Backspace`, `⌥+Click`, accented typing, and undecided holds, tracks physical Left/Right keycodes reliably on external USB keyboards, and shows an inline guided setup card whenever Accessibility access is needed.
- **Grok Build AI harness:** Upgraded Cursor support to **Grok Build** (`grok` CLI with live model discovery, `grok login`, and `grok mcp add`) while transparently falling back to legacy `cursor-agent` installs and migrating saved Cursor settings automatically.
- **Floating permission guide & instant Re-check:** Opening System Settings for Accessibility or Screen Recording docks a quiet, non-activating guide beside System Settings — with a draggable Murmur tile on macOS < 27.3 and calm two-step **System & App Protection Override** guidance on macOS 27.3+ — that auto-dismisses and refreshes Murmur the moment access is granted. Clicking **Re-check** shows live **Checking…** feedback and bypasses the status cache.
- **Stay visible in Command+Tab and the Dock:** Fixed an Electron macOS quirk where floating HUD panels converted Murmur into a background-only accessory app at startup, hiding open windows from `⌘+Tab` and the Dock. Murmur now behaves like a normal macOS window while keeping floating pills non-activating over full-screen Spaces and staying alive in the menu bar when closed.
- **Guided Auto-paste onboarding, universal MCP prompt & UI polish:** Step 3 of guided onboarding lets you grant Auto-paste & Rewrite (Accessibility) immediately while speech models download and surfaces it in **Explore features** if skipped. Agent Access leads with a copy-paste **Prompt for any agent**, Explore status messages float cleanly without shifting layout, and the sidebar active-model chip aligns with Settings.

## [0.3.1] — 2026-12-24

- **Automatic update checks on reopen and wake:** Murmur now checks for new releases automatically when you reopen or focus the window or wake your Mac from sleep (throttled to once per hour, or 5 minutes after an offline check, with a 5-second settle delay on wake), alongside the existing launch and 6-hour periodic checks.

## [0.3.0] — 2026-12-24

- **In-app automatic updates:** Official notarized Murmur builds now check public GitHub Releases on launch and every six hours, download signed updates quietly in the background, and show a compact **Upgrade** / **Restart** row directly above **Version Updates** alongside a status card with manual check and GitHub release notes. Upgrades are blocked while recording, dictating, transcribing, or labelling speakers so active work is never interrupted.
- **Guided 3-step first-run onboarding:** Welcome to Murmur now fills a regular, draggable macOS window in both dark and light appearances with three calm steps: Voice & Speech (starting your local model download in a pinned footer bar), AI Harness & MCP (one-click selection from installed coding harnesses plus copyable MCP connect commands), and optional Screen Snapshots & Context gated until downloads settle so macOS never asks to Quit & Reopen mid-download.
- **Explore features you don't use:** A quiet **Explore features** button in the bottom-left sidebar surfaces optional capabilities that are currently off — AI harnesses, Agent Access (MCP), screen snapshots and context, dictation rewrite, automatic meeting notes, call detection, speaker labels, launch at login, custom vocabulary, and Apple Voice Memos import — with inline setup, individual dismissal, a Hide option, and a restore control in **Settings → General**.
- **Automatic model download recovery:** Speech and speaker model downloads interrupted by a quit or restart automatically resume on the next launch using HTTP Range transfer and SHA-256 verification before activation, while explicit Pause preserves partial downloads for manual resume.

## [0.2.1] — 2026-12-23

- **Permanent `Murmur.dmg` download link:** The signed and notarized macOS installer is now always published as `Murmur.dmg` so `releases/latest/download/Murmur.dmg` stays stable across updates, while the updater archive stays versioned (`Murmur-0.2.1-arm64.zip`).
- **Packaging dependency hardening:** Pinned transitive build dependency `cross-spawn` (`^7.1.1`) so the release toolchain audits cleanly with zero critical findings.

## [0.2.0] — 2026-12-23

- **Signed and Apple notarized macOS releases:** Developer ID signed, Apple notarized, and stapled on both `Murmur.app` and the DMG installer for Apple Silicon Macs (macOS 14.4+) — opens cleanly with a double-click and no Gatekeeper workaround.
- **Cohere Transcribe 2 on Metal:** Local arm64 Metal CrispASR runtime for Cohere Transcribe 2 Nano (450M) and Full (2B) across dictation, meetings, thinking notes, and live transcription, with Clean/Verbatim modes and word-aligned Nemotron 3 speaker labels.
- **Automatic call detection:** Passive watcher detects active calls across Google Meet, Zoom, Teams, Slack huddles, FaceTime, and Phone without keeping the microphone open at idle, offering a non-activating bottom-left prompt to start recording with the call title filled in.
- **Consolidated Settings & dynamic AI harnesses:** Unified six-section Settings rail, per-workspace Content | Settings tabs, live Language selector during capture, speech model comparison cards, and automatic macOS discovery for Claude Code, Codex, Cursor, Antigravity, and OpenCode.
- **Instant AirPods pause & stereo resume:** Pre-warmed resident audio and snapshot helpers pause background music immediately during dictation, wait for Bluetooth headsets to switch back from HFP call mode to hi-fi A2DP stereo before resuming, and eliminate idle hidden-window GPU/CPU draw.
- **Local server & shell hardening:** Per-launch loopback API token with HMAC response proof, tightened Electron navigation/permission gates, and reproducible native builds targeting macOS 14.4.
