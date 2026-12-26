# Project 51 — 2026-12-25 22:04 EST

Cutoff: 2026-12-26 03:04 UTC. Previous [20:09 archive](./RESEARCH-WATCH-2026-12-25-2009.md), verified HEAD c002d55bab8a80f02a7fdcb7f653a87100fcc2f2. Full historical performance matrix: [19:56 archive](./RESEARCH-WATCH-2026-12-25-1956.md). Incremental watch, not a new hardware benchmark.

## Apple7 and model performance
No newly created Paperniuk Splash PR in the checked post-cutoff window. Prior #202/#203 remain candidates, not newly verified speed gains. Upstream [Splash #1511](https://github.com/incoai/splash/pull/1511) proposes fixed ANE FFN share startup correction for Muse, tested on M6 24GiB with IQ3_XXS and 40% share; no M1 speed measurement. Related #1510 covers same failure, not independent evidence.

Previously missed community benchmark discovery: [Nocmoss AgentBench](https://www.nocmoss.com/agentbench?chip=M1+Max) reports Qwen4 Splash-M1 1.8.1-m1 755.8 PP/68.1 TG at 1K and 698.8 PP/60.5 TG at 8K; OXIL 0.2.8 Swift Qwen4 MLX 4bit on 64GB M1 Max 51.9 TG at 1K, 48.21 at 32K, 41.15 at 256K. Community dataset, not owner replication; check exact quant, draft, actual context and output length before comparing. [llm-bench](https://llm-bench.io/hardware/apple-m1-max) reports Dec25 UD-IQ4_XS Qwen4 on 32GB M1 Max 694.8 PP/79.3 TG, configured 65536 context, actual occupied context unverified. Do not label as 64K sustained. [Paperniuk's site](https://paperniuk.com/splash-m1/) documents older Qwen3.8 27B 4bit 44K prompt comparison: Splash 41.5 TG vs oMLX 19.8 and MTPLX 25.9 on same 64GB 32c M1 Max. These are older or community results, not post-cutoff releases.

## Sushi memory and distributed inference
New PRs [#1512](https://github.com/beamivalice/sushi/pull/1512) propose bounded warm allocation pool (384 MiB default) for off-ledger Mistral5 and Metal4 slot caps; [#1509](https://github.com/beamivalice/sushi/pull/1509) accounts Engram host RAM and vision cache in budget; [#1513](https://github.com/beamivalice/sushi/pull/1513) clears RAM, vision and parked prefix caches with busy guards; [#1510](https://github.com/beamivalice/sushi/pull/1510) chunks Hy4.1 vision and bounds memory planning. These are proposals, not verified Nano TG improvements. [#1507](https://github.com/beamivalice/sushi/pull/1507) addresses static TP RDMA reconnect and idle queue health. Do not assume Thunderbolt RDMA support on 2021 M1 Max; verify hardware/OS transport support separately.

## NVIDIA / AMD
[Strata #11729](https://github.com/Niko1221/Strata/pull/11729) opt-in fused DeepSeek V4.1 resident top-6 routing/grouping microbenchmark on L40: 34.609 to 9.578 microseconds, 540 synthetic comparisons passed; excludes gate projection and full model. No evidence of 5070 Ti or RX6800 gain; resident table requirement particularly important. No new exact-hardware sustained PP/TG measurements verified.

## Qwen4 / quantization
No corroborated new open weights for 27B, Flash, Air, Plus, 4B, Coder, Omni, 4.5 or 5 in scoped searches. [Community forecast tracker](https://github.com/lifeidle/qwen4-27b-flash-air-forecast) Dec25 recheck still reports only 35B-A3B/FP8; Dec21–27 remains rumor. No verified new quant quality equivalence or target revision.

## Collective / safety / career
[OpenClaw #233164](https://github.com/openclaw/openclaw/pull/233164) addresses race between background command completion and yielding-turn transcript cleanup; preserve valid command exit notices. [#233162](https://github.com/openclaw/openclaw/pull/233162) proposes stopping invalid-config restart loops using exit 78, developer Linux reproduction. [#233168](https://github.com/openclaw/openclaw/pull/233168) draft honors declared non-Claude Anthropic-compatible output limits; thinking counted within budget, full validation pending. [Qwen Code #22529](https://github.com/QwenLM/qwen-code/pull/22529) proposes guarding active work during desktop shutdown/update. Add fault-injection tests for simultaneous command exit/yield, invalid config restart caps and budget provenance. No newly verified METR or 80,000 Hours publication in scoped search.

## Priorities
Retain QFN IQ3_S 128K 425 PP/40 TG, 262K 400/35, Nano 128K 650/55 as targets. P0 control and replay tests; P1 Apple7 #203 ABBA and community OXIL vs Splash long-context reproduction; P1 Nano memory ledger and cache clearing; P2 RTX and RX fit tests. No owner benchmark executed, no inference code/config/automation modified. Search was scoped to public discovery and selected primary GitHub repositories, not exhaustive across every watchlist item. PRs are proposals unless release/merge verified.
