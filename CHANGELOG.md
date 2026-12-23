# Changelog

All notable public releases of **Murmur** for macOS (Apple Silicon, macOS 14.4+).
Download the latest notarized build from [Releases](https://github.com/arsotirchellis/murmur-public/releases/latest).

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
