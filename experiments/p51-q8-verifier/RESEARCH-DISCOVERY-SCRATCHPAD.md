# Project 51 discovery scratchpad — Nov 28 07:36 EST
Fixed objective: original QFN GSQ IQ3_XXS minimum/S preferred, two independent M1 Max32GPU64; 5070Ti16 Basalt first; Relay, RX6800/P40 alternatives, exact-source Mini, quant/long-context/agent quality, deployable adapters. No runs/downloads/spend/changes to runtime without HIGH. Source: [strict watch](./RESEARCH-WATCH-2026-11-28-0736.md) cutoff 2026-11-28T12:36:03Z, scratchpad maintenance at this checkpoint (not cutoff); previous scratchpad preserved in parent f8b19c29. Score 3F+2N+3E+2A+I, heuristic only.

## Ranked active (12 max)
| ID / rank | Score F,N,E,A,I | Seed / open question | Next actions, status |
|---|---|---|---|
| M1-SOURCE | 28 (2,3,3,3,1) | [#7357](https://github.com/Niko1221/Strata/pull/7357) same GGUF S, 24GPU no-draft short; owner32? | Track merge and source artifact; ABBA long context parity proposal; HIGH required. |
| PC-P0 | 27 (2,3,3,2,2) | [#7368](https://github.com/Niko1221/Strata/pull/7368) independent SM120 FP16 isolate but 0.1.71 still crash | Track merged artifact and full FP16/FP8/SWA source, #7354/#7356; P0 block unsafe fast path. |
| BASE-POOL | 27 (2,2,3,3,2) | [#874](https://github.com/jesdga95/basalt/pull/874) 5080 replay +1.5%, #905 shared memory spill | Check release/pool positions, host RAM accounting, frozen baseline unchanged. |
| PACK-LORA | 24 (1,3,3,3,0) | [#20080](https://github.com/unslothai/unsloth/pull/20080) packed Mini now supported; true S fit/export? | Header/scale audit, sufficient GPU memory, save/reload/heldout; no run yet. |
| PC-SOURCE | 25 (2,2,3,3,0) | [#7337](https://github.com/Niko1221/Strata/pull/7337) exact S PP5×, [#7401](https://github.com/Niko1221/Strata/pull/7401) single-row TG+2–4% | Track both PRs, isolate, owner sm120 correctness after P0. |
| M1-AFFINE | 22 (1,2,3,3,0) | [mlx-serve #1363](https://github.com/ddalcu/mlx-serve/pull/1363) and Splash1.7.3-m1.1 | Source/quant controls, sample parity (#1350), no extrapolation to QFN; review release. |
| RELAY-P0 | 23 (1,2,3,3,1) | [TensorFold #2648](https://github.com/ashhart/TensorFold/pull/2648) five new defects, prior divergence; llama#27058 retraction | Require current compile & local compatible control, salt/reconnect/exactness; no transfer deployment. |
| CACHE-P0 | 22 (1,2,3,2,2) | [oMLX #5721](https://github.com/jundot/omlx/issues/5721) sorted gather differs across residency/P0 | Track deterministic fix, cold/warm/evicted; #5698 actual resident vs configured. |
| LINGER-P0 | 22 (1,2,2,3,3) | [#881](https://github.com/simplexai-labs/linger/issues/881) daily timeout/retry, #66840 prompt fix retracted | Actual artifact existence+restart, tool parser, permission/scope; no risky workflow. |
| AMD | 21 (1,2,2,3,2) | [#7335](https://github.com/Niko1221/Strata/pull/7335), #7108, [Poly #370](https://github.com/simplexai-labs/PolyStrata/pull/370) | gfx1030 package, nonXT exact S/host16, no hardware assumption. |
| RAON | 19 (1,2,2,3,0) | [KRAFTON](https://huggingface.co/KRAFTON/Raon-1-mini), 28.8B/4.3B, 256K NVFP4 claim | Pin artifacts, tool-capable server and M1/RX/5070 fit, work policy; older rediscovery. |
| ADAPTER-HARNESS | 19 (1,2,2,3,0) | [Pi adapter](https://huggingface.co/harness-hub/Qwen3.8-27B-pi-adapted), Tess previous watch | Keep heldout harness tasks, merge/save and base hash, time-to-success vs tokens. |

## Deprioritized/closed
- Pure prompt fix OpenCode Mini: rescinded Nov28, reopen on fresh-session raw parser proof.
- Relay hybrid-corruption diagnosis: retracted, old unsupported Prism binary; reopen only compatible build/no-handoff control.
- Packed LoRA “Inkling unsupported”: superseded; test exact quant+export.
- QFN STQ/Gyro alternatives: calibration metrics/tuned task scores not source equivalence, reopen matched tasks and long memory.
- Flash-Next Q2 speed, ERNIE280B preview, M5/M4 DFlash2: wrong quant/hardware/fit; reopen matching evidence.
- P69B13 remains next not reopened; P69B12 promoted, no new match.

## Next exploration turn (3)
1. Source S M1 typed PR merge, exact source/actual prompt lengths and independent match; preserve source and baseline.
2. Blackwell P0 #7368 full model and exact source tests, Basalt release #874 + #905 host spill, #7337/#7401 isolated dispatch.
3. Packed LoRA #20080 exact source header/export and available memory; monitor Relay five blockers/agent privacy in mandatory Lane A.

## Source map growth
[KRAFTON Raon artifacts](https://huggingface.co/KRAFTON/Raon-1-mini), [fork](https://github.com/krafton-ai/llama.cpp), [HF harness research](https://huggingface.co/blog/harness-adapters-at-scale), [Pi model](https://huggingface.co/harness-hub/Qwen3.8-27B-pi-adapted), [Signal2 Gyro](https://huggingface.co/agentionai/Signal-2-Flash-Next-Gyro-GGUF). 
## Discovery debt
HF direct history inaccessible; exact source hash/component bit allocation and sensitivity/calibration corpus; Apple7 exact long actual resident vs configured; Blackwell full-model FP8/SWA overflow; gfx1030 packaging/owner nonXT/host16; exact S adapter full fit/export; realistic multilingual tool and citation hidden tests; recurrent handoff compatibility and tenant isolation; missing non-English releases/unknown newer source forks. Scan bounds documented in watch. No numeric target changes.
