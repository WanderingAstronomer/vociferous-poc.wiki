# Getting Started

Vociferous is for single-user dictation, not meetings. It records one voice, transcribes it, stores the raw transcript, and lets the user refine, edit, tag, search, export, and recover that record.

## The Core Loop

1. Open the Transcribe view.
2. Click the mic button or use the configured hotkey.
3. Speak.
4. Stop recording.
5. Review the transcript.
6. Refine, edit, tag, copy, export, or continue recording.

![Fresh Transcribe view](images/transcribe_view-idle.png)

## What Happens After Recording

Vociferous runs voice activity detection, transcribes speech through the selected ASR provider, post-processes the text, stores the transcript, and emits UI events over WebSocket. Depending on settings, it may also copy the transcript, generate a title, schedule insights, or run automatic refinement.

The raw transcript is preserved. Edits and refinements become variants, because overwriting original captured speech is data vandalism.

## Local vs External Providers

Local mode keeps transcription and refinement on the machine after models are downloaded. External providers are opt-in. Groq can be used for transcription and refinement. LM Studio can be used for local-server refinement.

## First Decisions

- Use local models if privacy and offline operation matter most.
- Use LM Studio if you already run local GGUF/chat models and want Vociferous to call them.
- Use Groq if you need larger hosted models or faster inference than your hardware can provide.
- Enable audio recovery if losing a recording would be unacceptable.
- Create prompt transcripts for repeatable refinement styles.