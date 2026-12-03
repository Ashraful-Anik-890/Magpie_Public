<p align="center">
  <img src="Resources/magpie.ico" alt="Magpie Logo" width="120" />
</p>

<h1 align="center">Magpie</h1>

<p align="center">
  <strong>The Living, Emotionally Expressive Cross-Platform AI Companion</strong>
</p>

<p align="center">
  Real-time voice conversation · 3D holographic avatar with lip-sync · Computer & browser automation · Recallable local memory · Bilingual Bengali/English &amp; multilingual support
</p>

<p align="center">
  <img src="Resources/Product.jpg" alt="Magpie Across Devices" width="880" />
</p>

---

## ✨ Overview

**Magpie** is a local-first, cross-platform desktop AI companion for **Windows, macOS, and Linux**, built with Python, PyQt6, and the **Gemini Live API** for low-latency native audio streaming—with zero subscriptions and bring-your-own-key (BYOK) privacy.

Say *"play the new Dune trailer"* and the video plays right inside the HUD where the avatar sits, muted until you ask for sound. Ask it to open an app, organize your desktop, search the web, manage your to-do list, send a WhatsApp Web message, or drive a multi-step desktop workflow while you keep talking—and if it makes a mistake on a file or setting, say **"undo"** to reverse it immediately.

Under the hood, Magpie routes every one-shot Gemini call through a measured **model ladder** with strict deadlines and per-error cooldowns, pairs a **software-rendered 3D holographic avatar** with ~50-shape/sec formant + transcript lip-sync, and separates **local memory storage** from **prompt context** so it never forgets what you tell it.

---

## 📸 Interface & Experience

### Main HUD & Holographic Avatar
<p align="center">
  <img src="Resources/Dashboard%202.png" alt="Magpie Holographic Avatar HUD" width="840" />
</p>

### Emotion & Companion Presence
<p align="center">
  <img src="Resources/Emotion.jpg" alt="Magpie Companion Presence" width="520" />
</p>

### Active Listening & News Briefing
<p align="center">
  <img src="Resources/Dashboard.png" alt="Magpie Listening HUD" width="840" />
</p>

| Quick Controls Drawer | Settings Drawer |
| :---: | :---: |
| <img src="Resources/Controls.png" alt="Magpie Quick Controls" width="360" /> | <img src="Resources/Settings.png" alt="Magpie Settings" width="360" /> |

<details>
<summary>More views: Collapsed HUD &amp; Boot Screen</summary>

#### Collapsed Conversation Rail
<p align="center">
  <img src="Resources/Dashboard%20Avater.png" alt="Magpie Avatar Focus View" width="840" />
</p>

#### Boot Progress Screen
<p align="center">
  <img src="Resources/loading.png" alt="Magpie Boot Screen" width="840" />
</p>

</details>

---

## 🚀 Capabilities

### 🎙️ Voice, Language & Companion Persona
| Feature | Details |
|---|---|
| **Real-Time Gemini Live** | Runs on `gemini-3.8-live` (with `gemini-3.8-live-extended-thinking` fallback) for ultra-low latency native audio, affective tone, and non-blocking background tools. |
| **Bilingual & Multilingual** | Speaks Bengali + English (Banglish) fluidly in the same sentence, as well as 90+ languages supported by Gemini Live. |
| **Place-Aware Tone (Home vs. Office)** | Detects your environment from Wi-Fi SSID (`core/place.py`): warm, playful companion at home; focused, professional assistant at the office. |
| **Time-of-Day Vibe** | Adapts conversational energy across morning, midday, evening, and late-night windows (`core/vibe.py`), including gentle sleep/comfort support at home. |
| **Voiceprint Barge-In Gate** | Local `campplus` speaker-embedding enrollment (`core/speaker_id.py`) distinguishes your voice from background chatter and playback so only you interrupt Magpie. |
| **Self-Echo Guard** | Acoustic echo recognition (`core/echo.py`) prevents Magpie from replying to the tail of its own voice without muting your mic. |
| **Wake Word & Auto-Sleep** | Optional local `openwakeword` detector (`core/wake_word.py`) listening for **"Hey Magpie"**, **"Hey Mag"**, **"Magpie"**, or **"Mag"**—auto-sleeps after 2 minutes of silence and streams zero audio while resting. |
| **Push-to-Talk** | Hold **Ctrl+Space** to talk (`core/hotkey.py`)—global on Windows, window-scoped fallback on macOS/Linux. |
| **Instant Acknowledgment** | Speaks a brief, context-aware confirmation in your language the moment a slower background tool starts. |

