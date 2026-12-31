# Project 51 / RELAY — Dec 31 2026 15:18 EST

Window 10:09–20:18 UTC. [Previous watch](./RESEARCH-WATCH-2026-12-31-0509.md) · [RELAY plan](./RESEARCH-WATCH-2026-12-26-1930.md)

## Nano on the RTX 5070 Ti

[Detailed NimbleChonk benchmark](https://github.com/hamb1y/nimblechonk/blob/main/BENCHMARKS.md) resolves the AVX-512 question. The i7-14700, 64 GB DDR5, 16 GB 5070 Ti and Linux 6.18 test used Nano Base with native MXFP4 experts. Default settings use mixed projection precision per the [README](https://github.com/hamb1y/nimblechonk). AVX2 ran within about 2% of AVX-VNNI. Core Ultra 7 265F, DDR5-4800 and Windows/WSL remain unverified. These are upstream reports, not owner runs.

| Uncached code tokens | Input tok/s | Derived prompt seconds | First 256 output tok/s | Repeat tok/s |
|---:|---:|---:|---:|---:|
| 7,340 | 1,858 | 3.95 | 112.3 | 120.0 |
| 29,743 | 3,183 | 9.34 | 90.0 | 110.5 |
| 109,193 | 3,406 | 32.06 | 74.2 | 92.0 |

Separate short warm code trials achieved 174.9–178.1 tok/s. Short uncached prompts took about three seconds. One warm text run slowed for unknown reasons. The authors attribute lower decode after long inputs to KV competing with expert residency. Do not apply the Ryzen Heretic 213.4 peak to this workload.

## Apple Silicon

- [MIST 0.6.0 ledger](https://github.com/haseebeqx/mist/blob/main/BENCHMARKS.md) on a matching 32-core M1 Max 64 GB using official Nano MXFP4/BF16, F32 KV, MTP-3 and SAM, 82.6% expert residency. Three repetitions, 1,024 new input and 64 output tokens. At 8K, 16K and 32K respectively, input/output tok/s were 305.1/34.8, 348.5/29.7 and 388.2/35.1. Incremental probes differ from whole cold prompts.
- [Paperniuk review of open PR 224](https://github.com/paperniuk/splash/pull/224#issuecomment-8249549116) reports the opt-in Nano ANE mixer refuses the recommended ISTA IQ3_XXS mixed Q/K/V formats. GPU-only remains the baseline. UD-Q4_K_XL needed a higher wired limit in the earlier 781 tok/s test. Reviewer requested fallback and separate verification changes. No new verified IQ3_S prefill or occupied 512K result found.
- [Inkling PR 227](https://github.com/paperniuk/splash/pull/227) opt-in CPU AMX attention on a 24-core GPU M1 Max with Q4_K_M, DFlash2 and INT8 KV cut 120K wall time from 347.77 to 318.83 seconds. Output digests matched, logits differed. Retest on 32 cores.
- [Sushi 1711](https://github.com/beamivalice/sushi/pull/1711) M2 Ultra Nano MXFP4 serial decode gained 1.54%, eight-row verify time fell 7.5%. No M1 figure. [Splash 1672](https://github.com/incoai/splash/pull/1672) highlights a missing draft mask after offline rebuild. Include mask presence in install checks.

## RELAY decision

Benchmark RTX-only first for long code jobs. At 109,193 tokens the RTX reference spends only 3.45 seconds generating 256 tokens after ingest. A sequential transfer must recover its cost through faster decode or freeing the RTX for parallel work. Compare single-request latency and aggregate completed tasks separately. Retain matched llama.cpp CUDA → Metal R0/R1 with identical GGUF, token IDs, KV positions and recurrent state, speculation off. Compare replay, local restore and migration. Do not assume NimbleChonk state can be imported into MIST or Splash.

[OXIL 108](https://github.com/zach0028/oxil/pull/108) proposes Qwen4 recurrent, convolution, token history and attention restoration, tested without a Mac. Mistral 5 is explicitly unsupported. [Strata 12837](https://github.com/Niko1221/Strata/pull/12837) suggests injecting a partial expert reset failure before accepting handoff. [llama.cpp 36440](https://github.com/ggml-org/llama.cpp/pull/36440) proposes wider quantized dense Metal prefill tiles. No measured Nano M1 speedup inferred.

Scoped GitHub and web sweep. No confirmed new Qwen4 27B, Air or Flash weights found. No runtime, configuration or automation changes.
