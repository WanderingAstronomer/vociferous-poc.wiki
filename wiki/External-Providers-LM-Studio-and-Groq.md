# External Providers: LM Studio and Groq

External providers are opt-in. They are powerful because they let users access larger or faster models than local hardware can comfortably run. They are also a privacy boundary: selected text or audio is sent to the provider.

## LM Studio

LM Studio is supported for refinement.

1. Install LM Studio.
2. Download and load a chat/instruct model.
3. Start the local server.
4. In Vociferous, set refinement provider to LM Studio.
5. Use base URL `http://localhost:1234/v1` unless you changed it.
6. Refresh/select the provider model.
7. Test and save settings.

If LM Studio runs on localhost, refinement stays on the machine. If the base URL points at another machine, transcript text goes there.

## Groq

Groq is supported for transcription and refinement.

```text
Base URL: https://api.groq.com/openai/v1
API key env var: GROQ_API_KEY
```

Groq ASR uses OpenAI-compatible audio transcription endpoints. Groq refinement uses OpenAI-compatible chat completions.

## API Keys

Provider keys can be supplied through environment variables or stored in the platform secret backend. They are not serialized into `settings.json`.

Linux stored keys require a working Secret Service backend. If that backend is locked or unavailable, use environment variables.

## Provider Diagnostics

The Settings view exposes provider readiness and test actions. A stopped LM Studio server should report unreachable, not ready. If a provider says it is ready while it is plainly down, file a bug; that is not optimism, it is lying.