### 🧑‍🎤 3D Holographic Avatar & HUD
| Feature | Details |
|---|---|
| **Software-Rendered 3D Face** | Real 468-vertex facial geometry (`core/avatar_mesh.py`, `core/avatar.py`) with dynamic lighting, male/female morphs, and connected 3D hair meshes—no GPU or OpenGL required. |
| **Real Viseme Lip-Sync** | ~50 mouth shapes/sec fused from audio formants and output transcripts (`core/viseme.py`), handling Latin, Cyrillic, Greek, and fallback articulation smoothly. |
| **Facial Acting & Status** | Eyebrows track phrasing, gaze saccades naturally, eyelids close while resting, and expressions shift with detected sentiment and voice mood (`core/sentiment.py`, `core/voice_mood.py`). |
| **Feather Bloom & Matrix Rain** | Toggle between the 3D animated avatar and a pulsing Feather Bloom core, with optional falling Matrix Rain backdrop. |
| **Live Hue Theming & Voice Picker** | Recolor the entire HUD and avatar from a live hue wheel or hex input, and switch Gemini voices live from the UI without restarting. |
| **HUD Video Player** | Plays YouTube links, search descriptions, direct media URLs, or local video files directly inside the center HUD (`actions/video_player.py`), muted by default and auto-muting the mic when sound is turned on. |
| **Rotating Cards & News Sheet** | Home screen shows your greeting, daily to-do summary, live weather (`Open-Meteo`), and BBC/world headlines (`core/feeds.py`), plus optional CPU/RAM/GPU/network telemetry. |

### 🧠 Memory, Journal & Learning
| Feature | Details |
|---|---|
| **Recallable Unlimited Memory** | Stores facts in `memory/long_term.json` (`memory/memory_manager.py`). The prompt carries identity, standing rules, and a compact core + key index while `recall_memory` searches the full store locally in sub-millisecond time. |
| **Post-Session Reflection** | Summarizes each conversation (`memory/reflect.py`) and extracts facts, preferences, people, and standing rules—only keeping items backed by an exact quote from what *you* said. |
| **Crash-Safe Conversation Journal** | Writes each turn to `memory/journal/` (`memory/journal.py`) and recovers unfinished sessions on next launch, so closing the window is instant and never loses context. |
| **Two-Way `memory.md` & Inspector** | Edit, add, lock (🔒), forget, or reject learned items in the **Memory** panel or directly inside `memory.md`. Hand-edited entries are locked against model overwrites. |
| **Routine Detection** | Logs tool names and 3-hour weekday windows locally (`memory/usage.py` → `memory/usage.jsonl`, never message content) to surface recurring habits. |

### 🖥️ Computer, Browser & Productivity Control
| Feature | Details |
|---|---|
| **Self-Describing Actions** | 29 modules under `actions/` auto-discovered at startup (`core/action_loader.py`): apps, keyboard/mouse, windows, desktop organization, files, documents, browser, search, weather, reminders, to-dos, meeting notes, and background tasks. |
| **Isolated Browser Profiles** | Playwright automation (`actions/browser_control.py`) uses dedicated `~/.magpie_profiles/<browser>` folders so your everyday browser never locks automation out. |
| **Multi-Step App Runner** | Non-blocking background agent (`actions/task_runner.py` `do_task`) drives browser/Electron DOMs, Windows UI Automation trees, and screen coordinates with look → act → check verification. |
| **Messaging & Notifications** | Send messages (`actions/send_message.py`, `plugins/_whatsapp_core.py`) and triage Windows notifications with user-configured `Helper rules` (`core/notify_helper.py`, `actions/helper_answer.py`). |
| **Silent Meeting Notes** | Local meeting transcription and structured minutes (`actions/meeting_notes.py`) stored under `memory/meetings/`. |
| **To-Do List & OS Reminders** | Shared voice + HUD to-do manager (`actions/todo_manager.py`) and native OS scheduled reminders via Task Scheduler, LaunchAgent, or `systemd` (`actions/reminder.py`). |

