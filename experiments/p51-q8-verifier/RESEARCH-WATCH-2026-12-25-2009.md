# Project 51 — December 25, 2026, 20:09 EST

Incremental watch following the [19:56 EST archive](./RESEARCH-WATCH-2026-12-25-1956.md). Last authenticated cutoff approximately 2026-12-26 00:56Z, branch HEAD 4e63d0b31afb1f7e2711a82a65da0e9ff75cdb51, latest blob 9567a3fcab533f72f6bdfce79d7031504241e1f5. Research searched public sources and connected GitHub PR and release feeds. This is a delta, **not** a replacement for the detailed benchmarks and context envelope in the previous archive. PRs predating the cutoff are explicitly older missed discoveries. No owner hardware measurements or configuration/code changes.

## Executive findings — Apple7/M1 Max

**[Paperniuk Splash #203](https://github.com/paperniuk/splash/pull/203)** OPEN, created Dec 25 19:49Z, **older missed discovery**. Dedicated Apple7/8 Q6_K, Q3_K, Q5_K and Q4_K MoE column-tile optimization, developer tested on 24-core M1 Max 32GB, 400 GB/s. Reported kernel GPU-time reductions ~6–16%; Q4_K gate_up up to 20.6%, Q5_K up to 18.5%. Qwen4-35B-A3B UD-Q6_K B1, 2K input, DFlash2 and NVFP4 KV, ABBA GPU cycle 43.43 → 42.25 ms (-2.7%); separately captured pipelines -5.5%; same output digest for measured runs. Prefill unchanged; no 32-core 128K or served full-model TG replication. Q6_K/Q3_K defer scale rounding, so near-tie greedy output may change: not bit-equivalent.

**[Paperniuk #202](https://github.com/paperniuk/splash/pull/202)** OPEN, prior cutoff. Removing idle residency heartbeat pause: M1 Pro14c32GB under 7GB competing-memory allocation had 5/5 stuck starts before, 0/8 after; with 5GB competing allocation 1/5 → 0/6. First decode cycle after 2K input 183–220ms → 56–65ms. 69/69 Metal tests pass; 96% working-set pressure untested. This is startup reliability, NOT a steady-state 32c tokens/sec result.

**[Upstream Splash 1.9.2](https://github.com/incoai/splash/releases/tag/1.9.2)** confirmed Dec25 14:56Z, already before cutoff; documented prior. Vendor M5 Max Qwen4 128K prefill +43% and Muse coding +42%, not M1 evidence. [Paperniuk #204](https://github.com/paperniuk/splash/pull/204) is an OPEN upstream merge attempt, fork's released Apple7 version separate. New open Splash pull requests propose M5 INT8 prefill kernels (not Apple7), Qwen4 Q8_0/Q4_1 compressed vision projectors (M4 16GB example 902MB F16 / 614MB Q8_0 / 479MB Q4_1) and an INT8 history overflow safeguard for synthetic inf×0 conditions not observed in production.

## GPU, quantization and models

No post-cutoff independent RTX5070Ti or RX6800 16GB full-model sustained PP/TG data. Retain the Dec25 19:56 matrix and 128K/262K targets. Strata 0.2.44 was already published Dec25 19:16Z; no confirmed newer release in the checked GitHub releases feed. Vendor Strata 0.2.42 RTX5070Ti 64K IQ3_S 2618.6 PP, 118.8 TG plain, 157.8 drafted remains conditional on host memory and fit (unknown for this owner's 64GB). RX6700XT is not a directly interchangeable RX6800 benchmark; owner RX6800 host system RAM only 16GB. No verified new GSQ/FITQ quality equivalence.

## Qwen4 release/rumor watch

Qwen4 35B-A3B official weights remain confirmed; no corroborated after-cutoff release of 27B, 4B, Air, Flash, Plus, Coder, Omni, Qwen4.5 or Qwen5 weights. Qwen4-Max API listings and internal model references are distinct from publicly downloadable weights. December 21–27 rumor is unverified and not an official launch date. Official model: https://huggingface.co/Qwen/Qwen4-35B-A3B.

## SSD streaming / agents

**[Sushi #1501](https://github.com/beamivalice/sushi/pull/1501)** OPEN, already created before cutoff but missed. Layer-major groups of up to four Qwen4 SSD-streaming STQ prefill chunks reuse each layer's expert reads. M5 Max64GB, 12GB memory budget, context40960, one run each arm: coding prefill 16K 1526→2070 (+35.6%) and 32K 1471→1994 (+35.6%) tok/s; prose 16K1818→2302 (+26.6%) and 32K1834→2335 (+27.3%); decode flat. Possible slower cancellation; no M1, NVIDIA or AMD validation. Strong follow-up for out-of-core inference, NOT proof of resident weights speedup.

**[Sushi 2.0.0-preview2](https://github.com/beamivalice/sushi/releases/tag/v2.0.0-preview2)** confirmed Dec25 10:00Z, older missed detail: native non-NAX M1–M4 Hy4.1-Flash with SSD-streamed Engram/weights, 2.25bpw pack 104.8GB disk and claimed 64GB+ Mac compatibility, vendor 8-category KLD 0.07210/top-1 93.07%; 4bpw pack 135.9GB disk requires 96GB+ and vendor KLD 0.01523/top-1 97.02%. No native M1 Max tokens/sec in this cycle. Vendor B8 DSpark DSv4.1 +4.6% code and +2.9% prose B1, do not generalize.

**[OpenClaw #233127](https://github.com/openclaw/openclaw/pull/233127)** OPEN, restores full-text searching 30+ day cold-archived chats, crucial to durable Collective memory. **[#233130](https://github.com/openclaw/openclaw/pull/233130)** OPEN, SQL-filtered checkpoint lookups to avoid developer-observed up-to-23.6 sec scan of ~160K events. **[#233124](https://github.com/openclaw/openclaw/pull/233124)** OPEN reports actual SGLang context limit on configured-window mismatch; **[#233123](https://github.com/openclaw/openclaw/pull/233123)** OPEN fixes plugin-harness modelContextWindow versus tokenBudget separation. **[Qwen Code #22520](https://github.com/QwenLM/qwen-code/pull/22520)** OPEN imports extension packages containing workflows without executing workflows. **[Hermes #176585](https://github.com/NousResearch/hermes-agent/pull/176585)** OPEN skips fsync for regenerable heartbeat only, keeping durable default for authoritative state.

## AI safety / careers

No newly verified METR/80,000 Hours research or current job posting in the narrow window. Continue to prioritize explicit persisted human approval, no auto-continuation of approval waits, immutable action intent, idempotency protection, cache isolation, independent grader, batch invariance, bounded cloud retries, and durable audit log. QA-to-AI-control portfolio idea: reproducible agent fault-injection suite testing withheld approval, lost wakeups, cold-storage retrieval, and duplicate side effects with fail-closed assertions.

## Engineering priorities

P0 control-plane approval state machine with independent replay/evaluation. P1 reproduce Paperniuk #203 on owner's 32c M1 Max via same Q6_K/Q4_K, kv/draft, warm/cold and 2K/8K/32K/64K/128K, tracking PP, steady TG, cycles and output fidelity; test #202 under safe memory pressure. P1 repeat Sushi #1501 SSD grouped prefill with ABBA, cold-storage reads and cancellation latency if model fits budget. P1 benchmark GSQ Nano on RTX5070Ti while recording host RAM/PCIe/thermals. P2 QFN IQ3_S fit at 128K and 262K; Inkling, Muse and Hy4.1 native Apple7 quality. P3 RX6800 limited-host-RAM trial. P4 dual-Mac TB4.

All speed targets and the sustained 8K/64K/128K model envelope in the previous archive remain in force; none of today's new microbenchmarks supersede them. Releases and PRs cited are primary sources; developer timings are not independently reproduced, and OPEN does not mean merged. No installed code, config, automation or unrelated file was touched. Documentation-only GitHub synchronization is the only intended mutation.
