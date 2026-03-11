<div align="center">
  <h1 id="vociferous-wiki">Vociferous Wiki</h1>
  <p><strong>Privacy-first, offline speech-to-text for Linux, macOS, and Windows</strong></p>

  <p>
    <img src="https://img.shields.io/badge/platform-Linux%20%7C%20macOS%20%7C%20Windows-green.svg" alt="Platforms"/>
    <img src="https://img.shields.io/badge/license-AGPL--3.0-blue.svg" alt="License AGPL-3.0"/>
    <img src="https://img.shields.io/badge/python-3.12%2B-blue.svg" alt="Python 3.12+"/>
  </p>

  <br/>
  <img src="https://raw.githubusercontent.com/wiki/WanderingAstronomer/Vociferous/wiki/images/transcribe_view-recording.png" alt="Vociferous Transcribe View during active recording" width="800"/>
  <p><em>The main transcription workspace with audio-reactive recording pulse, session tags, and activity heatmap.</em></p>
</div>

<hr/>

## Overview

**Vociferous** is a cross-platform desktop dictation system that transforms speech into text entirely on your machine. It uses **OpenAI's Whisper** (via `faster-whisper` / CTranslate2) for offline transcription and optional **Small Language Model** refinement for grammar, formatting, and intelligent editing.

Your voice data never leaves your device.

### Key Features

| Feature | Description |
| :--- | :--- |
| **Offline Transcription** | Whisper ASR running locally via CTranslate2. No cloud, no latency, no data sharing. |
| **AI Refinement** | SLM-powered text polishing with 5 intensity levels, custom prompts, and saved templates. |
| **Cross-Platform** | Native window shell on Linux (GTK+WebKitGTK), macOS (Cocoa+WebKit), Windows (EdgeChromium). |
| **Tag System** | Organize transcripts with color-coded tags, bulk assignment, and filtered search. |
| **Full-Text Search** | FTS5-powered instant search across all transcripts with prefix matching. |
| **Audio Import** | Transcribe existing audio files (WAV, MP3, FLAC, OGG, M4A, and more). |
| **Export** | Markdown, JSON, CSV, and plain text export with selection-aware formatting. |
| **CUDA Acceleration** | Automatic GPU detection for near-instant inference on NVIDIA hardware. |
| **Analytics Dashboard** | Speaking speed, productivity metrics, activity heatmap, and processing performance. |

---

## Getting Started

> [!TIP]
> **[Installation & First Run Guide](Getting-Started)**

---

## Documentation

### Core Concepts

| Topic | Description |
| :--- | :--- |
| [Architecture](Architecture) | Hybrid Python/JS stack, intent-driven design, threading model. |
| [Design System](Design-System) | CSS custom properties, Tailwind v4, token-based theming. |
| [Data & Persistence](Data-and-Persistence) | SQLite schema, FTS5 search, tags, immutability model. |

### View Reference

| View | Purpose |
| :--- | :--- |
| [Transcribe](View-Transcribe) | Live recording, audio-reactive visualization, audio import. |
| [Transcripts](View-Transcripts) | Browse, search, sort, tag, export, and bulk-manage transcripts. |
| [Refine](View-Refine) | SLM-powered text refinement with diff view and prompt system. |
| [Edit](View-Edit) | Focused text editing with markdown preview and retranscribe. |
| [Settings](View-Settings) | ASR, recording, output, appearance, and maintenance configuration. |
| [User](View-User) | Analytics dashboard with productivity metrics and processing performance. |

### Advanced Topics

| Page | Description |
| :--- | :--- |
| [UI Views Overview](UI-Views-Overview) | Navigation system, shared components, reactive stores. |
| [Refinement System](Refinement-System) | SLM architecture, prompt construction, chain-of-thought parsing. |
| [Testing Philosophy](Testing-Philosophy) | Two-tier test strategy, contract tests, architecture guardrails. |

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Language** | Python 3.12+ |
| **Window Shell** | pywebview (GTK on Linux, Cocoa on macOS, EdgeChromium on Windows) |
| **Frontend** | Svelte 5 (Runes) + Tailwind CSS v4 + Vite |
| **Backend API** | Litestar (REST + WebSocket) |
| **ASR Engine** | CTranslate2 via faster-whisper |
| **SLM Refinement** | CTranslate2 Generator + HuggingFace tokenizers |
| **Voice Activity** | Silero VAD (ONNX Runtime) |
| **Storage** | SQLite (WAL mode, FTS5) |
| **Input** | evdev (Wayland) / pynput (X11, macOS, Windows) |

---

## Additional Screenshots

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 15px; justify-items: center;">
  <div style="text-align: center;">
    <img src="https://raw.githubusercontent.com/wiki/WanderingAstronomer/Vociferous/wiki/images/transcriptions_view.png" alt="Transcriptions Library" style="width: 100%; max-width: 400px; height: auto;">
    <br/><em>Searchable transcript library with tags and bulk actions</em>
  </div>
  <div style="text-align: center;">
    <img src="https://raw.githubusercontent.com/wiki/WanderingAstronomer/Vociferous/wiki/images/refinement_view.png" alt="Refine View" style="width: 100%; max-width: 400px; height: auto;">
    <br/><em>AI refinement workspace with side-by-side comparison</em>
  </div>
  <div style="text-align: center;">
    <img src="https://raw.githubusercontent.com/wiki/WanderingAstronomer/Vociferous/wiki/images/edit_view.png" alt="Edit View" style="width: 100%; max-width: 400px; height: auto;">
    <br/><em>Focused editor with markdown rendering and tag management</em>
  </div>
  <div style="text-align: center;">
    <img src="https://raw.githubusercontent.com/wiki/WanderingAstronomer/Vociferous/wiki/images/user_view-dashboard.png" alt="User Analytics" style="width: 100%; max-width: 400px; height: auto;">
    <br/><em>Analytics dashboard with productivity metrics and streaks</em>
  </div>
</div>
