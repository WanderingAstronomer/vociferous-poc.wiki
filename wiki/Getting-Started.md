# Getting Started

This guide walks you through installing Vociferous and making your first transcription.

---

## Prerequisites

### System Requirements

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| **OS** | Linux, macOS, or Windows | Linux (Wayland or X11) |
| **Python** | 3.12 | 3.12 or 3.13 |
| **RAM** | 4 GB | 8+ GB |
| **GPU** | None (CPU mode) | NVIDIA with CUDA |
| **VRAM** | N/A | 4+ GB (for ASR + SLM) |
| **Disk** | 2 GB (base) | 10+ GB (with models) |

### Linux System Packages

The install script checks for these automatically, but if you prefer to install them upfront:

```bash
sudo apt-get install build-essential python3.12-dev libportaudio2 xclip
```

### Wayland Users (Linux)

For global hotkeys on Wayland, add your user to the `input` group:

```bash
sudo usermod -a -G input $USER
# Log out and back in for changes to take effect
```

---

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/WanderingAstronomer/Vociferous.git
cd Vociferous
```

### 2. Run the Install Script

```bash
make install
```

This runs `scripts/install.sh`, which:
1. Verifies Python 3.12 or 3.13
2. Checks for required system packages
3. Installs [uv](https://docs.astral.sh/uv/) if missing
4. Creates a `.venv` and installs all Python dependencies via `uv sync`
5. Verifies critical imports (ctranslate2, faster-whisper, webview, sounddevice, litestar)

### 3. Build the Frontend

```bash
make build
```

Installs Node.js dependencies and runs a Vite production build into `frontend/dist/`.

### 4. Download Models

```bash
make provision
```

Downloads the default ASR model (faster-whisper CTranslate2) and SLM model (Qwen3 CTranslate2) to `~/.cache/vociferous/models/`. This is a one-time download of several gigabytes.

Alternatively, you can download models on-demand through the Settings view after first launch.

### 5. Launch

```bash
./vociferous.sh
```

> [!WARNING]
> Always use `./vociferous.sh` (Linux/macOS) or `vociferous.bat` (Windows) to launch. These scripts configure GPU library paths before starting Python.

---

## First Run

### What Happens on First Launch

1. **Settings file created** at `~/.config/vociferous/settings.json`
2. **Database initialized** at `~/.local/share/vociferous/vociferous.db`
3. **Log file started** at `~/.local/state/vociferous/log/vociferous.log`

If no ASR model is downloaded, the app navigates directly to the **Settings** view so you can download one.

### Default Settings

| Setting | Default |
|---------|---------|
| ASR Model | `large-v3-turbo-int8` |
| Device | Auto-detect (GPU if available) |
| Language | English (`en`) |
| Recording Mode | Press-to-toggle |
| Activation Key | Right Alt |
| Refinement | Enabled |
| SLM Model | `qwen14b` |
| Auto-copy | On |
| UI Scale | 100% |

---

## Quick Start

### Making Your First Recording

1. **Press the hotkey** (default: Right Alt) or click the mic button
2. **Speak** — the recording pulse animates in response to your voice
3. **Press the hotkey again** (or click stop) to finish
4. **Wait** for transcription (~1-3 seconds on GPU, longer on CPU)
5. **View** your transcript in the workspace panel

### After Transcription

- Text is **auto-copied** to clipboard (if enabled in Settings)
- Transcript is **saved** to the database automatically
- From the transcript, you can **Edit**, **Refine**, **Tag**, or **Continue Recording**

### Audio File Import

You can also transcribe existing audio files:
1. Click the **import button** in the Transcribe view
2. Select a file (WAV, MP3, FLAC, OGG, M4A, OPUS, AAC, WEBM, WMA)
3. The file is transcribed using the same ASR pipeline

---

## Desktop Shortcut (Optional)

### Linux

```bash
make install-desktop
```

### macOS

```bash
make install-shortcut-mac
```

### Windows

```powershell
make install-shortcut-windows
```

---

## Data Locations

All application data follows platform conventions:

| Data | Linux | macOS | Windows |
|------|-------|-------|---------|
| **Settings** | `~/.config/vociferous/` | `~/Library/Application Support/vociferous/` | `%APPDATA%\vociferous\` |
| **Database** | `~/.local/share/vociferous/` | `~/Library/Application Support/vociferous/` | `%LOCALAPPDATA%\vociferous\` |
| **Models & Cache** | `~/.cache/vociferous/` | `~/Library/Caches/vociferous/` | `%LOCALAPPDATA%\vociferous\Cache\` |
| **Logs** | `~/.local/state/vociferous/log/` | `~/Library/Logs/vociferous/` | `%LOCALAPPDATA%\vociferous\Logs\` |

All paths can be overridden with environment variables: `VOCIFEROUS_CONFIG_DIR`, `VOCIFEROUS_DATA_DIR`, `VOCIFEROUS_CACHE_DIR`, `VOCIFEROUS_LOG_DIR`.

---

## Troubleshooting

### No Audio Input

- Check microphone permissions in your OS settings
- Verify `libportaudio2` is installed (Linux)
- Try a different audio input device in your system sound settings

### Hotkey Not Working

- **Wayland**: Ensure you're in the `input` group (see Prerequisites)
- Check for conflicts with system keyboard shortcuts
- Change the activation key in Settings → Recording

### GPU Not Detected

- Verify NVIDIA drivers: `nvidia-smi`
- Always launch via `./vociferous.sh` (configures CUDA paths)
- Check Settings → Speech Recognition → Device dropdown

### Model Download Fails

- Check internet connection
- Verify disk space: `df -h ~/.cache/vociferous/`
- Check logs: `~/.local/state/vociferous/log/vociferous.log`
- Try manual provisioning: `make provision`

### Application Won't Start

- Check for stale lock file: `rm -f /tmp/vociferous.lock`
- Verify the frontend is built: `ls frontend/dist/index.html`
- Check logs for stack traces

---

## See Also

- [Architecture](Architecture) — How the system is designed
- [View: Settings](View-Settings) — All configuration options
- [View: Transcribe](View-Transcribe) — Recording interface details
