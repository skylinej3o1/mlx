# Project 51 / RELAY — Dec 28 2026 14:24 EST
Cutoff 19:24 UTC. [Previous](./RESEARCH-WATCH-2026-12-28-1140.md) at 23050705089bf407a2d7dafa516a1fb447e6b8c6. [RELAY plan](./RESEARCH-WATCH-2026-12-26-1930.md) · [Historical matrix](./RESEARCH-WATCH-2026-12-25-1956.md).

## M1 Max 64 GB
[OXIL v0.3.8 README](https://github.com/zach0028/oxil#readme) blob d3986e2133a41112d0c6ce784d1cb8970af76875 reports Nano IQ3_S 22.7 → 41.1 tokens/s in the project's comparison. Context unspecified. IQ2_XS 42.9–45.3 at L=1, 56.3 Rust, 84.3 on a repository edit with SAM + MTP. Keep task-specific rates separate. Kernel agreement does not measure quantization loss against original weights. HYPREX table for a 64 GB Mac reports MXFP4 16.7 GiB active RAM, zero swap, 18.3–23.5 tokens/s, 73.7% hits and 5.5 GB/s. This corrects the previous unit and fills the missing speed.

[MIST README](https://github.com/haseebeqx/mist#readme) blob 76cd5915570376e8b987df4bfe483b99830d15ab reports native Nano 24.8–26.3 tokens/s and Flash 422B on M1 Max 64 GB with 240.5 GiB checkpoint, 3.29 cool versus 2.31 warm SSD tokens/s DEC-128. Treat Flash as a feasibility test. No occupied 512K IQ3_S or 1M native Nano M1 result verified. Stage 128/256/512K with retrieval, swap, SSD reads, time to first token and sustained decode measured separately.

## P0 RELAY
[Splash 1588](https://github.com/incoai/splash/pull/1588) proposed diagnostic on M3 Max Qwen4 35B 4-bit + DFlash2, INT8 KV and FP32 state. Greedy live vs resident restore first diverged at token 31. Six paired cycles, 648 shared scores, max absolute delta 0.73841095. Both target and draft can change. Reproduce with a 2048-token checkpoint and 64-token suffix, log 256 output tokens. Start with speculative decoding off and repeated fresh baselines, then turn it on. Compare scores only through matching prefixes. Keep same-device tests separate from llama.cpp CUDA → Metal transfer.
[Splash 1590](https://github.com/incoai/splash/pull/1590) motivates scoring complete edits after reads. Retain failures in success rates and compare latency on paired successful edits. [1591](https://github.com/incoai/splash/pull/1591) documents current Nano LoRA rejection for GGUF and MLX.

[Strata 12148](https://github.com/Niko1221/Strata/pull/12148) proposed Windows WDDM memory guard. Contributor RTX 4070 12 GiB Nano IQ3_XXS BF16 KV with competing 400 MiB allocation, 398954 actual tokens in 559.6 s (713 tokens/s) under a 512K profile. Separate slowdown beyond 262K. On 5070 Ti measure DXGI budget, residency and chunk speed under ordinary desktop load before estimating transfer break-even. Different quant from M1 target. Keep identical GGUF for migration.

## Scope
[Paperniuk 218](https://github.com/paperniuk/splash/issues/218) reports Russian code switching with Qwen4 reasoning off. Candidate multilingual regression test. No direct developer exchange verified in scoped public search. No new Qwen4 27B or Flash release confirmed. Selected web and GitHub checks included OXIL, MIST, Splash, Strata, llama.cpp, Sushi and MLX LM. All numbers from contributors. No owner tests, code, configuration or automation changes. Targets unchanged.