### 🛡️ Safety, Resilience & Remote Control
| Feature | Details |
|---|---|
| **Out-of-Model Confirmation Gate** | Irreversible actions (`shutdown`, `restart`, `toggle_wifi`) issue a UI confirmation token (`core/confirm.py`) that only a human click on the HUD **CONFIRM** button can execute. |
| **Reversible Undo Stack** | Say **"undo"** to reverse file moves, renames, copies, creates, writes (≤ 1 MB), desktop organization, and volume/brightness/dark-mode changes (`core/undo.py`). |
| **Measured Gemini Model Ladder** | One central client (`core/gemini.py`) with 10s+ timeouts and per-failure cooldowns (5 min for `429` quota, 30 min for `503`/`504`, 6 hours for `404`). |
| **Probed Audio Device Picker** | Deduplicates host APIs and probes real stream I/O at startup (`core/audio_devices.py`), storing your chosen mic and speakers by name. |
| **Session Continuity** | Captures Gemini session-resumption handles so network blips or audio-device changes reconnect without wiping conversation context. |
| **Drop-In Plugin System** | Drop a single `.py` file into `plugins/` using `plugins/_template.py` and Magpie discovers it on launch with crash isolation (`core/plugin_loader.py`). |
| **Phone Remote Dashboard** | FastAPI + WebSocket remote control (`dashboard/server.py`) on port `8000` (plus HTTPS alias `8001` when TLS certs exist) with QR code pairing, AES-256-CBC payload encryption, file transfer, and voice commands. |

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| **F4** | Mute / unmute microphone |
| **F11** | Toggle fullscreen |
| **Ctrl + Space** | Push-to-Talk (when enabled) |
| **Ctrl + J** / **Ctrl + R** | Collapse / expand conversation panel |
| **Ctrl + T** | Toggle To-Do list panel |
| **Ctrl + B** | Toggle News & Briefing sheet |
| **Ctrl + H** | Toggle Helper Rules panel |
| **Escape** | Interrupt current response / stop action |

---

## ⚡ Quick Start

```bash
python setup.py        # installs OS-specific Python dependencies + Playwright browsers
python main.py         # launches Magpie
```

1. On first launch, Magpie opens the setup screen—paste your **Gemini API key** (stored locally in `config/api_keys.json`).
2. *(Optional)* Enable **Wake word** inside **Controls** or **Settings** to download the local `openwakeword` engine in one click.
3. *(Optional)* Open **Settings → Teach it my voice** to enroll your voiceprint for speaker-aware interruption.

### Platform Notes
- **Windows:** Global Push-to-Talk (`Ctrl+Space`), Windows Task Scheduler reminders, Windows notification helper, and pycaw/WMI hardware controls work out of the box.
- **macOS:** Use native **arm64** Python from python.org on Apple Silicon. Grant **Microphone** and **Camera** permissions to your terminal/Python in *System Settings › Privacy & Security*. Disable App Nap if needed: `defaults write org.python.python NSAppSleepDisabled -bool YES`.
- **Linux:** Install native utilities for the OS controls you plan to use: `pulseaudio-utils` (`pactl`), `brightnessctl`, `systemd` (`systemd-run`) or `at`, and `xdg-utils` (`xdg-open`).

---

## 📋 Requirements

