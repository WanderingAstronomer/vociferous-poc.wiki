# Architecture

Vociferous is a hybrid Python/Svelte desktop application with a strict command/event boundary.

## Product Boundary

Vociferous turns one person's speech into structured, refinable records. It is not a meeting bot, team system, sync service, or downstream agent. Those features are out of scope.

## H-Pattern

```text
Frontend UI -> POST /api/intents -> CommandBus -> Handler/Service logic -> EventBus -> WebSocket -> Frontend state
```

API handlers dispatch intents. They do not call services directly.

## Composition Root

`src/core/application_coordinator.py` wires the application: pywebview, Litestar server, command bus, event bus, database, services, handlers, recording runtime, SLM runtime, and window lifecycle.

## Threads

| Context | Owns |
| --- | --- |
| Main/UI thread | pywebview window |
| API thread | Litestar REST/WebSocket |
| Recording thread | audio capture and ASR |
| SLM thread | refinement, title generation, insights |

Blocking work does not belong on the UI thread or inside async API routes.

## Provider Boundary

Local and external providers implement domain interfaces. Groq quirks, LM Studio quirks, reasoning-output extraction, and retry behavior stay inside provider implementations.

## Persistence

`TranscriptDB` is the persistence facade. Raw transcripts are immutable. Variants preserve edits/refinements. Audio vault records link durable audio to sessions and transcripts.

Read the repository `ARCHITECTURE.md` before changing shared infrastructure.