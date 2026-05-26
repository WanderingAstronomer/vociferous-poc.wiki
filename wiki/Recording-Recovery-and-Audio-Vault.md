# Recording Recovery and Audio Vault

Version 7 hardens recording durability. The goal is simple: if the app crashes, the power dies, or the window disappears mid-recording, Vociferous should preserve enough audio to let the user recover work where possible.

![Recoverable recordings](images/settings_view-recording.png)

## Audio Vault

The audio vault tracks durable audio assets linked to transcripts and recording sessions. It supports recovery, cleanup, and re-transcription workflows.

## Recoverable Recordings

Recoverable recordings are surfaced after startup when a prior session left durable audio without a completed transcript. The user decides whether to recover or discard them.

## Cache Settings

Audio cache duration and recording length limits are configurable. Larger caches improve recovery and re-transcription flexibility but consume disk space.

## Encryption

Encrypted audio vault options depend on platform secret storage. If the secret backend is unavailable, encrypted vault behavior cannot work reliably. That is a platform fact, not a UI problem.

## Operational Rule

Recovery is a safety net. It is not a substitute for stopping recordings deliberately and letting transcription finish.