| Requirement | Details |
|---|---|
| **OS** | Windows 10/11, macOS, or Linux |
| **Python** | 3.11, 3.12, or 3.13 |
| **Microphone & Speakers** | Required for live voice interaction and wake-word detection |
| **API Key** | Gemini API key (configured on first run → `config/api_keys.json`) |
| **GPU** | **Not required.** Avatar rendering and HUD video run in software |
| **HUD YouTube Playback** | `yt-dlp` (installed via `setup.py`; falls back to opening links in the browser if absent) |
| **Wake Word** *(optional)* | One-click install of `openwakeword` from inside the app |

---

## 🗂️ Project Structure

```text
Magpie/
├── main.py                       # Core async loop — Gemini Live session, audio I/O, tool dispatch
├── ui.py                         # PyQt6 HUD — avatar canvas, waveform, drawers, overlays, cards
├── setup.py                      # OS-aware dependency & Playwright installer
├── requirements.txt              # Cross-platform Python dependencies (with sys_platform markers)
├── CHANGELOG.md                  # Release and feature change history
├── .gitignore                    # Excludes API keys, TLS certs, voiceprints, and personal memory
├── actions/                      # Bundled self-describing skills (auto-discovered via TOOL dict)
│   ├── background_monitor.py     # Daily topic watchlist checks
│   ├── browser_control.py        # Playwright browser automation (~/.magpie_profiles)
│   ├── close_app.py              # Terminate running applications
│   ├── code_helper.py            # Code analysis & assistance helpers
│   ├── computer_control.py       # Keyboard, mouse, and window manipulation
│   ├── computer_settings.py      # Volume, brightness, Wi-Fi, dark mode, power controls
│   ├── desktop.py                # Desktop layout and file organization
│   ├── dev_agent.py              # Developer workflow automation
│   ├── file_controller.py        # Safe file & folder operations (with undo registration)
│   ├── file_processor.py         # Read & summarize local documents
│   ├── flight_finder.py          # Flight search helper
│   ├── game_updater.py           # Game launcher update helper
│   ├── helper_answer.py          # User responses to background notification prompts
│   ├── meeting_notes.py          # Local meeting transcription & minutes
│   ├── memory_control.py         # Voice management of memory (forget, list, show, unlock, learned)
│   ├── open_app.py               # Cross-platform application launcher
│   ├── place_mode.py             # Manual override for Home / Office mode
│   ├── proactive.py              # Time- & context-aware check-ins
│   ├── reminder.py               # OS-native scheduled notifications (~/.magpie/reminders)
│   ├── screen_processor.py       # Screen & webcam vision capture
│   ├── send_message.py           # Messaging dispatch
│   ├── system_monitor.py         # CPU, RAM, GPU, temperature telemetry
│   ├── task_control.py           # Interactive control of running background tasks
│   ├── task_runner.py            # Non-blocking multi-step UI automation agent (do_task)
│   ├── todo_manager.py           # Shared to-do store & voice commands
│   ├── video_player.py           # HUD media & YouTube player
│   ├── weather_report.py         # Live weather report
│   ├── web_search.py             # Grounded Gemini + DuckDuckGo search
│   └── youtube_video.py          # YouTube search & transcript lookup
├── core/                         # Runtime engines, safety gates, and avatar renderer
│   ├── action_loader.py          # Discovery & validation for actions/*.py
│   ├── audio_devices.py          # Host-API filtering, probing, and device resolution by name
│   ├── avatar.py                 # QPainter holographic head & hair renderer
│   ├── avatar_mesh.py            # 3D face/skull/hair geometry and morphs
│   ├── boot.py                   # Weighted startup step tracker
│   ├── confirm.py                # Out-of-model confirmation token gate
│   ├── echo.py                   # Self-calibrating acoustic echo guard
│   ├── face_model.obj            # Canonical face mesh (MediaPipe, Apache-2.0)
│   ├── feeds.py                  # Home-screen weather & news feeds
│   ├── gemini.py                 # Central model ladder, timeouts, and cooldowns
│   ├── hotkey.py                 # Push-to-talk hotkey listener
│   ├── installer.py              # On-demand dependency installer helpers
│   ├── llm_client.py             # Local LLM client support
│   ├── notify_helper.py          # Background Windows notification triage
│   ├── perf.py                   # Boot spans & 30s health metrics (logs/perf.log)
│   ├── place.py                  # Wi-Fi SSID Home/Office detection
│   ├── plugin_loader.py          # Crash-isolated plugin discovery for plugins/*.py
│   ├── prompt.txt                # System prompt template with runtime {tokens}
│   ├── run_log.py                # Rotating file logger (logs/magpie.log)
│   ├── sentiment.py              # Multilingual sentiment & emotional intent analyzer
│   ├── speaker_id.py             # Local speaker-embedding barge-in gate
│   ├── stt.py                    # Local speech-to-text helpers
│   ├── tts.py                    # Text-to-speech helpers
│   ├── undo.py                   # Reversible action undo stack
│   ├── vibe.py                   # Time-of-day companion vibe & return greeting
│   ├── viseme.py                 # Unicode + formant lip-sync engine
│   ├── voice_mood.py             # Local acoustic mood analyzer for avatar expression
│   └── wake_word.py              # Local openwakeword listener ("Hey Magpie" / "Hey Mag")
├── dashboard/                    # Phone remote control server & web UI
│   ├── server.py                 # FastAPI HTTP/HTTPS + WebSocket server (ports 8000/8001)
│   └── static/                   # Mobile web client (app.html, login.html, crypto-js.min.js)
├── memory/                       # Persistence, journal, reflection & config
│   ├── config_manager.py         # Atomic read/write for config/api_keys.json
│   ├── journal.py                # Crash-safe per-turn JSONL conversation journal
│   ├── memory_manager.py         # Single-writer store, prompt builder, and memory.md sync
│   ├── reflect.py                # Evidence-validated post-session learning
│   └── usage.py                  # Tool usage timestamps & routine analyzer
├── plugins/                      # Drop-in user plugins
│   ├── _template.py              # Single-file plugin template
│   └── _whatsapp_core.py         # Shared Playwright WhatsApp Web driver
├── config/                       # App icons & runtime credentials (secrets git-ignored)
├── docs/                         # Architecture specs, hair renderer notes, and design docs
└── tests/                        # Automated unit & offscreen Qt test suite
```

