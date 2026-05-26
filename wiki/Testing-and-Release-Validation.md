# Testing and Release Validation

## Automated Checks

Run these before release:

```powershell
.\.venv\Scripts\python.exe -m ruff check src tests scripts
Push-Location frontend; npm run check; Pop-Location
Push-Location frontend; npm run build; Pop-Location
uv lock --check
git diff --check
.\.venv\Scripts\python.exe -m pytest
```

On Unix-capable hosts, also syntax-check shell scripts:

```bash
bash -n vociferous.sh scripts/*.sh
```

## Manual Smoke Tests

- App launches.
- Recording starts and stops.
- Transcript persists.
- Continue recording appends to a transcript.
- Refinement works with the selected provider.
- Markdown edit/save works.
- Tags can be assigned and filtered.
- Export works.
- Settings save and restart-required state behave correctly.
- Recoverable recordings are surfaced if present.

## Provider Smoke Tests

If services/keys are available:

- LM Studio refinement with a local loaded model.
- Groq transcription.
- Groq refinement.

## Known Non-Blocking Warnings

- Vite may report a large chunk warning.
- Litestar currently emits deprecation warnings for static files behavior.
- Git may warn about CRLF normalization on Windows.

Warnings are allowed only when named and understood. Unknown warnings are failures until proven otherwise.