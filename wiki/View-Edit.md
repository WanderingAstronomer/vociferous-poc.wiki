# View: Edit

The **EditView** is a dedicated single-transcript editor for detailed editing, tag management, and metadata control. It's the "deep work" complement to TranscribeView's inline editing.

<<<<<<< HEAD
![Edit View](images/edit_view.png)
=======
![Edit View](wiki/images/edit_view.png)
>>>>>>> 1dd9597 (v6.0.0 — Complete Wiki Overhaul)

---

## Layout

- **Header** — Back button, editable title, metadata (date, duration)
- **Controls** — Markdown preview toggle, analytics inclusion toggle
- **Refined Banner** — Shown if transcript has been refined; offers revert
- **Tag Bar** — Full tag management
- **Editor** — Textarea or markdown preview
- **Footer** — Statistics strip + Save/Discard buttons

---

## Getting Here

EditView is always navigated to *with a specific transcript*. Entry points:

| From | How |
|------|-----|
| TranscribeView | Click "Edit" on a completed transcript |
| TranscriptsView | Select a transcript → click "Edit" |
| RefineView | Click "Edit" to modify a prompt transcript |

The navigation store tracks `editReturnTarget` so the back button returns you to wherever you came from.

---

## Features

### Text Editing

- Standard textarea with the transcript's text
- Ctrl+S saves, Escape discards
- Dirty tracking: unsaved changes show a visual indicator and trigger a save prompt

### Markdown Preview

Toggle between raw text editing and rendered markdown preview. The default can be set in Settings (`display.render_markdown_in_editor`).

### Title Editing

Click the pencil icon next to the title to rename inline. Press Enter to confirm, Escape to cancel. Dispatches `renameTranscript()`.

### Revert to Raw

If the transcript has been refined (has a `Refined` system tag):
- A banner shows at the top indicating the text was refined
- **Revert** button discards the refined version and restores the original raw transcription
- Dispatches `revert_to_raw` intent and removes the Refined tag

### Re-Transcribe

If audio is cached for this transcript, a button allows re-running ASR with the current model. Useful after switching to a higher-quality ASR model.

### Analytics Inclusion

Toggle switch to include/exclude this transcript from UserView analytics calculations. Dispatches `set_analytics_inclusion` intent. Useful for test recordings or unusual sessions you don't want skewing your stats.

### Tag Management

Full tag operations via the TagBar component:
- Assign/remove tags from the transcript
- Create new tags with custom colors
- Delete tags (removes from all transcripts)
- Edit tag colors

---

## Statistics Strip

The footer shows real-time text analytics:

| Metric | Description |
|--------|-------------|
| **Words** | Word count of current text |
| **Duration** | Original recording duration |
| **WPM** | Words per minute (words ÷ duration) |
| **FK Grade** | Flesch-Kincaid readability grade level |
| **Speech %** | Percentage of recording that was speech (from VAD) |
| **Fillers** | Count of detected filler words |

---

## WebSocket Events

| Event | Effect |
|-------|--------|
| `transcript_updated` | Reload transcript data |
| `tag_created/updated/deleted` | Reload tags; refresh transcript if tag was removed |

---

## See Also

- [View: Transcribe](View-Transcribe) — Inline editing in the recording workspace
- [View: Refine](View-Refine) — AI-powered text refinement
- [Data and Persistence](Data-and-Persistence) — Immutability model and variants
