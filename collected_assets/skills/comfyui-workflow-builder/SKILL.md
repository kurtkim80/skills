---
name: comfyui-workflow-builder
description: Design, structure, and troubleshoot ComfyUI node-graph JSON workflows for image generation, inpainting, ControlNet conditioning, upscaling, and LoRA pipelines. Use when creating or debugging ComfyUI API/UI workflow JSON files; use nanobanana-skill or vertex-ai-media-master for cloud API image generation.
---

# ComfyUI Workflow Builder

Generate valid, model-compatible ComfyUI node-graph JSON workflows with clear node wiring, VRAM-aware settings, and reproducible seed/sampler parameters.

## Inspect First

Before generating or editing a ComfyUI workflow JSON, inspect:

- Locally installed models (`checkpoints/`, `unet/`, `vae/`, `clip/`, `loras/`, `controlnet/`, `upscale_models/`) and custom nodes (`custom_nodes/`) if a ComfyUI directory is available
- Target model family (SDXL, Flux, SD 1.5, Wan/Video, etc.) because latent channels, CLIP encoders, guidance/CFG, and sampler defaults differ significantly per architecture
- Output format needed: **UI workflow JSON** (with `nodes`/`links` layout for loading in ComfyUI browser UI) vs. **API prompt JSON** (node-ID keyed dictionary for `/prompt` endpoint execution)

## Core Principles & Workflow

1. **Match Architecture Requirements:**
   - **SDXL:** Uses `CheckpointLoaderSimple` (or dual CLIP), `1024x1024` base resolution, `EmptyLatentImage`, standard `CFG` (~5–8).
   - **Flux:** Uses `UNETLoader` + `DualCLIPLoader` (T5 + CLIP-L) + `VAELoader`, `EmptySD3LatentImage`, `FluxGuidance`, and lower `CFG` (`1.0` with guidance node).
2. **Verify Every Node Link Type:** Ensure output slot types (`MODEL`, `CLIP`, `VAE`, `CONDITIONING`, `LATENT`, `IMAGE`, `MASK`) match target input slot types and exact node class names (`class_type`) for the user's installed ComfyUI version.
3. **Wire Modular Stages Cleanly:** Structure graphs sequentially: Model/LoRA Loaders -> Positive/Negative Conditioning (plus ControlNet/IP-Adapter if needed) -> `KSampler` / `SamplerCustomAdvanced` -> `VAEDecode` -> Upscale/FaceDetailer -> `SaveImage` / `PreviewImage`.
4. **Guard VRAM & Reproducibility:** Use tiled VAE decode (`VAEDecodeTiled`) for high-resolution upscales, document exact model filenames/hashes, and avoid inventing nonexistent custom node `class_type` names.

## Verification Checklist

- [ ] JSON parses cleanly and matches target format (UI graph vs. `/prompt` API dict)
- [ ] Every referenced checkpoint, VAE, LoRA, and custom node matches verified local or explicitly documented names
- [ ] Latent resolution, sampler/scheduler, and CFG match the chosen model family
- [ ] No dangling links or mismatched slot types (`LATENT` vs `IMAGE`)

## Reference

Adapted for this repository's standards with reference to `Snoopiam/claude_all_skills` (`comfyui-workflow-builder`).
