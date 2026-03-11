# Data and Persistence

This page documents the database layer, schema, search infrastructure, and data access patterns.

---

## Overview

Vociferous uses **raw SQLite** (no ORM) with WAL mode for concurrent read access. The database is managed by `TranscriptDB` (`src/database/db.py`), which provides a clean API for all operations.

### Database Location

| Platform | Path |
|----------|------|
| Linux | `~/.local/share/vociferous/vociferous.db` |
| macOS | `~/Library/Application Support/vociferous/vociferous.db` |
| Windows | `%LOCALAPPDATA%\vociferous\vociferous.db` |

Override with `VOCIFEROUS_DATA_DIR` environment variable.

---

## Schema

### Transcripts

The primary entity. Each row represents one recording session or imported audio file.

```sql
CREATE TABLE transcripts (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    timestamp       TEXT    UNIQUE NOT NULL,
    raw_text        TEXT    NOT NULL,
    normalized_text TEXT    NOT NULL,
    display_name    TEXT,
    duration_ms          INTEGER DEFAULT 0,
    speech_duration_ms   INTEGER DEFAULT 0,
    transcription_time_ms INTEGER DEFAULT 0,
    refinement_time_ms   INTEGER DEFAULT 0,
    created_at      TEXT    NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%f', 'now')),
    include_in_analytics INTEGER NOT NULL DEFAULT 1,
    has_audio_cached     INTEGER NOT NULL DEFAULT 0,
    is_protected         INTEGER NOT NULL DEFAULT 0
);
```

#### Column Reference

| Column | Purpose |
|--------|---------|
| `raw_text` | **Immutable** verbatim Whisper output. Never modified after creation. |
| `normalized_text` | Mutable user-facing text. Updated by edits and refinement. |
| `display_name` | Optional user-provided or SLM-generated title. |
| `duration_ms` | Total recording duration (wall clock). |
| `speech_duration_ms` | VAD-detected speech time (excludes silence). |
| `transcription_time_ms` | Whisper inference wall-clock time. |
| `refinement_time_ms` | SLM refinement wall-clock time. |
| `include_in_analytics` | Whether this transcript counts toward usage stats. |
| `has_audio_cached` | Whether a WAV file exists in the audio cache. |
| `is_protected` | Prevents accidental deletion. |

### Tags

User-created and system tags for organizing transcripts.

```sql
CREATE TABLE tags (
    id         INTEGER PRIMARY KEY AUTOINCREMENT,
    name       TEXT    NOT NULL,
    color      TEXT,
    is_system  INTEGER NOT NULL DEFAULT 0,
    created_at TEXT    NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%f', 'now'))
);
```

The `is_system` flag marks built-in tags (e.g., `Prompt` — used for storing saved refinement prompts).

### Transcript-Tag Junction

```sql
CREATE TABLE transcript_tags (
    transcript_id INTEGER NOT NULL REFERENCES transcripts(id) ON DELETE CASCADE,
    tag_id        INTEGER NOT NULL REFERENCES tags(id)        ON DELETE CASCADE,
    UNIQUE(transcript_id, tag_id)
);
```

### Full-Text Search (FTS5)

```sql
CREATE VIRTUAL TABLE transcripts_fts USING fts5(
    content=transcripts,
    content_rowid=id,
    raw_text,
    normalized_text
);
```

FTS5 indexes are kept in sync via triggers on INSERT, UPDATE, and DELETE. Search queries use prefix matching — each search term is wrapped as `"term"*` for partial-word matching.

---

## Immutability Model

> **`raw_text` is NEVER overwritten.** It preserves the original ASR output for the lifetime of the transcript.

- **Edits** update `normalized_text` only
- **Refinement** updates `normalized_text` with the SLM output
- **Revert-to-raw** copies `raw_text` back into `normalized_text`
- The original transcription is always recoverable

This is a hard invariant validated by contract tests.

---

## TranscriptDB

The `TranscriptDB` class (`src/database/db.py`) is the **sole database access point**. All reads and writes go through it.

### Key Methods

| Method | Purpose |
|--------|---------|
| `add_transcript(...)` | Insert new transcript + FTS index |
| `get_transcript(id)` | Retrieve single transcript by ID |
| `get_transcripts(limit, offset, sort_by, sort_dir, tag_ids, tag_mode)` | Paginated, sorted, filtered listing |
| `search_transcripts(query, limit, offset)` | FTS5 full-text search |
| `update_normalized_text(id, text)` | Edit transcript text |
| `update_display_name(id, name)` | Rename transcript |
| `update_refinement_time(id, ms)` | Store SLM processing time |
| `delete_transcript(id)` | Remove transcript + cascade tags |
| `batch_delete(ids)` | Bulk removal |
| `get_all_tags()` | List all tags |
| `create_tag(name, color)` | Create new tag |
| `assign_tags(transcript_id, tag_ids)` | Set exact tag set |
| `batch_toggle_tag(transcript_ids, tag_id, action)` | Add/remove tag from multiple transcripts |
| `count()` | Total transcript count |

### Thread Safety

- **Reads** are concurrent (SQLite WAL mode)
- **Writes** are serialized via a `threading.Lock` (`write_lock`)
- The database connection uses `check_same_thread=False` for cross-thread access

---

## Migrations

Schema evolution is handled by `src/database/migrations.py`. Migrations are ordered functions registered in a `MIGRATIONS` list.

The current schema version is **10**.

| Version | Migration | Description |
|---------|-----------|-------------|
| 1 | Initial | Base schema |
| 2 | Display name | Add `display_name` column |
| 3 | FTS5 | Create full-text search virtual table |
| ... | ... | ... |
| 8 | Tags | Create tags table, transcript_tags junction, system Prompt tag |
| 9 | Analytics | Add `include_in_analytics`, `has_audio_cached`, `is_protected` |
| 10 | Processing timing | Add `transcription_time_ms`, `refinement_time_ms` |

Migrations run automatically on startup. Each one checks `PRAGMA user_version` and applies only if needed.

---

## Audio Cache

Recorded audio is cached as 16 kHz mono WAV files in `~/.cache/vociferous/audio_cache/`.

| Aspect | Detail |
|--------|--------|
| Format | 16 kHz, mono, int16 WAV |
| Naming | `<transcript_id>.wav` |
| TTL | Configurable via `audio_cache_minutes` setting |
| Purpose | Enables retranscription with different models |
| Indicator | `has_audio_cached` flag on transcript |

### Audio Spool

During recording, raw PCM data is continuously written to `~/.cache/vociferous/audio_spool/` as a crash-safety measure. If the application crashes mid-recording, the spool can be recovered on next startup.

---

## See Also

- [Architecture](Architecture) — How the DB fits into the system
- [View: Transcripts](View-Transcripts) — Transcript browsing and search UI
- [Refinement System](Refinement-System) — How refinement updates normalized_text
