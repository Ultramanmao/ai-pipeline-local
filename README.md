<div align="center">

# 🧠 AI Pipeline Local

### Running open-source AI image & video generation on a consumer **8 GB GPU** under Windows native

> Flux · Qwen-Image · Z-Image · LTX-2B · Wan2GP · SadTalker · **MiniMax H3**
>
> **Others write hype. I write what happens when the 47th OOM crashes on an 8 GB card - and how it finally works.**

---

| Hardware | Environment | Framework |
|:---:|:---:|:---:|
| **RTX 5060 Laptop** · 8 GB VRAM · sm_120 | **Windows 11** native · **CUDA cu132** | **ComfyUI 0.25.0** |
| **PyTorch 2.13.0+cu132** · **Python 3.13.14** | No WSL · No Docker required | GGUF + FP8 quantized models |

---

### ⚡ Status Board

| Pipeline | Status | Best For | Release |
|:---|:---:|:---|:---:|
| Flux.1-dev Q4_K_S GGUF | ✅ Running | Photorealistic images with realism LoRA | [v1.0 / v2.0 ↗](https://github.com/Ultramanmao/ai-pipeline-local/releases/tag/v1.0) |
| Qwen-Image (full 17B) | ✅ Running | Best open-source Chinese text rendering (12 GB+ GPU) | [v1.0 ↗](https://github.com/Ultramanmao/ai-pipeline-local/releases/tag/v1.0) |
| Qwen-Image Q3_K_S GGUF | ✅ Running | Chinese text rendering on 8 GB (~5.4 GB VRAM) | [v1.0 ↗](https://github.com/Ultramanmao/ai-pipeline-local/releases/tag/v1.0) |
| Qwen-Image 2.1 (INT8 ConvRot) | ✅ Running | Native transparent PNG + Chinese text, 2K on 8 GB | [v35.0 ↗](https://github.com/Ultramanmao/ai-pipeline-local/releases/tag/v35.0) |
|| Z-Image Turbo FP8 | ✅ Running | High-res, fast 4-step generation | — |
|| **Krea2 fp8 + DyPE + SEGA** | ✅ Running | 2048² images on 8 GB — DyPE latent extrapolation | [v22.0 ↗](https://github.com/Ultramanmao/ai-pipeline-local/releases/tag/v22.0) |
| LTX-2B I2V | ✅ Running | Text-to-video with keyframe locking | [v4.0 ↗](https://github.com/Ultramanmao/ai-pipeline-local/releases/tag/v4.0) |
| Flux.2 Klein 4B FP8 | ✅ Running | Newer architecture, 8-step | — |
| Wan2GP | 🟢 Installed | Video generation Web GUI (Sage2 RTX50xx) | — |
|| SadTalker | ✅ Running | Talking-head / digital human (8 GB) | — |
||| **Local LLMs (llama.cpp)** | ✅ Benchmarkable | Local LLM reasoning + speed benchmark · 5 models, 8 GB sweet-spot chart | [v14.0 → v21.0 ↗](https://github.com/Ultramanmao/ai-pipeline-local/releases/tag/v21.0) |
||| **MiniMax H3 (video+audio)** | ✅ Running | Joint video + stereo audio generation, 1344×768 / 5.9s / 14 min on 8 GB | [v25.0 ↗](https://github.com/Ultramanmao/ai-pipeline-local/releases/tag/v25.0) |
||| **H3 X2-Detail-VAE** | ✅ Running | 2× native decode (1664×960, +2s) + first-frame detail enhancement | [v38.0 ↗](https://github.com/Ultramanmao/ai-pipeline-local/releases/tag/v38.0) |
||| **H3 RefMod (character consistency)** | ✅ Running | 9.5 KB identity concept: 80.8% feature retention vs 20% for native R2V reference | [v39.0 ↗](https://github.com/Ultramanmao/ai-pipeline-local/releases/tag/v39.0) |

</div>

---

## 📦 Release Archive

Each release is a fully reproducible technical article: complete ComfyUI node chains, error logs, parameter tables, and workflow JSON.

| Tag | Date | Title | Read |
|:---|:---:|:---|:---:|
| **v1.0** | 2026-07-14 | [Flux GGUF + Qwen-Image on 8GB RTX 5060: Real Results, Real Pitfalls](docs/releases/v1.0_Flux-GGUF-Qwen-Image-on-8GB-RTX-5060.md) | Full write-up |
| v2.0 | 2026-07-14 | [Flux.1-dev GGUF: The Realism LoRA Makes or Breaks It](docs/releases/v2.0_Flux-GGUF-Realism-LoRA-Comparison.md) | Full write-up |
| v3.0 | 2026-07-15 | [Z-Image Turbo on 8 GB: From Double Segfault to a 14-Second Image](docs/releases/v3.0_Z-Image-Turbo-8GB-RTX-5060-14s-4steps.md) | Full write-up |
| v4.0 | 2026-07-15 | [LTX-2B I2V on 8 GB: From Broken CLIP to a 6-Second 3-Segment Relay](docs/releases/v4.0_LTX-2B-I2V-8GB-RTX-5060-3-segment-relay.md) | Full write-up |
| v5.0 | 2026-07-16 | [Qwen-Image on 8 GB: The 3584 vs 2560 Trap](docs/releases/v5.0_Qwen-Image-8GB-GGUF-Chinese-Text-3584-vs-2560.md) | Full write-up |
|| v6.0 | 2026-07-16 | [Flux.2 Klein 4B on 8 GB: The VAE That Shouldn't Work](docs/releases/v6.0_Flux2-Klein-4B-8GB-128-Channel-VAE-Trap.md) | Full write-up |
|| v7.0 | 2026-07-17 | [Krea 2 on 8 GB: The Misnamed File That Cost Me a Day](https://github.com/Ultramanmao/ai-pipeline-local/releases/tag/v7.0) | Full write-up |
|| v8.0 | 2026-07-17 | [SadTalker on 8 GB: Four Python-3.13 Pitfalls That Killed a Talking Head](https://github.com/Ultramanmao/ai-pipeline-local/releases/tag/v8.0) | Full write-up |
|| **v9.0** | 2026-07-18 | [Wan2GP on 8 GB: The VRAM Digger That Saved My 5060](docs/releases/v9.0_Wan2GP-8GB-RTX-5060-VRAM-Digger.md) | Full write-up |
||| **v10.0** | 2026-07-19 | [OpenMontage on 8 GB: The Orchestrator That Finally Made My Pipeline a Product](docs/releases/v10.0_OpenMontage-8GB-Remotion-LTX2B-Orchestrator.md) | Full write-up |
||| **v11.0** | 2026-07-19 | [8 GB Pipeline Benchmark: Eleven Models, One GPU](docs/releases/v11.0_8GB-Pipeline-Benchmark-Eleven-Models-One-GPU.md) | Full write-up |
||| **v12.0** | 2026-07-20 | [Wan2.2 on 8 GB: Five Fixes to Unstick an sm_120 GPU](docs/releases/v12.0_Wan2.2-on-8GB-Five-Fixes-to-Unstick-sm120.md) | Full write-up |
||| **v13.0** | 2026-07-20 | [Z-Image Turbo on 8 GB: Is 4 Steps Enough?](docs/releases/v13.0_Z-Image-Turbo-4-vs-20-Steps-Comparison.md) | Full write-up |
||| **v14.0** | 2026-07-22 | [8 GB Local LLM Benchmark: Five Models, Six Tests, One Question](docs/releases/v14.0_8GB-Local-LLM-Benchmark-Five-Models-Six-Tests.md) | Full write-up |
| **v15.0** | 2026-07-24 | [Bonsai-27B on 8 GB: How I Fit a 27B LLM on an RTX 5060 Laptop](https://github.com/Ultramanmao/ai-pipeline-local/releases/tag/v15.0) | Full write-up |
| **v16.0** | 2026-07-24 | [One Command, Text-to-Vertical-Video With Voiceover and Subtitles](docs/releases/v16.0_One-Command-Text-to-Vertical-Video.md) | Full write-up |
||| **v17.0** | 2026-07-28 | [Full Chain v17.0 on 8 GB: One Command, 300 Characters to a 40-Second Vertical Video](docs/releases/v17.0_full-chain-17-long-text-vertical-video.md) | Full write-up |
| **v18.0** | 2026-07-28 | [FunASR English-Word Whitelist: The Subtitle Fix full_chain.py Was Missing](docs/releases/v18.0_FunASR-English-Whitelist-Subtitle-Fix.md) | Full write-up |
|| **v19.0** | 2026-08-16 | [Gemma-4-12B-Instruct Q4_K_S on 8 GB: The Partial-Offload Gamble](https://github.com/Ultramanmao/ai-pipeline-local/releases/tag/v19.0) | Full write-up |
|| **v20.0** | 2026-08-17 | [Hermes Agent 0.20: The Herald Release — What Matters for a Local AI Pipeline](docs/releases/v20.0_Hermes-Agent-0.20-Herald-Release-Review.md) | Full write-up |
| **v21.0** | 2026-08-18 | [Qwen3.6-35B-A3B Uncensored on 8 GB: The MoE That Won The Sweet Spot — Five Local LLMs, One Chart](docs/releases/v21.0_Qwen36-35B-MoE-8GB-Sweet-Spot-Five-Models.md) | Full write-up |
|| **v22.0** | 2026-08-23 | [Krea2 fp8 + DyPE on 8 GB: 2048² in 135 Seconds, No Extra VRAM](docs/releases/v22.0_Krea2-fp8-DyPE-8GB-2048-No-Extra-VRAM.md) | Full write-up |
| **v23.0** | 2026-08-23 | [One Flag, +92%: MTP Speculative Decoding on Qwen3.8](docs/releases/v23.0_MTP-Speculative-Decoding-Qwen38-92-Percent-Boost.md) | Full write-up |
|| **v24.0** | 2026-08-25 | [DyPE+SEGA Benchmark Video: Five-Dimension Comparison on 8GB VRAM](docs/v24.0-dype-sega-benchmark-video.md) | Full write-up |
|| **v25.0** | 2026-08-29 | [MiniMax H3 on 8 GB: Video + Audio Joint Generation, 33 GB of Models in 8 GB of VRAM](docs/releases/v25.0_8GB-Runs-MiniMax-H3-Video-Audio-Joint.md) | Full write-up |
| **v26.0** | 2026-08-31 | [40-Second Continuous H3 Video on 8GB GPU via Motion Context](docs/releases/v26.0_40-Second-Continuous-H3-Video-on-8GB-GPU-via-Motion-Context.md) | Full write-up |
| **v27.0** | 2026-09-06 | [H3 vs LTX-2.3: Video Pipeline Showdown on 8GB GPU](docs/releases/v27.0_H3-vs-LTX-2.3-Video-Pipeline-Showdown-on-8GB-GPU.md) | Full write-up |
| **v28.0** | 2026-09-08 | [Three TTS Engines on 8 GB: Emotion Showdown — MegaTTS3 vs IndexTTS 2.5 vs CosyVoice2](docs/releases/v28.0.md) | Full write-up |
| **v29.0** | 2026-09-08 | [From Script to Story — Building a 46-Second AI Short Film on 8 GB](docs/releases/v29.0.md) | Full write-up + video |
| **v30.0** | 2026-09-10 | [120-Second AI Dance Video on 8GB GPU — Scaling Motion Context to 2 Minutes](docs/releases/v30.0.md) | Full write-up + video |
| **v31.0** | 2026-09-12 | [Three Post-Processing Tricks for H3 Video on 8 GB — What Works, What Doesn't](docs/releases/v31.0_Three-Post-Processing-Tricks-H3-8GB.md) | Full write-up |
| **v32.0** | 2026-09-14 | [Building a 7,000-Asset AI Library With a Three-Layer Review Pipeline](docs/releases/v32.0.md) | Full write-up |
| **v33.0** | 2026-09-17 | [AuK — One Model Replaces Your Entire Voice Pipeline](docs/releases/v33.0.md) | Full write-up |
| **v34.0** | 2026-09-23 | [Ternary vs MoE on 8 GB: Bonsai 2 27B vs Qwen3.6-35B — Same Score, 3.6× Smaller](docs/releases/v34.0_Ternary-vs-MoE-8GB-Bonsai2-27B-vs-Qwen36-35B.md) | Full write-up |
| **v35.0** | 2026-09-25 | [Qwen-Image 2.1 on 8 GB: Transparent PNG, 2K in 60 Seconds, and the Green-Noise Scheduler Trap](docs/releases/v35.0_Qwen-Image-2.1-Transparent-PNG-2K-Green-Noise-Trap.md) | Full write-up |
| **v36.0** | 2026-09-29 | [MTP Speculative Decoding on 8 GB: 45 Runs, +19% to −26%, Acceptance Rate Is Everything](docs/releases/v36.0_MTP-Speculative-Decoding-8GB-Acceptance-Rate.md) | Full write-up |
| **v37.0** | 2026-09-29 | [Qwen3.8-Flash-Next 177B on an 8 GB Laptop: 72.5 GB of Weights, 6.11 t/s, and No 1-Bit Collapse](docs/releases/v37.0_Qwen3.8-Flash-Next-177B-72.5GB-on-8GB-Laptop.md) | Full write-up |
| **v38.0** | 2026-10-04 | [MiniMax-H3-X2-Detail-VAE on 8 GB: 2× Frames in +2 Seconds, and the Dark-Image Trap](docs/releases/v38.0_MiniMax-H3-X2-Detail-VAE-2X-Decode-Dark-Image-Trap.md) | Full write-up |
| **v39.0** | 2026-10-04 | [RefMod on 8 GB: A 9.5 KB Character Concept Scores 80.8% Where a Full Reference Image Scores 20%](docs/releases/v39.0_RefMod-9.5KB-vs-R2V-Reference-Character-Consistency.md) | Full write-up |
| **v40.0** | 2026-10-04 | [Qwen3.8-Flash-Next 177B on 8 GB: 128K Context Holds, a 35K-Token Document Answers 3/3, and the 54-Minute First Token](docs/releases/v40.0_Qwen3.8-Flash-Next-128K-Context-54-Minute-First-Token.md) | Full write-up |
| **v41.0** | 2026-10-04 | [Qwen3.8-Flash-Next 177B Vision on 8 GB: 12/12 OCR With Zero Hallucination — and the Fine Spatial Detail It Actually Misses](docs/releases/v41.0_Qwen3.8-Flash-Next-Vision-12of12-OCR-Spatial-Gap.md) | Full write-up |
| **v42.0** | 2026-10-05 | [Jev Ultrafast’s Speed Without Its Cloud API — What Transfers to Plain CDP and What Doesn’t](docs/releases/v42.0_Jev-Ultrafast-Patterns-Without-Cloud-API.md) | Full write-up |
| **v43.0** | 2026-10-05 | [Qwen-Image-2.1 Prompt Enhancer on 8 GB — 11 Minutes per Prompt, and the Transparency Trap](docs/releases/v43.0_Qwen-Image-2.1-PE-I2I-Transparency-Trap.md) | Full write-up |
| **v44.0** | 2026-10-05 | [AI Talking-Head Videos the Slow, Free Way — One Photo, One Voice Sample, an 8 GB Card, No Video Editor](docs/releases/v44.0_AI-Talking-Head-Videos-Beginner-Field-Guide.md) | Full write-up |
| **v45.0** | 2026-10-22 | [A Four-Season Video Loop on 8 GB — 4 × 3.75 s at 24 GPU-Min per Segment, and the Green-Leaf-in-Snow Trap](docs/releases/v45.0_Four-Season-Video-Loop-Anchor-Pairs-Physics-Beats.md) | Full write-up |
| **v46.0** | 2026-10-25 | [gpuq on 8 GB — Serializing Nine Workloads One Job at a Time, and the 53% Write-Loss Race That Broke Serialization](docs/releases/v46.0_gpuq-8GB-Serial-GPU-Task-Queue-Fail-Closed.md) | Full write-up |
| **v47.0** | 2026-11-16 | [VibeVoice-ASR-BitNet on CPU: 1.58 GB and RTF 0.375 — and the Timestamps That Never Show Up](docs/releases/v47.0_VibeVoice-ASR-BitNet-1.58GB-CPU-ASR-No-Timestamps.md) | Full write-up |
| **v48.0** | 2026-11-17 | [A 58.8 s Vertical Narrated Video on 8 GB — Seven Segments, No Video Editor, and the Numerals the TTS Kept Misreading](docs/releases/v48.0_Hybrid-Talking-Head-58.8s-Seven-Segments-No-Editor.md) | Full write-up |
| **v49.0** | 2026-11-28 | [llama.cpp 1.0 on 8 GB — 5 Models, Same Params: Reads Up to +32%, One Gen Path −42%, and Up to 881 MiB Back](docs/releases/v49.0_LlamaCpp-1.0-5-Model-Matrix.md) | Full write-up |
| **v50.0** | 2026-12-01 | [DFlash2 Speculative Decoding on 8 GB — 54 Runs, Six Configs: 3.5–7.5× Slower, and the CPU-Draft Theory I Retracted](docs/releases/v50.0_DFlash2-BeeLlama-8GB-Speculative-Decoding-Slowdown.md) | Full write-up |
| **v51.0** | 2026-12-02 | [Bonsai 2.5 on 8 GB — 30/30 from a 6 GB Ternary Quant, MTP at 1.97×, and the 1-Bit Model That Collapsed to 14/30](docs/releases/v51.0_Bonsai2.5-Ternary-30of30-MTP-1.97x-14-Model-Bench.md) | Full write-up |
| **v52.0** | 2026-12-05 | [Qwen4-35B on 8 GB: 14 Long-Form Pieces — 0 Truncations, 8/8 Facts, and 1/7 Length Control](docs/releases/v52.0_Qwen4-35B-UD-Q2KXL-Longform-14-Piece-Length-Control.md) | Full write-up |
| **v53.0** | 2026-12-13 | [32 Hidden Tests, 3 Coding-Agent Shells — the Gap Is in the Harness, Not the Model](docs/releases/v53.0_Three-Coding-Agent-Shells-32-Hidden-Tests-Harness-Gap.md) | Full write-up |

---

## 🔧 Quick Start

Every pipeline runs under the same hardware stack. The one thing that matters:

```bash
# Always start ComfyUI with these flags on 8 GB GPUs:
python main.py --listen 0.0.0.0 --port 8188 --fp8_e4m3fn-unet --lowvram
```

Without `--lowvram`, T5XXL fp8 (5 GB) + a GGUF model (6.8 GB) + dequantization peak will OOM within seconds.

### Model Files

All model files live under `E:/WSL/ComfyUI/models/` (Windows native):

```
E:/WSL/ComfyUI/models/
├── unet/
│   ├── flux1-dev-Q4_K_S.gguf              # 6.8 GB
│   ├── Qwen_Image_Distill-Q3_K_S.gguf     # 8.95 GB
│   └── ...
├── text_encoders/
│   ├── Qwen2.5-VL-7B-Instruct-Q4_K_M.gguf # 4.4 GB
│   ├── clip_l.safetensors
│   └── t5xxl_fp8_e4m3fn.safetensors
├── vae/
│   ├── ae.safetensors
│   └── qwen_image_vae.safetensors         # 243 MB
├── loras/
│   └── flux-realism-lora.safetensors
└── diffusers/
    └── Qwen-Image-2512/                    # 56 GB full model
```

---

## 📋 Key Lessons

| Lesson | Detail |
|:---|:---|
| **Always use `--lowvram`** | Mandatory on 8 GB with Flux / Qwen. No exceptions. |
| **Realism LoRA is the single most important Flux decision** | Without it, output looks like CGI. Bumping steps doesn't fix it. |
| **Qwen-Image needs Qwen2-VL, not Qwen3** | Hidden dimension mismatch: 2560 ≠ 3584. Causes silent failures. |
| **3-bit GGUF is blurry** | Q3_K_S works on 8 GB but quantization caps the detail. |
| **CFG=5 + normal scheduler** is Qwen-Image's sweet spot | Higher CFG or karras actually hurts clarity. |
| **`--output-directory` is ignored** | ComfyUI hardcodes output in `folder_paths.py` (line 63). |

---

## 🗺 Roadmap

| Stage | Target | What |
|:---|:---|:---|
| ~~v2.0 — Flux LoRA comparison~~ | ✅ Done |
| ~~v3.0 — Z-Image Turbo~~ | ✅ Done |
| This week | v4.0 | LTX-2B I2V — 8GB config + keyframe locking + STG/StatNorm pitfall |
| **2 weeks** | Pages | `Ultramanmao.github.io` — aggregated blog homepage |

---

## 💬 Discuss

Have questions, hit a different error, or want to share your results? Open an [Issue ↗](https://github.com/Ultramanmao/ai-pipeline-local/issues).

## ⭐ Star

Star this repo to get notified when new pipelines are added and new releases go live.

---

## 📚 References

| Resource | Link |
|:---|:---|
| Flux.1-dev GGUF (city96) | https://github.com/city96/FLUX.1-dev-gguf |
| Qwen-Image (Alibaba) | https://github.com/QwenLM/Qwen-Image |
| Qwen-Image-2512 (HF) | https://huggingface.co/Qwen/Qwen-Image-2512 |
| ComfyUI-GGUF | https://github.com/comfyanonymous/ComfyUI-GGUF |
| DiffSynth-Studio | https://github.com/modelscope/DiffSynth-Studio |

---

## License

[MIT](LICENSE)
