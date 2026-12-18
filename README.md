<div align="center">

<img src="https://github.com/user-attachments/assets/68c41b0f-2298-420b-b847-31165faaa502" alt="QazSmartVision.ai" width="480">

# Face SDK — Windows & Linux

**Face detection, passive liveness and face recognition for Windows and Linux.**<br>
Run deepfake detection, face quality checks and attribute analysis locally on a CPU or NVIDIA GPU.

![Windows x64](https://img.shields.io/badge/Windows-x64-0078D4)
![Linux x86-64](https://img.shields.io/badge/Linux-x86--64-24292F?logo=linux&logoColor=white)
![SDK 1.0.0](https://img.shields.io/badge/SDK-1.0.0-blue)
![API 1](https://img.shields.io/badge/API-1-success)

[Downloads and guides](#downloads-and-guides) · [Getting started](#getting-started) · [Windows](#windows) · [Linux](#linux)

</div>

Each package includes a C API for C/C++, a Python wrapper, an HTTP service and browser demos. The SDK detects facial landmarks, extracts and compares recognition templates, and estimates age, gender and appearance attributes.

## Downloads and guides

Choose **CPU** for inference without a dedicated GPU. Choose **GPU** for a supported NVIDIA GPU with a compatible driver. Check the platform guide for runtime requirements before downloading.

| Platform | Inference | Setup and API guide | Download |
|---|---|---|---|
| Windows | CPU | [Windows CPU guide](README.Face%20SDK-Windows%28CPU%29.md) | [FaceSDK-Windows-CPU-1.0.0.zip](https://pub-184dbbb947d04a9b96276b235bfe193c.r2.dev/FaceSDK-Windows-CPU-1.0.0.zip) |
| Windows | GPU | [Windows GPU guide](README.Face%20SDK-Windows%28GPU%29.md) | [FaceSDK-Windows-GPU-1.0.0.zip](https://pub-184dbbb947d04a9b96276b235bfe193c.r2.dev/FaceSDK-Windows-GPU-1.0.0.zip) |
| Linux | CPU | [Linux CPU guide](README.Face%20SDK-Linux%28CPU%29.md) | [FaceSDK-Linux-CPU-1.0.0.zip](https://pub-184dbbb947d04a9b96276b235bfe193c.r2.dev/FaceSDK-Linux-CPU-1.0.0.zip) |
| Linux | GPU | [Linux GPU guide](README.Face%20SDK-Linux%28GPU%29.md) | [FaceSDK-Linux-GPU-1.0.0.zip](https://pub-184dbbb947d04a9b96276b235bfe193c.r2.dev/FaceSDK-Linux-GPU-1.0.0.zip) |

**Switching between CPU and GPU?** The two editions use different recognition models. Re-enroll faces from the original images before comparing templates in the new edition.

## Getting started

1. Extract the complete ZIP into a new folder. Keep the binaries, models and examples from the same release together.
2. Open a terminal in the extracted folder and run the runtime installer for your platform.
3. Follow **License activation** in the matching guide, then run the self-test below.

### Windows

Run in 64-bit PowerShell.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\install_runtime.ps1
```

After activation, run the self-test.

```powershell
.\bin\qsv_demo.exe --self-test
```

### Linux

```bash
bash install_runtime.sh
```

After activation, run the self-test.

```bash
./bin/qsv_demo --self-test
```
