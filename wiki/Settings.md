# Settings

Settings control providers, models, recording behavior, refinement, audio durability, safety, diagnostics, and UI behavior.

![Recording settings](images/settings_view-recording.png)

## Speech Recognition

Choose local faster-whisper/CTranslate2 or Groq ASR. Configure model, language, device preference, prompt behavior, and provider credentials.

## Refinement

Choose local CTranslate2, LM Studio, or Groq. Configure model IDs, base URLs, API key source, thinking behavior, prompt defaults, Smart Refinement, and runtime restart behavior.

## Recording and Audio

Configure hotkey mode, maximum recording length, audio cache duration, recording recovery, and audio vault behavior.

## Safety and Maintenance

Safety surfaces cover destructive-action confirmation, transcript clearing, exports, recoverable recordings, diagnostics snapshots, and log access.

## When Settings Require Restart

Provider/model changes can require an engine restart. Vociferous compares saved settings against the loaded runtime so the restart banner is about actual runtime drift, not whatever half-loaded state happened during startup.