# 🎷 Stable Audio 3 Small Music — Lo-Fi Jazz (MLX)

[![Fused Model](https://img.shields.io/badge/🤗%20Fused%20Model-lofi--jazz--fused-orange.svg?style=for-the-badge&logo=huggingface)](https://huggingface.co/itslenoid/stable-audio-3-small-music-lofi-jazz-fused)
[![LoRA Adapter](https://img.shields.io/badge/🤗%20LoRA%20Adapter-lofi--jazz--lora-ffcc00.svg?style=for-the-badge&logo=huggingface)](https://huggingface.co/itslenoid/stable-audio-3-small-music-lofi-jazz-lora)
[![Dataset](https://img.shields.io/badge/🤗%20Dataset-jazz--lofi-yellow.svg?style=for-the-badge&logo=huggingface)](https://huggingface.co/datasets/itslenoid/jazz-lofi)
[![Framework: MLX](https://img.shields.io/badge/Apple%20Silicon-MLX%20Native-000000.svg?style=for-the-badge&logo=apple)](https://github.com/ml-explore/mlx)
[![Pipeline: bard](https://img.shields.io/badge/Trained%20With-bard-blue.svg?style=for-the-badge&logo=github)](https://github.com/project-kingmaker/bard)
[![License: MIT / Stability AI Community](https://img.shields.io/badge/License-MIT%20%2F%20Stability%20AI-blue.svg?style=for-the-badge)](https://huggingface.co/itslenoid/stable-audio-3-small-music-lofi-jazz-lora)

> **A locally fine-tuned, Apple Silicon–optimized Stable Audio 3.0 Small (`sm-music`) model family engineered for warm, vinyl-textured lo-fi jazz generation (65–85 BPM) — trained end-to-end with [`bard`](https://github.com/project-kingmaker/bard) on a 16 GB M1 Pro with zero cloud GPUs.**

---

## 🎯 Executive Summary

General-purpose text-to-music diffusion models often struggle to maintain cohesive lo-fi jazz aesthetics—such as swung Rhodes voicings, brushed drums, vinyl crackle, and tape warmth—without brittle, overly verbose prompt engineering.

**`stable-audio-3-small-music-lofi-jazz`** is an end-to-end demonstration of **local audio dataset curation, multimodal captioning, and DoRA fine-tuning on Apple Silicon**:
- **Synthetic-to-Real Dataset Curation**: 120 source tracks across 5 lo-fi jazz subgenres generated with [**`synthetic-conductor`**](https://github.com/project-kingmaker/synthetic-conductor), silence-trimmed and segmented into **507** 16 kHz mono WAV clips, and enriched with ID3 metadata.
- **Automated Multimodal Captioning**: Context-aware `.wav.txt` sidecars generated locally with **`Qwen2-Audio-7B-Instruct-4bit`** (~6.5 GB RAM) using key, BPM, swing %, and genre tags.
- **Local DoRA Training with `bard`**: Fine-tuned natively on Apple Silicon using [**`bard`**](https://github.com/project-kingmaker/bard) (`dora-rows`, rank 8) for 1,000 steps in **1,919 s (~32 min)** at **~4.3 GB peak RAM**.
- **Fast Edge Inference**: Generates 45 s stereo clips in **~9 s** wall time using **~2.3 GB** peak unified memory.
- **Dual-Format Packaging**: Published on Hugging Face as both a **9.6 MB DoRA adapter** (MIT) and a **~1.56 GB standalone fused checkpoint** (Stability AI Community License).

---

## 📦 Model Family & Artifact Matrix

All model and dataset artifacts are open and hosted on the Hugging Face Hub:

| Artifact | Repository | Runtime / Format | Size / License | Recommended Use Case |
|---|---|---|---|---|
| **⚡ Standalone Fused** | [`itslenoid/stable-audio-3-small-music-lofi-jazz-fused`](https://huggingface.co/itslenoid/stable-audio-3-small-music-lofi-jazz-fused) | Apple Silicon (`mlx` / `sa3`) | **~1.56 GB** (`.npz`) / Stability AI Community | **Drop-in replacement for `sm-music`.** Direct inference without loading a separate adapter. |
| **📦 DoRA LoRA Adapter** | [`itslenoid/stable-audio-3-small-music-lofi-jazz-lora`](https://huggingface.co/itslenoid/stable-audio-3-small-music-lofi-jazz-lora) | Apple Silicon (`mlx` / `sa3 --lora`) | **9.6 MB** (`.safetensors`) / MIT | **Minimal download.** Lightweight `dora-rows` (rank 8) adapter loaded on top of `sm-music`. |
| **🎵 Training Dataset** | [`itslenoid/jazz-lofi`](https://huggingface.co/datasets/itslenoid/jazz-lofi) | 507 WAV segments + captions | 120 tracks, 5 subgenres | **Reproducibility.** Curated 23–30 s lo-fi jazz segments with multimodal sidecar captions. |

---

## 🎧 Audio Showcase: Base vs. Lo-Fi Jazz Fine-Tuned

All A/B pairs below use identical prompts, sampling settings (`16` steps, `cfg 3.0`), and durations to compare the fine-tuned adapter against the unadapted `sm-music` base model:

| Style / Track | Prompt | Fine-Tuned (LoRA) | Base (`sm-music`) | Duration |
|---|---|---|---|---|
| **Warm piano, soft drums** | `lofi jazz, warm piano, soft drums, chill mood, 70 bpm` | [01_warm_piano.wav](https://huggingface.co/itslenoid/stable-audio-3-small-music-lofi-jazz-lora/blob/main/output/01_warm_piano.wav) | [base_01_warm_piano.wav](https://huggingface.co/itslenoid/stable-audio-3-small-music-lofi-jazz-lora/blob/main/output/base_01_warm_piano.wav) | 45 s |
| **Midnight study beats** | `midnight lo-fi study beats, jazzy piano chords, vinyl crackle, 80 bpm, calm nocturnal vibe` | [02_midnight_study.wav](https://huggingface.co/itslenoid/stable-audio-3-small-music-lofi-jazz-lora/blob/main/output/02_midnight_study.wav) | [base_02_midnight_study.wav](https://huggingface.co/itslenoid/stable-audio-3-small-music-lofi-jazz-lora/blob/main/output/base_02_midnight_study.wav) | 50 s |
| **Noir minor, moody sax** | `noir minor lo-fi, moody saxophone, dark jazz, slow drums, rain sounds, 65 bpm, cinematic` | [03_noir_minor.wav](https://huggingface.co/itslenoid/stable-audio-3-small-music-lofi-jazz-lora/blob/main/output/03_noir_minor.wav) | [base_03_noir_minor.wav](https://huggingface.co/itslenoid/stable-audio-3-small-music-lofi-jazz-lora/blob/main/output/base_03_noir_minor.wav) | 45 s |
| **Neo-soul jazz hop** | `neo-soul jazz hop, groovy bassline, soulful female vocals hum, warm keys, 85 bpm, uplifting` | [04_neosoul_jazzhop.wav](https://huggingface.co/itslenoid/stable-audio-3-small-music-lofi-jazz-lora/blob/main/output/04_neosoul_jazzhop.wav) | [base_04_neosoul_jazzhop.wav](https://huggingface.co/itslenoid/stable-audio-3-small-music-lofi-jazz-lora/blob/main/output/base_04_neosoul_jazzhop.wav) | 50 s |
| **Reharmonized tape loops** | `reharmonized tape loops, lo-fi jazz, detuned Rhodes, dusty drums, vintage warmth, 68 bpm, dreamy` | [05_reharmonized_tape.wav](https://huggingface.co/itslenoid/stable-audio-3-small-music-lofi-jazz-lora/blob/main/output/05_reharmonized_tape.wav) | [base_05_reharmonized_tape.wav](https://huggingface.co/itslenoid/stable-audio-3-small-music-lofi-jazz-lora/blob/main/output/base_05_reharmonized_tape.wav) | 50 s |
| **Rainy day coffee shop** | `lo-fi jazz, rainy day coffee shop, soft keys, mellow guitar, gentle brushed drums, 72 bpm, cozy` | [06_rainy_day.wav](https://huggingface.co/itslenoid/stable-audio-3-small-music-lofi-jazz-lora/blob/main/output/06_rainy_day.wav) | [base_06_rainy_day.wav](https://huggingface.co/itslenoid/stable-audio-3-small-music-lofi-jazz-lora/blob/main/output/base_06_rainy_day.wav) | 50 s |

### Prompting Tips

- **Tempo:** Works best between `65 bpm` and `85 bpm`.
- **Instruments:** Pair `warm piano`, `detuned Rhodes`, `mellow guitar`, or `moody saxophone` with `soft drums`, `dusty drums`, or `gentle brushed drums`.
- **Texture & Mood:** Include atmospheric cues like `vinyl crackle`, `tape warmth`, `rain sounds`, `nocturnal`, or `cozy`.

---

## ⚡ Quick Start (Apple Silicon MLX)

Both artifacts run locally via [Stable Audio 3 MLX (`sa3`)](https://github.com/Stability-AI/stable-audio-3):

### Option 1: DoRA LoRA Adapter (`9.6 MB`)

```bash
cd stable-audio-3/optimized/mlx/

# Download the DoRA adapter
hf download itslenoid/stable-audio-3-small-music-lofi-jazz-lora

# Generate 45s stereo audio (~9s wall time, ~2.3 GB peak RAM)
./sa3 \
    --prompt "lofi jazz, warm piano, soft drums, chill mood, 70 bpm" \
    --dit sm-music --decoder same-s --seconds 45 --steps 16 --cfg 3.0 \
    --lora stable-audio-3-small-music-lofi-jazz-lora/lofi-jazz-lora-step=1000-epoch=1.safetensors \
    --out output/01_warm_piano.wav
```

### Option 2: Standalone Fused Checkpoint (`~1.56 GB`)

```bash
cd stable-audio-3/optimized/mlx/

# Download the fused checkpoint
hf download itslenoid/stable-audio-3-small-music-lofi-jazz-fused

# Use directly as a drop-in replacement for sm-music
./sa3 \
    --prompt "midnight lo-fi study beats, jazzy piano chords, vinyl crackle, 80 bpm, calm nocturnal vibe" \
    --dit stable-audio-3-small-music-lofi-jazz-fused --decoder same-s \
    --seconds 45 --steps 16 --cfg 3.0 \
    --out output/02_midnight_study.wav
```

---

## 🔬 Training Architecture & Pipeline (`bard`)

The entire dataset preparation, multimodal captioning, latent pre-encoding, and DoRA fine-tuning pipeline was orchestrated by [**`bard`**](https://github.com/project-kingmaker/bard) on a 16 GB Apple M1 Pro.

```
┌──────────────────────────────────────────────┐
│           synthetic-conductor                │
│   120 Source MP3 Tracks (5 Lo-Fi Subgenres)  │
└──────────────────────┬───────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────┐
│       bard: soundtrack_to_training.py        │
│  - ffmpeg silencedetect (-30 dB, 0.5 s)      │
│  - ID3 Extraction (Key, BPM, Swing %, Genre) │
│  - 507 × 16 kHz Mono WAVs (≤ 30 s) + .meta   │
└──────────────────────┬───────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────┐
│        bard: generate_sidecars.py            │
│  - Qwen2-Audio-7B-Instruct-4bit (MLX)        │
│  - Metadata-Enriched Multimodal Captions     │
└──────────────────────┬───────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────┐
│    bard: pre_encode_mlx.py & lora_train_mlx  │
│  - same-s Codec Latents (507 .npy + .json)   │
│  - DoRA (dora-rows, r=8, α=8), 1,000 Steps   │
│  - Grad Checkpointing + MLX Compilation      │
└──────────────────────┬───────────────────────┘
                       │
              ┌────────┴────────┐
              ▼                 ▼
┌───────────────────┐ ┌───────────────────────┐
│  DoRA Adapter     │ │  Standalone Fused     │
│  (9.6 MB, MIT)    │ │  (~1.56 GB, SA3 Comm) │
└───────────────────┘ └───────────────────────┘
```

### Dataset Breakdown (`itslenoid/jazz-lofi`)

507 segments (23–30 s each) curated from 120 source tracks across 5 lo-fi jazz subgenres:

| Subgenre | Source Tracks |
|---|---|
| Rainy Rhodes Chill | 14 |
| Midnight Study Beats | 24 |
| Noir Minor Lo-Fi | 30 |
| Neo-Soul & Jazz Hop | 24 |
| Reharmonized Tape Loops | 24 |

### Technical Hyperparameters & Metrics

| Hyperparameter / Metric | Specification |
|---|---|
| **Base Model** | [`stabilityai/stable-audio-3-small-music`](https://huggingface.co/stabilityai/stable-audio-3-small-music) (`sm-music`) |
| **Audio Decoder** | `same-s` codec |
| **Adapter Method** | DoRA rows (`dora-rows`) |
| **Rank ($r$) / Alpha ($\alpha$)** | $r = 8$, $\alpha = 8$ |
| **Learning Rate** | `3e-4` |
| **Latent Crop Length** | `1300` (~120 s, random crop enabled) |
| **Timestep Sampler & CFG Dropout** | Uniform sampler, CFG dropout `0.1`, dist-shift `full` |
| **Memory Optimizations** | Gradient checkpointing + MLX compilation enabled |
| **Training Duration** | 1,000 steps (~2 epochs) in **1,919 s (~32 min)** |
| **Training Loss Range** | `0.1 – 0.4` |
| **Peak Memory Footprint** | **~4.3 GB** (training) / **~2.3 GB** (inference) on 16 GB M1 Pro |
| **Inference Latency** | **~9 s** wall time per 45 s stereo clip |

---

## 💼 Technical Competencies Demonstrated

This project highlights hands-on capabilities across the local generative audio and MLX engineering lifecycle:

- **Synthetic Audio Dataset Engineering**: Programmatic generation of structured musical corpora ([`synthetic-conductor`](https://github.com/project-kingmaker/synthetic-conductor)) paired with automated silence detection, segmentation, and ID3 metadata preservation.
- **Local Multimodal Captioning**: Using `Qwen2-Audio-7B-Instruct-4bit` on Apple Silicon to produce context-aware text sidecars grounded in musical theory metadata (key, BPM, swing %).
- **Parameter-Efficient Diffusion Fine-Tuning**: Applying `dora-rows` (Weight-Decomposed Low-Rank Adaptation) to Stable Audio 3.0 Small (`sm-music`) with latent pre-encoding and uniform timestep sampling.
- **Memory-Constrained Apple Silicon Optimization**: Fitting end-to-end 7B captioning (~6.5 GB) and diffusion DoRA training (~4.3 GB) within a 16 GB Unified Memory Architecture using MLX compilation and gradient checkpointing.
- **Multi-Format Hub Distribution**: Packaging and publishing both lightweight modular adapters (9.6 MB `.safetensors`) and self-contained fused weights (~1.56 GB `.npz`) with reproducible A/B evaluation samples.
