# Architecture

This page documents the system design of Vociferous — its component layers, communication patterns, and threading model.

---

## Overview

Vociferous is a **hybrid Python/JavaScript desktop application**. The Python backend handles all business logic, audio capture, ASR inference, and SLM refinement. The JavaScript frontend (Svelte 5) provides the user interface, rendered inside a native OS window via `pywebview`.

Communication between frontend and backend happens over **REST** (commands) and **WebSocket** (state synchronization), even though both run locally.

### Layer Separation

```
┌─────────────────────────────────────────────┐
│  pywebview Window (Native OS Shell)         │
│  ┌───────────────────────────────────────┐  │
│  │  Svelte 5 SPA (Vite + Tailwind v4)    │  │
│  │  ┌──────────┐  ┌──────────────────┐   │  │
│  │  │ REST API │  │ WebSocket Events │   │  │
│  │  └────┬─────┘  └────────┬─────────┘   │  │
│  └───────┼─────────────────┼─────────────┘  │
└──────────┼─────────────────┼────────────────┘
           │                 │
┌──────────┼─────────────────┼────────────────┐
│  Litestar Server (API Thread)               │
│  ┌────────────────────────────────────────┐ │
│  │          CommandBus / EventBus         │ │
│  └──────────┬─────────────┬───────────────┘ │
│             │             │                 │
│  ┌──────────┴──┐   ┌──────┴───────────┐     │
│  │  Handlers   │   │  Services        │     │
│  │  (Intents)  │   │  (Audio, ASR,    │     │
│  │             │   │   SLM, DB)       │     │
│  └─────────────┘   └──────────────────┘     │
└─────────────────────────────────────────────┘
```

### Key Source Files

| File | Purpose |
|------|---------|
| `src/main.py` | Entry point, lock file, launches coordinator |
| `src/core/application_coordinator.py` | **Composition root** — wires all components |
| `src/core/command_bus.py` | Intent dispatch and handler registry |
| `src/core/event_bus.py` | Event publication and subscription |
| `src/api/app.py` | Litestar application factory |
| `src/core/resource_manager.py` | Platform-aware path resolution |
| `src/core/settings.py` | Settings persistence (JSON) |

---

## The Intent Pattern (H-Pattern)

All state changes follow a strict unidirectional flow:

```
Frontend UI → POST /api/intents → CommandBus → Handler → Service Logic → EventBus → WebSocket → Frontend Store
```

### Rules

1. **API handlers only dispatch intents.** They never call services directly.
2. **Handlers coordinate.** They call services, update the database, and emit events.
3. **Events flow outward.** The EventBus pushes state changes to the frontend via WebSocket.

### Example: Recording Flow

```
User clicks mic → POST /api/intents { type: "BeginRecordingIntent" }
  → CommandBus dispatches to RecordingHandler
  → Handler starts audio capture thread
  → Handler emits "recording_started" via EventBus
  → WebSocket broadcasts to frontend
  → Frontend updates recording state, shows pulse animation

User clicks stop → POST /api/intents { type: "StopRecordingIntent" }
  → RecordingHandler stops capture, calls TranscriptionService.transcribe()
  → Whisper inference runs (background thread)
  → Result saved to DB, events emitted
  → WebSocket broadcasts transcript to frontend
```

### Intent Catalog

Intents are defined as dataclasses in `src/core/intents/`:

| Category | Intents |
|----------|---------|
| **Recording** | `BeginRecordingIntent`, `StopRecordingIntent`, `CancelRecordingIntent`, `ToggleRecordingIntent` |
| **Transcripts** | `CommitEditsIntent`, `RevertToRawIntent`, `DeleteTranscriptIntent`, `BatchDeleteTranscriptsIntent`, `RenameTranscriptIntent`, `RetitleTranscriptIntent`, `AppendToTranscriptIntent` |
| **Refinement** | `RefineTranscriptIntent`, `CommitRefinementIntent`, `BulkRefineTranscriptsIntent`, `CancelBulkRefinementIntent` |
| **Tags** | `CreateTagIntent`, `UpdateTagIntent`, `DeleteTagIntent`, `AssignTagsIntent`, `BatchToggleTagIntent` |
| **System** | `UpdateConfigIntent`, `ClearTranscriptsIntent`, `RestartEngineIntent`, `RefreshInsightIntent`, `ImportAudioFileIntent` |

---

## ApplicationCoordinator

