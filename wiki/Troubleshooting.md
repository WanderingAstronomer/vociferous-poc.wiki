# Troubleshooting

## Python Version

Use Python 3.12 or 3.13. Python 3.14 is not supported yet.

## Windows Python Stub

If `python` opens the Microsoft Store or reports nonsense, disable Windows App Execution Aliases or install Python from python.org/winget. The installer tries to avoid the stub, but the stub is still a stupid trap.

## CUDA Detected but Slow

Driver detection does not equal usable CUDA. Install CUDA 12 runtime libraries or the pinned Python CUDA wheels. Re-run the installer or check diagnostics.

## LM Studio Unreachable

Start the LM Studio server, load a model, verify the port, and make sure Vociferous uses the same base URL. Default: `http://localhost:1234/v1`.

## Groq Fails

Check `GROQ_API_KEY`, selected model, endpoint type, and network connectivity. ASR models and chat/refinement models are not interchangeable just because both live under the same provider brand.

## No Global Hotkey on Linux

Hotkeys may require input group membership or compositor-specific permissions. Log out and back in after group changes.

## Stored Secrets Fail on Linux

Unlock or configure a Secret Service backend such as GNOME Keyring or KWallet. Environment variables remain a fallback.

## Recoverable Recording Appears

Review it before discarding. It exists because a prior recording session left durable audio behind without a completed transcript.