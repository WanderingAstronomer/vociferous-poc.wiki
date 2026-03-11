# View: Settings

The **SettingsView** is a tabbed configuration hub for all application settings — speech recognition, recording behavior, refinement, appearance, and system maintenance.

<!-- No screenshot currently available for Settings -->

---

## Tab Structure

| Tab | Icon | ID | Content |
|-----|------|----|---------|
| **Speech Recognition** | Cpu | `asr` | ASR model selection and download |
| **Recording** | Mic | `recording` | Hotkey, recording mode, audio cache |
| **Output** | Sliders | `output` | SLM model, refinement settings |
| **Appearance** | Eye | `appearance` | UI scale, user name, display preferences |
| **Maintenance** | RotateCcw | `maintenance` | Engine restart, data management |

---

## Speech Recognition Tab

Managed by the `AsrModelCard` component.

| Setting | Description |
|---------|-------------|
| **ASR Model** | Select from available Whisper models (tiny, base, small, medium, large-v3) |
| **Download** | Download button appears for models not yet on disk; progress shown via WebSocket |
| **GPU Layers** | Number of model layers to offload to GPU (if CUDA available) |

Models are downloaded to `~/.cache/vociferous/models/` and provisioned via the model registry. Changing the model triggers an engine restart.

---

## Recording Tab

| Setting | Control | Default | Description |
|---------|---------|---------|-------------|
| **Activation Key** | `KeyBindCapture` | — | Global hotkey for start/stop recording. Works system-wide. |
| **Recording Mode** | Dropdown | Press to Toggle | `press_to_toggle` (press once to start, again to stop) or `hold_to_record` (hold key to record, release to stop) |
| **Audio Cache (minutes)** | Stepper (±15) | 60 | How long to keep raw audio on disk. Range: 0–480. Set to 0 to disable caching. |

### Hotkey Capture

Click "Set Key" to open the capture modal. Press the desired key combination — it's captured via the platform's input backend (evdev on Linux, pynput on macOS/Windows). The hotkey works even when Vociferous is in the background.

---

## Output Tab

Managed by the `OutputCard` component. Controls the SLM refinement pipeline.

| Setting | Description |
|---------|-------------|
| **Refinement Enabled** | Master toggle for the refinement feature. Hides RefineView from navigation when disabled. |
| **SLM Model** | Select from available language models. Download button for models not on disk. |
| **Auto-Refine** | Automatically refine new transcriptions (no user interaction required) |
| **Default Refinement Level** | 1–5 scale (see [Refinement System](Refinement-System)) |

---

## Appearance Tab

| Setting | Control | Default | Description |
|---------|---------|---------|-------------|
| **UI Scale** | Dropdown | 100% | Scale the entire interface (100–200%, useful for high-DPI) |
| **Your Name** | Text input | (empty) | Optional. Shown in TranscribeView greeting and UserView title |
| **Typing Speed (WPM)** | Number input | 40 | Your manual typing speed. Used to calculate "Time Saved" on the dashboard |
| **Markdown in Editor** | Toggle | Off | Render transcript text as formatted markdown in EditView by default |

---

## Maintenance Tab

Managed by the `MaintenanceCard` component.

| Action | Description |
|--------|-------------|
| **Restart Engine** | Restart ASR and SLM services without restarting the app |
| **Model Management** | View downloaded models, free disk space |
| **Health Info** | GPU status, transcript count, application version |
| **Clear Data** | Nuclear options for data cleanup |
| **Export All** | Bulk export of all transcripts |

---

## Save Behavior

- **Dirty tracking** — Changes are tracked against the original loaded config
- **Save bar** appears at the bottom when changes are pending
- **Revert** — Discard all unsaved changes
- **Save Settings** — Validates and writes all changes to the backend via `updateConfig()`
- Tooltip hint: "Hover over a setting label for more information"

---

## WebSocket Events

| Event | Effect |
|-------|--------|
| `download_progress` | Update model download progress; refresh model list on completion |
| `engine_status` | Show "Engine restarted" or error message |

---

## See Also

- [Getting Started](Getting-Started) — Initial setup and first configuration
- [Refinement System](Refinement-System) — SLM refinement details
- [Architecture](Architecture) — Settings persistence and config system
