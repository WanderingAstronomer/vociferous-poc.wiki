# Transcription Library

The Transcriptions view is the corpus browser: search, sort, filter, tag, export, refine, edit, and bulk-manage records.

![Transcriptions library](images/transcriptions_view.png)

## Search and Filters

Vociferous uses SQLite FTS5 for text search and supports tag filtering. Tag filter modes can express broad matching or tighter intersections, depending on whether the user wants any matching tag or all selected tags.

## Bulk Actions

Multi-select transcripts to delete, tag, export, refine, copy, or continue workflows. Bulk actions should operate on selected records, not hidden state. If selection behavior feels surprising, it is a bug worth filing.

## Protected Prompt Records

Prompt-tagged shipped content and user prompt transcripts are treated carefully so prompt library material does not pollute ordinary transcript counts and analytics.

## Analytics Exclusion

Test recordings can be excluded from analytics. Use this when validating ASR, providers, prompts, or UI flows so metrics remain about real use instead of maintenance noise.