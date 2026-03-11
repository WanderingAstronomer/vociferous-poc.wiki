# Refinement System

The **Refinement System** is an offline post-processing subsystem that transforms raw Whisper transcription into polished, formatted text using Small Language Models (SLMs) running locally.

<img src="https://raw.githubusercontent.com/wiki/WanderingAstronomer/Vociferous/wiki/images/refinement_view.png" alt="Refinement View" width="800" />

---

## Architecture

### Core Components

| Component | File | Purpose |
|-----------|------|---------|
| `SLMRuntime` | `src/services/slm_runtime.py` | CTranslate2 Generator lifecycle, model loading, text generation |
| `RefinementEngine` | `src/refinement/engine.py` | Orchestrates prompt building + SLM inference |
| `PromptBuilder` | `src/refinement/prompt_builder.py` | Constructs ChatML prompts with level-specific examples |
| `RefinementHandlers` | `src/core/handlers/refinement_handlers.py` | Intent handlers for single and bulk refinement |

### Inference Stack

- **Engine**: [CTranslate2](https://github.com/OpenNMT/CTranslate2) (C++ inference engine)
- **Model Family**: Qwen-based SLMs quantized to Int8
- **Tokenizer**: HuggingFace `tokenizers` library
- **Thread**: Dedicated background thread with a lock to prevent concurrent inference

### Performance

- **Dynamic token limits**: Output tokens calculated from input length (`input * 0.5 + 150`), capped at 16k
- **Compute types**: `int8_float16` on CUDA (leverages Tensor Cores), `int8` on CPU
- **GPU layers**: Configurable via `n_gpu_layers` setting (-1 = full GPU, 0 = CPU only)

---

## Refinement Levels

Five levels of intervention, each with distinct prompting strategies and few-shot examples:

### Level 1: Literal (Format Only)

- **Goal**: Fix capitalization and basic typos only
- **Touch**: Minimal — preserves stutters, filler words, and original phrasing
- **Use case**: Verbatim logging, legal transcription

### Level 2: Structural (Default)

- **Goal**: Readable but faithful
- **Touch**: Removes dysfluencies (um, uh, false starts). Fixes punctuation
- **Invariant**: Does NOT change the words used, only the flow

### Level 3: Neutral

- **Goal**: Standard written English
- **Touch**: Smooths run-on sentences. Corrects grammar
- **Use case**: Email drafts, casual notes

### Level 4: Intent

- **Goal**: Professional polish
- **Touch**: High — rephrases for clarity, prioritizes user's intent over exact syntax
- **Use case**: Documentation, formal communication

### Level 5: Overkill (Academic/Formal)

- **Goal**: Maximum density and sophistication
- **Touch**: Extreme — vocabulary expansion, complex sentence structures, formal tone
- **Use case**: Papers, technical writing

---

## Prompt Construction

Prompts use **ChatML** format with a strict template:

1. **System prompt**: Identity, global rules, and level-specific behavior instructions
2. **Few-shot examples**: 1–2 Input → Output pairs demonstrating the selected level
3. **User input**: Wrapped in `<<<BEGIN TRANSCRIPT>>>` delimiters to prevent injection

### Custom Instructions

Users can provide free-form instructions that are appended to the system prompt. Examples:
- "Make it bullet points"
- "This is a technical document about Python"
- "Keep it under 100 words"

### Saved Prompt Templates

Refinement prompts can be saved as regular transcripts tagged with the system `Prompt` tag. These appear in the RefineView dropdown for reuse.

---

## Chain-of-Thought Parsing

The system supports **reasoning models** that produce internal monologue:

- Detects and strips `<think>...</think>` blocks from output
- Reasoning traces are discarded — only the final refined text is kept
- Prevents model "thinking out loud" from polluting the user's transcript

---

## Single vs. Bulk Refinement

### Single Refinement

1. User navigates to RefineView with a transcript loaded
2. Selects refinement level and optional custom instructions
3. Clicks Refine → `RefineTranscriptIntent` dispatched
4. Handler calls `RefinementEngine` → SLM inference runs on background thread
5. Result displayed with diff view (original vs. refined)
6. User clicks Accept → `CommitRefinementIntent` saves to `normalized_text`

### Bulk Refinement

1. User selects multiple transcripts in TranscriptsView
2. Clicks Bulk Refine → `BulkRefineTranscriptsIntent` dispatched
3. Handler processes transcripts sequentially (one at a time)
4. Progress events broadcast via WebSocket (`bulk_refinement_progress`)
5. Each result is auto-committed on success
6. Cancellable between transcript boundaries via `CancelBulkRefinementIntent`

---

## Model Provisioning

Models are downloaded from HuggingFace Hub to `~/.cache/vociferous/models/`.

### Available Model Types

| Type | Default | Format |
|------|---------|--------|
| **ASR** (Whisper) | `large-v3-turbo-int8` | CTranslate2 directory |
| **SLM** (Qwen3) | `qwen14b` | CTranslate2 directory |
| **VAD** (Silero) | `silero_vad.onnx` | Single ONNX file |

### Download Methods

1. **CLI**: `make provision` (runs `scripts/provision_models.py`)
2. **Settings UI**: Model cards with download buttons in Speech Recognition tab
3. **Progress**: Streamed via WebSocket `download_progress` events

### Model Lifecycle

1. **Download**: HuggingFace `snapshot_download()` with integrity verification
2. **Loading**: CTranslate2 model loaded into GPU/CPU memory at startup
3. **Hot reload**: `RestartEngineIntent` unloads and reloads with new settings
4. **Sharing**: ASR and SLM use the same CTranslate2 runtime but separate model instances

---

## Processing Performance Tracking

Both transcription and refinement wall-clock times are measured and persisted:

| Metric | Column | Source |
|--------|--------|--------|
| ASR inference time | `transcription_time_ms` | `time.perf_counter()` around Whisper call |
| SLM refinement time | `refinement_time_ms` | `time.monotonic()` around Generator call |

These feed into the [UserView](View-User) analytics: transcription speed multiplier (Nx realtime), refinement throughput (WPM), and estimated editing time saved.

---

## See Also

- [Architecture](Architecture) — How refinement fits into the intent pattern
- [View: Refine](View-Refine) — The refinement UI
- [Data and Persistence](Data-and-Persistence) — How refined text is stored
