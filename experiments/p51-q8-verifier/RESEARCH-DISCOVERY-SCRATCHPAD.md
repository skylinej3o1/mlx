# Project 51 discovery scratchpad — Dec03 19:52 EST

Original QFN GSQ XXS/S, independent M1 Max32GPU64×2; Windows5070Ti16/265F/64 DDR5-4800; RX6800 nonXT16/host16. [Strict watch](./RESEARCH-WATCH-2026-12-03-1952.md) · [Focused source/relay/skills gates](./SOURCE-MINI-QWEN4-RELAY-SKILLS-2026-12-03-1952.md). Window 2026-11-29T23:35:15.039Z → 2026-12-04T00:52:21.852Z. Score 3F+2N+3E+2A+I (judgment only).

| ID | Score (F,N,E,A,I) | Seed | Next gate |
|---|---|---|---|
| MINI-S-SOURCE | 33 (3,3,3,3,3) | Basalt #799 merged; Poly.8 direct GSQ | Explicit 3072 experts vs attention/head conversion, 32K owner fit/logits/heldout, no draft. |
| PC-PREFILL | 32 (3,3,3,3,2) | #943 #1003 status, #1208 #1186 #1248 | WDDM budget, 1-slot pool, HTTP vs bench, actual cold/cached. |
| P0-QUALITY | 33 (3,3,3,3,3) | #1010 #7526 #415 #7462 | Model identity, width/tier parity, finite actual stops, heldout task. |
| M1-KERNEL | 32 (3,3,3,3,2) | #1363 Apple7, Paperniuk #102/#113, DS4 #1377 | Same-source kernels, 128/259K real occupancy, no multiply or lower quant. |
| QWEN4 | 29 (3,3,2,3,2) | Transformers #51678 / llama #33626 / vLLM #71659 | Official weights+model card+license, no rumored specs as facts. |
| RELAY | 32 (3,3,3,3,2) | mlx-serve #1314 merged, TF #2648 open | HTTP identical pack/state manifest, corruption refusal, exact replay. |
| LONG-INPUT | 29 (3,3,2,3,2) | #364 actual1M ramp, Pi #12803 | Separate approximate ZHA vs external corpus map and actual logical window. |
| SKILL-DISTILL | 29 (3,3,2,3,2) | skill-distill #2, SkillOpt #512/510/506 | Teacher bounded traces + raw refs, frozen local student, validated holdout. |
| PACK-LORA | 28 (3,3,2,3,1) | Paperniuk #111, Unsloth #20313/14 | Zero/real adapter, original base and merged hash/logits, no training yet. |
| RDNA2/P40 | 28 (3,3,2,3,1) | #7731 #7759, Poly.9 | NonXT host16 fit, no V100/T10 proxy, no source downgrade. |
| HARNESS | 29 (3,3,2,3,2) | Pi compaction, OMP preserveData, Hermes skill namespaces, Linger | Single writer, context measured per model, exact effect ledger, locked skills. |

Keep historical targets and P69B12→B13 HIGH-only status; no owner runs, pin/CI/hardware/spend/download/schedule. 43 repos, 172+57 streams, 45 still saturated; bounded search. Previous scratch snapshot in parent commit.
