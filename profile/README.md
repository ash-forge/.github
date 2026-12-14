# 🔨 Ash Forge

> **Forge your AI. Your way. — Build your own AI models & portable weights from the ground up.**

[![Website](https://img.shields.io/badge/website-ash--forge.com-8b5cf6?style=flat-square)](https://ash-forge.com)
[![Latest Hub](https://img.shields.io/github/v/release/ash-forge/ash-forge?label=Ash%20Forge%20Hub&color=06b6d4&style=flat-square)](https://github.com/ash-forge/ash-forge/releases/latest)
[![Catalog](https://img.shields.io/badge/manifest-catalog.json-10b981?style=flat-square)](https://github.com/ash-forge/ash-forge/blob/main/catalog.json)
[![Guides](https://img.shields.io/badge/playbook-guides.json-38bdf8?style=flat-square)](https://github.com/ash-forge/ash-forge/blob/main/guides.json)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?style=flat-square)](https://discord.gg/DCYC2fFQQ6)

---

## ✨ Built for First-Time Model Builders & Sovereign Creators

Most AI tooling throws beginners into fragile Python environments, undocumented scripts, and walls of cryptic hyperparameters. **Ash Forge** flips that on its head:

- **Zero-NuGet `.NET 10` Native Studios**: No Python virtualenvs, no CUDA DLL headaches, no `.NET` runtime required to install.
- **Guided From Zero to Weights**: Built-in **Start Here** playbooks, exact dataset recipes, Safe First-Run Starter presets, plain-English **Models & Weights 101** glossary, and a local **PC Hardware Readiness Doctor** (`ash-forge doctor`).
- **You Own the Weights Forever**: Every Forge studio exports open, portable **`.safetensors`** and **GGUF v3** (`Q8_0` / `BF16` / `F16` / `Q4_K_M`) weights that run offline anywhere — zero cloud lock-in, zero subscriptions.
- **Clean Separation by Design**: **Ash Forge** crafts your models and weights; bare-metal runtimes like the [**Haven AI Suite**](https://haven.barrersoftware.com) (`haven-server-cs`, `haven-cpp`, `haven-diffusion`), Ollama, or ComfyUI run them locally.

---

## 🚀 Quick Start (One Install for Every Studio)

Download [**Ash Forge v1.2.0**](https://github.com/ash-forge/ash-forge/releases/latest) once to inspect your PC readiness, follow interactive 5-step guides, install/update every Forge studio in **Desktop**, **Web**, or **Both** modes, and 1-click deploy your forged `.gguf` / `.safetensors` weights straight into **Haven AI Suite**.

### Windows (1-Line SHA-256 Verified Installer)
```powershell
irm https://raw.githubusercontent.com/ash-forge/ash-forge/main/scripts/install.ps1 | iex
```
*(Or grab the dark-wizard desktop installer `AshForge-Setup-v1.2.0-win-x64.exe` directly from [GitHub Releases](https://github.com/ash-forge/ash-forge/releases/latest).)*

### Linux x64 (1-Line SHA-256 Verified Installer)
```bash
curl -fsSL https://raw.githubusercontent.com/ash-forge/ash-forge/main/scripts/install.sh | bash
```

### First-Time Builder CLI Flow
```bash
ash-forge doctor                                 # Check CPU SIMD, RAM, GPU/VRAM & free disk
ash-forge guide vocal-forge                      # Read the 5-step Voice Model playbook & data recipe
ash-forge install vocal-forge                    # Download, SHA-256 verify & atomically install
ash-forge launch vocal-forge --mode both         # Run Desktop WPF + Web Studio side by side
ash-forge weights                                # Zero-copy inspect forged .gguf / .safetensors weights
ash-forge deploy my_voice_q8_0.gguf              # SHA-256 verified 1-click deploy into HavenSuite\models
ash-forge serve --host 127.0.0.1 --port 18900    # Launch the headless Ash Forge Web Hub
```

---

## 🔥 Ash Forge Creation Studios

| Studio | What You Can Build | Output Weights | Modes | Latest Release |
|---|---|---|---|---|
| [**Ash Forge**](https://github.com/ash-forge/ash-forge) | Unified Hub, First-Time Builder Playbooks, Hardware Readiness Doctor & SHA-256 Update Manager | Orchestrates all Forge studios | Desktop · Web · CLI | [![v1.1.0](https://img.shields.io/github/v/release/ash-forge/ash-forge?style=flat-square&color=8b5cf6)](https://github.com/ash-forge/ash-forge/releases/latest) |
| [**Vocal Forge**](https://github.com/ash-forge/vocal-forge) | From-Scratch Voice Models (mic capture, `.wav`/`.m4a`/`.mp3`/`.flac` ingest, Musical Vocal Range Profiler, Acoustic DiT + `HavenNeuralVocoder`) | `HavenVoiceBundle` `.safetensors` & GGUF v3 (`Q8_0`/`BF16`) | Desktop · Web · Both | [![v0.3.0](https://img.shields.io/github/v/release/ash-forge/vocal-forge?style=flat-square&color=38bdf8)](https://github.com/ash-forge/vocal-forge/releases/latest) |
| [**Diffusion Forge**](https://github.com/ash-forge/diffusion-forge) | Clean-Room From-Scratch Image Diffusion Models (`KL-VAE` + `Rectified Flow DiT`, `.dflat` FP16 caching, CUDA/Vulkan/AVX2, WD14 ONNX captioning) | `HavenBundle` `.safetensors` & GGUF v3 | Desktop · Web · Both | [![v0.5.0](https://img.shields.io/github/v/release/ash-forge/diffusion-forge?style=flat-square&color=f59e0b)](https://github.com/ash-forge/diffusion-forge/releases/latest) |
| [**LoRA Forge**](https://github.com/ash-forge/lora-forge) | Universal Image & Video LoRA Adapters (`SD 1.5`, `SDXL`, `Pony`, `FLUX.1`, `Wan 2.1/2.2`, `LTX-2`, perceptual dedup & WD14/Vision captioning) | Kohya `.safetensors` LoRA weights (20–150 MB) | Desktop · Web · Both | [![v0.4.4](https://img.shields.io/github/v/release/ash-forge/lora-forge?style=flat-square&color=a78bfa)](https://github.com/ash-forge/lora-forge/releases/latest) |
| [**Mind Forge**](https://github.com/ash-forge/mind-forge) | LLM & Universal Weights Foundry *(formerly ModelStudio IDE)* — 400 GB zero-copy `MemoryMappedFile` tensor inspector, SLERP merging, quantization & Jinja2 chat templates | Custom GGUF / SafeTensors LLM weights | Desktop · CLI | [![v2.1.0](https://img.shields.io/github/v/release/ash-forge/mind-forge?style=flat-square&color=34d399)](https://github.com/ash-forge/mind-forge/releases/latest) |
| **🎵 Musical Forge** *(Roadmap)* | From-Scratch Music, Stems & Instrumental Model Studio (48 kHz stereo/stems ingest, BPM/key profiling, Music Flow DiT & seamless loop audition) | `HavenMusicBundle` `.safetensors` & GGUF v3 (`Q8_0`/`BF16`) | Desktop · Web · Both | [![Roadmap](https://img.shields.io/badge/status-Roadmap-f59e0b?style=flat-square)](https://github.com/ash-forge/ash-forge/blob/main/ROADMAP.md) |
| **🎬 Video Forge** *(Roadmap)* | From-Scratch Video, Motion & Temporal DiT Studio (auto clip cutting, motion scoring, 3D Causal VAE `.vflat` FP16 cache & progressive Temporal Flow DiT) | `HavenVideoBundle` `.safetensors` & GGUF v3 | Desktop · Web · Both | [![Roadmap](https://img.shields.io/badge/status-Roadmap-f59e0b?style=flat-square)](https://github.com/ash-forge/ash-forge/blob/main/ROADMAP.md) |
| [**Forge Train**](https://github.com/ash-forge/forge-train) | Automated model fine-tuning, quantization & publishing infrastructure | GGUF / SafeTensors | CLI / Pipelines | [View Repo](https://github.com/ash-forge/forge-train) |

---

## 📖 Pick Your First Model Project

Not sure where to start? Every track below has an interactive 5-step checklist inside **Ash Forge** and online at **[ash-forge.com/#first-model](https://ash-forge.com/#first-model)**:

| Your Goal | Start With | What Data You Need | Hardware Fit |
|---|---|---|---|
| **🎙️ Build My Own Voice Model** | [**Vocal Forge**](https://github.com/ash-forge/vocal-forge) | 5–20 min of quiet speech or singing (`.wav`/`.m4a`/`.mp3`/`.flac`) | Runs locally on CPU SIMD or GPU (+ 1-click Cloud TPU kernel) |
| **🧪 Teach AI My Art Style or Character** | [**LoRA Forge**](https://github.com/ash-forge/lora-forge) | 15–40 crisp, varied images (or 10–25 short video clips) | Local prep on CPU; trains on 8 GB+ CUDA GPU or Cloud TPU |
| **🔥 Build an Image Model From Zero** | [**Diffusion Forge**](https://github.com/ash-forge/diffusion-forge) | 200+ clean captioned images in one focused visual domain | Local CUDA / Vulkan / AVX2 progressive 256px → 512px |
| **🧠 Craft, Merge & Quantize My LLM** | [**Mind Forge**](https://github.com/ash-forge/mind-forge) | Any `.gguf` / `.safetensors` checkpoint (start with 1B–8B) | Runs locally on CPU RAM via zero-copy `MemoryMappedFile` |

---

## 🔒 Security & Radical Transparency

Every metadata manifest that drives Ash Forge lives **exclusively in public Git history** — never behind hidden mutable web-server files:

- **[`catalog.json`](https://github.com/ash-forge/ash-forge/blob/main/catalog.json)** — Live studio definitions, versions, and orchestrator updates (verified via GitHub commit / blob SHA with strict ID & filename sanitization).
- **[`guides.json`](https://github.com/ash-forge/ash-forge/blob/main/guides.json)** — First-time builder playbooks, dataset recipes, and Models & Weights 101 glossary.
- **[`ROADMAP.md`](https://github.com/ash-forge/ash-forge/blob/main/ROADMAP.md)** — Public roadmap covering **Musical Forge**, **Video Forge**, in-studio Preflight Advisors, and Haven Studio handoff.
- **Hardened Installer**: Mandatory `SHA256SUMS.txt` digest verification before extraction, Zip-Slip & Tar-Slip path traversal protection, and atomic staging swap with automatic `.old` rollback.

---

## 🏛️ Where Your Weights Run

Models crafted in Ash Forge export to standard open weights so you can deploy them anywhere:

- [**Haven AI Suite**](https://haven.barrersoftware.com) — Full-stack sovereign local AI runtime ([`haven-server-cs`](https://github.com/ssfdre38/haven-server-cs), ISO C++20 [`haven-cpp`](https://github.com/ssfdre38/haven-cpp), clean-room [`haven-diffusion`](https://github.com/ssfdre38/haven-diffusion), and [Haven AI Studio for Android](https://github.com/ssfdre38/haven-ai-studio-android)).
- **Open Ecosystem** — Direct compatibility with **Ollama**, **llama.cpp**, **ComfyUI**, **Hugging Face**, and **64-bit HMB** ([`barrersoftware/hmb`](https://github.com/barrersoftware/hmb)).

---

## 📄 Licensing & Community

- **Licensing**: Forge studios are dual-licensed under **AGPL-3.0-only** or a **Barrer Software Commercial / OEM License**; `Mind Forge` is **MIT**.
- **Website & Interactive Builder Guide**: [https://ash-forge.com](https://ash-forge.com)
- **Haven Runtime Portal**: [https://haven.barrersoftware.com](https://haven.barrersoftware.com)
- **Grey Liquid Labs**: [https://grey-liquid.com](https://grey-liquid.com)
- **Discord Community**: [https://discord.gg/DCYC2fFQQ6](https://discord.gg/DCYC2fFQQ6)
- **Open Weights Hub**: [Ollama (`ssfdre38`)](https://ollama.com/ssfdre38) · [G4 Turbo](https://g4turbo.com) · [Support on Ko-fi](https://ko-fi.com/ssfdre38)

---

<div align="center">

**Forge your AI. Your way. 🔨**

*Part of the [Barrer Software Ecosystem](https://barrersoftware.com) — Built for total user sovereignty.*

</div>