---

## 📚 Documentation

- **[Architecture Guide](docs/ARCHITECTURE.md)** — Detailed breakdown of the Live session pipeline, model ladder, action/plugin registry, memory & reflection lifecycle, safety gates, and remote dashboard.
- **[Holographic Hair Renderer](docs/holographic_hair.md)** — Geometry, visibility sorting, PCM pulse reactivity, and performance notes for the 3D hair meshes.
- **[Capability Architecture Plan](docs/magpie_capabilities_plan.md)** — Design overview for verified actions, task tracking, and local meeting notes.

---

## 🙏 Third-Party Assets

| Asset | Source | Licence |
|---|---|---|
| `core/face_model.obj` | [MediaPipe](https://github.com/google-ai-edge/mediapipe) canonical face model — 468 vertices of human face geometry | Apache License 2.0 |

---

## 🔒 Privacy & Your Data

There is **no Magpie server**, no telemetry, and no user account. All configuration, memory, logs, and certificates stay on your machine:

| Data | Location | Notes |
|---|---|---|
| API key & settings | `config/api_keys.json` | Stored locally in plaintext (git-ignored). |
| Dashboard TLS certs | `config/certs/magpie.{crt,key}` | Self-signed locally; never leaves your machine (git-ignored). |
| Voiceprint embedding | `config/voiceprint.npz` | Local speaker vector for barge-in protection (git-ignored). |
| Long-term memory & diary | `memory/long_term.json`, `memory.md` | Local atomic JSON + editable Markdown mirror (git-ignored). |
| Logs & performance | `logs/magpie.log`, `logs/perf.log` | Local rotating logs with API key masking (git-ignored). |

While a live session is active, your microphone audio (and optional screen/webcam frames when requested) streams directly to Google's Gemini Live API using your own API key.
