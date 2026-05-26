# GPU and CUDA

GPU acceleration is optional. CPU mode works, but CTranslate2 inference can be much faster with a usable NVIDIA CUDA 12 runtime.

## Windows

An NVIDIA driver is not enough. CTranslate2 needs CUDA runtime DLLs such as cuBLAS and cuDNN. The Windows installer detects the difference between a driver existing and CTranslate2 actually being able to use CUDA.

If the driver exists but runtime probing fails, the installer can offer pinned Python CUDA runtime wheels from `scripts/requirements-windows-cuda.txt`.

## Linux

Linux GPU support depends on the driver, CUDA runtime libraries, and device access. If inference fails after a kernel or driver update, try:

```bash
sudo bash scripts/fix_gpu.sh
```

That helper loads `nvidia-uvm`, creates the device node if needed, fixes permissions, and verifies CUDA visibility.

## WebKitGTK and NVIDIA

The Linux launcher disables WebKitGTK compositing paths that have caused NVIDIA DRM instability. The GPU is for inference. The UI does not need to win a compositing contest.

## Fallback

If GPU runtime detection fails, Vociferous falls back to CPU where possible and reports the reason. Slow inference is better than pretending CUDA is working while it absolutely is not.