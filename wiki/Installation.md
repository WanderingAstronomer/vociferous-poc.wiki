# Installation

## Requirements

- Python 3.12 or 3.13.
- Node.js 18+ and npm.
- Git.
- Optional NVIDIA GPU acceleration with CUDA 12 runtime.

Python 3.14 is not supported yet. If a machine has only 3.14, install 3.12 or 3.13 alongside it.

## Linux

```bash
git clone https://github.com/WanderingAstronomer/Vociferous.git
cd Vociferous
bash scripts/install.sh
./vociferous.sh
```

The installer selects Python 3.12/3.13, creates `.venv`, installs dependencies, builds the frontend, checks Linux secret-store tooling, and offers model provisioning.

## macOS

```bash
git clone https://github.com/WanderingAstronomer/Vociferous.git
cd Vociferous
bash scripts/install_mac.sh
./vociferous.sh
```

If an existing `.venv` was created with an unsupported Python, the installer recreates it.

## Windows

Install prerequisites:

```powershell
winget install --id Python.Python.3.12 --accept-package-agreements
winget install --id OpenJS.NodeJS.LTS --accept-package-agreements
```

Install Vociferous:

```powershell
git clone https://github.com/WanderingAstronomer/Vociferous.git
cd Vociferous
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
.\scripts\install_windows.ps1
.\vociferous.bat
```

The Windows installer avoids the Microsoft Store Python stub, probes CUDA usability, checks WebView2, builds the frontend, provisions models, and can create shortcuts.

## Docker

Docker is Linux-only because the app needs host display, audio, and input devices.

```bash
docker compose build
docker compose run --rm --entrypoint python3 vociferous scripts/provision_models.py install silero_vad
docker compose run --rm --entrypoint python3 vociferous scripts/provision_models.py install large-v3-turbo-int8
docker compose run --rm --entrypoint python3 vociferous scripts/provision_models.py install qwen4b
docker compose up
```

GPU mode:

```bash
docker compose --profile gpu up vociferous-gpu
```