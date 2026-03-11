# View: Transcripts

The **TranscriptsView** is the library — a searchable, filterable, sortable list of every transcript with full-text search, tag management, and bulk operations.

<<<<<<< HEAD
![Transcripts View](images/transcriptions_view.png)
=======
![Transcripts View](wiki/images/transcriptions_view.png)
>>>>>>> 1dd9597 (v6.0.0 — Complete Wiki Overhaul)

---

## Layout

- **Header** — Search bar + tag filter chips
- **Controls** — Sort buttons, pagination info, per-page selector
- **Card List** — Transcript cards with title, preview, metadata, tags
- **Action Bar** — Context-sensitive buttons for selected transcript(s)
- **Bulk Progress** — Overlay progress bar during batch operations

---

## Search

Full-text search powered by SQLite FTS5:

- **Debounced input** (250ms) to avoid request spam
- Searches across raw text, normalized text, and titles
- Results show highlighted match context
- Pagination applies to search results independently
- "Load more" pattern for progressive disclosure

When a search query is active, the view switches from paginated mode to search-result mode with its own total count.

---

## Tag Filtering

- **Tag chips** displayed below the search bar
- Click a tag to toggle it as a filter
- **ANY / ALL mode** — toggle between matching transcripts with *any* selected tag vs. *all* selected tags
- Tag filtering is applied on top of search when both are active
- Create, rename, recolor, or delete tags from the tag popover

---

## Sorting & Pagination

| Control | Options |
|---------|---------|
| **Sort by** | Date (default), Title, Duration, Word Count |
| **Sort direction** | Ascending / Descending |
| **Per page** | 10 / 25 / 50 (persisted to config) |
| **Navigation** | Previous / Next / specific page |

Page size preference is saved server-side via `updateConfig()`.

---

## Single-Select Actions

Click a transcript card to select it. Available actions:

| Action | Effect |
|--------|--------|
| **Edit** | Navigate to EditView with this transcript |
| **Continue** | Enter append mode in TranscribeView (record more audio into this transcript) |
| **Refine** | Navigate to RefineView with this transcript pre-selected |
| **Delete** | Delete after confirmation |
| **Copy** | Copy transcript text to clipboard |

---

## Multi-Select & Bulk Operations

Hold **Ctrl** to toggle individual items. Hold **Shift** for range selection. The selection manager tracks order for range operations.

### Bulk Actions

| Action | Effect |
|--------|--------|
| **Bulk Refine** | Refine all selected transcripts with configurable level and custom instructions. Shows progress bar (completed/failed/total). Can be cancelled mid-run. On completion, offers spot-check continuation for remaining items. |
| **Batch Delete** | Delete all selected transcripts after confirmation |
| **Tag Toggle** | Add or remove a tag across all selected transcripts |

### Bulk Refinement Progress

During batch refinement, the view shows:
- Progress bar with completion percentage
- Count of completed / failed / total
- Cancel button
- On completion: summary toast and option to continue with remaining unrefined items

---

## Export

The export popover offers download in multiple formats:

| Format | Content |
|--------|---------|
| **Markdown** | Formatted `.md` file |
| **JSON** | Structured data export |
| **CSV** | Spreadsheet-compatible |

Exports are written to disk via the file system API.

---

## WebSocket Events

| Event | Effect |
|-------|--------|
| `transcription_complete` | Reload transcript list |
| `transcript_deleted` | Remove from view, clear selection |
| `transcripts_batch_deleted` | Remove batch, clear selection |
| `refinement_complete` | Reload list (transcript may have updated text) |
| `transcript_updated` | Reload list |
| `bulk_refinement_started` | Initialize progress tracking |
| `bulk_refinement_progress` | Update progress bar |
| `bulk_refinement_complete` | Show summary, offer spot-check continuation |
| `bulk_refinement_error` | Show error in progress overlay |
| `tag_created/updated/deleted` | Reload tag list and data |

---

## See Also

- [View: Edit](View-Edit) — Focused single-transcript editor
- [View: Refine](View-Refine) — SLM refinement workspace
- [Data and Persistence](Data-and-Persistence) — FTS5 and database schema
