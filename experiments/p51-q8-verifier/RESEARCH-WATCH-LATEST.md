# Project 51 / RELAY — Dec 30 2026 21:00 EST

Window 01:25–02:00 UTC Dec 31. [Previous watch](./RESEARCH-WATCH-2026-12-30-2025.md) · [RELAY plan](./RESEARCH-WATCH-2026-12-26-1930.md)

## Nano on M1 Max 64 GB

The key update is a [second tester's report](https://github.com/paperniuk/splash/pull/181#issuecomment-8240677078) on open [Splash PR 181](https://github.com/paperniuk/splash/pull/181). Care-MJT tested stock UD-Q4_K_XL on a Mac Studio. Median of six cold requests per mode with reversed server order. Approximate input tokens/s computed from reported seconds.

| Input | GPU | GPU + ANE 68 blocks c7a76711 | GPU + ANE 60 blocks b6757291 |
|---|---|---|---|
| 5,842 | 8.55 s / 683 | 7.38 s / 792 | 7.85 s / 744 |
| 12,779 | 18.90 s / 676 | 16.47 s / 776 | 17.46 s / 732 |

The 68-block run saved 2.43 seconds at 12,779 tokens. The author intended 60 blocks to reduce memory pressure. On c7a76711 both modes exceeded the default GPU budget (57.4 GB requested vs 54.7 GB available). Tester raised iogpu.wired_limit_mb to 57344. No settings changed here. Outputs repeated within modes but diverged at token 52 on the shorter prompt between modes. Injected ANE failures recovered on GPU including after prefix reuse or restore with matched history.

The PR author's separate MXFP4-BF16 / INT8 KV / DFlash2 run achieved 605.5 → 662 PP at 12,779 tokens. The 366,464-position probe used tiled synthetic history and saw swap-outs in the mixer comparison. The isolated shortlist change improved decode 60.2 → 63.6 but total turn time rose 6.498 → 6.619 s. Keep it separate from real long prompts.

[Released Splash M1](https://paperniuk.com/splash-m1/) IQ3_XXS remains ~660 PP16K and ~70 TG per contributor. [OXIL README](https://github.com/zach0028/oxil) still reports 41.1 TG for IQ3_S. No matched IQ3_S prefill or occupied 512K result located. OXIL's 524,194-token retrieval runs used its own Q2.5 and Q3 formats.

## RELAY decision

Keep R0/R1 on matched llama.cpp CUDA → Metal, same GGUF and token IDs, MTP off. Compare fresh replay, local restore and migration with KV, positions and recurrent state checked. Add an independent local Splash baseline with real 16K/64K/128K prompts. For the Q4 workload above, an RTX path must beat 16.47 s including export, transport and import to beat the fastest reported cold prefill. For warm turns compare only new suffix work and time through the first correct tool call. Score tool arguments and task outcomes separately from token parity. Record pressure, swap and resident weights before each run. [Splash 902](https://github.com/incoai/splash/pull/902) proposes sampled resident bytes, which cannot establish wired memory.

Scoped PR and commit searches covered paperniuk/splash, incoai/splash, OXIL, MIST, Sushi, Strata, llama.cpp and mlx-lm. [Sushi 1704](https://github.com/beamivalice/sushi/pull/1704) addresses DeepSeek V4.1 regressions. No verified new Qwen4 27B or Flash weights surfaced in targeted web search. Community evidence only. No local hardware runs or runtime changes.
