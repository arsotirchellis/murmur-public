<div align="center">

<img src="assets/icon.png" alt="Murmur icon" width="96" height="96" />

# Murmur

**Quiet, on-device meeting recorder, speaker diarizer, and push-to-talk dictation for macOS.**
<br />
It listens, it writes, it stays out of the way — nothing leaves your Mac.
<br />
Plug in your own coding harness (Claude Code, Codex, Grok Build, Antigravity, or OpenCode) to unlock AI notes, rewrites, and MCP access with no extra subscription.

<p>
  <a href="https://github.com/arsotirchellis/murmur-public/releases/latest">
    <img src="https://img.shields.io/github/v/release/arsotirchellis/murmur-public?label=latest&color=30d158&style=flat-square" alt="Latest release" />
  </a>
  <img src="https://img.shields.io/badge/macOS-14.4%2B%20Apple%20Silicon-1e2127?style=flat-square" alt="macOS 14.4+ Apple Silicon" />
  <img src="https://img.shields.io/badge/Apple-Notarized%20Developer%20ID-1e2127?style=flat-square" alt="Apple Notarized" />
  <img src="https://img.shields.io/badge/Privacy-100%25%20On--Device-1e2127?style=flat-square" alt="100% On-Device" />
</p>

<p>
  <strong><a href="https://github.com/arsotirchellis/murmur-public/releases/latest/download/Murmur.dmg">Download Murmur.dmg</a></strong>
  &nbsp;·&nbsp;
  <a href="https://murmur.coastorbit.com/">Website</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/arsotirchellis/murmur-public/releases">All Releases</a>
  &nbsp;·&nbsp;
  <a href="CHANGELOG.md">Changelog</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/arsotirchellis/murmur-public/issues">Report an Issue</a>
</p>

</div>

---

<p align="center">
  <img src="assets/screenshots/meetings.png" alt="Murmur Meetings workspace with multi-speaker timeline and transcript" width="100%" />
</p>

## What Murmur does

Murmur is a native macOS app for **Apple Silicon (M1–M4)** built around four quiet voice workflows — backed by local, GPU-accelerated speech and speaker models running strictly on your Mac, plus **bring-your-own coding harness AI** whenever you want structured notes, cleanup, or rewrites without paying for another AI subscription.

### Plug in your own coding harness to unlock AI capabilities

<p align="center">
  <img src="assets/screenshots/ai-harnesses.png" alt="Murmur Settings — AI Harnesses automatic discovery for Claude Code, Codex, Antigravity, OpenCode, and Grok Build" width="100%" />
</p>

- **Bring the agent you already pay for — zero API keys or extra subscriptions:** Out of the box, Murmur records, transcribes, labels speakers, and dictates 100% offline. Plug in any local coding harness installed on your Mac — **Claude Code**, **Codex**, **Grok Build**, **Antigravity**, or **OpenCode** — and Murmur detects it automatically using your existing CLI sign-in, with live model, reasoning-effort, and vision discovery (no hardcoded menus, no path hunting).
- **Unlock AI across every workflow (always on demand, never automatic):**
  - **Meeting Notes** — turn any speaker-labelled transcript (plus mid-meeting screen snapshots on vision-capable models) into structured summaries, key decisions, and action items.
  - **Thinking Notes refinement** — reshape rough spoken brain dumps into clean bullets, specs, or drafts while preserving the immutable original.
  - **AI Dictation cleanup** — context-aware formatting and polish tailored to the app and screen you're dictating into.
  - **Global Rewrite modes** — highlight text anywhere on macOS and press a shortcut to rewrite, tighten, or translate it in place.
- **Built-in local MCP server (opt-in):** Flip on Agent Access to expose your meetings (including live transcripts while a call is still happening), thinking notes, and dictations over `127.0.0.1` so your coding agents can read exact recordings on demand via the **Copy for agent** button on every card.

### Meetings & multi-speaker transcripts
- **Mic + system audio with zero drivers:** Captures your microphone and remote participants (Zoom, Google Meet, Teams, Slack, FaceTime, browser calls) through a native macOS Core Audio process tap. Works seamlessly with AirPods and Bluetooth headsets — no virtual audio drivers, no Multi-Output Device hacks, and no Screen Recording permission required for audio.
- **Local N-speaker diarization:** NVIDIA Nemotron 3 identifies who spoke when entirely offline, draws an interactive speaker timeline, and lets you rename any speaker across the entire meeting with one click. Names stay strictly scoped to that single meeting — Murmur never builds voiceprints.
- **Automatic call detection (opt-in):** Passively detects active calls without ever keeping your microphone open at idle, and surfaces a non-activating bottom-left prompt to start recording with the meeting title pre-filled.
- **Floating REC pill & manual snapshots:** Pause, stop, or snap a picture of the active display mid-meeting from an always-on-top pill that never steals focus; snapshots weave directly into the transcript timeline.
- **Crash-safe capture:** Audio streams to disk every 3 seconds so an interrupted meeting can always be recovered and transcribed.
- **On-demand meeting notes:** Click **Generate meeting notes** whenever you want a structured summary, key decisions, and action items using the local AI CLI already signed in on your Mac.

### Push-to-talk dictation & text rewrite

<p align="center">
  <img src="assets/screenshots/dictation.png" alt="Murmur Push-to-Talk Dictation history and latency metrics" width="100%" />
</p>

