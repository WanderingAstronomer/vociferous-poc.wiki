# View: Transcribe

The **TranscribeView** is Vociferous's primary workspace — where recordings happen, transcriptions land, and quick edits begin. It's the default view on launch.

<<<<<<< HEAD
![Transcribe View](images/transcribe_view-idle.png)
=======
![Transcribe View](wiki/images/transcribe_view-idle.png)
>>>>>>> 1dd9597 (v6.0.0 — Complete Wiki Overhaul)

---

## State Machine

The view drives a six-state workflow:

```
IDLE → RECORDING → TRANSCRIBING → READY → VIEWING → EDITING
```

| State | Trigger | UI |
|-------|---------|-----|
| **Idle** | App startup / transcript cleared | Greeting, recent sessions, session stats |
| **Recording** | Hotkey or mic button | Pulsing blob, elapsed timer, audio level bar |
| **Transcribing** | Recording stopped | Spinner with "Processing audio…" |
| **Ready** | `transcription_complete` event | Full transcript with action buttons |
| **Viewing** | Selected from recent sessions list | Transcript display (read-only) |
| **Editing** | Click "Edit" on a ready transcript | Textarea with save/discard |

---

## Idle State

When no recording or transcript is active:

- **Greeting** — Time-of-day greeting ("Good morning", "Good afternoon", "Good evening"), personalized with the user's name if configured
- **SLM Insight** — An AI-generated observation displayed as the Message of the Day
- **Recent Sessions** — Clickable list of recent transcripts for quick access
- **Activity Heatmap** — Visual calendar of recording activity (shown when session count > 0)
- **Session Stats** — Today's word count, session count, and average WPM

## Recording State

<<<<<<< HEAD
![Active Recording](images/transcribe_view-recording.png)
=======
![Active Recording](wiki/images/transcribe_view-recording.png)
>>>>>>> 1dd9597 (v6.0.0 — Complete Wiki Overhaul)

- **RecordingPulse** — Audio-reactive blob animation (10-point Catmull-Rom spline with 280ms retarget) that responds to real-time voice activity via `audio_level` WebSocket events
- **Elapsed Timer** — Updated every second
- **Controls** — Stop (finalize) or Cancel (discard without transcribing)

Recording is triggered by either clicking the mic button or pressing the configured global hotkey. The hotkey works system-wide — even when Vociferous is in the background.

## Transcribing State

After recording stops, ASR inference runs on a dedicated background thread. The UI shows a spinner. The `transcription_complete` WebSocket event signals completion.

## Ready / Viewing State

The completed transcript is displayed with:

- **Title** — Auto-generated from content (editable)
- **Metadata** — Duration, word count, timestamp
- **Tag Bar** — Quick-tag assignment (session tags are remembered in localStorage)
- **Action Buttons**:
  - **Copy** — Copy to clipboard
  - **Edit** — Switch to inline editing
  - **Refine** — Navigate to RefineView with this transcript
  - **Delete** — Remove transcript
  - **Append** — Continue recording and merge into this transcript

## Editing State

Inline editing within TranscribeView (lighter than the full EditView):

- **Textarea** replacing the read-only display
- **Markdown Preview** toggle (if enabled in Settings)
- **Save** (Ctrl+S) — dispatches `commit_edits` intent
- **Discard** — reverts to original text

---

## Special Features

### Audio Import

Click the import button to bring in external audio files for transcription. Supported formats: WAV, MP3, M4A, FLAC, OGG, WEBM.

### Append Mode

Continue recording onto a previous transcript. The new audio is merged with the existing text via the `append_to_transcript` intent. The append target is tracked in the navigation store.

### Session Tags

Tags selected during a session are persisted to `localStorage` and automatically assigned to new transcripts. This lets you batch-tag a series of related recordings.

### Auto-Refine

When enabled in Settings (`output.auto_refine`), new transcriptions are automatically sent to the SLM for refinement. The refined text is committed silently without user intervention.

### Re-Transcribe

If audio is cached (configurable in Settings), you can re-run ASR on the original audio — useful after changing the ASR model to a larger one.

---

## WebSocket Events

| Event | Effect |
|-------|--------|
| `recording_started` | Transition to Recording state, reset transcript |
| `recording_stopped` | Transition to Transcribing (unless cancelled) |
| `transcription_complete` | Display transcript, auto-assign session tags, trigger auto-refine |
| `transcription_error` | Show error message in transcript area |
| `audio_level` | Update RecordingPulse amplitude (0–1 scale) |
| `motd_ready` | Update SLM insight greeting |
| `config_updated` | Refresh refinement/auto-refine/username settings |
| `refinement_complete` | Auto-commit refined text (if auto-refine triggered it) |
| `transcript_updated` | Reload title and tags for current transcript |
| `tag_created/updated/deleted` | Reload tag list |

---

## See Also

- [UI Views Overview](UI-Views-Overview) — Navigation and component architecture
- [View: Transcripts](View-Transcripts) — Browse and manage all transcripts
- [Architecture](Architecture) — Intent pattern and threading model
