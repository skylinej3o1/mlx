# Project 51 / RELAY — Dec 27 2026 17:48 EST
Cutoff 22:48 UTC. [Previous watch](./RESEARCH-WATCH-2026-12-27-1532.md) at 73b596207daf25c943257bfecc0d088e04060fdd. [RELAY R0–R4](./RESEARCH-WATCH-2026-12-26-1930.md) · [Historical matrix](./RESEARCH-WATCH-2026-12-25-1956.md).

## P0 — Isolate restoration errors before timing RELAY
[llama.cpp issue 36076](https://github.com/ggml-org/llama.cpp/issues/36076) reports M4 Metal build 13368, Gemma 3 270M F16, one slot, temperature zero. After an intervening request, RAM cache restore changed 5/8 answers with --swa-full (maximum first-token logprob shift 1.744), 0/8 without (0.015). This is a local server report. Applicability to Nano and explicit sequence export remains unknown.

Add A → unrelated B → A to R0. Start with fresh A repeated to establish numerical variation. Compare cache disabled, ordinary reuse and forced eviction/restore on each backend separately. Verify actual cache hits and restored token counts. Test full sliding-window mode separately where supported. Then compare same-device explicit export/import with CUDA 5070 Ti → Metal M1 Max using identical build revision, GGUF, token IDs, positions and cache types, MTP off. Record first divergent token, top-k and logprob shifts, greedy output and tool arguments with side effects mocked. Investigate unexplained local divergence before attributing errors to transport. R1 timing includes export, bytes transferred, queue, import and suffix processing versus warm Mac replay.

## New contributor measurements and proposals
- [Strata 12041](https://github.com/Niko1221/Strata/pull/12041) Glimmer 1.5 30B GSQ-RCO IQ3_S + Q4_K DFlash-2 on Windows RTX 3090 24 GB. Calibrated Tree-16 vs legacy median decode 177.09 → 206.01 tok/s across 60 prompts (+16.3%). Separate 15-prompt run 172.46 → 206.63. Prefill essentially flat. Check target + draft + KV residency before projecting onto 16 GB.
- [Strata 12051](https://github.com/Niko1221/Strata/pull/12051) Linux V620 32 GB gfx1030, Qwen4 UD-Q8_K_XL int8 KV MTP. STRATA_PCIE_SIDE=1 on v0.2.44 recovered 3.5–5.7% decode at 16–128K (128K 109.8 → 115.9), little prefill change. RX 6800 candidate for matched on/off tests with a fitting quant.
- [Strata 12050](https://github.com/Niko1221/Strata/pull/12050) Qwen4 vision resize fix 2/8 → 8/8 synthetic table codes. Add leading zeros, half-patch dimensions and nearby sizes to document extraction tests.
- [MLX LM 2221](https://github.com/ml-explore/mlx-lm/pull/2221) skips discarded prefill logits. M5 Qwen3 0.6B 1.23× and Gemma 3 270M 1.65× prefill. Preserve full logits for scoring. No Nano evidence.
- [Strata 11275](https://github.com/Niko1221/Strata/issues/11275) existing 5070 Ti QFN IQ3_XXS report 128.6 → 77.9 tok/s from 0.1.78 to 0.1.93. Arena size and expert settings differ. Pin versions and memory policy for comparisons.

## Nano and scope
[Mistral](https://docs.mistral.ai/models/mistral-5-nano) advertises 1M. No verified 524288 occupied-token IQ3_S run on 64 GB M1 Max found. Keep 128K → 256K → 512K with allocation, swap, sustained PP/TG and retrieval accuracy logged. [Qwen](https://github.com/QwenLM/Qwen4) confirms 35B-A3B. No new 27B/Flash release verified. Selected web and GitHub checks including Sushi and Splash. No new Inkling result adopted. No owner runs, code, configuration or automation changes. Prior targets unchanged.
