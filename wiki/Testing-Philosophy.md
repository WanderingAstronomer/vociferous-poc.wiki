# Testing Philosophy

Vociferous employs a structured testing strategy across three tiers to ensure reliability without ceremony overhead.

---

## Overview

The test suite targets two principles:

1. **Fast feedback** — the full suite runs in under 5 seconds
2. **Architectural enforcement** — contract tests verify design invariants automatically

Current state: **582 tests** across 28 test files, executing in ~4 seconds.

---

## Test Tiers

### Tier 1: Unit Tests

Fast, isolated tests for individual components. No network, no disk (except temp), no model loading.

**Location:** `tests/unit/`

| Test File | Coverage Area |
|-----------|---------------|
| `test_database.py` | TranscriptDB CRUD, search, tags, pagination |
| `test_database_edge_cases.py` | Boundary conditions, concurrent access |
| `test_command_bus.py` | Intent dispatch, handler registration |
| `test_event_bus.py` | Event publication and subscription |
| `test_handlers.py` | Handler logic (mocked services) |
| `test_recording_session.py` | Recording state machine, audio pipeline |
| `test_audio_pipeline.py` | Audio capture and VAD |
| `test_audio_service.py` | Audio service coordination |
| `test_settings.py` | Settings load, save, defaults |
| `test_settings_resilience.py` | Corrupt/missing settings recovery |
| `test_input_handler.py` | Hotkey capture, key binding |
| `test_prompt_builder.py` | Refinement prompt construction |
| `test_refinement_engine.py` | Engine orchestration (mocked SLM) |
| `test_slm_runtime.py` | SLM lifecycle (mocked CTranslate2) |
| `test_transcription_service.py` | ASR wrapper (mocked Whisper) |
| `test_provisioning.py` | Model download and verification |
| `test_text_analysis.py` | Word count, fillers, Flesch-Kincaid |
| `test_insight_manager.py` | Insight generation and caching |
| `test_title_generator.py` | SLM title generation |
| `test_usage_stats.py` | Analytics computation |
| `test_main_locking.py` | Process lock file behavior |

### Tier 2: Integration Tests

Cross-component tests that verify wiring between layers.

**Location:** `tests/integration/`

| Test File | Coverage Area |
|-----------|---------------|
| `test_api_routes.py` | Litestar route responses, serialization |
| `test_api_error_handling.py` | Error codes, validation failures |
| `test_coordinator_handlers.py` | Full intent → handler → DB flow |
| `test_application_lifecycle.py` | Startup, shutdown, restart sequences |
| `test_ws_integration.py` | WebSocket event delivery |

### Tier 3: Contract Tests

Enforce architectural invariants automatically.

**Location:** `tests/contracts/`

| Test File | What It Enforces |
|-----------|-----------------|
| `test_resources_contract.py` | Resource cleanup, path resolution |

---

## Running Tests

```bash
# Run everything (default)
make test

# Or directly with pytest
uv run pytest

# Fast, stop on first failure
uv run pytest -x -q --tb=short

# Specific file
uv run pytest tests/unit/test_database.py -v

# With timeout protection (configured in pyproject.toml)
uv run pytest --timeout=10
```

### Timeout

All tests have a default timeout of 10 seconds via `pytest-timeout`. This prevents hung tests from blocking CI or interactive runs.

---

## Fixtures

### Core Fixtures (`tests/conftest.py`)

| Fixture | Scope | Purpose |
|---------|-------|---------|
| `tmp_db` | function | Fresh SQLite database in temp directory |
| `db` | function | `TranscriptDB` instance with test database |
| `settings` | function | Isolated settings (temp config dir) |
| `mock_transcription_service` | function | Mocked Whisper (returns canned text) |
| `mock_slm_runtime` | function | Mocked CTranslate2 Generator |
| `command_bus` | function | Fresh `CommandBus` instance |
| `event_bus` | function | Fresh `EventBus` instance |

### Isolation Strategy

Every test gets its own:
- **Temp directory** — no shared state between tests
- **Database** — fresh SQLite file per test function
- **Settings** — isolated config, no cross-contamination

```python
@pytest.fixture
def db(tmp_path):
    """Fresh database per test."""
    db_path = tmp_path / "test.db"
    return TranscriptDB(db_path)
```

---

## Architecture Guardrails

Tests enforce structural rules:

| Guardrail | Mechanism |
|-----------|-----------|
| **raw_text immutability** | Tests verify raw_text is never changed by edits or refinement |
| **Intent pattern compliance** | Integration tests verify all actions go through CommandBus |
| **Service isolation** | Import analysis tests verify services don't import from api |
| **Cleanup protocol** | Resource tests verify all handles are released on shutdown |

---

## Development Tooling

| Tool | Purpose | Config |
|------|---------|--------|
| **pytest** | Test runner | `pyproject.toml` |
| **pytest-timeout** | Prevent hung tests | 10s default |
| **ruff** | Linter + formatter | `pyproject.toml [tool.ruff]` |
| **mypy** | Static type checking | `pyproject.toml [tool.mypy]` |

### Lint + Type Check

```bash
make lint    # ruff check + mypy + frontend svelte-check
make format  # ruff format + frontend prettier
```

---

## See Also

- [Architecture](Architecture) — System design context for tests
- [Data and Persistence](Data-and-Persistence) — Database fixtures and schema
