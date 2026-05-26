# Data, Privacy, and Persistence

Vociferous is single-user and local-first. The user owns the database and model cache on their machine.

## Persistence Model

- Transcripts live in SQLite.
- FTS5 powers full-text search.
- Raw ASR text is immutable.
- Edits and refinements are variants.
- Tags and titles structure records.
- Audio assets are linked through the audio vault.
- Provider/model/runtime provenance is stored for captures and refinements.

## Privacy Boundary

Local ASR and local refinement do not require network access after model download. External providers receive data only when selected.

## External Provider Data Flow

- Groq ASR receives audio.
- Groq refinement receives transcript text and prompt content.
- LM Studio refinement receives transcript text and prompt content at the configured base URL.

## API Keys

Provider keys are read from environment variables or platform secret storage. They are not written to `settings.json`.

## Analytics

Analytics are computed from the local transcript corpus. Test or junk recordings can be excluded so dashboard numbers stay meaningful.