# Models and Provisioning

Vociferous uses CTranslate2-format local models for the default offline path.

## Default Models

| Role | ID | Model | Approx size |
| --- | --- | --- | --- |
| VAD | `silero_vad` | Silero VAD v5 ONNX | 2 MB |
| ASR | `large-v3-turbo-int8` | Whisper Large v3 Turbo INT8 CT2 | 780 MB |
| SLM | `qwen4b` | Qwen3 4B CT2 INT8 | 3.8 GB |

## Provision Defaults

```bash
make provision
```

Or provision individual models:

```bash
uv run python scripts/provision_models.py install silero_vad
uv run python scripts/provision_models.py install large-v3-turbo-int8
uv run python scripts/provision_models.py install qwen4b
```

## Model Storage

Models are cached under the user cache directory. The exact path follows platform conventions and can be affected by environment overrides.

## Local vs External

Local models are required for offline operation. External providers can reduce local hardware requirements, but they do not eliminate the value of local fallback. Keep at least the default ASR model installed if offline dictation matters.