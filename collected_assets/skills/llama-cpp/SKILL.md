---
name: llama-cpp
description: Run and optimize local LLM inference on CPU, Apple Silicon (Metal), AMD (ROCm/Vulkan), or consumer GPUs using llama.cpp and GGUF quantization. Use when deploying local/edge models, selecting GGUF quantizations, running llama-cli or llama-server (OpenAI-compatible API), or tuning context and layer offloading; do not trigger for cloud-hosted Gemini/Vertex APIs.
---

# llama.cpp

Deploy fast, dependency-light local LLM inference across CPU, Apple Silicon, and non-CUDA or hybrid GPU hardware using GGUF models.

## Inspect First

Before choosing build flags, quantizations, or server parameters, inspect:

- Available hardware: OS, CPU cores, unified memory / RAM, and GPU backend (Apple Metal, CUDA, ROCm, Vulkan)
- Whether `llama-cli` / `llama-server` is already installed (`brew`, `llama.cpp` build, or package manager)
- Target model family, context window requirement, and concurrency / latency goals
- Verify current `llama.cpp` CLI flags (`-ngl`, `-c`, `-fa`, `--jinja`, etc.) against the installed binary (`llama-server --help`), as CMake build options and flags evolve rapidly.

## Core Principles & Workflow

1. **Choose the Right Engine:** Use `llama.cpp` for CPU-only machines, Apple Silicon, AMD/Intel GPUs, and lightweight edge or single-node OpenAI-compatible serving. Prefer vLLM or TensorRT-LLM for high-concurrency NVIDIA datacenter serving.
2. **Select Quantization Deliberately:** Default to `Q4_K_M` for balanced speed, memory footprint, and quality. Step up to `Q5_K_M` / `Q6_K` / `Q8_0` for accuracy-critical reasoning/coding, or down to `Q3_K_M` / IQ quants only when tight RAM/VRAM forces it.
3. **Fit Context & Offload Layers:** Size `-c` (context length) and `-ngl` (GPU layers) to fit comfortably within available RAM/VRAM including KV cache overhead; enable Flash Attention where supported to reduce KV memory.
4. **Enforce Structured Outputs When Needed:** Use GBNF grammars (`--grammar-file`) or JSON-schema constrained sampling on `llama-server` for deterministic machine-readable outputs.

See [quantization-and-serving.md](references/quantization-and-serving.md) for GGUF quantization selection, OpenAI-compatible `llama-server` commands, and hardware flags.

## Verification Checklist

- [ ] Model fits in RAM/VRAM with target context length without swapping/OOM
- [ ] Hardware backend acceleration (Metal / CUDA / Vulkan / ROCm) confirmed active in startup logs
- [ ] `llama-server /v1/chat/completions` or `llama-cli` tested end-to-end with target prompt and stop/context limits

## Reference

Adapted for this repository's standards with reference to `ggerganov/llama.cpp` and `zechenzhangAGI/AI-research-SKILLs`.