- **Speak anywhere on macOS:** Press your global shortcut (default `⌥ Space`, or solo **Left / Right `⌥ Option`** for tap-to-toggle or hold-to-speak — even using one Option key for toggle and the other for hold at the same time) in any app, speak into the compact floating pill, and have your words transcribed locally in under a second and pasted straight at your cursor. Press `esc` to cancel.
- **AirPods-aware Pause mode:** Optionally pauses your music while you dictate, waits for Bluetooth headsets to switch back from call mode (HFP) to hi-fi stereo (A2DP) before resuming playback, and never starts music if nothing was playing.
- **Rewrite & cleanup passes:** Optional AI rewrite pass for dictations plus customizable global **Rewrite** shortcuts that transform selected text in place.

### Thinking Notes & Apple Voice Memos

<p align="center">
  <img src="assets/screenshots/thinking-notes.png" alt="Murmur Thinking Notes workspace with Apple Voice Memos import" width="100%" />
</p>

- **Capture rough thoughts as they happen:** Dedicated voice notebook for solo brain dumps, walk-and-talk ideas, and architecture notes.
- **Import from Apple Voice Memos:** Browse, search, preview, and import existing recordings from your Mac's Voice Memos library without modifying Apple's originals.
- **Non-destructive refinement:** Turn a spoken ramble into structured bullets, an outline, or a draft while always keeping your original transcript one click away.

### On-device speech models

<p align="center">
  <img src="assets/screenshots/model-picker.png" alt="Murmur on-device speech model comparison picker" width="100%" />
</p>

Choose different models per mode (Meetings, Thinking Notes, Dictation) with transparent speed, accuracy, language, and size metrics — downloaded only when you ask, SHA-256 verified before activation, and offline thereafter:

| Engine | Models | Best for |
| --- | --- | --- |
| **Cohere Transcribe 2** (Metal) | Full (2B) & Nano (450M) | Ultra-fast multilingual accuracy across 14 languages (Clean or Verbatim mode) |
| **NVIDIA Parakeet** (Metal) | Unified English (0.6B) | Sub-second English dictation with custom vocabulary support |
| **Whisper.cpp** (Metal) | `large-v3-turbo`, `large-v3`, `small`, `base`, `tiny` | 99+ languages & custom vocabulary terms |
| **NVIDIA Nemotron 3** | Diarization Q8 (107 MB) | Local multi-speaker labelling for meetings |

> **Everything AI is opt-in and runs through your own harness.** Murmur never requires a Murmur AI plan, never holds your API keys, and never runs an agent unless you trigger it.

---

## Privacy & macOS permissions

**Everything runs on your Mac.** Audio, transcripts, speaker turns, snapshots, and notes stay in `~/Library/Application Support/Murmur/`. There is no Murmur cloud account, no telemetry, and no background uploads.

| Permission | Required? | Why Murmur asks |
| --- | --- | --- |
| **Microphone** | Yes | Records your voice for meetings, thinking notes, and dictation. |
| **System Audio** | Optional (meetings) | Captures remote call participants natively via Core Audio process tap. |
| **Accessibility** | Optional (dictation / rewrite) | Synthesizes `⌘V` / `⌘C` to paste dictation at your cursor or rewrite selected text, and enables solo Left/Right `⌥ Option` shortcuts. Guided in-app setup helps grant access; text is always copied to the clipboard even without it. |
| **Screen Recording** | Optional (snapshots) | Requested only if you press the camera button on the REC pill or enable screen-context shots. Never needed for audio. |

---

## Install

**Requirements:** Apple Silicon Mac (`M1` / `M2` / `M3` / `M4`) running **macOS 14.4 or later**.

1. Download the latest signed & notarized installer:
   **[Murmur.dmg](https://github.com/arsotirchellis/murmur-public/releases/latest/download/Murmur.dmg)**
2. Open `Murmur.dmg` and drag **Murmur** into **Applications**.
3. Launch **Murmur** — it is Developer ID signed and Apple notarized, so it opens cleanly with a double-click. On first launch, the 3-step guided setup walks you through Microphone access, downloading your local speech model (with automatic resume if interrupted), optionally connecting an installed coding harness or local MCP server while it downloads, and optional Auto-paste (Accessibility) and Screen Recording permissions.
4. **Automatic updates:** Official notarized builds check public GitHub Releases automatically, download signed updates quietly in the background, and let you apply them with one click from the sidebar — never interrupting an active recording, dictation, or transcription. *(Upgrading from v0.2.1 or earlier requires one manual DMG install to gain the built-in updater.)*

### Verify your download (optional)

Every release ships with `SHA256SUMS.txt` and Apple-notarized stapled signatures:

```bash
# Compare against SHA256SUMS.txt on the release page
shasum -a 256 Murmur.dmg

# Verify Apple Developer ID signature and Gatekeeper notarization
spctl --assess --type open --context context:primary-signature -vv Murmur.dmg
xcrun stapler validate Murmur.dmg
```

---

## Feedback & issues

This repository hosts public releases, documentation, and issue tracking for Murmur.

- **Found a bug?** [Open a bug report](https://github.com/arsotirchellis/murmur-public/issues/new?template=bug_report.yml)
- **Have an idea or feature request?** [Open a feature request](https://github.com/arsotirchellis/murmur-public/issues/new?template=feature_request.yml)
- **Security or privacy issue?** See [SECURITY.md](SECURITY.md)

## License & third-party notices

Murmur is distributed as proprietary macOS software under [LICENSE](LICENSE) (free for personal and commercial use) and bundles several open-source engines and runtimes — including `whisper.cpp`, `CrispASR`, `NVIDIA NeMo-Speech.cpp`, `transcribe.cpp`, `Silero VAD`, `Electron`, and an unmodified static build of **FFmpeg 9.1 (GPL v3)**.

Complete component versions, upstream source links, and full license texts are listed in [THIRD_PARTY.md](THIRD_PARTY.md) and inside the app under **Settings → About → Open Source Acknowledgements**.
