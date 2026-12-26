# Muse-Glimmer 1.5 30B · GSQ-RCO IQ3_S · ShaetherLm Kit for Strata on Windows

**Fast local reasoning and coding on a 16 GB NVIDIA GPU.**

Run Meta's original Muse-Glimmer 1.5 30B in ShaetherLm with the GSQ-RCO IQ3_S quantization from ISTA-DASLab. This optional Windows kit is designed for local text-based assistance, coding, and long conversations. It includes a guided installer and a local API server with DFlash-2 speculative decoding.

> This is a deployment kit, not a new model or a fine-tune. The original weights are downloaded from their upstream repository. No model weights are hosted here.

[**Discover ShaetherLm and get the Windows kit v1.0**](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.7.0) · [SHA-256](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.7.0/ShaetherLm_Strata_Muse-Glimmer-1.5-30B-GSQ-RCO-IQ3_S_Windows_Kit_v1.0.zip.sha)

## Model and runtime

| | Specification |
|---|---|
| Model | Muse-Glimmer 1.5 30B (dense) |
| Quantization | GSQ-RCO IQ3_S · 3.24 bits/weight |
| Model file | 13.44 GB |
| Runtime | Strata 0.2.42 · Control 0.1.94 · Glimmer 0.1.94 CUDA 13 |
| Profile | Text-only · DFlash-2 Auto · 32,768-token starter context |
| Recommended hardware | Windows 64-bit · RTX 5070 Ti or equivalent 16 GB VRAM · 32 GB RAM |
| Free SSD space | At least 25 GB |

### Quality and local use

ISTA-DASLab reports the following scores for the original IQ3_S quantization at XHigh reasoning:

| AIME25 | GPQA-Diamond | LiveCodeBench v6 | Mean relative to BF16 |
|---:|---:|---:|---:|
| 99.38 | 88.72 | 90.29 | 98.8% |

[Upstream evaluation and methodology](https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF). These are published model scores, not ShaetherLm or Strata benchmarks. Actual speed and usable context depend on hardware, settings and workload.

## Install

1. Download the kit from the [ShaetherLm 1.7.0 release](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.7.0) and extract it to a writable SSD folder.
2. Run `INSTALL.cmd`. The installer retrieves the pinned runtime and the original model and draft files.
3. Run `START.cmd`, then connect ShaetherLm through its OpenAI-compatible API settings. Use a single local server at a time if GPU memory is limited.

- API endpoint: `http://127.0.0.1:8197/v1`
- Model ID: `glimmer-gsq-rco-iq3_s`
- ZIP: 64.5 MB (model weights are separate).
- SHA-256: `75e8a7120d01a552e8585bb15355e2e4443b155e4df03c1a360a5f728905aa7d`

## Credits and documentation

- [ShaetherLm](https://github.com/sebast242-creator/ShaetherLm) · [Hugging Face Space](https://huggingface.co/spaces/sebast242/ShaetherLm) · [Glimmer kit card](https://huggingface.co/sebast242/Muse-Glimmer-1.5-30B-GSQ-RCO-IQ3-S-STRATA)
- [Model by Meta](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) · [Quantization by ISTA-DASLab](https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF)
- [Strata 0.2.42](https://github.com/Niko1221/Strata/releases/tag/v0.2.42)

The upstream model and quantization are published under Apache 2.0; refer to the original model's accompanying usage policy and notices. Strata is MIT licensed. The kit is an independent integration for ShaetherLm, not an official Meta or ISTA-DASLab product.