The `ApplicationCoordinator` (`src/core/application_coordinator.py`) is the **composition root** — the single place where all components are instantiated and wired.

### Responsibilities

| Responsibility | Description |
|----------------|-------------|
| Component creation | Instantiates DB, services, handlers, API server |
| Bus wiring | Registers intent handlers with CommandBus |
| Lifecycle | Manages startup (window + API thread) and shutdown |
| Event routing | Connects EventBus to WebSocket broadcast |

### Startup Sequence

1. Initialize settings (`init_settings()`)
2. Create `TranscriptDB` (runs migrations)
3. Create services (`TranscriptionService`, `SLMRuntime`, `AudioService`)
4. Create handlers and register with `CommandBus`
5. Start Litestar API server on a background thread
6. Open `pywebview` window pointing at `frontend/dist/index.html`

### Invariant

> **The coordinator is the ONLY component that wires services to handlers.** Individual handlers receive their dependencies via constructor injection — they never import services directly.

---

## Threading Model

Vociferous runs four distinct execution contexts:

```
┌────────────────────────────┐
│  Main/UI Thread            │  ← pywebview event loop (GTK/Cocoa/MSHTML)
│  ZERO blocking allowed     │
├────────────────────────────┤
│  API Thread                │  ← Litestar async server (uvicorn)
│  Handles REST + WebSocket  │
├────────────────────────────┤
│  Recording Thread          │  ← Audio capture + Whisper inference
│  One at a time             │
├────────────────────────────┤
│  SLM Thread                │  ← CTranslate2 text refinement
│  Locked (no concurrent)    │
└────────────────────────────┘
```

### Thread Safety Rules

| Rule | Rationale |
|------|-----------|
| No blocking on the UI thread | pywebview shares the OS event loop — blocking it freezes the window |
| No blocking in `async def` API routes | Litestar uses asyncio — blocking stalls all other requests |
| SLM inference uses a lock | CTranslate2 Generator is not thread-safe for concurrent calls |
| ASR model loaded once | Whisper model is initialized at startup and reused — no repeated loading |
| Database writes use `write_lock` | SQLite WAL mode handles concurrent reads, but writes are serialized |

---

## API Layer

The backend exposes a Litestar REST + WebSocket API. The frontend treats it as a remote service, even though everything runs locally.

### Route Groups

| Module | Prefix | Purpose |
|--------|--------|---------|
| `src/api/transcripts.py` | `/api/transcripts` | CRUD, search, refinement, batch operations |
| `src/api/tags.py` | `/api/tags` | Tag CRUD and assignment |
| `src/api/system.py` | `/api/` | Config, engine control, models, health, window, import/export |

### WebSocket Events

The WebSocket at `/ws` broadcasts events from the `EventBus` to all connected clients. Events include:

| Event | Payload | Trigger |
|-------|---------|---------|
| `recording_started` | session info | Recording begins |
| `transcription_complete` | transcript data | ASR finishes |
| `refinement_complete` | transcript ID, refined text | SLM finishes |
| `bulk_refinement_progress` | completed/failed/total | Batch refinement update |
| `config_updated` | full settings | Settings changed |
| `download_progress` | status, percent, message | Model downloading |
| `transcript_deleted` | transcript ID | Deletion |
| `tags_updated` | tag list | Tag CRUD |

---

## Service Layer

Services in `src/services/` encapsulate business logic. They are stateless (aside from loaded models) and never import from `src/api/`.

| Service | File | Purpose |
|---------|------|---------|
| `TranscriptionService` | `transcription_service.py` | Whisper ASR inference, model management |
| `SLMRuntime` | `slm_runtime.py` | CTranslate2 Generator lifecycle, text generation |
| `AudioService` | `audio_service.py` | Audio capture coordination, device management |
| `AudioPipeline` | `audio_pipeline.py` | Recording pipeline (capture → VAD → buffer) |
| `AudioCache` | `audio_cache.py` | WAV file caching for retranscription |
| `AudioSpool` | `audio_spool.py` | Crash-resilient PCM spool for recording safety |

### Service Isolation Invariant

> **Services MUST NOT import from `src/api/`.** The API layer dispatches intents and reads data — it never reaches into service internals.

---

## See Also

- [Data and Persistence](Data-and-Persistence) — Database schema and access patterns
- [Refinement System](Refinement-System) — SLM architecture details
- [UI Views Overview](UI-Views-Overview) — Frontend component architecture
