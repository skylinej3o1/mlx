## Dec05 2026 10:14 EST — official Qwen4 challenger and bounded release sweep

[Watch](./RESEARCH-WATCH-2026-12-05-1014.md) · [Challenger plan](./QWEN4-LAUNCH-M1-CHALLENGER-2026-12-05.md). Official Q4 35B-A3B Apache2 native1M released Dec4 UTC, AA25 vs QFN28. Paperniuk1.7.6-m1 short MLX4 DFlash2 116.4/166.8/205.8 TG 1/2/4, UD-Q4KM112.9/143.2/195.9; greedy off400, not deep. oMLX0.8.5 M1Max64 oQ6h 64K707/43.1 peak49.7GB; Sushi1.9.2 trained loop T2 selected10/10 vs6/10 M5U, M1Max32 short46.7–54.4 TG. Basalt #1263 merged posttag Q4 NVFP4, #1406 16GB tail fix, #1410 shared-prefix parked sessions, #1420 same GPU WDDM open. Poly.10 BasinKV approximate, Strata .28 RX6000 fix, no owner fit. mlx-serve26.12.1/.2 peer HTTP/TP, no full CUDA→M1 relay. SkillOpt #516 holdout leakage open. Original QFN/S Mini plans, targets, HIGH gate unchanged. Coverage bounded, no owner actions.

## Dec03 2026 19:52 EST — original Mini S conversion merged, Apple7 kernel evidence, Qwen4 schema and relay

[Strict watch](./RESEARCH-WATCH-2026-12-03-1952.md) · [Focused source/relay/skills gates](./SOURCE-MINI-QWEN4-RELAY-SKILLS-2026-12-03-1952.md). Window 2026-11-29T23:35:15.039Z → 2026-12-04T00:52:21.852Z. Basalt #799 merged main after v0.6.2: original ISTA Mini S derived 11.95GiB, all3072 expert blobs byte exact, 165 attention tensors Q8 rerounded and head BF16, no draft; Windows5090 actual115575 PP~9803/TG146–149 peak18563MiB; exact entire source representation not proven, 5070Ti16 32K gate unrun, source fidelity conditional. #1003 #874 fixed/reporter verified5080 pool-on32/128K, #943 closed nonrepro WDDM suspected (default pool4686 vs prior805), #1010 native v0.6.1 3/3 correct task but DFlash2 0/3 fully correct, seeded single-turn62/62 parity doesn't settle agent quality. #1186 Windows5060Ti -13.8% observational PP, #1208 WDDM D2H -25% proposed, #1248 main QFN shared serve -28% vs same one-shot, #1183 hot idle150K evicted by341 tokens. Poly.8 S 4090D24 24K4202PP/257TG peak15.1GiB, M5U156TG drafted vs84.6 plain; poly.9 DXGI+RDNA packages, #415 cross-model wrong token cache P0. Strata .24/.25 FP8 defaults/change output, 128K default and disk cache, #7739 5070Ti slowdown, #7740 HTTP cold crash, #7526 follow-up tiling reverses EOS, common L2 numeric drift but not sole causal swap; #7437/#7462/#7463 open. Paperniuk1.7.4/1.7.5-m1 cache/agent fixes, direct M1 16K dense27B PP140→180, 1.7.5 Mini UD-Q4_K_M short54.3/74.4/92.4 drafted 1/2/4, not QFN GSQ. DS4 #1377 same M1 Max32GPU64 Linux Vulkan Q2 2K379/35.9 vs274/26 (open), not original source nor long. mlx-serve #1363 merged M1Max32 affine3 Mini no draft 5K37→44.4,22K33.4→39.3; #1355 stochastic fixes #1350/#1449 main not release. #1314 merged same-pack HTTP/TB5 relay, M1 HTTP only, final review caveats; TF #2648 open correctness fail. Qwen4 Transformers/llama.cpp/OpenVINO/TensorFold schema merged, vLLM draft, no verified small official weights. RDNA2 #7731 RX6800XT release/tuned rocBLAS faster PP, not nonXT host16; #7759 mobile 60GiB. Poly #364 older actual1.024M approximate ZHA K8V4 ramp not full attention, external RLM separate. Skill-distill #2 open teacher bounded traces & OpenCode three trials; SkillOpt #512/510/506 harness gates; Hermes distinct skill strategies, Pi compaction hidden/context-switch counters, OMP preserveData. Unsloth #20313/14 merged CPU export fixes; Paperniuk #111 LoRA open. Historical owner S/XXS targets and quality floor unchanged, no local certification; P69B12 remains B13 HIGH only. No runtime/pins/CI/download/spend/job.


## Nov29 2026 18:35 EST — native Mini agent session, spec-quality P0, prefill segmentation and RDNA2

[Strict watch](./RESEARCH-WATCH-2026-11-29-1835.md) · [Quality/admission gates](./INKLING-DRAFT-QUALITY-PREFILL-INTEGRITY-2026-11-29-1835.md). Window 2026-11-29T15:53:32.315Z → 2026-11-29T23:35:15.039Z. Current-day xyehya report RTX5080/360W/285K/DDR5-7200 Fedora native mixed/Q8 trunk DFlash2 19.6GB INT8 spec8, actual222K MiniSQL 125 requests 215 live/220 replay TG 83/83 tests, 239K cold PP5090/TG131; short structured491 not task speed. #972/973/974/945 open, no original S or Windows validation. Basalt #1010 same native 5090 Windows v0.6.0 10 turns/25713 vs v0.5.6 4/14750 +62% wall, spec0 partly recovers but JS error remains. #943 Windows regression nonrepro Linux, #1003 loan blocks KV growth at8K, #996 one-slot pool-off forbidden in main095740eb (PR closed unmerged). #779/#783 merged +1.2/+1.1% separate equal-window Mini gains. #675 QFN NVFP4 KV merged lossy .07304 KLD vs.06171 INT8, configured262K short prompt slower despite +587 experts; no KV downgrade. #1011 hidden LoopCD marginal quality/token reduction, default off. Strata #7526 cold464 IDs differing prefill segmentation early EOS even matched tier; P0, #7527 planned-vs-loaded drafter mismatch, #7437/#7462/#7463 remain. #7519 dual6900XT QFN S W8A8 PP32K1923→2303 opt-in, not RX6800 host16; #7528 M3Max64 Mini SQ20 no-draft40.8→55.4 TG and10K PP800→924, 39-patch old base not M1/original. Splash #103 M1Max24GPU64 actual176K IQ4NL PP271.4 peak23.1GB; 32GPU earlier 5–6% AMX timing, not QFN. #897 cache restore latency/writes trade, #108 still open, DS4 primary. mlx-serve #1396 M5U8bit actual256K no draft+8.7%, draft flat; #1397 PLE recheck and #1349 per-model YaRN open. oMLX #5773 preflight unknown not fit, #5776 grammar disables MTP, #5721 shape/placement changes bits. TensorFold #5610 updated M3U62TG EXL3, #5435 M5U overlap+21% no draft, #5632 merged TFQ5 alternative. capy .7/.8 dual GPU release, NInfer .8 WDDM docs not fixed; #562 short4080S TG116.6→304.8 other quant draft. Betelgeuse v.8 older actual median48.42 vs43.99 RTX3060 oracle, no Windows. Unsloth #20313/14 export silent base P0, #20332 GRPO KL bug merged, Zoo3010 T4 different model. SkillOpt #500–503 evaluator parsing, OMP #16507 real skill injection, OpenCode #67166 occupancy vs cumulative, Pi renamed canonical scanned, Linger #912/914 security/lock fixes main not tag. Meta² prior paper as task-local harness idea. No verified smaller Qwen4 weights, no owner runs; bounded Hermes pages. All targets held, P69B12 promoted/B13 not reopened, HIGH only.

## Nov29 2026 10:53 EST — long input, skill distillation, Basalt regression, EXL3 and cache P0

[Strict watch](./RESEARCH-WATCH-2026-11-29-1053.md) · [Long input / skill design](./LONG-INPUT-SKILL-DISTILL-2026-11-29-1053.md). Window 2026-11-28T22:31:58.286Z → 2026-11-29T15:53:32.315Z. Splash #895 M5Pro48 SSD-streamed112GB QFN actual233K DFlash2 minTG32.7→39.2, I/O91%, wasted prefetch63–66%; QSA/PLE/bypass marginal, no M1 source speed inference. #894 uncontrolled memory rise160→470GB, #893 actual101K vs configured1M. Sushi #142/#143/#160/#162 merged ledger/thread/resume/budget; no owner release. mlx-serve #1363 M1Max32 converted Mini 5K37.3→44.5 and22K33.4→39.3, no draft, not GSQ; #1350 merged Gumbel, #1355 unresolved. #1382 external draft silently unused. oMLX #5767 memory backing retention, #5763 turboquant restore invalid. Basalt #943 5070Ti16 different host UD-IQ3_XXS actual133205 v0.6.0 PP777–805 vs v0.5.7 4543–4759, pool bench rescue not serving; freeze original S control. #982 RTX5080/64DDR4 EXL3 3.18/3.68 KLD .09678/.06239 vs GSQ S .14846, PP2947/2932 vs3900, TG83/68 vs92 conversational, not Windows/source matched. Strata #7337 extra stage original Mini S 32K+23.5% RTX3090; #7463 Windows draft off, #7462 RDNA2 cached NaN HTTP200. nasone EXL3 released dual7900XTX and RDNA3/4, not gfx1030. TensorFold #5610 open Mini EXL3 M3U/M5U real results, no M1 or same source. Unsloth #20230 actual Colab T4 13.965GB reserved short QLoRA, not free tier guarantee. Skill-distill/SkillOpt frozen local targets, objective heldout/hash gate, SkillOpt #494/495/496/498 adapter/gate bugs. RLM external corpus and exact retrieval can exceed active context, QFN official YaRN1M but no engine/physical owner fit verified. Compaction raw store+checkpoint, no exact full attention claim. OMP, Hermes, OpenCode and Linger actual artifact/resume + permission gates. No official small Qwen4 weights verified. P69B12 promoted/B13 not reopened, HIGH only, all owner targets unchanged. Bounded sweep: saturated streams and renamed Pi caveat in watch. No jobs authorized.

## Nov28 2026 17:31 EST — QSA/KV omission P0, Apple7 Splash port and 16GB Mini feasibility

[Strict watch](./RESEARCH-WATCH-2026-11-28-1731.md) · [Focused gates](./INKLING-16GB-QSA-STREAMING-2026-11-28-1731.md). Window 2026-11-28T15:34:55.406Z → 2026-11-28T22:31:58.286Z; parent c143461ec5f196302da73175eed9af757fafdbba. FRESH OPEN paperniuk #108 M1 Max32GB Qwen27B 16K PP140.2→180.5, Mini four stream75→79.2, no original long QFN. DS4 #1372 separate native Mini Metal on M3U256 pre-rebase TG62 vs35.2 short and actual290K PP302 vs94, 8-stream DS4 loses, no source S/draft/vision/final-head runs. MLX-LM #2112 indexed QSA 128K occupied append2048 4.02x M3U/2.75x M5U affine4 512GB, KLD.0104 and96.7% top1, not exact/cold PP or DS4 multiplier. QSA4096 separate recall hypothesis, no public patch verified. Strata #7437 selected KV union overflows silently 53/53@4K,2/8@8K;0/29@16K,0/77@32K not universal safety; #7440 device mismatch can force4K. Guard/split/refuse before attention, no resident shrink or QSA widening by default. Sushi #143 M1/M2 grant512→384 QSA launch P0, #142 ledger overflow. Basalt #934 open 5070Ti16 14.47GiB native converted NVFP4 all24 resident PP2K10222 vs6950, plain176.7 vs121, draft235.9 vs136.1; changed weights and arena, actual long KV/task unknown. #930 spill order preserves mixed weights claimed but wrong visit geometry in body, verify official48 visits; #825 DSpark −316MiB merged; #702 NVFP4 KV higher KLD, keep INT8. #927 PLE cold exact micro not whole-engine; #7368 SM120 FP16 unresolved, #7357/#7337 source exact open, #7388 draft acceptance zero long. oMLX #5744 padded side request unpriced, MLX-LM #2120 retention; TensorFold/NInfer/AMD/adapter/agent gates in watch. Linger dev65 avoids missing optional draft but #881 daily P0 and #904 download issue persist. Original S .basalt v2 32K one slot INT8 spec1/no draft frozen. Keep DS4 source XXS minimum/S preferred, owner historical PP278/TG34.2@128K and258/31.7@259K; aspiration425/40 and400/35, speculative forecasts unchanged; P69B12 promoted/P69B13 not reopened, HIGH only. No hardware/download/CI/pin/spend/schedule changes.

## Nov28 2026 — focused Reddit QFN quant mining (not a new strict cutoff)

[Focused evidence note](./QFN-QUANT-COMMUNITY-EVIDENCE-2026-11-28.md) from user-linked [thread](https://www.reddit.com/r/LocalLLaMA/comments/1y55vx5/which_qfn_quant_are_you_using_right_now/). Multiple qualitative UD-IQ4_XS/UD-Q4_K_XL tool/verbosity improvements over GSQ S but larger backbone (~60.42/76.87GiB vs51.05); size-matched GSQ S versus UD-IQ3_XXS 83.6GB equal PLE hash/format, 93/108 vs91/108 unresolved, JSON64 strict37/43 but lenient43/43; PPL4.4632/4.3219, 128K no-draft 52.63/54.36 within margin, MTP speeds void residency. GSQ XXS versus UD-IQ2_XS 75.8GB first floor-size alternative. QSA developer 4096 vs2048 retrieval hypothesis, actual official indexer_budget2048 compression4, fork latest Nov21 no public patch verified; bound/PP/TG/long recall and draft/cache identity tests. EXL3 SC2.68 author's KLD.0249 vs GSQ XXS.0529 but single cross-engine tests and 98.4GB total/51.8GB engram, plain4.05 ≠ SC; RDNA4 Radiance113.3GiB wrong owner. Older linked 5070Ti16+64GB DDR4 Strata0.1.41 original S filenames actual230K 442-step13h, 256K configured one slot 81.9 vs69.8 calibration KV stream/full, dual256K OOM under58GiB and host freeze unrestricted; owner is different CPU/OS, no guaranteed quality or throughput. Older gfx1031 6700XT64 abliterated XXS SELECT_SIMT actual127K PP654.5→710.6 one run, shared stream/persist short38→42.1 TG; mixed gfx1030/1102 ROCm matching library loader fix on Q2 below floor. Track same-byte task quality, QSA 4096 and one-slot memory/latency. All existing watch cutoff/targets/quality floor/Basalt freeze and permission unchanged, no owner runs.

## Nov28 2026 10:34 EST — Paperniuk Splash vs DS4, cache release, PC memory and drafter P0

[Watch](./RESEARCH-WATCH-2026-11-28-1034.md) · [Focused runtime comparison](./PAPERNIUK-SPLASH-VS-DS4-2026-11-28-1034.md). Window 2026-11-28T12:36:03Z→2026-11-28T15:34:55.406Z, expected parent 7798deeaa8deb2ab5ceacbe5249fbb7efe96d7ee; previous dated/LATEST blob b64551825f0cb9b95e5da9fe8fca07fb77b07f0b. DS4/dstar1.4 remains exact-source QFN primary on independent M1Max32/64, historical original XXS PP278/TG34.2@128K and258/31.7@259K,56.6–57GiB. Splash1.7.3-m1.1 short Q2_0 81/102 dual aggregate below floor, #47 rediscovered original S M1Ultra48GPU128 131K626.8/35.69 and192K625.2/33.98 (not owner; 262K init timeout), #63 mixed XXS M1Max idle/spill variance. Upstream 1.7.4 fresh M6 Mini re-prefill481K→5K, cache93.3→99.1%, M5 triple262K528K→14K; no M1 release and known nondeterminism. #107 OPEN Mini LoopCD M1Max64 UD-Q4_K_XL draft off58.1→50.6, upstream short-budget rescues not correctness promotion; coda dual-draft alternative distinct. llama#33091 P0 source DSpark w1 padded + required w2 absent, #7388 source S DFlash2 missing fuse_weight; #33256 OPEN L4 -cmoe IQ4_NL buffer6736.56→787.86MiB ub512, PPL same, PP−5%. Basalt0.6.0 #874 pool release; #876 posttag multi-token IQ3 CPU Zen5 micro2.8–4.16× not owner, #672 what-fits later main. #7404 derivative Swift Hadamard short faster/medium slower, INT8 held. #7357/#7368 OPEN. TensorFold#5032 merged Metal DFlash2 snapshot with apple_m1 tests not actual Relay; #2648 prior P0. Unsloth#20150 merged Q(W+sBA) small dense fake-int4 export KLD .245→.0007, #2944 packed expert graph breaks17→0 tiny B200, #20157 prepacked/3D coverage gap. Linger#885 closed UNMERGED source still300s and counts instructions, daily artifact gate; Hermes recursive profile privacy P0. No owner test or exact new target, no P69B13 reopening, frozen Basalt unchanged.

## Nov28 2026 07:36 EST — source-preserving Mini Metal, Blackwell P0 and packed LoRA

[Watch](./RESEARCH-WATCH-2026-11-28-0736.md) · [Focused note](./INKLING-SOURCE-KERNELS-PACKED-LORA-2026-11-28-0736.md). Window `2026-11-27T23:40:33Z→2026-11-28T12:36:03Z`, expected parent `f8b19c292d232516c995b43e9fa145971eec14db`. Prior dated/LATEST identical blob `1ee5b413f858380c558ec9b8f38c86dc13327739`. Strata #7357 OPEN original ISTA Mini S M1 Max24GPU64 4K no-draft PP175/206→271/303 TG10.4/12.1→22.0/22.1, typed GGUF constant40 same sum and seven text equal; forced M5 differs2/5. Not owner32 nor QFN nor long context. mlx-serve #1363 affine3 M1Max32GB 5K37.3→44.5, 22K33.4→39.3; Splash1.7.3-m1.1 merged #98/99 actual UD-Q4_K_M+DFlash2 short53.3→62.2, not source. Strata #7368 P0 SM120 FP16 accumulation overflow 55K, independent PRO4000 kernel corrected through131K but feed0.1.71 still crash; #7354 unsupported COMPACT, #7356 related FA2, #7401 exact S3060 short TG42.5→44.4, #7337 remains source CUDA prefill prior. Basalt #874 MERGED full one-slot pool+rebalance+CPU ring, actual5080 NVFP4 INT8 spec8 113-request replay +1.5% vs prior, all complete; #905 host64 SSD spill. Frozen first QFN S .basalt v2 32K spec1 no draft unchanged. Unsloth #20080 MERGED supersedes previous no packed Inkling: Mini+Small layout/scales and FP32; Mini UD-Q4_K_XL rank8 27.2GB peak, export/save untested, no owner16. #20091 4B optimization only. oMLX #5698 actual QFN residency262K M3Ultra104.1GB; #5721 sorted gather greedy residency sensitivity. TensorFold #2648 five blockers plus earlier mismatch; llama.cpp #27058 hybrid corruption claim retracted old unsupported Prism runtime. Linger #881 silent daily timeout, OpenCode #66840 prompt workaround retracted; privacy/permissions remain P0. Rediscovered Korean Raon1 mini and Pi harness LoRA, Signal2 Gyro only separate candidates. No direct new exact QFN owner long result; numeric targets HOLD; P69B12 promoted, B13 next not reopened. No experiments authorized or executed.

## Nov27 2026 18:40 EST — source-quant prefill, posttraining and persistence sweep

[Watch](./RESEARCH-WATCH-2026-11-27-1840.md) · [Focused note](./INKLING-GSQ-PREFILL-TESS-AGENT-CACHE-2026-11-27-1840.md). Latest documented cutoff `2026-11-27T23:40:33Z` (18:40:33 EST), prior `2026-11-27T19:26:41Z`, expected parent `3b2588f0355cb39315e757d3d92226c739689d84`. Prior dated/LATEST identical blob332379b949a2c83e463e7f2ab1ee1090f8df7a0e. Strata #7337 OPEN source S RTX3090 2K PP512.4→2588, 4K483→2274, no decode claim, 29/30 both agent tool jobs3.67× faster, sm120 only compile. #7335 OPEN RDNA2 same gfx1030 6900XT16/host62 SQ15 PP264.5→765.5/1048.1, after64K DFlash38–42TG, rocBLAS packaging missing; no exact RX6800 host16 source S validation. Tess Mini attention/unembed rank32 26.1M trainable, 46.9M tokens via Tinker, author 42/51 SWE hard and338/503 LongBench, base published unpaired, CLI25/40 Hermes11/20 at1; native20.2GB GGUF17.6 cannot fully reside16GB. Unsloth #20022/#20007 merged packed LoRA but explicitly no Inkling tensor map; full optimizer auto-fit not free-tier proof. #1355 open 13 failed tool calls with native stochastic DSpark vs0 off, #1350 open Gumbel fix; #7346 opt-in SSD stream avoids full host copy, #1418 vLLM Metal merged wrong-quant isolation, #70445 CUDA open, #33198 loop caches distinct. Paperniuk #98 same M1Max microbench affine/shared gains row1 only; Basalt #862 near279K peer regression not owner; 6035661ec new chat teacher forced quality suite. Linger #809/#812 local ASR merged main, #877/#526 open, stable unchanged. NInfer Qwen4 dense synthetic not real. P69B12/B13, independent Macs, source floor and targets, frozen .basalt v2 32K one slot INT8 spec1 unchanged. No execution/download/training/runtime/CI changes.

## Nov27 2026 14:26 EST — comprehensive sweep, Linger orchestration and exact-source quality controls

[Watch](./RESEARCH-WATCH-2026-11-27-1426.md) · [Focused Linger/Inkling note](./LINGER-PERSONAL-AGENT-AND-INKLING-2026-11-27-1426.md). Latest documented cutoff `2026-11-27T19:26:41Z` (14:26:41 EST), prior `2026-11-27T10:47:48Z`, expected parent `b6e213e2f2e594e960958ab6f20f71ea2f73963d`. Prior LATEST/dated identical blob `78f944be28ffef645e9b9717f1229ee1dc424ce5`. Documentation only. Linger newly monitored simplexai-labs/linger main936e404f, one source per Computer, Pi local/BYOK candidate, background requests and separate application/native/inference persistence; planner IQ2_XS violates floor; no sandbox, work-data or public-network permission; isolated proposed ladder in focus. Stable0.1.11 and main fixes #859/860/861 distinct; #864/866/872/856 unresolved. Strata0.2.23/.1.70 Inkling original S selector, #7316 OPEN 3072 original experts and no gfx1030 proof; #7321 finish_length drops tool risk. #7322 QFN raw S690/800 vsXXS335/400, +2.5pp not conclusive and chronology/revision issues; separate Swift .NET app9/12 vs6/12, no universal quality claim. Basalt #808 merged shared pool regresses 16GB5080 one slot -24.3% TG and9102 actual pool, #822 same Ti autoplace memory discrepancy, #839 graft merged but #799 conversion open and #629 typed boolean open. Kapitsa #1437/#1432/#1391 closed unmerged, Apple #98/99 revised still OPEN, #104–106 OPEN native M1Pro. oMLX #5658 real owner-class hardware but below-floor quant and 97K gains mixed, #5707 offload slow. Relay vLLM foreign-KV hash isolation P0; no actual handoff. Unsloth Mini full tuning memory/optimizer caveat. NariQ RDNA3 not RDNA2, no BF16 proof; future weights unverified. Preserve all previous evidence, hardware limits, frozen Basalt32K spec1, QFN S preferred/XXS floor, PP/TG targets, two independent worker default and P69B12/B13. No deployment/benchmark/training.

## Nov27 2026 05:47 EST — strict sweep and prioritized cache-quality controls

[Watch](./RESEARCH-WATCH-2026-11-27-0547.md) · [focused note](./M1-INKLING-5070TI-CACHE-CORRECTNESS-2026-11-27-0547.md). Latest documented cutoff `2026-11-27T10:47:48Z` (Nov27 05:47:48 EST), prior `2026-11-27T03:16:40Z`, expected parent `94f9f2377f461267e5b82bde3f3b6d6da107f253`. Prior dated/LATEST verified equal. Native Mini M1Max64 #1437 OPEN strong 8–84K controlled improvements but strict Q8/upstream and multi-turn parity fail. Splash #93/#100/#94 merged branch only, #98/#99/#102/#103 open with correctness blockers. Strata same RTX5070Ti16 Windows Inkling SQ-10 FP8 resident90K TG26.1→61.9, source S not tested; QFN MTP4 task success21/21→19/21, no crash3h45, no frozen trial change. oMLX #5691 long expert leak and Kapitsa #1432 identity collision pending, not proven fixed. NInfer dense203K host paging Linux only. Basalt source S conversion #799 OPEN no drafts, language11.43GB separate .64GB projector; #629 typed unresolved. Relay estimates conditional, no full handoff; independent Macs default. RX6800 RDNA2 constraints preserved. Unsloth adapter/training fixes not Mini trainability proof; Qwen4 no confirmed open weights. P69B12 certified / P69B13 profiling only, all locks unchanged. Documentation-only.

## Nov26 2026 22:16 EST — strict cutoff and prioritized validity gates

[Watch](./RESEARCH-WATCH-2026-11-26-2216.md) · [focused note](./M1-INKLING-QUEUE-DSPINE-RELAY-2026-11-26-2216.md). Latest documented cutoff `2026-11-27T03:16:40Z` (Nov26 22:16:40 EST), prior `2026-11-27T00:22:50Z`, expected parent `4159490208a98f1efcd9439da791b39195c2f2df`. Fresh release mlx-serve v26.11.4 claimed old Apple speedup; old-M1 #1308 minutes queueing rather than slow decode (no scheduler fix shown). TensorFold #4917 native Metal DFlash2 merge, short fixture only. Basalt #824/#825 OPEN stochastic acceptance/VRAM reclaim; #821 5090 not 16GB; #629 remains unresolved. Strata #7188 prefill cap regression, #7285 expert pool stall; #7044 SSD restart and #6984 terminal stop examples. ninfer-all #489 exact GPU dense host embeddings, capacity not occupied long context, WDDM caveat. DSpine request only, not QFN. Relay #69819 layout descriptors and recurrent identity gates; no full owner transfer. Unsloth #19805 new grouped MoE LoRA implementation not Inkling validation, native trainable Mini separate from quant. RDNA2 no owner result; Qwen4 no verified local weights. P69B12/P69B13 unchanged. All source floor, baseline, targets and runtime/hardware locks unchanged; documentation only.

## Nov26 2026 19:22 EST — research cutoff and revised gates

[Watch](./RESEARCH-WATCH-2026-11-26-1922.md) · [focused note](./M1-INKLING-AMX-RELAY-RDNA2-2026-11-26-1922.md). Latest documented cutoff `2026-11-27T00:22:50Z` (Nov26 19:22:50 EST), prior `2026-11-26T16:53:30Z`, expected parent `538c38b4277e1cd1b5ef57f2cf82670a49cda913`. New independent #102/#103 Apple7 32-core optimization evidence and native Inkling #1437 M1Max64 TG39.3/PP325 at84K, no matched source S or QFN, no approved runtime adoption. Exact source S HIP #33150 repeated-token concurrency failure; source quality not inherently indicted; single slot first, then isolation/correctness. ISTA evaluation guide pre-cutoff rediscovered, no raw run proof. Basalt #763 historical merge status corrected, #799 not merged; #812 thinking cap and typed #629 open. #5686 admitted vs resident cache discrepancy and #1343 canceled SSD export reinforce durable checkpoint. Relay #67064 merged recurrent-cut approach for future protocol; no full transfer proof. RDNA2 #33116 closed-unmerged, no owner exact source. Hold targets and frozen first experiment. Documentation-only, no installs/code/CI/config/model downloads/benchmarks.

## Nov26 2026 11:53 EST — official ISTA Inkling IQ3_S, Basalt mixed conversion and persistent agent fixes

[Watch](./RESEARCH-WATCH-2026-11-26-1153.md) · [focused note](./INKLING-ISTA-RELEASE-M1-AGENT-2026-11-26-1153.md). Window `2026-11-26T06:28:41Z→2026-11-26T16:53:30Z`. FRESH original ISTA Inkling GSQ IQ3_S 11.43GB / 10.50GB GPU weights, 99.2% published native task-average recovery at xhigh (LCB79.05 vs79.62), not long-agent certification; choose S over XXS10.61GB. Basalt #799 OPEN original experts 3072/3072 exact, attention rerounded Q8, head BF16, 11.95GiB converted incl vision, RTX5090 configured150K peak18,563MiB vs native26,430MiB; no draft or owner result. Native MX8 stays packaged comparator; source GSQ S separate priority challenger. oMLX0.8.4 shipped M5Ultra 128K2x TG, old Apple fixes, no M1 equivalent claim. Paperniuk #102 OPEN IQ4_NL M1Max24 expert row1 -37%, 4K GPU step -9.7%, one-row digest differs; relevant to 21/24 official S down tensors only. Nari #10 5070Ti Windows dense3bpw ~45TG at50K and PP1000–1100 user report. QFN #5642 cache issue resolved 100-byte SSD size mistake, #1432 open QFN Q4 M1Ultra SSD64K restart143→0.5s, #1291 SWA tail and #1329 malformed tool args main fixes, #2996 strict state file consumption merged. RDNA2 #7240 RX6600M8/host16 W2 stage -57%, full TG+1–6%, not owner. No verified original-QFN M1 occupied128/259K, owner full Relay, or Qwen4 weights. Preserve frozen QFN first, quality floor, M1 targets and two independent workers; docs only.

## Nov26 2026 01:28 EST — Apple7 Inkling agent turns, DFlash2 challenger, Relay identity, RDNA2

[Strict watch](./RESEARCH-WATCH-2026-11-26-0128.md) · [focused note](./M1-AGENT-INKLING-RELAY-RDNA2-2026-11-26-0128.md). Window `2026-11-25T17:26:08Z→2026-11-26T06:28:41Z`. FRESH oMLX #5632 **merged** M1Pro16-core oQ3e 3-bit affine cached suffix TTFT ~1.45–1.52x, identical logits; M1Max/QFN GGUF not measured. Paperniuk #99 OPEN actual M1Max32 4K Inkling UDQ4KM DFlash2 step -6–10% stacked #98, 7234 PP ~531→579; independent #98 M1Pro14 one lane37→42. Basalt #763 OPEN embedded DFlash2 PRO5000 72GB no spill mixed workload results, constant draft KV; #349 5070Ti16 draft displaces experts and may not gain; native MX8 remains default. Basalt #723/#724/#700/#703/#730 merged source only; frozen original GSQ IQ3S no draft trial unchanged. Poly.5 actual RDNA2 RX6600 #289 corrected PP 1.36–1.57x old baseline, host32 not owner16. NariQ #9 Vulkan OPEN RDNA4 3bit, 416 ops, no gfx1030 test. Splash #862 source IQ3S malformed tools corrected by structured history, mlx-serve #1329 silently empty args unresolved. Peer HTTP/TB5 warm-state transfer #1314 and KVarN format request #209 design leads, not full cross-engine Relay nor M1 TB4 RDMA. No new source QFN occupied M1 128/259K; preserve GSQ XXS floor, IQ3S preferred, spring targets HOLD, separate two M1Max64 agents. Qwen4 official smaller weights not found. Docs only.

## Nov25 2026 12:26 EST — M1 kernel split, same-5070Ti comparison, shipped RDNA2

[Strict watch](./RESEARCH-WATCH-2026-11-25-1226.md) · [focused note](./M1-KERNEL-5070TI-PAIR-RDNA2-2026-11-25-1226.md). Window `2026-11-25T11:40:41Z→2026-11-25T17:26:08Z`. FRESH [Paperniuk #98](https://github.com/paperniuk/splash/pull/98) OPEN actual M1Max32-core UDQ4KM 4K DFlash2 fixed GPU step -7.9–8.5% vs released1.7.3, prefill same; #95 closed as planned, two tile optimizations already shipped. FRESH Basalt #721/#722 merged same5070Ti16/14600KF/184GiB Linux NVFP4 INT8 Inkling/QFN PP16K4942/4809,64K4115/5047, conv142.6/95.5TG; not source GSQ or owner. #705/#706/#709/#713/#707/#714/#715 merged source not0.5.7 binary; #724 5080 wide prompt +16%63K but total replay reads -3.4%; #723 mixed acceptance. PolyStrata poly.5 released RDNA2 dot4, no actual RX6800 nonXT/16GB host test; Nari #8 RDNA4 PP898→1357/TG32.55→32.78 short, not M1. Splash #856 host pressure gap, Strata #7167 rebased live tests pending, ds4 #1368 stale disk ladder independent agent evidence. Qwen official sources no smaller authenticated Qwen4 weights. No qualifying source GSQ M1 long-context, full Relay or owner forecast change. Frozen trial unchanged, docs only.

## Nov25 2026 06:40 EST — Splash1.7.3-m1 released, real 100K cache and NariQ follow-up

[Strict watch](./RESEARCH-WATCH-2026-11-25-0640.md) · [focused note](./M1-SPLASH-173-AGENT-CACHE-NARIQ-2026-11-25-0640.md). Window `2026-11-25T08:40:37Z→2026-11-25T11:40:41Z`. FRESH [Splash1.7.3-m1](https://github.com/paperniuk/splash/releases/tag/1.7.3-m1) released10:10Z, #86 merged, actual M1Max64 UDQ4KM DFlash2 short aggregate51/69/88TG at1/2/4 requests, vision and long-conversation upstream fix. #95 author requested separate kernel PRs against 1.7.3, whole alternate target not selected; previous90.5 codeTG not released. Actual dense27B short unchanged, QFN Q2_0 (below floor) single75.5→81.9. UPDATED oMLX #5631 108 turns100K M4Pro hot14.7→5.33GB, TTFT3.3→3.2s, edits1.26–1.32x re-prefill; MTP off, no real SSD/multisession. #5424 merged shared-system GDN fallback not confirmed #5642 fix. Basalt #709/#713/#706 open stale cache identity/slot unwind/n-1 checkpoint fixes, #708 older dualGPU RSS growth, P0 soak. NariQ #7 RDNA4 3bit short19.9→29.6TG, #3 RDNA3 fused parity55/55 all3 quant levels; #6 corrected bug attribution to own staged loader. Independent older cache cost/pressure papers inform Molt design. No new pristine GSQ M1 long context or full Relay, no exact RX6800 benchmark, no Qwen4 Flash geometry. Frozen trial/forecast unchanged, docs only.

## Nov25 2026 03:40 EST — native M1 Inkling acceleration, source GSQ analogue, cache and NariQ

[Strict watch](./RESEARCH-WATCH-2026-11-25-0340.md) · [focused note](./M1-INKLING-LONG-CONTEXT-GSQ-NARIQ-2026-11-25-0340.md). Window `2026-11-24T15:37:17Z→2026-11-25T08:40:37Z`. FRESH [Paperniuk #95](https://github.com/paperniuk/splash/pull/95) OPEN actual M1Max32 same MLX4/DFlash2 geo57.5→73.1TG, code69.8→90.5,7.2K document32→52.9; same UDQ4KM geo57.1→68.5, code74.7→87.6; #86 now 1.7.3 port open, prior M1Pro14 four-lane batching but Qwen3.6-35B faster. [oMLX #5624](https://github.com/jundot/omlx/issues/5624) exact M1Max64 attention7.9/29ms at32K, proposed ~13% cycle time gain not measured. FRESH [Basalt #696](https://github.com/jesdga95/basalt/pull/696) original GSQ IQ3S self-converted 5060Ti16/270K/62GiB Linux PP1078/1601 TG152.4 drafted, UD draft/MTP provenance NOT frozen official pack. #705 Linux RAM registration PP2559→4047 and3427→5466 on 5090/UDQ5XL, #675 NVFP4 KV saves memory but TG/acceptance decrease. Upstream Splash1.7.3 released tail pin fix, oMLX #5631 turn-end window state 69-turn mean TTFT10.3→2.8s M4Pro; #5628 snapshot thinning estimated QFN50% savings not live QFN; #5642 GDN restore fail, #7098 Strata SWA ring fix open. NariQ #5 5060Ti pp8192 675→1424 INT8 activations, #6 RDNA4 8.95→25.74TG, both experimental. PolyStrata #332 RDNA2-target dot4 only proxy test; Strata #7108 actual RX6800XT prefill crash. No fresh qualifying GSQ M1 long context, full Relay, or Qwen4 Flash geometry. Frozen trial and source forecast unchanged, docs only.

## Nov24 2026 10:37 EST — M1 Inkling 57 tok/s, actual 3-lane gains, Basalt main landing

[Strict watch](./RESEARCH-WATCH-2026-11-24-1037.md) · [focused note](./M1-INKLING-BASELINE-AND-BASE-CACHE-2026-11-24-1037.md). Window `2026-11-24T14:06:59Z→2026-11-24T15:37:17Z`. UPDATED [Paperniuk #86](https://github.com/paperniuk/splash/pull/86) OPEN actual M1Max32 Inkling UD-Q4KM DFlash2 short57.29 vs llama.cpp20.70TG, median prefill280 vs943ms, not long context. FRESH [#93](https://github.com/paperniuk/splash/pull/93) OPEN Apple7/8 register split M2Max wide-cycle -10–35% time but **actual served coding +1.7–3.5% per-request TG**, nonbit-identical, no original GSQ. Basalt #525/#609/#636/#606/#649/#650/#653 direct landed main14:47Z verified SHAs, closed PR merged_at null, not released0.5.7 binary. FRESH [#667](https://github.com/jesdga95/basalt/pull/667) OPEN narrows #658 cancellation to split checkpoint before QSA KV copy-back,9/9 tests, no real repro confirmation. Strata #7037 rewritten-tail snapshot cleanup, #7034 real-agent elastic KV deadlock, #7044 RAM-first cache budget, #7038 mixed Metal results; source quality first. REDISCOVERED FrontierReplay Nov19 exact hybrid state-only anchor replay, independent method lead. Unsloth beta new context bug fix; no model promotion. No new qualifying M1 source GSQ 128/259K, full Relay, RX6800 or Qwen4 Flash geometry; frozen trial/forecast unchanged. Docs only.

## Nov24 2026 09:06 EST — Inkling native PC/M1 candidates, cache correctness gates

[Strict watch](./RESEARCH-WATCH-2026-11-24-0906.md) · [focused Inkling/M1/PC/cache note](./INKLING-M1-BLACKWELL-CACHE-2026-11-24-0906.md). Window `2026-11-23T22:01:00Z→2026-11-24T14:06:59Z`. FRESH [Paperniuk #86](https://github.com/paperniuk/splash/pull/86) OPEN 1.7.2 port actual M1Max32 Inkling UD-Q4_K_M DFlash2 chat, no long-context performance; [#84](https://github.com/paperniuk/splash/issues/84) M2Max projected 3-lane +27.5% dense27B Q4_0 /+10% QFN Q2_0 via register tiles, NOT measured end-to-end or GSQ. FRESH [5080 guide](https://www.reddit.com/r/LocalLLaMA/comments/1y46vxe/guide_inkling_2_mini_on_a_single_rtx_5080_16gb/) DQ8 19.7GB, 285K/64GB DDR5-7200, custom PR stack, physical239K PP3275/TG132 drafted, native MX8 19.6GB currently listed; not owner 5070Ti/265F/4800. FRESH Basalt #658 cancel/retry corrupts QFN UD cache; Strata #7024 Metal SWA ring and #7020 concurrent output, Splash #818 reply capture under pressure; P0 reliability gates. oMLX #5588 stale SSD writer fix and #5602 BF16 row-exact verify MERGED not yet shipped. Basalt0.5.7, Strata0.2.21, upstream Splash1.7.2 released. NariQ #3 experimental RDNA3 HIP Q8 KV physical262K PP165.82/TG5.18 (5 output tokens) and failing synthetic check, not RX6800. No new accepted original GSQ M1 128/259K result or full Relay; no verified Qwen4 Flash/27B weight geometry. Frozen first pristine GSQ IQ3_S PC trial and spring forecast unchanged. All docs only, prior entries retained.

## Nov23 2026 17:01 EST — NariQ agent-quant, Metal checkpoints, BF16 loop kernels and tool-fidelity gates

[Strict research watch](./RESEARCH-WATCH-2026-11-23-1701.md) · [focused agent/quant hardware note](./NARIQ-INKLING-AGENT-CACHE-2026-11-23-1701.md). Window **`2026-11-23T13:22:45Z→2026-11-23T22:01:00Z`**. FRESH [Strata #6914](https://github.com/Niko1221/Strata/pull/6914) + [#6827](https://github.com/Niko1221/Strata/pull/6827) **OPEN** two-part Inkling SQ15 **M5Pro48** Metal checkpoint+tool formatting: tool-turn0/7768 cache TTFT7.97s→7716/7771 TTFT0.94s; Cline task408.5→154.8/145.7s, NOT M1/released. FRESH [Basalt #629](https://github.com/jesdga95/basalt/pull/629) **OPEN** repeated typed-boolean tool arg parser fix #523, [#632](https://github.com/jesdga95/basalt/pull/632) **OPEN** Inkling end-of-thinking answer forcing; [#625](https://github.com/jesdga95/basalt/pull/625) **MERGED** `enable_thinking:false` top-level support. FRESH [Basalt #634](https://github.com/jesdga95/basalt/pull/634) **MERGED** exact single **RTX5070Ti16** QFN **NVFP4**, Intel285K/127RAM Windows maxctx66K, PP16K4739.7 PP64K5116.4 TG167.7 (conversational124.7) **NOT** frozen original GSQ IQ3S/owner Linux265F/64 host spec1 no draft. FRESH [oMLX #5586](https://github.com/jundot/omlx/pull/5586) **OPEN** Inkling BF16 fused loop M3Ultra TG22.33→19.25ms (not M1) and [#5588](https://github.com/jundot/omlx/pull/5588) **OPEN** older SSD writes replaced newer blocks, 402 focused tests; FRESH [Splash #808](https://github.com/incoai/splash/pull/808) reply resume29/36→86/93% M5Max but no solved-task gain. UPDATED OLD [oMLX #5511](https://github.com/jundot/omlx/pull/5511) 96K FP8-KV M5Pro original +51% prefill claim retracted: paired **PP -25.7%, TG +23.0%**, lossy and different hardware. FRESH [Strata HIP #6879](https://github.com/Niko1221/Strata/pull/6879) 1024-SWA-ring overwrites context>1024 on Radeon R9700 gfx1201, not proven RX6800. REDISCOVERED Nov20 [NariQ](https://huggingface.co/nari-labs/Qwen3.8-27B-NariQ-GGUF) dense27B trellis agent quant author3-bit10.12GB DeepSWE41.0%/Terminal63.8 vs BF1639.8/62.6, 113 tasks×3/82×3, **no independent reproduction, GeForce qualification, optimized old-M1 Metal, MTP or quant KV**; M3Pro3bit~3.8tok/s. Official Nov23 [Qwen Chinese changelog](https://platform.qianwenai.com/docs/changelog/models) adds audio models, no verified **Qwen4-Flash/27B open weights**. No new physical128/259K original IQ3XXS M1 or full CUDA→Metal Relay; dstar1.4/Splash1.7.1/oMLX0.8.3/Strata0.2.20/Basalt0.5.6 latest inspected. Spring speculative original M1 XXS central PP450/TG42@128K,410/39@259K unchanged (35–45% subjective joint). Frozen first PC pristine ISTA GSQ IQ3S historic official .basalt v2 original PLE one5070Ti16/CoreUltra7 265F/64DDR5 Linux physically32K INT8 spec1 NO DRAFT still **UNRUN, unchanged**. No owner tests, installs, downloads, runtime/CI/source changes.
## Nov23 2026 08:22:45 EST — three releases, M1 concurrency and compile gates, real RX6800 measurements

[Strict dated research watch](./RESEARCH-WATCH-2026-11-23-0822.md) · [focused architecture and hardware](./M1-INKLING-BASALT-RDNA2-RELEASE-2026-11-23-0822.md). Source period **`2026-11-22T22:01:29Z→2026-11-23T13:22:45Z`**. FRESH [Paperniuk Splash1.7.1-m1](https://github.com/paperniuk/splash/releases/tag/1.7.1-m1) actual M1Max64 3–4-lane BF16→FP32 head corruption fixed0/4→4/4, QFN Q2 cold16K PP418→433 (+4%) with prior Apple7/8 kernel fixes; NOT source GSQ XXS 128/259K. FRESH [Basalt0.5.6](https://github.com/jesdga95/basalt/releases/tag/v0.5.6) model pack v2 unchanged, Inkling CPU experts on 5060Ti16 ~59 conversational TG, Blackwell RTX5090 16K PP12710→15820, native MXFP8 pack and XML tools; different 5070Ti/no owner run. FRESH [Strata0.2.20](https://github.com/Niko1221/Strata/releases/tag/v0.2.20) ambitious four-tier/new GGUF support but [#6720](https://github.com/Niko1221/Strata/issues/6720) M1Ultra64 Inkling compiler still crashes (previous M1Max64 also), [#6799](https://github.com/Niko1221/Strata/issues/6799) 3080Ti owner 16K TG75.8→46.9 reported new version caveated local setup. FRESH exact old-M1 [oMLX #5570](https://github.com/jundot/omlx/issues/5570) 0.8.3 M1Max64 Inkling threadgroup576>448 fails requests, [#5563](https://github.com/jundot/omlx/pull/5563) MERGED workaround M1Pro32 actual PP4K158→227 and TG21.3→27.4, not shown installed0.8.3 M1Max fixed. FRESH [Strata #6800](https://github.com/Niko1221/Strata/pull/6800) **2×** RX6800 nonXT16GPU original ISTA GSQ XXS DFlash2 configured262K baselineTG33.8→~42.3–43 overlap/persistent HC, 95.9% followup; not user's SINGLE RX6800 16VRAM/16HOST. Separate [#6757](https://github.com/Niko1221/Strata/issues/6757) RX6800XT16GPU/47HOST Inkling SQ10 shortTG61 but physically64K TG8.9 PP58 and71K fatal KV; real long-context risk. FRESH [Strata #6827](https://github.com/Niko1221/Strata/pull/6827) OPEN Inkling tool turns cache format, RTX3090Ti reused4117/4183 after 0 prior; [Basalt #574](https://github.com/jesdga95/basalt/pull/574) OPEN HaikuSwarm session pin successor #565. [Strata #6832](https://github.com/Niko1221/Strata/pull/6832) OPEN native Inkling CUDA GGUF 5080 16GB full expert VRAM residence, baselineTG41.8→59.3 on different pack, no matched quality or owner. No new original accepted physically128/259K M1, no Qwen4 Flash official open weight spec, no complete original GGUF PC→M1 Relay. Speculative spring M1 XXS PP450/TG42@128K and PP410/TG39@259K unchanged, 35–45% joint subjective. Frozen first PC historical pristine ISTA GSQ IQ3S Basalt v2/PLE single5070Ti16+265F/64DDR5 Linux occupied32K INT8 spec1 no draft unrun and untouched. Research/Markdown only.
## Nov22 2026 17:01 EST — M1 Strata compiler failure, merged Inkling prefill, agent-session survival

[Strict research watch](./RESEARCH-WATCH-2026-11-22-1701.md) · [focused architecture / correctness](./INKLING-RUNTIME-QFN-AGENT-STATE-2026-11-22-1701.md). Delta **`2026-11-22T14:12:19Z→2026-11-22T22:01:29Z`**. FRESH [Strata #6608](https://github.com/Niko1221/Strata/issues/6608) exact M1Max64 Strata0.2.19 Inkling Metal SQ10/SQ15 startup shader compiler crash; [#6641](https://github.com/Niko1221/Strata/pull/6641) OPEN pointer-index fix validates all codec pipelines and SQ20 on M2Max96, not M1 and not release. FRESH MERGED [Basalt #555](https://github.com/jesdga95/basalt/pull/555) Blackwell RTXPRO5000 72GB Inkling PP+20–22%, 16K10032→12313, 37443→9808 kernels, no owner 5070Ti16/265F measurement. FRESH [oMLX0.8.3](https://github.com/jundot/omlx/releases/tag/v0.8.3), [#5538](https://github.com/jundot/omlx/pull/5538) merged M5Max Inkling 16K PP1764→2125 and TG52.9→58, no original M1 validation; [oMLX #5539](https://github.com/jundot/omlx/issues/5539) oMLX0.8.2 M5Max agent leak17.8→108.9GB ~26min no verified0.8.3 resolution; [#5548](https://github.com/jundot/omlx/pull/5548) OPEN server padded-attention bottleneck. FRESH [Basalt #565](https://github.com/jesdga95/basalt/pull/565) OPEN exact multi-agent real session header priority and parked-slot unified retention cap:20 handoff restores/zero parent losses observed, HaikuSwarm Molt gate. [Strata #6671](https://github.com/Niko1221/Strata/issues/6671) M3Max SQ20 DSpark changes temperature0 outputs at10K and repeat at41K; [#6670](https://github.com/Niko1221/Strata/issues/6670) disable launcher flag ineffective; [#6665](https://github.com/Niko1221/Strata/pull/6665) OPEN HIP Inkling 19.8K multi-turn re-prefill17.8s→0.15s, no Metal. [Basalt #560](https://github.com/jesdga95/basalt/pull/560) merged **two** RTX5070Ti16 GPUs, not owner one card; [Strata #6669](https://github.com/Niko1221/Strata/issues/6669) 3090Ti original GSQ IQ3S 0.2.17/19 similar, HC_Q8+5–7% decode caused tool corruption. [Strata #6615](https://github.com/Niko1221/Strata/pull/6615) OPEN smaller 2bit PLE fits64GB but top1/KL degrade, explicitly not replacement. Independent [quant matched A/B](https://research.strata2signal.com/flash-next-one-size-two-quantizers/) private108 MC prompts, no statistically clear GSQ/UD winner, not original XXS exact floor or repo tasks. No official Qwen4-Flash/27B open release, no new accepted quant original M1 physically128/259K numbers; spring speculative PP450/TG42,410/TG39 unchanged. oMLX Mini CUDA helper/full Relay not supported, two independent Mac resident agents baseline. Frozen original GSQ IQ3S historical official-v2 5070Ti16/265F64GB Linux32K INT8 spec1 NO DRAFT **unrun, unchanged**. Documentation only, zero installs/downloads/CI/device changes.
## Nov22 2026 09:12 EST — Splash old-M1 wrong-turn fix, Inkling safety and Strata 0.2.19 fidelity

[Strict watch](./RESEARCH-WATCH-2026-11-22-0912.md) · [focus](./M1-RESTORE-INKLING-STRATA-FIDELITY-2026-11-22-0912.md). **`2026-11-22T03:56Z→2026-11-22T14:12:19Z`**. FRESH [Paperniuk1.7.0-m1.1](https://github.com/paperniuk/splash/releases/tag/1.7.0-m1.1) fixes Apple7 33–64-token FFN gate omission: [#75](https://github.com/paperniuk/splash/issues/75) M1Pro32 dense27B restoring shared16K then52 new tokens answered prior turn 6/6, exact KV/ANE off/disk off same; patch M1Max branch test correct, no original GSQ long agent reproduction. [#77](https://github.com/paperniuk/splash/pull/77)/[#78](https://github.com/paperniuk/splash/pull/78) OPEN M2Max kernel patches: old Q2 2048row fused3417→3285ms, bit-equal, NOT in release and not pristine XXS 128/259K. FRESH [Strata0.2.19](https://github.com/Niko1221/Strata/releases/tag/v0.2.19) native Inkling SQ-10/15/20 at10.47/14.35/19.35GB, last claimed lossless on tested parity; NO M1Max32GPU64 performance. Immediate [#6575](https://github.com/Niko1221/Strata/issues/6575)/[#6584](https://github.com/Niko1221/Strata/issues/6584) different Blackwell NVFP4/GPTQ pack default SM120 MTP0%/garbage/nonfinite, release performance not blanket owner fit. [oMLX #5523](https://github.com/jundot/omlx/pull/5523) MERGED on M1Max64 fixed native Inkling oQ4e FP16 NaNs via scaled expert gather, valid2048PP281 vs BF16268, decode25 vs24; broken345PP invalid. [#5526](https://github.com/jundot/omlx/pull/5526) M1Pro32 FP16 banded prefill2K155→171; [#5505](https://github.com/jundot/omlx/pull/5505) M5Pro64 sliding KV98K19.3→3.56GB, [#5531](https://github.com/jundot/omlx/pull/5531) M3Ultra row-exact MTP restored answer fidelity and verify cost. [Basalt #540](https://github.com/jesdga95/basalt/issues/540) Inkling 26/50 valid typed tool_calls, [#544](https://github.com/jesdga95/basalt/pull/544) parser proposal; [Basalt maintainer IQ3S](https://github.com/jesdga95/basalt/issues/539#issuecomment-7079993737) original pack historically supported, now deprecated for UDXXS unverified quality. [oMLX #5534](https://github.com/jundot/omlx/pull/5534) wrong block ranges after restore→save on Hy4, strong Molt gate. [Strata #6550](https://github.com/Niko1221/Strata/pull/6550) host next-layer expert L3 prefetch RTX3090 agent decode +6% at142–174K, not owner. No Qwen4 Flash official checkpoint, no actual accepted GSQ XXS physically128/259K M1 update: spring PP450/410 TG42/39 remains speculative. Frozen original ISTA IQ3S Basalt v2 exact single5070Ti16/265F/64DDR5 Linux32K INT8 spec1 NO DRAFT **unrun unchanged**; separate two M1Max64 and RX6800 non-XT16VRAM/16host. Documentation only, no device/source/CI/downloads.
## Nov21 2026 22:56 EST — dstar 1.4 Coder, packed CUDA prefill, Inkling and agent fidelity

[Strict watch](./RESEARCH-WATCH-2026-11-21-2256.md) · [focused note](./M1-CODER-INKLING-RELAY-AGENTS-2026-11-21-2256.md). Window **2026-11-21T14:59:10Z→2026-11-22T03:56Z** (request minute precision). FRESH [dstar1.4](https://github.com/paperniuk/ds4/releases/tag/dstar-1.4) actual M1Max64 original ISTA pruned Coder configured262K GPU36.5 vs45GiB Q2_0, 43K ANE PP465 vs491, code MTP37/DFlash47 vs52/70, C PPL1.637 vs1.605. Not accepted IQ3XXS comparison or physical262K speed. Q2 actual81K ANE PP388→514; fallback and quant cache identity. [oMLX #5513](https://github.com/jundot/omlx/pull/5513) OPEN packed native affine dense helper RTX4090/M3Ultra22→43 layers8bit,56 oQ6e; long131K PP906/1396 and240K548/762 with layer shedding; 8/8 exact64 IDs, no draft. [#5522](https://github.com/jundot/omlx/pull/5522) 35K PP1112/1124→1386/1360; not full source GGUF Relay. [Basalt #532](https://github.com/jesdga95/basalt/pull/532) MERGED 4x5070Ti two agents same session restores10→2,99.7–100% reuse after initial overlap. [#530](https://github.com/jesdga95/basalt/pull/530)/[#533](https://github.com/jesdga95/basalt/pull/533) OPEN repeated bool/literal closing-tag repairs, grammar limitations. [#524](https://github.com/jesdga95/basalt/issues/524) other single5070Ti UDXXS DDR4 cold50.7/80.1/59.9 conv/struct/prose, lossy high numbers rejected. [#526](https://github.com/jesdga95/basalt/issues/526) old v0.4.1 5060Ti UVM watchdog host crash, no owner causality. [Strata #6538](https://github.com/Niko1221/Strata/pull/6538) M5Max128 Gyro-L110 SSD sessions adopted and 51K reuse. [Inkling #536](https://github.com/jesdga95/basalt/pull/536) 5060Ti narrow link CPU experts11→64.3TG, nonbit-identical; [oMLX #5493](https://github.com/jundot/omlx/issues/5493) direct M1 FP16 garbage BF16 valid, independent M2 confirmation; [#5518](https://github.com/jundot/omlx/pull/5518) M5 bounded SWA cache192→32KiB/token+320MiB. Inkling serious parallel candidate, not promoted. Qwen4 Flash open size unconfirmed; no new original IQ3XXS physical128/259K performance, spring forecast unchanged. Two distinct M1Max64, frozen PC original IQ3_S historical v2 32K spec1 NO DRAFT unrun; RX6800 nonXT16VRAM/16host. No owner hardware, code, CI, installation or download work.

## Nov21 2026 09:59 EST — Paperniuk M1 Splash 1.7.0-m1, layer-major streaming PP, and Basalt typed-tool failure

[Strict watch](./RESEARCH-WATCH-2026-11-21-0959.md) · [source-constrained focus](./M1-170-STREAMING-BASELINE-2026-11-21-0959.md). Evidence **`2026-11-21T09:28:25Z→2026-11-21T14:59:10Z`**. **FRESH [Paperniuk Splash1.7.0-m1](https://github.com/paperniuk/splash/releases/tag/1.7.0-m1)** published11:52Z actual M1Max32GPU64 1lane **Flash-Next Q2_0 TG81.1→81.4** flat, 4lane aggregate113.3→124, short append 128tokens758→691ms; dense27B MLX4 single57.0→60.5, 4aggregate65.4→80, cold16.7K PP199→227. All **OTHER quant/models and short contexts**. **UPDATED [Paperniuk #73](https://github.com/paperniuk/splash/pull/73)/[#72](https://github.com/paperniuk/splash/pull/72)/[#66](https://github.com/paperniuk/splash/pull/66)** merged11:51Z, #72 **EXCLUDES IQ3XXS/IQ3S** from new expert column path, Split-K #73 nonbit-equal and lower Q2 source. [#63](https://github.com/paperniuk/splash/issues/63) 24h degradation/autoresident never READY on external M1Max mixed IQ3XXS remains **unfixed**. **FRESH [Strata #6495](https://github.com/Niko1221/Strata/issues/6495)** actual *other* M1Max64 original GSQ Q2_0 12GB streamed experts novel layer-major four-chunk grouping 16K PP160→242.9 (+52%) and32K199.2→271.1 (+36%), expert payload 665→354GB at32K, one A/B per length MTP OFF, draft/unmerged +210MB scratch, **not pristine IQ3XXS resident128/259K**. **FRESH [#6490](https://github.com/Niko1221/Strata/pull/6490)** M1 direct shared Metal pack weights avoids16MiB loader staging and short loader time, cold caches confound READY. **FRESH [Basalt #523](https://github.com/jesdga95/basalt/issues/523)** 14:56Z duplicated boolean tool parameter `replace_all` becomes STRING via parser and Claude Code Edit fails, external self-converted IQ3S100K+, Basalt v0.5.0 146 rejected Edit calls across5 of36 RTL runs vs Strata1 across1; critical first test typed-tool gate. **FRESH [Basalt0.5.5](https://github.com/jesdga95/basalt/releases/tag/v0.5.5)** published13:34Z mainly **Inkling2Mini**, no original QFN speed proof, format still v2. **FRESH [Strata #6489](https://github.com/Niko1221/Strata/issues/6489)** other singleRTX4090D original GSQ IQ3S16K PP4603→3688 (−20%) v0.1.55→0.1.63 despite TG faster; [#6503](https://github.com/Niko1221/Strata/issues/6503) Swift G8 IQ3S source-specific token soup. Official [Qwen Chinese changelog](https://platform.qianwenai.com/docs/changelog/models) and [Qwen HF](https://huggingface.co/Qwen) **no authenticated open Qwen4 Flash/27B weight/size**. Owner 2 independent M1Max64 original GSQ IQ3XXS min, IQ3S preferred; historic physical128K PP278 TG34.2/259K PP258 TG31.7, **future40–44/37–40TG speculative unchanged**. FROZEN UNRUN single RTX5070Ti16/host64 Linux first Basalt original GSQ IQ3S v2 PLE physical32K one slot INT8KV spec1 NO DRAFT CPU-double exact typed tool/side-effects. Secondary RX6800 NONXT16VRAM ONLY16GB HOST; Relay unbuilt. **Documentation only, no runs, code/config/CI/downloads**.

## Nov21 2026 04:28 EST — oMLX hotfix, ANE pipeline, original GSQ expert-hit regression, cache resilience

[Strict watch](./RESEARCH-WATCH-2026-11-21-0428.md) · [focused analysis](./M1-ANE-ENGINE-AGENTS-2026-11-21-0428.md). Exact source interval **`2026-11-21T03:36:49Z→2026-11-21T09:28:25Z`**. **FRESH [oMLX 0.8.2](https://github.com/jundot/omlx/releases/tag/v0.8.2)** published04:20Z hotfix for [#5474](https://github.com/jundot/omlx/issues/5474) Qwen3.8 Flash-Next M5Ultra screenshot hit rate96→14% in0.8.1, maintainer 03:55Z identified `#if POS_NDIM==3` template-vs-preprocessor bug; fixed image MRoPE and **salted image SSD-cache key** against wrong old KV; small maintainer check3/12→12/12, independent132-case post-release not run. **FRESH [Splash #795](https://github.com/incoai/splash/pull/795)** dense **27B UD-IQ3_XXS on M5Max36GB**, ANE/GPU four-chunk prefill pipeline8K +16%,32K +13% and compile18.2→0.8s; **NOT** original GSQ Qwen3.8-Flash-Next IQ3XXS M1 at128/259K, adds memory. **UPDATED [oMLX #5276](https://github.com/jundot/omlx/pull/5276)** M1Ultra128 tiny dense4B 2–5 multi-request verify qmv gains but current measurements noisy/nonbitexact, no accepted source single-stream proof. **FRESH [Strata #6478](https://github.com/Niko1221/Strata/issues/6478)** other **2×RTX2080Ti11 original GSQ IQ3XXS**, new Strata0.1.63 vs0.1.52 TG62.9→35.3 (-44%) and expert hit96.8→64.6% ABBA, origin unknown; engine regressions can overwhelm speed tuning. **UPDATED [Strata #2527](https://github.com/Niko1221/Strata/pull/2527)/[#2528](https://github.com/Niko1221/Strata/pull/2528)** cache-aware six-lane 3×RTXA4000 source IQ3S v0.2.17 keeps27K prompt reused on side requests and ~0.6s follow-ups at200/262K; not owner device. **NEW [Strata #6486](https://github.com/Niko1221/Strata/pull/6486)** tool MCP prefix drift safe alias only if unambiguous, created09:27:54Z, parser tests but no exact live deployment; [#6474](https://github.com/Niko1221/Strata/pull/6474) protects restarted batch slots from stale cleanup and [#6471](https://github.com/Niko1221/Strata/pull/6471) cancels abandoned admissions. **UPDATED [#5476](https://github.com/Niko1221/Strata/pull/5476)** two RX6900XT source GSQ IQ3S cheaper windows −7% but TG **−3%** due changed speculation, not owner's RX6800 NONXT host16. **UPDATED [Strata #3957](https://github.com/Niko1221/Strata/pull/3957)** contributor 06:56Z exposes unsaved parked-conversation eviction before graceful stop cache manifest; not proven durable. No dated Paperniuk old M1 source IQ3XXS physical128/259K improvement; previous per-Mac speculative 40–44/37–40 TG not measured. Chinese firstparty [model changelog](https://platform.qianwenai.com/docs/changelog/models) Nov16 Qwen4-Max but no Qwen4-Flash open weights/size [official Qwen HF](https://huggingface.co/Qwen). **No owner installs/runs/source/CI/config changes**. Frozen first **single RTX5070Ti16/CoreUltra7 265F/host64 Linux, pristine original ISTA GSQ IQ3S Basalt v2+PLE physical32K one slot INT8KV spec1 NO DRAFT CPU-double** unrun. Two separate M1Max64 source IQ3XXS minimum, RX6800 nonXT16VRAM ONLY16host, Relay unbuilt.

## Nov20 2026 22:36 EST — tools/compaction correctness, durable multi-agent cache and M1 lifecycle

[Strict dated watch](./RESEARCH-WATCH-2026-11-20-2236.md) · [focused cross-engine matrix](./AGENT-CACHE-M1-2026-11-20-2236.md). Verified evidence interval `2026-11-20T21:56:17Z→2026-11-21T03:36:49Z`. **FRESH [Strata #6461](https://github.com/Niko1221/Strata/issues/6461)** on other RTX4090 source GSQ IQ3S Strata parser silently discards declared Playwright MCP `browser_evaluate.function`, **0/29 calls worked**; schema-aware fix issue patch not merged. **FRESH [#6463](https://github.com/Niko1221/Strata/issues/6463)** tiny 80–190-token Claude Code side calls evict main18–34K parked cache; ~29% task time reading prompts, reporter protected main by minimum parked size. **FRESH [#6460](https://github.com/Niko1221/Strata/issues/6460)** Claude Code compaction empty at250K unless no-thinking summary respected; user report `anthropic_thinking:on_request` made 257K→14K compact in43s and continuation. **FRESH [#6459](https://github.com/Niko1221/Strata/issues/6459)** Codex remote `compaction_trigger` unsupported400 at200K, local compaction provider config completed test3/3 after64.5min. **UPDATED [Basalt #382](https://github.com/jesdga95/basalt/pull/382)** streaming SSD KV saves eight109–121K conversations on external dual RTX5080+5070Ti/host64/UD-IQ3XXS: busy 11/16→16/16 cached, total18.5→11.3min−38.9%, TG unchanged; not owner single card original GSQ. **UPDATED [Basalt #445](https://github.com/jesdga95/basalt/pull/445)** other 2×5080 / 5090D physical232K two-pass QSA PP+3.7/+4.6%, zero selected IDs differ across2,000,928 queries; irrelevant first frozen physical32K. **FRESH [oMLX v0.8.1](https://github.com/jundot/omlx/releases/tag/v0.8.1)** Nov21 01:17Z memory/prefill fixes on different Macs; **FRESH [#5474](https://github.com/jundot/omlx/issues/5474)** QFN oQ4e M5Ultra screenshot grounding96%→14% stock0.8.0/0.8.1, fused attention disabled and paged SSD cache flushed restores output; agent semantic correctness risk. **FRESH [#5472](https://github.com/jundot/omlx/pull/5472)** M3Ultra512+NVIDIA GB10 *Qwen3.6 MoE* helper uncached38.8K PP1668.7→3347.3 2.01×, not original QFN CUDA5070Ti→M1 GGUF Relay. **FRESH [M1 Strata #6446](https://github.com/Niko1221/Strata/pull/6446)** streaming reader mapping/FD leak fix and **[#6447](https://github.com/Niko1221/Strata/pull/6447)** rejected batch1 at16K avoids350MB allocated state, both on other M1Max32GPU64 Q2_0 only. Paperniuk unchanged, no original GSQ IQ3XXS old-M1 physical128/259K new TG, previous 128K40–44 and259K37–40 good-case remains *speculative*. No authenticated Alibaba Qwen4-Flash open weight/config/parameter count from [Chinese changelog](https://platform.qianwenai.com/docs/changelog/models) / [official Qwen HF](https://huggingface.co/Qwen). Hardware and quality floor preserved, **frozen Basalt first PC single5070Ti16 Linux original ISTA GSQ IQ3S v2+PLE physically32K one slot int8KV spec1 NO DRAFT CPU-double** unrun, no code/CI/config/download. Two separate M1Max64; RX6800 NONXT16VRAM ONLY16GB host; no full Relay proof.

## Nov20 2026 16:56 EST — M1 Q2 full-model A/B validation, QSA scratch and duplicate host weights

[Strict dated watch](./RESEARCH-WATCH-2026-11-20-1656.md) · [focused provenance](./M1-OPTIMIZATION-MEMORY-2026-11-20-1656.md). Exact incremental window **2026-11-20T21:00:28Z→2026-11-20T21:56:17Z**. **UPDATED [Strata #6434](https://github.com/Niko1221/Strata/pull/6434)** actual other **M1Max32GPU64**, original ISTA QFN GSQ-RCO **Q2_0**, corrected earlier failed-upstream full model by using shared #6440 host releases in all arms; warm control PP239.66→2 optimized255.27/255.60tok/s +6.5–6.7% on actual2K input, 2304 context cap, chunk256, MTP2, identical first logits and128 IDs, not source accepted IQ3XXS at128/259K. **NEW [Strata #6440](https://github.com/Niko1221/Strata/issues/6440)** duplicate resident pack/NativeDense host weight releases show at-READY footprint5.909→2.992GB, only both releases let MTP2 complete under host guard, proposal not merged. **NEW [Strata #6441](https://github.com/Niko1221/Strata/pull/6441)** owned QSA 512-token scratch 1337.55→966.28MB (−27.8%) with matching Q2_0+PLE outputs and shared host releases; 16K TTFT95.99→71.06s comparison CONFOUNDED by chunk128→256. **UPDATED [#6432](https://github.com/Niko1221/Strata/pull/6432)** old M1 resident workspace reuse original −165MB process peak, three-turn completion with final process footprint184–204MB below control, process peaks similar. **NEW [Strata #6443](https://github.com/Niko1221/Strata/pull/6443)** M1 streamed expert read-ahead top-K caching CPU work~−38% but actual TG only21.41→22.12 or20.12→20.55t/s with identical short outputs, I/O timing variation. **OTHER [Strata #5678](https://github.com/Niko1221/Strata/issues/5678)** fresh second N1X RTX Spark NVFP4 QAD CUDA prefill stuck on different platform, unrelated to old M1. **NEW [vLLM #69042](https://github.com/vllm-project/vllm/pull/69042)** logprob drift NLL/top1/KL harness different Qwen2.5+RTX5090, useful eval methodology. **NEW [Kapitsa 0.2.39](https://github.com/nace-ai/kapitsa/releases/tag/v0.2.39)** Hy4/M5 docs, no old M1 GSQ or Alibaba Qwen4 Flash. Official [Chinese Qianwen model changelog](https://platform.qianwenai.com/docs/changelog/models) and [Qwen owner HF](https://huggingface.co/Qwen) no authenticated Qwen4 Flash checkpoint/size/PLE/MTP; don't conflate Tencent Hy4. All five M1 results are OTHER user's lower-fidelity **Q2_0 at 2K/short**, not original accepted IQ3XXS, user physically128/259K, or achieved May27 forecast; no guaranteed additive memory savings. Existing original M1 XXS historic128K PP278/TG34.2,259K PP258/TG31.7 unchanged. Basalt first owner PC FROZEN original GSQ IQ3S historical v2 single5070Ti16/host64/CoreUltra7 physical32K1slot KVint8 spec1 NO DRAFT, CPU-double; no owner hardware/CI/source code action. RX6800 NONXT16VRAM ONLY16host still no source pack feasibility; full PC→M1 external GGUF Relay still unproven.

## Nov20 2026 16:00 EST — exact-M1 kernel fixture, SSD restart persistence, original GSQ long-context stop corruption

[Strict watch](./RESEARCH-WATCH-2026-11-20-1600.md) · [focused](./M1-SSD-STOP-2026-11-20-1600.md). Window **2026-11-20T19:04:42Z→2026-11-20T21:00:28Z**. **FRESH [Strata#6434](https://github.com/Niko1221/Strata/pull/6434)** exact M1Max32GPU64 Q2_0 8-row GEMM tail synthetic layer GPU18.155→15.266ms −15.9%; earlier full-source GSQ Q2_0 2K/4K PP+6.45/+6.21%, **latest full-model upstream test FAILED memory guard, not pristine IQ3XXS nor true128/259K proof**. **FRESH [Strata#6439](https://github.com/Niko1221/Strata/pull/6439)** model-fingerprint SSD cache survives restart, 74 conversation indexes/85,794MiB adopted, no full inference verification, OPEN. **FRESH [Strata#6437](https://github.com/Niko1221/Strata/issues/6437)** original source GSQ IQ3S physically139.6K input on other RTX6000Ada, int8KV+MTP 3/27 cut off midword with normal stop, draft-off/fp16 controls insufficient. **FRESH [Strata#6436](https://github.com/Niko1221/Strata/issues/6436)** RTX3090Ti CUDA VMM park proof VRAM23,180→836MiB, pinned+22.3GiB host, after first park2.07s unpark2.2–2.5s, not native or Metal, exact answer parity unproven. **UPDATED [Basalt#501](https://github.com/jesdga95/basalt/pull/501)** dual5080 232K with8K chunks enables previously refused prompt split cold TTFT74.76→40.53s but 244/255 picks match; 32K cap already splits, no gain. **FRESH [Basalt#509](https://github.com/jesdga95/basalt/pull/509)** dual5080 CPU misses alongside peer, decode windows −15.2% for conversation but output changes and BF16 PPL+0.099%. **FRESH [DS4#1363](https://github.com/antirez/ds4/pull/1363)** QFN Python True/False tool boolean arguments schema coercion, M5 Q4 probe0/3→3/3. **FRESH [Strata#6435](https://github.com/Niko1221/Strata/issues/6435)** RDNA4 RX9070/host32 Gyro TQ1 0.2.17 default speed regressions not user's RDNA2 RX6800/host16. **NO VERIFIED OFFICIAL Qwen4 Flash size/weights/manifest** per Chinese Qianwen changelog and Qwen HF. Previous Paperniuk Apple7 #72/#73 no fresh owner-GSQ evidence, oMLX/M1 full Relay still not proven. Frozen first PC: original GSQ IQ3S v2 Basalt RTX5070Ti16 Intel CoreUltra7 host64 physical32K one slot KVint8 spec1 NO DRAFT CPU-double; untouched/unrun. M1 original XXS historic128K278/34.2,259K258/31.7 unchanged; no owner-device actions or CI, research Markdown only.

## Nov20 2026 14:04 EST — M1 Split-K opportunity, pruned Coder candidate, merged cache fixes and Strata quality defaults

[Strict dated watch](./RESEARCH-WATCH-2026-11-20-1404.md) · [focused analysis](./M1-SPLITK-CODER-CACHE-2026-11-20-1404.md) for evidence **2026-11-19T23:44:00Z→2026-11-20T19:04:42Z**. **NEW [Paperniuk/splash#73](https://github.com/paperniuk/splash/pull/73)** Apple7/8 narrow-output Split-K prefill, other M2Max QFN Q2_0 cached162 tokens +7.4% PP, 128-row 64K fused prefill −14.1%, BUT Q2_0 logits KL0.0053/top1 97.2%, **not original M1 pristine GSQXXS**; [#72](https://github.com/paperniuk/splash/pull/72) M2 UD-IQ1S +6.5% B1 but deliberately excludes IQ3XXS/S. **NEW [Splash#789](https://github.com/incoai/splash/pull/789)** opt-in warm cohort fairness on M5Studio128 CoderIQ1M, p95 warm TTFT108.99→11.34s but total output throughput flat, heldback coding10/12 both. **REDISCOVERED Oct revised [ISTA pruned Coder](https://huggingface.co/ISTA-DASLab/Qwen3.8-Flash-Next-GSQ-RCO-Coder-GGUF)** 256/512 routed experts, 29.6GB resident transformer+28.8GB streaming PLE, revised firstparty SWEbench79.2 vs BF16 82.8/LCB87.43 both; not independently better than original GSQ XXS, **do not promote**. **NEW [Strata0.2.17](https://github.com/Niko1221/Strata/releases/tag/v0.2.17)** expert rank7 skipping OFF by default for quality; new 16GB Blackwell adapt-fetch ON yields non-identical text and mixed other-hardware regressions. **UPDATED OLD [Basalt#430](https://github.com/jesdga95/basalt/issues/430)** independent same-host retest now 12.5GiB cuda/65GiB RAM, usable desktop and baseline decode, issue resolved on that rig; #429 tool delimiter corruption OPEN. **MERGED today oMLX[#5321](https://github.com/jundot/omlx/pull/5321)/[#5253](https://github.com/jundot/omlx/pull/5253)** native dense27B quantized KV temporary peak reductions (batch merge +2.06S→+.13S, rollback +4.40→+.38GB), not source GGUF M1; old-M1 #5276/#5304 OPEN on M1Ultra Qwen4B different format. **NEW [Splash#790](https://github.com/incoai/splash/issues/790)** 1% JSON schema streaming failure reasoning-off on other M5Ultra. SSD persistence [Strata#6288](https://github.com/Niko1221/Strata/pull/6288) and [Basalt#382](https://github.com/jesdga95/basalt/pull/382) OPEN other rigs. No authenticated official Qwen4Flash count/weights, no original GSQ CUDA→M1 Relay, no actual owner M1 source 128K/259K breakthrough. Keep 2 separate M1Max64 original GSQXXS quality floor; one RTX5070Ti16/CoreUltra7/host64 frozen pristine IQ3S historical v2 physical32K slot1 KVint8 spec1 NO DRAFT UNRUN; RX6800 non-XT 16VRAM host16, May27 forecasts only. Research/documentation only, no owner hardware modifications.

## Nov19 2026 18:44 EST — compaction cache crisis, idle release, fidelity, retracted uptime

[Strict dated watch](./RESEARCH-WATCH-2026-11-19-1844.md) · [focused note](./PROJECT51-AGENT-CACHE-PARITY-2026-11-19-1844.md). Window **2026-11-19T17:47:41Z→2026-11-19T23:44Z** (minute-precision request). **CRITICAL CORRECTION [Strata#6248](https://github.com/Niko1221/Strata/issues/6248)** CLOSED/retracted old uptime degradation: self-poisoned boot `pcie_frac:0.15` and per-request override no effect on that rig; controlled 328/328 SM80 IQ3S no uptime loss. **FRESH [Strata#6327](https://github.com/Niko1221/Strata/issues/6327)** 331–342K reread 5×19.5–20.1min with 3,840MiB cache too small for 5,742–6,926MiB snapshots; correctly budgeted 282,077/282,474 reused, prefill3.8s. **UPDATED OLD [Strata#6214](https://github.com/Niko1221/Strata/issues/6214)** classifier checkpoint on other dual Sparks 21.31s cold→0.84/0.86s warm. **FRESH [Splash#787](https://github.com/incoai/splash/pull/787)** OPEN idle weights release cache drain M5 dense27B 3.1→0.1GB RAM and2.8GB SSD; **FRESH [oMLX#5430](https://github.com/jundot/omlx/pull/5430)** OPEN M5Pro dense27B 128K first follow-up TTFT8.4–9.7→2.65–3.08s, some cold outputs changed. **FRESH [Splash#788](https://github.com/incoai/splash/issues/788)** OPEN *different* M4Max Qwen3.6 GGUF greedy tool fabrication 3/9 and empty length6/9 vs llama.cpp reference3/3 correct. **FRESH [Strata#6316](https://github.com/Niko1221/Strata/issues/6316)** post-restart first-turn conversation nonce loss in two of four other rigs. **FRESH [Basalt0.5.0](https://github.com/jesdga95/basalt/releases/tag/v0.5.0)** new Hy4flash runtime pack158.7GB not owner64GB M1 fit; Tencent weights earlier than cutoff. **UPDATED OLD [Basalt#430](https://github.com/jesdga95/basalt/issues/430)** CLOSED but maintainer's GPU-first new fix needs independent retest; still says desktop stall unsolved. **FRESH/UPDATED [oMLX#5429](https://github.com/jundot/omlx/pull/5429)/[#5425](https://github.com/jundot/omlx/pull/5425)** OPEN prefill memory guards; [#5253](https://github.com/jundot/omlx/pull/5253) OPEN quantized batch rollback temporary41→55GB. **MERGED [TensorFold#3706](https://github.com/ashhart/TensorFold/pull/3706)** Nov19 23:40Z cache miss observability, not speed. Official Chinese Qianwen Nov18/latest and Qwen HF still **NO confirmed Qwen4 Flash architecture/weights/size**; no new Paperniuk M1 commits and no full original GSQ GGUF CUDA→Metal Relay. Preserve two independent M1Max64 original GSQXXS quality floor, PC single5070Ti16/CoreUltra7/host64 pristine IQ3S historical v2 physically32K KVint8 1 slot spec1 NO DRAFT UNRUN, RX6800 NONXT16VRAM host16, May27 forecasts only. Documentation-only work; all hardware/model/config/CI require HIGH.

## Nov19 2026 12:47 EST — first single RTX5070Ti original GSQ XXS benchmark, AMD RDNA2, loader counterproof

[Strict dated watch](./RESEARCH-WATCH-2026-11-19-1247.md) · [focused analysis](./RTX5070TI-GSQ-AMD-CACHE-2026-11-19-1247.md) evidence **2026-11-19T11:43:29Z→2026-11-19T17:47:41Z**. **FRESH [Basalt#464](https://github.com/jesdga95/basalt/pull/464)** original ISTA QFN GSQ IQ3XXS on SINGLE RTX5070Ti16+62GiB RAM Ryzen9800X3D Windows, self-converted tuned MTP, PP16K4064/64K4336, weighted drafted TG166.5; NOT owner's FIRST GSQ IQ3S spec1 no draft Linux CoreUltra7 host64. **FRESH [Basalt#455](https://github.com/jesdga95/basalt/pull/455)** one RTX5080/host63 source GSQ IQ3S PP64K5219.8/TG143 vs Swift1.5 GSQ IQ3S PP5237.5/TG141, not a quality result. **FRESH [Strata#6314](https://github.com/Niko1221/Strata/pull/6314)/[#6313](https://github.com/Niko1221/Strata/pull/6313)** RX6600/6700XT gfx1032/1031 source GSQ IQ3S host62 physically4K/16K, custom rocBLAS table 1x6600 PP16K192.6→240.8, not owner gfx1030 RX6800 nonXT host16. **UPDATED OLD REBUTTAL [Basalt#430](https://github.com/jesdga95/basalt/issues/430)** matched maintainer fix retest still host-first pins70GiB and 174s desktop stall; v0.4.1 survives, so prior "fixed" was partial only. **UPDATED OLD RETRACTION [Strata#6248](https://github.com/Niko1221/Strata/issues/6248)** fresh 0.1.62 boots fast but 59K PP18.5s→64.6s after 2h uptime; original version regression claim retracted and pcie_frac tested null. **NEW OPEN [Strata#6315](https://github.com/Niko1221/Strata/pull/6315)** malformed tool param schema normalization after agent lost calls; still test exact tool result/file bytes. **NEW OPEN [oMLX#5424](https://github.com/jundot/omlx/pull/5424)** 2 of1639 long agent turns after GDN SSD sidecar eviction full re-prefills 28.8K/36.4K, propose shared system-prefix tail fallback, M5 dense27B, not owner Mac source. **Qwen4-Flash no confirmed weights/count in official Chinese Qianwen Nov18 changelog / official Qwen HF**; Linux.do users merely ask when 27B/Flash will open. **No new Paperniuk original source M1 128/259K gain and no full CUDA→Metal Relay.** Hold separate two M1Max64 IQ3XXS, main RTX5070Ti16+host64 pristine IQ3S historical v2 physically32K slot1 KVint8 spec1 NO DRAFT, RX6800 nonXT VRAM16 host16, May27 targets forecasts; documentation only, HIGH required device work.

## Nov 19 2026 06:43 EST — old Apple agent cache wins, native oMLX branch reuse merged, CUDA helper fix merged

[Strict research watch](./RESEARCH-WATCH-2026-11-19-0643.md) · [focused cache/Relay note](./M1-AGENT-CACHE-RELAY-2026-11-19-0643.md), evidence **2026-11-18T20:48:39Z→2026-11-19T11:43:29Z**. **FRESH OPEN [Splash#784](https://github.com/incoai/splash/pull/784)+[#785](https://github.com/incoai/splash/pull/785)** tail checkpoint under agent truncation and memory pressure, M2Pro32 dense27B 21 turns cumulative TTFT2002→1492s(-25%) on M1/M2 compatible fork 1.6, NOT pristine QFN GSQ XXS M1Max64 or current 1.7. **UPDATED OLD MERGED [oMLX#5251](https://github.com/jundot/omlx/pull/5251)** native dense27B M5Pro hybrid shared-tail question TTFT245K16.37→2.86s,128K~8.4→1.8s, no external Splash QFN; **[#5396](https://github.com/jundot/omlx/pull/5396)** CUDA GDN helper memory ~0.66GiB reclaimed on other RTX4090 dense27B, MERGED, not full-state Relay. **UPDATED OLD [#5398](https://github.com/jundot/omlx/issues/5398)** external Splash0.8 reported 246K cached overhead0.88→0.44s when removing redundant launcher `--activations bf16`, not innate 0.8 slowdown. **FRESH OPEN [Basalt#437](https://github.com/jesdga95/basalt/pull/437)** TWO cards5070Ti+5060Ti plus94GiB host NVFP4/DQ6 drafted physical133K PP4977, not owner single5070Ti original GSQIQ3S no draft. **FRESH OPEN [Basalt#445](https://github.com/jesdga95/basalt/pull/445)** QSA 2-pass long prefill +1.5%128K,+3.2%240K other hardware, unchanged decode; owner first test physically32K unaffected. **NEW [oMLX#5276 M1Ultra comment](https://github.com/jundot/omlx/pull/5276)** native dense27B batched2–5 +7.5–20.1% aggregate TG, NOT old M1Max source. **MERGED [Kapitsa#1322](https://github.com/nace-ai/kapitsa/pull/1322)** DFlash2 system prefix SSD exact restore after restart, M6 dense27B, not original QFN. **FRESH OPEN [Basalt#443](https://github.com/jesdga95/basalt/pull/443)** stray tool calls after thinking budget, 7/150→0/150 paired author code prompts; unmerged behavioral injected text, long runs still1/60. **Qwen4 Flash size/model files still unconfirmed** by official Alibaba/HF; no Paperniuk old M1 new release or complete CUDA→Metal source GSQ Relay. Frozen two independent M1Max64GSQXXS128/259K, first PC5070Ti16 host64 GSQIQ3S historical v2 real32K slot1 INT8KV spec1 NO DRAFT, RX6800 NONXT16VRAM host16, targets/approval HOLD.

## Nov 18 2026 15:48 EST — merged parallel tool identity, Basalt parser corruption, 5090 GSQ and M1 status

[Latest strict watch](./RESEARCH-WATCH-2026-11-18-1548.md) · [focused note](./BASALT-M1-TOOL-QUANTS-2026-11-18-1548.md) window **2026-11-18T15:11:40Z→2026-11-18T20:48:39Z**. [TensorFold#3832](https://github.com/ashhart/TensorFold/pull/3832) **MERGED20:45Z** correct parallel tool result ID mapping for QFN, not other engines. [Basalt#429](https://github.com/jesdga95/basalt/issues/429) **OPEN** literal `</parameter>` in write_file string silently truncates/duplicates file write even under grammar; #428 literal thinking-tag corruption OPEN. [Basalt#430](https://github.com/jesdga95/basalt/issues/430) post0.4.1 host-first WSL2 loading pressure **FIXED main19:56Z** not independently rebenchmarked. [#432](https://github.com/jesdga95/basalt/pull/432) RTX5090 32VRAM+61GiB host QFN IQ3XXS 29.1VRAM+22.3RAM noSSD pp64K8382/TG314 drafted (not owner single5070Ti no-draft). [Strata#6224](https://github.com/Niko1221/Strata/pull/6224) RX9070XT RDNA4 host64 QFN XXS16K PP2697/TG59.7, not RX6800 nonXT host16. [Paperniuk DS4#3](https://github.com/paperniuk/ds4/issues/3) user reports `--ane` slower prefill, no controlled numbers or new M1 commits. [Kapitsa#1322](https://github.com/nace-ai/kapitsa/pull/1322) M6 dense27B DFlash2 SSD 1902 prefix tokens restored after restart (QFN not tested); [oMLX#5408](https://github.com/jundot/omlx/pull/5408) MLX stream bug OPEN, mocked only. User side question: [ISTA HF#29](https://huggingface.co/ISTA-DASLab/DeepSeek-V4.1-Flash-1017-GSQ-RCO-GGUF/discussions/29) confirms response to Unsloth, historic not new; independent bench resolution absent. **No official Qwen4-Flash params/weights and no full source GSQ Relay.** Two separate M1Max64 IQ3XXS true128/259K, PC frozen GSQIQ3S v2 32K spec1 NO DRAFT, RX6800nonXT host16; forecast/authorization HOLD.

## Nov 18 2026 10:11 EST — original GSQ IQ3S AMD128K, agent coding cases, cached KV and tool-result order

[New strict watch](./RESEARCH-WATCH-2026-11-18-1011.md) · [focused evidence](./GSQ-IQ3S-AGENTS-CACHE-2026-11-18-1011.md). Window **2026-11-18T10:01:41Z → 2026-11-18T15:11:40Z**. **FRESH [Strata#6202](https://github.com/Niko1221/Strata/issues/6202)** original ISTA GSQ IQ3S on **two RX7800XT16 RDNA3+64GB host**, true127,784 prompt PP2494/TG56.4 drafted spec3 non-thinking max128, **NOT owner singleRX6800 NONXT host16 nor oneM1**. **FRESH [Strata#6208](https://github.com/Niko1221/Strata/issues/6208)** same GSQIQ3S on other RTX3060 host64 decodes55.6→34.0 and54.9→39.7 from0.2.7-based→0.2.15, cache hit collapse, bisection absent. **FRESH [#6213](https://github.com/Niko1221/Strata/issues/6213)** two offline human-checked 34-min Codex QFN IQ3S sessions on2×4060Ti+125GB host ~139/146 tools,112K/107K output,~97–98% cached input; permission to delegate but agent declined tight subagent coupling. **FRESH [Strata#6201](https://github.com/Niko1221/Strata/pull/6201)** opt-in persistent *expert routing* profile memory, not model self-training and not M1 Metal. **UPDATED OLD [Basalt#382](https://github.com/jesdga95/basalt/pull/382)** stream SSD cache of physically109–121K KVs,8 sessions cached returns10/16→16/16 (other dual cards, UD quant, OPEN, not a new original event). **FRESH [TensorFold#3832](https://github.com/ashhart/TensorFold/pull/3832)** proposed reorder parallel tool results by call ID before prompt render, OPEN. **FRESH [oMLX#5403](https://github.com/jundot/omlx/pull/5403)** dense27B M5Pro 128K verifier ~185→157–164ms per step, explicitly excludes M1–M4; #5401 M5 verifier+15%8-way, not owner. **Qwen4 Flash total/active/PLE first-party manifest still NONE; Paperniuk M1 DS4/Splash no new commits.** Owner original pristine GSQXXS128/259K, two separate64GB M1, first PC original GSQIQ3S historical v2 physical32K spec1 NO DRAFT, RX6800nonXT host16 and May2027 forecasts HOLD; research Markdown only.

## Nov 18 2026 05:01 EST — long-context external Splash regression, Basalt answer-cap bug, SSD/agent safety

[Strict watch](./RESEARCH-WATCH-2026-11-18-0501.md) · [Deep technical note](./AGENT-RELIABILITY-OQH-BASALT-2026-11-18-0501.md), evidence **2026-11-18T07:51:25Z → 2026-11-18T10:01:41Z**. **FRESH [oMLX#5398](https://github.com/jundot/omlx/issues/5398)** 0.8.0 external Splash UD-Q5_K_XL on other M5Ultra 246K cached request outside-engine first-token overhead **~0.45→~0.90s** vs0.7.4.dev1; maintainer bf16 default explanation rejected because flag held constant, root still open, NOT owner GSQ XXS. **FRESH OPEN [Basalt#420](https://github.com/jesdga95/basalt/pull/420)** thinking budget2500 erroneously limits *full answer* to2500 when thought closes early, Python candidate fix unmerged; misleading multi-pass reported PP also corrected in PR. **FRESH [Basalt#422](https://github.com/jesdga95/basalt/issues/422)** RTX5070Ti16+5050peer8+host64 QFN NVFP4-DQ8 *other dual GPU spec8 long262K* with SSD expert spill and17 silent exits25h, proposed peer-link explanation unverified, NOT owner single5070Ti GSQ IQ3S32K spec1. **UPDATED OLD [Strata#6160](https://github.com/Niko1221/Strata/issues/6160)** recent 09:52 comment describes 4/4 SIGSEGV on contributor PIPED_MTP+DF2 parallel and revised unmerged guard; **FRESH [Strata#6197](https://github.com/Niko1221/Strata/pull/6197)** AMD RX6900XT gfx1030 unrelated Qwen3.6 all-IQ4XS PP1.65x; explicitly NOT owner QFN GSQIQ3S IQ4NL/Q2_0 down or RX6800 nonXT host16. **FRESH [oMLX#5397](https://github.com/jundot/omlx/issues/5397)** other M4Pro24/RC1 MTP after23K prefill silently dies under memory pressure; cause unknown; **FRESH [TensorFold#3778](https://github.com/ashhart/TensorFold/issues/3778)** cached Metal wired limit stale and [#3770](https://github.com/ashhart/TensorFold/issues/3770) zero-known budget says fits. **NO official Qwen4-Flash weights/count**, **NO Paperniuk M1 commits**. Retain two independent M1Max64 source GSQXXS actual128K PP278/TG34.2 &259K PP258/TG31.7; frozen PC original pristine ISTA GSQIQ3S historic v2 32K one slot INT8KV spec1 NO DRAFT; RX6800nonXT VRAM16/host16; Relay not proven. Docs only, HIGH authorization for device work.

## Nov 18 2026 02:51 EST — oMLX 0.8.0 shipped, oQh merged, source residency and agent ID correctness

[Full strictly dated watch](./RESEARCH-WATCH-2026-11-18-0251.md) · [focused evidence](./OMLX08-OQH-RELAY-TOOL-ORDER-2026-11-18-0251.md). Window **2026-11-18T00:54:00Z → 2026-11-18T07:51:25Z**. **FRESH RELEASE** [oMLX0.8.0](https://github.com/jundot/omlx/releases/tag/v0.8.0) published06:40Z: native partial-layer NVIDIA/second-Mac Prefill Accelerator and merged QFN oQh, not external pristine GSQ GGUF Splash; other M3Ultra512GB+2RTXA6000 64K QFN oQ4e PP1370→3928, **NOT owner M1Max64+5070Ti16**. **FRESH MERGED** [oQe #5292](https://github.com/jundot/omlx/pull/5292)05:09Z, [oQh #5317](https://github.com/jundot/omlx/pull/5317)05:16Z, [prefill oQh #5391](https://github.com/jundot/omlx/pull/5391)05:28Z: dense27B oQ3 12.2GiB FLORES KL0.066→0.040, QFN minimum oQ2 **70.8GiB > single64GB** (and below GSQ quality floor). **OPEN** [#5396](https://github.com/jundot/omlx/pull/5396) 27B 4090 CUDA GDN conv-slice memory22layers17.79→17.13GiB, not original QFN Relay. **OPEN** [Basalt#415](https://github.com/jesdga95/basalt/pull/415) QAD RTX5090 ABBA+2.6% but community weighted-0.3%, not owner frozen original IQ3S no-draft. **FRESH REPRODUCED** [TensorFold#3775](https://github.com/ashhart/TensorFold/issues/3775) tool results reversed cause wrong mapping despite correct IDs, local patch only, critical HaikuSwarm/Molt fixture. **FRESH RELEASE** [Kapitsa0.2.37](https://github.com/nace-ai/kapitsa/releases/tag/v0.2.37) other M5/M6 27B agent gain, no M1 source benchmark. **REDISCOVERED correction** Basalt0.4.1 GitHub tag actually published Nov16 16:09Z. **NO official Qwen4 Flash size or weights** and **NO new Paperniuk M1 release/commit** this window. Owner GSQXXS128/259K targets, frozen first RTX5070Ti original GSQIQ3S v2 32K INT8KV one slot spec1 off, RX6800 nonXT host16GB and Relay gate HOLD. Docs only; HIGH approval for hardware.

## Nov 17 2026 19:54 EST — M1 GSQ fidelity counterexample, Basalt QAD, CUDA/Metal and agent cache

[Full new watch](./RESEARCH-WATCH-2026-11-17-1954.md) · [focused note](./M1-GSQ-BASALT-QAD-RELAY-2026-11-17-1954.md). Evidence window **2026-11-17T13:50:06Z→2026-11-18T00:54:00Z**. FRESH Paperniuk M1 dense27B MLX4 [#70](https://github.com/paperniuk/splash/pull/70) decode B1 GPU step -4.74% but **5/8 greedy transcripts differ** and reviewer M2Max **IQ3_XXS GGUF output kernel +2.0% slower**; no original QFN GSQ128/259K M1 nor Splash1.7 port. FRESH [Basalt #412](https://github.com/jesdga95/basalt/pull/412) QFN IQ3_S single RTX5070Ti drafted TG135.9, PP65K4303, but **112GiB host** and different pack/flags, cannot replace owner 64GB no-draft historical-v2 first test. NVIDIA QAD [Basalt #406](https://github.com/jesdga95/basalt/pull/406) merged Nov18 00:23Z: 122.6GiB QFN trained pack, PPL-4.5% yet BF16 KL+34%, not owner-resident or GSQ fidelity. Strata [#6171](https://github.com/Niko1221/Strata/issues/6171) other-host first warm route-prior premature EOS risk; Splash [#781](https://github.com/incoai/splash/pull/781) agent TTFT fairness improved without coding-check improvement, and [#706](https://github.com/incoai/splash/issues/706) client-mutated prompt/image history can mimic long cache loss. oMLX native CUDA helper still not original GGUF Splash engine, [#5384](https://github.com/jundot/omlx/pull/5384) NVFP4 SSD PLE specifically refuses helper. NO new official Qwen4 compact weights, dual M1 source-GSQ gain, or owner experiment. Maintain quality floor, first Basalt spec1 plan and May2027 forecast; documentation only.

## Nov 17 2026 08:50 EST — Splash1.7 SHIPPED upstream, Basalt deterministic QFN, 128K agent KV

[Full strict watch](./RESEARCH-WATCH-2026-11-17-0850.md) · [deep note](./SPLASH17-BASALT-CACHE-2026-11-17.md). Cutoff 2026-11-17T11:51:16Z→**2026-11-17T13:50:06Z**. **FRESH SHIPPED upstream [Splash1.7.0](https://github.com/incoai/splash/releases/tag/1.7.0)** published Nov17 12:42:53Z after #769 merge12:13Z/#780 merge12:14Z; release macOS arm64 and DMG assets. M5Pro64 27B recorded pi/Codex median decode **1.46×**, request **1.23×** vs1.6.2 dev build; GDN cached state152.6→46.9MiB **lossy** INT8 by default, choose --cached-states exact + --verify-rows all for fidelity/repeatability. **NO Paperniuk M1 port/commit or source GSQXXS 128/259K speed.** **FRESH Basalt** [clock-free QFN draft policy](https://github.com/jesdga95/basalt/commit/7b6a26a649878488c00c8414bbedbee8ae66b324) fixes run-to-run greedy/seeded draft-choice differences; concurrent arrival still varies. [8-gram suffix index](https://github.com/jesdga95/basalt/commit/97bf1f168eeb717f5cefbffcb1d5f8915ba0d450) OTHER RTX5090 dense27B 33K file edits TG518→595 &555→626, not owner no-draft first. **FRESH OPEN** [oMLX #5359](https://github.com/jundot/omlx/pull/5359) M5Pro64 128K dense27B reduce first token~80–140ms, [#5357](https://github.com/jundot/omlx/issues/5357) keep previous live 128K KV restore233–296→38–45ms but ~4GB RAM held, not merged. **FRESH AMD [Strata #6147](https://github.com/Niko1221/Strata/issues/6147)** Navi32 16GB/64GB host QFN IQ3S ~40TG for ~25h reported unverified logs, user RX6800 nonXT+host16GB NOT comparable. **UPDATED OLD Strata [#5500](https://github.com/Niko1221/Strata/pull/5500)/[#6142](https://github.com/Niko1221/Strata/pull/6142)** L2 disk/agent gateway reuse and cost-based admission on other W7900 48GB, OPEN. **FRESH vLLM [#61051](https://github.com/vllm-project/vllm/pull/61051)** MERGED 13:34Z removes GPU CoW cache gather-memory spike, GB200 single kernel copy 83.7→3.03ms, 35B async wave1383→1148ms, other hardware. **Qwen4** no new official compact Flash/27B/35B open weight/size, only Max and smaller-open commitment. Paperniuk DS4/Splash no commits. Owner two M1Max64 pristine ISTA GSQXXS physical128K PP278 TG34.2/259K PP258 TG31.7 unchanged; frozen first RTX5070Ti16+64GB Basalt original GSQIQ3S v2 physical32K INT8KV slot1 spec1 NO DRAFT; RX6800 nonXT+16GB host unchanged. Docs only, HIGH for hardware/model work.

## Nov 17, 2026 06:51 EST — fresh RTX5070Ti + two-Mac design + Splash1.7 research

[Full watch](./RESEARCH-WATCH-2026-11-17-0651.md) · [Deep note](./DUAL-MAC-5070TI-SPLASH-2026-11-17.md). Previous cutoff 2026-11-16T15:58:46Z, NEW **2026-11-17T11:51:16Z**. **FRESH Basalt single5070Ti16 community** [#394](https://github.com/jesdga95/basalt/pull/394) NVFP4 weighted TG78.4 and [#401](https://github.com/jesdga95/basalt/pull/401) IQ3XXS **100.4TG**, both Windows **96GB host**, int8KV, configured max66661 and DRAFT; **NOT owner original pristine ISTA GSQ IQ3_S v2 true32K 64GB host spec1 NO DRAFT**. **FRESH OPEN [TensorFold#3688](https://github.com/ashhart/TensorFold/pull/3688)** two M5 Ultra EACH256GB TB5 FlashNext MLX6bit replicated whole decode / split PP paired drafted51.1→115.3TG, plain26.3→87.1, single node126.4TG; **not 2 separate M1Max64 TB4**. **FRESH OPEN upstream [Splash#780](https://github.com/incoai/splash/pull/780)** M5Pro64 QFN2K decode1.14× one/1.28× 4 lanes, dense27B recorded agents median1.23× request; cached GDN INT8 lossily 152.6→46.9MiB, exact opt-in, not Paperniuk M1 release. **UPDATED OLD [Paperniuk#63](https://github.com/paperniuk/splash/issues/63)** M1 idle first request16.9TG after2d; severe decay linked to 150–220K SSD-KV agent tasks, no full fix proof. **UPDATED OLD [oMLX#5317](https://github.com/jundot/omlx/pull/5317)** same-byte oQh dense27B quality proxy improves, QFN oQ2 weights70.8GiB >M1Max64 and Splash/helper unsupported. **FRESH [Strata#6136](https://github.com/Niko1221/Strata/issues/6136)** +9token append at67K re-reads16,754 and 6.4× slower than older engine; [Kapitsa#1302](https://github.com/nace-ai/kapitsa/pull/1302) fixes KV-grow admission; [Basalt#391](https://github.com/jesdga95/basalt/issues/391) grammar mask CUDA-stream ordering fixed; [vLLM#65186](https://github.com/vllm-project/vllm/pull/65186) GDN checkpoints exported, not owner Relay. **Qwen4** no new official Flash/27B/35B weights/sizes, just prior Max and smaller-open commitment. Owner two M1Max64 original GSQXXS physical128K PP278/TG34.2 &259K PP258/TG31.7 HOLD, first PC frozen, secondary RX6800 nonXT host16; doc-only, HIGH for hardware/model work.

## November 16, 2026, 10:58 EST — RX6800XT, oMLX long-context cache, precise quant progress

[New watch](./RESEARCH-WATCH-2026-11-16-1058.md) · [deep note](./RX6800-OMLX-BASALT-2026-11-16-1058.md). Window 2026-11-16T13:48:42Z→**2026-11-16T15:58:46Z**. No new official Qwen4 Flash/27B/35B checkpoint/size; official Qwen4-Max and future smaller open weights from previous watch still unchanged. **FRESH owner-adjacent** [Strata #6093](https://github.com/Niko1221/Strata/pull/6093) one/two *RX6800 XT* 16GB with **62GB host** GSQ IQ3S, one-card tuned 4KPP585,16KPP782, decode16K34.4, 2-card4KPP595,16KPP961, decode16K48.5; CPU prefill share biggest benefit; **NOT owner RX6800 non-XT host16GB**. [oMLX #5321](https://github.com/jundot/omlx/pull/5321) OPEN long quantized KV join/leave and #5253 combined prevents 2×245K 27B M5Pro64 crashes at55GiB; [#5322](https://github.com/jundot/omlx/pull/5322) OPEN prevents infinite memory requeue. **UPDATED OLD** [oMLX #5292](https://github.com/jundot/omlx/pull/5292) Qwen27B oQe correlated rounding same-size improves BF16 KL and code proxy, QFN oQ4e FLORES KL−8.9% but no agent quality; [#5317](https://github.com/jundot/omlx/pull/5317) oQh rotated row scale OPEN no QFN pack, Splash/ANE/helper refuse. **FRESH** [Basalt 0.4.1 version commit](https://github.com/jesdga95/basalt/commit/d3b75742967c7f9fd892c6894a2b9ac6e36e0cf3), no verified GitHub tagged release, new host RAM planner and prefix id fixes; [#382](https://github.com/jesdga95/basalt/pull/382) OPEN streamed SSD conversation cache (other dual GPU), [#387](https://github.com/jesdga95/basalt/issues/387) faulty batch `dl=1.0` metric despite valid drafts. **FRESH** [TensorFold #3587](https://github.com/ashhart/TensorFold/pull/3587) OPEN 4× Arc Pro B70 XPU TP4 QFN MLX Q4g32 128K MTP decode113tok/s, physical full262K PP359; NOT owner rigs. **UPDATED OLD hardware caution** [Strata #5751](https://github.com/Niko1221/Strata/issues/5751) RTX5070Ti graph warm-up power-off different Windows machine and new unrelated Radeon780M warmup trigger; not Basalt proven problem. **FRESH** [Splash #779](https://github.com/incoai/splash/issues/779) unified RAM/replay suspension design, no deployed code; [vLLM #67965](https://github.com/vllm-project/vllm/pull/67965) OPEN hidden-state KV connector, not QFN Relay. **HOLD** owner M1 Max pristine GSQXXS physically128K PP278/TG34.2 and259K PP258/TG31.7, two separate64GB; frozen Basalt RTX5070Ti16+64GB pristine GSQ IQ3S historical v2 `.basalt` true32K INT8KV slot1 spec1 NO DRAFT; RX6800 nonXT+host16. No owner machine/model changes.

## Nov 16 2026 08:48 EST — official Qwen4-Max GA, smaller open-weights promise; Relay fix and M1 tracking

[Strict watch](./RESEARCH-WATCH-2026-11-16-0848.md) · [Deep evidence note](./QWEN4-RELAY-M1-QUANT-2026-11-16.md). Prior strict cutoff 2026-11-15T17:52:37Z; NEW **2026-11-16T13:48:42Z exact request time**. **FRESH OFFICIAL** [Alibaba Qwen4-Max press release](https://www.alibabacloud.com/en/press-room/alibaba-unveils-qwen4-max): November16 GA `qwen4-max` API, 2.4T total/71B activated, 1M, native vision, **smaller Qwen4 open-weight models explicitly promised**, **NO official Flash/27B/35B checkpoint/params/date**. Qwen4Max weights not open, do NOT assign its params to Flash. **FRESH merged** [oMLX#5316](https://github.com/jundot/omlx/pull/5316) CUDA helper0.1.5 fixes prefix-cache text positions, MLX memory cache growth and 3-bit expert gather on M3Ultra+DGXSpark QFN oQ4e: free memory after 3×99K3.8→40GiB, PP99K1827→1826 flat, **not owner Relay**. **FRESH OPEN** [Paperniuk Splash#66](https://github.com/paperniuk/splash/pull/66) auto-paired ANE M1Max32 dense27B MLX4 prefill 1024/1536/2016 rows TTFT−13.5/−16.3/−16.9% after second calibration start; numerical drift and memory cost, not GSQXXS. **UPDATED OLD** [Splash#63](https://github.com/paperniuk/splash/issues/63) contributor >12h v1.6.1-m1.1 clean, prior24h slowdown not fully disproven. **REDISCOVERED older** [sady4850 MLX GPTQ 27B](https://huggingface.co/mlx-community/Qwen3.8-27B-GPTQ-4bit) same15GB size MLX Q4, BF16 chat KL0.1906→0.1002, independent M2Max coding-agent replay78 turns same calls31%→44% vs Q8, NOT task success. [vLLM DSpine#67094](https://github.com/vllm-project/vllm/pull/67094) OPEN H100 BF16 C8 acceptance, not owner. **FRESH WARNING** [Strata#6085](https://github.com/Niko1221/Strata/pull/6085) exact IQ3 gate/up AVX512 optimization but independent SIGILL before main on AVX2 even when disabled. [oMLX#5312](https://github.com/jundot/omlx/pull/5312) merged benchmark batch overstatement correction; [Strata#6034](https://github.com/Niko1221/Strata/pull/6034) OPEN disk parked-cache restoration with corruption accounting caveat; [Splash#778](https://github.com/incoai/splash/pull/778) prototype QFN RAM-only recurrent/draft continuation synthetic, no live handoff. Owner original pristine GSQXXS M1Max64 physically128K PP278/TG34.2,259K PP258/TG31.7 HOLD; dual IQ3S, Relay,3–5correct agents unmeasured. Frozen first PC pristine original GSQIQ3S .basalt true32K one slot INT8KV spec1 NO DRAFT, RTX5070Ti16+host64, RX6800 nonXT host16, unchanged. Docs only; HIGH required for hardware/model actions.

## Nov 15 2026 12:52 EST — Paperniuk Splash 1.6.1-m1.1 and persistent agent reliability

[Full research watch](./RESEARCH-WATCH-2026-11-15-1252.md) · [Deep M1 / agent investigation](./SPLASH-M1-1611-AND-AGENT-2026-11-15.md). Previous strict cutoff 2026-11-15T15:49:00Z; NEW strict cutoff **2026-11-15T17:52:37Z exact user timestamp**. FRESH [Paperniuk Splash 1.6.1-m1.1](https://github.com/paperniuk/splash/releases/tag/1.6.1-m1.1) published16:35Z; merged [#65](https://github.com/paperniuk/splash/pull/65) fixes M1Max streamed FlashNext GSQXXS expert-load command ordering/startup, not long context decode; [#64](https://github.com/paperniuk/splash/pull/64) OPT-IN ANE paired prefill **M1Max64 dense27B MLX4** 16.7K203→241 PP (+19%), 7K215→255 (+18%), 560175→166 (−5%); different numerical path, same4bit GPU reference KL0.00057/top1 99.2%, no QFN source/262K output. [#63](https://github.com/paperniuk/splash/issues/63) 24h slow decode/growth paused UNFIXED. Paperniuk DS4 m1-flash-next no strict-window commits. FRESH [Qwen Code#15959](https://github.com/QwenLM/qwen-code/pull/15959) interrupted user prompt+paired tool history retention; [Strata#6044](https://github.com/Niko1221/Strata/pull/6044) OPEN expert cache / idle multi-slot reclaim on other RTX2080Ti22, not owner; [Kapitsa#1277/1279](https://github.com/nace-ai/kapitsa/issues/1277) Qwen3.6-35B UD-IQ2XXS missing tool-call opener, parse fallback OPEN; [Kapitsa#1275/1276](https://github.com/nace-ai/kapitsa/pull/1275) M6/M5Pro optimizations MERGED, not M1 transferable. [Basalt#375](https://github.com/jesdga95/basalt/pull/375) dual5090 NVFP4 cache-resident TG511 vs spill191 OTHER, [Basalt#360](https://github.com/jesdga95/basalt/issues/360) DSpine request closed no implementation. [llama.cpp#32348](https://github.com/ggml-org/llama.cpp/issues/32348) cached required-tool failure on other 9B model. REDISCOVERED [ConceptCountry edited Qwen27B](https://concept.country/research/weight-space-programming) Nov8 author claims LiveCodeBench+13pp but Q4 quant **not evaluated**, independent proof missing. Official Qwen4 Max Preview Nov11 API only; NO new official Flash/27B/35B weights. HOLD original GSQXXS 2021M1Max64 physically128K PP278/TG34.2,259K PP258/TG31.7; Relay/dualM1IQ3S/3–5 correct agents unmeasured. HOLD frozen first Basalt pristine original GSQIQ3S RTX5070Ti16 host64 true32K INT8KV spec1 OFF. Secondary RX6800 nonXT host16GiB. No owner hardware/CI/model actions.

## Nov 15 2026 ~10:49 EST — M1 verify kernels, 27B agent caveats, Qwen4 negative watch
[New dated watch](./RESEARCH-WATCH-2026-11-15-1049.md) · [M1/quant technical note](./M1-VERIFY-QUANT-QUALITY-2026-11-15.md). Prior strict cutoff2026-11-15T14:32:00Z; NEW strict cutoff **2026-11-15T15:49:00Z minute precision**. **FRESH** [oMLX#5304](https://github.com/jundot/omlx/pull/5304) OPEN M1 Ultra 6/8-bit 2-4-row verify qmv: Qwen3-4B 6bit concurrent2–4 best-round total gain27–42%, changes fp16 reductions, NOT owner M1Max originalGSQXXS QFN long-context/MTP proof. **UPDATED OLD** [oMLX#5300](https://github.com/jundot/omlx/pull/5300) new CI hook fix; attention micro improvements not end2end. **FRESH** [Kapitsa#1276](https://github.com/nace-ai/kapitsa/pull/1276) M5 Pro plain27B MLX4 cached26–63 rows PP208–301→150–173ms; M5 matrix hardware DOES NOT apply M1. **UPDATED OLD** [Kapitsa#1231](https://github.com/nace-ai/kapitsa/issues/1231) unresolved M4Pro27B KQuant Pi loops; [Splash#772](https://github.com/incoai/splash/pull/772) EINTR persistent-cache startup CI green and READY/OPEN, no speed test; [Strata#6032](https://github.com/Niko1221/Strata/pull/6032) damaged-tool recovery OPEN, live agent test absent. **FRESH** [Qwen Code#17185](https://github.com/QwenLM/qwen-code/pull/17185) merged verifier isolation/atomic watch bookkeeping, Molt design analogue; [Basalt#362](https://github.com/jesdga95/basalt/pull/362) merged OTHER dual5090 UD-IQ1_M peer-access extreme bench not owner; [TensorFold#3442](https://github.com/ashhart/TensorFold/pull/3442) OPEN M5Ultra GLM bit-equal−127 launches/window, NOT QFN. **REDISCOVERED older** [llama.cpp#15550](https://github.com/ggml-org/llama.cpp/pull/15550) target-bpw imatrix Pareto/Lagrangian tensor bits, 93% of authors' 238 KLD tests same/better, no owner model test or GSQ equivalence. OFFICIAL QwenCloud Nov11 qwen4-max-preview API still only supported Qwen4 launch; [official Qwen HF](https://huggingface.co/Qwen) no new Flash/27B weight listing; 35B-A3B remains unsupported rumor. Direct Paperniuk DS4 m1-flash-next/Pap Splash/antirez DS4/upstream Splash/oMLX main checked: no commits in strict window. HOLD actual original GSQXXS 2021 M1Max64 physically128K PP278/TG34.2;259K PP258/TG31.7 near57GiB; dual GSQIQ3S/3–5 agents/Relay not validated. HOLD owner frozen Basalt original GSQIQ3S source v2 true32K INT8KV one slot spec1 NO DRAFT; RX6800 nonXT host16GiB; no owner code/hardware/CI actions.

## Nov 15 2026 ~09:32 EST — Qwen4 rumored sizes / Flash forensic research
[Full primary-source rumor assessment](./QWEN4-SIZE-RUMOR-FORENSICS-2026-11-15.md) · [dated watch](./RESEARCH-WATCH-2026-11-15-0932.md). Official Qwen4-Max Preview API Nov11 only; conference **reported** Max/Plus/Flash/27B names with NO Flash parameter count. Existing Qwen3.8 Flash-Next OFFICIAL **125B main/6B active+51B ngram+4B MTP** is architecture preview, not Qwen4-Flash size announcement. Qwen4-35B-A3B secondhand A3B test has no total-size or official model id; genuine third-party Whittle Qwen3.8 35.1B/3B-active Qwen4Exp with 10B memory table (21.3GB Q4) is only feasibility evidence, NOT a Qwen checkpoint. Qwen-code 1M family default, qwen4.5-max and omni-120b-think fixtures do NOT confirm actual sizes; cited Intel XPU primary kernel PR unavailable. Many third-party Qwen4 HF model names are empty placeholders. If Qwen4-Flash resembles current original GSQXXS source model, near57GiB at actual259K on M1Max64 makes even modest parameter growth difficult; 35B class would be much more comfortable if quality meets gate. Two Macs separate64GB. No owner execution, no quality floor changes. Documentation cutoff 2026-11-15T14:32:00Z minute-resolution.

## Nov 11 2026 22:49 EST — new M1Max ANE 27B, Ornith35B, dense27B Q5 KQuant, Basalt hang, MACaQ

[Full strict watch](./RESEARCH-WATCH-2026-11-11-2249.md). Previous 2026-11-11T18:25:32Z; NEW STRICT CUTOFF **2026-11-12T03:49:45Z**. FRESH [Kapitsa#1194](https://github.com/nace-ai/kapitsa/issues/1194) real 2021 M1Max32GB dense27B4bit NeuralEngine prefill 4K129–134→225–236PP (1.7–1.76x),16K124→173PP(1.4x), decode unchanged; **greedy wording changed 2/2 and logit-quality gate missing**, NOT original QFN source. FRESH [Kapitsa#1198](https://github.com/nace-ai/kapitsa/issues/1198) Ornith1.5-35B-A3B native MLX4 19.51GB on M1Max32, no draft101–103TG, with DFlash2 code198TG, prose106TG, deterministic greedy drift, no hard code evaluation; GGUF import+2.4GB and 32K KV fails on 32GB. FRESH [Kapitsa#1210](https://github.com/nace-ai/kapitsa/pull/1210) dense27B Q5 KQuant new opt-in catalog candidate20.69GB model+3.85GB drafter+0.24GB MTP=24.77GB, **no 27B GPU proof yet**; 9B drafter attach51.6→144.3TG is draft ON/OFF, not KQuant intrinsic. FRESH [Kapitsa#1199](https://github.com/nace-ai/kapitsa/pull/1199) M5 matrix units dense27B 5bit prefill time−34% at4K, **does not apply M1**. FRESH [Basalt#325](https://github.com/jesdga95/basalt/issues/325) OTHER Windows5060Ti96GB UD-IQ4XS spec12, long coding agent 78K/127K sessions hang between requests, no watchdog; not owner's GSQIQ3S frozen32K spec1. FRESH [oMLX#5180](https://github.com/jundot/omlx/issues/5180) CUDA/Metal helper auto layer memory reserve 8GB inadequate for GLM5.3, transient16GB; not exact QFN but Relay admission caution. UPDATED OLD [Splash DSpine#731](https://github.com/incoai/splash/pull/731) M5Pro DSpine16 some clone gain11–12% but agent/mixed warm quality and throughput unqualified, no default. MACaQ Huawei dense27B IQ4XS14.96GB claimed KL0.036784 vs Bartowski0.104170 in one author eval; different Bartowski published0.0188 measurement not comparable; **cannot claim Q5-equivalence**; no new repo update. Qwen4-Max API preview already previous watch, no official open-weight Qwen4-27B/Flash. Two independent M1Max64 originalGSQXXS source historical DS4 true128K PP278/TG34.2,259K PP258/TG31.7 unchanged. First-PC Basalt original GSQIQ3S v2 source SHA TRUE32K INT8KV one slot spec1 NO DRAFT, HIGH approval only. No user hardware actions or CI.

## Nov 11 2026 13:25 EST — actual Qwen4-Max API preview, merged CUDA→Metal prefill, Splash1.6.1, old M1 compiler diagnosis

[Strict watch](./RESEARCH-WATCH-2026-11-11-1325.md) · [CUDA-to-Metal Relay research](./RELAY-OMLX-CUDA-METAL-2026-11-11.md) · [Old M1 compatibility](./M1MAX-SPLASH-161-2026-11-11.md) · [Qwen4 & quant radar](./QWEN4-KQUANT-2026-11-11.md). Previous 2026-11-10T19:19:15Z; NEW STRICT CUTOFF **2026-11-11T18:25:32Z**. FRESH official [Qwen4-Max preview](https://www.alibabacloud.com/help/en/model-studio/newly-released-models) Nov11 `qwen4-max-preview` 1M context TokenPlan-only through Nov25, **NO open weights**. FRESH [oMLX#5163](https://github.com/jundot/omlx/pull/5163) MERGED Nov11 06:27Z CUDA NVIDIA Docker prefill helper, OTHER M3Ultra512GB + 2×A600048GB 2.5GbE PP dense27B405→2079 and QFN1388→3574; approximate CUDA/Metal rather than byte parity, lookup tests only, NOT owner 5070Ti→M1 source GSQ Relay. FRESH [Splash1.6.1](https://github.com/incoai/splash/releases/tag/1.6.1) tagged 11:50Z, 28.8GB PLE streamed by default, M5 optimizations **NOT** exact 2021 M1; [Paperniuk M1Max issue#62](https://github.com/paperniuk/splash/issues/62) finds cold Metal JIT blocking engine55–77s, off-loop prototype167 requests no timeouts with dense27B FP16 but full tests outstanding and long20K PP120. FRESH Paperniuk M1 Apple7 [PR#58](https://github.com/paperniuk/splash/pull/58) dense27B MLX4 1-row GPU step−2.77%, [#60](https://github.com/paperniuk/splash/pull/60) −1.61%, source GSQ XXS untested. FRESH [Kapitsa#1188](https://github.com/nace-ai/kapitsa/pull/1188) MERGED15:48Z `flash-next:kquant` QFN MLX4 pack **105.86GB > 64GB**, cannot single-M1; no GPU catalog benchmark, not pristine GSQ. FRESH [Splash#737](https://github.com/incoai/splash/pull/737) compile-validated multi-turn coding runner 25/48 vs29/48 passed, 4.5% speed diff within 6.3% noise; [#738](https://github.com/incoai/splash/pull/738) branch tokenizer reuse micro14.74→0.38ms, combined stack end2end not isolated; [#741](https://github.com/incoai/splash/pull/741) foreground first-burst TTFT regresses395→536ms, DON'T deploy. FRESH [oMLX#5161](https://github.com/jundot/omlx/issues/5161) Qwen3.6 tool choice expected24/40→10/40 in 0.7.3 despite faster decode, cause unknown, underscores agent tooling. FRESH [Basalt#317](https://github.com/jesdga95/basalt/pull/317) OTHER RTX5060Ti16 +126GiB RAM NVFP4 short preset91.6 TG, NOT owner 5070Ti64 originalGSQ IQ3S first spec1. Kapitsa0.2.34 and0.2.35-rc1 released, still no source Apple7 GGUF IQ3XXS validated. Original baseline two M1Max32GPU64 EACH, sourceGSQXXS DS4 128K PP278/TG34.2 and259K PP258/TG31.7 historical; dualIQ3S /3–5 xHigh correct agents UNMEASURED. Owner RTX5070Ti16/CoreUltra7/64GB original .basalt GSQIQ3S TRUE32K INT8KV spec1=NO DRAFT CPU-double/full tool gates HIGH. RX6800 nonXT host16GB. Gosset private packed13.8GB independent loader/code still absent. No owner hardware/model/CI actions.

## Nov 10 2026 14:19 EST — M1–M4 FlashNext kernels, oMLX DFlash2, GSQ quant A/B, KQuant catalog and Relay mixers

[Strict watch](./RESEARCH-WATCH-2026-11-10-1419.md) · [Apple7 Metal focus](./QFN-APPLE7-METAL-2026-11-10.md) · [GSQ/KQuant/Relay detailed](./GSQ-KQUANT-RELAY-2026-11-10.md). Prior 2026-11-10T14:55:03Z; NEW STRICT CUTOFF **2026-11-10T19:19:15Z**. FRESH [TensorFold#2784](https://github.com/ashhart/TensorFold/pull/2784) QFN MLX4 group32 M3Ultra grouped expert decode window≥5 copy256.6→276.3TG +7.7%, code/prose flat, hashed exact; applies in theory M1–M4 but **NO M1 SOURCE GSQ experiment**. FRESH [TensorFold#2760](https://github.com/ashhart/TensorFold/pull/2760) scale index16bit M3Ultra code192.6→197 (+2.3%), but +7.3GiB RAM and+4s load before original arrays freed; no source GGUF. FRESH [oMLX#5158](https://github.com/jundot/omlx/pull/5158) adds QFN paired DFlash2 and PLE rollback, M4Max screenshot not controlled; [oMLX#5160](https://github.com/jundot/omlx/pull/5160) better short request chunk fairness on M5Pro, not owner. FRESH [Strata#5728](https://github.com/Niko1221/Strata/pull/5728) and [#5732](https://github.com/Niko1221/Strata/pull/5732) SAME RTX508016/127GB host source ISTA GSQ IQ3S short78.7/4K72.6/16K70.8TG vs XXS89.6/79.9/79.1TG; PPXXS slower and wide/noisy, configured262K not physically tested, not original .basalt spec1. FRESH [Kapitsa#1153](https://github.com/nace-ai/kapitsa/pull/1153) MERGED17:59Z opt-in dense27B 4bit KQuant with KL0.0349 vs0.0544, sampled TG72.5 vs80.0 slower, greedy91 vs82.8 faster on M5Pro, DFlash2 mismatched post-catalog. FRESH [TensorFold#2791](https://github.com/ashhart/TensorFold/issues/2791) stripped reasoning on client 34K cache resume collapses34.3K→7.4K TTFT0.2→84–86s, model dense27B M3Ultra; agent serialized history correctness. FRESH [vLLM#66870](https://github.com/vllm-project/vllm/pull/66870) QFN GDN/QSA whole mixer replication inter-node RTX PRO6000 25GbE TP2 conc32 +33% throughput, TP4+49% but QSA rank ordering not deterministic and no cross-rank parity; NOT CUDA5070Ti→M1 Relay. FRESH [TensorFold#2761](https://github.com/ashhart/TensorFold/issues/2761) dense27B M5Max128 swapping 262K startup reserves67.3GB and panic, memory admission critical. NEGATIVE no official Qwen4 true downloadable checkpoint, original Gosset gated decode unverified, no M1 old original GSQ new actual owner device. Owner two M1Max32GPU64 sourceGSQXXS minimum, DS4 physically128K PP278/TG34.2 &259K PP258/TG31.7 unchanged, dualGSQIQ3S targets and3–5 correct xHigh remain UNMEASURED. Owner PC pristine GSQ IQ3S Basalt spec1 INT8KV actual32K full tool parity HIGH only; secondary RX6800 nonXT host16GB. No hardware actions.

## Nov 10 2026 09:55 EST — new NVFP4 KV, KQuant quality, QFN indexed Metal, agent KV prefix sharing

[Strict watch](./RESEARCH-WATCH-2026-11-10-0955.md) · [Basalt fidelity detail](./BASALT-NVFP4-KV-2026-11-10.md) · [Metal quant/cache detail](./METAL-KQUANT-KV-SHARE-2026-11-10.md). Previous 2026-11-10T11:47:57Z; new strict cutoff **2026-11-10T14:55:03Z**. FRESH [Basalt#314](https://github.com/jesdga95/basalt/pull/314) OPEN other 2×RTX5080 NVFP4 KV QSA saves262K elastic memory3.30→1.98GiB but vs INT8 PP64K8051→6389 and conv TG205→174, BF16-KLD 0.0667→0.0844, top1 91.71→90.77%, do NOT change frozen source GSQ IQ3S first-PC INT8/spec1. FRESH [Kapitsa#1151](https://github.com/nace-ai/kapitsa/pull/1151) OPEN dense27B KQuant KL0.0544→0.0349, top1 91.2→92.9%, GSM8K not significant, **speed held due missing MTP config**; new 35B-A3B separate KQuant record [#1148](https://github.com/nace-ai/kapitsa/pull/1148) MERGED and catalog [#1149](https://github.com/nace-ai/kapitsa/pull/1149) OPEN/private repo. FRESH [TensorFold#2751](https://github.com/ashhart/TensorFold/issues/2751) QFN MLX4/32 16bit scales+bias indices 10% fewer weight bytes, M3Ultra drafted +3.2% but prototype +7.3GiB resident (not old M1 feasible yet). FRESH [TensorFold#2756](https://github.com/ashhart/TensorFold/pull/2756) OPEN dense27B complete immutable KV prefix pages shared between agent checkpoints; host tests only, device M3/M5 pending. UPDATED OLD [TensorFold#2725](https://github.com/ashhart/TensorFold/pull/2725) M5Ultra cache-filled prefill TTFT−3.5%/−5.9% with 360 token hashes equal, READY-TO-LAND comment but still OPEN. UPDATED OLD [Basalt#282](https://github.com/jesdga95/basalt/pull/282) older Windows 5070Ti source GSQIQ3S true120K spec4 staging72→76.9TG, FRESH Nov10 quality comment KLD 0.21948→0.22074, top1 87.90→87.82%; never first frozen 32K/spec1. FRESH [Basalt#313](https://github.com/jesdga95/basalt/issues/313) OTHER 5090 183GiB host high Q6/Q8 864K needle retrieval (not xHigh); cgroup caps can collapse TG95→6. [antirez DS4#1340](https://github.com/antirez/ds4/pull/1340) OPEN chunk-aligned continued checkpoint cuts redo5307→1211 tokens on OTHER DeepSeek V4, not old M1 source QFN. NEGATIVE no verified official Qwen4 weights; third-party Qwen4-named placeholders not releases. Gosset decoder/physical load unverified, no new qualifying model. Owner 2×separate M1Max32GPU64 source originalGSQXXS physical128K278PP34.2TG and259K258PP31.7TG historical; dual sourceIQ3S and 3–5 correct xHigh agent UNMEASURED, AMD RX6800 nonXT host16GB. No owner machine action or benchmark, HIGH approval remains enforced.

## Nov 10 2026 06:47 EST — Splash1.6.1 proposal, concurrent agent cache, dense27B drafts & quant residency

[Strict watch](./RESEARCH-WATCH-2026-11-10-0647.md) · [Splash/M1 note](./SPLASH-161-M1-RESIDENCY-2026-11-10.md) · [Dense27B DSpine+Relay](./DENSE27B-DSPINE-RELAY-2026-11-10.md). Prior 2026-11-09T18:05:38Z; next strict cutoff **2026-11-10T11:47:57Z**. FRESH [Splash#733](https://github.com/incoai/splash/pull/733) 1.6.1 ENGINE OPEN/unreleased, cold shader warmup, long-context memory-wall/SSD watchdog and prompt-cache fixes, optional PLE streams28.8GB through≤237MiB (M5 Pro TTFT +0.6s at6K); NO Apple7 exact M1 qualification. FRESH [TensorFold#2699](https://github.com/ashhart/TensorFold/pull/2699) MERGED Nov10 09:00Z fixes multiagent cache state eviction, M3Ultra dense27B 8-agent follow-up TTFT50→1.4s,16-agent546→16.5s, output tokens match; no M1 QFN result. FRESH [Basalt#311](https://github.com/jesdga95/basalt/pull/311) OTHER NVFP4 PLE Q8→IQ4NL save23.2GiB, KLD NOT RUN and greedy changes first token, original GSQ first PC remains frozen. FRESH [Splash#731](https://github.com/incoai/splash/pull/731) DSpine dense27B M5Pro opt-in 8-row worse−5.8% solo vs DFlash, research16-row long native +6–7% but HTTP unqualified/experimental; NOT QFN, not M1. FRESH [Kapitsa#1122](https://github.com/nace-ai/kapitsa/pull/1122) M5Pro dense27B MLX3bit 4K prefill446→769/8bit443→739/ GGUF Q4KM444→751, unchanged Q4g64, no M1 matrix units. FRESH [TensorFold#2718](https://github.com/ashhart/TensorFold/pull/2718) TCP host collective USB4 two AMD Linux boxes tests, NO inference TP2/Relay engine. FRESH [Strata#5709](https://github.com/Niko1221/Strata/pull/5709) OTHER RTX4080Super16 source GSQXXS short95/agent113.6 vs GSQIQ3S91.4/108.9, not full context coding. [mlx-serve#1153](https://github.com/ddalcu/mlx-serve/issues/1153) malformed required QFN tool name, real agent correctness gate. NEGATIVE no official Qwen4 downloadable weights. REDISCOVERED Gosset3.65BPW custom gated dense27B Nov9 not independently verified. Exact owner two M1Max32GPU64 originalGSQXXS floor DS4 physically128K278PP34.2TG/259K258PP31.7; dual sourceIQ3S true128/262K and3–5 correct xHigh NOT achieved. Owner first original GSQIQ3S Basalt historical source bytes unverified,32K INT8KV **spec1 OFF**, double precision and fully executed tool correctness HIGH only; RX6800 nonXT host16GB. No owner actions.

## November 9, 2026 13:05 EST — first measured dense27B CUDA→Mac Relay analogue and new draft ecosystem

[Strict watch](./RESEARCH-WATCH-2026-11-09-1305.md) · [Relay deep dive](./RELAY-DENSE27B-GB10-M5-2026-11-09.md) · [model radar](./RESEARCH-MODEL-QUANT-RADAR.md). Previous verified cutoff 2026-11-09T02:38:09Z; new strict cutoff 2026-11-09T18:05:38Z. FRESH [TensorFold#2648](https://github.com/ashhart/TensorFold/pull/2648) actual dense27B GB10→M5Max ConnectX prefill handoff,120832 tokens TTFT385.3→136.4sec, seven turns468.7→208.7sec, but GB10 alone faster and teacher-forced correctness1/5 FAIL. NOT owner CUDA5070Ti→M1 QFN Relay. FRESH [llama.cpp#31941](https://github.com/ggml-org/llama.cpp/pull/31941) DSpine draft port OPEN, CPU/CUDA/HIP/Vulkan parity, no M1 Metal. FRESH [Kapitsa#1107](https://github.com/nace-ai/kapitsa/pull/1107) dense27B retrained16-row DFlash2 M5Pro ~8% TG in2/3 rounds, M3Pro~3%, no M1. FRESH [Strata#5675](https://github.com/Niko1221/Strata/issues/5675) M5Ultra sourceGSQIQ3S short/4K/16K146.2/135.8/124.9TG and UD-IQ4XS residency stream 65→127 at16K, not owner. FRESH [Strata#5674](https://github.com/Niko1221/Strata/issues/5674) Metal two-request batch-MTP crash. FRESH [TensorFold#2686](https://github.com/ashhart/TensorFold/pull/2686) warm prompt chunk/tool-result/reasoning parity, unproven served loop. FRESH [Basalt#303](https://github.com/jesdga95/basalt/issues/303) OTHER 4x5070Ti OpenCode concurrent title request PP3402→520-897, not owner source quant. FRESH [Basalt#306](https://github.com/jesdga95/basalt/pull/306) OTHER 5070Ti i1-IQ3S142.9TG/PP4427 at16K NOT original ISTA. NEGATIVE no independently verified official downloadable Qwen4 weights in checked primary artifacts. Owner exact M1Max source GSQXXS physically128K278PP34.2TG and259K258PP31.7TG holds, two separate64GB Macs, dual original IQ3S and3–5 correct xHigh not measured. Frozen owner first-PC original IQ3S official historic pack byte proof still unverified. No owner device/CI/download actions.


# Canonical Runtime / Architecture Research State

## Nov 8 21:38 EST — source XXS task correctness, cached agents, M1 shader diagnosis

[Watch](./RESEARCH-WATCH-2026-11-08-2138.md) · [M1 cold m32](./SPLASH-M1-COLD-M32-2026-11-08.md) · [agent cache](./QFN-MULTIAGENT-PARK-BORROW-2026-11-08.md) · [draft quality](./QFN-TUNED-DRAFT-TASK-QUALITY-2026-11-08.md). Next cutoff 2026-11-09T02:38:09Z. FRESH [Strata#5615](https://github.com/Niko1221/Strata/issues/5615) RX7900XTX QFN IQ3XXS tuned DFlash short92.6 vs MTP83TG but natural114 tasks wall1430→1660s and graded98→96, 51/114 same answers. FRESH [Strata#5612](https://github.com/Niko1221/Strata/issues/5612) 4x3090 QFN layer split subagent steals main137K cached state, parent TTFT23.6→0.67s after opt-in borrow but output hashes differ, not M1. FRESH [Strata#5623](https://github.com/Niko1221/Strata/pull/5623) CUDA/HIP shared HOST KV chunks with COW, recurrent and draft state still private. UPDATED OLD real 2021 M1Max32GPU64 [Paperniuk#51](https://github.com/paperniuk/splash/issues/51) Swift1.5 GSQXXS cold m32 compiler217.6s vs30s watchdog, warm stock16/16 small edit tasks vs cold6/16, PR52 tested warm15/16, no cold M1 fix yet. Other M4Pro [Splash#715](https://github.com/incoai/splash/issues/715) compiler stalls ANE off. FRESH DENSE27B [TensorFold Metal#2634](https://github.com/ashhart/TensorFold/pull/2634) M3Pro agent DSpine3.88 accepted/round vs DFlash2 4.92, CUDA#2633 agent real TG+17% but code/chat worse; not sparse QFN. NEW [Kapitsa0.2.32](https://github.com/nace-ai/kapitsa/releases/tag/v0.2.32) Ollama API not native pristine GSQ M1 proof. No new official Qwen4 weights, no better xHigh quant verified. Owner two separate M1Max64 source original XXS baseline DS4 actually128K278PP/TG34.2 and259K258PP/TG31.7, dual original IQ3S true128/262K and3–5 correct xHigh UNMEASURED. Owner RTX5070Ti16+64 first original GSQIQ3S official historical Basalt file full32K tools HIGH, historical bytes not verified. No owner hardware/download/CI.

## Nov 8 2026 16:35 EST — original GSQXXS 5070Ti151.5TG, 399600 BF16 fidelity and Basalt0.3.2

[Strict watch](./RESEARCH-WATCH-2026-11-08-1635.md) · [5070Ti original XXS](./BASALT-5070TI-XXS-151TPS-2026-11-08.md) · [BF16 comparison](./QFN-BF16-DISTRIBUTIONAL-QUALITY-2026-11-08.md) · [historical original IQ3S pack](./BASALT-HISTORICAL-GSQ-IQ3S-ARTIFACT-2026-11-08.md). Prior 2026-11-08T13:52:40Z, new hard cutoff **2026-11-08T21:35:14Z**. FRESH [Basalt#292](https://github.com/jesdga95/basalt/issues/292) OTHER headless Linux RTX5070Ti16/61GiB HOST original GSQ IQ3XXS **151.5TG community decode preset**, 16KPP4713/64KPP4799, NO evidence TG at full128/262K or completed coding; not source IQ3S. FRESH independent [Strata#5610](https://github.com/Niko1221/Strata/issues/5610) BF16 reference399600 positions source GSQIQ3S Strata89.81% top1/KL.1580 vs llama89.80%/.1577; current Nov4 Unsloth IQ4XS Strata92.53%/.0808 vs llama92.29%/.0852, old pre-v3.1 Q4XL Strata94.39%/.0461 vs llama94.02%/.0526; not live xHigh tasks/native M1. FRESH [Basalt v0.3.2](https://github.com/jesdga95/basalt/releases/tag/v0.3.2) at19:56Z fixes SSD expert file-cache RAM floor, portable Linux/Windows archives, source compile933→290s NOT decoder; AFTER release main20:34 gathered IQ3S/XXS CPU rows and Codex /v1/models models key, NOT included tagged0.3.2. REDISCOVERED pinned HISTORICAL official [GSQIQ3_S .basalt file](https://huggingface.co/jesdga/Qwen3.8-Flash-Next-Basalt/blob/a229744b82e18c3e12057ab944062c0c713c7006/Qwen3.8-FN-GSQ-RCO-IQ3_S.basalt)86.9GB SHA509b30... and tuned MTP, **remote retrieval not verified** hence pack supply NOT unblocked. FRESH [TensorFold DSpine dense27B #2592](https://github.com/ashhart/TensorFold/issues/2592) otherGB10 agent drafted speed factor +51–59% but German−8 to−26%, not original QFN/M1. UPDATED OLD exact [Paperniuk DS4 M1Max64 Q2 #4](https://github.com/paperniuk/ds4/issues/4) cache subagent misses but real15K prefix disk hit44.6ms, write volume claim unaudited; UPDATED OLD [Splash#720](https://github.com/incoai/splash/issues/720) reproduced extreme1.85TB writes22hr, **unneeded counts SKIPPED not written**. FRESH [Strata#5605](https://github.com/Niko1221/Strata/issues/5605) GLM parser may hide answer at closing quoted thinking, other model. No verified Qwen4 open weights or newer source M1 GSQ xHigh correctness. Owner two distinct M1Max32GPU64 original GSQXXS minimum, DS4 physically verified true128K278PP34.2TG/259K258PP31.7TG; dual original IQ3S128/262K goals and3–5 correct xHigh UNMEASURED. Owner first Linux5070Ti16/64GB original GSQIQ3S historical .basalt one slot32K INT8KV/spec1 numerical and actual Codex tools HIGH only, historical remote source not verified, AMD RX6800 nonXT host16GB. No owner device/CI/download/build actions.

## November 8 2026 08:52 EST — PLE source-override bug, original XXS cancel deadlock on other CUDA, M3Max original IQ3S, Tencent 27B DSpine

[Strict watch](./RESEARCH-WATCH-2026-11-08-0852.md) · [PLE provenance](./QFN-PLE-SIDECAR-PRECEDENCE-2026-11-08.md) · [Tencent dense27B drafter](./QWEN38-27B-DSPINE-RADAR-2026-11-08.md) · [ranked leads](./RESEARCH-DISCOVERY-SCRATCHPAD.md). Prior hard 2026-11-08T02:32:07Z, next exact 2026-11-08T13:52:40Z. FRESH [Strata#5588](https://github.com/Niko1221/Strata/pull/5588) Unsloth embedded IQ4NL ngram first-wins ignores explicit external Q8 PLE path even though opened: 10 probes byte-identical on3V100, patch makes PLE effective and outputs different; Q8 tensor RMSE.0053 vs IQ4NL.0757, **NO coding correctness proof and no frozen original GSQ M1 effect**. FRESH [Strata#5564](https://github.com/Niko1221/Strata/issues/5564) original GSQXXS at actual111K on OTHER two2080Ti chunked prefill canceled then tool-call stage hangs with GPU0 and /health200, restart needed; agent liveness beyond health is mandatory. FRESH [Strata#5567](https://github.com/Niko1221/Strata/pull/5567) M3Max40GPU128 original GSQIQ3S 21/21 required,12/12 sanity, PP~480 at4/16K, TG55/52/37 short/4/16K but all capped perf requests truncated, max128K configured not actually filled. FRESH [oMLX#5133](https://github.com/jundot/omlx/issues/5133) other M5Pro Flint40B~245K cached DFlash window restored, single51.5→54.0TG but first-hit TTFT+7.5–8s, not source QFN/M1. REDISCOVERED [Tencent dense27B DSpine](https://huggingface.co/tencent/Qwen3.8-27B-DSpine-b16) HF 4.05GB weights released Nov7 prior cutoff despite GitHub README coming-soon; xHigh SGLang8 agent replay Code DFlash2 550→DSpine614 AGG, dense27B NOT QFN draft, no M1 port. FRESH [BeeLlama SINQ/A-SINQ dense27B #199](https://github.com/Anbeeld/beellama.cpp/issues/199) BF16-calibration improves prose KL but agent top-token drops93.69→92.44%; model-specific BOS flips perplexity interpretation. UPDATED OLD merged [Kapitsa#1056](https://github.com/nace-ai/kapitsa/pull/1056) M4 router micro -3.9–7.5% latency but no whole TG speed and no original GSQ IQ3 M1; FRESH merged [Kapitsa#1066](https://github.com/nace-ai/kapitsa/pull/1066) split ngram wrong file repaired CPU-only. FRESH [antirez DS4#1330](https://github.com/antirez/ds4/issues/1330) shared-event transient buffer lifetime issue main bounded, custom fork unbounded and agent decode collapses, NOT user DS4 default proven. No official Qwen4 weight checkpoint or independent superior M1 original GSQ xHigh quant verified. Frozen physical M1Max source GSQXXS baseline true128K278PP/TG34.2 and259K258/31.7, two separate M1 IQ3S goals UNMEASURED. Frozen PC original GSQIQ3S official Basalt v2 original pack supply blocked, HIGH required, prior community Windows5070Ti actual120K default96swaps62.8TG vs explicit12 72.0TG, PR279 unmerged. No user hardware/downloads/CI/models/automation run.

## November 7 2026 21:32 EST — 5070Ti GSQ IQ3S actual120K, Basalt0.3.1, M1 Splash cold pipeline and SSD write caution

[Strict watch](./RESEARCH-WATCH-2026-11-07-2132.md) · [5070Ti source model actual120K](./BASALT-5070TI-120K-IQ3S-2026-11-07.md) · [Splash old-M1 agent reliability](./SPLASH-M1-AGENT-RELIABILITY-2026-11-07.md) · [seeded research](./RESEARCH-DISCOVERY-SCRATCHPAD.md). Hard next cutoff **2026-11-08T02:32:07Z**. FRESH Windows RTX5070Ti16GB/64GB HOST actual **120K original GSQ IQ3S** [#278](https://github.com/jesdga95/basalt/issues/278) three-run decoding62.8 TG at old96 swaps vs72.0TG at EXPLICIT12; old default **still96** in released [Basalt0.3.1](https://github.com/jesdga95/basalt/releases/tag/v0.3.1) Nov8 01:08Z because [PR279 CLOSED UNMERGED](https://github.com/jesdga95/basalt/pull/279). Another OPEN [CPU VNNI gather PR281](https://github.com/jesdga95/basalt/pull/281) separate62.8→68.4TG and bitwise parity on different Intel CPU, not additive. FRESH [Paperniuk Splash old Apple7/8 PR55](https://github.com/paperniuk/splash/pull/55) OPEN M2Pro Metal fused compile161.5sec→.26–1.27sec and 21 agent turns complete209sec; not directly original source M1 and PR52 remains OPEN. FRESH [Splash #720](https://github.com/incoai/splash/issues/720) EXTREME M5Max128 QFNQ2 four agents1300 requests/hour:1.85TB SSD writes in22h, not owner's usage; [#715](https://github.com/incoai/splash/issues/715) M4Pro64 thinking-off Splash1.6 repeat hang not1.5. FRESH [Strata #5534](https://github.com/Niko1221/Strata/issues/5534) other4RTX5080s QFN GSQIQ3S new defaults0/16 cache restores vs old16/16, cause unknown, important for agent reliability. FRESH direct 2021 M1Max64 Kapitsa **other dense27B4bit** [#1059](https://github.com/nace-ai/kapitsa/pull/1059) sampled59.5TG peak19.4GB and **4B4bit** [#1060](https://github.com/nace-ai/kapitsa/pull/1060) sampled163.8TG peak4.7GB, neither source QFN. Basalt [#276](https://github.com/jesdga95/basalt/issues/276) rejects nested boolean tool schema; requires tool parser QA. REDISCOVERED older Nov4 [Ripple65B](https://huggingface.co/ricursiveAI/Ripple-65B-Preview) and Nov6 [LFM3-1.7B](https://huggingface.co/LiquidAI/LFM3-1.7B), not fresh or old M1 source replacements; no official Qwen4 weights verified. PRIOR original QFN DS4 exact M1Max64 physical128K278PP34.2TG and259K258PP31.7TG plus happy independent developer remain strongest single M1 evidence, no new equivalent xHigh cohort this window. HOLD two independent Macs and IQ3XXS floor, dual source IQ3S actual128/262K PP425/400 TG40/35 +3-5 correct durable agents unmeasured. Owner first Linux5070Ti16/64GB pristine historical official source GSQIQ3S .basalt pack distribution supply blocked absent verified copy, HIGH for all conversion/experiments. No local hardware/CI/models/automation touched.

## November 7 2026 12:45 EST — Splash source XXS KV admission, Basalt parallel INT8 KV, agent cache-key isolation

[Strict watch](./RESEARCH-WATCH-2026-11-07-1245.md) · [multiagent cache isolation](./MULTIAGENT-PREFIX-CACHE-ISOLATION-2026-11-07.md) · [Splash adoption](./SPLASH-M1-16-ADOPTION.md). New hard cutoff **2026-11-07T17:45:29Z**. FRESH [Splash #713](https://github.com/incoai/splash/issues/713) original GSQ XXS on other64GB Apple 20GPU auto expert-store floor100% starves KV beyond30K, 1.5 ALSO startup RAM sensitive; external manual30G expert limit accepts106,836-token prompt, **not actual262K**. FRESH [M1Max64 dense Q5 #54](https://github.com/paperniuk/splash/issues/54) cached thinking second request HTTP503, different from source QFN XXS, and fork PR52 still unmerged. UPDATED OLD [Splash #706](https://github.com/incoai/splash/issues/706) upstream negative cache-loss repro 110-200K QFNQ2 on M5Ultra and warns matched KV differs from saved recurrent checkpoint. UPDATED OLD **MERGED [Basalt #186](https://github.com/jesdga95/basalt/pull/186)** true 4 concurrent source GSQIQ3S on other5090 with INT8 KV streamed from HOST, one293TG vs four resident258/streamed252 AGGREGATE, ~3.1GiB pinned HOST per262K slot, physical tests only43K not 262K. FRESH [Basalt experts.layout v7](https://github.com/jesdga95/basalt/commit/1b01045c4ec4520) converts PREEXISTING Unsloth UD-IQ1S70.4GB with different gate/up types in one layer, publisher KL.2676, no independent source coding quality, below accepted floor. FRESH [mlx-serve #1125](https://github.com/ddalcu/mlx-serve/issues/1125) other M5Ultra DeepSeek4.1 main+3 OpenCode agents shared cache key0-27% reuse/223-283sec versus distinct conversation key89-97%/61-62sec, design lead not M1 QFN proof. UPDATED OLD MERGED [Kapitsa #1051](https://github.com/nace-ai/kapitsa/pull/1051) M3Ultra other4B/35B cancel retry cached0→2051 and ~11% faster, [M4-only ANE #775](https://github.com/nace-ai/kapitsa/pull/775) 9B TTFT8.60→3.27s but M1-3 excluded due M3 quality loss. FRESH Strata [#5503](https://github.com/Niko1221/Strata/pull/5503) missing draft save fix, [#5504](https://github.com/Niko1221/Strata/pull/5504) Linux active_file memory guard, [#5512](https://github.com/Niko1221/Strata/pull/5512) risky short-direct prompt no-thinking heuristic. No fresh official Qwen4 weight checkpoint or independently better original QFN M1 quant. PRIOR exact M1Max original XXS daily happy owner [JasonOSX](https://github.com/paperniuk/ds4/issues/3) and source DS4 true128K278PP34.2TG/259K258PP31.7TG still evidence-backed, no fresh long independent sample. Owner two separate2021M1Max32GPU64, dual GSQ IQ3S long target and3-5 completed xHigh UNMEASURED, PC Linux5070Ti16+64GB first pristine old official GSQIQ3S Basalt v2 currently distribution supply blocked absent existing copy, HIGH required, RX6800nonXT host16GB. No owner devices/CI/model downloads or autonomous work.

## November 7 2026 08:52 EST — exact happy source GSQ XXS M1 user, Kapitsa cache resilience, MFQ

[Strict watch](./RESEARCH-WATCH-2026-11-07-0852.md) · [exact daily-user evidence](./M1-MAX-64-GSQ-XXS-DAILY-DRIVER-EVIDENCE-2026-11-07.md) · [MFQ note](./QFN-EXPERTWISE-MFQ-RADAR-2026-11-07.md). Next cutoff **2026-11-07T13:52:05Z**. Independent FRESH [Nov7 JasonOSX](https://github.com/paperniuk/ds4/issues/3#issuecomment-6707271793) on same original IQ3XXS M1Max32GPU64 after14 engines says works pretty good, up to29.9TG; REDISCOVERED [Paperniuk author old field](https://paperniuk.github.io/blog/flash-next-on-m1-max/) exact source OpenCode medians~31–35TG0–256K,5min thermal stable, ~57GiB GPU at262K, source actual128K278PP34.2TG/259K258PP31.7TG. **Positive real user, NOT many weeks xHigh completed-task proof.** FRESH [Kapitsa draft #1051](https://github.com/nace-ai/kapitsa/pull/1051) M3Ultra other4B canceled prefill retry2051 vs0 cached; [#1050](https://github.com/nace-ai/kapitsa/pull/1050) SSD DFlash prefix draft CPU only/no new GPU A/B. FRESH [Basalt #272](https://github.com/jesdga95/basalt/pull/272) Unsloth UD-IQ4XS 48/48 expert fast path other5070Ti16 **96GB HOST**, not owner64GB/GSQ first model. FRESH [Strata #5490](https://github.com/Niko1221/Strata/issues/5490) other2RTX3080 source XXS OpenCode repeated-turn drop >100→50–70TG reload recovers, not M1 bug; UPDATED OLD [#5297](https://github.com/Niko1221/Strata/issues/5297#issuecomment-6707639134) other5090 Unsloth UD2 actual166K cold~6998PP decode median210TG. FRESH MERGED [TensorFold #2442](https://github.com/ashhart/TensorFold/pull/2442) other M5Ultra27B corrupt latest checkpoint earlier healthy cached8185 TTFT5.98→1.53sec. REDISCOVERED [Tylogi MFQ](https://huggingface.co/Tylogi/Qwen3.8-Flash-Next-EW-MFQ) original QFN expert-wise non-GGUF native Metal V1M43.36GiB resident, publisher lower BF16 KL vs GSQXXS in its own scorer, older source/no old M1/heldout xHigh. Older LFM2.5-24B-A2B secondary lead. **HOLD** two distinct2021 M1Max64 and source XXS quality minimum, dual source IQ3S128/262K targets/3–5 agents UNMEASURED, PC first pristine original GSQIQ3S old official .basalt v2 pack supply blocked if no verified copy and HIGH required; no new Qwen4 official weights confirmed. No owner models/hardware/download/CI/auto action.

## November 7 2026 07:18 EST — Strata0.2.12, M1 Splash patch and 180K cache-loss independent repro, shared QFN PLE

[Strict watch](./RESEARCH-WATCH-2026-11-07-0718.md) · [latest](./RESEARCH-WATCH-LATEST.md) · [PLE cross-quant sharing](./QFN-CROSS-QUANT-PLE-SHARING-2026-11-07.md) · [Splash adoption](./SPLASH-M1-16-ADOPTION.md) · [Basalt source gate](./BASALT-UNSLOTH-V31-SOURCE-GATE.md) · [model radar](./RESEARCH-MODEL-QUANT-RADAR.md). Next exact hard cutoff **2026-11-07T12:18:52Z**. **FRESH [Strata0.2.12](https://github.com/Niko1221/Strata/releases/tag/v0.2.12) released08:54Z**, engine0.1.58, M5Max UDQ4XL 4KPP1406→1605 and decode+12.7%, M5Max UD-IQ4XS decode+10.3%, R9700 GSQIQ3S 32KPP3076→3304 but codeTG-10.5%, toolTG-9.3% due changed draft default, none on owner M1/5070Ti; RTX3090 GSQ-family 12-token verify startup crash still in0.1.58. **UPDATED OLD [M1 Splash issue51](https://github.com/paperniuk/splash/issues/51)** independent patched PR52 source build works again11:33Z, but another M1Max32GB stock1.6 fails/rollback1.5 at11:56Z, patch UNMERGED NO new M1 tag. **UPDATED OLD [upstream Splash issue706](https://github.com/incoai/splash/issues/706)** separate M5Ultra 122B Q3KXL real agent179K prefix warm178944→cached0 under v1.6 with NO expert Memory claims, plain HTTP172K warm reuse works and downgraded1.5 agent works: cache loss not solely pressure reclamation; unproven original source M1 backend. **FRESH [Strata draft PR5479](https://github.com/Niko1221/Strata/pull/5479)** matched ISTA original source GGUF PLE shard2 and Unsloth v3.1 shard4 same IQ4NL 28.8GB tensor payload (matching SHA), only split metadata differs, selective loader exemption permits reuse/hardlink across2/3/4 shard variants and saves 28.8GB DISK per alternative, not model memory/KV; no owner action. **UPDATED OLD [Strata #5352](https://github.com/Niko1221/Strata/pull/5352)** other RTX5060Ti16 UD-IQ3XXS 0.1.57 16K PP1755–1761 TG48–52, one0.1.58 16KPP1760/TG50.4; **262K only configured**, 512-token incomplete responses; no version win claim. **FRESH [Strata #5469](https://github.com/Niko1221/Strata/pull/5469)** separate R9700 32GB+RX6800XT16GB custom Windows HIP multiarch 16KPP1315/TG71.8, not owner non-XT RX6800 w16GB host or 262K occupied; [#5482](https://github.com/Niko1221/Strata/issues/5482) other7900XTX UD3XXS16KPP1247/TG57.5 same configured-only. **FRESH [TensorFold1.2.4](https://github.com/ashhart/TensorFold/releases/tag/v1.2.4)** M5Ultra QFN MLX4bit parallel2 both done127→47sec, M1–M4 specific scheduler unaffected, other Metal M3Ultra draft-off17–18% and CUDA improvements not source GSQ M1. **FRESH [Kapitsa#1042](https://github.com/nace-ai/kapitsa/pull/1042)** M5Ultra96GB different QFN4bit short 151.9 greedy TG/16KPP2881, no original GSQ M1 source; [#1043](https://github.com/nace-ai/kapitsa/pull/1043) stop-string split fix, [#1049](https://github.com/nace-ai/kapitsa/pull/1049) short prefix slot reuse CPU-only open. No official Qwen4 weight release confirmed, previously announced Arete27B not xHigh coding successor. **HOLD** two separate2021M1Max64 source original IQ3XXS physical DS4 actually128KPP278/TG34.2 and259KPP258/TG31.7; single source IQ3S and 2-M1 dual source TG PP goals UNMEASURED. PC first original pristine GSQ IQ3S .basalt v2 32K INT8KV/spec1 CPU-double/tools remains supply blocked if old official artifact absent and HIGH-gated. No owner device, CI, conversion, download, install, automation performed.


## November 6 2026 23:34 EST — Basalt GSQ→Unsloth v3.1 low-bit distribution and same-box BF16 KL, M1 Splash 236K patch, long-agent cache/regressions

[Strict watch](./RESEARCH-WATCH-2026-11-06-2334.md) · [latest](./RESEARCH-WATCH-LATEST.md) · [Basalt source and quality gate](./BASALT-UNSLOTH-V31-SOURCE-GATE.md) · [Splash M1 adoption](./SPLASH-M1-16-ADOPTION.md) · [quant tensor fidelity](./QUANT-TENSOR-FIDELITY-2026-11-06.md) · [model radar](./RESEARCH-MODEL-QUANT-RADAR.md). **New exact hard cutoff 2026-11-07T04:34:41Z.** **FRESH [Basalt maintainer #240](https://github.com/jesdga95/basalt/issues/240) and [docs commit658ef41](https://github.com/jesdga95/basalt/commit/658ef41e7774e6a0e44ffaa9f0835d94374be06a)** published Basalt QFN low-bit v2 packs now **Unsloth Dynamic3.1 UD-IQ1_M,UD-IQ2_XS,UD-IQ3_XXS replacing removed official GSQ Q2_0,IQ3XXS,IQ3S**, original ISTA source GGUF separate. Same-size package BF16-referenced WikiText2 **UD-IQ2XS74.4GiB KL.183 top1 86.21 vs GSQXXS .240/84.03**, **UD-IQ3XXS81.6GiB KL.119/88.67 vs GSQS .150/87.56**, on other RTX5090+5060Ti, an important **QUALITY PROXY, NOT heldout xHigh coding**. User frozen first PC pristine original GSQ IQ3_S **official Basalt v2 pack supply blocked if no previously verified copy**, source conversion would be a DIFFERENT provenance requiring separate HIGH, no silent UD switch. **FRESH [Basalt Q5_0 code201e37](https://github.com/jesdga95/basalt/commit/201e37e1a329d36bcfcaa6148a7adc6c2bb5bdd2)** removes one-tensor UD-IQ2XS need for requant, no new post-fix same-box TG. **UPDATED OLD [Splash M1 PR52](https://github.com/paperniuk/splash/pull/52)** patched contributor UD-IQ1S daily **2.5h/200 requests/ACTUAL236K context/27 small17–32 tails/zero hang**, still OPEN and no tagged release; **FRESH [upstream Splash issue706](https://github.com/incoai/splash/issues/706)** M5Max 1.6 cached prefix179360→14528 on next181614 input under memory claims, not proven same root cause. **UPDATED OLD MERGED [Kapitsa #1024](https://github.com/nace-ai/kapitsa/pull/1024)** idle unload for OS pressure, [#1022](https://github.com/nace-ai/kapitsa/pull/1022) AFFINE ngram Q4 isolated6× but no whole Sushi Q2 inference gain and NOT ISTA IQ4NL source path, **FRESH MERGED [#1037](https://github.com/nace-ai/kapitsa/pull/1037)** parser preserves malformed empty Qwen tool name (CPU-only). No QFN specialized GSQ IQ expert importer. **FRESH [Strata #5441](https://github.com/Niko1221/Strata/issues/5441)** other RX9070XT64GB original GSQ S full RAM46.84GiB ~50TG vs new conservative SSD23.16GiB ~14TG, not controlled/unsafe OS pressure; [#5452](https://github.com/Niko1221/Strata/pull/5452) Metal parked checkpoint restore source fix M4Max small tests, unmerged. **FRESH [Splash 8lane experimental #708](https://github.com/incoai/splash/issues/708)** M5Pro dense27B eight concurrent 155→199.5 aggregate TG historical off-main, not M1/QFN/agent quality. REDISCOVERED [Nous Arete-27B](https://huggingface.co/NousResearch/Arete-27B) announced Nov6, exact UTC vs cutoff unknown, value-aligned 27B SFT not coding upgrade proven. NO verified Qwen4 official open weights. **HOLD** two separate2021M1Max32GPU64 source original IQ3XXS actual Paperniuk DS4 occupied128K278PP34.2TG and259K258PP31.7TG, dual original IQ3S128/262K targets and3–5 independent correct xHigh unmeasured. First PC Linux5070Ti16/64GB frozen GSQIQ3S actual32K/int8KV/spec1 CPU-double/real tools needs HIGH and pristine pack provenance. No owner install/hardware/CI/model download/conversion/auto changes.

## November 6 2026 17:39 EST — Splash M1 fix PR, Basalt source IQ3S stock5090, one-tensor Unsloth & BF16 embedding fidelity

[Strict dated watch](./RESEARCH-WATCH-2026-11-06-1739.md) · [LATEST](./RESEARCH-WATCH-LATEST.md) · [Splash M1 adoption](./SPLASH-M1-16-ADOPTION.md) · [tensor fidelity](./QUANT-TENSOR-FIDELITY-2026-11-06.md) · [model radar](./RESEARCH-MODEL-QUANT-RADAR.md). **New exact hard cutoff 2026-11-06T22:39:45Z**. **FRESH [Paperniuk Splash #52](https://github.com/paperniuk/splash/pull/52)** original source Q2 and UnslothUDIQ1S M2Max small17–32 prefill-tail 30s hangs fixed on local branch; 30/30 incremental requests pass for each with per-segment Apple7/8 dispatch; PR OPEN, not in published1.6.0-m1, separate [M1Max Q8 hang](https://github.com/paperniuk/splash/issues/51#issuecomment-6696652020) reported21:49Z; owner M1Max32GPU not tested, deployment BLOCKED. **FRESH [Basalt #266](https://github.com/jesdga95/basalt/pull/266)** other one RTX5090 source GSQ IQ3S **new575W 16KPP8562,64KPP9661,decode486.7**, correcting prior mislabeled575W rows actually489W decode431.1; no owner5070Ti or M1 extrapolation. **FRESH [Basalt #267](https://github.com/jesdga95/basalt/issues/267)** revised Unsloth QFN UD-IQ2XS single `blk.4.ffn_down_exps` Q5_0 disables optimized route-tail all48 layers, other RTX5060Ti decode~65→84TG when only that tensor changed to IQ4NL; small WikiText2 PPL3.293 vs source GSQXXS3.472 but no comparable heldout xHigh coding and pack is modified. **FRESH [Strata #5433](https://github.com/Niko1221/Strata/pull/5433)** low-bit Unsloth QFN UD-IQ4XS original BF16 input embeddings vs IQ4XS compressed, 4995 teacherforced positions244(4.88%) top1 flips, mean KL.0260, +890MiB pinned host and no material speed cost on OTHER Radeon R9700; hypothesis preserve sensitive tensor, NOT proof of task improvement nor M1 cost. **FRESH [antirez/ds4 #1328](https://github.com/antirez/ds4/pull/1328)** M4Pro Q2 SSD experts decode17.4–18.3→20.9–21.8 via handshake; M1 originalGSQ and MTP not measured. **FRESH [Strata #5435](https://github.com/Niko1221/Strata/issues/5435)** other RTX5070 **NON-TI12GB** Unsloth UD-IQ2XS 4KPP2257/16KPP2629/short TG107, context204K merely CONFIGURED; cannot transfer. Kapitsa no verified native original GSQ IQ3XXS/IQ3S specialized QFN Flash Next import; [#1024](https://github.com/nace-ai/kapitsa/pull/1024) new M5Pro idle-unload under pressure, not owner source. [TensorFold #2399](https://github.com/ashhart/TensorFold/issues/2399) tool prompt quoting `<|im_end|>` silently truncates 3/6; test real agents. Prior single M1Max source DS4 XXS actually128K278PP/34.2TG,259K258PP/31.7TG; dual separated M1Max original IQ3S128/262K and3–5 durable xHigh are UNMEASURED targets. First owner PC still one Linux RTX5070Ti16/64GB only official original GSQ IQ3S .basalt v2 32K/int8KV/spec1 full CPU-double and executed tool QA after HIGH. No independently new official Qwen4 weights nor superior validated hard agent quant; Gyro older source no native M1 port. No owner hardware/build/CI/model download/automation action.


## November 6 2026 12:40 EST — Splash1.6.0-m1 released for M1, Flint M1 benchmark, release hang, Kapitsa fast merged

[Strict dated watch](./RESEARCH-WATCH-2026-11-06-1240.md) · [LATEST](./RESEARCH-WATCH-LATEST.md) · [Splash M1 adoption](./SPLASH-M1-16-ADOPTION.md) · [Kapitsa feasibility](./KAPITSA-M1-MAX-QFN-FEASIBILITY.md) · [model radar](./RESEARCH-MODEL-QUANT-RADAR.md). **New hard cutoff 2026-11-06T17:40:53Z**. **FRESH [Paperniuk Splash1.6.0-m1](https://github.com/paperniuk/splash/releases/tag/1.6.0-m1) released14:39Z** upstream1.6 memory engine on M1/2 + native Flint and fused MoE. Actual **M1 Max64** release QFN **Q2_0 not original source-quality GSQ XXS/S** one-lane78.7TG, two-lane **97.6 AGGREGATE TG**, cold16.7KPP428; no measured filled128/262K. Native [Flint40B UD-Q4_K_XL](https://github.com/paperniuk/splash/pull/40) original model Oct release, new M1Max native one-lane77TG, two-lane94 aggregateTG,16KPP822; 256K only *configured/supported*, **secondary** candidate, no xHigh heldout. **BLOCKED adoption:** FRESH [Splash #51](https://github.com/paperniuk/splash/issues/51) independent actual M1Max24GPU prebuilt1.6.0-m1 MoE short new-row23 HANG2/2 vs 7rows pass3/3, identical 1.5.0-m1 succeeds; other M-series Unsloth IQ1S warm17–32 rows hangs also, root cause unproven. **REDISCOVERED preexisting NOV4** [Splash #47](https://github.com/paperniuk/splash/issues/47) **M1Ultra48GPU128GB** exact original ISTA GSQ IQ3_S true192KPP625/TG34, 131K627/35.7, with SSD-streamed ngram PLE, but 262K fails 120sec Metal startup self-test; not owner32GPU64GB. **UPDATED OLD MERGED [Kapitsa #986](https://github.com/nace-ai/kapitsa/pull/986)** opt-in fast path original QFN **Q2** M5Pro faster prefill but4/72 top1 flips KL.0088 vs precise, no quality equivalence; FRESH [#1021](https://github.com/nace-ai/kapitsa/pull/1021)32K prefill43.7→39.5sec/64K93.3→87.2sec with memory pressure, no M1 source IQ3S backend port. **FRESH [Basalt #264](https://github.com/jesdga95/basalt/issues/264)** Q5XL 48/48 MoE fused glue off on other2x5060Ti, not owner, and [Strata #5416](https://github.com/Niko1221/Strata/issues/5416) revised UDQ2 M4Pro SSD Metal emits garbage with SHA-valid weights, preserve GSQ source floor. [mlx-serve #1114](https://github.com/ddalcu/mlx-serve/issues/1114) collapsed Hermes tool calls silently dropped => real agent completed tool correctness essential. Model radar updated: Baidu ERNIE5.5 Base & Inkling2 announced Nov5 (**prior cutoff**, large / closed), Cola2 9B newly visible Nov6 exact timestamp unverified / no coding proof. **HOLD** two distinct2021M1Max64, original GSQ IQ3XXS single measured actually128K278PP34.2TG,259K258PP31.7TG, dual source IQ3S128/262K numeric stretch and3–5 durable correct xHigh agents unmeasured. PC first remains one Linux5070Ti16+64GB **ONLY original pristine GSQ IQ3S official .basalt v2** actual32K/int8KV/spec1 and CPU-double/Responses executed tool checks, requires HIGH. No owner devices/model downloads/CI/build/automation changed.


## November 6 2026 08:07 EST — Splash1.6 release, Kapitsa M1 feasibility, DS4 fidelity and disk checkpoints

[Strict watch](./RESEARCH-WATCH-2026-11-06-0807.md) · [Kapitsa feasibility](./KAPITSA-M1-MAX-QFN-FEASIBILITY.md) · [model radar](./RESEARCH-MODEL-QUANT-RADAR.md) · [scratchpad](./RESEARCH-DISCOVERY-SCRATCHPAD.md). **Next exact cutoff 2026-11-06T13:07:04Z**. FRESH [Splash1.6.0](https://github.com/incoai/splash/releases/tag/1.6.0) officially released04:19Z; Mac Studio different QFN **Q2_0**/18GB pressure churn 1.27x rows/s, TTFT-26%, worst client stall300–406sec→0.92sec, single-request decode within2%; original GSQ owner not measured. FRESH [Kapitsa v0.2.31](https://github.com/nace-ai/kapitsa/releases/tag/v0.2.31); [#991](https://github.com/nace-ai/kapitsa/pull/991) M1Ultra **different 35B 4bit** PP2073→2945 +42% with4224 chunks already default on owner 32GPU M1Max, NOT additional owner speed; [#993](https://github.com/nace-ai/kapitsa/pull/993) lifts expert cap only >=120GB RAM/>=60GPU cores **EXCLUDES owner**; [#986](https://github.com/nace-ai/kapitsa/pull/986) fast-profile QFN Q2 M5Pro 4/72 top-1 flips vs precise, not BF16/agent proof. **REDISCOVERED format fact:** Kapitsa generic GGUF kernels native IQ3S/XXS but **Flash-Next QFN conversion+SSD experts specifically Q2_0-only** ([#311](https://github.com/nace-ai/kapitsa/pull/311), [#720](https://github.com/nace-ai/kapitsa/pull/720)); a real port and safe partial residency needed for original GSQ3S. Source shard54.8GB +128K KV~4.1GB /262K~8.1GB *before OS/scratch*, so **single M1 IQ3S128K stretch, 262K tough**, dual64 split unmeasured. FRESH [Paperniuk DS4 exact MTP sampling](https://github.com/paperniuk/ds4/commit/d4c88ffa7fca70bf01352c9fece0dc88f1623c05) corrects Qwen card sampling and old greedy acceptance; [KV checkpoint geometric spacing](https://github.com/paperniuk/ds4/commit/69fb93a95332d4ef2488c5383c32eb93de020544) estimates disk write63GiB→9.6GiB at262K, with restore recompute trade. FRESH [Basalt one5090 same-box](https://github.com/jesdga95/basalt/commit/bbc041852cf0cc02c7a48a01fdc83f7c5dfe619f) source IQ3S PP16K7911/PP64K9181/TG431 vs NVFP47923/9866/369, Q4XL7278/8411/220, Q5XL6789/8215/162; NOT 5070Ti/M1 or heldout quality. FRESH [Basalt #259](https://github.com/jesdga95/basalt/issues/259) parallel long-agent abort and [#261](https://github.com/jesdga95/basalt/issues/261) Windows cold long-prompt host stall; [Strata draft #5398](https://github.com/Niko1221/Strata/pull/5398) tool/JSON correctness improved on Apple Silicon but unmerged; [#5390](https://github.com/Niko1221/Strata/issues/5390) UD3.1 Mac setup packaging fault, [#5401](https://github.com/Niko1221/Strata/issues/5401) memory-pressure Metal parked-state abort. **HOLD** owner original GSQ XXS measured actually128K278PP/34.2TG,259K258PP/31.7TG; dual original GSQ IQ3S PP/TG 128/262K goals and correct3–5 xHigh agents UNMEASURED; first PC ONE Linux5070Ti16/64GB only pristine original GSQ IQ3S official .basalt v2 32K/int8KV/spec1 correctness before TG, separate HIGH. No new quality-proven superior QFN quant or official Qwen4 weights verified, no owner device/model/download/CI action.


## November 5 2026 16:29 EST — Basalt0.3.0 released and new model/precision radar

[Strict watch](./RESEARCH-WATCH-2026-11-05-1629.md), cutoff **2026-11-05T21:29:03Z**. FRESH [Basalt v0.3.0](https://github.com/jesdga95/basalt/releases/tag/v0.3.0) official multi-model QFN+DeepSeek with backward-compatible .basalt v2 model packs but **breaking server config v2 migration**, source QFN900/900 greedy token parity vs0.2.1 on OTHER cards, not user32K Codex parity. New FRESH Linux **RTX5080 16GB+61GiB host original GSQ IQ3S** [#254](https://github.com/jesdga95/basalt/pull/254) actual 16KPP4730/64KPP5045/decode192.3TG, prior Windows same model tier16K3976/64K4589/TG137.5 on different driver/PCIe, NOT user's RTX5070Ti. New [Splash #49](https://github.com/paperniuk/splash/pull/49) M1Pro16GPU 27B4bit 72 warm tool-turn prefill229→206sec,128–255 short turns98→75sec, **M1Max ANE minimum breakpoint already~388**, not physically owner/QFN source. New [Strata #5345](https://github.com/Niko1221/Strata/pull/5345) UD3.1 IQ4XS-v31 gains on other dual Blackwell **confounded by changed auto-placement**, and16K PP declines; [#5346](https://github.com/Niko1221/Strata/pull/5346) historical empty reasoning think blocks can accumulate, serve fallback PR OPEN tests only, pack template still bad. **Model radar** [here](./RESEARCH-MODEL-QUANT-RADAR.md): Flint40B Oct Q4K_M23.4GB possible SECONDARY M1 agent pending hard quality/Metal proof, Ripple65B NVFP4 57.2GB leaves impractical one64GB M1 headroom, DeepSeekV4.1 Basalt official UD1M~242GiB pack & Kimi K3.1Pro~1.5TB too large. DeepSeek BF16 on OTHER 5090+5060Ti 100×512: UD IQ1M KLD.278/top1 83.88 vs GSQ IQ2XXS .431/top1 79.97; NOT original QFN coding equality. All owner numerical/quality goals HOLD: one M1 GSQ IQ3XXS physical actual128K278PP/34.2TG,259K258PP/31.7TG; two separate M1Max64 original IQ3S actually filled128/262K design goals +3–5 true correct xHigh agents unmeasured. First PC only pristine original GSQ IQ3S .basalt v2 on Linux5070Ti16/64GB one slot32K/int8KV/spec1 under HIGH; no local installs/CI/hardware tests.


## November 5 2026 12:51 EST — revised Unsloth 75.8GB verified at package level, agent/activation mechanisms and regressions

[Strict watch](./RESEARCH-WATCH-2026-11-05-1251.md), cutoff **2026-11-05T17:51:18Z**. **New corroboration (older source REDISCOVERED, not FRESH release):** revision `d9620119` 0.2.11 pinned Unsloth UD-IQ2XS **75.8GB, 3 shards, final PLE28.8GB** and UD-IQ3XXS **83.6GB, 4 shards** per [Strata 0.2.11](https://github.com/Niko1221/Strata/releases/tag/v0.2.11) and [HF](https://huggingface.co/unsloth/Qwen3.8-Flash-Next-GGUF?local-app=pi). Approx separate transformer47.0/54.8GB from rounded subtraction, not peak RAM or tensor-level byte audit. Same package tier as original GSQ IQ3XXS, ~7.8GB below GSQ IQ3S, but original coding quality floor is NOT superseded by unreplicated creator chart. **FRESH same-original-model/quant OTHER GPU [Basalt #252](https://github.com/jesdga95/basalt/pull/252)** Windows RTX5080 16+64GB source GSQ IQ3S16KPP3976/64KPP4590/decode137.5, only one community benchmark; not owner's RTX5070Ti Linux. **FRESH** [llama.cpp #31743](https://github.com/ggml-org/llama.cpp/pull/31743) proposed Blackwell dual5070Ti *27B dense* MXFP4 activation FP8 vs FP4 BF16 KL0.1875→0.0898/top1 83.958→90.153%, pp4096 2533→2341 and TG~79.7; strong activation-numerical analogue, NOT QFN original 3bit weight quant or completed coding. **M3Ultra Apple evidence** [TensorFold v1.2.3](https://github.com/ashhart/TensorFold/releases/tag/v1.2.3) QFN MLX4bit 64K concurrent prefill+reply 48→8sec, prompt TTFT89→54, same tokens; [#1893 updated 17:49Z](https://github.com/ashhart/TensorFold/issues/1893#issuecomment-6665117059) **in-pass cache mark fix parked** since first-token worse5.67 vs4.38sec despite more reused tokens. **UPDATED OLD [mlx-serve #1100](https://github.com/ddalcu/mlx-serve/pull/1100)** open M4Max128 QFN Q2/GLM Q2 tool+vision/SSD text checkpoint4381 token cold81sec→restore0.48sec or process restart7.8sec, not user M1 quality. **FRESH [Strata #5327](https://github.com/Niko1221/Strata/issues/5327)** on other RTX3090 source Q2: 1M **configured** with actual~11.4K occupied engine0.1.55~116TG→0.1.56~52TG, new engine262K configured~94TG, caution context capacity not actual occupancy; [#5328](https://github.com/Niko1221/Strata/issues/5328) Ada Windows new16KPP regression, not Basalt. [#5326](https://github.com/Niko1221/Strata/pull/5326) PLE symlink alias duplicates split number in Strata when explicit --ple-gguf, OPEN; [#5315](https://github.com/Niko1221/Strata/pull/5315) queue watchdog ownership OPEN 178 Python checks no GPU. Incoai Splash [#682](https://github.com/incoai/splash/pull/682) 35B/M6 optional int8 activation path end-to-end TG133.1 vs151.9 baseline, negative transfer. **UNCHANGED physical owner** original GSQ IQ3XXS single M1Max128K278PP/34.2TG,259K258PP/31.7TG; IQ3S one64GB stretch; two separate M1Max64 original source actual128/262K targets and3–5 xHigh correct durable agents UNMEASURED. First PC only original source GSQ IQ3S .basalt v2 one Linux RTX5070Ti16+64GB32K/int8KV/spec1 HIGH; no source change, downloads, CI or user tests.


## November 5 2026 09:51 EST — native Unsloth3.1 is loadable in Strata but quality/long-context M1 unproven

[Canonical strict watch](./RESEARCH-WATCH-2026-11-05-0951.md) · [discovery queue](./RESEARCH-DISCOVERY-SCRATCHPAD.md); previous hard cutoff2026-11-04T20:48:22Z → **new conservative request-minute cutoff2026-11-05T14:51:00Z**. Strata newest source [9ed3c778](https://github.com/Niko1221/Strata/commit/9ed3c77899a5e27f1995d0f3f3e1e72e5eaa7007) catalogs Unsloth QFN 3.1 with pinned HF `d9620119`, Mac [cbef1a9f](https://github.com/Niko1221/Strata/commit/cbef1a9ff6eee9242c7bb488998c34a9f7c25daf) Q5_0 down experts/[af1ffd91](https://github.com/Niko1221/Strata/commit/af1ffd913ab624873775e17e87b540eeb9f89d43) native re-pack PLE, native [aa678f10](https://github.com/Niko1221/Strata/commit/aa678f10d0e51ac17d301c75cbb6b80783437e8b) fixes Q5_0 zero-point accumulation parity, per-expert errors ~2.1–3.1e-2→1.2e-2, no BF16/source task-grade validation. Community [#5297](https://github.com/Niko1221/Strata/issues/5297) echoes Unsloth first-party claim **UD-IQ2_XS about9GB smaller than GSQ IQ3S yet similar quality**, exact newer file bytes and controlled original QFN 128/262K matched xhigh tasks **not independently verified**. [#5296](https://github.com/Niko1221/Strata/issues/5296) StrixHalo other revision UD-IQ4_XS HIP fused Q5_0 down absent 33/48, measured4K prefill1148→529–533,23K1293→744–748 and agent80.1→145.5–148.2s, old rollback restores, cause source-audited but no per-layer profile. [#5291](https://github.com/Niko1221/Strata/issues/5291) RTX5080 4,995 short teacher forced positions gives smaller UD-IQ4_XS KL0.1163 vs larger UD-Q4_K_XL .1409 *relative to original GSQ IQ3S*, paired top1 p=.53 and no BF16 anchor/long coding, not an accuracy win. [#5283](https://github.com/Niko1221/Strata/issues/5283) two RTX3090 source original IQ3S 4 parked agent sessions x10 rounds at80K achieved 99.98% cached and0.61s return TTFT vs initial27–29s; C50 reliability old0.2.2 9/50 successful vs new0.2.9 50/50, no hard task quality retest. [#5282](https://github.com/Niko1221/Strata/issues/5282) empty deferred tool-call envelopes with Q2/XXS, no structured tool output, so measure agent completion, not finish stop. [oMLX #5087](https://github.com/jundot/omlx/issues/5087) M1Ultra 1024>896 Metal fused qwen4exp fallback, likely g13 family; #5089 open merely bypasses invalid kernel, no measured M1Max. [TensorFold #2199](https://github.com/ashhart/TensorFold/pull/2199) merged parallel2 idle-slot sampled code155–163→182–183TG on OTHER M3Ultra QFN MLX4bit, exact outputs; [#2209](https://github.com/ashhart/TensorFold/pull/2209) merged other M3Ultra35GiB cache expert SSD read .93→.83TB, wall212→196s. [mlx-serve #1094](https://github.com/ddalcu/mlx-serve/pull/1094) merged other M4Max wired idle20s18.2GB vs old5.1GB, important memory-pressure diagnosis. [TensorFold #2214](https://github.com/ashhart/TensorFold/pull/2214) OPEN two GB10 QFN NVFP4 cached 28.6K prefills22.5→1.7s thinking off, source family but **not dual Apple M1**. **HOLD:** owner single M1Max32GPU64GB pristine original GSQ IQ3XXS minimum; DS4 true128K278PP/34.2TG,259K258PP/31.7TG, original IQ3S engineering stretch. Two **independent** M1Max64 original GSQ IQ3S actual128/262K +3–5 correct durable agents UNMEASURED. PC only pristine GSQ IQ3S .basalt v2 first on Linux5070Ti16/64GB32K/int8KV/spec1 under HIGH, no new user runs. No Qwen4 official weights verified, no improved original GSQ byte budget task-quality proof. No installations/CI/hardware model runs approved.

## November 4 2026 15:48 EST — new Unsloth publisher quality report, swappable PLE and checkpoint protocol
[Strict dated watch](./RESEARCH-WATCH-2026-11-04-1548.md), [ranked leads](./RESEARCH-DISCOVERY-SCRATCHPAD.md); cutoff **2026-11-04T20:48:22Z**, previous20:17:07Z. Newly surfaced first-party same-day [Unsloth QFN Dynamic3.1 guide](https://unsloth.ai/docs/models/qwen3.8-next) (original posting hour unverified) claims 10–15% more agent/coding benchmark accuracy than GSQ-RCO and 26.2B evaluated tokens,18.1B DeepSWE+5.2B Terminal Bench, max256K agent/128K generic and xhigh preserved thought. Prior conclusion no *reported* QFN head to head now superseded: creator HAS published report, **not independently reproduced**, and exact equal size UD-IQ3XXS3.1 vs pristine GSQ IQ3_S 83.6GB per-task outcomes and statistical intervals not confirmed. Original GSQ IQ3_XXS 75.8GB smaller/practical 64GB M1 baseline. **Fresh [Strata #5248](https://github.com/Niko1221/Strata/issues/5248) at20:19:39Z:** standalone PLE precision options BF16102.4GB RMSE0, Q8 54.4/.0053, Q5_1 38.4/.0376, IQ4NL28.8/.0757 per vendor; PLE higher precision on SSD is distinct model quality hypothesis, NOT agent result. Loader format types exist but pinned SHA/shard count/installer allocation not supported cleanly; stale done file may trust replaced shard without verification. No original source PLE cross-compatibility hardware validation. **Fresh [Strata #5249](https://github.com/Niko1221/Strata/pull/5249)** 20:39:40Z OPEN nonstreamed reasoning-only max-token response content-null→empty-string, preserves tool-null; host tests 360, not successful substantive answer. **Fresh [TensorFold #2163](https://github.com/ashhart/TensorFold/pull/2163)**20:31:30Z OPEN versioned agent cache by safetensors stamp + binary SHA, cold miss after new weights or runtime, host tests no device. [mlx-serve 5b6fae](https://github.com/ddalcu/mlx-serve/commit/5b6fae449722) 20:30:26Z maintenance patch, not physical M1 throughput. Strata #5129 old conf auto benchmark updated near cutoff, no newly timestamped measurement, do not promote. Earlier #5244 Codex v2 and #1081 mlx-serve saved-state ladder are PRIOR window. No new actual M1 physical128/262K or equal dual M1 xhigh success; owner PC original pristine IQ3_S Basalt v2 first one slot only; no downloads/builds/CI or HIGH. **Next hard cutoff2026-11-04T20:48:22Z**.

## November 4, 2026 15:17 EST — Dynamic 3.1 changes actual QFN comparison; agent v2 fork/cache and GSQ same-card measurements

[Strict dated watch](./RESEARCH-WATCH-2026-11-04-1517.md), [ranked queue](./RESEARCH-DISCOVERY-SCRATCHPAD.md); prior cutoff2026-11-04T14:50:39Z → **new cutoff2026-11-04T20:17:07Z**. **FRESH official [Unsloth QFN commits](https://huggingface.co/unsloth/Qwen3.8-Flash-Next-GGUF/commits/main) 15:15–17:43Z** Dynamic3.1 files and mix n match engram; UD-IQ3_XXS v3.1 at HF commit3f3ba9c four GGUF shards10.9MB+49.9GB+4.87GB+28.8GB PLE (83.6GB total, ~54.8GB transformer), directly comparable **size** to pristine GSQ IQ3_S 83.6GB total, NOT smallest IQ3_XXS 75.8GB. No published independently matched BF16 KL or repeated long xhigh coding/tool-agent comparison. [Basalt #240](https://github.com/jesdga95/basalt/issues/240) created19:18Z requests 3.1 support but unimplemented; original GSQ IQ3_S first-PC pack unchanged. **FRESH exact-source same-platform [Strata #5227](https://github.com/Niko1221/Strata/pull/5227) XXS and [#5230](https://github.com/Niko1221/Strata/pull/5230) S**, one RTX4090 24GB/64GB host, same engine0.1.56 DFlash2/int8KV128K configured, short TG164.2 vs119.1; physical4K XXS2868PP/134.8TG vs S2219PP/113.6TG; physical16K XXS4906PP/153.6TG vs S3541PP/102.5TG. Differences reflect expert residency and drafter acceptance as well as quant bytes, neither physically **128K occupied** nor user RTX5070Ti/M1; 12/12 basic sanity only. **FRESH [Strata #5244](https://github.com/Niko1221/Strata/pull/5244)** OPEN Codex multi_agent_v2 agent_message/call/output and fork_turns=all prompt inherited collaboration namespace: other R9700 gfx1201+64GB host official original GSQ IQ3_S 25/25 /v1/responses 200, child fork reused0/12974 read13.04s→13517 reused/808 read1.78s, actual tool permission list remains child restricted, no Mac/device run and 25/25 HTTP does not equal evaluated coding success. **FRESH [mlx-serve #1081](https://github.com/ddalcu/mlx-serve/pull/1081) MERGED** M5Ultra DeepSeek module checkpoint ladder fork TTFT8.72→0.13s at28.6K with +30.4MB rung/3 kept, no owner QFN proof; [#1080](https://github.com/ddalcu/mlx-serve/pull/1080) OPEN preserves prior tool-result payloads, M4Pro test3/3 before1/3, full Zig suite contains16 inherited failures. **Basalt new main [9ef7975](https://github.com/jesdga95/basalt/commit/9ef7975792bb) tool-result images** and [bbf2f5b](https://github.com/jesdga95/basalt/commit/bbf2f5bb783a) GCC13+ documented (not GCC12 fix); old parallel stdout race #229 remains. **[Strata #5234](https://github.com/Niko1221/Strata/pull/5234)** other 4070TiSUPER16 +31GB host RAM14GiB expert cache ~5x 4/16K PP on original QFN IQ2_XS BELOW quality floor; no 5070Ti original IQ3_S A/B. **[Strata #4818](https://github.com/Niko1221/Strata/issues/4818) updated old** Coder IQ1M half-expert changed weights Oct19 author SWEbench gain75.60→79.20, different model not quant improvement on full QFN. Original single M1Max32GPU64GB minimum pristine GSQ IQ3XXS, stretch IQ3S, DS4 physically original128K278PP/34.2TG,259K258PP/31.7TG; separate previous M1+ANE8/24K PP474/475, 4/20K TG+4% old. Dual independent M1Max64 original IQ3S true128/262K and3–5 durable successful coding agents remain UNMEASURED. No user download/install/CI/physical benchmark/auto tuning/HIGH approval.

## November 4, 2026 09:50 EST — first Gyro-M M5Pro64 physical128K, IQ3S multiagent quality risks, PLE policy

[Strict dated watch](./RESEARCH-WATCH-2026-11-04-0950.md) / [ranked scratchpad](./RESEARCH-DISCOVERY-SCRATCHPAD.md). **Exact strict cutoff 2026-11-04T14:50:39Z**, previous12:31:26Z. **FRESH [Strata #5217](https://github.com/Niko1221/Strata/pull/5217) M5Pro20GPU64GB Gyro-M TQ2_0** physically 129224-token prompt497PP and correct test at128K window; context32K full24576 experts44.0TG,64K88%34.7,128K85%33.0,12/12 basic sanity. 262K starts with79% experts but actual262K full request **NOT completed/reported at cutoff**. This is **M5 Pro, NOT 2021 M1Max32GPU64GB** and does not prove source-GSQ IQ3XXS quality. Old Paperniuk DS4 original source IQ3XXS codebook GPU+ANE PP8/24K ~474/475 and separate short TG+~4% unchanged, previous physical 128K278PP/34.2TG and259K258PP/31.7TG still best owner-exact long run. User's minimum quant GSQ IQ3XXS, GSQ IQ3S memory stretch. **FRESH [Strata #5212](https://github.com/Niko1221/Strata/issues/5212) RTX4090 48GB/283GiB HOST original source IQ3S** four real parallel 18-batch code reviews with204800 configured context, DFlash solo and batch-MTP multi, aggregate **172.2→203.1 end-to-end generated-token/s** (+17.9%) for1→4 active, per-stream172→51–53, expert hit99.8→98.5%, 2/4 streams got empty parsed reviews with no HTTP error on same unit. One test per slot setting, all source agent outcomes not independently validated, can't infer 5070Ti/M1 rates. **FRESH [Strata #5218](https://github.com/Niko1221/Strata/pull/5218)** 100K prompt/242 tools looping thought across IQ3S/UD-IQ4XS/NVFP4,33/42 degenerate, opt-in punctuation/hyphen report/wrap test10/12→0/12 but may truncate valid reasoning; not proof of quality improvement, recommend report-only failure labeling. **FRESH [Strata #5220](https://github.com/Niko1221/Strata/issues/5220)** other 5070Ti16 with96GB Windows host, Q2_0 source model: automatic PLE RAM residency pushes85.6/95.4GB RAM,124.2 TG; STRATA_PLE_AUTO_RAM=0 leaves47.8/95.4GB,128 TG, same PLE shared across quant sizes but IQ3S not physically A/B and user's PC is64GB and Basalt not Strata. Formalize SSD PLE first and system RAM watermark, no cross-runtime flag transfer. Other [#5213](https://github.com/Niko1221/Strata/issues/5213) & [#5215](https://github.com/Niko1221/Strata/issues/5215) R9700 UDQ4XL planner flaws +6.6% TG/+9.4% short PP, not original source. [Basalt #238](https://github.com/jesdga95/basalt/pull/238) 4x5070Ti NVFP4 title only before cutoff, no validated results; Basalt 0.2.1 no new main source, previous GCC12 compiler (#235) and parallel BT/PL output (#229) remain first-PC correctness gates. Older Strata #3584 exact prefix reuse RTX3090 IQ3XXS historical edit-chain gain, new rebase not new speed test. No official new Qwen4 weights, Unsloth QFN Dynamic3.1 same-source verified quant, original ISTA GSQ update, equal dual M1 complete experiment or fresh physical M1128/262K latest-source result. **Original two independent M1Max64 GSQ IQ3S actual128K≥425PP/40TG,262K≥400PP/35TG &3–5 independently successful durable xhigh agents targets remain UNMEASURED.** First PC original pristine GSQ IQ3S .basalt v2 ONLY, one RTX5070Ti16/CoreUltra7 265F/64GB Linux one slot32K/int8KV/spec1, CPU-double and agent tool correctness first, HIGH hardware gate. No device/build/CI/download/install/autonomous runs.

## November 4, 2026 07:31 EST — strict M1 codebook research and long-agent state fidelity

[Immutable Nov4 dated watch](./RESEARCH-WATCH-2026-11-04-0731.md), [ranked scratchpad](./RESEARCH-DISCOVERY-SCRATCHPAD.md); prior cutoff 2026-11-04T02:09:00Z → **new exact cutoff 2026-11-04T12:31:26Z**. **FRESH Paperniuk DS4 original QFN GSQ IQ3_XXS M1Max** [991b1ffa](https://github.com/paperniuk/ds4/commit/991b1ffa0fd1e7e547773fc93dcb1183b96b7c33) GPU prefill8K314→351 PP/24K311→359, **GPU+ANE 8K390→474,24K392→475 (+~21%)** via register-tiled codebook expert kernels, NLL over1024 tokens unchanged within test spread/top1 logits same; [578be4f9](https://github.com/paperniuk/ds4/commit/578be4f9d3c73143fb127dc8b0b1f949beb1c47f) codebook MoE decode two-round benchmark4K29.4→30.5TG,20K29.1→30.4, **not same test config as old DS4** original GSQ IQ3XXS 128K278PP/34.2TG and259K258PP/31.7TG. No actual physically filled128/262K latest commit and no xhigh agent quality confirmation. **Quality-first** single M1Max32GPU64GB pristine ISTA GSQ IQ3XXS minimum viable, pristine IQ3S if safely resident; Q2-only not daily driver. **FRESH [Strata #5176](https://github.com/Niko1221/Strata/issues/5176)** other M5Pro20GPU64GB Gyro-M TQ2_0 all24576 experts/29.88GiB fit memory after stopping other servers, old setup allocated64 slots and streamed unnecessarily; new resident short43.4–46TG,4K43.5–44.5,16K42.3–42.8, no matched BF16/GSQ xhigh quality and NO M1Max actual128/262K. **REDISCOVERED OLD [ISTA HF discussion #65](https://huggingface.co/ISTA-DASLab/Qwen3.8-Flash-Next-GSQ-RCO-GGUF/discussions/65)** replace GSQ IQ3XXS dense spine3.83GiB with Unsloth Q8_0 dense5.09GiB (+1.26GiB), single other RX9070XT reporter n9×2 seeded bug tasks18/18 both arms, fewer tool calls/wrong claims with tiny/unreplicated sample, not new official quant, no native M1 proven.

**FRESH agent correctness:** [Strata #5211](https://github.com/Niko1221/Strata/pull/5211) OPEN automatic disk L2 slot autosave proposed (one M5Pro Gyro34K replay without state ~41s, no real save A/B; host tests only), [mlx-serve #1075](https://github.com/ddalcu/mlx-serve/pull/1075) MERGED serial-stop QFN/qwen4_exp checkpoint prompt−31→prompt+reply+2 and prevents orphan tool-result pair after history truncation, [#1079](https://github.com/ddalcu/mlx-serve/issues/1079) production Mac192GB QFN iQ4.7 26.11.1 retained session state ratchets memory99→157GiB until refusals, report/rollback control but no independent reproduction; [#1078](https://github.com/ddalcu/mlx-serve/issues/1078) MTP adaptive cost contaminated by one noisy 155ms vs12ms probe can collapse100+ TG to10–40 on unrelated M5Ultra. Completion fidelity requires atomic checkpoint, exact GDN/QSA/PLE+MTP generation/commit, bounded idle memory and tool output before judging raw speed. [Basalt #229](https://github.com/jesdga95/basalt/issues/229) 0.2.1 still potentially allows stdout token BT/progress PL interleave under parallel load and truncated reply; one-slot first-PC unaffected, concurrency NOT certified. [Basalt #235](https://github.com/jesdga95/basalt/issues/235) 0.2.1 compile fails with GCC12 due unguarded -mavxvnniint8, GCC13 tested workaround, not merged. First owner PC original IQ3S Basalt v2 one RTX5070Ti/64GB host, initial32K/int8KV/spec1/high gate and exact Q6K head/Codex tool parity remain.

**FRESH external analogues:** [oMLX #5065](https://github.com/jundot/omlx/pull/5065) MERGED helper prefill M3Ultra full primary + M5Max128, QFN64K PP1309→3666 (primary holds entire model, DOES NOT split Q4XL across two 64GB M1s); [#4901](https://github.com/jundot/omlx/pull/4901) merged oQ4e M5Max QSA 2–6% decode gains, no M1; [Strata #5203](https://github.com/Niko1221/Strata/pull/5203) OPEN true 976K QFN IQ3S RTX4090 optional FP16 QSA PP2954→3270, small non-bitwise selection changes, near<=262K marginal and CUDA-only; older bitwise [#4119](https://github.com/Niko1221/Strata/pull/4119) 256K RTX3090+5.2% PP. [Strata #4868](https://github.com/Niko1221/Strata/pull/4868) added dual RX6800XT16 EACH, **128GB HOST** Unsloth UD-Q4XL4K26.4TG/16K28.5 vs older GSQ IQ3XXS dual RX6800XT+96GB host4K47.4/16K47.6, quant/RAM/runtime confounded; NOT user RX6800 NONXT ONLY16GB host. No verified new official Qwen4 checkpoint, original revised ISTA GSQ or source-compatible QFN Unsloth Dynamic3.1. **Two independent M1Max64** source IQ3S actual128K≥425PP/40TG,262K≥400PP/35TG,3–5 durable correct xhigh coding agents AA-like≥38 remains UNMEASURED. No user hardware, CI, installs, schedules or HIGH approval.

## November 3, 2026 21:09 EST — strict deltas in Basalt release, Gyro-M streaming and quality evidence

[Watch](./RESEARCH-WATCH-2026-11-03-2109.md), [scratchpad](./RESEARCH-DISCOVERY-SCRATCHPAD.md); previous cutoff2026-11-03T20:57:41Z → **new2026-11-04T02:09:00Z**. FRESH [Basalt0.2.1 release](https://github.com/jesdga95/basalt/commit/1b3f69641c989f2c1b6b6faf1525a65574fa1446) 00:39Z post0.2.0 source IQ3S 5070Ti Windows CUDA byte/head/Codex tool fixes, safer remote image path/URL fetch, v2 original model format unchanged; NO owner Linux run. [Basalt quality](https://github.com/jesdga95/basalt/blob/main/docs/precision/quality.md) now uses original BF16 base: NVFP4 QFN with 100×512-token WikiText, Q8_0 dense vsQ6K dense ΔKL−0.0059 /~7% slower prose, int8KV vsfp16 ΔKL statistically unresolved, K8V4+0.0056, q4_0KV+0.0093. **NVFP4 only, <=512 tokens where QSA select-all: NOT source GSQ IQ3S deep128/262K or agent-fidelity proof**. FRESH [Strata #5168](https://github.com/Niko1221/Strata/pull/5168) Gyro-M trellis 71GB streamed internal SSD on **M5Pro20GPU64GB**, configured32K/no thinking/3 reps: chat25.7→35.5 TG and six-turn agent22.5→28.6 with MTPspec2 (+38/+27%), DFlash2 24.7, prefill 4/16K down~5%; no quality pass, no M1Max or occupied128/262K. [#5167](https://github.com/Niko1221/Strata/pull/5167) streaming trellis metadata types patch OPEN and [#5169](https://github.com/Niko1221/Strata/issues/5169) default96GB streaming-MTP cut contradicts physical advantage. FRESH [Strata #5166](https://github.com/Niko1221/Strata/issues/5166) RTX5070 12GB/64GB host original GSQ IQ3XXS 141.3TG across9 short max192-token requests, MTPspec12, expert hit94.5%, configured192K NOT consumed. [TensorFold #2078](https://github.com/ashhart/TensorFold/pull/2078) OPEN native M3Ultra256 dense27B GGUF Q4K_M ~2.8TG short, exact reference24/24 prefix, NOT QFN IQ3S or Apple7. vLLM exact committed KV and zero-output error checks are different-engine state analogues. **User single M1Max32GPU64GB original IQ3XXS quality floor and IQ3S stretch; DS4 actual128K278PP/34.2TG,259K258PP/31.7TG unchanged, Splash 36–42TG old context unknown. PC original IQ3S pack v2 first on Linux5070Ti16/64GB with Basalt0.2.1 proposed only; exact tool/cache/KV and CPU-double still untested by owner; two independent M1Max64 original128/262K≥425/40 and400/35, 3–5 correct durable xhigh tool agents AA-like≥38 still UNMEASURED. RX6800 NONXT host ONLY16GB. No Qwen4 official weights/QFN Unsloth v3.1 newly verified. No device/CI/model execution or HIGH approval.

## November 3, 2026 15:57 EST — strict watch 18:50:28Z→20:57:41Z, new quant theory verified in another Qwen

**Canonical [dated watch](./RESEARCH-WATCH-2026-11-03-1557.md) and [LATEST](./RESEARCH-WATCH-LATEST.md); NEXT cutoff2026-11-03T20:57:41Z.** Single M1Max32GPU64GB pristine GSQ IQ3_XXS floor, pristine IQ3_S quality stretch, DS4 source IQ3XXS physically128K278PP/34.2TG;259K258PP/31.7TG; Splash same M1 QFN IQ3XXS previous36–42TG context unknown, no new deep source GSQ PP/TG. **FRESH [vLLM #62750](https://github.com/vllm-project/vllm/pull/62750) MERGED20:47:40Z**, 32-block Hadamard rotate on MXFP4 GDN linear projections in Qwen3.8-2.4T-A95B TP8 MI355X: GSM8K 140 fixed/98 broken vs RTN (p=.0077), 4.7% shorter; GPQA ~9.6% shorter/no significant accuracy delta; BF16 near-retention, PyTorch path TG−6–12%, separate #63272 fused reported ~1% cost. **NO original QFN IQ3S-equivalent 3.0bpw model, no Apple7 quant integration, no permission to experiment**. **FRESH [mlx-serve #1070](https://github.com/ddalcu/mlx-serve/pull/1070) MERGED19:20Z**, DeepSeekV4.1 TP 2×M3Ultra512GB TB5 measured DSpark TG56.2→88.4, PP8.8K1018→1608, SSD prompt state restore and 64-request stress; NOT dual M1Max64 QFN Q4XL or source IQ3S 128/262K. **FRESH [Strata #5146](https://github.com/Niko1221/Strata/pull/5146) OPEN19:09Z**, gfx1030 RX6900XT 128GB host DFlash2 Q4 micro−21% but whole predicted ~+0.7%, DFlash2 one-card ~4.4% better MTP, two-card ~10–14% worse because pipelining disabled; owner's RX6800 is NONXT and **ONLY16GB host**. **FRESH [#5147](https://github.com/Niko1221/Strata/issues/5147)/[#5149](https://github.com/Niko1221/Strata/pull/5149) OPEN**, first prompt stage0 MTP HIP pipeline2 hangs at0tokens watchdog60s, branch fix drains stage0 and returns, no quality/speed A/B; [#5151](https://github.com/Niko1221/Strata/issues/5151) OPEN gfx103x default batched prompt nonfinite ROCm builds, explicit FP16 route finite faster but changes arithmetic, default flip only proposed, and prior #5136 default conditional route-tail7 must disable for exact source quality. **FRESH [Basalt main97ff0618](https://github.com/jesdga95/basalt/commit/97ff0618487625eaf39c9449c29282c35f0ae4ad)** removes unreachable remote-expert path, no first-PC gain; owner Linux RTX5070Ti16/64 host first-run ONLY original GSQ IQ3S .basalt v2, 32K/int8/spec1 and CPU-double/agent tools HIGH-gated; no owner Linux test. **FRESH [TensorFold #1985](https://github.com/ashhart/TensorFold/pull/1985) merged20:56Z** hardware attested benchmark multi-rank receipts, no model benchmark; OPEN #2017/#2038 late updates on Apple base M1 Linux Vulkan 2B4bit not macOS M1Max QFN. No verified official Qwen4 weights or QFN Unsloth Dynamic v3.1 quant matching GSQ3S. Two M1 original source IQ3S actual128K>=425PP/40TG,262K>=400PP/35TG &3–5 durable agent passes remain **UNMEASURED**. No physical device tests/CI/downloads/automation. High-approval state preserved.



## November 3, 2026 13:50 EST — Strict source watch advancement (2026-11-03T18:50:28Z)

**Canonical** [strict dated watch](./RESEARCH-WATCH-2026-11-03-1350.md) and [LATEST](./RESEARCH-WATCH-LATEST.md). Prior cutoff 2026-11-03T05:37:47Z. Quality-first M1Max32GPU64GB: original ISTA GSQ IQ3_XXS is minimum acceptable, IQ3_S better-quality resident stretch; DS4 actual IQ3XXS 128K278PP/34.2TG and259K258PP/31.7TG. Rediscovered [Splash #40](https://github.com/paperniuk/splash/pull/40) **actual M1Max32GPU64GB Splash1.5.0-m1 QFN IQ3_XXS 36–42 TG with context unspecified**, so previous 50–65 TG Splash 3XXS forecast too optimistic as default; no deep128/262K Splash QFN source GSQ full benchmark. Fresh [Splash #45](https://github.com/paperniuk/splash/pull/45) OPEN M2Max38GPU fused gate/up at fixed8 rows UD-IQ3XXS cycle69.90→68.50ms (-2%) but adaptive window58.41→59.22ms (+1.4%); Unsloth variant and different chip, not owner's GSQ/M1 TG gain. [Basalt #226](https://github.com/jesdga95/basalt/issues/226) other RTX5060Ti16/60GB host original QFN IQ3_S pack q4_0KV spec6 physical77–78TG short,57.9–66.1TG at134K; cold91/162K2030–2130PP, 262K configured only. Author corrected Basalt internal MTP **786MiB**, external DFlash ~625MiB, *not* 5.2GiB memory saving. Latest source Basalt main eligible [6e67f90c](https://github.com/jesdga95/basalt/commit/6e67f90cd303eb1230a001cfe13ed683ded0781b) with broadened byte safety/profile/RAM guard; no owner 5070Ti Linux verification, keep original ISTA IQ3_S pack v2/one GPU32K int8KV spec1/no lossy route and HIGH approvals. [Strata #5136](https://github.com/Niko1221/Strata/issues/5136) conditional default route-tail skip rank7 on CUDA/certain HIP changes exact outputs; set STRATA_ROUTE_TAIL_SKIP=0 for exact quant quality, confirm log, not every backend. [Strata #5135](https://github.com/Niko1221/Strata/pull/5135) other RX6800 **XT** Swift1.5 IQ3S vsIQ3XXS 4K/16K TG -9–11%, ~equal PP, 61GiB host; owner's RX6800 NONXT has ONLY16GB host. [oMLX #5062](https://github.com/jundot/omlx/pull/5062) MERGED M3Ultra rank tool-turn prefix cache, fifth request reused743→9266 tokens of12101; [#5065](https://github.com/jundot/omlx/pull/5065) OPEN QFN 64K PP1309→3666 on M3Ultra512GB + M5Max128GB *primary fully holds model*, does not solve Q4XL on 2×M1Max64. [TensorFold #2005](https://github.com/ashhart/TensorFold/issues/2005) OPEN mixed backend pipeline RFC 20/40KiB stage-row, no two-M1 model. No verified newly released official Qwen4 weights or QFN Unsloth v3.1 comparable same-source quant. No owner physical hardware/model/CI run; all targets pending actual128/262K occupied xhigh tool/coding success. Next strict cutoff2026-11-03T18:50:28Z.



### November 3, 2026 00:37 EST — post-tag Basalt correctness integrations and updated Metal/Unsloth evidence

[Strict dated watch](./RESEARCH-WATCH-2026-11-03-0037.md) / [ranked discovery](./RESEARCH-DISCOVERY-SCRATCHPAD.md); prior cutoff Nov2 19:02Z → **new exact user cutoff `2026-11-03T05:37:47Z`**. **FRESH MERGED main Basalt original source IQ3S fixes:** [#175] 01:45Z Q6K head candidate count overflow makes greedy spec7/8 wrong, now exact rescore, [#178] 04:19Z skip unneeded prompt exact heads; [#208] 02:37Z oneOf/anyOf/$defs Codex tools previously sent {}, now schema property union in grammar/parser, but variant validation still client side; [#167] 04:30Z quoted inner <function>/<parameter> literal string args preserved (640 Python serve pass3skip); [#176]03:23Z last speculative window no longer commits undelivered tokens, reported branch short-turn fallback12/36→0/36 (TTFT8.29→5.20s stacked other code; no isolated post-merge owner improvement); [#177]02:36Z prompt CPU expert selection uses canonical cache tiers not transient loans (numerics change); [#130]02:55Z fixed width-dependent GDN middle on <160 SM in ordinary stream; [#136]02:36Z prefill fused IQ parity fixture had compared v2 against itself, now truly native-v2 compare. **CRITICAL FRESH 05:35:36Z [Basalt main 5bdb6c61](https://github.com/jesdga95/basalt/commit/5bdb6c61ff99247899515c378856f49728e4a69b)** explicit shifts/masks instead of pointer reinterpretation for IQ3S/IQ2S code/sign bytes in MMVQ+MMQ, addresses previous real **RTX5070Ti Windows** corrupted optimized dot and loops issue #121. Issue still OPEN in metadata; user Linux/64GB original IQ3S pack full numeric output/agent not tested. NEW risk [#219] 2×5060Ti Linux other peer setup cold157K watchdog Xid8 not RAM OOM; not owner's one GPU. **Basalt CPU AVX-VNNI BMI2 #197/#199/#200** merged03:59Z, mixed IQ3S/IQ2S/IQ4NL/Q2_0 tensor kernels, prior micro but no full end-to-end 265F quality/speed. **Operational plan change:** Basalt remains PC FIRST **ONLY official original GSQ-RCO IQ3_S v2 .basalt**, but old `v0.2.0` tagged binary lacks these fixes; propose PIN post-tag main SHA above for future *user-owned* first test, format v2 unchanged; no alternative quant fallback, spec1/32K/one GPU, CPU-double reference+Codex exact actions first; no physical authorization given.

**UPDATED OLD Strata #3536** new Nov3 revalidation on v0.2.10 M5Max128/QFN GSQ IQ3S **abliterated variant** eliminates unused Metal session QSA K/V pools, 262K configured phys16.99→10.61GiB, two slots37.28→18.15, greedy short outputs match; OPEN, no M1Max64/actual262K agent result. **UPDATED OLD #3541** M5Max same source variant save/reload session in another engine for 28,785-token prompt: 676MB/123ms save/120ms reload and95/95 follow-up, OPEN, session files still refuse batch/layer split. These are separate Strata optimizations and **cannot be added** to paperniuk/ds4 M1Max Q2_0 compact i8 KV 7.8→4.5GiB savings; different allocators. **FRESH MERGED TensorFold #1611** source-family MLX4bit HIP gfx1151 128GB host ngram CPU gather1.75–2.5× synthetic, first-cold 7.4K TTFT48.44→28.55s due reclaiming checkpoint page-cache29GiB, later neutral, decode neutral, NOT Metal. **FRESH MERGED TensorFold #1925** different CUDA FP4 Local 6K/24K TTFT~0.5–1%, not owner. **Unsloth Nov2 DeepSeek Dynamic v3.1** 512K agentic/128K general and35.1B benchmark tokens are different-model head-to-head; **no released QFN v3.1 and no same-engine/PLE original IQ3_S superiority**. Existing Unsloth QFN UD-IQ3XXS49.6GB transformer vs ISTA IQ3S54.8/ISTA IQ3XXS47; independent Oct10 talisp 256K–1M Unsloth UD-IQ4XS/UD-Q6/Q8 3-needle retrieval measures operational, not long coding-quality. Official Qwen4 checkpoint not verified as of exact request cutoff. **Two owner M1Max64 original pristine source128/262K PP/TG and3–5 correct durable agents unchanged unmeasured.** No model execution, downloads, CI, hardware tests or HIGH approval.

### November 2 2026 14:02 EST — M1 QFN attention KV int8 saves memory, PLE precision not yet worth changing

[Strict dated watch](./RESEARCH-WATCH-2026-11-02-1402.md), previous cutoff2026-11-02T15:02:32Z → **new conservative request-minute 2026-11-02T19:02:00Z**. FRESH paperniuk/ds4 main **220251f** native Qwen3.8 FlashNext Metal compact **int8 K/V with FP16 scales/32 + FP16 raw indexer keys**, actual262K attention cache **7.8→4.5GiB**, checkpoint budget35→22KiB/tok and incompatible formats rejected by state tag, optional DS4_QWEN4_KV_F16=1. M1Max physical source-family **Q2_0** teacher-forced PP+1% decode−1.8%, 16/64K 128/128 top1, mean KL<=.0006, PPL within.5%, no original source GSQ IQ3S/actual262K outcome or full xhigh multiagent acceptance. FRESH paperniuk 5c63fe appending vision suffix preserves Qwen image wrapper tokens across live prefixes, only host/frontend tests. FRESH [Strata #5010] original IQ3S HIP FP8 PLE vs original IQ4NL,~440K short speculative draft acceptance75.30→77.01%(+1.71pp), at1000-token cap +.49pp nonsignificant, task outcomes no demonstrated lift, table26.8→47.7GiB disk while host RSS~53GiB and prelookup slightly slower; retain IQ4NL default in source baseline, no unapproved alternative pack. FRESH OPEN Basalt #214 optional session affinity avoids observed71K conversation copy1.35sec, NO A/B, #215 bench VRAM cache hit metrics add three JSON fields with no decode change, #213 exclusivity in four GPU layer split old concurrent PP163–174 vs solo3900 and117GB reread but unmatched A/B/no correctness test; none first-PC single-slot speed. FRESH Strata #5020 different UD-Q4_K_XL on2×V100 shows44.86GiB duplicate VRAM-cached expert host array, 3 systemd-oomd user-slice kills/90min; not proven Basalt current host copy but admission floor warning. FRESH oMLX #5045 3×180K QFN oQ3.5 M5Max after memory-throttled abort streams never terminate, clients waiting37min (closed issue not verified fixed); resilient xhigh requires terminal event. FRESH Strata #5013 other RX9070XT Windows sustained two140K agent workload warm decode62.1→35.8 at7h and restored after restart; not owner's GPU measurement, shows uptime gate. FRESH vLLM #64444 main host-side KV store presence fix tests102/11 skip, other-model state analogy. **PC FIRST official Basalt v0.2.0 GSQ IQ3_S v2 ONLY**, no Q2_0/IQ3XXS/NVFP4 or modified PLE, same open Codex #208, Q6K head #175 and speculative last turn #176, same5070Ti Windows math #121 Linux unverified. **Two M1Max64 real128/262K, 3–5 independently correct durable xhigh source IQ3S agents remain unmeasured, numerical goals HOLD**, oQ5e/BF16 quality /oQ4e speed comparisons unchanged. No validated Qwen4 official weights or new original optimized quant. No devices/CI/model operations or HIGH approval.

### November 2, 2026 10:02 EST — physical Flash-Next multi-Mac pipeline is real, original IQ3S goals unmeasured

[Strict watch](./RESEARCH-WATCH-2026-11-02-1002.md), previous cutoff06:03:46Z → new **2026-11-02T15:02:32Z**. **FRESH OPEN oMLX #5033** Qwen3.8-Flash-Next **oQ5 MLX** text-only pipeline physically M5Max128+M1Max32; stage headroom cut6 layers works, cut9 OOM, PLE on SSD and MTP on rank0, 63,053-token needle chunk4K PP864 TG43.8 TTFT73sec (2K PP783 TG37.5,3K PP822 TG43). NOT original ISTA GSQ IQ3_S, not owner's two M1Max64 TB4 nor actual128/262K and3–5 xhigh agents. **FRESH MERGED TensorFold #1926** GGUF v3 reader + exact ordinary affine quant repack, no GGUF-serving family and missing original IQ3_S/IQ4_NL codebooks; cannot label native source GGUF complete. **FRESH MERGED TensorFold #1901** CUDA GB10 other FP4Local model cold startup74→48sec, #1739 opt-in CUDA shared-lane attention ~1–2.7% short, no direct Mac or owner PC transfer. **FRESH OPEN #1945** per-request KV byte ledger with no families converted or concurrency gains yet. **Basalt 0.2.0 PC FIRST remains official GSQ-RCO IQ3_S v2 ONLY** on RTX5070Ti16 Linux+64GB host, one GPU/slot, spec1, no lossy routing and no lower-quant fallback. OPEN #208 tool union arguments, #175 Q6_K spec7/8 argmax, #176 short-turn speculative overcommit, previous same GPU Windows #121 IQ math; UPDATED OLD #157 cuBLASLt prompt shape consistent but same-build starts differ in FP rounding and PP neutral, draft not ready; #201 closed unmerged due page-rounded pin RAM undercount. **Strata #5002** dual3090 IQ4_XS DP prefill +16–67% long but reduced some MTP acceptance; not single owner 5070Ti or TB4. **Strata #4990** AMD RX6800XT+RX6600 Windows with64GB HOST IQ2XS short tests, not owner RX6800 NONXT ONLY16GB HOST. **Qwen4 official weights still not verified**; qwen4_exp is existing preview. All owner source128/262K and durable agent numeric goals HOLD, no device tests/CI/quant or HIGH authorization.

### November 2, 2026 01:03 EST — Fresh Basalt Codex tool schema and Mac agent cache weaknesses

[Dated watch](./RESEARCH-WATCH-2026-11-02-0103.md), prior research cutoff2026-11-01T21:15:58Z→NEW **2026-11-02T06:03:46Z**. Owner PC still **Basalt0.2.0 + official only GSQ-RCO IQ3_S v2 pack** on Linux RTX5070Ti16/CoreUltra7 265F64GB host; no fallback quant, no machine action. **FRESH OPEN Basalt #208**, physical QFN IQ3S pack v2 on 2×RTX5070 12GB/61GB RAM shows Codex discriminated oneOf/anyOf schema tool arguments collapsing to {} in 4/4 main requests and valid 4/4 branch; local title+role changes also present, not current main E2E and union parser over-approximates schema so client must still validate. **UPDATED OLD Basalt #152** late developer messages reclassified user and structured JSON title with tools 400; **FRESH merged main commits 2c88993/a04edb9 02:28Z** address request-format and role fidelity, union fix not merged. Prior OPEN Basalt #175 source IQ3S Q6K high-spec incorrect output and prior same5070Ti Windows #121 mixed IQ3S/IQ2S wrong GPU dot remain gates before real agent. **FRESH Strata #4963** physical RTX5070Ti16 Windows/CoreUltra9 285K/128GB RAM STRATA **NVFP4-NVFP4-BF16** different pack speed short TG87.2,4K PP2717,16K PP3309, agent TG111 and69.3% prefix hit; configured262K not truly occupied, no source quality; **NOT** owner Basalt IQ3S speed forecast. **FRESH Strata #4972** 2×AMD W7900D all experts VRAM resident and unnecessary file prefetch disabled TG57.3→80.4, but owner GPU16GB never all expert resident; 8-client variability contradicts simple aggregate claim. **FRESH MERGED oMLX #5028** FP16 fused HC/GDN for existing Qwen3.8-Flash-Next oQ2.5e FP16 (Qwen4-Exp preview), M2Max MTP ON short TG33.6→35.6, M3Ultra67.8→89.9; not newly shipped Qwen4 and not original M1 source IQ3S long-context. **FRESH OPEN TensorFold #1893** 6bit M5Ultra native FlashNext Metal parallel2+ cache mismatch and huge long-agent queues, #1894 no forced/named tool_choice and no response_format (auto strict works) — different backend but agent gate. **UPDATED OLD CLOSED TensorFold #1461** M5Max SSD PLE sequential tiny gather adds 3.7ms plain decode token/16–17ms drafted; author batched reader improves M5 other quant, not M1 IQ3S source speed. **FRESH OPEN oMLX #5024** heterogeneous 3-Mac DeepSeekV4.1 expert rank offload including an M1Max32GB,60K prompt213s,100K300s timeout; NOT source QFN two-M1 Relay. **FRESH TensorFold #1901** CUDA GB10 FP4Local cold load 74→48s through direct reads and fewer repeated shard openings, unlike Basalt v2 pack. Official Qwen4 weights / Qwen4-27B downloadable release not verified by cutoff. Numeric source 2-M1 real128/262K, 3–5 independent xhigh agents and PC complete user-host test remain UNMEASURED; no tuned quant, installations, CI, automated jobs or HIGH approval.

### November 1, 2026 16:15 EST — Basalt v0.2.0 original IQ3_S-only, model-file break and accuracy gates

[Dated strict watch](./RESEARCH-WATCH-2026-11-01-1615.md), prior cutoff Oct31 22:12:24Z → NEW **2026-11-01T21:15:58Z**. Latest user quant decision from Oct31 22:53:39Z controls: **FIRST-PC Basalt with ONLY official GSQ-RCO IQ3_S** on one Linux RTX5070Ti16 sm120/CoreUltra7 265F64GB DDR5, no lower or alternative pack even for smoke. **FRESH RELEASE Basalt v0.2.0** requires v2 .basalt; v1 refused, official v2 IQ3S or source conversion helper without changing weights; second full-copy disk space needed. HC8 moved into model, expert profile engine-side. **FRESH merged main 5aa4b15** pinned bulk O_DIRECT stage alignment corrects previous #179 startup-fail path, but no owner boot proof. **Release measured +13% decode on NVFP4 two different GPUs**, FRESH community #207 single RTX5090 NVFP4 311.8→369.2 tok/s (+18.4%) after 306 changes and file migration, not a quant-isolated or owner-PC IQ3S forecast. **STILL OPEN Basalt #175** source IQ3S Q6_K candidate overflow wrong argmax when spec7/8; new release optimized Q8_0 head is different; #178 depends on #175. **UPDATED OLD #176** short turn speculative rows not delivered can cause 12/36 fallback, stack new RTX5080 data TTFT8.294→5.198s after 8-token reply, not single-patch isolated. **Source 0.2.0 route-prior/tail-skip and relaxed drafting are lossy opt-in**, IQ3S author routing comparison KLD.1551→.2440 and top1 87.27→84.33 while prose TG341→314, so prohibit for initial xhigh correctness. **FRESH OPEN Basalt #197** BMI2/AVX-VNNI IQ3S/IQ2S CPU kernel, #199 IQ4NL and #200 Q2_0 mixed tensor-specific CPU proposal; preliminary parity passes, no end-to-end throughput/quality and no merger. Prior #121 Windows same 5070Ti IQ3S/IQ2S wrong optimized CUDA math remains no verified owner Linux repro/fix. FRESH Strata #4940 other RTX5060Ti16 Windows original IQ3S configured262K, short TG39–42 PP4K~817 PP16K~1059, 12/12 sanity, six max512 truncated and warm175 prior requests, not owner Basalt 128/262K or xhigh. FRESH Strata #4942 gfx1201 interleaved IQ3S/XXS MMVQ, NVIDIA sm120 has no default IQ3S table entries. UPDATED OLD Basalt #149 SSD-streamed 100K snapshot TTFT about18→1s under artificial800MiB admission, still open and no owner proof. FRESH TensorFold #1868 GB10 MTP long prefill sticky slow and #1870 different FP4Local weighted-drafter head ~7.8% faster on 12×256 fixed replies, not source user speed. OFFICIAL QWEN HF org no verified Qwen4 open weights or launch date by cutoff, Oct28 Qwen Code 1M family-ID rule is a nonauthoritative heuristic. NO matching owner PC or two-M1Mac source xhigh completed benchmark or new original quant, no runs/installs/HIGH execution approval. Mac 128/262K, 3–5 correct persistent agents and AA-like quality targets HOLD.

### October 31 2026 18:53 EDT — explicit IQ3_S-or-stop PC deployment correction (decision, NOT new research)

At **2026-10-31T22:53:39Z** the user clarified: on the Linux RTX5070Ti16GB/CoreUltra7 265F/64GB Basalt PC **official GSQ-RCO IQ3_S (~86.9GB .basalt file) is the ONLY acceptable first-run and deployment model**. Q2_0, IQ3_XXS, NVFP4 are NOT acceptable smoke tests, fallbacks or substitutes. The earlier recommendations for Q2/XXS have been **superseded**, though historical comparative source findings are retained. Use one GPU, single slot, conservative32K and spec1; numerical MMQ/MMVQ low-bit mixed tensor parity, Q6_K output head parity (#175), direct-IO alignment (#179), and long-agent/short-return correctness still gate the selected IQ3_S path. If actual host/VRAM/SSD residency or code quality is insufficient, stop and diagnose the failure without quant downgrade. **No user hardware action and no new source scan**; previous strict research cutoff stays **2026-10-31T22:12:24Z**. [Revised Basalt-only runbook](./BASALT-FIRST-PC-PLAN.md). M1 research targets unchanged.

### October 31, 2026 18:12 EDT — Basalt Arrow Lake CPU NVFP4, PLE fidelity, oct3 KV, and agent tool-order checks

[Strict Halloween evening watch](./RESEARCH-WATCH-2026-10-31-1812.md), [discovery queue](./RESEARCH-DISCOVERY-SCRATCHPAD.md). Prior verified cutoff18:08:01Z→**new cutoff 2026-10-31T22:12:24Z**. **User still prioritizes Basalt on single Linux RTX5070Ti16/CoreUltra7 265F64GB first, with Macs separate.** No physical owner run. **FRESH OPEN [Basalt #182]** CPU AVX-VNNI-INT8 signed dot on physical ArrowLake CoreUltra9 285K+RTX5090 **NVFP4** QFN: width8 gate/up1.88×, down2.08× CPU kernel, whole TG conv152.2→160.7 (+5.6%), struct343.3→369.1 (+7.5%), prose169.1→181.3 (+7.2%) with 1024 identical tokens and bitwise CPU row test. Same CPU generation, but NOT current GSQ IQ3XXS/IQ3S CPU-row implementation nor user 265F performance, requires CPUID. **FRESH OPEN [Basalt #183]** BF16 PLE support/optional RAM Q8 quant, RTXPRO6000 Q8 vs BF16 conv313.1 vs293.3, structured488.4 vs513.7, prose252.7 vs263.9 and16K PP4511 vs4683; **independent older primitive-ai PLE tool-call** BF1679.2 vs INT4 78.2/NVFP4 78.7 on 200-case/three-run protocol, potential small-quality tradeoff; BF16 PLE RAM95.4GB exceeds owner's64GB host and SSD mmap incurs cold read costs. No source target promotion. **FRESH OPEN [Basalt #184]** only~3GB changed finetune weights as overlay adapter, but swaps flush ALL model live/prefix/parked conversations, no simultaneous model support. **FRESH MERGED [Basalt #180]** community 2×RTX5060Ti16 +2500MHz memory OC +128GB host, NVFP4 BF16PLE custom fork PP16K2249,64K3566.9,TG156.6, NOT single owner's card performance. Safety still **OPEN Basalt #121** Windows5070Ti lowbit mixed-format CPU-double wrong, **#175** RTX5080 IQ3S Q6_K high-spec head candidate overflow, **#176** speculative undelivered last tokens, **#179** direct-file alignment startup crash, no Linux actual owner validation. Retain first run Q2 smoke or IQ3XXS quality, GPU0 one slot32K/spec1 and quality + CPU MMQ/MMVQ parity.

**FRESH OPEN [Strata #4859]** physical AMD RX7900XTX **gfx1100** official source QFN IQ3S: oct3 3bit Lloyd-Max rotated KV plus FP16 1024 tail 448B/cell (~55% K8V4); 29,995-position top1 95.27 KL.01851 vs FP16, prompt32/96K PP2280/2304→3443/3513 (+51%), experimental with 170-commit lag and no fused decode/FP16 tail snapshot, not owner's RX6800 RDNA2 gfx1030 or Mac. **FRESH OPEN [TensorFold #1771/#1784]** native NVIDIA NVFP4 FlashNext on 2×DGX Spark GB10/200GbE; TP2 basic chat34.2, optimized split chat53.6tok/s, cold4189 prompt4.98→2.15sec, but 945/975 teacher-forced top token equal to single GPU, changed summation, NOT 2×M1Max source IQ3S; **#1786** draft CUDA graphs proposal created22:06, no completed performance receipt yet. **FRESH MERGED [TensorFold #1688]** strict JSON offered-tool schema under auto; **FRESH OPEN [oMLX #4999]** M5Max64 Qwen3.8-27B oQ8e-mtp Claude Code parallel tool results with correct tool_use_id rendered positionally by Qwen template, file attribution reversed in 31 trials. Add fail-closed call-ID result matching case to Basalt merged #168 correctness checks. Qwen4 officially downloadable weights UNVERIFIED through cutoff, Qwen Code 1M default regex not a model specification, mlx-serve #1023 Qwen4 title in fact loads CYBER-FROST-3.8 model. No new exact source ByteShape/ShapeLearn IQ3S quant verified, M1 native128/262K source and 3–5 durable xhigh agents UNMEASURED; RX6800 ONLY16GB HOST unchanged. HIGH gate intact, no CI/automations/tests/downloads.

### October 31 2026 14:08 EDT — explicit Basalt-FIRST RTX5070Ti Linux PC decision; source numerical goals unchanged

[Strict watch](./RESEARCH-WATCH-2026-10-31-1408.md), [BASALT-FIRST-PC-PLAN](./BASALT-FIRST-PC-PLAN.md), [ranked discovery](./RESEARCH-DISCOVERY-SCRATCHPAD.md). Prior cutoff12:43:58Z → new strict source boundary **2026-10-31T18:08:01Z**. User explicitly wants to try Basalt first on their Linux RTX5070Ti16GB/CoreUltra7 265F+64GB DDR5 PC, rather than continuing abstract dual-M1 inference projections as first practical action. **Documentation/priority only, no user-machine execution/CI/hardware changes authorized.**

**FRESH OPEN [Basalt #175]** RTX5080 source ISTA IQ3S Q6_K output head's fixed global candidate list of65,536 across multiple T cols overflows under spec7/8; 248K head test picks wrong argmax in up to7/8 flat cols, source layer outputs already identical, fixed proposed kernel has0 sanitizer race/divergent barriers, ordinary long40K speed neutral, pathologic flat rescore slower; no merged source-owner check. **FRESH OPEN [Basalt #179]** expert profile direct-file fill's `cudaHostAlloc` stage destination not4096-aligned and fails startup; proposed aligned-interior pin+fallback, tested RTX5090 Q2 file fill19,873 slots5.7sec, no baseline speed because old version aborts; no owner test. **FRESH OPEN [Basalt #176]** final speculative reply commits 2–5 tokens beyond delivered output; short-turn continuation checkpoint fallback main12/36 vs branch0/36 RTX5080 IQ3S; **FRESH OPEN #177** prefill CPU expert ownership depends on transient K/V loan, rounds differently by execution mode. **FRESH MERGED #125** elastic KV maps on floor grid; after deep131K→40K recovers644 extra VRAM expert slots vs previous main on RTX5080, +6.07% 131K decode-window experiment depends on additional unmerged stacked #117+8192 floor, NOT the merged default. **FRESH MERGED #168** parallel tool-result order by call id, **#169** position-zero prompt fix, **#173** Windows-only PLE file-cache reader fix (not Linux owner speed). **UPDATED OLD OPEN #166/#167** server tool namespace/quoted tag truncation with no new GPU evidence. **PRIOR OPEN #121** physical 5070Ti WINDOWS optimized IQ3S/IQ2S mixed-format wrong CPU-double dot, not shown on Linux; **PRIOR OPEN #161** Linux RTX5060 different Swift model Xid, no owner repro; **prior #139 closed Oct30** dual5070Ti expert-loan token0 corruption, no independent post-close long-soak fix proven. **FRESH OPEN #174** microkernel warm dense projection2.2–2.7× on other Blackwell, no owner whole-model speed proof.

**REDISCOVERED official Basalt single-file packs** HF Q2_0 **69.7GB**, IQ3_XXS **79.9GB**, IQ3_S **86.9GB**, NVFP4 **131GB**, pre-existing files: unlike original two-shard GGUF they include tokenizer/drafter/expert profile/projector. Linux+Blackwell sm120 CUDA13 native support. Choice in proposed user-run plan: one GPU (not README 0,1), start one slot modest context spec1, Q2_0 safe boot or IQ3XXS for meaningful quality after tensor parity, then IQ3S. Do NOT count 64RAM+16VRAM as80GB of spare memory after OS/PLE/KV/MTP. First full owner PC Basalt source long xhigh coding-agent and speed still UNMEASURED.

**Supplementary FRESH [Strata #4826]** Linux RTX5070 nonTi source IQ3XXS 0.1.54 vs0.1.55 wall17.49→21.46s but output1635→1392 and prompt5.29→10.71s while decode134.3→130tok/s, cannot attribute quoted22.7% exclusively to decoder at equal work; **FRESH vLLM #64907** H100 Qwen3.5 BI+prefix+MTP local unported overlay1984/1984 exact comparisons, different model, no direct 5070Ti proof. oMLX Mac releases and TensorFold optional MoE topk telemetry ancillary. Official ISTA original source GGUF model and new exact ByteShape/ShapeLearn / AREX2 source quant no independently verified fresh artifact. Mac source IQ3S two M1Max64 128/262K numeric and quality/agent targets HOLD, RX6800 gfx1030 nonXT16VRAM ONLY16GB HOST unchanged. No experiments, installs, downloads, background monitoring or HIGH authorization given.

### 2026-10-31 08:43 EDT — M1 FP16 throughput/quality tradeoff, CUDA out-of-core MoE, agent load observability

[Strict dated watch](./RESEARCH-WATCH-2026-10-31-0843.md) and [ranked leads](./RESEARCH-DISCOVERY-SCRATCHPAD.md), prior11:45:10Z → **new scan cutoff 2026-10-31T12:43:58Z**. **FRESH OPEN Strata #4807** real M1Max24GPU64GB Qwen3.8-Flash-Next **Q2_0** (not official IQ3S): opt-in fp16 T2 decode window61.2/61.4→39.8/47.3ms and 256-token TG21.8/25.4→29.2/32.2, additional patched33.7; 4995-position top1 only97.38% vs original fp32, KL.0091, two ON GPU timings differ ~19%, half sum overflow not guarded, true128/262K xhigh untested. Direct M1 headroom confidence +, **source quality/speed unchanged**. **FRESH OPEN llama.cpp #31469**, Linux CUDA RTX3060 12GB+16GB host under12GB RAM limit, 68GB Qwen FlashNext **IQ2_XS** source family, new VRAM expert slots/host victim cache/direct NVMe io_uring CUDA graph: cold decode1.47→16.29 and warm1.63→22.03 tok/s, 576/576 tokens equal; PP14.11/20.81 baseline→13.85/19.35 with paging, no PP gain; OPEN RFC conflicts with merged host-resident cache #29887, not owner 5070Ti/AMD/Metal ready. **FRESH OPEN Strata #4808** RTX3090 Windows WDDM 64GB host official IQ3S, sliced 1GiB pin20.7→34.73GB, fixed code TG76.1→89.4 (2 repeats), not Linux and not 16GB-host RX6800. **FRESH MERGED TensorFold #1655** 2026-10-31 12:04Z adds scheduler load ledger GET /v1/load, parked/active/queued/requeued/prefill/memory tokens, host tests and no controlled GPU performance A/B: compelling observable agent admission, not a new faster scheduler. **FRESH MERGED TensorFold #1433** two-Mac rank-sliced dense Qwen3.8-27B implementation step2 only; its own changelog "nothing serves through it yet," not QFN Relay and not M1 xhigh result. **FRESH OPEN mlx-serve #1036** M4Max64 different Qwen3.6 MLX4, one request emits zero prefill and zero output but finish_reason length; high ANE9GB prefill copy and model-switch collapse hot cache to0 reproducible, *0-token anomaly not reproduced*, fail-closed terminal guard recommended. **FRESH OPEN vLLM #64875** Gemma4 MTP KV-shared prefix caching hit17.1% no MTP→10.1% broken with MTP→15.6–16.5% proposed fixed, second16K hit8192→16384; 38 tests14/14 greedy equal, different model and backend. **FRESH Strata #4806** standard-v1 benchmark compare parser adds 3 passing tests, no new GPU benchmarks. **UPDATED OLD Strata #3913** Linux gfx1100 HMM page-lock stress evidence createdOct24, metadata updated, not fresh measurement. Official ISTA source head ed59f92, no confirmed new exact QFN source optimized quant or source xhigh result. ALL owner M1 128/262K TG/PP and 3–5 correct durable agents AA-like≥38 HOLD as aspirational. Owner RTX5070Ti Linux/64GB RAM and RX6800nonXT gfx1030/16GB VRAM and **ONLY16GB HOST RAM** remain untested in this window. No HIGH approvals, hardware/quant/CI actions or background automations.

### 2026-10-31 07:45 EDT — real M1 verify gain, distributed SSD merged, and silent-result safeguards

[Strict watch](./RESEARCH-WATCH-2026-10-31-0745.md), prior cutoff20:16:33Z, **NEW cutoff 2026-10-31T11:45:10Z**; [ranked next leads](./RESEARCH-DISCOVERY-SCRATCHPAD.md). **FRESH MERGED oMLX #4898** on physically matching M1Max32GPU64GB improves 6/8bit group64 speculative verify of DIFFERENT Qwen3.6-35B A3B: decode oQ4e117.8→145.4 (+23%), oQ5e108.5→128.2 (+18%), oQ6e101.7→126.3 (+24%), g128 control104.6→105.0; 125 passing M1 tests; think OFF,512 short tokens, no original QFN/128K/262K. Transfer is **mixed-quant kernel dispatch hypothesis**, not speed target. **FRESH MERGED oMLX #4985** from prior open: distributed Engram SSD plan and resident accounting supported on physical DeepSeek V4.1 oQ4e M5Max128+M1Max32, M1 rank15.3GiB RSS while SSD94.6GiB/table/rank, reported~50 TG with unspecified context, but QFN `qwen4_ple_ssd_offload` rank setting explicitly missing; no same-model Relay proof. **FRESH OPEN Strata #4787** identifies Windows HIP gfx1100 pinned expert arena low virtual GPU alias overlapping CPU stack, silent wrong-prompt HTTP200 results; 5/70 wrong unpatched vs0/70 patched on same main; not Linux/Metal, still OPEN. **FRESH oMLX #4988** current Qwen3.8 FlashNext oQ4e M3Ultra new 8bit/g64 GDN output layout silently disables old5bit/g128 fused decode; newer rev64K TG50.6 vs prior rev61.2 with29% more weights, manual alternative57.2, **MERGED gate fix e05b7b6** but no physical post-fix source M1 result; require quant tensor+group eligibility per layer. **FRESH vLLM #64855** MI355X ROCm ragged native sparse indexer packs queries but not weights and assigns max-step rather than per-request causal bound; 4/6 real tokens in [2,1,2,1] have wrong top-k vs flattened golden, no error, CUDA similar source only not run. **FRESH MERGED mlx-serve hardening c86e4b2** Oct30 23:09 rejects unenforceable strict JSON schema with HTTP400 rather than unconstrained200 and ages idle prefix-cache entries before evicting active long-agent entries; old #1030/#1033 physical data, new fix not independently full target tested. **FRESH Strata #4761/#4762** parser regressions on literal tags/quoted examples investigated and tested, CLOSED **UNMERGED**, so NOT a shipped Strata parser correction. **FRESH MERGED TensorFold #1702** bit-equal FlashNext MTP10240 norm on sm120/121 and gfx1201: RTX PRO6000 microkernel4.67→1.75us and gfx1201 22.21→4.36us, *not* full-model or 5070Ti hardware; **#1733** GB10 FP4 opt-in solo prompt chunk speeds31.7K TTFT16.05→14.78sec but hurts arriving agent0.36→1.94sec and costs+5.86GiB scratch. **FRESH OPEN Strata #4780** Windows RX6900XT gfx1030 original IQ3_S pack configured262K, only one actual9.7K PP869,400 output TG68.5, no target occupied262K or owner's RX6800 16GB HOST. TensorFold 1.2.0 code released; no native M1 source measured.

**Source fidelity and targets HOLD.** Official ISTA QFN GGUF still head ed59f92, transformer IQ3_S54.8GB+separately SSD-mappable ngram28.8GB, no verified new exact source optimized quant/sensitivity map. The two distinct M1Max64 original QFN physically unique128K coldPP>=425 TG>=40 and262K coldPP>=400 TG>=35, 3–5 independent persistent xhigh coding/tool agents AA-like>=38, oQ5e/BF16 oracle and oQ4e fast comparator and mixed transformer3.0/3.2/3.4/3.6bpw with PLE+MTP separate remain UNMEASURED. RTX5070Ti Linux original model and RX6800nonXT only16GB host also unverified. HIGH approval gate and no machine experiments unchanged.

### 2026-10-30 16:16 EDT — distributed M1 SSD offload and startup/tool correctness

[Strict watch](./RESEARCH-WATCH-2026-10-30-1616.md), hard cutoff **2026-10-30T20:16:33Z**, prior17:53:18Z. FRESH oMLX #4984 and OPEN #4985: DeepSeek V4.1 oQ4e distributed M5Max128/M1Max32 rank ignored SSD Engram settings; attempted98.3GB Metal buffer above20.1GB limit. Reported corrected run mapped94.6GiB table per rank to SSD, M1 worker RSS15.3GiB, decode~50 tok/s, TTFT .04sec, but request occupancy and xhigh completion unreported; source FlashNext PLE cluster settings explicitly NOT implemented. FRESH Strata #4736 RX7900XTX IQ3_XXS good runs 12/12 sanity PP4K717/16K850, decode69–73, but one of seven checked fresh startups returned fluent wrong-context text and 0/12 without engine error; preserve failed arms and require startup semantic canary. Same report NTFS compressed GGUF I/O0.59GB/s vs uncompressed7.1–7.6, separate fresh Strata #4733 Windows process inherited low I/O priority PLE8K vs122K rows/s with normal priority. FRESH Strata #4737 GB10 original IQ3_S side mixer paired median +6.681% at512 fixed generated tokens, 7/8 wins, identical output hash, sm121 OPEN not owner sm120 or M1. FRESH Strata #4738 deterministic lost wake-up tests repaired Python condition wait, no model-level latency evidence. FRESH TensorFold #1688 auto strict-tool grammar and vLLM #64807 Hermes unfinished literal tool-call prose streaming flush proposals, OPEN, require exact tool/file/prose contracts. UPDATED OLD mlx-serve #1030 invalid strict JSON schema silently HTTP200 free text and #1033 idle prefix-cache hoarding after long uptime, previously published. No fresh exact original source improved quant. **All M1 real128/262K PP/TG, 3–5 tool agents, RTX5070Ti Linux and RX6800 with ONLY16GB HOST remain unverified and numeric targets HOLD**. HIGH gate intact.

### 2026-10-30 13:53 EDT — Metal checkpoint regression, packaged gfx1030 release, and concurrency isolation

[Strict watch](./RESEARCH-WATCH-2026-10-30-1353.md); previous cutoff 2026-10-30T13:48:41Z, **new hard cutoff 2026-10-30T17:53:18Z**. Numeric target and owner hardware unchanged. **FRESH Strata #4730** on M4Max128 QFN IQ3S Metal 0.1.54 refuses ~24K checkpoint, re-prefills in50.65s, while older0.1.44.1 parks and current66K succeeds; actual Metal QSA indexer tail2048/layer, shared CUDA-only serializer validator1536/layer (12-layer mismatch6144B), absent48B CUDA block_pos. A validator-only workaround is unsafe; require versioned backend stride and state-quality tests for original M1 parked agents. **FRESH Strata #4723** released rx6000 HIP binary genuine gfx1030 RX6900XT16 PCIe4 VM with78.5GiB HOST, model original ISTA GSQ-RCO IQ3S two GGUF shards, context CONFIGURED262144 but measured4K PP908.5 TG39.7 /16K PP1128.9 TG40.2, sanity12/12 including4 tool, 6/9 performance capped512, no full xhigh completion; RX6800 owner nonXT shares gfx1030 but ONLY16GB HOST, feasibility unproven. **FRESH vLLM #64758** on 2×8H200 KimiK3 BF16 under95–99% KV pressure: 56/516 token0/nonfinite corrupted vs0 clean, AIME .883→.700, GPQA .919→.838, isolated FlashKDA tail cross-sequence leak; initial FlashMLA race suspected not proven. Different model/backend, strong design gate cross-request finite state and semantic correctness under load. **FRESH MERGED TensorFold #1686** M3Ultra DENSE Qwen3.8-27B MLX4 Metal unrolled bit-identical tiles, DFlash2 one stream80.3→91, sixteen aggregate145.7→209.4, PP2K317.6→372.2; neither native M1 source QFN nor target. **FRESH oMLX #4981** M5Ultra256 different DeepSeekV4.1 SSD long agent 9 temporary wired-memory dips in333 requests, worst189.1→42.5GB although process footprint stable, prior watchdog panic not conclusively caused by dip; monitor wired/active/compressor not just footprint. **FRESH oMLX #4982** M3Ultra QFN oQ5e Anthropic trailing assistant partial ignored vs OpenAI route, breaks safe continuation/prefix cache. **FRESH Strata #4715** QFN Q2 CUDA layer-major HC_REQ8 wrong stream causes needle miss up to100K, small patch improves needle acceptance; +45–61% prefill is toggling layer-major mode, not correction speed. **UPDATED OLD antirez/ds4 #1238** M5 QFN Q2 bit-exact latency optimization TG48→54–56 short context, 23 existing suite failures on both, older Oct20 PR revised Oct30. Older vLLM #58147 Qwen27 quote-tool-call parser remains independent validation cue. All are different hardware or incomplete target source. No fresh optimized original ISTA quant/ByteShape/ShapeLearn/AREX2 same-source, no verified owner original M1 real128/262K full coding agents. Human HIGH experimentation gate unchanged; no machine operations occurred.

### 2026-10-30 09:48 EDT — FRESH QFN PLE disk-offload merge and tool-call parsing failure corpus; numeric targets HOLD

[Strict dated watch](./RESEARCH-WATCH-2026-10-30-0948.md) **2026-10-30T11:28:36Z→2026-10-30T13:48:41Z**, [ranked leads](./RESEARCH-DISCOVERY-SCRATCHPAD.md). **FRESH MERGED CODE [vLLM #59958]** CUDA Qwen4Exp / Qwen3.8-FlashNext checkpoint `disk_offload` for PLE ngram via file-backed **safetensors** row preadv, main commit b44a48cef1c08c at13:28:29Z. Author's older same-machine GB10 NVFP4 A/B: loaded99.09→72.09GiB (−27), available host4.6→32.0GiB, c1 decode33.63→32.45 tok/s (−3.5%), 8K TTFT2540→2820ms (+11%), c4 slight +1%, c8 −2.2%; GSM8K247/256→246/256, not full high-quality source. Cold 8K PLE ~1.04GB from NVMe, NFS cold TTFT6547ms, page-cache memory is reclaimable. **NOT drop-in original ISTA GSQ IQ3S GGUF** (different file format and transformer54.8GB + already disk-mappable ngram28.8GB), no owner M1 Metal or source5070Ti physical test. Fresh MERGE is real; prior PR measurement date not independently re-established.

**CRITICAL FRESH agent-output integrity [Strata #4701–4704]** opened12:20–12:21Z: v0.2.8 parser interprets fenced/indented tool-call EXAMPLES as actual calls, strips answer-owned `</think>` and silently truncates `write_file` arguments containing literal close-tag lines; independent no-GPU mini parser repros, unpatched behavior currently observed, not evidence these bugs affect other servers. **FRESH #4700** Claude Code Anthropic deferred ToolSearch MCP calls arrive as final text/end_turn, eight reported agent disruptions, proposed fix tested on stub+Python suite not real model E2E; **FRESH OPEN #4710** created13:48:28Z 13sec before cutoff proposes opt-in `undeclared_tool_calls="call"` for generic pi codemode, local 2×3090 abliterated IQ3S pi 3/3 text→tool & retry, NOT universal unrestricted undeclared tool execution. Add roundtrip parser fixtures, explicit tool allowlist, quoted examples non-execution and exact file bytes to agent evaluation acceptance.

**FRESH [Basalt #161]** Linux RTX5060 sm120 Swift1.5 IQ3XXS ~8798-token prefill launches attn_chain wait timeout/illegal instruction Xid13/109, nvidia-smi may not recover until power cycle; no verified root cause, same prompt Strata succeeds. *Different card and model from owner RTX5070Ti original IQ3S*, not proof owner affected. Prior Basalt #121 Win5070Ti optimized byte alias and #139 dual5070Ti late expert-loan corruption still separate. **FRESH merged Basalt session state commits 0bc149, c9070a, 7449c2, f63e3e, bad668 at11:45–12:06Z** preserve system prompt/three turn states, save/restore per-draft-sequence MTP KV, spill idle session VRAM to RAM after 15seconds of competing work. Real code, but no owner multiagent fully quality-validated restore. **FRESH Strata #4707** RTX4080Super16 Win/64GB QFN **IQ3XXS** configured 256K (needle6/6 at256K), PP4K2320.6/16K3526.4, agent TG114.2/chat93.4 n3; NO explicit sustained occupied256K decode/prefill measurement and not source IQ3S/5070Ti Linux.

**UPDATED OLD [TensorFold #1633]** from Oct30 00:49 prior cutoff, edited13:29Z, different DeepSeekV4.1 native CUDA/4×GB10 chat-template many-message rendering ~66GiB anon mmap before inference and 25GB swap under ~2K message/~765K token; no specific new run dated; caution per-message template, real chat benchmark and host RAM spikes independent of KV. **FRESH OPEN [oMLX #4979]** created13:47:51Z, quant UI group_size64 yet streaming imatrix/sensitivity/planner use default group size; no quantitative validation or proof default differs from64, custom group-size pass-through must be tested. Separate prior oMLX #4971 long bank and LeapQuant #64725 state candidate remain unchanged. New vLLM major source-family PLE merge, Strata parser integrity failures and Basalt per-MTP state commits **materially affect priority**, but **DO NOT prove source M1/original 5070Ti targets reached**. Numeric goals unchanged, HIGH authorization unchanged; no model tests/hardware/CI changes initiated.

### 2026-10-30 07:28 EDT — completed 07:22 research reconciliation and six-minute delta, numeric targets HOLD

[Deep evidence watch October30 07:22](./RESEARCH-WATCH-2026-10-30-0722.md) covers strict Oct29 21:15:12Z → Oct30 11:22:56Z; [six-minute addendum](./RESEARCH-WATCH-2026-10-30-0728.md) advances hard cutoff to **2026-10-30T11:28:36Z**; [ranked discovery leads](./RESEARCH-DISCOVERY-SCRATCHPAD.md). Previous turn had committed dated+byte-identical LATEST at 11:22:56Z but not reconciled canonical files. Both watches now reflected here without falsely calling prior findings newly published in six-minute delta.

**FRESH OCT30 BEFORE11:22:56Z:** **MERGED [oMLX #4971]** on M3Ultra QFN oQ4e eight agent-like sessions160K, ten-minute MTP off peak185.3→153.0GiB, output23.3→26.2K; MTP on peak177.0→158.2GiB, output22→22.8K, row compactions 12→0(off), 5→0(on), and >30GiB transient spikes reduced, by retaining spare bank rows and staggered layer growth. Owner two M1Max64 original GSQ IQ3S fit and task quality **NOT MEASURED**. **OPEN [oMLX #4970]** on M5Ultra96 reports GDN sidecar~49MiB even for tiny tails, 1209 sidecars58GB; proposal first-sighting/length admission+durable reuse reduces 20 unique short requests' files to zero (prior~0.96GB), 338 cache tests; no source long-agent crash semantics proven. **OPEN [oMLX #4977]** on M3Ultra different Qwen3.6-27B oQ4e noMTP c8 total decode125.7→180.8/c16 137.7→215.4 tok/s with affine multi-row read-once, single request neutral and no M1 transfer.

**FRESH Oct30 11:20:50Z [vLLM #64725]** LeapQuant **UNMERGED RFC** with MI355X source-family QFN GDN recurrent checkpoint 16-token replay and INT8+FP16 compensators, per-request state57.9→25.7MB (−56%), all-layer GDN step12.02→5.20ms at c512, but **entire decode 1.08–1.13× only** at128–512 concurrency; AIME95.6 vs95.6, GPQA91.6→90.4, GSM8K similar, no MTP, source weights/quant and hardware not owner, and first-order benefit *memory* not c1 speed. Compare per-window BF16 (already similarly fast), NaN/flush races; distinct from QSA KV and transformer BPW.

**FRESH [TensorFold #1661]** real physically occupied 131K/261K QFN **different MLX4-MTP** on AMD StrixHalo gfx1151 **192GB unified** ROCm7.15 under `numerics=inexact` PP1691/TGserial35.87/MTP71.16 at131068, PP1489/serial34.20/MTP71.28 at261061, 17.7K code prompt with4 timed medians, no M1/original source xhigh correctness. **UPDATED OLD TensorFold #1432–1437** two M4Pro Macs dense Qwen3.8-27B 4bit group64 previously five of five greedy oracle cases exact; rebased Oct30 but original two-Mac run pre-rebase, second Mac unavailable, one greedy stream only: no draft, sampling, grammar, parallel>1, prompt caching or learned state, no owner M1/FlashNext Relay proof. **UPDATED OLD [TensorFold #1590]** M1Pro LFM2.5 q4 Metal MMA tile 62–78× *kernel defect repair* 0.04→2.38–2.71 TFLOPS, DIFFERENT model/shader, not original QFN 527PP proof.

**FRESH [Basalt #149] OPEN** original IQ3S on 5080/285K 100–122K disk-tier streaming when RAM admission otherwise fails; low free-RAM 100K park previously refused/TTFT17.8–18.0s, new stream writes ~590ms with about11MiB writer budget and TTFT~0.76–1.02s, identical saved tokens; RAM-rich baseline already ~1s, not general 17× boost. **FRESH OPEN Basalt #155** RTX5080 sub160SM GDN verifier T1–8 row consistency 5100/5100 vs old2/5100 cross width, but *full* spec4/spec8 greedy still differs from prompt-boundary mechanism; **#157** stable cuBLASLt FP16 prompt shape c32K−0.53% PP, c131K−0.24% with small KLD shift, NOT merged. **#121 physical 5070Ti Windows CUDA optimized low-bit parity corruption** and **#139 2×5070Ti expert-loan token0 corruption** still OPEN, no owner's Linux source proof nor validated fix. **#153** RTX5070 12GB routed-expert cache-biased selection potential throughput but changes chosen experts, older Strata reports repetition, no xhigh pass. **FRESH [Strata #4696]** physical RX6700XT gfx1031 Windows official HIP RDNA2 pack **different IQ3XXS/64GB host**, 16K F16 prompt~331→~633PP, decode~37–40; owner RX6800 nonXT gfx1030 **only16GB host** cannot be extrapolated. **FRESH [oMLX #4960]** different OptiQ Qwen3.5 sidecar MTP norm convention yields0–5% acceptance, after three +1 norm fixes up to85% acceptance; no QFN inference conclusion.

**Six-minute delta 11:22:56→11:28:36Z**: 10-repo PR/issue/main commit scan found **NO independently dated newly created source-relevant performance benchmark or merged commit**. **UPDATED OLD [TensorFold #1510]** different GLM CUDA TP3 3×GB10, Oct27 original, metadata updated11:27:44; 1M allocated KV pages leaves497MiB prompt cache so long followups re-prefill, 262K configured cache16GiB resumes. Exact new measurement time not independently proven: not FRESH, design countercheck for context overreservation and using chat vs raw completion cache-marks. Newly opened **Basalt #161 at 11:29:08Z**, AFTER user cutoff: excluded until next cycle.

**NO NUMERIC TARGET/QUALITY PROMOTION:** two separate M1Max64 original GSQ IQ3S true128K sustained TG>=40/coldPP>=425; actual262K TG>=35/coldPP>=400, 3–5 independently durable xhigh agents AA-like>=38, source quality oracle oQ5e/BF16, oQ4e speed; mixed transformer bpw3.0/3.2/3.4/3.6 and PLE/MTP separate. RTX5070Ti16 Linux 64GB host and RX6800 nonXT16GB VRAM **ONLY16GB host** source actual numbers absent; no verified new source-optimized ByteShape/ShapeLearn or AREX2 QFN artifact. First-order engineering changes are bank transient peak, GDN checkpoint write amplification, latest durable state, post-restore correctness, low-RAM admission and source numerical reproducibility—not claims of more original QFN M1 tokens/s. No hardware experiments or autonomous scheduling approved; HIGH gate intact.

### 2026-10-30 07:22 EDT — merged long-agent KV bank memory, proposed QFN recurrent INT8, physical 261K HIP; targets HOLD

[Strict two-lane watch](./RESEARCH-WATCH-2026-10-30-0722.md), cutoff **2026-10-30T11:22:56Z**, [ranked scratchpad](./RESEARCH-DISCOVERY-SCRATCHPAD.md). **FRESH MERGED [oMLX #4971]** source-family **QFN oQ4e M3 Ultra (NOT source GSQ IQ3S and NOT M1)** 8 160K+ agent-like sessions, ten-minute A/B: MTP off peak process185.3→153GiB, output23.3K→26.2K (+12%), MTP on peak177→158.2GiB, output22.0K→22.8K (+4%), eliminating synchronized all-layer bank growth/row compaction. **FRESH OPEN oMLX #4970** GDN full recurrent sidecar ~49MiB even for short tail, M5Ultra 1209 files58GB/day; proposed <=256-token partial defer, second-seen otherwise, full first, 338 tests, 20 unique467 prompt produced 0 new files vs ~0.96GB before; cold-vs-repeat sidecar quality and durability remain open. **FRESH OPEN vLLM LeapQuant RFC #64725** MI355 TP2 QFN other BF16 checkpoint recurrent GDN 16token replay, state57.9→25.7MB/request (−56%), decode-step at c128–512 +8–13%, QFN AIME95.6 both and GPQA91.6 FP32 vs90.4 INT8; separate from QSA main/indexer KV, code NOT MERGED, no MTP/Metal, robust BF16-per-window comparator critical; no full source xhigh quality. **FRESH TensorFold #1661** actual 261061 occupied context QFN MLX4-MTP **gfx1151/192GB unified/ROCm7.15** `numerics=inexact`, PP1489/serial34.20/MTP71.28TG; 131068 PP1691/serial35.87/MTP71.16, no original IQ3S M1 or owner 6800 corroboration. **UPDATED OLD TensorFold two-Mac 27B 4-bit 6-step series #1437** rebased Oct30, actual M4 two-Mac 5/5 oracle receipt PRE-REBASE and one Mac no longer available; one greedy stream/no drafts/no grammar/no prompt cache/no vision, actual two M1 QFN Relay unproven. **UPDATED OLD M1 Pro LFM2 family #1590** Metal pathological element-wise matrix stores fixed tile0.04→~2.4–2.7TFLOPS and 2048 prompt chunk243.3s→3.88s; does NOT represent QFN source M1. **FRESH OPEN Basalt #149** source IQ3S RTX5080 low-memory 100K snapshot originally refused (TTFT17.8s cold re-read), streaming snapshot/restore TTFT0.76–1.02s, exact file hash/greedy, not comparative gain for RAM-rich already-working restore; #155 T1–8 GDN width-bit fix but full spec4/spec8 text STILL differs due prompt folding, #157 deterministic FP16 BF16 prompt algorithm ~0.24–0.53% cold PP cost, open; earlier owner 5070Ti Windows CUDA wrong per-tensor byte unpack #121 remains open and Linux untested. **FRESH Strata #4696** 6700XT gfx1031 Windows official HIP QFN DIFFERENT IQ3XXS with64GB host PP16K331.5→633.4 using F16 prompt, not source IQ3S RX6800 nonXT16HOST. **FRESH oMLX #4960** OptiQ Qwen3.5 9B wrong MTP-head gamma +1 yields code20.2→40.6TG on M6 with85% drafts, not source QFN speed; test importer conventions. **FRESH Open Basalt #153** RTX5070 x2 route bias speed but changes expert selection and original Strata removed default due long-agent loops, do NOT promote. **All numeric M1 source targets HOLD**, only confidence in avoiding transient memory spikes/sidecar write amplification increases; quality/semantic-state, model/quant/hardware portability and pre-existing 5070Ti parity remain unverified. No experiments/CI/tuning or approvals performed.

### 2026-10-29 17:15 EDT — exact RTX5070Ti CUDA IQ parity regression, fresh gfx1030 source IQ3S, durable agent state; numeric targets HOLD

[Full two-lane watch](./RESEARCH-WATCH-2026-10-29-1715.md), strict cutoff **2026-10-29T21:15:12Z**, [ranked scratchpad](./RESEARCH-DISCOVERY-SCRATCHPAD.md). **FRESH CRITICAL [Basalt #121]** direct **RTX5070Ti16GB but Windows11/MSVC/CUDA13.2 and DIFFERENT QFN mixed IQ3XXS pack containing IQ3S+IQ2S submatrices**: optimized packed-byte CUDA IQ3S/IQ2S paths yielded wrong dot product (double5726.67148 vs bad3412.46631, corrected explicit shifts5726.67090), iq_multi 78FAIL→0, nonsensical loops ended after reported local fix. No Linux source original IQ3S owner repro or upstream merge; owner Linux correctness uncertainty INCREASES. **FRESH [Basalt #130]** RTX5080 84SM source IQ3S GDN k_mid width T<=4 vs T>=5 reduces different, 5100-row top1 96.10→95.98 and KL .02145→.02236, spec4/spec8 divergent first token, timing controls nonrepeatable; applies potentially to RTX5070Ti70SM but not directly tested there. Reporter proposed local width8 fix neutral speed, open. **FRESH #136** prefill IQ compare tests inadvertently v2-vs-v2 false parity, **#133** dense_tc_parity exits early on cards<160SM, **#132** cuBLAS default GEMM FP16 prompt width rounding differences, previous #119 dump empty; FIRST accept hardware-specific independent numeric and test-scope integrity gates before speed wins. **FRESH #139** 2×RTX5070Ti16 NVFP4 with128GB host, ~1500 agent requests then loan of190 routed experts corrupts all replies to token0 '!' at nearly100% MTP acceptance/99.8% expert-cache hit until restart; related main [159ac3c] updates loan moves but NO verified issue resolution. **FRESH Strata #4602** seven source-original QFN GSQ IQ3S complete 21/21/12sanity runs at gfx1030 single/dual RX6900XT with128GB host: single default PP4K476/16K505, TGshort45.8/TG16K41.4; single release+switches PP859/1100, TGshort46.2/TG16K45.1; single patched PP1023/1232/TGshort49/TG16K49.1; dual patched PP1021/1585, TGshort76.1/TG16K73.2. Different model context only4/16K, settings confounded, 6900 stronger and OWNER RX6800 nonXT gfx1030 has **ONLY16GB host**. **UPDATED OLD Strata #3073**, same dual6900 source IQ3S simt2 HIP scorer 119K PP62637→58554ms (−6.53%) author current body, created Oct18, measurement date not independently pinned to strict window. **FRESH MERGED Basalt main disk conversational checkpoint commits [93f1d264,989b85be,de61dd5]**, opt-in hashed/model-format-bound disk tier shared 4096-cell KV, running state, incremental growth and crash reload; no owner end-to-end validation, new actual persistence architecture precedent. **FRESH MERGED oMLX #4954** M3Ultra source-family QFN oQ4e 8 agent turns starting160K through204K, MTP ON peak191.9→182.2GiB, turns55→64 per10min, median turn94→72s, spikes>20GB34→14; neither M1 nor original GSQ. **FRESH llama.cpp #31350** recurrent draft checkpoint fix on n_draft>n_rs_seq cross-software corroboration of hybrid rollback bug class, not direct M1. **FRESH [Basalt #129]** RTX5080 IQ3S opt-in FP8 prefill at131K +15.28% PP, but Q8-proxy KL .02191→.02667 and top1 96.33→95.92% (all projections KL .03165), NOT acceptable free source quality; no owner test. **FRESH TensorFold #1617** gfx1151 QFN oQ4e dense mixer5 code51.34 vs8bit42.02 TG, but only56.1% 256×3 greedy original agreement and no BF16 KL; no exact M1 source-quality result. Exact ISTA original no new source optimized ShapeLearn/ByteShape artifact, no owner full128/262K task benchmark, no native Relay/KVarN validation. **All numeric goals and oQ5e/BF16 oracle HOLD**, hardware correctness and full-state agent scheduling gates significantly strengthened. No approved experiments, CI/hardware changes or automatic tuner.

### 2026-10-29 04:36 EDT — M1 adaptive speculation and source IQ3S host-KV deepen multiagent safety gates (NO NUMERIC PROMOTION)

[Two-lane watch](./RESEARCH-WATCH-2026-10-29-0436.md), hard cutoff **2026-10-29T08:36:12Z**, [ranked leads](./RESEARCH-DISCOVERY-SCRATCHPAD.md). **FRESH physical M1Max32GPU/64GB** oMLX #4935 is **Qwen3.6-35B-A3B oQ4e NOT source IQ3S**, but demonstrates severe fixed DFlash2 verification aggregate concurrency collapse on main at c4 **57–59 vs 122–123 tok/s no-spec**, fixed MTP c4 **73–74** versus adaptive DFlash **117–123**; adaptive is not the fastest at c1, and 3–5 durable agents ≠ concurrent slots. **FRESH MERGED oMLX #4936** on different M3Ultra QFN oQ4e7×81K returning agent KV-bank pool spike **18.8→5.1GiB** and measured footprint max138.6→124.3GiB (baseline121.4), no original M1 proof. **FRESH OPEN Basalt #117** stacked on #114, original IQ3S RTX5080/285K physically true131K deep QSA host pinned INT8 KV uses1.74GiB pinned to keep expert-cache slots ~4053→4800; +4.70% per-window decode rate CI[3.79,5.62] on separate development A/B but cold prefill −3.8%, only single stream and off with --parallel, RAM guard and differing CPU expert placement, no owner5070Ti or proof #114 resolves main−2.67% regression. **FRESH MERGED oMLX #4930** repairs oQ calibration wrong forward/mask/sensitivity, reworks per-tensor budgets with separate MTP; dense27B oQ3e ChatKL .0659→.0478 while text BPW3.74→3.90, **QFN oQ3e changed only out_proj width**, no exact source quality certification. **FRESH MERGED vLLM #61529** original QFN ROCm MI355 FP8 KV/indexer+33.2% capacity at16K with no c1 decode gain and ~−6% c16 throughput; **OPEN #64123+#64405** MI355 MXFP4 QSA +51% capacity vs FP8 with QSA kernel gains at rows>=16 but c1 130.3 vs129.9 and c256 64K +47% primarily avoids KV queue, quality gate pending, not owner gfx1030/Metal; scheduler Mamba-align is independent. **UPDATED OLD oMLX #4865** M5Max uncensored QFN DFlash HC mean/GDN rollback fix, promising code70 vs plain47.5TG at424-token prompt; not original GSQ IQ3S, c4 swapping contaminates data. **FRESH Basalt #119** reports --dump-logits creates empty file after obsolete decode path removed; require logit header/row byte validation before KLD claims. **FRESH TensorFold #1572** M5Ultra/GLM idle process 246.02 vs restart201.52GiB, only5.36GiB explained cache; long agents re-prefill, not M1 QFN. **NO new original-source M1 physical128/262K, native K4V3, complete Relay state, ShapeLearn exact source calibration, Q8 PLE coding score, 3–5 approved agent successes, or source-owner RX6800/5070Ti measurement.** Numeric targets and source quality comparator HOLD; **confidence in fixed global MTP as multiagent default decreases**, confidence that per-turn adaptive/queue+park and true peak-memory accounting are first-order design requirements increases (hardware/model transfer limits explicit). No hardware trial, upgrade, tuning, CI or permission change.

### 2026-10-28 13:16 EDT — FIRST seeded-discovery watch: real M1Max64 Q2_0 repeat, PLE kills parked agents, newer checkpoint writer

[First two-lane strict watch](./RESEARCH-WATCH-2026-10-28-1316.md), hard cutoff **2026-10-28T17:16:35Z**; [ranked scratchpad](./RESEARCH-DISCOVERY-SCRATCHPAD.md). **NEW genuinely physical same-chip-generation M1Max32GPU/64GiB** source QFN **Q2_0 (NOT original IQ3S)** fresh-engine repeat on Strata Metal0.1.52, actual4,093/16,387 input, PP **373.0/369.0**, TG **37.84/36.01 tok/s** (n3), 12/12 sanity, capped512 including thinking, one stream, no real128/262K or long agent-completion certification. **NEW oMLX open #4926**, M3Ultra Qwen27 8bit MTP depth4 inert-thinking-budget optimization budget decode **46.3→51.5 tok/s (+11%)** vs no-budget51.4, but source original QFN/M1 untested and greedy near-tie baseline non-reproducibility preexists. **NEW original source QFN IQ3S Strata #4518** on separate RTX4090+3090/128GB Windows: PLE locking **26.8GiB** switches auto **8GiB parked conversation cache off**; restoring it avoids agent cold re-prefill, despite single-shot 2–3% TTFT gain from pinned PLE. **NEW related IQ3S UC RTX3080Ti12GB Strata #4516** reserve0→1024MiB gave same-prompt 17155-token PP **843→1289 tok/s**, WDDM paging only hypothesis, reinforces real mid-session VRAM census (owner5070Ti Linux not measured). **NEW TensorFold row write issues #1538/#1539 and open fix #1548** on DIFFERENT GLM5.3 CUDA TP2 GB10: latest 18,432-token state saved instead of skipped, disk read466ms, TTFT **2.6→0.96s**, same token SHA, no decode gain certified, use as M1 Relay storage backpressure/invalid-state tests; source QFN CUDA full state format from older commit 4dddda8 remains a separate precedent. **NEW AMD gfx1030 single RX6900XT #4475** opt-in HC_PERSIST source IQ2XS +5.4% chat/+3.2% agent TG, owner RX6800 nonXT+ONLY16GB host RAM unmeasured. **REDISCOVERED older TensorFold two-M4-Pro Qwen27 pair** greedy token-oracle5/5 ×2 and identical logits but NO prompt cache, **warm cached=0 FAIL**, not native M1 source durable Relay. No verified source QFN ByteShape ShapeLearn optimized new release, no AREX DASLab quant added. Numeric targets and human approval HOLD; 2-agent PLE/parking and filesystem correctness concerns make naïve full-parallel-agent fit less confident, but direct owner IQ3S performance still unknown. Provenance and negative countercheck in watch.


### 2026-10-28 10:12 EDT — short-window original IQ3S Basalt RAM homes / pressure rescue, Strata VRAM reserve safety

[Strict watch](./RESEARCH-WATCH-2026-10-28-1012.md), NEW CUTOFF **2026-10-28T14:12:42Z**. **NEW OPEN Basalt #114** on *different* RTX5080+Ultra9 285K62GB exact original QFN GSQ IQ3S introduces elastic-KV-tail RAM homes instead of upfront copies: MemAvailable ready **7376→9218MiB**, after true131K **6070→7319MiB**; 131K fixed decode **+0.16% CI[-0.26,+0.58]** neutral, deep PP ~0.6–0.7% slower for admission copying. Based on dev branch *without* main8d94e805, so **DOES NOT prove fix of prior #108 deep ~−2.67% regression**. **NEW OPEN Basalt #113** during noncritical short RAM dip, shed parked state and wait/cancel instead of prematurely aborting running agent; source IQ3S test61K prompt 2500-token target main stops after339 vs PR completes2500 (26.5s), no owner hardware validation. **NEW OPEN Basalt #111/#112** CPU AVX512 IQ3S and CUDA Q2_0 expert kernels improve 3–13% micro time but no statistically reliable complete decode gain. **NEW Strata #4474** RTX5080 16GB original IQ3S engine0.1.53 autosizer may overshoot 700MiB reserve, 2712→3514 expert slots and 0–264MiB free while serving; no established root cause, require actual repeated cold-start VRAM census including MTP/indexer+PLE. **NEW Strata #4470** different mixed 5080+4060Ti IQ1_M Coder stock49K PP228 vs tuned fork2354 is deeply confounded and NOT single5070Ti performance; **#4473** bench can label dual identical RTX3090 as one GPU, require physical topology attestation. **NEW TensorFold Qwen3.5 (NOT QFN) native Metal opt-in RAM retained prompt state** and Qwen27 CUDA whole-window nonpaged specialization are design references only. No new owner source M1 128/262K fused K4V3, Q8 PLE code validation, ShapeLearn QFN, or certified 3–5 xhigh agents. Numeric and quality targets HOLD, native source M1 performance confidence unchanged; owner5070Ti source Basalt100–115 short prediction unmeasured. No hardware experiments, HIGH gate unchanged.


### 2026-10-28 09:28 EDT — native QFN CUDA state complete, M3 Metal sampler +5%, oMLX multi-stream memory reduction; agent safety gates sharpened

[Strict watch](./RESEARCH-WATCH-2026-10-28-0928.md), hard cutoff **2026-10-28T13:28:02Z**. **NEW MERGED TensorFold CUDA QFN disk image** explicitly serializes 36-GDN recurrent/conv, QSA K/V/indexer pooled rows, PLE conv+ngram history and optional MTP head, validates checkpoint/device/driver/position; single rank only, NOT M1 native Metal. **NEW physical M3Ultra Metal** sampled topK≤64 two-pass QFN head **698→29µs kernel, code served 182.1→191.3tok/s (+5.1%)** with 216K shaped equal draws and token-identical served replies; not owner source pack/M1. **NEW oMLX merged #4916** on M3Ultra QFN oQ4e actual81K×8 MTP peak **248.0→161.1GiB**, aggregate TG**180.7→241.1** and matched greedy outputs, not source M1 fit. **NEW Strata V100 agent issues:** #4451 reports 2 episodes other client's reasoning SSE frame sent to different stream (critical zero-cross-client acceptance); #4450 ~200K KV cache copy give-back/take **5–10sec per 5–10sec agent turn** despite ~2.4GiB reused, requires sticky slot grace and full-job wall. **NEW physical Basalt RTX5080/285K original GSQ IQ3S #108** Oct27 RAM guard patch saves ~1.15GiB MemAvailable yet ~139K decode **−2.67% CI[-5.01,−0.27]** due to optional lent copies; owner5070Ti/265F unmeasured. **NEW mlx-serve M5Ultra #1004** oQ4e agent checkpoint misses6/49 and refills9.9K tokens, no wrong outputs; oMLX M1 MMA threadgroup fix #4913 27B, not owner source. **No new native Metal fused original IQ3S KVarN K4V3, no owner true128/262K, no exact PLE Q8 coding, no 3–5 certified xhigh Relay agents. Numeric goals HOLD; risk of concurrent agent correctness HIGHER.** All proposals design-only/HIGH approval unchanged.


### 2026-10-28 01:31 EDT — ThermalForge conditional read-only telemetry proposal, FAN CONTROL BLOCKED

[Evaluation](./THERMALFORGE-EVALUATION-2026-10-28.md) inspected [ProducerGuy/ThermalForge](https://github.com/ProducerGuy/ThermalForge) Swift main@**42bb5345bc0a8d41a9c47719c3ceb0fbc7249687**. **Potential value: 1Hz read-only CSV fan RPM/SMC thermals per independent M1Max64 during source-QFN native Metal/KVarN benchmark A/A/A/B; not kernel/LLM speedup.** Real M1 GPU-key mislabel [#61](https://github.com/ProducerGuy/ThermalForge/issues/61), [#63](https://github.com/ProducerGuy/ThermalForge/issues/63), source resetAuto unverified SMC writes and zero target [open #72](https://github.com/ProducerGuy/ThermalForge/pull/72), handback races [#76/#77](https://github.com/ProducerGuy/ThermalForge/pull/76), released SIGPIPE crash [#71](https://github.com/ProducerGuy/ThermalForge/issues/71) block unattended fan profile or root daemon. **Proposal only:** normal-user build/CLI status or log, independent macmon/powermetrics validation, fixed-Apple-AUTO baseline and logging on/off A/A perturbation. No kernel/hardware execution or approval, no target changes; **strict watch freshness cutoff remains 2026-10-28T03:23:23Z**.


### 2026-10-27 23:23 EDT — PLE Q8 independent lane, real Flash Metal concurrency costs, routing collapse and tool-final gates

[Strict watch](./RESEARCH-WATCH-2026-10-27-2323.md), cutoff **2026-10-28T03:23:23Z**. **NEW M5 Ultra256GiB different QFN6bit Metal TensorFold1.1.7 paired A/B**: with parallel4 a 107,832-token cold prompt injected during 7,217-token decode drops A ~130→24 TG and B ~4100→410 PP, yet pauses≤0.2s and A output identical2/2; alternate slot config queues B~54s and loses interleave. **NEW Strata #4402** 12GB RTX4070 IQ2_XS route-prior1.5 4/1839 ~50–83K agent-turn possible looping, 0/91 after disable (not controlled proof); **NEW MERGED Basalt #97** default per-request answer space, prior4/4 high-thinking8192-token coding responses empty; **NEW Q8 PLE independent quality arm** 54.4GB vs original IQ4NL28.8GB, mean KLD0.0162 vs0.0255 with same UD-Q4_K_XL transformer (no coding success proof), must validate hash compatibility, SSD cold I/O, invalidating cached states. **NEW oMLX #4907** M5Ultra256 multi-stream >40K spikes252GB; **#4909** lost tool call without parser error. TensorFold CUDA Qwen3.6/3.8 dense disk state merged, not QFN M1; Basalt MTP Q6_K memory sharing, accurate RAM floor; vLLM speculative logits-row and sparse state-slot fixes are analogues. **NO owner original IQ3S M1 128/262K source quality, fused Metal K4V3, 3–5 durable coding agents or RTX5070Ti+265F physical measurements; KEEP ALL targets**, design-only/high-approval unchanged.



### 2026-10-27 17:47 EDT — original IQ3S 5070Ti non-owner benchmark, on-disk agent state I/O, cross-agent corruption gates

[Strict watch](./RESEARCH-WATCH-2026-10-27-1747.md), cutoff **2026-10-27T21:47:27Z**. **NEW Strata #4371** NVIDIA RTX5070Ti16 + DIFFERENT Ryzen5950X92.2GiB Linux Strata0.1.52 GSQ IQ3XXS short108.7 TG, fresh4K2319.9 PP,16K3178.0 PP, agent follow-up127.9 TG; **original GSQ IQ3S** short**86.4 TG**, fresh4K**2043.5 PP**,16K**3064.9 PP**, follow-up**102.0 TG**, last agent prompt~12.8K, output only24/64/100 tokens. Both **control-vector speed projection ON**, config262K is not filled262K; no coding correctness or owner265F. **DO NOT promote owner Basalt short100–115 projection; remains unmeasured low-confidence**, source GPU-class physical confidence modestly higher. **NEW MERGED TensorFold Oct27** macOS memory-pressure admission governor #1454 (warning shed unborrowed/critical503), asynchronous staged disk checkpoints, read-ahead, idle-unload persistence fixes, and opt-in prompt-row fairness; host tests, **not source M1 real agent evidence**. **NEW vLLM #64117** Mooncake BHLNC transfer copies 48x intended bytes, corrupts adjacent requests; **pre-existing #63944 newly reviewed** first real int8 cache scale fill stomps GDN state; add stride-vs-extent, first-request initialization and cross-agent sentinels. **NEW Strata #4363** physical HIP RX7900XTX IQ3S stalls prefill at16/32K chunk boundaries and parking; **NEW oMLX #4903** process-wide transient memory estimator after concurrent requests inflated19x and permanently rejects normal prompts. **MERGED mlx-serve DeepSeekV4.1 different M5Ultra** fused decode and exact-position module owned cache; not QFN. **No** native source M1 fused K4V3, owner true262K or CUDA↔Metal full state, ShapeLearn QFN. **HOLD M1/quant/source-quality targets; prioritize owner IQ3S paired A/B, durable checkpoint memory census, hostile cache/allocator state tests and output-success eval**. Governance DESIGN-ONLY HIGH unchanged.


### 2026-10-27 13:46 EDT — source IQ3S CPU warming, native M1 verify, 359K snapshot, compressed-KV correctness

[Strict watch](./RESEARCH-WATCH-2026-10-27-1346.md), cutoff **2026-10-27T17:46:12Z**. **NEW Oct27 16:52–17:21Z [Basalt #98/#99/#100/#101](https://github.com/jesdga95/basalt/pull/101), OPEN:** RTX5080 16GB + Core Ultra9 285K original mixed-format DASLab GSQ IQ3S, three-change draft Q6_K row-map + mixed-format CPU expert warming + FFN L2 prefetch (on modified pool scheduler) **decode gains +5.00/+4.46/+2.52/+4.07% at 1K/4K/40K/150K, geomean+3.91% CI[+1.71,+6.12]**; no SSD experts, CPU differs owner265F, not merged. MTP vocab shares 212.9MiB, +113 GPU expert slots; CPU warm 23.0–23.2→22.08 µs/expert, decode window35.38→34.81ms+1.64%, no-spec solo near neutral/negative; prefetch individual +0.32% below A/A floor; Q8 reference mean KL0.01915→0.01869/top1 95.62→95.71, NOT source coder xhigh cert. **NEW [oMLX #4898](https://github.com/jundot/omlx/pull/4898) 16:53Z OPEN PHYSICAL M1Max32GPU64GB** 6/8bit g64 Metal 5–16 verify rows on **DIFFERENT Qwen3.6-35B-A3B+DFlash2**, whole decode Jundot oQ4e117.8→145.4 (+23%), own oQ5e108.5→128.2 (+18%), oQ6e101.7→126.3 (+24%), stock g128 oQ4e104.6→105 neutral, 125 M1 tests; numerical differs from one-row path. **NOT QFN or KVarN**, transfer only when tensor geometry/mixed quant eligible. **NEW [oMLX #4897](https://github.com/jundot/omlx/pull/4897)** fixes QFN packed-expert rename dropping scales/biases (192 misplaced), test not physical source GGUF. **NEW [Strata #4338](https://github.com/Niko1221/Strata/pull/4338) 16:47Z OPEN:** on **RTX3080Ti16/64GB Windows, DIFFERENT IQ3XXS**, truly359K context, full6,318,446,860-byte snapshot save1.97sec/restore0.91sec, next follow-up reused359254/359272 prompt tokens1.9sec vs uncached359283 in1105.8sec (18.4min). Root auto cache budget40% free capped8192MiB smaller than checkpoint, zero saved; proposal budget >=one actual 18KiB/token snapshot if physical room. True physical 359K source IQ3XXS on different server NOT M1 original IQ3S 262K fit; do not assume 64GB Mac can park multigiB memory simultaneously with model. **NEW [Strata #4340](https://github.com/Niko1221/Strata/pull/4340)** 45K prefill parser-visible SSE gap34s vs ping/empty delta every5sec→max10.2s, unmerged, client idle vs absolute total timeout distinct; [#4341](https://github.com/Niko1221/Strata/pull/4341) single execution queue opt-in short-first with30s age-out, mock tests only; [#4334](https://github.com/Niko1221/Strata/pull/4334) HIP ring waits were 87% GPU **busy**, not idle; add wall/event phase tracing. **NEW [Strata #4335](https://github.com/Niko1221/Strata/pull/4335) DRAFT** unrelated dense Qwen3.6-35B RTX4080SUPER16 WSL: 4096 prompt chunk vs2048 PP840→1272 8K +51%,779→1372 32K +76%, little decode change, not QFN. **NEW [TensorFold #1484-#1487](https://github.com/ashhart/TensorFold/issues/1484)** QFN Metal DFlash2 drafter and 5–8 width proposals, feature tap/offline acceptance; no new served source/owner measurement, some microkernels originally measured Oct23–24. **NEW [Basalt #97](https://github.com/jesdga95/basalt/pull/97)** reserves answer space, 4/4 nonempty RTX5090 NVFP4 but all capped8192 and code untested. **NEW [Strata #4324](https://github.com/Niko1221/Strata/pull/4324)** 1h claimed 4578/4578 HTTP ok resident5090 single-stream Q2_0 but254 zero visible finals, no quality and claimed test clock not independently reconciled. **NEW [vLLM #64106](https://github.com/vllm-project/vllm/issues/64106) 17:35Z** Kimi-K3 ROCm MI355X TP8 **FP8 KV GSM8K200 0.305 vs BF16 0.975**, fluent silent wrong; SGLang FP8 0.95 same hardware means implementation-specific, no implication all FP8 wrong/QFN affected; KVarN model-quality battery essential. **MERGED vLLM #63873** QSA/GDN-like packed hybrid/KV speculative scratch benchmark bug fixed on GB200, not source serving rate. **NO** new paperniuk m1-flash-next, Huawei/eplt native QFN fused M1 K4V3, source M1 IQ3S true262K, ShapeLearn QFN, own RTX5070Ti/265F physical data or cross CUDA→Metal exact session transfer. **HOLD numerical targets/confidence/topology** and design-only HIGH approval. Highest ROI: owner mixed-IQ3S cpu staging/worker A/B, per-session actual snapshot-admission/storage and Mac high-context memory census, native g64 6/8bit M1 QFN eligibility, exact agent-tool completion/timeout/quality. 

### 2026-10-27 10:50 EDT — virtual KV fork, controlled queue>batch QFN, confirmed Strata Metal multi-slot crash, staged checkpoint ownership

[Strict watch](./RESEARCH-WATCH-2026-10-27-1050.md), cutoff **2026-10-27T14:50:14Z**. **NEW BeeLlama [#192](https://github.com/Anbeeld/beellama.cpp/issues/192)** Oct27 12:50Z public Andgihat `beellama-kvmem` branch/release 256K *virtual* host-RAM KV working set for dense Qwen3.8-27B CUDA sm120, published RTX5060Ti16GB **10K prefill915.8 t/s**, decode35.6–40.3 T/s, MTP76% acceptance and14.6–15.3GB VRAM; **NO new-fork full262K performance or source-logit KLD**; maintainer requested KLD comparator. Older Sept KVMem code/paper documented true262K virtual tasks separately, not a test of new fork. **KVMem virtual retrieval != KVarN compressed exact attended QSA cache**, and not original QFN ISTA IQ3S on M1. **NEW controlled [Strata #4167 comment](https://github.com/Niko1221/Strata/issues/4167#issuecomment-6443979369)14:03Z** RTX5090 QFN Q2_0/2Xeon/125GB host/PCIeGen3/32K; all experts RAM-resident; *parallel1/4 slots* aggregate at1/2/4/8 clients **192.0/220.0/216.5/213.2** vs **162.9/140.2/178.3/179.3 TG**, 4 slots took2.24GiB expert VRAM, no crossover even at8 clients; p50 TTFT and fairness can trade off. **NEW [Strata Metal #3981 comment](https://github.com/Niko1221/Strata/issues/3981#issuecomment-6444026401)14:04Z** M5Max64 QFN GSQ **Q2_0**, two real overlapping requests=**10/10 HTTP503**,9 engine exit86 `pdl_supported` missing Metal; ten serialized requests=**10/10 HTTP200** no crash; GUI panels serialized, so GUI "parallel works" misleading. **NOT paperniuk DS4 or M1 proof**, but owner initial design should **park 3–5 separate agents and queue inference on each Mac**, then independently qualify actual concurrent slots, not assume --batch4. **NEW Strata [#4310](https://github.com/Niko1221/Strata/pull/4310)13:15Z** v2 per-stage SAVE/RESTORE for `--layer-split`, supports HIP two-card validated older Oct24, no physical Apple Metal or NVIDIA-only test and not cross-platform serialization. **NEW TensorFold [#1471](https://github.com/ashhart/TensorFold/issues/1471)14:44Z** idle unload with --spill-gib loses dirty RAM-resident sessions because only evicted `pending` states flushed, no performance fix yet; add unload all-dirty gate. **NEW Strata [#4308](https://github.com/Niko1221/Strata/pull/4308)12:31Z** 2080Ti11GB+Ryzen3600X+32GB DDR4 Windows Gyro TQ1_0 16K decode31.6/pre536 vs larger UD-IQ4_XS SSD44GB decode3.2/pre153; distinct quant/source quality, illustrates resident expert topology not numeric BPW only. **NEW mlx-serve [#995](https://github.com/ddalcu/mlx-serve/issues/995)12:22Z** UI hard60sec total SSE timeout on M5Max 40K multimodal QFN despite server healthy ~70–80 TG and96–99% prefix reuse, test CLI/API separate. **NEW RDNA [vLLM #64055](https://github.com/vllm-project/vllm/pull/64055)13:17Z** GPT-OSS20B R9700 gfx1201 MoE combine10.57→12.43 req/s +17.6%, W7900 gfx1100 +2%, not gfx1030 RX6800 and not QFN. Public ByteShape still Qwen3.8-27B ShapeLearn only, **NO ShapeLearn QFN** or new paperniuk/huawei/eplt M1 KVarN. No owner real benchmarks, M1 original IQ3S 262K physical, genuine 3–5 independent xhigh agents, CUDA↔Metal full exact state. **HOLD all numeric source IQ3S targets and low-confidence 5070Ti short100–115 projection**, README high-approval unchanged. Improve confidence in **queued stateful** architecture vs naive simultaneous slots and require per-stage per-slot ownership/unload exactness, context-boundary and full final task score.

### 2026-10-27 08:17 EDT — oMLX QFN merged speed; complete agent unload; cold PLE, KV and mixed-indexer cautions

[Strict watch](./RESEARCH-WATCH-2026-10-27-0817.md), cutoff **2026-10-27T12:17:59Z**. **MERGED [oMLX #4880](https://github.com/jundot/omlx/pull/4880) at05:24Z** bit-exact current Jundot QFN oQ4e GDN8-bit/g64 recipe + resident GPU PLE shard lookup/QSA sync reduction: **M3Ultra512GB B1 65.6→81.5 TG +24%, B4 167.6→186.5 +11%**, M5Max128GB PLE B1 79.9→85.3 +6.7%, B4 164.1→179.4 +9.3%; **NOT owner M1, NOT original IQ3S**. New unmerged [#4882](https://github.com/jundot/omlx/pull/4882) M3Ultra QFN oQ4e 8-stream MTP ON213.4→229.7 (+7.6%, MTP OFF233.4); closed-loop4 clients137.2→147.0 (+7.2%) but8 clients175.4→176.6 only+0.7%. [#4883](https://github.com/jundot/omlx/pull/4883) vocab-head B6+3.9%, B8+1.6%, B1 neutral. No native M1 original IQ3S target change. **NEW OPEN [Strata #4306/#4307](https://github.com/Niko1221/Strata/pull/4306)** Oct27 12:09/12:10Z serve checkpoint ladder/pre-stage on **RX6900XT**, 144590–152129-token restore~3sec from4–4.5GB disk, quiet unload2.4s, busy explicit409; no evidence prior Strata Metal #4144 checkpoint issue repaired nor deployed on Paperniuk. **NEW [Basalt #57 comment](https://github.com/jesdga95/basalt/issues/57#issuecomment-6435599924)** Win RTX5080+9800X3D GSQ **IQ3_XXS** separate byte-identical uncached PLE file boosts actual unique cold8K **691→4191** and52K **1402→5535 PP t/s** (other patch confounding, Windows only, no Linux inference); [#82 comment](https://github.com/jesdga95/basalt/issues/82#issuecomment-6435368138) same hardware page-lock 1GiB segments and all other patches combined GSQ IQ3XXS sampled TG93.7→138.6, code153.3→198.9, NOT owner or individual PCIe-stage delta. **NEW [#93](https://github.com/jesdga95/basalt/issues/93)** separate Windows i7-12700K+5070Ti GSQ IQ3S background E-core throttling66→4→65.8 when opt-out, **not Linux**; [#95](https://github.com/jesdga95/basalt/issues/95) source model thinking exhausts max8192, 4/4 coding tasks give no final answer; test final success not token speed. Basalt 4×5080 default split depth regressions corrected at266K ~3890→9558 PP on new main b6125f6 BUT new ~230–237K request-depth state-back hard-fail bands, still dangerous under boundary sweep. **MERGED [vLLM #60490](https://github.com/vllm-project/vllm/pull/60490)** QFN QSA indexer scratch profiling, previously 512MiB request at250K OOM with168MiB free, after corrected startup rejects262K if can't fit (estimated cap236400); critical M1 total memory census gate. **MERGED [vLLM #62318](https://github.com/vllm-project/vllm/pull/62318)** quantized q/k/v + BF16 QSA indexer now load via unfused separate quant method, supports custom mixed quant precision search, Swift AWQ not GSQ. **NEW Bee [#122 comment](https://github.com/Anbeeld/beellama.cpp/issues/122#issuecomment-6429332417)** R9700 gfx1201 dense27B kvarn5 KV prefill1270.8→215.4 (-83%) while decode31.75→32.02; **not RX6800/M1/QFN**, warning against memory-only KVarN claims. **TensorFold** Oct27 native Metal fluid SSD expert/PLE residency core landed but author explicitly says real-device token+speed not qualified; [#1434](https://github.com/ashhart/TensorFold/pull/1434) 2×M4Pro TB5 dense27B decode12.3–13.6 single vs16.8–17.1 pair, 3/4 hash fixtures match, one BF16 reduction tie, no long PP/drafting/images; **not 2×M1Max QFN Relay**. New draft EXL3 QFN3.05bpw single5060Ti16GB/251GB host prefill real16K code129 tok/s/decode24.2 due SSD/CPU expert streaming; nominal bpw alone doesn't certify. Strict scans Paperniuk, antirez, BeeLlama, Huawei KVarN, eplt/mlx-kvarn, Strata, Basalt, oMLX, mlx-serve, llama.cpp, vLLM, TensorFold and ByteShape/HF: **NO verified native M1 QFN fused K4V3, no original IQ3S actually filled262K on M1Max64, no ShapeLearn QFN, no full CUDA→Metal committed state or owner physical results**. HOLD original numeric targets/topology, lower-confidence owner5070Ti projected100–115 short, HIGH approval rules unchanged.

### 2026-10-26 16:23 EDT — pipelined Basalt prefill, exact QFN disk state, low-level QA gates

[Strict watch](./RESEARCH-WATCH-2026-10-26-1623.md), cutoff 2026-10-26T20:23:40Z. **NEW Oct26 19:05Z Basalt #52** 4×RTX5080 PCIeGen5 switch NVIDIA NVFP4 synthetic true266K prompt **4471→10228 prefill tok/s +129%** with 4-stage `prompt_split`, same GPU host, ABBA 2 reps, unchanged200.6 decode, stage ladder2=8014/3=9636/4=10228; the design needs multiple peer CUDA devices and is **NOT owner single5070Ti** nor two-M1 TB4 Relay. Two matched5080 across builds122K PP3487→8909 (+155%, build-confounded). **NEW Oct26 19:15Z same #52** separate 2×5080 EPYC+256GB RAM, enabling elastic KV+split instead of KV streaming lowered 53-agent replay TTFT median2.39→2.20s and total182→171s (median decode199.8→204.2); importantly **KV streaming disables prompt split** in that configuration. These are NVIDIA NVFP4 / expensive multiGPU topology, not ISTA IQ3S/owner hardware. **NEW #88 author correction 19:36Z** plain Basalt bench speculation off without `--spec 8`, unlike community preset; WSL/native 5090 host decode disparity persists on i7-13700K AVX2 P/E CPU; measure CPU expert timelines and spec. **NEW #85/#86 comments 19:52Z** new 5090-laptop main baseline reduces previously hyped GDN/Q2 kernel-only improvements: 8K decode161→164.6 (+2.2%) and150K157→162 (+3.2%) after 3 changes, not additive microbench gains. **NEW TensorFold #1359 update / #1413 created18:40Z** full NVIDIA QFN FP4-Local CUDA checkpoint saves ngram history, 36 GDN states, 12 QSA K/V+indexer/pooled, PLE tail and MTP, verified hash+text equality; 29,455-token after restart disk resume1.37/1.96s vs cold16.6/18.4s, **NOT original GSQ nor Apple**, but excellent exact Relay-state oracle; zeroing individual state features can retain same text but break logits. **NEW oMLX #4871 19:40Z** M2 Pro MLX asynchronous completion allows 2 peak BF16-FP16 recast chunks, proposed synchronize yielded0/1800 parallel failures, M1 safety benchmark implication. **MERGED llama.cpp #30471 18:39Z** OpenCL Q4/Q8 KV restore via views previously silently stale/incorrect stream; fix other backend, use adversarial restore tests. **NEW vLLM #63804 18:06Z** external full-attention Connex RDMA surviving decode kill 240/240, 9 resumed/no refills, not hybrid QFN or TB4; **NEW #63808** Nemotron hybrid GPU Mamba-aware state LRU +5.4% agent requests/hour, -15% re-prefilled, not QFN. No native Metal KVarN, ShapeLearn QFN, source IQ3S 262K physical M1, CUDA-to-Metal exact sessions or new owner measured Basalt results. **HOLD all owner-target numerics/confidence** and required fresh high-entropy prefill/real resumed agent tests. Latest Intel 265F+5070Ti64GB Linux / two independent M1Max64 / RX6800 16GB VRAM +16GB DDR4 host unchanged. Muse autonomous controller not deployed; README HIGH gate intact.

### 2026-10-26 13:44 EDT — Basalt 5070Ti prefill audit, synthetic PLE blind spot

[Watch](./RESEARCH-WATCH-2026-10-26-1344.md), STRICT cutoff 2026-10-26T17:44:46Z. AUDIT older [Basalt #82](https://github.com/jesdga95/basalt/issues/82) source IQ3_S RTX5070Ti16/i7-12700K/64GB DDR5-4800/Windows, ~119K actual decode baseline mean56.1→experimental staged64.0 t/s (other-user CPU/SSD spill), **115,985 prompt read33.8–34.6 seconds =~3.35–3.43k DERIVED PP tok/s**, stage PP unchanged. No independent cold OS/PLE cache certification; not owner265F Linux. **NEW strict** [#57 correction](https://github.com/jesdga95/basalt/issues/57#issuecomment-6421076300)16:16:58Z: previous 5090 Windows random300K PLE direct1324–1385 PP vs standard nominal262K synthetic7468–8283 due to benchmark repeating16K body, locked RAM7866–8002; purported cached-route speedup **withdrawn** because code used mmap fallback, not actual patched direct read. No claim defect on Linux. **NEW [#88](https://github.com/jesdga95/basalt/issues/88)** RTX5090/13700K/DDR5-5200 NVFP4 Windows native vs WSL2 large decode/prefill variance, reason unknown. **NEW [#90](https://github.com/jesdga95/basalt/pull/90)** RTX5080/9950X3D 64GB original IQ3S community PP16K4877/64K4961, decode186.8 **synthetic fixture, unmatched GPU/CPU/depth**. **NEW [#89](https://github.com/jesdga95/basalt/pull/89)** exact SCACHE-based retries reuse6058/6063 and22064/22069 source tokens, unmerged; **NEW #87** QAD NVFP4 PLE conversion, not original GSQ and no speed/quality. Benchmark action: owner 5070Ti Basalt/Strata same SHA/model content16/64/128K PLE unique vs repeated, process+OS cold/warm and expert residency, PP/TTFT vs sustained decode and task quality. Historic ~100–115 projected short-context decode remains **optimistic and more conditional**, not guaranteed at128K and cannot replace with other-user56/64. No ds4/Bee/Huawei new KVarN or source IQ3S M1 262K. Freeze numeric M1 xhigh targets, memory/topology and purchases; explicitly separate PC/OS/file-cache-dependent speed.

### 2026-10-26 12:12 EDT — 5070Ti mixed-GSQ staging, QFN Metal throughput, M1 live kernel reload

[Detailed strict watch](./RESEARCH-WATCH-2026-10-26-1212.md), boundary 2026-10-26T16:12:43Z. Major physical non-owner transfer: NEW [Basalt #82](https://github.com/jesdga95/basalt/issues/82) original DASLab GSQ IQ3S, RTX5070Ti16/12700K AVX2/64GB DDR5-4800, **actual~119K context**, unmerged mixed-expert PCIe staging A/B mean decode **56.1→64.0 tok/s (+14%)**, not owner's265F and numerics can differ (first greedy difference token76); requires CPU cache/admission/quality gate. NEW [oMLX #4853](https://github.com/jundot/omlx/pull/4853) oQ4e M3Ultra/M5Max Metal QFN branch single noMTP+22/+19%, batched up to+21%, closed-loop up to+26%; NOT M1 original GSQ. NEW [Strata #4239](https://github.com/Niko1221/Strata/pull/4239) M1Max real modified-kernel Metal reload ~20 sec, unchanged9.6ms, no model reload; promising **design-only** for isolated Muse/Codex/Claude runs, but Strata-specific/open. NEW [Strata #4238](https://github.com/Niko1221/Strata/pull/4238) M1Max Q4_K tile microbench2.8x but whole decode~2–5%, NOT IQ3S. MERGED [oMLX TurboQuant #4856](https://github.com/jundot/omlx/pull/4856) different Flint M4Max sink-aware fused attention fixes 12K decode23.5→75.7 tok/s vs catastrophic dequantized-fallback — validates **why not** to build slow K4V3 decompression, NOT QFN KVarN. NEW [TensorFold #1333](https://github.com/ashhart/TensorFold/issues/1333) oQ4e M5Ultra nine-stream scheduler and MTP overhead; [vLLM #63743](https://github.com/vllm-project/vllm/issues/63743) prefix-shifting compaction can invalidate cache. NEW [Strata #4226](https://github.com/Niko1221/Strata/pull/4226) unmerged CUDA disk cache with unresolved replay/performance and lossy optional GDN RHT, **not Strata macOS #4144 fix**, ds4 still Oct13 main, Bee Oct14, Huawei June. NO original-source GSQ IQ3S M1 262K verified, no KVarN Metal, no ShapeLearn QFN public release, no owner CUDA→Metal committed transfer. **FREEZE** old target/confidence/projection, 2 separate M1Max and RX6800 16GB host DDR4. Highest ROI: exact-source M1 allocation census and checkpoint correctness; 5070Ti mixed-GSQ PCIe staging test; hot reload as optional isolated research tool, not built.

### 2026-10-25 18:33 EDT — Metal checkpoint failure, K-quant correctness, Basalt multiagent refactor; no target change

[Strict watch](./RESEARCH-WATCH-2026-10-25-1833.md), cutoff 2026-10-25T22:33:46Z. **NEW physical Strata Metal #4144** 16-call Codex agent alternation862s, 661s repeated prefill; absent macOS free-memory reader and failed Metal GDN/PLE snapshot validation, cannot infer paperniuk ds4 same defect. **NEW #4141 DRAFT** M4Max Unsloth K-quant gate/up tile-grid omitted 3/4 arithmetic, false fast Metal prefill KL0.307/top1 81.4% vs corrected KL0.0033/top1 98.4%; not original ISTA IQ3S. **Basalt new MAIN batch/elastic KV, per-slot prompt checkpoints, parallel GPU/CPU missed experts**, and new Oct25 5060Ti16/Ryzen9950X121GB source IQ3S community1 decode137, PP16K2427/64K2430, not owner265F/5070Ti64GB or filled128K decode. **NEW Strata #4143** real256326 filled on RX9070XT IQ3XXS prefill ~2096 vs968; not user's gfx1030/Metal or source IQ3S. **NEW #4155** 2×RTX PRO4500 IQ3XXS batch-groups auto aggregate~222–245 vs~189–196, missing final answers in many capped performance requests. **UPDATED #3322** DFlash microkernel wins not end-to-end, and new hybrid null-page GDN warning vLLM #63620. **NO native Bee/paperniuk/Huawei Metal KVarN progress** or source IQ3S 262K fit. No new source-level superior quant, complete CUDA-Metal state import, 3–5 exact owner sessions or physical owner Basalt A/B. Frozen targets/confidence/hardware/purchases. For runner acceptance add macOS memory sampling, real checkpoint/restore and source logits oracle; investigate native memory census before KVarN. GPT-6 High approval proposed, prior README gate remains. RX6800 host remains16GB DDR4.

### 2026-10-25 14:45 EDT — pipeline MTP and P2P fault safety; proposed isolated Metal runner

[Strict watch](./RESEARCH-WATCH-2026-10-25-1445.md), cutoff 2026-10-25T18:45:03Z. NEW Strata #4121 revised multi-slot pipelined MTP on 4×RTX4090 fully resident, four streams fixed30s, aggregate366 no draft vs510 TG/s opt-in N=2 (+39.3%); OPEN/UNMERGED, not user's separate Macs or single5070Ti and 524288 is not measured occupancy. NEW vLLM #63602 H200/NIXL P2P faults require fencing/ack/bounded wait before Relay frontiers can be trusted. NEW Basalt #69 64MP image allocation cap OPEN, server-hardening only. Basalt #41/#43 issue closures were for fixes made Oct24, not newly merged throughput. Bee/paperniuk/Huawei unchanged, no physically proved M1 QFN K4V3, no new owner source quant. Proposed [isolated Metal optimization lab](./AUTONOMOUS-METAL-OPTIMIZATION-PLAN.md) separately documents runner trust boundary and controller; NOT INSTALLED. Connector has no workflow-dispatch creation action. README currently gates every fresh mutation behind explicit High approval: do not silently replace it. Hold all targets/confidence and no purchases; actual AMD 16GB host DDR4. Top experiment: physical M1 IQ3S compressible-KV allocation census and Bee Metal kernel-route audit.

### 2026-10-25 14:10 EDT — merged Basalt iquant pool + sub-Q8 KV real-use survey, unchanged targets

[Full dated watch](./RESEARCH-WATCH-2026-10-25-1410.md), hard cutoff 2026-10-25 18:10:46Z. Basalt #65 MERGED 17:32:53Z original ISTA QFN IQ3S RTX5080/285K DDR5-6800 genuine 1K–207K decode geomean163.3→176.5TG (+8.1%) from refined CPU expert scheduling and AVX-VNNI; 265F/DDR5-4800 not run. Strata #4110 physical RTX5070Ti16 IQ3XXS fresh 98K opt-in fusedPP3127→3338 (+6.7%); answer rounding occasionally differs. Strata #4130 4080SUPER16 original IQ3S128K CONFIGURED chat95.6/agent101.2TG, 16KPP3568, no occupied128K TG. Strata Metal #4126 sampling bug #4127 GyroCoder ~114TG Apple128GB OPEN, not owner/source.
Historical targeted sub-Q8: Strata native K8V4 with original ISTA IQ3XXS (RTX5080) at262K configured pinned KV3.09→2.39GiB (−23%); old streamed speculative KV host-append repetition defect **FIXED in Strata0.1.40.2**, so don't call current K8V4 streaming broken. Swift1.5 GSQ-RCO IQ3S real near-full128/262/512K/1M K8V4 and rotatedQ4 runs; 512K needles3/3 but not code agent fidelity. Strata rotatedQ4 ~50% KV vsINT8 and prior long-document PPL +8–12%: avoid source-like xhigh claims. Experimental Strata #4068 recent/sink exact Q4 RX9060XT SwiftIQ3XXS128K KV1584→1016MiB and KL0.00663 vs INT80.00959/plainQ40.01587; NO Metal or KV streaming. Bee KVarN K4V3+1024 tail already QFN QSA implementation, but **Bee docs say Metal KVarN NOT hardware verified, generic fallback can be extremely slow**. Crucial new historical negative datapoint eplt/mlx-kvarn working Apple dense K4V2, 3.3× KV compression yet FP16 170.2 vsKVarN121TG (29% slower), fused Metal prototype incorrect multiheads/38% slower. Huawei vLLM optimized K4V2 benefits in batch/throughput, upstream vLLM RFC #46613 OPEN. Need hardware native route/real deep context and coding quality before port; plan memory census and Int8→K8V4 owner Strata A/B, M1 Bee Metal fidelity/throughput A/B. Targets, confidence, purchases FROZEN.


### 2026-10-25 10:23 EDT — recovered BeeLlama KVarN QSA reference, merged M1 routes, RX6800 ROCm setup risk; NO TARGET CHANGE

Full strict research delta [RESEARCH-WATCH-2026-10-25-1023.md](./RESEARCH-WATCH-2026-10-25-1023.md), interval (2026-10-24 06:33:34Z, 2026-10-25 14:23:55Z]. **Source discovery not new release:** Anbeeld/beellama.cpp v0.4.5 already supports Qwen4Exp QSA + KVarN K4V3 independent K/V bit widths, exact precision tails, mirrored selected indexer rows, transactionally persisted PLE/GDN and MTP sidecars. High-perf native Metal QFN KVarN **unproven**. Check actual Metal QSA K4V3 + 1024tail cache use/quality before port to Paperniuk DS4. Paperniuk IQ3S full262K budget ~65.9GiB *formula including2GiB planning reserve, not measured*; M1Max64 physically only IQ3S32K. K4V3 theoretical raw KV savings not general 8.7GiB reclaim; stage exact buffer census. **MERGED oMLX #4496** M1Max64 dense27B 17/67/133K DFlash2 decoder 40.4/33.7/24.2TG not FlashNext; **NEW #4830 OPEN** 5bit verify +3–4% dense27B; **#4772 speed claim withdrawn**. **NEW Strata #3989** RX6700XT12+64 host QFN IQ2XS 4K587PP/39.3TG and16K705PP/43.1TG; **#4072** physical RX6800 gfx1030 Linux HIP no-device error despite Windows launch, prioritize owner gfx1030 readiness. **#4068 OPEN** RX9060XT Swift-derived exact-window KV128K 1584→1016MiB and KL vs int80.00959→0.00663, not KVarN or original QFN. **#4039** RTX2060SUPER8 source QFN scratch 16K371→460 coldPP, not owner. **#4054/#4099** RTX3090 IQ3S 512K configured and RTX5090 IQ3S262K configured only short<=16K observed. **Strata v0.2.6 Oct25** Qwen0.1.50 engine same as 0.2.5; only DeepSeek0.1.51. **vLLM #62914** true byte-exact GDN TP state port not output equivalent across TP, exactly relevant Relay risk. No new original source-general actually occupied128/262K M1; no verified full CUDA5070Ti→MetalM1 frontier; no 3–5 M1 source-quality durable agents. Correct RX6800 NONXT inventory is **16VRAM+16DDR4 host**. Hold no hardware upgrade, unchanged numerical goals and confidence.


### 2026-10-24 02:33 EDT — RX6800 16GB host correction, Hipfire v0.4.3 and agent/runtime quality gates

Strict watch (2026-10-24 02:39:58Z, **2026-10-24 06:33:34Z**] in [RESEARCH-WATCH-2026-10-24-0233.md](./RESEARCH-WATCH-2026-10-24-0233.md). **Authoritative inventory correction: RX6800 non-XT gfx1030 has 16GB VRAM + only 16GB DDR4 host, not 32GB.** The 32GB references in previous historical watches are obsolete, not evidence for memory admission. Continue **NO DDR4 upgrade** absent owner's physical dense27B admission test. QuarkStar issue #8 remains open (discrete GPU weights/GTT slow, reported ~10TG on RX6800XT); generic Vulkan support does not equal resident VRAM. Dense Qwen3.8-27B GSQ IQ3_XXS MTP ~9.73GiB remains *unscored* single RX6800 candidate, start llama.cpp HIP gfx1030 with physically measured dedicated VRAM, host RSS and 8/32/64/128K occupancy; do not promise 40+TG or quality.

**NEW Hipfire v0.4.3 RELEASED05:24Z** includes FlashNext MQ3/MQ2 low-bit split tiers; RDNA2 gfx1030 uses portable HIP, while giant prefill speedups (Qwen3.6 A3B mq4rs pp16K1957→18545 across release and quant, and QFN gfx1201 compact scratch) are **R9700-only** or different model/quant, not owner RX6800 or M1. **NEW Strata gfx1030 #3926** RX6900XT Qwen3.6 MoE `STRATA_DENSE_MMQ=1` 4KPP1379→2301/16K1091→1599, decode flat; **#3924 OPEN** version-specific ROCm7.2.4 tuning QFN Coder IQ1_M short GPU-prefill12–18%, 11/12 cross-kernel replies identical (one reasoning flip), RX6900XT+64GB host, no exact owner benefit. **NEW #3919 OPEN** adaptive KV ring at RX7900XTX128K tier 53.28→66.03TG with accepted-draft change, 64K no-op after removing a severe regression; not native Metal.

**UPDATED OLD oMLX #4772** physical M1Max64 Qwen3.6 MoE oQ4e protected group64 vs group128 yields ~9.5–12% decode benefit, slightly better top1/KL, equal16KPP; different family/source quant from original FlashNext GSQ IQ3S and unmerged M1 #4496 route. **NEW oMLX #4810 OPEN** M3Ultra/M5Max batch-MTP cooldown fix improves MTP-on 8-client aggregate but still trails MTP-off; no M1, no original long contexts. **NEW TF #1228 OPEN** CUDA cancelled-prefill 6016/10752 tokens saved after retries on GB10 tiny2B; exact generated output but no task-time uplift or owner check. **NEW Strata #3922 CLOSED UNMERGED** grammar 50/50 schema and30/30 tool syntax valid on4090, disables drafting and 6-slot aggregate speed -18.6%; not shipping. **NEW Basalt issue #41** nullable-string `anyOf` grammar silently corrupts paths (2/5 vs5/5 equivalent syntax). **NEW llama.cpp #31075 OPEN** M3Ultra Metal dense27B Q4_0 +2.7% short TG, not M1. No native 262K KVarN4/Q4 control, no exact source-equivalent CUDA→M1 Relay.

**HOLD all Project51 original-general DASLab Qwen3.8-Flash-Next GSQ IQ3_S numerical targets and confidence**: two separate M1Max64 32GPU via TB4 physically occupied128K ≥40 sustained B1TG/425 truly coldPP, actually occupied native262K≥35/400, xhigh AA-like≥38, 3–5 separately durable resumed agents. Other Linux CUDA host 5070Ti16+64DDR5 unchanged. No owner hardware bench, Qwen4 dense27B release, third Mac, or model/quant promotion.



### 2026-10-23 22:39 EDT — M5 Ultra indexer breakthroughs, QSA KVarN control and real agent suffix editing

Strict new delta (2026-10-23 **20:32:52Z**, 2026-10-24 **02:39:58Z**], full evidence `RESEARCH-WATCH-2026-10-23-2239.md`.
**NEW upstream DS4 #1267 OPEN** physical **M5 Ultra256GB DeepSeek-V4.1-Flash** Metal 1,048,576 rows indexer scores **7.93→2.89ms (2.75× kernel)**, one true1M decode pair **12.54→13.38TG (+6.7%)**, short4K27.28→27.32; exact key-score memcmp ensured FMA contraction disabled. Local unreleased #1261+#1262+#1267 combo **1M27.14→31.55 genTG, 4K37.90→37.40**, not #1267 alone and **NOT original Qwen3.8-FlashNext QSA on M1Max64**. #1261/#1262 created *before* previous cutoff (Oct23 15:24Z); new report recovers them for context. **NEW oMLX #4801 DRAFT** M3 Ultra512 GLM5-next score-stage component near **262K 13.3036→1.6721ms (7.96×)**, **full 173.16GiB GLM model never finished loading**; absolutely no 8× model decode, wrong chip/architecture for Project51.

**UPDATED older Strata #3584 OPEN** RTX3090/WSL2 QFN IQ3XXS 16-turn edits/replay with LCP-verified quant splices/checkpoint ladder **234.2→162.4s (-31%) total**, outputs identical16/16 to upstream, correctly solved14/16 both, partial edited reuse55–57%, exact replay99.9%/0.2s; full cold start cost14.8→20s; rebase tests pass but timing from old base, **Metal and 128K independent resumed coding agents NOT tested**. **UPDATED older llama.cpp #30594 OPEN** RTX4060Laptop8GB+88GB host RAM (memory type unverified) Qwen3.5-35B Q6K with 4GB GPU expert-cache hybrid CPU compute missed experts in parallel decode22.5→37.7TG (1.68×), NEGATIVE nearly resident GPU and one 4070SUPER community test; no owner 5070Ti16+64/source IQ3S admission. **UPDATED #30792 OPEN** AMD ROCm gfx1151 q8 KV in-register dequant on tile kernel at63K31.19→50.51TG (+62%), FP16K/q8V27.88→49.38 (+77%), no gfx1030 owner or QFN sparse support.

**NEW Basalt #39 OPEN** physical RTX5090 500W+62GB RAM IQ3S PP16K8859/64K9501 TG374.8 vs IQ3XXS 8784/9326 TG564.5 vs NVFP4 9289/10095 TG305.4, all distinct quality/weights and bank VRAM sharing; NOT user RTX5070Ti16+64. **UPDATED TF #1113 OPEN DRAFT** two16GB same-host CUDA FlashNext EXL3 NCCL and BF16 paged KV; ordinary snapshots pass, **200K×2 still unqualified** and per-rank shared arena not deduped. **No new KVarN versus Q4 direct original QFN source quality**; upstream Huawei K4V2/K4V4 default last code June20, Anbeeld BeeLlama last code Oct14, valujin last branch Sept3. Existing earlier matched 1024 precision-tail dense27B RTX3090 quality median KL KVarN4 0.000994/Q4 0.001057 and64K decode25/24.1TG **not a new benchmark nor source-like xhigh quality**, no native 262K M1 KVarN4 or K4V3.
Other separate-model research: NEW oMLX #4806 M3Ultra MiniMax fused decode +14–23% exact outputs; #4808 M5Ultra DeepSeekV4 prefill +19% but one near-tie greedy flip; no original QFN M1 transfer.

**HOLD planning unchanged:** 2×separate M1Max64/32GPU, original general ISTA-DASLab GSQ IQ3S physically occupied128K≥40 B1 sustained TG/425 genuinely cold PP, native262K≥35TG/400PP, source AA-like xhigh≥38 and 3–5 independent, legitimately stored and resumed long coding agents. Separate RTX5070Ti16+64GB DDR5 Linux and RX6800 nonXT gfx1030 16+32 DDR4. No third Mac, no confidence rise, no native CUDA→Metal exact committed QSA indexer/KV+GDN/conv+PLE+MTP/draft transfer. Next physical M1 DS4 memory/K4V2/Q4/FP16 fidelity at 128K/262K, agent edit splices and compressed checkpoint version, hardware-matched HIP and CUDA tests.


### 2026-10-23 16:32 EDT — Metal Gyro, durable agents, QSA memory, M1 DFlash

Cutoff **2026-10-23 20:32:52 UTC**, detail: `RESEARCH-WATCH-2026-10-23-1632.md`.
- NEW Strata #3876 on Apple Silicon128GB: Gyro-M Metal-wrapped file regions 91.97→37.57GB by excluding embedded PLE table; 2K PP728→1245, TG70.9→84.6. Wrapped bytes are not reclaimed resident RAM. Older #3299 Gyro Metal full-model testing was on M5Max128GB, not M1Max64.
- UPDATED Strata #3541 OPEN DRAFT: M5Max128 FlashNext IQ3S physical28,785-token session parked798MB, restored41ms, persisted disk679MB and restored across process restart103ms with95/95 continuation parity. Solo only, not M1Max64 or full long-context multiagent. Older #3341 disk cache RTX4080SUPER restored1962 tokens plus17 fresh, no Metal test.
- MERGED llama.cpp #30965: QSA-only mask removal saves approximately2GiB GPU plus2GiB host transient compute buffers at ubatch4096; 4GiB each at8192. Not a model-weight/KV saving or proven DS4 duplication.
- NEW TensorFold #1219: GB10 dense27B attention K/V L2 scheduling, true32.7K prompt TTFT140–144→101sec, 18/18 served hashes matched. Different hardware/model.
- UPDATED oMLX #4773: physical M1Max64 dense27B FP16-compatible DFlash2 solo38.0→50.6TG and three concurrent each10.9–15.2→13.2–17.3TG, 90–91% draft acceptance; short-context requests, unmerged M1 #4496 routes, not three retained 128K FlashNext sessions.
- NEW Strata #3882: RDNA4 served solo DFlash2 functionality only; author withdrew invalid speed A/B. UPDATED Sage #3699 official GGUF needed modified BF16 SSM tensors for RTX5080 validation, not untouched quality baseline. NEW oMLX #4798/#4799 reasoning/parser and per-request admission fixes; no speed proof.
**ALL targets and confidence frozen**: 2xM1Max64 32GPU original general DASLab GSQ IQ3S occupied128K>=40 B1TG/425 genuine coldPP and native262K>=35TG/400PP, source AA-like xhigh>=38, 3–5 retained agents; separate RTX5070Ti16+64GB Linux and RX6800 nonXT gfx1030 16+32GB. No new hardware or verified CUDA→Metal state import.


### 2026-10-23 13:47 EDT — supplementary source fidelity and long-prefill controls after concurrent 13:45 watch

**Strict UTC cutoff is now 2026-10-23 17:47:07**, see `RESEARCH-WATCH-2026-10-23-1347.md` supplement plus main `RESEARCH-WATCH-2026-10-23-1345.md` (main cutoff17:45). Another writer committed the main watch concurrently; its findings and HEAD `4251f8007cf9f87721161e58b44e80037f84e970` were preserved. No additional certified owner-hardware result in last127seconds. Supplement recovered earlier-in-window separate evidence: **TensorFold #1080** RTX5090 **dense27B** genuine75,616 input cold TTFT144.5→26.9s (5.4×), yet **10/24 same greedy answers** after changed arithmetic; no original QFN GSQ xhigh source parity or owner 5070Ti prediction. **NEW #1217** GB10 source-bit-equal FlashNext GDN prefill fused kernel speeds 4096-row block5.008→4.078ms but full cold38K TTFT~30.98→29.93s; no owner's Metal/CUDA. **MERGED Basalt #23** bulk int32 prefix match only, #24/#25 stacked GDN slot/draft-KV owner+unpublished-tail invalidation prevent stale state across multiple sessions; device pool added park/restore latency in tested RTX5090 path (not user M1). **MERGED llama.cpp #30804** chunked CUDA graphs claim1–2% TG, no target owner; **NEW #31037** trimmed MTP output vocab on Intel SYCL Swift1.5 short decode93.3→100.2TG at identical accepted tokens with graphs OFF; graph mode crashes upstream. **NEW #31040** tagged tool arg grammar required/optional permutation, no served AA task result. **DATE-ONLY WEB benchmark** M1Max64/32GPU oMLX `Qwen3.8-Flash-Next-oQ4e-fp16-mtp` public 64K context PP233.6/TG8.0, process peak49.5GB, https://omlx.ai/benchmarks/performance/3xz7c2u3; no precise post timestamp or source-equivalent full-token evidence; exclude from strict newly released findings, separate checkpoint/quant/runtime from ISTA DASLab IQ3S and paperniuk DS4.

**NO target/confidence change:** source original general QFN GSQ IQ3S two M1Max64 at physically occupied128K≥40 B1 decode/425 truly coldPP, native262K≥35/400, source-like xhigh AA≥38 and3–5 genuinely independently resumable agents; separate RTX5070Ti16+64DDR5 Linux and nonXT RX6800 gfx1030 16GB+32DDR4. No third M1 or complete CUDA→Metal QSA/indexer/GDN/PLE/MTP transfer. The main 13:45 watch already covers dual-3090 DFlash2−1.8% vs MTP, oMLX QFN attach failure, Strata remote-stage checkpoints, Hipfire bounded swap and 3060 staged experts; do not repeat them as new events.


### 2026-10-23 13:45 EDT — DFlash2 QFN integrity failure, remote checkpoints, bounded session swap, and expert stage RAM reuse

Strict source delta (**2026-10-23 11:19:46 UTC, 17:45:00 UTC**], full evidence `RESEARCH-WATCH-2026-10-23-1345.md`. **NEW oMLX #4785 ISSUE** physical M3Ultra QFN qwen4_exp DFlash2 misses capture/rollback and falls from MTP76–85TG to ~2TG on cache rebuilding when forced; **NEW Strata #3869 OPEN** adds CUDA server+layer-split DFlash2 but on 2×3090 short tasks 124.0TG vs MTP126.2 (−1.8%), Metal build-only. Neither is qualified source-like 128/262K or CUDA→M1. **UPDATED Strata #1887/#1748** remote CUDA stages RTX2080Ti↔3080 10GbE distributed prompt checkpoint reuse reduces resumed 16K TTFT12.83→0.38s on older benchmark build; promising protocol, **not** heterogeneous M1 state import. **NEW Hipfire #945** bounded host/disk snapshot budgets and session identity/TTL/cap with gfx1100 tiny4B parity, not owner RX6800. **UPDATED Strata #3060** RTX3060+32RAM staged expert promotions improve IQ3XXS ShareGPT33.07→38.71TG (+17.1%) with disk reads1105→717GB, but short benchmark smaller/noisy, output may differ by CPU/GPU placement and no owner5070Ti proof. **NEW oMLX #4792** flushes SSD dirty replacement even when older path exists, 236 targeted/17968 larger tests (no agent speed); **NEW #4793** batch expert headline15→25/+67% not supported by shown M4 16GB rows15.2→19.5 and20.7→24.1, keep provisional. **NEW Strata #3830** 3090Ti+125RAM actual16K cold PP2863 and shortTG95.5; **#3859** 5080+251RAM 16KPP1984, shortTG97.9, actual60–70K fieldTG84–93 but 262K configured only, none owner's host. **UPDATED oMLX #4496** M1Ultra MoE 100KPP423→540 not M1Max QFN. **MERGED llama.cpp #30804** CUDA chunk graphs claimed1–2% TG. **Strata v0.2.3.1** controls setup fix only, same engine0.1.48. No newly certified better original-general QFN quant, no full262K DS4 K4V3 safe resident result, and no real multiagent source-equivalent CUDA→Metal Relay.

**HOLD unchanged numerical targets and planning confidence:** two M1Max64/32GPU original general Qwen3.8 Flash-Next ISTA-DASLab GSQ IQ3S truly occupied128K ≥40 sustained B1 TG /425 coldPP, occupied native262K ≥35TG/400coldPP, xhigh AA-like≥38 and 3–5 independently resumable long coding agents. Separate RTX5070Ti16+64 DDR5 Linux and RX6800 nonXT gfx1030 16+32 DDR4. No third Mac or new purchase. Next physical priorities exact Mac memory+K4V3/PLE/MTP audit, durable source-root 3–5 agent restores, single-M1 27B challenger isolated, 5070Ti expert stage/quant source A/B, RX6800 smaller MQ3 admission and first source-equivalent committed CUDA→Metal state bridge.

### 2026-10-23 07:19 EDT — merged oMLX low-bit quality and Flint; true agent KV reuse vs false hits

Strict delta (2026-10-23 04:54:15, **11:19:46 UTC**], source-detail `RESEARCH-WATCH-2026-10-23-0719.md`. **NEW+MERGED oMLX #4776** (08:58Z) corrects low-bit budget spent on head/embedding at expense of always-on layers: Qwen3.8 **dense27B oQ2.5e chatKL 0.280→0.075**, HumanEval+**135→145** (BF16 148), size Δ≤0.07GB; base Qwen3.6-35B-A3B oQ4e chatKL0.020→0.014, no corresponding AA xhigh score or physical M1 user rate. **UPDATED OLD, MERGED oMLX #4763** at10:36Z native Flint serving with oQ4e/oQ6e through mlx-vlm, 1,327 focused tests on M4Max128GB; **cached chunked prefill and single-pass raw logits differ**, not fully resolved and no physical M1 Max64 throughput or source quality. New independently resident M1 27B/Flint/Sage evaluation is justified; **original-general QFN DASLab IQ3S unchanged**.

**NEW oMLX #4782 OPEN** (09:32Z) exposes telemetry incorrectly calling prefix-index hit a successful cache reuse when evicted KV forces full re-prefill; partial restores also overcount reused tokens. 836 focused pass in MLX scheduling tests, no model speed. Certify physically **restored token bytes and actual evaluated tokens**, not `prefix_hits`, with return-order and cache pressure. **UPDATED older Strata #3231 OPEN** Metal session park/restore checkpoint geometry (GDN/PLE/QSA tails, KV resident dims, macOS available memory), physical **M-series Mac128GB** QFN IQ3S: 5323-token park45.9ms/restore9.9ms, 5323reused+17fresh, about435.5MB snapshot, greedily identical106-token replay in one check. 61-request real coding task95% tokens reused, 974 prefill/98 decode from different base. **This is 128GB and ~82KB saved-state/token**: at128K ~10GiB private checkpoint per agent if linear, so 3–5 long agents would be very tight without sharing/disk/compression. Not demonstrated on owner's M1Max64 or full long context.

**NEW Strata #3806 DRAFT** Gyro-L TQP5/6/7 147–149 with CPU+CUDA MMQ on actual CMP170HX CUDA sm80: real published Gyro-L ~50GiB file 32K PP1955.5, TG71.2, dequant 4,915,200 values bitwise matching reference. **No Metal/HIP/SYCL TQP support, no controlled AA or genuinely occupied128/262K tests**. Good new quant option for owner's RTX5070Ti16 Linux only after CUDA target/host RAM fit, not immediate M1 or RX6800 option. **UPDATED OLD Strata #3185** releases **21.71GiB CPU expert arena** in *two-GPU RTX3090+V100 single Windows host* only once V100 stage fully resident all experts and borrows no prompt slots; Windows process commit ~64.5→43.4GiB without reliable TG uplift. **NOT single RX6800+32GB** or a redundant QSA allocation in paperniuk DS4; do not credit fit. **NEW Strata #3800 OPEN** constrained JSON schema token mask including MTP draft rows: physical RTX4090 Laptop QFN IQ3S real reporter task20 requests first-pass valid17/20→20/20, no 3 retries; Metal compiles but no runtime bench. Helps completed tool tasks/hour, not a numerical general agent score.

**UPDATED older Strata #3343 OPEN** exact gfx1030 RX6900XT/128GB rocBLAS5.4 tuning 268–395 new token follow-ups time1851→1635ms, ~11.7%, longer reads little difference, distinct from owner's RX6800+32GB. **NEW Strata #3819/#3820 OPEN** physical four Pascal GP100 dies (2 PH402 boards, all experts resident) remove stage host wait without reliable speed gain, and 115K sparse QSA multi-CTA selection 51→52.5TG (+2.9%) state-bit parity; no Metal/AMD built. **NEW #3821** short prefill chunk-floor512→256 reduces ~1K PP ~10% but changes state hashes and a reply, therefore requires full source-fidelity gate. **NEW Mirai uzu #1009** M5Pro Qwen3.5 35B 4bit head and shared expert fusion decode78.2 BF16→97.9 int4→112.5TG (different model/chip/quant), not pre-M5 QFN support. **MERGED oMLX #4777** MiniMax M3.1 DSpark on M3Ultra 22.5→42 TG, huge model different hardware. **RECOVERED Swift1.5 FlashNext GSQ** GGUF tiers IQ3S83.74GB, IQ3XXS75.97GB, IQ2XS68.15GB, Q2_0 66.55GB, each bigger than one user's M1 64GB full memory; mixed-precision KL references Swift BF16 vs ISTA original BF16, not same model quality ranking. Original publication time of IQ3S tier not confirmed during this interval. No recent paperniuk/ds4 M1 fork main commit, no owner full262K KVarN K4V3, no cross-CUDA→Metal source-equivalent GDN/QSA state.

**HOLD** the two-M1Max64/32GPU original general Qwen3.8-Flash-Next GSQ-RCO IQ3_S 128K actually occupied ≥40 sustained B1 TG /425 genuine coldPP; native occupied262K ≥35 TG/400 coldPP; source xhigh AA-like≥38 and 3–5 independently retained coding agents. Separate owner's RTX5070Ti16+64 DDR5 Linux and nonXT RX6800 gfx1030 16GB+32DDR4; no third Mac, no confidence revisions. The highest payoff next steps: physical M1 resident/wired QSA+GDN/PLE/MTP accounting and source256K compression quality; physical oMLX 27B improved low-bit and Flint exact agent tasks; protected-prefix exact KB restored and 3–5 sessions, schema tools and 1–2h soak; 5070Ti Gyro-L CUDA vs DASLab source quality, smaller actual gfx1030; physically measured full frontier CUDA→Metal Relay with TB4 bridge.


### 2026-10-23 00:54 EDT — Swift MQ4 Hipfire on gfx1100, actual M1 Metal batch, real RX6000 package, and filled 262K DFlash2

Strict (2026-10-23 00:23:53, 04:54:15 UTC], complete linked evidence `RESEARCH-WATCH-2026-10-23-0054.md`. **USER REDDIT** https://www.reddit.com/r/LocalLLaMA/comments/1xcwkfi/swift15qwen3827b_in_hipfire_for_amd_cards_22x/ dated October22, exact UTC publication unknown, reports independent developer quant **Swift-1.5-Qwen3.8-27B dense Hipfire MQ4 with MTP** **RX7900 XT20GB gfx1100/ROCm7.1** six Rust tasks **237 vs530s (2.24x quicker) than same Swift finetune Q4_K_S in llama.cpp**, 16K prefill1100vs700, decode52–59TG over 16–49K (distinct real prompt MTP36.5TG). **Requires~17.5GB VRAM at8K**, cannot fully reside in *owner single RX6800 nonXT gfx1030 16GB VRAM +32GB host RAM*. HIPFIRE v0.4.2.1 was issued Oct14; RDNA2 gfx1030 portable coverage does not equal gfx1100 optimized MQ4/WMMA performance. Repo https://github.com/warpfront/hipfire ; user-linked Hugging Face datayoda card inaccessible for direct checking this pass. Smaller *base* 27B MQ3 from hipfire-models (~11.78–13.18GB) is a separate model/quant and an admission-control test candidate, NOT Swift xhigh parity or GSQ FlashNext replacement.

**NEW Strata #3783 OPEN** actual physical **M1Max64** Qwen3.8-Flash-Next **IQ3_XXS** true Metal batched row execution: 2 greedy agent slots **37.5 aggregate tok/s**, sampled2 **42.7 aggregate** versus solo23/25 each, 4 greedy **34.7 aggregate** and **2/4 byte-identical** (coherent but PLE numerical tie flips). Per-slot **~3.8GB independent state** (4~15.4GB) not shared immutable KV; several unmerged fork parents, no owner general DASLab IQ3_S actually occupied128/262K xhigh. Same fork earlier measured *actual130K* QFN IQ3_XXS ~10.2–10.8 decode tok/s, 3/5 needles, warning against configured262K or short-B1 rate extrapolation. **NEW Strata #3787** physical **2×RX6900XT gfx1030/128GB DDR4** verifies v0.2.2 RX6000 package ROCm7.1 loads GSQ IQ3_S and matches source build, 0 stalls at4/32/128K, **6/6 needle retrieval** at31.6/125.55K, *but loaded 46.84GiB host expert arena*, beyond owner's 32GB host ceiling. Model-card default presence_penalty1.5 routes to serial decode and reduces pipeline-windows performance ~20%, explicit0 fixes but changes source sampling. **NEW #3790** two-card draft benchmark21/21 executions but **6/9 ended after512 tokens while reasoning**; no AA-like success proof.

**UPDATED OLD Strata #3322 OPEN** physical **RTX4070Ti SUPER16+125.7GiB RAM**, local NVFP4 QFN with 261,747 genuinely occupied input and native262144 configured, KV resident32768: official DFlash2 Q8 **40.08 decode TG vs MTP34.90 (+14.84%)**, same96 greedy tokens, only single run; **full request 1019.47s vs MTP1012.19s (DFlash2 slower)**, huge cold-prefill duration. Not user's 5070Ti Linux or source general IQ3S. **NEW DS4 #1256 OPEN**, resubmits previously closed #1018, actual 2×StrixHalo gfx1151 with TB5 OdinLink transport (NOT M1 TB4): one loss-detect gap could hang tensor-parallel session, new NACK/chunk seq protocol survives injected loss, gate p50~29us, 2MiB bulk~2.2ms/~1.1GB/s, GLM5.3 short continuation; no CUDA→Metal state parity. All these define cross-machine error detection, context occupancy and end-to-end checks.

**HOLD** physical 2×M1Max64/32 GPU cores original-general Qwen3.8-Flash-Next ISTA-DASLab GSQ-RCO IQ3_S occupied128K >=40 B1 sustained TG/425 genuinely coldPP, native occupied262K >=35TG/400PP, AA-like source xhigh>=38, 3–5 genuinely resumed agents; separate Intel CoreUltra7 265F RTX5070Ti16+64GB DDR5 Linux and RX6800 gfx1030 nonXT16+32GB DDR4; no third Mac, no revised target probability or hardware purchase. Highest-value physical experiments: native M1 DS4 allocations and K4V3/Q8 262K; M1 batch+park tool state source-comparable quality and occupied128K; smaller hipfire MQ3 RDNA2 first; origin 5070Ti CUDA→M1 Metal complete QSA/GDN/PLE/MTP frontier with transport loss recovery.


### 2026-10-22 20:23 EDT — physical M1 DFlash2 FP16 gains and real shared attention KV prefixes

Strict UTC delta (2026-10-22 21:31:34, **2026-10-23 00:23:53**], complete source report `RESEARCH-WATCH-2026-10-22-2023.md`. **NEW oMLX #4773 OPEN physical 32GPU M1Max64** with FP16 dense27B oQ4e target and BF16 4-bit DFlash2 drafter: casting drafter to FP16 produced **24–27.6→44–54 short coding-answer TG**, accepted 3.7–4.2→5.1–6.2 tokens/cycle, draft17.2–18.4→6.4–6.7ms, verify139–149→109–125ms; Qwen3.6-35B MoE 74–80→79–91 TG. Uses oMLX0.7.2 PLUS draft/unmerged M1 #4496 routes. **No full occupied128K or native262K, no original QFN IQ3S, no xhigh AA score.** Nevertheless physical M1 BF16 DFlash vs FP16 target mismatch is highest-value verifier dtype gate. Conversion changes precision and possibly sampler distributions; test held controlled final coding outcomes.

**UPDATED older llama.cpp #30970 OPEN** *genuine shared attention KV cells* across three NVIDIA A40 CUDA sessions sharing14.1K prefix, not merely warm checkpoint. Hybrid35B KV cells43,480→15,332, TTFT3.80→0.27s, aggregateTG169→200; dense27B cells42,925→14,682, TTFT12.82→0.53s. Recurrent checkpoint cloned (~62.8MiB for35B), and speculative attachment **DISABLED**. Proves a useful design mechanism for 3–5 independently branched agents; **does not demonstrate QFN sparse QSA+GDN+PLE+indexer refcounting, M1 Metal or 128K independent occupancy**. Combine true read-only prefix with mutable private suffix, rollback, source-root identity and spec-safe cache.

**NEW Strata #3772** single/two/three 5070Ti16 on one Windows Ryzen9700X/96DDR5 host Strata0.1.44.1 UD-IQ4_XS: single PCIe Gen5x8 16K PP3309 and agentTG68.1, two Gen5x8/x8 PP2223 and agentTG88.5; single Gen3x8 PP951, agentTG33.1. These are different **machine, OS, PCIe, quant** from owner's standalone 5070Ti16+64 Linux, no agent quality or 128K–262K; suggests physical link bandwidth/host staging can reverse expected PP wins. **UPDATED upstream ds4 older #1154** M5Max QFN Q4 Metal fresh16K PLE next-chunk read overlap +3.94% controlled PP with byte-equal logits, not owner M1. **#1169** exact sampled tool/EOS replay 47,604 cached/27 new in 47K live Qwen conversation; **#1175** fixes erroneous stale parent history reuse after compaction even with same tool IDs (restored intended effective 401-token summary vs wrong old4,852), unmerged M5. Agent semantic memory/root integrity PRIORITY over accidental cache wins. paperniuk/ds4 M1 fork main latest Oct13, no K4V3/full native262K demonstration.

**UPDATED older physical dual RX6900XT gfx1030 (128GB host) #3073** QSA select tiled HIP at real119K prefill time62637→58554ms (-6.53%), numerical summation changes; **#3095** solo stream with multiagent slots/pipeline at30K TG66.7→74.2 (+12.3%); **#3382** short (<2048) idle batch read time -28.8%, large34K read -2.3%. All are **2×6900XT +128GB**, NOT user's single RX6800 nonXT16GB+32GB. **NEW Strata #3773** sampled q36 MTP improves 60K INT8 KV on RTX3090 but regresses 60K FP16 KV (33.6→26.9TG), illustrates format-specific speculation. Basalt #30 optional server thinking budget avoids no-final-answer agent traps but no quality proof. No new M1 support in Mirai uzu main0.6.13 or MemT BF16-only; no new released major quant tested xhigh.

**HOLD ALL confidence & targets:** physical **2× M1Max64 32GPU each**, original-general DASLab Qwen3.8-Flash-Next GSQ IQ3S occupied128K **>=40TG/425 genuinely coldPP**, occupied native262K **>=35TG/400PP**, AA-like source xhigh>=38 and **3–5 genuinely retained independent coding-agent sessions**. Separate Intel Ultra7 +5070Ti16/64GB DDR5 Linux and RX6800 gfx1030 nonXT16+32DDR4. No third Mac, no CUDA-to-Metal source-equivalent QSA/GDN/PLE/MTP bridge. Next priorities actual single-M1 DS4 heap/wired allocation→K4V3 fidelity, M1 #4773 dtype paired tests, native shared-prefix 3–5 retention after compaction, exact user-card CUDA/AMD admission.


### 2026-10-22 17:31 EDT — peer NVFP4 scale correctness, agent KV admission, disk persistence, Flint Metal

Strict after **2026-10-22 19:36:43 UTC** through **21:31:34 UTC**; primary evidence `RESEARCH-WATCH-2026-10-22-1731.md` with dates, hardware and source links. **NEW Strata #3763 OPEN** physical **2× RTX 5070 Ti 16GB in ONE PCIe Linux host**, NVFP4 peer prefill omitted per-expert scales; finite logits but failed recall. Opt-in correction cold25K 2/2 needles and ~21K coldPP **2400→2700 (+12.5%)** with separate developer decode+27%; **NOT owner's one5070Ti16 and not cross-host CUDA→Metal**. **NEW llama.cpp #30997 OPEN** CPU unified-KV idle-session contention failed RAM restore and silently cold re-prefilled; retry/evict saved slots CPU repro now **3126 tokens reused /26 new vs all3152 evaluated**. This is a direct Project51 **true retained 3–5 agent admission** failure gate. **UPDATED OLD Strata #1937 OPEN** physical **2× CMP50HX sm75 20GB each, NVMe, IQ3_XXS** persistent on-disk 41.8K cold22.5–23.3→2.6–2.9s restored, 165.6K cold73.3→8.4s, output control parity with adaptive expert swaps disabled, Metal builds **not run**. Need original QSA/GDN/PLE/MTP source parity, RAM pressure, crash/identity and 1–2h soak on actual M1.

**UPDATED older Strata #3678 DRAFT** compressed Qwen3.6-family GQA KV on RTX4070Ti12: 180K actual int8 475 coldPP/13.3 TG, fp8 475.4PP/12TG, 10/10 needles; int8 ~26% f16 KV bytes **NOT FlashNext sparse QSA KVarN K4V3 fit** and q4 even costlier than fp8 in its metadata layout. **UPDATED older llama.cpp #30683** RTXPro6000 shared-prefix checkpoint clone avoidance Qwen3.6 MoE83→62ms GPU prefill not physical shared memory. **UPDATED Splash #556** CUDA trained DFlash exports540 replay cycles no consistent acceptance improvement, no user TG credit. **RECOVERED older Flint candidate:** Recursive Flint 39.8B/2.5B active ~22.9GB NVFP4/26GB INT4, llama.cpp Metal #30928 **merged October21**, official `rec` optimized engine M4/M5 only, so M1 evaluation through ordinary llama.cpp Metal; 14 full attention+35 SWA layers, native262K advertised but no physical owner M1 128/262K useful throughput or AA xhigh. Keep Sage and MemT distinct candidates, Flint unscored, no replacement for QFN IQ3_S primary.

**Numerical targets/confidence FROZEN**: 2×M1Max64 general Qwen3.8-Flash-Next GSQ-RCO IQ3_S occupied128K >=40 sustained B1 decode/425 genuine cold PP, native occupied262K>=35/400, source-like AA-like>=38 and 3–5 genuinely independently retained agents. Actual other hosts: RTX5070Ti16+64 DDR5 Linux, Radeon RX6800 gfx1030 nonXT16+32 DDR4. No third Mac. Highest implementation-free next research tests: M1 DS4 allocation/QSA duplication map+262K Q8 vs K4V3 fidelity, adversarial 5-agent restore/draft exactness and disk, physical Sage/Flint solve-rate on M1, whole 5070Ti→Metal committed state parity + bridge bytes/time. 


### 2026-10-22 15:36 EDT — physical M1 time-sliced agents, MemT learned memory, and Relay transport warning

Strict scan (2026-10-22 17:12:40 UTC, 19:36:43 UTC], primary-source evidence in `RESEARCH-WATCH-2026-10-22-1536.md`. **NEW Strata #3757 DRAFT** on physical **M1Max64/32GPU Qwen3.8-Flash-Next GSQ Q2_0, 32K** demonstrates independent Metal agent slots retaining GDN/conv, QSA K/V/indexer, PLE, n-gram and turn checkpoints with solo output parity; second waiting agent's TTFT~1.1s during other reply. **Two-slot aggregate 15.8–17.1TG vs solo MTP~22TG** (slots have no MTP); per-slot extra state ~0.55GiB32K/1.9GiB128K/3.6GiB256K, two 256K slots **do not fit** on this 64GB device. Proof of time-sliced responsiveness, **not 128K IQ3S xhigh, physically shared prefixes, total-TG acceleration or 3–5 long agents**. Prioritize **serial speculative checkpoint park/resume against non-spec concurrent slots**, tool/think root identity, memory and end-to-end correctly completed coding tasks. **New #3756** Metal control vector changes target outputs, exclude from source-equivalent quality testing.

**UPDATED OLD oMLX #3205 CLOSED UNMERGED** physical two-Mac TB4 bridge0 169.254.x link discovery, ping0.4ms/nominal40Gbps, no application throughput or true state import. **NEW Strata #3760** 4xGP100 one-host 3-stage window +3.5% only with optimized drafter (not TB4); **UPDATED old #3636** one R9700+StrixHalo124GB RAM streaming faster at64/200K than OCuLink two-GPU split, plus 85min VRAM stall, so model/state transfer cost, session safety and long soak are mandatory. **NEW Splash #557** M5Max 27B/35B high B4 aggregate but no M1 or filled262K, and **NEW Mirai uzu #1005** tool marker cancellation and cache token identity only. No new paperniuk/ds4 M1 native K4V3 or Relay physical source parity.

**RECOVERED previously released (Oct20) MemTensor MemT-1.0-Nano**: Qwen3.6-35B-A3B memory-native finetune, 451M memory params +10M-element~38MiB FP32 persistent state, author 66x persistent-state reduction and1.86x end-to-end at128K on its *own* benchmark, NOT source-equivalent QFN KV compression. Official Linux/CUDA BF16 SGLang Nano sampleTP2, **no owner M1/5070Ti native quant support**; independent transactional state/safetensors; software PolyForm Noncommercial while HF weights Apache2. Author retrieved coding-experience SWE Verified baseline66.07/text69.13/native69.73%; native incremental +0.6point vs text, exact factual retrieval can be worse. Add distinct **unscored** memory-native/procedural agent versus Markdown/RAG study, not checkpoint swap into Sage or FlashNext. 

**FROZEN:** two M1Max64 GSQ general IQ3S occupied128K **>=40TG/425 truly cold PP**, occupied native262K **>=35TG/400PP**, AA-like xhigh>=38, **3–5 independent retained agents**, all planning confidence; separate native Linux RTX5070Ti16+64GB DDR5 and RX6800 gfx1030 16+32GB. No third Mac or new hardware purchase.


### 2026-10-22 13:12 EDT — Sage-A1.5 and post-10:44 stage/state evidence; targets held

Strict delta 14:44:00–17:12:40 UTC, full linked receipts in RESEARCH-WATCH-2026-10-22-1312.md. **NEW unscored model arm:** InternScience Sage-A1.5 Qwen3.6-35B-A3B-family research/coding agent (paper Oct20, official Q4_K_M GGUF21.7GB + 899MB mmproj; publisher SWE-Pro61.2 vs base Qwen3.6 49.5, not AA-like target), community oQ4e-MTP physically M5Max128: 64K PP2529/TG105.8, 128K PP1644/TG80.9, reported24.9GB peak process. **No physical M1 Sage benchmark or xhigh quality**; first pursue single M1Max64 Q4/oQ4e sample parity, filled-context agent, useful solve time and retained sessions, not FlashNext replacement. Prior M1 35B family/Agents-A1 reports serve only as architecture reference.

New **Strata #3742** on *one host 4x4090* physically reduced ~110K-state fresh capture880→268ms per100K via per-card workers, not TB4 or CUDA→Metal interoperability. New **#3747 RX6700XT gfx1031 12GB +62GiB RAM** Linux ROCm Strata RX6000 IQ2_XS packaged smoke at90K ~591PP/~34.5TG with launcher tuning, no matched as-shipped quality, no RX6800 gfx1030 16+32 source/fit transfer. Updated older **#3671/#3672** 2xRX7900XTX24 shows 16K PP980→2392 and TG53.3→77.9 custom split+WMMA multiple switches; both capped reasoning cases and no fully occupied 128K. New **Splash #556** M5Pro restored state 24/24 retained lengths match but final-hidden drift0.044–0.057 and verify rows sometimes6 vs5; strengthens exact-geometry cross-host state and sampler control gates. New #555 full-distribution draft-policy numerical reference, #551-554 draft-training-only proposals without served speed. #1252 upstream DS4 ROCm test-link only. No numeric TG/PP/AA/probability revisions, no hardware purchase, protect frozen 2xM1Max64 source-like DASLab IQ3S 40/425@128K and35/400@native262K and3–5 retained agents.


Last consolidated: 2026-10-04 18:06 ET.

Purpose: durable baseline for every future Qwen3.8-Flash-Next, Qwen3.8-27B, and
DeepSeek-V4-Flash/DS4 external research pass. Dated `RESEARCH-WATCH-*` files are deltas;
this file carries forward the facts and decisions that must not be rediscovered or silently
dropped.

### 2026-10-22 10:44 EDT — DFlash2 narrow CUDA speed, 16GB Blackwell receipts, startup integrity and draft acceptance

Strict **2026-10-22 13:20:53–14:44:00 UTC**, complete receipts `RESEARCH-WATCH-2026-10-22-1044.md`. **Older Strata #3322 DRAFT updated**: official QFN DFlash2 opt-in CUDA checkpoint path and snapshots; Oct20 RTX4070TiSUPER16 8K-context developer run at very short code27 input **38.46 MTP→50.86 DFlashQ8 TG (+32%)**, long2425 **55.31→56.77 (+2.6%)**, previously varied tasks average tie; cannot claim general owner5070Ti/128K/262K benefit. Keep MTP default. **Strata #3717 updated**, actual RTX5060Ti16 +128GB RAM QFN IQ3S 16K PP1836, short TG56.7, 12/12 sanity but **three capped requests no final answer**, not xhigh quality. **NEW Strata #3735 RDNA3 RX7900XTX24 Windows** three quants needle9/9 on successful starts, BUT two failed Swift initializations had 0/9 needle and needed restart—add repeated clean-load/first-logit/root-hash/long-needle safety gate on all owner cards. **Strata #3329 closed without merge** Linux gfx1030/gfx1031 binary packaging, so RX6800 gfx1030 with32GB host still source-build/admission gate despite physical RX6800XT128GB prior benchmark.

**NEW Splash #550** 552 real DFlash draft acceptance cycles captured and offline selector correctness gate, no model or served-speed result. **NEW TensorFold #1200** M5Ultra shared image sessions later new image preserve rotary/indexer prefix with 6050 restored tokens and TTFT2.78→1.12 versus no cache but no M1 or physical sharing proof. **UPDATED oMLX #4745** DeepSeekV4.1 M5Ultra warm Engram SSD rows prefill +15–19% @50/131/262K with output hashes equal, avoid repeated mmap+preads; do not transfer numerically to Qwen4Exp PLE on M1. **Older TensorFold #1009 revised** M4Pro native MoE 35B can be slower than mlx_lm (67.4 vs85.6 TG,65K TTFT481 vs135s), source-correct but prompt bottleneck; no M1 QFN readout. No new production quant, Mirai, Gyro, oMLX, paperniuk DS4 or TensorFold release, no dual M1 source-equivalent persisted handoff. Keep targets/confidence frozen; priority: M1 memory map and session fidelity, CUDA quality-controlled challenger matrix, RX6800 package+startup smoke, no third Mac.
### 2026-10-22 09:20 EDT — actual M1 state/prefix measurements, Strata unused Metal arena, Mirai tape improvements

Strict delta **2026-10-21 23:32:14–2026-10-22 13:20:53 UTC**, full primary sources and hardware qualification in `RESEARCH-WATCH-2026-10-22-0920.md`. **UPDATED Strata #3564 OPEN**, M5Max128 512K configured IQ3S: backend wrote *real* Metal KV in Window but also reserved an unused second arena (~12,416MiB), plus broken memory admission and impossible SAVE/RESTORE. Proposed patch frees duplicate and binds real sparse-QSA/GDN/MTP session state; measured session save651MB223ms/restore27K146ms and 2306→54ms parked switch. **Do not assign this reclaimed memory to paperniuk/ds4 without actual mmap.** On M1 paperniuk single-IQ3S262K rough precompression65.9GiB and K4V3 after~61–62GiB remain unverified/OS-tight. There may or may not be analogous duplicate allocations.

**UPDATED oMLX #4496 DRAFT** physical *exact* M1Max32GPU64GB tested dense27B DFlash2 long decode 67K23.8→33.7,133K17.6→24.2; Qwen3.6-35B MoE depth/setting-mixed 17K75.9→93.2 and67K48.4→54.7. Geometry-gated M1 small-row QMV/MMA and attention splits actionable, no FlashNext QSA or DS4 numerical transfer. **NEW oMLX #4762 OPEN** protected 836-token system prefix with recurrent-state snapshots, physical M1Max64 Qwen3.6 MoE 4-worker throughput~15→32 completed req/min, 318/318+320/320 restores after cold setup, median solo TTFT2.03→0.82; near-tie chunk-plan output drift versus no-cache remains, snapshot-vs-same-plan checked16/16. Distinguish logical shared-prefix prefill from physically shared resident branch state. Useful for 3–5 agent goal.

**NEW Mirai uzu #1004 MERGED** bit-identical trellis tape 11.4% faster XS27B decode on **M5Max**, #899 M5 trellis serving pre-M5 *future*, no M1 inference claim; **RECOVERED Mirai S / Strata** trellis pack challenger on RTX5070Ti Linux 64GB, recommendation96–128GB host; not newly shipping after cutoff. **NEW TensorFold #1176 OPEN** RTX5090 dense27B W4A8 prompt precision improves 35.7K TTFT10.7→7.85s/110K43.5→34.7, changes logits; #1195 GB10 long-lived PLE pool 10x+ faster *micro* but 0–2% served. **UPDATE upstream DS4 #1238 OPEN** M5Max QFN Q2 short TG48→54-56, not M1 or IQ3S. **NEW Strata #3711/#3686 OPEN** page reuse memory-copy synthetic gain, Metal prefill cancel fixes dead-agent blocking; unmerged. **UPDATE TensorRTLLM #20714** Rubin ES QSA PrimTS micro1.5–4.36x, end-to-end +5.3% req/s, not owner RTX or M1. **NEW TRTLLM v1.4.0rc1**, no deployable Project51 breakthrough. No new tagged Strata/oMLX/Splash/TensorFold/paperniuk DS4 version.

**Sequencing updated, targets HELD:** memory/state-source audit -> verify and attention kernels on physical M1 -> protected agent prefix+real durable branching -> native K4V3 QSA verification only after memory map -> source-paired full 128/262K xhigh quality. Owner 5070Ti Gyro-L/Basalt & Mirai-S/Strata vs DASLab IQ3S remains top Linux QA experiment; RX6800+32GB host standalone admission still unresolved. No two-M1 evidence, no adjusted numerical confidence or third Mac.

### 2026-10-21 19:32 EDT — Gyro-L CUDA Basalt candidate, physical RDNA2 path and shipped TensorFold 1.1.2

Strict 2026-10-21 **17:11:16–23:32:14 UTC**; source audit and qualification distinctions in `RESEARCH-WATCH-2026-10-21-1932.md`. **New Linux Blackwell candidate:** Basalt `jesdga95/basalt` PR #13 is OPEN, created Oct20 (not newly invented), updated Oct21 20:47Z, with CUDA+CPU APR trellis/Hadamard-folded **Gyro-L** expert forward and executable converted quant. On **RTX5060Ti16 + Ryzen7500F +62GB RAM**, 20 paired technical/code Q8-KLD means **0.08371 Gyro-L vs0.11378 DASLab IQ3_S**, wiki **0.13066 vs0.18149**, same-top1 technical92.76 vs91.10; ~8-10% slower decode and ~14-20% slower PP in differing same-card harnesses, Reddit ~235K filled prompt1630PP/~240K decode48.7TG. Simple task cases equal, **NO source-paired real owner QA/AA>=38**, no merged Basalt code, no default change. Resident expert payload ~45GiB but pack103.9GiB contains SSD PLE; free RAM/headroom vs user's Linux64GB must be measured. Basalt is **CUDA sm120 only**, and stock Strata Gyro-S/M **does not support Gyro-L**, so no single/dual-M1 or RX6800 transfer.

**NEW true RDNA2:** Strata #3646 RX6800XT gfx1030 **16GB+128GB RAM**, Linux ROCm10 IQ3_S tuned actual128K cold PP1033 and short decode48-52, 21/21; #3627 RX6900XT16+64GB Windows bundled hip-rdna2 QFN IQ2_XS 16K PP447→858 with opt-in prompt F16 numerical change. **Exact owner RX6800 (non-XT) +32GB host memory admission NOT PROVEN**; qualify only smaller low-bit model/streamed arena on machine. **NEW physical M1Max32** Q2_0 SSD streamed Strata v0.2.2 ~223PP cold4/16K/11.8 shortTG, not M1Max64 resident higher quant. **NEW Strata #3662** M2Max96 Coder256expert IQ1_M Metal works ~29–32TG very short, PP42.7 using SDK15 fallback, not M1 or general IQ3S. **NEW R9700/StrixHalo OCuLink benchmark** finds R9700-only long-context faster than split, VRAM pressure can stall at85m.

**NEW RELEASE TensorFold v1.1.2 20:52Z** shipping CUDA FlashNext source-equivalent prompt tiling, GB10 MLX4bit physically cold65536 TTFT56.68→38.83sec compared1.1.0, M1-M4 dense27B prompt kernels and M1 simdgroup improvements, literal tool-token escaping and tool JSON semantics. Under large chunk PLE page-cache eviction can make128K TTFT ~66–93s. No numeric Apple7 DASLab change, new Mac perf targets held. **UPDATE still OPEN TensorFold #1168** RTX5090 dense27B BF16 attention 64.8K TG96.9→221.1,104.9K73.4→156.5, slight arithmetic drift, no owner RTX5070Ti or FlashNext exactness. #1113 EXL3 TP2 shared BF16 ~16K replay proven but 200Kx2 not. Splash #537 MPS training draft not checkpoint; no new official Splash/Strata/oMLX/ds4 release. No CUDA->Metal committed QSA/GDN/MTP/PLE migration proof, no native paperniuk ds4 K4V3.

**Owner next**: 5070Ti native Linux Basalt Gyro-L versus pinned original DASLab general IQ3_S + Swift1.5 baseline and true agent/cold/filled 128/262K metrics; RX6800 gfx1030+32GB isolated lower-quant smoke; dual-M1 source-equivalent/262K quality and >=40TG remain unchanged. No score/confidence/hardware-buy increase.

### 2026-10-21 13:11 EDT — Qwen DS4 K4V3 capacity lane, paged QSA, Metal allocation warning

Strict 14:21:07–17:11:16 UTC; full receipts, named hardware and classifications in `RESEARCH-WATCH-2026-10-21-1311.md`. Add a **separate exploratory single-M1 Max64 DASLab general GSQ-RCO IQ3_S 262K KVarN K4V3** hypothesis. The current paperniuk/ds4 beta2 Oct14 has **NO Qwen native K4V3/K4V2 KV, active KV SSD spill nor Qwen expert SSD streaming**. Existing single-M1 IQ3_S short MTP 32–34TG, 32K default, ~60GiB 131K plan; earlier 262K 55.2GiB base+33KiB/token+2GiB reserve ~65.9GiB. The **6.0GiB FP16 attention KV** theoretical can drop to ~1.5–1.7GiB in a K4V3 tail scheme, but resulting **~61–62GiB** is still too tight to declare safe on real64GB Apple memory/wired cap. Route: exact Q8 KV control, QSA-selective fused K4V3 Metal decode + high-precision tail, strict indexer/GDN/MTP/session-root invariants, allocations/autorelease audit, possible small Qwen routed-expert SSD spill, then active sparse KV SSD fallback. K4V2 is secondary (only ideal ~192MiB more at262K). KVarN BeeLlama Qwen3.6 27B median KL K4V3 .001112 vs q8 .000897 with materially larger p99.9 .113968 vs .087699 **not FlashNext xhigh/AA evidence**. Two prior FlashNext TurboQuant research implementations already establish feasibility of low-bit QSA attention outside DS4, not a tested port.

New TensorFold CUDA #1169/#1170 GB10 QFN paged indexer/KV and dynamic 4-stream pool, same-output and restart checks at <=40K; #1168 RTX5090 **dense27B**, fp8 tensor-core attention boosts long-context decode 101.9→180.4@64.7K and87.8→178@104.6K, *changes numerics* (~0.16% RMS), window262K only configured, **not** M1 or owner5070Ti speed. New **Metal buffer-release/autorelease** issues Strata #3600 (+#3527) QFN M5Pro repeated ~2K prompts and upstream ds4 #1244 GLM/V4.1 M3Ultra argue for auditing paperniuk fork, not assuming/crediting their exact leak. Strata #3611 M5Ultra spec3 helps short +6.4% but hurts 16K −9.1%; RTX5080/94GB older Strata0.1.45 #3621 tested 128K/200K needles and partially cached long PP, not exact 5070Ti/64GB xhigh. Splash #534 draftless QFN on M5Pro 40TG vs drafted up to118 and frees ~0.77GB; no-MTP must remain diagnostic. Splash #536 pruned Coder metadata support unmerged. Strata #3624 O_DIRECT 3-NVMe startup gain not TG. No changed official package versions/verified quant/full-hardware handoff, no justified engineering-confidence revision, and no extra hardware purchase.

### 2026-10-21 10:21 EDT — agent token controls, batching and SSD-row reuse; targets HELD

Strict external review **2026-10-21 12:20:19–14:21:07 UTC**; full provenance and classification in `RESEARCH-WATCH-2026-10-21-1021.md`. NEW Splash #530 fixes quoted tool-call control tags (M5Pro QFN Q2_0 Pi parser-tag task 6/10→10/10 at temperature0) but its quoted-tag tokenizer path bypasses the prefix cache: demand correctness **and** exact prefix reuse. NEW #532 opt-in control vectors change output and refusals; namespace isolation good but never count speed-steering as source-preserving. NEW oMLX #4745 on **M5 Ultra 256GB DeepSeek V4.1** improves 131K synthetic true-prompt prefill 1,767→2,100 PP (+18.8%) and 262K 1,580→1,818 (+15.1%); neither is 2×M1 QFN. UPDATED TensorFold #1155 source after cutoff, but +12–16% aggregate B4 greedy batched MTP evidence predates cutoff (GB10 FP4-Local); #1147 source-only one-GB10 ~3–5% cold PP fewer clears, not sm120/M1. Strata #3535 added 0.2.2 2×2080Ti short test, and #3515 added isolated 2×3090 Swift Q6 16K test, none directly transferable. Splash #526 same-forward oracle improves verification truth, not runtime speed; #499 still has **no trained production 27B draft**. TRT-LLM #20752 NVFP4_AWQ scaling correctness in B200 synthetic tests, not owner QAD deployment. NO newly verified checkpoint, shipped release after 12:20Z, complete CUDA→Metal committed state import, Apple7 physical B4/262K, or RX6800 gfx1030 production run. Retain current numerical targets, agent-quality floor, confidence estimates, separate host topology and no-extra-hardware decision; next tests must pin tool-tag rendering and cache identities.

## Required research-pass protocol

Before any new search:

1. Read this file first.
2. Read `RESEARCH-WATCH-LATEST.md`.
3. Read every dated watch newer than this file's consolidation point.
4. Classify each hit as **KNOWN**, **UPDATE**, **NEW**, or **RECOVERED OLDER EVIDENCE**.
5. Never call an old source new merely because it was absent from a later note.
6. After a useful pass, update the dated delta, this state when a durable conclusion changes,
   and `RESEARCH-WATCH-LATEST.md`.
7. **Standing shorthand:** if the user says **"search and update"**, perform the search **and** true up GitHub in the same turn. A chat-only summary is incomplete. Write/advance the dated watch and `RESEARCH-WATCH-LATEST.md`; update this file and `RESEARCH-TARGETS.md` when durable conclusions or planning state changed; commit and verify the final branch head.

The protocol exists because older project anchors were previously rediscovered after falling
out of the formal watch-note chain.

## 2026-10-21 08:20 EDT — new DeepSeek V4-Flash Strata draft, EXL3 CUDA graph negative control

Strict research window **2026-10-21 11:59:47–12:20:19 UTC**. Full receipts in `RESEARCH-WATCH-2026-10-21-0820.md`. No new tagged releases or verified production quant, no numerical target/confidence/purchase changes.

- **NEW Strata #3589 OPEN DRAFT** https://github.com/Niko1221/Strata/pull/3589, created **12:05:49Z**, one new commit12:04:50Z, implements **separate DeepSeek-V4-Flash-0731 (not V4.1) NVFP4 CUDA runtime** (new loader/hash-route/MLA+DSA/kernel/CPU reference), unlike Qwen3.8 Flash. **Two sm89 L20 cards totaling96GiB VRAM +125GiB RAM**, giant145.13GiB expert pool (~57.5% resident) yield author report **~30TG solo/~47TG six-row forward**, four reference outputs and R2–R6 verified, sanitizer0 errors. **Max context65536, no MTP/DSpark, no IQ2/4/v5 Hadamard, not tested on RTX5070Ti16/Apple M1**, ~11K lines unmerged. Genuine new family development, no owner placement or benchmark rationale to shift Project51 priorities.
- **NEW report published 12:17:31Z on KNOWN TensorFold #1113** https://github.com/ashhart/TensorFold/pull/1113#issuecomment-6315696853, earlier QFN EXL3 3.05bpw + independent BF16 RAM-paged KV on **2xRTX5060Ti16GB sm120** (not owner single5070Ti16); exact tested older commit `ca2b13c8` authored06:51Z, no new source speedup. At **1024 and16384 actually occupied prompt lengths, configured context18432**, matching greedy output hashes18/18 and two ranks real graphs, but graphs **3.4–5.4% SLOWER** than eager on four cells: c1 short14.16→13.63TG, c1 16K11.93→11.52, c8 aggregate short11.05→10.45, c8 long9.19→8.83. One run/cell, not repeatable performance qualification; unverified actual200K×2 BF16-paged KV, agent correctness and cost. Pin to hardware/quant/source; graphs present ≠ speed. **KNOWN/RECOVERED older #3515** 2x3090 Swift1.5 Q6_K custom bench on Oct20 **21:57Z**, updated in this 20min but no post-cutoff new benchmark; 12/12 sanity not quality.
- **No new packaged Splash/oMLX/Strata/M1 fork release, no verifiable new full QFN or dense27B quant, no exact dual-M1/TB4 state transfer** between 11:59:47–12:20:19 UTC; latest Strata v0.2.2, oMLX v0.7.2, Splash1.4, dstar1.1-beta2 and paperniuk/splash1.3.2-m1.2 remain last-watch items. **Owner lanes and numerical targets unchanged**, frozen verification remains source-like deterministic; KVMem and related agent state prior known.

## 2026-10-21 07:59 EDT — Splash 1.4.0, oMLX 0.7.2, Strata 0.2.2 RX6800 and Metal session caches

Strict interval **2026-10-20 21:41:44–2026-10-21 11:59:47 UTC**; complete provenance and blockers in `RESEARCH-WATCH-2026-10-21-0759.md`. **NO Project51 production targets or confidence change.** Merged source / packaged Apple7 / filled 128K are distinct.

- **NEW TAG Splash 1.4.0 Oct20 22:35:11Z:** first **released** full Qwen3.8-Flash-Next GGUF with matched DFlash2 draft, sparse QSA, expert+PLE SSD streaming, SSD *active* sparse KV spill, default adaptive MoE verify, optional static YaRN to1M (limit1.01M); caps and quality not guaranteed by flag alone. Publisher **M5Pro64GB QFN Q2_0 HTTP** **95TG/1312 cold PP32K/171ms cached TTFT/171 aggregate TG four sessions**; official Apple3+ only, **M1Max incompatible without a port**. All architectural work was **merged Oct20 in the previous watch**, this is NEW packaged version and benchmarks. Prior Splash spill speed0.79–0.85× resident @256K and adaptive verifier up to+38% M5Max are same features, not additive. **RECOVERED OLDER** paperniuk/splash M1/M2 latest 1.3.2-m1.2 published Oct20 15:36Z, better small agent-append/short Q4_0 M1 decode kernel, **does not include 1.4 QFN**.
- **NEW oMLX 0.7.2 released Oct21 09:07:24Z** supports QFN GGUF via external **Splash1.4.0**: **#4719 merged07:52:58Z** tested actual QFN Q2_0 on **M5Pro64** with 12/12 ×2 chat/tool/schema/cancel/prefix probes, repeated3523 prompt3488 tokens reused, cold shader compile startup288.6sec vs18.4sec next, no 1M, spill nor Apple7 test. **#4732 merged07:21:37Z** Lightning MTP across two **M3 Ultra Macs** for GLM5.3 and DeepSeek V4.1 Flash, Thunderbolt TCP (not RDMA), pipeline sampled DeepSeek28.7→32.4TG (+13%), GLM37.0→42.6(+15%); pipeline idle-stage keepalive fixes ~1TG stall. **NOT QFN dual M1/5070Ti Relay**, no numerical promotion. **NEW #4743 issue** M4Pro + GB10 CUDA worker same model family fails on first distributed forward even though bare MLX Ring/sharded_load work; cross-CUDA/Metal pipeline not ready.
- **NEWLY MERGED oMLX M1 agent prefix fixes**: #4708 late `role=system` after tool remains in place for Splash (M1Max64 hardware), **#4712** native oMLX safe post-tool note yields41K 11-turn ClaudeCode rendered unmatched126431→35179, small0.8B M1Max prefill~147K→~50K and request time67.8→23.6s one-run; **#4594** forwards `preserve_thinking` (M4Pro64 actual agent chat follow-up cached43904/44555TTFT2.3s vs earlier poor cache12160/46992TTFT90s). **#4709 closed unmerged** in favor of #4594. Real full FlashNext and QFN xhigh tool agents require cache correctness retest; speed is avoided re-prefill, **not TG uplift**.
- **NEW Strata v0.2.2 released Oct21 11:10:21Z engine0.1.47** importantly delivers **Linux RX6000 gfx1030/gfx1031 binary** for exact owner **RX6800**, compiler/packaging validated but **NOT tested with actual RX6000 model execution**, Windows RDNA2 package not built; architecture lacks gfx12 WMMA and still owner RX6800+32GB DDR4 RAM constraint. Also ships IntelArc+**Mac Metal Gyro-S/M** trellis routing support, QFN Gyro-S **M4mini32GB** 9.1TG/109PP@4K only, **no M1**; NVIDIA Gyro-S RTX3060 TG54.3→62.5 (+15%) but not 5070Ti/QFN IQ3S. Main/Helper/Off roles shipped, not Nvidia+AMD across separate PCs.
- **NEW Strata #3551/#3553 OPEN** hybrid CUDA+HIP single-process source Linux same-host build (CUDA SM89 + HIP gfx1150, separate HIP-only gfx1030). Does not unite owner's independent RTX5070Ti and RX6800 systems; no exact mixed GPU performance or state. **NEW overlapping Strata Metal cache fixes #3536/#3541 DRAFT and alternative #3564 OPEN:** on M5Max128 IQ3S unused QSA K/V pool **6.37GiB @262K** freed, #3541 28.8K real session RAM park798MB/49ms resume41ms, disk file679MB save0.16s restore0.10s with byte-identical follow-up. Alternative #3564 M5Max128 512K ~12.1GiB freed and true session saved/restored within 0.2s, benchmark on older engine0.1.44.1, later source build only; **not additive**; #3565 OPEN opt-in server auto-parks sessions by *first user text hash heuristic*, risky for shared-first-message variants; no true independent long held B4/Apple7. **#3537 OPEN DRAFT** opt-in Swift1.5 IQ3_S Metal repack M5Max128 93–110 TG short, 1636–1731PP, 9/9 needle<=32K, author's SC117-compatible fine tune not exact official UkisAI and no M1/long xhigh.
- **NEW #3545 OPEN** gfx1151 approximate routed-expert cap on draft positions claims +10–24% TG by dropping low-weight tail experts; **changes speculative target forward** and may alter acceptance/outputs, so exclude from deterministic source-like verifier. **#3517 OPEN** true system-prefix root pin rather than old grid item0 (corrects root eviction under churn); **#3584 NEW (rebased #2351)** quant-safe LCP prefix splice on CUDA RTX3090 ~9.4K 16turn234.2→162.4s (-31%) exact replay0.2s; no cross-host. **#3580** batch8+16GB conversation cache on two RTX2080Ti Linux yields answer length collapse to2–4 tokens despite high cache hit; mandatory agent answer-length/quality per turn certification.
- **NEW TensorFold #1143/#1155 OPEN** ModelOpt FP4-Local GB10 SM121 prefill30.9K 25.74→22.60s, 4-lane MTP head code130.2→150.7 aggregate TG, no owner sm120 or M1 and no full-model quant. **No verified NEW QFN primary or dense27B target quant released within strict interval.** Known ISTA GSQ, Swift, Coder, Gyro, Mirai, NVIDIA QAD continue. **DwarfStar 1.1 beta2 exact M1Max64 Q2_0 530PP8K and IQ3_XXS35TG short are old Oct14 and previously discussed**, no new Apple7 upstream commit.

## 2026-10-20 17:41 EDT — Splash main gets SSD KV spilling and adaptive verification

Strict interval **2026-10-20 16:49:19–21:41:44 UTC**. Full primary receipts/status: `RESEARCH-WATCH-2026-10-20-1741.md`. All model/hardware targets and frozen verifier unchanged.

- **NEWLY MERGED Splash main #475–#481**, notably **#481 merged21:26Z**, brings runtime sparse-QFN **KV spilling to SSD**, intelligent memory admission, disk quota/write budgets and transparent progress/tier status. On **M5Pro64 Qwen3.8-Flash-Next Q2_0 256K**, spill saved **2.30–2.36GiB RAM**, decode **0.79–0.85×** resident speed (two runs). Simulated smaller 16GB budget could configure262K with139K resident, NOT verified full filled262K. **#480 merged** streamed long prefill with decode: M5Max36 QFN UD-IQ3_XXS actual **110K** competing input longest gap6.32→0.814s, cancel4.51→0.516s, mixed prefill671→809PP. **#484/#513/#524 merged** fix RAM-pressure replay loss and persistently dropped SSD restore chains, including 104,928-token history previously falling back to588s cold after process kill; high-value multiagent resilience gates. Most work originated Oct19 but its merge is NEW in this window. **Splash still latest tagged 1.3.2 Oct14**, Oct20 commits merged main only; not yet qualified M1Max64.
- **NEWLY MERGED Splash #487** greedy cost-aware sparse-MoE verify budget, default `--verify-rows auto`: M5Max36GB QFN Q2_0 **+13% B1/+23% B2/+38% B4** native agentic decode relative to fixed all rows, simulated16GB +55% B1. But **greedy outputs may differ across otherwise identical requests** because budget learns timing/acceptance history; sampled target distribution preserved by design; `--verify-rows all` restores fixed-width deterministic reference. Do not mix auto speed with frozen-verifier comparison or assume M1 multiagent outcome. **#495 merged** PLE streamed row cache default2GiB→512MiB reallocates RAM to experts (M6mini24GB QFN +16/+20/+35% decode at B1/B2/B4; M5Max36 +3/+3/+5%); no direct M1 user receipt.
- **NEW oMLX #4708/#4709/#4712 OPEN** implement fixes for previous watch's exact M1Max64 Claude Code + Splash system-hook prefix mutation and dropped prior reasoning: Splash declaration keeps later system messages at original position, forwards `preserve_thinking`, native engine safely inserts post-tool notes as user note rather than hoisting. M1Max test corpus **11 requests to ~41K**, model-independent exact token prefix and small Qwen3.5 0.8B full server **prefilled~147K→~50K**, summed request67.8→23.6sec (one run), not source QFN 128K performance. Three PRs **UNMERGED**, require token-SHA/actual tool output regression before discounting cache/agent TTFT.
- **NEW Strata #3509 OPEN DRAFT** shared expert arena reuse on 2×RX7900XTX 128GB host, 46.84GiB prefilled /dev/shm, skips 75–100sec recopy on next start, still45sec total start; restart/install QoL only, not decode/PP; source full build only v0.1.45, current compilation only. **UPDATE Strata #3060 OPEN** host RAM expert admission from stage buffers, 120 ShareGPT request replay RTX3060 12GB+32GB IQ2_XS, adaptive expert cache decode48.71→51.40TG and disk408→308GB, default suite gain within noise; no owner headless5070Ti64. **NEW #3485 issue** RTX5090 local unreleased SSD parked-conversation cache tier; ~1.1–1.7sec 32K restore vs6.6s cold, not same as merged Splash QFN SSD KV.
- **NEW Strata #3505** on single R9700: **178K** one agent ~75TG, two 178K clients **8–10TG end-to-end each** because fresh prefill serializes and batch verify windows collapse, underscores active-agent throughput vs single lane. **NEW #3493** user DeepSeekHarness 12/12 prompts34–100K zero prefix reuse, cause unisolated, reinforces rendered prompt and scheduler diagnosis, no direct engine blame. **NEW #3489** one RTX3080Ti Windows 165K chunk6400 crash/driver disappearance vs smaller chunk pass, precise safety repro not owner's hardware proof.
- **RECOVERED same-day M1Max32GPU64 oMLX community benchmark** `oQ2.7e-mtp` at 1K~24.9TG/197PP and4K~26TG/233PP/52.4–52.9GB peak; public Oct20 day only (no time, cannot establish strict window), distinct model/runtime from older dstar 44TG Q2_0/4K, so neither replaces the other nor justifies numeric adjustment. **KNOWN prior Strata #1748/#1887** NVIDIA-to-NVIDIA remote TCP layer splitting and peer checkpoint replay, not new and still no CUDA-to-Apple Metal state import. **No verified NEW full QFN primary quant or dense27B model quant** in strict scan.
- Operator default stays Swift1.5 GSQ-RCO IQ3_S quality-first on native Linux RTX5070Ti16+64GB DDR5; owner 2×M1Max64 TB4 and RX6800 gfx1030+32GB remains. **40TG@128K /400 coldPP dual M1 objective stays speculative**, no QA source/128K multiagent or default policy change.

## 2026-10-20 12:49 EDT — Metal DFlash2, exact M1Max cache correctness, greedy live MoE

Strict scan **2026-10-20 14:30:02–16:49:19 UTC**. Primary sources, exact PR status and hardware gates in `RESEARCH-WATCH-2026-10-20-1249.md`.

- **NEW Strata #3457 OPEN DRAFT** Metal `--dflash` replacing MTP, QFN five-layer HC-mean features and native/llama.cpp draft backend. On **M4Max64GB abliterated IQ3_S** with **target-specific fine-tuned** DFlash2 (not stock): cold **102K actual** decode MTP46.8 vs DFlash**50.5TG**, 102K cached follow-up44.4→45.1 (single samples); 29K50.0–50.4 vs51.0–51.7; six greedy probes/700 tokens identical. **Stock DFlash2 was slower than MTP** and fine-tune script not furnished. At larger 45–47GB expert arena the 64GB Mac pages/slows. No M1Max Apple7, 128K sustained, sampled reasoning, two Macs, 3–5 agents, or source QFN, so no target promotion.
- **NEW oMLX #4697/#4701 OPEN, precise owner-class M1Max64** but **Qwen3.6-35B-A3B on Splash**, Claude Code: late system/hook messages after tools are hoisted into leading system prompt, causing prompt hash to mutate and long cached-prefix loss. Reporter pair TTFT **28.3 vs484.3sec** with **62K vs20K cached** on ~64K requests, tokenizer reproduces prompt divergence; *not* a controlled runtime speed trial. Splash adapter also omits `preserve_thinking`, rewriting prior assistant reasoning between turns and making token count differ from served prompt. **Prioritize exact rendered-token prefix identity and correct preserved reasoning semantics before session KV/RAM/Relay claims.**
- **NEW Splash #507 OPEN** greedy-only opt-in live-prefix MoE verification on **M5Pro48GB Qwen3.6 sparse GGUF** not QFN or M1, with strict sampled/constrained fallback: native B1–B4 committed throughput **+6.2–7.1%**, one **9,641-token** coding HTTP decode**+6.5%**, matching hashes; short/mixed HTTP inconclusive. No full TTFT, long128K or M1Max proof, cannot extrapolate.
- **NEW Strata #3468 OPEN** community benchmark title says “RX6800 XTX” **ambiguous/nonstandard card name** while engine says only AMD Radeon16GB; host **46.9GB** RAM, Swift1.5 IQ3_XXS, context **262K configured**, actually fresh **4K344.5PP,16K430.7PP**, short decode32TG, last agent turn14.7K decode37.1TG with69.1% cached. No real 256K or owner RX6800 gfx1030+32GB proof/quality, cannot treat as exact GPU.
- **UPDATE existing OPEN Strata #2527/#2528/#2843** pipeline active rows, parked slots, cache-aware placement rebased for 0.2.1: **3×RTX A4000 16GB**, reused27,341 tokens in0.73–0.76sec vs10.4sec cold in alternating conversations, 200K *configured*; not physical prefix sharing or M1 simultaneous Metal. **NEW #3483** per-stream DMA fences fix page-locked expert buffer early-recycle byte corruption on AMD HIP; CUDA test and full engine A/B pending, opt-in only.
- **NEW #3476** HIP 256-expert Coder verify-window router on **R9700** +9.7% short/+9.2% at45K decode and identical output, CUDA unmeasured and RX6800 untested. **NEW #3475** different quant coding task on RX9070XT shows quality vs speed trade-offs, but not a controlled comparison. **NEW #3482** RDNA4-only WMMA Q4_KV prompt 100K **948→1,150PP**, **NOT** owner RDNA2 RX6800. **NEW #3465** one reproducible CUDA IQ3_S nonfinite-logit malformed URL/tool payload, **NEW #3470** 2×5060Ti later-stage free VRAM creep under repeated119K, both unmerged/reported issues, require long unattended error gates.
- No timestamp-verified fresh full general QFN or dense27B quant in this interval. Retain **Swift1.5 GSQ-RCO IQ3_S** provisional CUDA general model, specialist revised Coder and Mirai separate experiments, and **40TG@128K /400 coldPP** dualM1 experimental objectives. No numerical targets, planning confidence, frozen verifier, hardware or purchases changed.

## 2026-10-20 10:30 EDT — Coder revision, DFlash2 Q8 tuning, PARO and shared QSA

Strict interval: 2026-10-20 11:09:11–14:30:02 UTC. Full sources and dates: `RESEARCH-WATCH-2026-10-20-1030.md`.

- **RECOVERED OLDER improved Coder / NEW #3445:** ISTA-DASLab GSQ-RCO-Coder model card says October17 update; Strata PR identifies October19 first-shard revision `bba88856f8c3c0c9e40e45f82d05e228b814ac43`. Author-reported xhigh SWE-bench Verified **75.60→79.20**, LiveCodeBench v6 **86.28→87.43**; 29.6GB resident pruned transformer, unchanged 28.8GB disk-eligible PLE. Setup still pins earlier revision. **NEW issue #3448:** stale expert priority table matches only **2/12,288** pairs after RCO expert reindexing; learned heat can repair much of steady state. Specialized coding comparison only, Swift1.5 IQ3_S remains general baseline, no owner long-agent quality gate.
- **UPDATE #3322 OPEN DRAFT:** tuned Q8 DFlash2 draft (not target quant) RTX4070TiSUPER16 NVFP4 target at8K: short code **50.86 vs38.46 TG MTP (+32.2%)**, longer fixture **56.77 vs55.31 (+2.6%)**. With realistic prefill512 matched expert slots, Q8 decode51.95 vs MTP50.35 TG but complete request **7.762 vs7.755 seconds (TIE)**. The older forced short-read4096 distorted prompt timing. Compare Q8 and prior Q4 draft against MTP on real Swift target/task 128K and strict sampler parity; no numerical target change.
- **NEW #4685 OPEN:** oMLX batched DFlash2 ParoQuant 27B-PARO target matches ordinary greedy output on two 12-token prompts; no long agent, Mac M1 128K or throughput. **UPDATE #4679 MERGED** GGUF+Splash use in oMLX. **NEW #4687 OPEN** prevents benchmark tg1024 row mislabeling 21 generated tokens after EOS.
- **NEW #4682 OPEN DRAFT:** Qwen4_exp only immutable shared QSA prefix/private suffix. At B8 common4096-token prefix retained cache -70.6% but one-layer attention +37.5% latency, no model-level throughput qualification, **not FlashNext QFN or two physical M1 machines**. Candidate mechanism for true multiagent prefix sharing, no resident-count credit.
- **NEW #3426 OPEN:** 2×RX6900XT gfx1030 +128GB RAM measured actual119K QFN IQ3_S cold prompt ~1,893PP, 30K decode~66TG, two clients combined42.8TG, no quality tests. Does not transfer to one RX6800+32GB. **NEW #3422** RTX5060Ti16 WSL2 Swift IQ3_XXS pilot standard bench~1,333PP at16K and47TG, not owner5070Ti Linux. **NEW #3436** Windows RX7900XTX HIP bad start0/12 quality sanity despite high speed; require cold-boot correctness checks.
- No actual exact-owner 128K source-quality or numerical target-changing benchmarks. Provisional model, hardware, frozen verifier, dual-M1 40TG/400PP projections and other planning ladders remain unchanged.

## 2026-10-20 07:09 EDT — Mirai QNS support, Gyro Metal, shipped 0.2.1 and cluster admission

**Strict interval 2026-10-20 05:00:48 → 11:09:11 UTC**, details/classifications `RESEARCH-WATCH-2026-10-20-0709.md`.

- **NEW Strata #3384 OPEN DRAFT** QFN Mirai-S QNS variable 1.5–5-bit per-expert trellis (~2.4 expert BPW) model from **earlier Oct15 HF release** now loads on Strata 0.2.x CUDA/AVX2. The Mirai card claims 36.3GB routed experts, 42.3GB main model+2.1GB optional trellis backbone, 28.8/51.2GB PLE on SSD, >=64GB RAM. Teacher-forced KL **0.040 vs GSQ IQ2_XS 0.303** on 37,620 positions, 93.4% top1 to BF16, **not source-equivalent AA xhigh coding task** and not comparison to Swift IQ3_S. Source PR one/two RTX3090 32K shallow runs, no owner's 5070Ti16, M1 or128/262K. New low-bit *candidate*, not default or target change.
- **UPDATE #3299 OPEN** true Gyro-M TQ2_T trellis Metal kernels with Hadamard and correct embedded PLE file mapping; **M5Max128GB** vs IQ3_S: prose73–79 vs84TG, edit110 vs121TG, real coding task8.1 vs7.4min both passing. Two separate Gyro engines on same128GB Mac deliver1.28x aggregate work, **not two Macs or M1Max64**, no Gyro-S full checkpoint. #3231 Metal sequential cache still OPEN. No Apple7 performance or true B2/B4 inference credit.
- **NEW SHIPPED Strata v0.2.1 08:19:38Z** engine0.1.46 with native Linux CUDA13 and signed Mac app: headless CUDA default reserve **1536→512MiB (700 vision)**, explicit config preserved, MTP (~1GB) budgeted, Mac Metal vision M4 measured fast but ~1.2GB memory. Owner RTX5070Ti16 should perform same-machine source/intelligence A/B before updating; no measured target move. Standard-v1 34 fixed request benchmark shipped with draft protocol. FP4-Local converter dependency fix shipped, **RX6000 gfx1030 still not packaged**.
- **NEW #3416 OPEN** technically crucial correction to opt-in confidence-gated MTP: previous draft eligibility skews sampled target distribution; toy p(.5,.5), q(.875,.125) produced(.5625,.4375), corrected restores p. One RX7900XTX HIP 12-position logit gate matched target12/12 vs prior1/12, no quant benchmark/owner CUDA/Metal execution; importance: certification must verify probabilistic target equivalence and task result, not unqualified tokenizer hash. **NEW #3364** high-context 2×R9700 batch4 startup OOM when expert cache sizes before slots/MTP; owner long-agent admission must be conservative, but unusual 1M configured context not directly comparable.
- **NEW+MERGED oMLX #4678** GLM5.3/DS4.1 PP/TP cluster text and authenticated Thunderbolt staging, **only 2 ranks on one M3Ultra512GB inference**, second Mac 100MB file copy only; no 2 physical M1s TP/PP benchmark, QFN cluster or CUDA→Metal. **NEW oMLX #4679 OPEN** GGUF/Splash dense27B and NVFP4+FP8 model browser: M3Ultra512GB small smoke, not M1 quality/perf. **NEW+MERGED #4674** exact-row SSD Engram M5Max DS4.1 stock8K +5.9% PP, no M1 or QFN measurement. **NEW TensorFold #1113 DRAFT** EXL3 FlashNext dual5060Ti TP2/host BF16 KV/graphs (current 200Kx2 gates pending), not user's single16GB or new quant.
- **NEW #3381/#3382 OPEN** true gfx1030 doubleRX6900XT source opt-in QSA prefill -3.5% at31/119K and idle-decode CPU share for <2K follow-ups -21–31%; not owner separate **single RX6800 gfx1030/32GB**. Prior Q4 DFlash2 *draft* remains alternate speculative lane, not Mirai full model. No verified 3–5 simultaneously retained long agents, full CUDA→Metal QSA/GDN/PLE state, source-equivalent 262K solved coding task, or new numerical target support.
- **No changes** to frozen verifier, production checkpoint Swift1.5 GSQ-RCO IQ3_S provisional default, physical hardware, purchases or numerical dual-M1 Flash 40TG@128K/400PP planning goals and confidence tables.

## 2026-10-20 01:00 EDT — QFN DFlash2 Q4 draft; exact 5070Ti/AMD receipts; shared/disk KV admission gates

**Strict delta 2026-10-19 22:58:59 → 2026-10-20 05:00:48 UTC**. Full source receipts, status, quality limits in `RESEARCH-WATCH-2026-10-20-0100.md`.

- **NEW Strata #3322 OPEN/DRAFT:** CUDA experimental `incoai/Qwen3.8-Flash-Next-DFlash2` *0.6B drafter* supports BF16/Q8_0/Q5_0/Q4_0 draft backbones, protected 45 conv/norm/selector tensors, separate from target QFN quant. **RTX4070TiSUPER16, NVFP4 PTQ target (not Swift or QAD), short 8K window:** MTP floor0.5 four-task geomean44.04TG vs Q4 DFlash2 **44.10 (tie)**; code38.05→47.11 (+23.8%), 2425-token fixture55.19→43.52 (-21.1%). New same-day gating/attention fixes make code48.29 vs37.47 MTP (+28.9%) and 2425-token fixture49.39 vs51.24 MTP (-3.6%). Target-only 192/192 checked tokens identical for tested arms, but no 128K filled solved Pi, concurrent, Metal/HIP, exact owner, or full quality corpus. **Q4 draft is a coding-task experiment**, *not* new trained 180B checkpoint/default upgrade.
- **NEW #3353 exact RTX5070Ti16 community speeds** Windows DDR4-3600 Ryzen5700X, thinking off: IQ2_XS short105TG/16K2282PP (data Oct15), IQ3_XXS short66.8TG/16K1592PP (Oct20), Coder IQ1_M short48.1TG/16K1033PP (Oct15). **Not** matched xhigh quant-quality evidence, not source-like quality and no128/262K solved task; native DDR5 Linux model default remains Swift1.5 GSQ-RCO IQ3_S.
- **NEW #3329/#3343 OPEN, RX6000 gfx1030:** exact-family RX6900XT16 source-built Linux HIP `rx6900` package ran native tool+vision and one **48,453-token** UD-Q4_K_XL prompt **722PP** with128K configured; **not released package** (Arch build has new glibc floor). rocBLAS5.4 gfx1030 tuning table improves cached 268–395-token follow-up **1,851→1,635ms** on RX6900XT, long5–7K prompt~unchanged. Owner RX6800 gfx1030 physical and quality/128K trials **unrun**; RX6000 source HIP test priority improves, no transfer percentage.
- **NEW #3341 OPEN** on RTX4080S Strata disk parked-history mode `--conversation-cache-disk-mib`: a **1962-token 266MB snapshot** survived restart and reused prefix with 17 new tokens. Potential 3–5 *parked* contexts without RAM hostage, but no long 64/128/262K Mac or owner disk tests. **NEW #3351 OPEN / old #1614 rebased** shared **host KV chunk pool**, *not identical-prefix sharing*: 2×RTX3080 20GB ~256K lanes slot-move **3.5–5.2→0.36–0.5sec**, host free+3.2GiB, two-lane output25–38→59–62TG, exact owner's single5070Ti/64GB not measured. **NEW #3350** 2×RTX3080+62.7GiB RAM had21 unhandled OOM checkpoint exits in4h with two alternating 310K sessions; reducing cache slots3→1 stopped it over13 requests. **NEW #3321** 4×4090 long-agent 19GiB state ~11sec per-turn roundtrip despite 99.9998% token reuse: distinguish cached prompt % from wall-time. Hard admission + fail-safe and cache-byte accounting now higher priority than cosmetically high hit-rate.
- **NEW KVMem #160 OPEN DRAFT** CPU background preparation of host-KV zero fills reduced 44K cold TTFT14.59→13.13s author; final concurrency/session tests pending. **NEW TensorFold #1079/#1080 OPEN** RTX5090 27B CUDA DFlash2 75.6K PP first token144.5→26.9sec, short decode gains, PP numerical outputs changed in some tests; not owner 16GB performance. **NEW Splash #503 OPEN** B1 MoE live-row GEMV +2–3% on M5Pro **Apple10**, not owner's Apple7/M1Max.
- **RECOVERED OLDER** QUASAR-QAT full-decoder dense27B NVFP4 (Sep16), **19.7GB** trained weights and strong source-relative GPQA/RULER128K but weaker MRCR8, exceeds owner16GB VRAM: not an Oct20 new quant nor demonstrated host-offload agent. **NEW Strata #3328** one OrcaRouter NVFP4 PTQ expert-conversion run garbled despite file checks (285K ArrowLake no AVX512; NOT proof NVIDIA QAD fails). **NEW #3357** PLE-in-RAM check could wrongly evict higher-quality experts, reporter96GB 40→15–20TG before fix; owner64GB must measure actual expert/PLE/OS RAM. **NEW #3318** streaming same-build cold boots can diverge token outputs; pair with KL and agent task-quality rather than asserting universal byte exactness.
- **NO changes** to dual-M1 FlashNext **40TG@128K/400PP** experimental targets or confidence, dense27B target tables, frozen verifier, source code, checkpoint selection or purchases. Full CUDA→Metal QSA/GDN/PLE/MTP import, 3–5 simultaneous resident decoders, successful owner262K Pi still unproven.

## 2026-10-19 18:58 EDT — NVIDIA QAD quality/memory verdict, CUDA split session v3, Metal batching blocker

**Strict 2026-10-19 22:25:45 → 22:58:59 UTC; complete source provenance:** `RESEARCH-WATCH-2026-10-19-1858.md`. 18:25 EDT watch was already committed as `62d5bc3`; no rediscovery counted new.

- **NEW Strata #3286 OPEN** (22:44:58Z): multi-CUDA-GPU layer-split **session file v3** serializes each stage, validates compatible geometry, refuses incomplete checkpoints; tested 2×RTX5060Ti Windows and 2×A2 Linux. Independent 94K session ~**5.5s save / 3.7s restore after restart vs147s re-prefill**, but restored/fresh one-clause text delta, no multi-slot batch, HIP/Metal, hetero split or CUDA→Metal GDN/QSA/PLE import. It supersedes #2590 **closed unmerged**.
- **NEW #3284 OPEN** Metal batch request: same-Mac multiple simultaneous window rows **not implemented**; report points to code86 at first 2-sequence window and 17 missing paths, not directly retested on beta. #3231 alternating two-agent cache on unspecified128GB M-series (previous watch) is *sequential parking*, not 3–5 concurrent-decoding M1Max64 agents.
- **UPDATE #3282:** two 2080Ti22GB Turing card source 262K **configured**, but physical tests are short/4/16K; opt-in sm75 +5.3/+6.2% 16K PP, no owner sm120 transfer. **UPDATE #3252:** A100 sm80 beta regression 15K PP3056→2434 and one sand run TG104.9→71.2; beta regression must be checked per architecture, not generalized. gfx1151 HIP QSA #3163/#3164 now **closed unmerged**, no RX6800 gfx1030 gain.
- **NVIDIA new-to-review but older public release:** `Qwen3.8-Flash-Next-FP4-Local` **Oct05 FP4-QAD**, not the Aug31 plain-PTQ `Qwen3.8-Flash-Next-NVFP4`. Official BF16→QAD GPQA92.2→91.5, ToolEvalBench89.4→88.7 (same report, limited tasks); teacher logit/hidden and EOT/EOR distillation, co-refined n-gram/PLE, MXFP8 paths and NVFP4/MTP. **Not Swift1.5, not GSQ-RCO, and its trained PLE is not assumed interchangeable** with foreign table-only Q8 source #3280.
- **RECOVERED OLDER physical Strata NVFP4-QAD proof:** FP4-Local source conversion (rather than native NVIDIA vLLM): downloaded102GB, ~110GB prep disk, ~63GiB packed expert blobs plus26.8GiB 4-bit n-gram, ~80GB RAM for all experts to reside. ModelOpt MXFP8 attention/shared is turned to Q8_0/BF16 and MTP into Q2_0 for Strata; fidelity needs testing. On 72GB RTX PRO5000 +69GB host RAM, all GPU experts: **159TG chat median, 151TG agent-session, 4/16/32K PP3981/4813/4916**, **128K only configured**. 32GB GPU+64GB RAM same-day community SSD-backed 40–55K 60–78TG /43K PP1890, 200K configured, small BFCL; **not exact owner hardware and publication minute unverified**.
- **Owner CUDA5070Ti16+64GB DDR5:** no all-experts-in-RAM QAD fit with margin, must stage experts from SSD and profile real I/O; no exact 128K/262K source-like long agent benchmark. QAD remains **high-potential quant-training methodology and experimental checkpoint**, not promoted above Swift1.5 GSQ-RCO IQ3_S. RX6800 gfx1030 HIP QAD prompt unsupported by physical evidence; 2×M1Max64 have no trained FP4-QAD native Metal/Relay state path. Dense27B NInfer/AdaptiveKV vs KVMem/TierKV and true 3–5 agent sustained certification continue unchanged.
- **No numeric target, hardware purchase, model baseline, source code or frozen verifier changes**. Project 51 dual-M1 Flash40TG@128K/400PP remain hypotheses; same-model CUDA→Metal full committed handoff remains unproven.

## 2026-10-19 18:25 EDT — updated 2-agent Metal cache, Q8 PLE sidecar, LoRA, and Strata beta admission gates

**Strict delta: 2026-10-19 20:30:10 → 22:25:45 UTC**. Complete source classification `RESEARCH-WATCH-2026-10-19-1825.md`.

- **UPDATE Strata #3231 OPEN** four Metal checkpoint fixes now validate proper QSA tail/KV sizes and macOS available RAM. On *unspecified M-series128GB Mac*, 2 alternating agent histories A/B/A/B: 5.3K-token park45.9ms, restore4–10ms, next prompt17 new tokens211–224ms vs prior ~8s; temp0 cold/restore 106-token answer identical. Separate 61-request coding task95% reused, 7.4min. **Not owner's M1Max64 or 128K**, cache costs~82KB per token, ~37K agent3GiB, 3–5 histories residency unresolved. Previously logged #3231 partial fix at20:30; this is new updated evidence.
- **NEW Strata #3280 OPEN + #3278 new two3090 benchmark**: allow **foreign table-only Q8_0 PLE GGUF** alongside GSQ-RCO IQ3_S / UD-Q4_K_XL experts, SSD direct. Source 2×3090 121GiB Linux test Q8 PLE vs IQ4_NL own PLE speed within noise on UD-Q4, no convincing standalone **quality improvement** demonstrated, no single5070Ti16 admission; don't treat file-set compatibility as GGUF weight or state identity. High-priority paired coding-task quality hypothesis, *not* upgraded daily driver yet.
- **NEW submission, older code #3267 LoRA QFN CUDA**: GDN ssm_out + QSA attn_output adapters, request on/off and cache state identity, tested RTX5090, **no expert-MoE adapter or MTP training-quality gains**, no HIP/Metal. **#3281 reopens previous #3105 VRAM loans**: on 8GB SM75 geometry PP514→775, single serialized CUDA only, rejects batch/peer/HIP, so not owner agent concurrency speed promise.
- **NEW #3262 CPU topology**: Intel CoreUltra7 255H mobile LP-E misidentified and 15 vs9 pool workers ~40 vs60TG on gfx1100 eGPU. Owner **265F desktop lacks same LP-E tier**, profile actual pool count/affinity rather than applying number. **#3274** RTX3080Ti sm86 0.2beta some IQ3 gains but auto resident budget 4/4 OOM on IQ4_XS; no sm120 version jump supported.
- **RECOVERED OLDER #1075** think-loop detector in TensorFold on M5 Ultra with Qwen3.5-2B/DS-V4, not 27B QFN; **UPDATE #1076** helpful vision template error reporting. **NEW Splash #501** read-only /dashboard, no speed enhancement, stacked.
- **No source-backed full-context owner agents, M1 TB4 complete handoff, official NVIDIA QAD 5070Ti16 fit or RX6800 gfx1030 new complete 27B run. Numeric targets, code, frozen verifier unchanged.**



## 2026-10-19 16:30 EDT — Strata beta, Mac parked-agent restoration, 27B host snapshots, Flash multiagent verify

**Strict delta 2026-10-19 14:38:35 → 20:30:10 UTC**. Complete source/limitations: `RESEARCH-WATCH-2026-10-19-1630.md`.

- **NEW Strata #3231 OPEN** Metal checkpoint validation incorrectly rejects empty block positions; macOS RAM guard refuses all parking. **Apple Silicon 128GB** single-agent patch saved 616K/653K (~94%) across 37 turns and 6.5K followup15.9→0.2sec vs before 76/78 no-reuse, but two alternating agents and model output parity NOT tested. Highest-value Mac source candidate, not exact M1Max64 done.
- **NEW #3251/#3253 OPEN** CUDA/Linux session SAVE/RESTORE streams validated K/V through <=16MiB buffers, and lifts `--peer-device` refusal (experts only, not session state); 153K/2.58GB save1.57sec, restore2.68–2.79sec with >99.97% reuse and small RAM floor on RTX+2060S peer, not cross-host CUDA→Metal, layer split unsupported. Historical 198.8K3.05GiB restore3.4–3.5sec; no cold-vs-restored quality control. **#3185 OPEN** 21.7GiB RAM reclamation in *fully GPU-resident layer-split* blocks (3090+V100), not single5070Ti win.
- **NEW TensorFold #1069 OPEN** GB10 sm121 FlashNext MLX-derived4bit 4-agent MTP shared verification: four-stream aggregate code79.9→134, chat68.1→122.4, JSON82.6→140.3TG at512 tokens/stream; 10/10 batched per-lane rollback/window exact and SHA match, no owner CUDA sm120/Metal or actual independent agent success. **NEW MERGED KVMem #159** shared host/SSD backing now 1–8 requests, real SSD read/write tested eight-way **0.8B only**, not 27B concurrent fit. **NEW Splash #499 DRAFT** optional local Qwen27B DFlash2 draft fine-tune/export framework, 35 tests but zero real trained model/acceptance/throughput; #498 failure-probation cache retention OPEN M5Max only.
- **RECOVERED OLDER beta release 13:52Z** Strata v0.2.0-beta app+terminal+engine0.1.45.3, Linux CUDA13 AppImage and Mac DMG, CPU vision for <24GB, source model selection suggests Swift1.5 IQ3_S at64GB. **Crucial: no official RX6800 gfx1030 release package** (AMD Linux only RX7000/gfx11, RX9000/gfx12 and Strix Halo); source HIP remains necessary.
- **NEW beta caution:** #3215 Windows RTX5070 reserve overwritten 1536MiB, 80→50TG; #3237 Linux file tier page-cache misadmitted with6GiB free for63GiB SSD experts, manual unbuffered PP~180→~370 and TG~5→~19; #3204 dual HIP gfx1151+gfx1201 PP64K1710→1250, warm-off restores. #3252 A100 sm80 0.1.45 and beta regression. No claim owner RTX5070Ti16 Linux beta suffers these exact issues; test paired and memory floor.
- **NEW #3228** NVIDIA official FP4-Local Strata conversion dependency fix open; on RTX5090+RTX3070+96GB source reporter successfully prepared/served ~63.28GiB expert file, no owner64GB fit or QAD task proof. **#3200 OPEN** CUDA/HIP logprobs and allowed token IDs for reranking, **#3207 OPEN** `</think>` end controls that stop with empty reply, both Pi quality gates.
- **RECOVERED OLDER Infernix NInfer-derived** Windows RTX5090 +96GB on first-party NVFP4 dense27B shows author-vs-NInfer prefill1.57–1.76x and modest DFlash wins, FlashNext NVIDIA NVFP4 ran with RAM+SSD expert ngram; **not** direct RTX5070Ti16/64GB headless runnable benchmark; source self-acknowledges hobby/AI-assisted, engine/perf configuration differs. Source NInfer Ryan-gsq RTX5070Ti Swift27B 128K~92–98TG remains physically most relevant candidate.
- **Project 51 unchanged:** native headless Linux5070Ti16+64GB Swift1.5 QFN default; dense27B NInfer/KVMem/AdaptiveKV separate arms; dualM1Max64 physical dense27B oMLX DFlash2~24.2TG@133K baseline; RX6800 gfx1030 source HIP quality check; CUDA→Metal full state and3–5 long retained agents still not verified. Numerical targets, source code, hardware purchase and verifier unchanged.


## 2026-10-19 10:38 EDT — Volundr Engine1.3, adaptive QFN KV, Pi thinking and exact 5070Ti tool images, oMLX NVFP4

**Strict research delta 2026-10-19 11:13:49 → 14:38:35 UTC.** Full source classifications, hardware qualifications: `RESEARCH-WATCH-2026-10-19-1038.md`.

- **RECOVERED OLDER Volundr Agens Engine v1.3 released Oct19 09:19Z, missed in previous watch (strict cutoff11:13Z):** MTP+TP2/TP4 supported, vision+MTP enabled under 16GiB by scratch sharing, tested on 48GB GPU capped 16GiB, text MTP~237.6K context/images+MTP~217K (219K doc+images+follow-up), selective GPU KV residency only when budget fits. Previous physical 16GB card and sm120 tests still absent, 2.82bpw quality loss GPQA80.3→73.7 persists; one conversation 16gb. Research watch discusses as newly recovered release within wider Oct19 day; **strict timing note: the release commit at 09:19Z predates the 11:13Z previous cutoff; it was missed then, not created inside this watch interval**.
- **NEW #3168 OPEN 13:37Z** Strata `STRATA_KV_RING_ADAPT` per-run QFN depth on gfx1100 RX7900XTX: decode at1K130.8→130.6,32K74.2→83.8(+12.9%),128K77→81.9(+6.4%). Pre-fill unchanged; `generate` only, `serve` must be separately wired; source #3166 shows naive bigger ring at1K causes −40% MTP. No exact RX6800 gfx1030 or RTX5070Ti.
- **NEW #3167 13:17Z** Strata recognizes Pi thinking budget field aliases (thinking_token_budget, thinking_budget, thinking_budget_tokens); prior silent ignore distorts quality/latency. Mock-only 341 server tests, no physical GPU.
- **NEW #3171/#3174 14:34/14:37Z** Strata elastic vision tool-image bug/fix reported **on physical RTX5070Ti16 Windows**: tool-returned screenshot fails 400 due unloaded encoder; opt-in vision elastic causes bug, disabling elastic prevents; author-tested two-line fix OPEN. Add literal screenshot after Read/MCP to Pi+Playwright tests on owner native headless.
- **NEW+MERGED #4661 oMLX 13:06Z** NVIDIA ModelOpt NVFP4 scale loader and MTP expert mapping **GLM5.3-Flash-FP4-Local MLX repack** on **M5 Ultra256GB (~174.33GiB active)**, not Qwen FlashNext-FP4-Local on user's M1Max64. No unsupported QAD speed claim or instant fit.
- **NEW oMLX #4663 OPEN 14:00Z** opt-in unload competing non-pinned local Mac models on structured memory-attributed rank activation failure; isn't resident-agent proof or speed win.
- **NEW #3163/#3164** gfx1151 AMD WMMA selection scorer whole-engine +~1.8–1.9% not gfx1030; **NEW #3169** dual3090 262K configured but short-agent benchmark only, no quality; **NEW #3173** dual gfx906 MI50 1.6K decode49.2→66.9 with pipeline2, **not single RX6800 or active128K**, engine0.1.43.1.
- **No qualifying exact owner Linux 128/262K solved agent, 3–5 simultaneously retained contexts, dual M1 40TG@128K/400PP, complete QSA/GDN/PLE CUDA→Metal import, or new hardware-buy case. Swift1.5 GSQ-RCO IQ3_S primary and frozen numerical targets/verifier unchanged**.


## 2026-10-19 07:13 EDT — KVMem DFlash2 merged, Mac compact KV, deterministic replay

**Strict 2026-10-19 06:33:02 → 11:13:49 UTC.** Complete receipts and limitations in `RESEARCH-WATCH-2026-10-19-0713.md`.

- **NEW MERGED KVMem #154/#155/#157:** native llama.cpp DFlash2 shared draft up to4 lanes, but full 27B all-GPU C4 still exceeds5060Ti16; RTX5060Ti 58K recall transfer4.015→2.667s but request101.367→99.829s, 1–1.5% whole-request benefit; C8 API newly allows8 but hardware trials only with tiny synthetic fixture, not 27B eight agents. Packaged NInfer0.18 binaries do not automatically include these commits.
- **NEW oMLX #4659 OPEN:** Affine4/8 attention KV for dense27B oQ4e; at32K full-attention memory BF16 2.00GiB→0.52/1.02GiB; M3Ultra decode28.7→25.7/26.1TG and M5Max26.1→25.5/25.6. Not physical M1Max64 and no 128K coding agent correctness. M1 memory budget prospect, not speed win.
- **NEW Splash #497 OPEN:** deterministic batch/prefix/prefill identity M5Max FlashNext 48/48 tested short greedy answers across modes vs default17–22/48 warm/concurrent; limited dense QSA, no sparse/full-context or M1 parity. #496 M5Max per-lane adaptive MTP depth +14% 4-lane short aggregate, unmerged and not M1.
- **NEW Strata #3146 OPEN** RX6700XT gfx1031 coerced to gfx1030 ROCm7.1.1 Swift1.5 IQ3_S FP16 prompt path 1.76–1.99x PP with no exact token/agent quality parity; owner RX6800 gfx1030 direct chip untested, #3145 gfx1031 fix not needed on native gfx1030. #3137 opt-in Swift Mac setup M5Max tested, no performance. MCP #3135/#3141/#3139 tool routing/retry/transport corrections OPEN; #3140 post-capture VRAM reserves need true final floor.
- **NEW TensorFold #1061 OPEN** two M3Ultra256GB/TB5 DeepSeekV4.1 TP2 with 121 TCP collectives per forward slows to 2.78 vs 4.06 decode forwards/s TP1 (exact outputs). Negative for naive M1 TB4 token-level cross-host parallelism, not CUDA→Metal state-transfer success. #1062 Flash CUDA structured tools/schema GB10 passed6/6 cases plus24 concurrent checks, not sm120 or Metal tested.
- **RECOVERED OLDER NInfer dense27B** Ryan-gsq RTX5070Ti16 Windows Swift S actual128K prompt ~91.9–97.8TG PP1356, 177MiB free; toddballinger RTX5080 16 v1.5 released Sep28 at118001 prompt 1374PP/112.2TG with full131K Q4 KV, not exact owner5070Ti16 Linux. No supported single 16GB QFN NInfer deployment better than Strata.
- **Project51 remains:** Native headless Linux 5070Ti16/64GB Swift1.5 QFN default; separate dense27B KVMem/AdaptiveKV/NInfer trials. M1Max64×2 dense27B oMLX #4496 real~24.2TG@133K, RX6800 gfx1030 physical source-quality gate, 3–5 held long sessions and TB4 committed-state import still unverified. No numerical target, hardware purchase, experiments or verifier changes.



## 2026-10-19 02:33 EDT — 27B RAM-backed KV: full streaming versus retrieval, recovered older

**Strict delta:** 2026-10-19 06:17:35 → 06:33:02 UTC. Full method/source receipts in `RESEARCH-WATCH-2026-10-19-0233.md`. **All sources RECOVERED OLDER (Sept/early October), not new releases.**

- **Adaptive KV Streaming V2** (RaymondHuang) exact **RTX5070Ti16** chip, Qwen3.8-27B UD-IQ4_XS + Q8K/Q4V, all attention KV in CPU pinned RAM with GPU staging ring; at128Ki stock UVM unmanaged2.48TG→V2 target-only26.15TG, V2 MTP3 ~59.7TG; at256Ki target9.60/MTP3 22.27/DFlash7 21.80TG (256 generated-token corpus), not long solved agent or owner source quant. **Full history still attended**, unlike KVMem. Single CUDA GPU/request, not ROCm or Relay.
- **KVMem** original llama.cpp #28894 + arXiv2609.04852, current canonical `kvmem/kvmem`: host/RAM+optional SSD original KV history, query-select ~32–36K GPU visible blocks. Author5060Ti16+32GB with IQ3_S/IQ4_XS 33 simulated tool-turn trace262,058 token decode30/33TG, host11–13GB; selected32K benchmark LongMem85.6 vs86.6 full, AgentLong60.9 vs59.5. Independent arczhi physical 261,699 needle56.8TG repetitive100% MTP acceptance; separate real agent100/100 in482s context<=54K, median50.3TG. Oct13 NInfer0.18 GSQ-RCO IQ3_S author33 simulated turns261,522 total53.24TG, **not protected task correctness**. Older ROCm Beta2 doesn't prove RX6800 gfx1030.
- **TierKV** independent 5060Ti real coding-agent same-task success100/100 in398s, median62.1TG/72 tests at **65K configured**; separate **262K no-spec** 22.70TG/680PP. SSD stores snapshots, not per-token entire KV streaming.
- **Decision:** owner 5070Ti16+64GB native headless Linux should compare full-history Adaptive V2 with query-selected KVMem/TierKV at64/128/200/262K, realized agent completion per wall, cache/resume fidelity and format/quality. RX6800 HIP end-to-end, M1 Metal memory tier and CUDA→Metal complete context handoff remain unproven. Performance targets/verifier unchanged.



## 2026-10-19 02:17 EDT — Volundr v1/Agens Engine 16GiB, RX6800-as-CUDA-helper proposal, Mac and cache gates

**Strict research delta 2026-10-18 21:44:52 → 2026-10-19 06:17:35 UTC.** Complete dated watch `RESEARCH-WATCH-2026-10-19-0217.md`. User X link `chinese_xu/status/2111779660745060733` **text inaccessible**; ID dates to Oct18 11:21Z before prior cutoff. **No claim about post content, screenshot needed**.

- **RECOVERED OLDER (Oct18 before cutoff) major candidate Agens Volundr 32B v1** (Blockway) + **MIT Agens Engine CUDA**: 72-layer dense hybrid (54 KDA recurrent,17 BCSA bounded sparse,1 global attention), Engram and 4-stream mHC, **different checkpoint/architecture from Qwen3.8-27B/FlashNext**. v1 author 50 SWE subset27/50 vs Qwen29/50, competition coding/math better but GPQA and agents worse; Preview36/50 loop→v1 base0/50 according to author, not small quant. **Engine16GB mixed2/3/4bit ~2.82bpw** measured on **48GB sm89 GPU capped16GiB** with ~11.2GB GPU compute, ~7GB CPU lookup, up to24GB host KV, ~15.5GiB peak and filled239K; short greedy code129TG, after219K code93TG, short agent150/after219K83; 219K TTFT ~148s. **Quality penalty:** 16GB GPQA73.7 vs bf16 v1 80.3, 4/13 long thinking never finishes (110K document). **Only 1 conversation** on 16gb mode and vendor no physical5070Ti16/SM120 run. Keep Swift1.5 IQ3_S owner Linux default, Volundr experimental, not an automatic Relay replacement and no M1/RX6800 backend. **NEW as of Oct19 04:43/04:57Z Engine1.1.1/1.2.0** guard and MTP additions: with MTP vendor short chat108/code140.7/agent155, after219K code103; shrinks planned 16GB context to~237.6K. Independent same-task quality not supplied.
- **NEW #3127 OPEN ISSUE only**, same-PC CUDA primary+HIP expert-helper prototype, physical RTX5060Ti16 +RX9060XT16+32GB Linux; IQ3_XXS memory-starved decode14–31→63–74TG, Coder47–54→71–98, with exclusive RAM offloading prefill sometimes slower; no RTX-only IQ3_S full256K completion. **User RX6800 gfx1030 is a separate PC**, so memfd cannot span it; mixed-vendor PCIe helper is **not usable across their present LAN** without moving physical GPU/new network protocol. No upstream merge, heavy compatibility restrictions, and unreviewed assistant-built C++.
- **NEW #3120** Windows RTX5070Ti16+63.5GiB/CoreUltra7 270K Plus QFN original IQ3_S 94.5TG short/PP32K3500, quant-vs-Q8 agreement87.51%/KL0.142, 262K *configured not long solved*. Not same CPU/model/version as user's Intel Ultra7 265F Linux Swift1.5; don't transfer speeds/quality.
- **NEW #3119** 0.1.45 greedy `temperature:0` should skip implicit model-card presence penalty; author demonstrates MTP wakes on V100 Qwen3.6 at short prompts but loses performance16K+, exact user's Flash untested. **NEW #3115** 4×4090/566GB glibc mmap threshold + v0.1.45 cache segment sizing drained125→20 parked conversations, 1529 admission evictions, refills90–126s; reinforces exact Linux64GB RAM-memory release; #3121 snapshot-no-fill OPEN not soak-tested.
- **NEW TensorFold #1055 M1Max** 4.8–14.2% single large simd_qmm_bits kernel speed improvement, bitwise control, no real model TG/PP. **NEW oMLX #4658 M3Ultra DS-V4.1-Flash** 20.9→34.3TG single and19.4→68.6 aggregate4, token-exact MTP, PP unchanged; not M1 target or DS4 performance proof.
- **NEW Splash #481 SSD KV tier** on M5Pro64 sparse Flash256K uses~2.3GiB less RAM at0.79–0.85x resident decode; #484 keeps agent replay checkpoints Mac mini M6 under RAM pressure (99s vs307s), #495 PLE auto512MiB vs2GiB gives M6 multi-lane+16–35% and M5Max+3–5%, neither tested on owner M1Max64, all stacked OPEN. **NEW #483** Splash 1.3.2 cached-vs-cold identical greedy prompts can produce different text on M4Pro64, correctness blocker until parity.
- **No physical owner 262K full solved agent, 3–5 reliably resident agents, dual M1 TB4 Flash40TG/400PP, cross-architecture state import, or numerical target confidence move. Verifier, performance targets and experiments unchanged**.



## 2026-10-18 17:44 EDT — retracted 5080 benchmark, exact M1 tuning, CUDA Flash prefill and multi-agent safety

**Strict delta 2026-10-18 18:56:22 → 21:44:52 UTC**; full receipt and new/older classification in `RESEARCH-WATCH-2026-10-18-1744.md`.

- **CRITICAL CORRECTION #3068**: Prior Oct18 RTX5080 UD-IQ4_XS / FP8 PLE 72.9TG chat /69.7TG agent / anecdotal HC_Q8 gain **RETRACTED at 20:08:50Z**, CLOSED unmerged. Peak-window result not sustained; **remove from reliable speed comparisons and target support**. Previous watch remains historical audit.
- **NEW TensorFold #1046 OPEN** single GB10 FlashNext **MLX-derived affine 4-bit** (not NVIDIA QAD FP4-Local): 32K27.83→16.71s,64K56.66→32.81,128K121.71→68.81 cold prefill, **1.67–1.77x**, hashes unchanged; decode unchanged, **no 5070Ti or Metal measured**.
- **NEW exact M1Max64 #3100 OPEN** Strata *streamed* FlashNext with 12,943/24,576 ranked experts in arena, skips0/7/10, k8v4 KV and prompt chunks2048/4096 all ~neutral; **~21TG and245–276PP @160/35.8K**, no128K success; earlier exact #3067 resident Q2_0 35.1, resident XXS32.0 and streamed IQ3S23.1TG at<=32K separate source.
- **RECOVERED older than previous cutoff #3090 (created18:42Z)** Strata pins first16,384 grid checkpoint, not true >16K system-prompt root. Reporter 7/7 returns reread76–119K (21–35s); `--prompt-cache-spread` fixes some turn starts but not root identity. **#3088 older** saved-session file fingerprint first/last1MiB may miss same-size in-place expert edits; use immutable content hashes before restoring KV/GDN.
- **NEW #3095 two RX6900XT gfx1030** solo pipeline-window with batch slots decode62.4→71.5TG (+14.2% paired production), but newcomer may stall/migrate existing solo and two-active not measured. **NEW #3103** split-batch MTP concurrent prefill +1–4% PP but lowers draft acceptance ~2pp and 4K/32K decode~3%; CUDA stream-k untested. **NEW #3102** gfx1201 QSA/ MMVQ bitwise optimize, no physical owner's RX6800 gfx1030. No additive performance assumptions.
- **SAME-DAY RECOVERED SparkBench** official NVIDIA **QAD FP4-Local** on GB10 TensorFold fixed-depth PBM measured **45.4TG@4K→22.6@50K→13.8@100K**; different protocol from MiaAI short prompt and 132.7TG five-way aggregate. **NEW MiaAI #71** opt-in concurrent sliced prefill on locally patched GB10 poisons CUDA (all requests500, /health says OK), requires real inference health canary; no stock engine reproduction. **UPDATE #1045** persisted drafted/accepted and rounds per attempt; critical verification against "spec is enabled" false confidence.
- **NEW #3105** CUDA prefill elastic VRAM loan supports only *solo unbatched one GPU*, larger prompt geometry on8GB SM75; old SM89 @36/72K PP ≤2.4% end-to-end and confounded; **not owner 5070Ti 3–5-agent path**.
- Swift1.5 IQ3_S source/default for native headless 5070Ti16+64GB unchanged; NVIDIA QAD GB10 true serving needs81GiB loaded and not fit owner; Terminal-RSI27B author code/model still "soon". **No complete owner262K solved Pi, 3–5 resident agents, M1×2 TB4 128K40TG/400PP, complete CUDA→Metal context/state transfer. Numerical targets, code, frozen verifier and source models unchanged**.


## 2026-10-18 14:56 EDT — QAD FP4 now served on GB10; exact M1 Max64 Flash quant report

**Strict cutoff:** 2026-10-18 13:24:10 → 18:56:22 UTC. Full evidence and limitations: `RESEARCH-WATCH-2026-10-18-1456.md`.

- **NVIDIA FP4-Local QAD now demonstrably served** in MiaAI-Lab's patched TensorFold Zig CUDA engine on one DGX Spark128GB. Author reports all 512 routed experts, FP8 KV, PLE streaming, 1–5 streams, prose 46–55 TG solo /132.7 aggregate TG five, prefill ~2,665 at4K and~2,197 at131K, 194.7K needle. Loaded model **~81GiB** (~85GiB idle machine) and 108GiB startup headroom make this **not a fit** for owner RTX5070Ti16+64GB native headless Linux. TensorFold #1042 is docs-only OPEN; original NVIDIA vendor quality numbers still not independent source-like code quality.
- **Exact M1Max64 Strata #3067 OPEN:** FlashNext Q2_0/ IQ3_XXS/ IQ3_S short-chat 35.1/32.0/23.1TG; 16K PP380/320/290. First two **resident**, IQ3S **streamed**; 6/6 short needles and context32K **only**. No 128K M1×2 Relay throughput or full quality proof.
- **RTX5080 16GB #3068** native Linux UD-IQ4_XS with HC_Q8+FP8 PLE 72.9TG short/69.7 agent and variable PP, not Swift1.5 source proof. Two NVIDIA cards after calibration #3076 show 45.2→80.4TG but change multiple knobs and lack interleaved quality control. **RX6800 gfx1030** still lacks exact physical acceptance of #3064 GDN HIP optimization (primarily gfx1201 receipt).
- **Agent correctness:** oMLX #4654 OPEN reproduces premature XML tool envelope end when literal closing tags appear in file-content parameters. MiaAI-Lab #70 OPEN on GB10 seven-image re-sent prompt caches 19,581/19,588 tokens, TTFT9.13→0.20s; standalone older #69 alternative structured grammar patch tests 86→88 tool score, both patches name slot0016 and aren't jointly merged. Terminal-RSI code/model still 'soon'.
- **No target ladder changes.** Pin Swift1.5 IQ3_S on exact owner headless5070+64GB; physical multiagent 262K, M1×2 40TG@128K/400PP, and state-safe CUDA→Metal QSA/GDN/PLE transfer still unverified. Research docs only.



## 2026-10-18 09:24 EDT — Terminal-RSI Qwen3.8-27B post-training, NVIDIA mixed FP4, M1 exact failure gates

**Strict watch:** 2026-10-18 00:40:26 → **2026-10-18 13:24:10 UTC**; complete source+limitations in `RESEARCH-WATCH-2026-10-18-0924.md`.

- **RECOVERED OLDER 2026-10-15 Terminal-RSI paper [arXiv 2610.22192]** is **posttraining Qwen3.8-27B**, not a QFN quant or runtime: actor-only verified Recursive Self-Rewrite (RSR1/2), inherited-critic Recursive Policy-Refine (RPR1/2), turn-boundary observation-skip GAE construction, FDR vs SPR calibrated *terminal success over checks* (FDR failures held50.09% reward vs SPR fixed-trajectory rescoring28.72%). Four-suite [TB4,TB2.1,TB3,TBHard] base0/51.7/0/31→final19.84/86.52/16.95/79, four-suite mean20.68→50.58; LHTB only5/46 strictly solved, SWR1006%. **Causality not isolated**, 3 eval repeats not independent train seeds, eval **96K input limit / summary at32K** despite 262K capacity. **Authors show "Code soon" / "Model soon"** (not released) at jyyang26.github.io/terminal-rsi; cannot replace today's local dense27B model or forecast quality/speed. Action: clean-harness verified runbook/replay audit, strict completion and tasks/hour score, reason-preserving tool/KV restoration tests; future checkpoint watch and on-release M1 oQ4e quality gate.
- **NVIDIA QAD FP4-Local ecosystem #1021/#1023/#1022 NEW OPEN:** TensorFold adds **GLM FP4-Local** compressed-scale host parser `csf_32x2_v1` and ModelOpt per-module MIXED_PRECISION recipe parser (NVFP4/W4A16/MXFP8/FP8_PB_WO), plus source admission count for nested safetensor shards explicitly including NVIDIA **Qwen FlashNext FP4-Local**. Parsers **aren't hooked into inference**, host-only tests; Qwen slab `csf` is a separate older codec. No actual 5070Ti16/64GB NVIDIA QAD runtime or partial quality proof. #3023 community **different** GPTQ NVFP4 Strata model slower under official 0.1.45 on RTX5090/192GB due kernel coverage; no conflation.
- **M1 Max64 exact hardware Strata #3030 NEW OPEN:** Metal prefill borrow/arena bug causes >64 token prompt process abort; M1Max64 patch accepts 4.6K/10.8K prompts at85–180 PP +7–9TG on 8GB arena, uncontrolled default ~220PP/20TG with **256K configured**. This is a *correctness rescue*, not evidence for oMLX #4496 24.2TG133K gains or fully resident262K. **#3006** M5Max Strata Metal 0.1.45 silently greedy for all sampling/seed/logit_bias changes, meaning a sampler/quality benchmark without porting fix is invalid.
- **oMLX #4648 NEW OPEN** Lightning MTP depth controller falsely parks useful Qwen Flash speculation on M5Max128, adaptive max3 variable64–93TG and fixed1 reportedly steadier87–98 in preliminary sessions; controlled interleaves vary. MTP **is not DFlash width**, no M1 physical numbers. Test controllers with acceptance/park/latency and samples under M1.
- **Other new**: RTX5090 +94GB #3020 physically filled511K YaRN but **fails full-window checkpoint parking** and gains from speculative acceptance vanish after long process; 64GB owner requirement stricter. #3027 disk snapshot requested but not delivered by Strata, #3042 503 denied batch incorrectly counted in success metrics (proposed fix), mlx-vlm #2548 rotating position/cache correctness without full model testing; TensorFold HIP cancel #1028 gfx1151 reduces subsequent request wait but isn't owner gfx1030.
- Swift1.5 IQ3_S low on owner's RTX5070Ti16+64GB **native headless Linux** remains baseline; no direct 262K finished multi-turn agent or 3–5 full resident agents, no demonstrated dualM1 Flash 40TG@128K/400PP, no mixed 3bit DFlash verifier, no complete CUDA→Metal QSA/GDN/PLE safe frontier. **No numerical target or code change.**



## 2026-10-17 20:40 EDT — NVIDIA QAD FP4-Local, consumer NVFP4-GPTQ, agent result ordering / cache resilience

**Strict research delta 2026-10-17 19:05:57 → 2026-10-18 00:40:26 UTC.** Complete source and negative gates `RESEARCH-WATCH-2026-10-17-2040.md`.

- **RECOVERED OLDER official NVIDIA `Qwen3.8-Flash-Next-FP4-Local`** released **Oct5**, discussed Oct15, *not* new Oct17: QAD NVFP4 routed experts, MXFP8 attention and vision parts, jointly refined n-gram table/MTP, 2,500+1,500 distillation updates with BF16 teacher and EOT/EOS losses. ~96GiB model; NVIDIA reports GPQA Diamond92.2 BF16→91.5, ToolEvalBench89.4→88.7. Tested RTX PRO6000 Blackwell96GB/DGX Spark with customized vLLM and losslessly compressed FP4 scales not yet supported by vanilla engine. **Blackwell 5070Ti ISA compatible but 16GB VRAM+64GB RAM owner memory inadequate for checkpoint natively**, no certified Strata/MLX conversion, source-like Swift1.5 comparison absent. **Do not conflate** prior non-QAD NVIDIA NVFP4 (133GB Aug31) or Maximilian community GPTQ Strata.
- **NEW Strata #2956 exact 16GB GPU, not owner RAM:** community `Maximilian228/Qwen3.8-Flash-Next-NVFP4-GPTQ-Strata` on RTX5060Ti16 + **96GB** Windows ~26.1TG normal /635 PP32K, 3/3 needles @~32/128/261/518K with 520K TTFT862s, short agent suite68.8% reuse, **no solved tasks or long resumed agent proof**. Author says model63.3GiB + KV3.38GiB; hard64GB owner RAM admission not demonstrated. Faster same pack RTX5090 +128GB #2964 adaptive-fetch2 151.9→159.2TG and #2963 sliced pin fallback 32K9.93→6.74s are unmerged, different computer/Windows, not QAD benefit.
- **NEW #2995 direct *2×* RTX5070Ti 16GB** opt-in peer prefill GPU expert scaling for GPTQ NVFP4 pack: ~4K cold **2718PP** on scaled host sums vs P2P1383; corrected missing expert scaling/NaN past20K; unmerged **not single5070 performance**. Source file signed at2026-10-18 00:27:29Z, within strict cutoff.
- **NEW #2952** simultaneous tool-call result order may differ from call order: missing Chat Completions `tool_call_id` causes tool A/B responses to pair incorrectly. Unmerged Python-only remedy with tests. Add multi-tool same-function/out-of-order corpus to Pi auditing.
- **NEW #2962** Strata RAM-pressure sweeper plus malloc_trim makes evicted snapshots actually release memory on Linux under glibc conditions; synthetic RTX5090+128GB memory pressure loses oldest two sessions by design while newest restores in133ms. **Not guarantee 3–5 resident agents**; pair #2934 allocator +#2930 prefix rotation +#2923 restore skips and disk snapshot tests.
- **NEW #2989/#2985** hardware-separated multi-GPU concurrency: screenshot-prep stall 6→0.1s and 4×3090 pipelined MTP aggregate code203→270TG; both require layered systems and are not owner one5070/dual-M1 forecasts.
- **NEW #2960** Windows RX7900XTX HIP KV-streaming bug: 2/10 starts have zero block reads and wrong >=resident long prompt despite normal prefill, author all-resident 6/6 passes. Demand nonzero stream-read/per-hop correctness on owner RX6800 (different gfx generation) before context certification.
- **NEW Splash #469/#470** M5Pro64GB on stacked FlashNext YaRN ×4 reaches 450K 7/7 needles, 796–908PP step rates with SSD-streamed experts and PLE; **not physical M1Max64, not validated 1M, not merged**. Apple7 exact fit and tool-quality gates remain.
- Source Swift1.5 IQ3_S low remains first daily driver on one RTX5070Ti16+64GB native headless Linux, Swift Q2_0 fast alternate. NVIDIA QAD FP4-Local an exciting **future quant-quality reference**, not a runnable drop-in for current owner64GB. No new 262K full solved Pi corpus, one-M1 mixed3bit DFlash133K >24.2TG, two-M1 TB4 40TG/400PP, or state-safe CUDA→Metal Relay. **No numerical targets or verifier/code touched**.



## 2026-10-17 15:05 EDT — exact RX6800 K16V8, headless-Linux cache hazards, oMLX queue fix

**Strict delta 2026-10-17 16:08:29 → 19:05:57 UTC.** Source-qualified detail `RESEARCH-WATCH-2026-10-17-1505.md`.

- **RX6800 gfx1030 exact device #2941 NEW OPEN:** FP16-key/INT8-value KV ("k16v8") on 13K IQ3_S yields 917.9PP/34.48TG vs int8 919.2/32.15, author explicitly says within run/draft noise. At96K/12QSA memory 1.71GiB host vs1.16GiB int8, VRAM32K-cell610 vs415MB (+195MB), possible expert-residency trade. One SVG output 37K(int8)/29K(k16v8)/25K(fp16) is **not validated task-quality benefit**; no >96K/owner 32GB long soak. Do not promote default before correctness/quality A/B and #2788 opt-in HIP async-copy stability gate.
- **Linux 64GB parked-session bug #2934 NEW:** glibc dynamic mmap threshold keeps freed 16MiB conversation blocks inside process heap; engine evicts several conversations yet `MemAvailable` gate refuses parking, causing 214K re-prefill90s vs11s. Proposed `GLIBC_TUNABLES=glibc.malloc.mmap_threshold=4194304` (or malloc_trim #2253) may help but PP penalty2–9%, hardware/OS-specific. **#2930** separate boundary checkpoint rotated from prompt chain => superseded SUB copy unrecognized, MAIN dropped, Pi return 82K cold re-prefill. Prior #2923 RAM pressure is a third scenario. Exact native-headless Linux state-retention testing is high priority.
- **Strata 0.1.45 quality gate #2940 NEW:** instruct `presence_penalty=1.5` unexpectedly applies to non-thinking and even temp0 unless explicitly overridden, measured ~25% slower on different 4×AMD setup; fixing config restores speed. #2936 separate sm86/RTX3090 Linux source-level ~20–27% decode regression persists with compiler/MMQ/CPU pool matched; #2932 gfx906 12/12 cross-version greedy mismatch. Avoid extrapolation to owner sm120, but require server + engine A/B and exact effective sampling state before 0.1.45 promotion.
- **oMLX #4637 NEW MERGED** routes per-engine MLX streams through shared Metal command queue; M3Ultra512GB 7 models/14 requests: 5 resets/24 errors in75min before vs0/0 in151min, nominal ~1.2% two-engine synthetic slowdown; **not M1Max physical evidence** nor VLM external drafter coverage; relevant for two concurrently busy M1 agents/models.
- **Splash #449–#468 NEW OPEN 20-PR stack** is a reviewable refactoring of *previous* #447 FlashNext model and #448 MTP work, not 20 shipped upgrades. #449 full-vocab logit/KL oracle; #467 teacher-forced same GGUF vs llama.cpp 1–32K top1 ~94.6–97.3% and mean KL0.0034–0.0115 depending quant/depth, not bit-identical; #468 SSD PLE row-memory for 36GB M5, not M1Max64 evidence. One-M1 family7 source quality and QSA/GDN state still unproved.
- **TensorFold #1005 NEW OPEN on M5Ultra256GB** physical 1,032,827 prompt needle, TTFT417s, YaRN×4 1M, 203GiB wired, no 1M task-quality; dual-Mac pair expressly refuses >262K, owner M1Max64 not applicable. No target move.
- **RX7900XTX +64GB Windows #2933 NEW** IQ2_XS/Coder 255K filled3.7/3.2min, HumanEval81/82 vs82/82; page-file commit ceiling fixes are Windows-specific. **Mac Metal #2931 NEW OPEN** loader for unusual HC quant types on M2Max96GB prevents NaN/invalid vocab and missing GEMV, not source-grade M1 speed.
- No new Gyro Signal single checkpoint, exact Lenovo sm120 owner 262K long Pi, one-M1 mixed3bit at24.2TG133K, or M1×2 Relay complete-state handoff. **Numerical targets, weights, frozen verifier and experiment code unchanged.**



## 2026-10-17 12:08 EDT — Splash Flash-Next, owner platform, PLE-fidelity & resident-agent gates

**Strict watch:** 2026-10-16 22:32:17 -> **2026-10-17 16:08:29 UTC**; full cited evidence `RESEARCH-WATCH-2026-10-17-1208.md`.

- **Splash #447/#448 NEW OPEN** Qwen3.8-FlashNext execution with real QSA sparse blocks, GDN/4-stream hyperconnection, expert/PLE SSD streaming; optional MTP via native GGUF head and adaptive drafts. #448 M5Max128GB short 72-prose rate ~114.7 TG vs33.1 undrafted and 64K cold TTFT ~41.5->31.0s. **Not M1Max64**, not merged, no 128K/262K owner quality/fit. M1 legacy #442 OPEN. Challenge oMLX/Strata engine costs only after real family7 B1/B2 context and agent completion.
- **gfx1030 same GPU generation (#2871, #2920):** Windows RX6900XT16 +128GB DDR4 actually *filled255K* with 12288 HIP prefill chunks at 950–990PP. At150K IQ3_S 895 auto->1007 fixed PP; 45 starts 8K–16K stable. New #2920 0.1.45 six model short benches up to16K, Swift IQ3_XXS ~39TG/946 PP16K, not long-context certification. Owner RX6800 is **32GB RAM** and differs in ROCm/Linux; no replacement for exact #2788 stability patch soak.
- **Strata v0.1.45 RELEASED Oct17:** big Qwen3.6 improvements, multi-user switches, smaller cross-hardware wins; Flash replies bit-identical vs0.1.44.1 on the reported sm60/86/gfx1201/A750/M4 machines, not exact sm120 owner. Old Linux headless baseline0.1.44.1 remains required comparison; 0.1.45 reports draft-head VRAM admission failure (#2897), Mac build repair #2895 OPEN.
- **Critical quality split:** #2906 documents `reasoning_loop_recovery:recover` silently does nothing on default start-position low/medium effort. #2901 author 4.06M sampled output tokens and repetitive-loop suppression candidate biases sampled next tokens after 3 repeats, changing behavior (not free correctness). Need paired agent tasks without and with recovery, intentional repetition regression. #2903 reports M1-M4 Metal K-quant expert gate/up partial launch coverage **static audit only**, no Mac test: don't pronounce an empirically confirmed defect.
- **Novel possible high-quality upgrade independent of trunk:** Oct17 Reddit one-person same-IQ3_S comparison suggests full FP8 `--ple-gguf` sidecar can improve 3D/code agent output versus GGUF IQ4_NL PLE, apparently no speed difference; no controlled task battery, memory/SSD cost (~47GB artifact), so qualify exact Swift model + PLE controlled long-context A/B before promotion.
- **Model-choice calibration RECOVERED, not new Oct17:** Strata #1850 revised Oct14 RTX5070Ti/64GB quality battery: Swift IQ3_S low (157/164 code, all-five tool76.1%, math98, algebra85, hidden bugs20/25, tested260096 needle,75m03 total) vs Swift Q2_0 low (157/164, tool78.3%, math90/algebra72, hidden18/25,55m54 total). Low and xhigh need task-specific controls, neither 260K needle nor synthetic tool suite proves 260K resident multi-agent.
- **Persistence/correctness:** #2915 OPEN optional disk-backed Strata session snapshots survive 1962-token restart on RTX4080S; #2923 Windows3090 RAM pressure turns 4 restored 310–372K prompts into233–285s refills despite parked snapshots. oMLX #4627 OPEN Claude Code tool-turn budget system note can break prefix hash/root and cost 15–33K re-prefill; live full-agent fix unverified. Flat rate TG without resident-state/TTFT and successful agent wall is misleading.
- **New other runtime sources:** TensorFold #978 on CUDA RTX5090 +37–73% dense27B decode after kernel/draft work, NOT 5070/M1; #986 M5Ultra Flash warm first token cuts0.3->0.12s, not M1. oMLX #4626 standalone MTP head activation validated 32K on M5Max, no speed claim.
- **Explicit owner platform decision:** single RTX5070Ti16 +64GB Intel Ultra7-265F runs **native headless Linux**, not Windows+WSL2; prior Windows calibrations are external reports and should not define platform identity. No artificial speed percentage credited.
- **No owner full262K + 16+turn agent evidence, no two-M1 TB4 Flash 40TG/400PP measurement, no CUDA→Metal complete state import, no verified Gyro Signal combined release. Numeric planning ladders and verifier unchanged.**



## 2026-10-16 18:32 EDT — exact RX6800 HIP repair, 5070 agent-prefill wins and M1 quant/spec gate

Strict research window **2026-10-16 14:10:00 UTC → 22:32:17 UTC**; full provenance `RESEARCH-WATCH-2026-10-16-1832.md`.

- **RX6800 gfx1030 exact hardware (#2788 OPEN):** async adaptive H2D path skipped `adapt_copy_h2d` and made `STRATA_HIP_ADAPT_KERNEL_COPY=1` ineffective. Contributor's two-line opt-in helper hook turns failing 72.7s/2-AQL run into 185.2s/0-AQL completion, 512-token decode near baseline 36–40 TG. This is a **correctness and availability candidate, not a production soak, full model 262K/PP proof, or performance forecast**. Verify source build, same pack, 1h+ soak and no side effect before considering AMD producer lane.
- **RTX5070Ti exact hardware, different Q2_0 model (#2774/#2775 OPEN):** 5h coding-agent trace shows 74% prompt-read events under1K taking57% of read time; resident-compressed grouped-kernel cut 177-token read473→315ms, 500-token668→470ms, 900-token826→677ms, without measured long-task source fidelity. Per-client expert history restores 64.6→84% VRAM selected-expert hits and +21% return-to-agent TG on one 61–75K Q2_0 run. Isolate quality-changing prior, group-kernel parity and client-identity collisions; do not stack percentages or transfer to Swift IQ3_S.
- **Critical parser bug (#2794 OPEN):** literal `</think>` inside a Python fenced string can end reasoning early and lose the intended later tool call. Reproducer and 503-turn replay with seven lost calls recovered by proposed parser fix, 4/4 patched task completions. Add to explicit native vs parser-assisted Pi agent gate, no claim merged.
- **Quant caution (#2795 OPEN):** same RTX4090 128GB Strata0.1.44.1 Flash family calibrated speed-only: IQ3_XXS 109.2 TG/4622.9 PP16K vs IQ3_S 92.2/4161.7, with 262K configured, partial 258K needle only. Different configuration and 128GB RAM means no owner64GB admission or quality target move.
- **Apple7 dense27B (#4496 STILL OPEN):** 24.2 TG at133K DFlash2/oQ4e M1Max64 remains source's leading directly relevant receipt, *not new during this window*. Its fast 5–16-row verifier is 4-bit, so a hypothetical mixed-3bit efficiency win still requires a new exact-kernel route and real task A/B. oMLX #4508 MERGED earlier already supports adaptive DFlash verify width; Agention 3.2× StrixHalo headline cannot be added.
- **Strata Metal #2819 NEW OPEN:** resolves previously observed Mac YaRN/linear RoPE flag no-op in decode window, M5Max and CPU tests. Mac setup still drops the flags, native M1 and beyond-trained 262K fit untested; not an automatic context extension.
- **MTP format correctness, mlx-vlm #2531 NEW OPEN:** `convert --mtp -q --q-mode mxfp4` produced MXFP4 target / affine draft without warning. Fix forwards quant mode under the `quantize` gate, but full real-model conversion still untested. M1/P51 must audit physical target+draft tensor/quant identities.
- No verified release of Gyro Signal or source-quality mixed Swift/ByteShape model in-window; no actual M1 pair/TB4 Relay full-state transfer. **No numerical target or hardware-buy move.**



## 2026-10-16 10:10 ET — source-grade caution and adaptive draft accounting

Strict watch: 2026-10-16 09:39:54 -> **2026-10-16 14:10:00 UTC**; details in `RESEARCH-WATCH-2026-10-16-1010.md`.
- **Same-GPU-class does not mean same performance/configuration.** Strata #2772: RTX5070Ti16 +64GB Windows / Flash IQ3_S at configured262K but only up to16K *actually filled*: ~38 TG short, ~1200 PP at16K. No correctness, real200-262K fill, or sustained long-generation tested. Compare against earlier calibrated 96GB/Linux 5070 reports only with separate cells; actual 64GB admission/worker/PCIe/MTP baseline gets elevated test priority. No target or purchase move.
- **MTP temporary-memory borrowing can regress full prompt.** #2761 OPEN loans ~675MiB of decode-only draft experts to prefill workspace and pays 3.4-4.0s per borrowed read on a different four-GPU setup; keep off unless a measured bottleneck justifies it. CPU expert barrier fusion #2751 has microbench gains on Zen2 but no uncontaminated owner-system throughput evidence.
- **Mac correctness and cache identity:** #2767 reports Metal RoPE scaling flags silently ineffective in test; native262K unaffected, beyond-native scaling not yet certified. #4606 warns that byte-exact block-hash caches cannot restore a long prefix if volatile timestamps/tool metadata appear in an early block. Keep invariant root static, volatile suffix later, cache identity and committed frontier exact. Some issue log timestamps occur after strict cutoff; never promote those as contemporaneous measurements.
- **Gyro / Signal / adaptive speculation** are separate transformations. Gyro's APR encoder/custom GGUF and kernels are experimental; Gyro Signal not yet released. Signal modifies target probabilities and requires independent quality/MTP validation. Aug24 adaptive speculation's 3.2x ratio is Strix Halo DFlash2 vs a weak fixed-n comparator, *not* a 5070 Strata or M1 gain. Judge **total task wall and correct tool execution**, draft/verify overhead, cohort and context length; do not add quoted gains arithmetically.
- Source Swift1.5 IQ3_S remains baseline; no changes to `RESEARCH-TARGETS.md` or certified verifier.




## 2026-10-04 18:06 ET strict research pass — stability, AMD calibration, and agent-history hardening

**Strict window: 2026-10-04 21:01:52 UTC -> 2026-10-04 22:06:41 UTC.**

### Strata exact-box soak should include the #838 q8_1 finite clamp

#838 closes two fused q8_1 activation-quantizer paths that could still store non-finite fp16 scale/sum metadata.
The shared-expert fused SwiGLU path is relevant to normal Flash decode.

The added sm_120 overflow test shows:
- existing finite blocks stay bit-identical;
- synthetic overflow blocks are clamped finite;
- the old fused path fails the new overflow cases.

A second 5090 conversation showed the same persistent token-0/"!" collapse family around ~99K, but the author could
not reproduce it or causally tie it to this kernel.

Project-51 policy:
- treat #838 as a high-priority stability candidate, not a proven root cause;
- exact RTX5070 long-agent soak should include a build with this clamp or later;
- record non-finite activation events and repeated-token degeneration;
- restart/replay controls remain mandatory;
- no 8h/24h stability-prior movement until exact-box soak.

### Windows/HIP calibration is excluded from AMD evidence until launch-path parity exists

#840 demonstrates ~18x decode discrepancy between Strata's Windows/HIP `--calibrate` path and the same engine/config
through normal serving on an RX7900XTX. Prompt processing is likewise badly distorted.

For RX6800 bring-up:
- do not use `--calibrate` winners as evidence;
- sweep pool workers / pcie-frac / speculation through the normal server path;
- one fresh server per arm where practical;
- record launch path and environment as part of benchmark identity.

This is a methodology correction, not a gfx1100->gfx1030 numeric transfer.

### Agent-history gate adds empty assistant-turn poisoning

#843 shows that Qwen IQ3_S and Swift IQ3_XXS can imitate prior empty assistant turns and subsequently stop producing
tool calls, even though fresh requests succeed.

Project-51 agent certification now includes:
- 1 and 3 empty assistant turns injected into prior history;
- tool-required next turn under greedy and production sampling;
- native empty-turn rate;
- normalized-history result.

Skipping empty assistant turns is classified as **history-normalization-assisted** success, not native model success.
This remains separate from parser rescue (#804/#525) and server-forced tool intent (#790).

### #783 gets stronger deep-context mechanism evidence

On one RTX4090 / Flash IQ2_XS / 262K setup, #783 improves decode by ~14% at 119K and ~9.5% at 238K while prompt
throughput stays flat and recall remains correct.

This raises exact RTX5070/IQ3_S A/B priority but does not transfer a numeric uplift. The earlier partial-residency
trajectory-divergence history still requires exact-target end-to-end controls before production credit.

### Batch/layer-split all-resident correctness adds a gate

#845 fixes the all-resident batch stage waiting for a host doorbell that is intentionally absent. Add
layer-split + parallel>=2 + all-resident-stage coverage to future Strata multi-agent qualification.

### Strict boundary

**Strict research hard boundary is now 2026-10-04 22:06:41 UTC.**


## 2026-10-04 17:01 ET strict research pass — 27B fleet handoff promoted; RX6800 producer strengthened

**Strict window: 2026-10-04 18:00:16 UTC -> 2026-10-04 21:01:52 UTC.**

### One-time RTX5070 -> M1 dense-27B prefill handoff becomes a formal Project-51 topology

The fleet architecture is now explicit:

> **Transfer ownership, not computation.**

For Qwen3.8-27B-class agents, the 5070 Ti should first be tested as a **cold session launcher**, not as a persistent
remote prefill/decode partner.

Phase-1 flow:
1. the 5070 loads the exact checkpoint/quant/runtime identity of the destination agent;
2. it performs the initial large cold prefill;
3. freeze at a committed token frontier;
4. export complete target continuation state;
5. one bulk transfer to an M1 Max;
6. the M1 imports/verifies the frontier and becomes the sole authoritative owner for all later generation, tools,
   incremental prompts and cache lifecycle;
7. the 5070 discards that session and can launch another agent.

The portable image must include:
- attention KV;
- GDN recurrent and convolution state;
- position/RoPE/context metadata;
- committed token frontier;
- exact model/post-train/quant/tokenizer/template/config identity.

Swift state is valid only for the same Swift build; ThinkingCap only for the same ThinkingCap build; base only for
the same base build. Architectural shape equality is insufficient.

Draft/MTP state is **optional in phase 1**. Reconstruct it locally on M1 unless measured reconstruction cost is material.
Continuous token-by-token cross-node decode is explicitly out of scope for the first implementation.

Promotion sequence:
- 32K exact CUDA->Apple state handoff and next-token/logit/trajectory comparison;
- 96K and 128K;
- export + network + import wall time versus M1-local cold prefill;
- only after that consider later ownership migration for giant appended contexts.

### Recovered RTX5070 dense-27B v3 receipt strengthens the session-launcher case

The 2026-09-28 feveromo CUDA-v3 receipt was absent from the canonical v2 summary.

Exact RTX5070Ti / Qwen3.8-27B GSQ-RCO IQ3_S + embedded MTP:
- real agent sessions: ~147.2 TG / 2,177 PP;
- 15.7K: ~109.6 TG / 2,200 PP;
- 62.5K: ~99.7 TG / 1,949 PP;
- 92.9K: ~100.2 TG / 1,814 PP;
- 128.8K: ~93.2 TG / 1,680 PP;
- peak VRAM ~14.53 GiB at 128K.

This supersedes v2 as the best same-card dense-27B physical anchor. The mature target ladder remains intentionally
below it for workload/source-like-quant margin.

### Splash #301 validates useful retained hybrid state on Mac 27B

M5 Pro 64GB / Qwen3.8-27B + DFlash2:
- ~19K shared prefix;
- current path re-prefills second conversation in ~39.6 s;
- retaining the last 4,096-token checkpoint reuses 16,384 tokens and cuts TTFT to ~6.3 s;
- reported replies remain identical;
- retained state costs ~187 MiB.

This does not prove CUDA->Metal portability. It directly strengthens the mechanism case that Mac-side 27B continuation
is a composite state object suitable for explicit serialization/import, rather than KV alone.

### RX6800 producer lane materially strengthens

Exact RX6800 / gfx1030 / 64GB Windows evidence (#815/#816) shows current Strata works and identifies a 0.1.39
HIP regression caused by the shared-expert second stream. #826 root-causes the backend-specific stream cost and makes
the fork default-off on HIP.

Near-chip same-architecture #835 is more important for prefill:
one RX6900XT / gfx1030 / IQ3_S moves from roughly 439/466/461 PP at 9K/35K/106K to
**744/915/926 PP** by using rocBLAS FP16-in/FP16-out prompt GEMMs. 15/15 needle recall passes and the reported
teacher-forced distribution moves toward the higher-precision reference on that corpus.

Project-51 consequence:
- RX6800 cold-prefill producer becomes **high priority**;
- first exact Linux RX6800 IQ3_S run uses the gfx103x FP16 prompt path where available and speculation OFF;
- still no numeric RX PP target until exact-card target-artifact measurement and CUDA/Metal-style continuation
  equivalence are proven.

### Exact 5070/64GB Windows Flash PP strengthens through 164K, but does not transfer to dense 27B

Strata #832 measures DASLab Flash IQ3_S on RTX5070Ti16 + 64GB Windows:
- ~5K: 3012 PP / 75.8 TG;
- ~41K: 3487 / 74.7;
- ~131K: 3523 / 82.8;
- ~164K: 3442 / 79.6.

This is a valuable exact-box Flash receipt, not a dense-27B receipt. It does not close full ~250K Windows/64GB
admission and does not move current fit/admission/stability priors.

### Codex protocol gate adds namespaced MCP spelling

Strata #812 demonstrates Qwen emitting Codex MCP tools in the flattened `namespace__name` form while the Responses
adapter expected a dotted name. Mapping both forms restores a real Codex 0.160.0 MCP web-search loop.

Add this to the Codex compatibility gate. #782 `additional_tools` remains a separate unresolved payload class.

### Runtime/parser doctrine remains explicit

#525's updated design puts stranded-call rescue behind named, default-off format adaptations and reports when an
adaptation fires. This matches Project-51 policy: fail loud by default and score parser/adaptation-assisted success
separately from native model behavior.

### Strict boundary

**Strict research hard boundary is now 2026-10-04 21:01:52 UTC.**


## 2026-10-04 14:00 ET strict research pass — Strata numerical-quality gate and end-to-end exactness hardening

**Strict window: 2026-10-04 17:00:03 UTC -> 2026-10-04 18:00:16 UTC.**

### Strata gets an unresolved cross-engine numerical-quality gate

New issue #803 reports a repeatable ~7-10% teacher-forced perplexity gap versus llama.cpp on identical token IDs and
scoring positions, including 2K chunks where QSA is dense.

This is not yet evidence against Project-51's production DASLab IQ3_S:
- the report uses AP-Q4_K_XL / NVFP4 artifacts and custom packing;
- older Strata documentation contains a different UD-Q4_K_XL parity result;
- root cause is unresolved.

But the discrepancy is too large to ignore for a quality-first project.

Before Strata is promoted as a production-quality runtime:
1. run identical-token teacher-forced/logprob comparison on **DASLab IQ3_S**;
2. include 2K dense-QSA and long-context cells;
3. freeze expert placement / MTP / sampling;
4. compare against at least one independent runtime/reference;
5. if a gap persists, isolate dense/recurrent/QSA/output-head paths before relying on agent benchmarks alone.

No quality prior or TG target moves until that controlled test exists.

### Kernel parity is not enough: add realistic end-to-end exactness gates

PR #783 had passed its CUDA parity suite, but a new external partially-resident 2x3090 Swift IQ3_XXS A/B diverged
from 0.1.39 on 4 of 5 greedy prompts while stock-vs-stock remained 5/5 identical.

The author attributes the divergence to:
- a 1-ULP fused norm/RoPE fast-math/SASS difference;
- a partial-residency expert-buffer path mismatch;
and pushed a fix plus kill switches at 17:58 UTC.

By cutoff the external reporter had not rerun the corrected head.

Project-51 performance-patch gate now requires:
- kernel parity;
- end-to-end greedy control on realistic residency/topology;
- at least one long prompt;
- full/partial residency when the path differs;
- draft/acceptance counts where relevant;
- task-level xhigh A/B after numerical exactness/acceptable-divergence is established.

No #783 speed credit on 5070 Ti until an exact sm_120/IQ3_S gate exists.

### Reasoning->tool boundary remains a real production failure mode

Issue #804 reports 4/~1050 IQ3_S agent responses where a complete tool call was emitted before </think>; the parser
returned it as reasoning only and the agent stopped.

The parser gate already existed from #787. #804 adds real-agent frequency and strengthens the requirement to record
implicit-reasoning-end recoveries separately from native well-formed tool calls.

### Raw TG vs task wall time receives another direct receipt

A #764 Windows Swift A/B reports ~8.5% higher decode but essentially unchanged median request wall time because reasoning
length and draft acceptance changed. This directly supports the Project-51 KPI:
**time-to-correct-agent-result / total successful task wall-clock** over raw TG alone.

### Strict boundary

**Strict research hard boundary is now 2026-10-04 18:00:16 UTC.**


## 2026-10-04 13:00 ET strict research pass — 5070 context ladder, WDDM correction, admission planner and Slipstream MTP guard

**Strict window: 2026-10-04 15:18:32 UTC -> 2026-10-04 17:00:03 UTC.**

### Exact 5070 Ti + IQ3_S now has a calibrated <=131K context ladder

Strata #791 reports the exact target GPU and target quant on Linux / 96-GB host:
- 2K: ~100.4 TG / 1982 PP;
- 8K: ~100.4 TG / 3241 PP;
- 32K: ~95.9 TG / 3393 PP;
- 64K: ~99.5 TG / 3333 PP;
- 131K: ~99.1 TG / 3147 PP.

This complements #775's much deeper ~257.6K Windows anchor (~43-53.5 TG after tuning). It does not transfer admission
or exact speed to the user's 64-GB host, but it establishes that the 5070-Ti GPU itself is not the limiting factor at
<=131K when the memory/topology plan is healthy.

### Correction: 1M max-context was not shown to intrinsically halve decode

The previous pass attributed #781's ~46 TG 1M arm to configured-context / VRAM-touching locality pressure.

Updated #780 and new #799 show the decisive confound:
- explicit 11,631-slot cache at 1M had 0 MiB free and ~13.7-14.7 TG;
- auto cache at ~11,178 slots retained ~217 MiB free and ran ~102-122 TG;
- smaller/reserved cache arms also returned ~90-101 TG.

Therefore:
- remove the claim that 1M configured context itself is proven to cause the collapse;
- the demonstrated failure mechanism is **WDDM VRAM overcommit/sysmem fallback from an oversized explicit cache**;
- Project 51 still keeps 262144 as the intended production ceiling because that is the user's useful-context target,
  not because 524K/1M are inherently slow.

For exact-box qualification:
- start with expert-cache auto;
- reserve real VRAM headroom;
- record free VRAM after touch/initialization;
- treat near-zero VRAM headroom as unsafe even when allocation succeeds;
- high expert-cache hit rate does not prove the card is not paging.

### #796 is the preferred next admission-planner experiment, not yet production baseline

Strata #796 prices exact prefill requirements before committing expert residency, makes expert residency elastic and
clamps/refuses unsafe chunk plans before first prompt. It directly targets the allocation-order problem behind #760/#799.

It is open and its main physical validation is Linux 4070Ti SUPER, not the user's Windows 5070-Ti/64-GB box. Keep the
Windows admission prior at ~90% until exact-box validation.

### Slipstream comparisons require an explicit MTP-health check

Slipstream commit 8df6674 restores one missing buffers.mtpEnabled assignment. Project notes report the regression had
0% draft acceptance and ~15 TG versus roughly 40-50+ TG after restore.

Project-51 donor audit therefore records:
- exact Slipstream commit;
- whether MTP is enabled;
- draft attempts/acceptance;
- target-only rate separately.

Do not interpret 0% draft acceptance as model quality or as the architecture's normal speed.

### Windows non-AVX512 prebuilt stability gets a new gate

Strata #795 reports 20 c000001d crashes in official 0.1.35/0.1.38 prebuilts on an i9-13900KF across long IQ2_XS/IQ3_S
agent workloads. Current 0.1.39 is not yet implicated.

Exact-box 0.1.39 qualification records CPU ISA and includes a long-agent soak before production. No 8h/24h prior moves.

### Agent quality accounting adds forced-tool and grammar/parser assistance labels

- #790 can server-force a required/named tool-call opening;
- Splash #299 changes tool-call grammar/parsing to avoid schema-order and union-type corruption.

Project-51 records native model intent separately from:
- server-forced tool opening;
- strict grammar;
- parser recovery/coercion;
- retries/synthetic actions.

### Strict boundary

**Strict research hard boundary is now 2026-10-04 17:00:03 UTC.**


## 2026-10-04 11:18 ET strict research pass — Responses correction, 1M-context guard, worker calibration and fusion candidates

**Strict window: 2026-10-04 14:31:51 UTC -> 2026-10-04 15:18:32 UTC.**

### Canonical correction: Strata 0.1.39 DOES have native Responses

The previous 10:31 ET pass incorrectly inferred from PR #759 closing unmerged that native /v1/responses was absent.

Correct source fact:
- upstream commit **0ad8f70** from 2026-10-03 16:35:35 UTC implemented stateless POST /v1/responses under #451;
- current 0.1.39 / 6f32ec0 contains serve/responses.py, server routing, tests and Codex documentation;
- #759 was a separate later contribution, not the origin of current Responses support.

Current status is therefore:
> **Strata 0.1.39 has native Responses, but Codex compatibility is incomplete.**

New issue #782 shows Codex 0.160.0 can emit an additional_tools input item that current Strata rejects. Project-51
Codex certification must include that exact payload class before calling the endpoint Codex-complete.

### 5070-Ti calibration policy strengthens; no speed prior moves

Strata #780 independently shows a large expert-pool worker-count effect on a Windows Intel hybrid CPU:
4 workers beats the default 15 by ~28.7% in its ABBA. Together with #775's i7-14700KF result, exact-box pool-worker
calibration is mandatory.

Do not promote a universal worker count. Measure the user's CPU.

### Max-context note corrected by the 13:00 ET pass

The 11:18 ET pass treated #781's 1M slowdown as likely configured-context/locality cost. Updated #780/#799 show the
slow arm was confounded by an oversized explicit expert cache and Windows/WDDM overcommit. See the 13:00 ET correction
above. Production still defaults to 262144 because that is the required useful context, not because larger caps are
proven inherently slow.

### 0.1.39 CUDA fusion stack is promising but still unqualified on sm_120/IQ3_S

Strata #783 rebases the unmerged remainder of the #646-style verify/MTP fusion work onto 0.1.39. On a fully resident
2x3090 IQ2_XS layer split it reports ~9-10% decode improvement and 25/25 parity tests.

Treat this as a high-priority exact-5070 A/B candidate after the clean 0.1.39 baseline. No production speed credit
until sm_120 / 16-GB / IQ3_S is independently exercised.

### Responses/tool parser qualification expands

- #782: Codex additional_tools item;
- #787: complete tool call emitted before reasoning closes;
- existing tool-in-thinking, literal-marker and malformed-history cases remain.

Server recovery/parser success is tracked separately from native model/quant success.

### RX6800 path unchanged numerically

#786 gives strong gfx1100 QSA prompt-attention gains but is RDNA3-specific. It does not transfer to gfx1030.
The RX6800 producer still needs exact gfx1030 target-only/speculation-OFF measurements and state bridge equivalence.

### Strict boundary

**Strict research hard boundary is now 2026-10-04 15:18:32 UTC.**


## 2026-10-04 10:31 ET strict research pass — exact 5070-Ti IQ3_S 262K speed, Responses correction, gfx1030 bring-up

**Strict window: 2026-10-04 12:27:27 UTC -> 2026-10-04 14:31:51 UTC.**

### Exact target GPU + exact IQ3_S now demonstrates >40 TG at native262K, but not on the target 64-GB host

Strata #775 is the first direct Project-51 performance receipt combining:
- RTX 5070 Ti 16 GB;
- Windows;
- DASLab GSQ-RCO IQ3_S;
- max-context 262144;
- INT8 KV streaming / 32768 resident cells;
- a real 257,630-token repo-source/docs prompt.

The host is **96 GB DDR5-5600** and the CPU is i7-14700KF, so this does not close the user's 64-GB admission question.

Reported single-run TG:
- stock: ~17;
- spec6 + calibration: 43.0 cold / 53.5 warm;
- plus learned expert profile: 45.5 cold / 47.0 warm.

The issue itself warns of normal ~20% single-run noise. Treat 40+ TG as a **demonstrated same-GPU capability**,
not a guaranteed exact-box rate.

Exact-box performance qualification now explicitly sweeps:
1. frozen-residency deterministic baseline;
2. pool-worker calibration;
3. spec4 vs spec6;
4. spec-min-p;
5. pcie-frac including 0.0 vs auto;
6. learned profile separately;
7. repeated cold and warm long-agent runs.

Do not assume the learned profile is always faster: in this one report it improves cold TG but the calibrated arm has
the higher single warm sample.

Physical fit remains ~97%, Windows 64-GB admission ~90%, 8h/24h zero-stall ~75%/~55%.

### Current Strata engine identity moves to a pinned 0.1.39 candidate, not a blind “latest”

Current source at commit 6f32ec0 identifies as 0.1.39, and Strata #777 reports a published Windows engine at that exact
commit. During the pass, GitHub Releases still displayed v0.1.38 as Latest.

For Project 51:
- next qualification may use engine 0.1.39 / commit 6f32ec0 **if setup actually installs that BUILD.json**;
- retain 0.1.38 as an A/B comparator;
- record engine version, BUILD.json/source identity and git commit for every result;
- no stability prior moves until exact-box soak.

### Responses note corrected by the 11:18 ET pass

The 10:31 ET pass misread #759's closure as absence of native Responses. Current 0.1.39 already contains the older
0ad8f70 / #451 implementation. See the 11:18 ET correction above. #759 is a separate contribution.

### gfx1030/RX producer moves from compile uncertainty to physical bring-up, not to production credit

Strata #778 fixes a current-main gfx1030 HIP compile error and reports end-to-end RX6950XT execution with three clean
verify runs when combined with #648.

This materially improves feasibility for the RX6800 producer lane, but:
- #649's intermittent gfx1030 verify timeout remains unresolved;
- RX6950XT is adjacent, not exact RX6800;
- tested quant is UD-Q4 rather than target IQ3_S;
- three runs are not a soak.

Exact RX6800 producer proof is unchanged: target artifact, speculation OFF, cold PP ladder, complete QSA/PLE kernel
coverage, then continuation-state export/import equivalence to M1.

### Linux producer host adds THP/startup-policy hygiene

Strata #771 shows 0.1.39 Linux expert-arena MADV_HUGEPAGE can trigger severe synchronous compaction under
defrag=madvise and low free memory. RX6800 qualification records THP enabled/defrag policy and performs a THP-off A/B
if startup becomes pathological. This is startup/admission hygiene, not a PP/TG target change.

### Multi-agent measurement adds fairness, not only aggregate throughput

TensorFold #387 shows four long Flash requests can have acceptable aggregate TG while three individual streams nearly
stall behind another stream's prefill. Project-51's time-to-correct-agent-result metric therefore records per-agent
TTFT/progress and mixed prefill+decode fairness in addition to aggregate throughput.

### Strict boundary

**Strict research hard boundary is now 2026-10-04 14:31:51 UTC.**


## 2026-10-04 08:27 ET strict research pass — exact 16GB/64GB IQ3_S fit, Codex protocol and pipeline/tool gates

**Strict window: 2026-10-04 11:00:23 UTC -> 2026-10-04 12:27:27 UTC.**

### 16-GB / 64-GB IQ3_S native262K physical fit strengthens from ~95% to ~97%

Strata #757 supplies a direct same-memory-class receipt:
- original DASLab IQ3_S;
- 16-GB RTX4090 Laptop;
- 64-GB host / 61.28 GiB usable;
- 262144 configured context;
- 250K cold prompt completed;
- VRAM ~15.7/16 GB;
- MemAvailable stayed >=6.17 GiB;
- no swap growth;
- 15/15 retrieval needles passed.

This is **capacity evidence**, not a speed transfer to the user's 5070 Ti.

Project-51 planning update:
- IQ3_S/native262K physical-fit prior: **~95% -> ~97%**;
- Windows 16-GB/64-GB admission remains **~90%** because the receipt is Linux and does not resolve Windows commit/page-lock/WDDM risk;
- 8 h / 24 h zero-stall remain **~75% / ~55%**.

The receipt also shows a 262K cap with non-streamed INT8 KV shrinking expert-cache slots and costing ~13-17% decode versus a 131K cap. This reinforces the existing 5070-Ti production baseline:
**streamed INT8 KV, ~32K resident first**, preserving expert-cache headroom.

### Strata Responses/Codex becomes a first-class qualification lane, but remains unreleased

Strata #759 adds a native /v1/responses endpoint and reports a real Codex CLI run with a 92,672-token tools/skills
prefix plus exec_command, and a separate spawn_agent/wait_agent/close_agent workflow.

Once the selected Strata build includes this work, Project-51 agent qualification should include:
- large tool/skill prefix near 100K;
- normal shell/file tool rounds;
- subagent spawn/wait/close;
- continuation after tool results;
- reasoning-token and wall-clock accounting.

Protocol success does not promote a quant; the model-level xhigh suite still controls quality.

### Server recovery must not masquerade as model quality

Strata #762 adds JSON extraction from prose/fences.
Strata #763 can retry required tool_choice and, if the model still declines to call a tool, synthesize a schema-valid
tool call.

Project-51 quality rule:
- native model/tool output, parser-recovered output, retry-assisted output and server-synthesized actions are four
  different outcomes;
- **server-synthesized tool calls receive zero native-model success credit** in DASLab-vs-Swift certification;
- every recovery/retry/synthesis is logged and counted in task wall-clock / corrections.

This prevents protocol middleware from hiding quant/model differences.

### Balanced dual-M1 PP bring-up explicitly avoids downstream-wait serialization

Strata #761 doubles PP on one 4-way CUDA layer split by letting a stage return while downstream stages continue,
with one in-flight chunk per stage and a final outer join. Arithmetic/output remains unchanged in the reported A/B.

Direct transfer is forbidden, but the implementation lesson is strong:
- dual-M1 balanced-pipeline bring-up uses asynchronous stage handoff;
- stage-local buffers have explicit one-in-flight ownership;
- measure stage wait/bubble separately from compute and TB4 copy time.

The >=400 native262K PP planning confidence does **not** move from this CUDA result.

### Stage-owned weights are required in dual-M1 layer-split bring-up

Strata #390 predates this strict window but was updated in-window. Its current design demonstrates that a split stage
need not load the whole model's dense/native weights.

Project-51 engineering rule:
- balanced/asymmetric M1 stages load/price only their owned layer weights;
- never duplicate the full nonexpert body accidentally;
- any helper-expert tier is a later optimization after correctness and basic topology measurements.

### Strict boundary

**Strict research hard boundary is now 2026-10-04 12:27:27 UTC.**


## 2026-10-04 07:00 ET strict research pass — Swift IQ3_S priority, KV semantics, persistence and RX/agent gates

**Strict window: 2026-10-04 00:51:42 UTC -> 2026-10-04 11:00:23 UTC.**

No numeric fit/admission/stability/TG/PP target moves in this pass.

### Swift challenger ordering changes

DASLab IQ3_S remains production baseline, but the highest-priority Swift experiment is now to **build a Swift 1.5
Flash-Next IQ3_S artifact**, not to spend the main qualification budget on the already-published IQ3_XXS tier.

Reason:
- the public Flash Swift GSQ-RCO bucket still has no IQ3_S at cutoff;
- the same Swift quant workflow already publishes IQ3_S for Swift 1.5 27B;
- the Flash release reuses matching ISTA allocation profiles before Swift-specific refinement;
- therefore a Flash IQ3_S build is a credible engineering/reproduction task.

Keep labels precise:
- an allocation-only reproduction is **Swift + ISTA-IQ3_S allocation**;
- call it **GSQ-RCO IQ3_S** only after the intended GSQ refinement is actually applied and reproducible.

Promotion still requires MTP compatibility, coding/Terminal/SWE-bench-style/Playwright work, deep-context retrieval,
near ties, multilingual/tool loops, repeated xhigh trajectories, reasoning-token distribution, task wall time and
single/dual-M1 memory/TG/PP.

### INT8 KV remains baseline, but deterministic trajectory identity is explicitly not expected

Strata #729 tests IQ3_S at 15K..240K with FP16 vs INT8 KV:
- median distribution shift is tiny and does not grow with depth;
- near-tie heavy-tail points still occur;
- 13/16 greedy continuations fork within 32 tokens.

Therefore:
- keep INT8 streamed KV as the first 16-GB Windows long-context baseline;
- do **not** describe it as output-identical to FP16;
- certify task/agent quality against FP16 controls, especially near ties and long tool trajectories;
- token-for-token identity is not the quality criterion.

### RX6800 producer adds a kernel-coverage prerequisite

Strata #703 shows nearby gfx1031 can perform long heterogeneous Flash decode but can fail long-history prefill on a
missing PLE post-op kernel. This does not transfer to gfx1030.

RX6800 first proof remains:
1. exact target artifact;
2. speculation/MTP OFF;
3. cold 32/64/96/128K prefill;
4. verify every QSA/PLE/prompt kernel required by gfx1030;
5. export committed conv/recurrent/KV state;
6. import on M1 and compare continuation.

No bridge or PP credit before this exact proof.

### Disk continuation persistence becomes a serious later lane

Strata #751 reports a bounded disk LRU that restores a 4.46-GiB ~258K IQ3_S continuation snapshot across restart and
reuses 258,012 tokens while retaining its structured checks, plus byte-exact deterministic continuation tests at 4K.

Project 51 still certifies the engine with persistence/parking OFF first. After base correctness, persistence is
qualified separately for atomicity, model/config identity, damaged-file refusal, bounded disk use, restore/write
latency and continuation equivalence at 128/200/250K.

### Windows admission and agent correctness gates expand

- #730/#749: Windows page-locked allocation can be limited by **commit capacity** even when free-RAM reporting looks
  sufficient. Exact 5070-Ti admission telemetry records commit headroom as well as RAM/VRAM.
- #710: a per-request reasoning budget does not prevent a cross-request tool loop; add repeated-action/no-state-change
  detection and count corrections/retries in task wall time.
- #754: Anthropic tool calls can be emitted inside thinking and finish as end_turn instead of structured tool_use;
  add reasoning->tool boundary and stop-reason cases to the parser gate.

### Upstream MLX remains a mechanism donor, not the M1 production baseline

MLX #4621 shows a large-M prefill dispatch case where dequantize+BF16 matmul beats quantized_matmul on M2 Max, while
#4516 updates a narrow-output QMV path with model-shaped Qwen3.8 Flash gains on M5 Max.

Audit these seams against paperniuk/ds4 before porting. Do not numerically transfer M2/M5 rates to the tuned M1 fork.

**Strict research hard boundary is now 2026-10-04 11:00:23 UTC.**


## 2026-10-04 03:53 ET design/source true-up — Swift 1.5 becomes the first model-level challenger

**Targeted source audit only. Strict research hard boundary remains 2026-10-04 00:51:42 UTC.**

### Swift BF16 is unusually well aligned with Project 51's xhigh agent workload

Swift 1.5 Qwen3.8-Flash-Next is post-trained for shorter reasoning plus coding/agent/long-horizon work.

At xhigh, reported BF16 comparisons versus base include:
- GPQA-D: 89.80 -> 89.60 while mean thinking tokens fall 17,683 -> 7,823 (-55.8%) and median falls 63.4%;
- LiveCodeBench v6: **88.40 -> 90.39** with mean thinking tokens -44.8%;
- Terminal-Bench 2.1: **67.64 -> 69.66**;
- MMLU-Pro: 87.75 -> 87.20;
- AIME26: 98.67 -> 96.67;
- IFBench: 73.20 -> 70.13.

Therefore Swift is not universally better, but it is highly compelling for the user's xhigh coding/agent workload:
model-level quality is roughly base-class on the strongest relevant tasks while reasoning-token consumption is much
lower.

### The current compact GSQ-RCO release is IQ3_XXS, not IQ3_S

The adamm-hf/UkisAI bucket provides:
- IQ3_XXS: 75.97 GB combined, dev KLD 0.240139;
- IQ2_XS: 68.15 GB, 0.341275;
- Q2_0 experimental: 66.55 GB, 0.424350.

It reuses ISTA allocation profiles and applies Swift-specific attention/expert refinement.

The IQ3_XXS KLD results are encouraging across prose/code/math/multilingual text and generally improve on its Swift
starting quant. However:
- KLD is against **Swift BF16**, not base BF16;
- tests are at 512-token context;
- IQ3_XXS lacks the fresh-English holdout available for the smaller tiers;
- the release explicitly says these tests do not establish long-context quality;
- there is no published quant-level Terminal-Bench/SWE-bench/LCB rerun in this bucket.

So **do not transfer Swift BF16's agent benchmarks to Swift IQ3_XXS by assumption**.

### Production ranking

1. **DASLab IQ3_S remains the production baseline.**
2. **Swift 1.5 GSQ-RCO IQ3_XXS becomes the highest-priority model-level challenger.**
3. Swift IQ2_XS is a later speed/efficiency arm only after IQ3_XXS is qualified.

DASLab IQ3_S keeps first place because its quant-level evidence is stronger and it already has direct M1 kernel/runtime
support in the paperniuk fork.

Swift can win only by proving that its large reasoning-token savings and coding/agent gains survive the IQ3_XXS
quantization over long xhigh trajectories.

### Add task-normalized agent throughput as a first-class KPI

Raw TG/PP is no longer sufficient for model selection.

Every serious Project-51 model arm should report:
- raw TG/PP;
- total reasoning tokens;
- visible/tool tokens;
- tool-call count;
- retries/corrections;
- total wall time to successful task completion;
- final task success.

A lower raw-TG Swift quant may still be the better production agent if it reaches correct solutions with dramatically
fewer reasoning tokens.

Do not hide raw TG/PP; report task-normalized wall-clock alongside them.

### Swift qualification

Required before promotion:
- confirm paperniuk/ds4 load/runtime and MTP compatibility;
- frozen LiveCodeBench/coding suite;
- Terminal-Bench/terminal-agent tasks;
- SWE-bench-style repo repair;
- Project-51 Playwright diagnosis/repair;
- deep-context retrieval 32/64/128/200/250K;
- near ties, multilingual and tool/parser loops;
- repeated xhigh trajectories;
- reasoning-token distribution and task wall time;
- single-M1 and dual-M1 TG/PP/memory ladder.

### License caution

Swift's additional license permits personal/research use but places a US$1M gross-annual-revenue threshold on free
commercial use. Keep this separate from technical quality and verify licensing before any corporate deployment.

**No change to the canonical DASLab IQ3_S native262K 35-TG / 400-PP production target.**


## 2026-10-04 03:09 ET design/source true-up — M1 Flash-Next physical anchor materially recalibrates Project 51

**This consolidation is based on targeted source audits after the last strict search pass. The strict research hard
boundary remains 2026-10-04 00:51:42 UTC.**

### paperniuk/ds4 turns the M1 Flash-Next software thesis into a physical receipt

The `m1-flash-next` fork now provides a credible, public M1 Max 64-GB implementation/benchmark anchor:
- Q2_0: ~44-45 MTP TG short, 43.4 @128K, 37.4 @256K;
- IQ3_XXS: ~35 short, ~34.2 @128K, ~31.7 @259K;
- **IQ3_S: ~26 plain / ~32-34 MTP TG at short context**.

It implements several mechanisms Project 51 had treated as future work:
- Apple7 mixed-IQ kernels;
- 2/3-row MTP verify kernels that reuse weight reads;
- pre-M5 long-context QSA/indexer/top-k/attention kernels;
- prompt expert remainder/register tiles;
- n-gram I/O overlap;
- agent prefix/session anchors.

One measured long-context kernel change moves plain decode around 128K from 23.8 -> 33.8 TG with byte-identical
output. Therefore the prior ~25-27-TG target-only M1 software center is no longer a good basis for dual-M1 planning.

### DASLab IQ3_S becomes the canonical dual-M1 production artifact

Project 51 no longer needs a hypothetical custom ~3.4-3.6-bpw artifact as its first production target.

Use:
- **DASLab IQ3_S** as the quality-first production artifact;
- IQ3_XXS as speed/capacity control;
- custom allocations/ByteShape as later challengers only if they beat IQ3_S on the full xhigh suite.

Planning shorthand:
- IQ3_S is reasonably treated as **conventional-Q5-class task quality at ~3.5-bpw economics**;
- this is not numerical/source equivalence and does not weaken the xhigh certification gate.

### Native262K IQ3_S is only slightly too large for one 64-GB M1

The fork's launcher plans IQ3_S at:
- ~55.2 GiB base;
- ~33 KiB/context token;
- +2 GiB reserve.

At 262,144 tokens this is roughly **65.9 GiB** total.

The large n-gram/PLE shard can remain on SSD; it is not part of resident transformer capacity.

Implication:
- across 2x64 GB, fit is easy;
- Project 51's hard problem is **decode topology/latency**, not aggregate memory.

### Revised canonical dual-M1 goals

**Production goal:**
- IQ3_S;
- native262144;
- **>=35 TG**;
- **>=400 cold PP**;
- source-like xhigh agent behavior.

**Performance goal:**
- ~128K;
- **>=40 TG**;
- **>=425 cold PP**.

**Stretch:**
- **>=40 TG @ native262K**.

Current planning confidence:
- dual-M1 native262K fit >=90%;
- >=400 PP @262K ~80%;
- >=35 TG @262K ~70-75%;
- >=40 TG @128K ~70-75%;
- >=40 TG @262K ~45-55%.

These are engineering priors, not statistical confidence intervals.

### Architecture bakeoff expands to three serious candidates

1. **Balanced dual-M1 layer pipeline** — simple capacity/prefill control; likely decode synchronization penalty.
2. **Asymmetric decode split** — balanced prefill, one-time state migration, then most target layers on Mac A and a
   small tail/output/MTP on B.
3. **Almost-local IQ3_S + shallow SSD expert spill** — keep target forward local to Mac A and spill only enough routed
   expert bytes to leave safe headroom.

At a full-plan size of ~65.9 GiB, keeping Mac A at:
- 54 GiB implies ~11.9 GiB displaced;
- 56 GiB implies ~9.9 GiB;
- 58 GiB implies ~7.9 GiB.

Only routed expert weights should be candidates for spill; active context/recurrent/QSA/MTP state remains local.

### Slipstream makes shallow expert spill a credible architecture, not a thought experiment

`npanj/slipstream` runs a ~95.5-GiB custom Flash-Next/Swift model on a 64-GB M5 Pro using predictive SSD expert
streaming, read-ahead, prompt lookup + MTP, QSA kernels and mapped n-gram handling. Its 3,086-request telemetry remains
around low-30s TG through 96-130K.

Do **not** transfer M5-Pro throughput or its custom model quality to Project 51.

Durable mechanism conclusion:
- streaming ~8-12 GiB of IQ3_S routed experts on an M1 is now worth direct measurement;
- this may beat a mandatory TB4 target-stage hop if cache hit/read-ahead are good enough.

### Copy-from-context becomes a higher-priority workload-specific accelerator

Slipstream independently reinforces TensorFold #319's result:
- for code/file edits, propose spans already present in context;
- verify them with the target;
- fall back to MTP then ordinary target decode.

This matches the user's Playwright/brownfield workflow unusually well.

Do not count copy-heavy effective TG as generic model TG.

### Implementation strategy changes

Do **not** build a Flash-Next M1 engine from scratch.

New order:
1. reproduce/audit paperniuk/ds4;
2. make IQ3_S the production artifact;
3. measure exact IQ3_S memory map;
4. implement/compare balanced pipeline, asymmetric split and shallow expert spill;
5. choose the topology against 35 TG / 400 PP @262K;
6. then add Project-51-specific verifier/copy-draft/persistence/multi-agent improvements.

The paperniuk fork currently does not implement Qwen3.8 Flash-Next network TP/pipeline even though upstream ds4 has
distributed machinery for other models, so multi-M1 Flash remains Project-51 engineering.

**Primary Windows/Strata 5070-Ti targets and priors are unchanged by this design true-up.**


## 2026-10-03 20:51 ET consolidation delta — exact 5070-Ti PP headroom; #646 root fixes; copy-draft lane

### Exact 5070-Ti prefill gets a new high-priority configuration arm

Strata #693 is the first strong same-GPU evidence that prompt chunk planning can leave large PP on the table.
On RTX5070Ti16 + 64GB Windows + IQ3_XXS, `--prefill auto:16384` with finer intermediate chunk selection reaches
roughly 3.1-3.4K PP at 32-100K, around +21-35% over the released 0.1.38 chunk plan in those cells.

Because the quant is IQ3_XXS rather than target IQ3_S, do not raise the canonical IQ3_S PP center yet.

Exact-box qualification now measures:
- released `auto`;
- #693-equivalent `auto:16384`;
- optional `auto:32768` if the VRAM/transient reserve stays safe;
- actual chosen chunk, lent expert slots, expert read traffic, TTFT/PP and transient VRAM at
  16/32/64/128/200/~250K.

This is likely one of the highest-leverage low-risk 5070-Ti PP tests because the user's DDR5/PCIe platform is stronger
than the published DDR4-2133/PCIe3 host, but that directional advantage is not converted into a numeric target.

### #646 has plausible root fixes, but still no 5070-Ti production credit

After independent sm_120 crash and IQ3_S exactness reports, #646's author identifies:
- mixed shared/global pointer lowering as the sm_120 IQ3 codebook crash;
- final-mixer reduction order and a fast-math boundary as exactness sources.

The branch now uses compile-time address-space selection, avoids staging IQ3_S/IQ3_XXS codebooks, restores the stock
final mixer by default and aligns SwiGLU/Q8_1 arithmetic.

An independent partially-resident RTX4090/IQ2_XS result now shows +5% short / +8% 32K / +16% 119K decode with matching
compared outputs.

Project-51 status remains conservative:
- #646 excluded from the 5070-Ti certified baseline;
- no TG planning credit;
- promotion requires independent 16-GB sm_120 partial-residency retest plus exact IQ3_S gates and soak.

### Agent-serving context admission should fit static max-token requests

Strata #694 shows a coding client can advertise a fixed 64K output allowance that makes a perfectly usable mid-context
prompt fail admission even though the real answer would be much shorter.

Project-51 serving profile now prefers `fit_max_tokens=true` for these clients, alongside explicit
`reasoning_budget_tokens`. Log requested max, fitted max, reasoning and answer tokens so a fitted request is not
mistaken for extra model context.

### Copy-from-context proposals become a planned coding-workload accelerator

TensorFold #319 demonstrates a workload-specific mechanism highly relevant to the user's brownfield work:
target-verified copies from existing context can accelerate file rewrite/copy-heavy responses ~3.7x while leaving
unrelated generation essentially unchanged.

For the custom M1 27B engine, this becomes a **later** optimization after base verifier/state correctness:
- detect long context matches;
- propose 16->32->64 copied rows;
- verify through the same target;
- fall back to MTP chains on breaks;
- benchmark real Playwright fixtures/config/code rewrites.

Do not fold copy-heavy effective TG into the generic 25-TG single-M1 target.

### Apple extended-context evidence further separates prefill admission from usable context

oMLX #4206 gets exact structured recall at ~510K on M5 Max 128GB, but an 800K request can complete prefill then add
15-25GB at first decode and die. A reproducible ~3x per-chunk allocation jump also appears exactly as prefill crosses
262,144.

This reinforces the existing Apple rule:
**context admission requires cold prefill + first decode/verify + continuation**, not a successful prefill alone.

No M1 numeric target transfer.

### Parser semantics remain a separate agent blocker

Strata #700, oMLX #4233 and MTPLX #588 add more evidence that literal tool tags and unclosed-thinking termination need
semantic parsing, not string replacement:
- a prose `<tool_call>` must not capture a later real call;
- an EOS inside an unclosed think block may be either a final answer or unfinished reasoning depending on output
  structure/tool markers;
- length truncation must remain distinguishable.

These cases join the existing #510/#525/#537/#572 parser gate.

**No fit/admission/stability/TG/PP probability, context-target, RX-bridge, or hardware-purchase change.**


## 2026-10-03 15:42 ET consolidation delta — exclude #646 on 16GB; streamed-KV baseline; RX producer becomes prefill-only first

### Strata #646 gets zero 5070-Ti planning credit until non-resident correctness is fixed

The resident CUDA optimization branch's original +39-72% numbers came from dual RTX3090s with fully resident
IQ2_XS. New evidence directly probes the regime closer to Project 51:
- RTX5080 16 GB, sm_120;
- partially resident Swift IQ3_XXS;
- 131K, spec4.

That branch crashes 3/3 under spec4 in the new staged IQ3_S codebook path; stock main does not. With staging worked
around, matched high-acceptance decode is modestly slower than main, and the zero-doorbell all-resident mechanism
never runs.

A separate dual-3090 IQ3_S result gets ~11-14% decode uplift but fails strict greedy equivalence against stock
0.1.38.

Therefore:
- no #646 speed credit on the single-5070Ti lane;
- do not use #646 in source/AA certification;
- re-open only after non-resident sm_120 crash and IQ3_S arithmetic/quality are independently requalified.

### Streamed INT8 KV is a required exact-box configuration feature

Strata #620 provides an exact 16GB Blackwell + 64GB host receipt:
- RTX5060Ti16 / IQ3_S / 131K;
- all INT8 KV resident in VRAM -> native head upload OOM at startup;
- `--kv-resident 32768` -> startup succeeds with useful expert cache and ~514 MiB free.

This does not lower the physical-fit prior because Project 51 already planned streamed KV. It makes the baseline
explicit:
- INT8 streamed KV;
- ~32K resident first;
- meaningful post-load VRAM reserve;
- no “full long-context KV resident on 16GB” arm in production certification.

### RX6800 prefill producer starts with no speculation

Strata #649 reports intermittent gfx1030 speculative verify hangs on RX6950XT/UD-Q4_K_XL at full-attention layers,
apparently around the CPU-pool/GPU-wait handshake.

Our RX6800 experiment does not need speculative decode to deliver its value. First proof is now:
1. target-only DASLab IQ3_S (or exact producer artifact);
2. MTP/spec off;
3. cold 16/32/64/96/128K prefill;
4. committed conv/recurrent/KV state export;
5. M1 import and continuation-equivalence.

Only after the bridge works do we test drafter/decode behavior on gfx1030.

### M1 custom effort stays focused on multi-row long-context verification

TensorFold #323's exact M2-Max Qwen3.8-27B DeltaNet one-row tuning improves isolated projections by 6-14%, but only
~0.8-2.2% on two short full-model decode prompts.

It is useful upstream evidence but reinforces priority:
- ride upstream MLX one-row/GDN improvements;
- bespoke Project-51 work goes to multi-row verify, MTP scheduling, quant mapping, state/cache lifecycle and
  long-context geometry first.

Single-M1 target remains 25 TG / 110 cold PP.

### Disk session persistence becomes a separate candidate from live parking

Strata #668 reports ~63K session restore in ~1.05 s vs ~25.5 s re-prefill, with the same next 32 token IDs, after
restart of the same engine/model/settings.

This is promising enough to track, but does not reverse the initial “conversation parking OFF” rule. Qualify session
files separately at 128K/200K/~250K with:
- full state/continuation parity;
- damaged-file refusal;
- version/model/config mismatch refusal;
- low-memory/disk preflight behavior;
- restore time and file size.

### Agent state must commit only outputs the client actually received

Strata #652 finds that current speculative final-window commit can include accepted draft tokens beyond max_tokens or
an end-of-turn. The next client-supplied history then fails to match the live session and may re-prefill.

Project-51 adds explicit max-token/EOT-inside-window tests: committed continuation state must correspond exactly to
the API-visible token sequence.

### Primary numeric planning remains unchanged

Strata #674 demonstrates IQ3_S/262K at ~95 TG on RTX3090Ti despite old Xeons/PCIe3, but the box has 24GB VRAM and
384GB RAM; it is speed/maturity evidence, not 64GB admission evidence.

Strata #618 shows Windows HIP at ~248K on R9700, but cannot transfer to RX6800.

TurboQuant #392 improves deep-spill transport/native-routing substantially; protected INT8/Q8 K remains the first
aggressive-production K choice.

**No fit/admission/stability/TG/PP probability, context target, or hardware-purchase change.**


## 2026-10-03 07:53 ET consolidation delta — continuation accounting, checkpoint admission, and snapshot de-duplication

### Reasoning-budget continuations need segment-safe usage accounting

Strata #615 demonstrates that 0.1.38 can combine original request prompt tokens with a continuation segment's cache
count, producing impossible API telemetry such as cached tokens greater than original input. Until the fix ships,
Project-51 must not use reasoning-continuation API usage counters as PP/context-accounting evidence.

Qualification adds:
- force at least one reasoning-budget continuation;
- compare native segment totals to final OpenAI/Anthropic usage;
- require original input/cache accounting to remain stable while generated/timing/I/O counters aggregate across
  continuation segments.

This is telemetry correctness, not a speed target change.

### Retained checkpoint count is part of admission

TensorFold #302 turns Flash-Next concurrent kept-state count into an explicit `--checkpoint-slots` admission input.
The physical GPU path is not yet validated, but the architecture is correct: more retained states must shrink the
admitted live window instead of silently consuming reserve.

Project-51 resident-agent capacity now explicitly budgets:
- active request context/state;
- retained checkpoint count and bytes;
- shared-prefix references/private suffix;
- pending snapshot/sidecar bytes;
- restore scratch/transients.

### Snapshot sidecars must not duplicate paged KV

oMLX #4081's aligned 131072-token/two-worker follow-up removes exactly 8 GiB of duplicated KV from each fresh terminal
snapshot (8.1434 -> 0.1434 GiB sidecar) in the candidate path.

The total process-memory improvement belongs to a larger patch series and is not a single-change speed/quality claim.
The durable architecture rule is nevertheless direct:
- if paged KV is already durable/addressable, a terminal or parking sidecar stores references/metadata plus only
  continuation state not represented there;
- do not serialize a second full KV image per resident agent;
- restoration must still prove fresh-vs-resumed continuation equivalence and corrupted/missing backing-page failure.

This strengthens resident-agent capacity prospects without changing numerical M1 targets.

### Draft vocabulary tuning becomes workload-weighted, not size-minimizing

TensorFold #273's in-window discussion reports a 40,960-id frequency-ranked Flash-Next draft list preserving 98.8%
of correct drafts and improving geometric-mean throughput ~1.8%, but code regressed ~1.8%. A hybrid list retaining
the code tail is proposed.

For Project-51's coding/QA workload:
- optimize accepted useful tokens per verifier millisecond on our corpus;
- protect code/tool/CJK tokens that materially affect acceptance;
- never adopt a globally smaller draft vocab solely from aggregate speed.

### Existing high/xhigh reasoning-budget rule gets independent support

Strata #617 shows a V100 field case where 5K and 15K max-token requests both exhausted the full allowance in reasoning
with empty visible output; a 4K reasoning budget forced a final answer. This validates the existing Project-51 rule
to set an explicit high/xhigh reasoning budget and adds a “final answer survives budget rollover” soak assertion.

**No primary Windows, single-M1, RX-prefill, context, hardware-purchase, or TG/PP target change.**


## 2026-10-03 07:00 ET consolidation delta — PLE equivalence correction; upstream MLX gains; RX 27B implementation path strengthens

### PLE: FP8 is practical, but BF16 remains behaviorally distinct

Strata #586 supplies a direct fixed-residency BF16-vs-FP8-vs-IQ4_NL experiment. BF16 and FP8 diverge within roughly
four verify windows on all eight prompts in the reported sweep; median teacher-forced KL BF16-vs-FP8 is ~0.011,
while IQ4_NL-vs-FP8 is ~0.023.

This corrects the prior over-strong wording that FP8 looked essentially source-equivalent.

Canonical PLE roles are now:
- stock IQ4_NL: compatibility/capacity baseline;
- **FP8: practical production-fidelity candidate**;
- **BF16: exact source-value control / quality-ceiling arm**.

FP8 remains attractive because it recovers more of the gap from IQ4_NL and costs ~51 GB disk instead of ~102 GB
for BF16, while reported runtime cost is within noise. But production choice requires task/agent evaluation; KL does
not establish which table is behaviorally better.

### Custom M1 27B engine should ride current MLX primitives and specialize only where needed

MLX #4596 merged a generic two-pass SDPA unroll with large M1-Pro improvements at long context (up to ~1.5-1.7x on
some generic 32K shapes). Qwen3.8-27B's exact GQA6/head256 shape is not measured, so no target movement.

MLX #4598 adds a medium-alignment gather-QMV path with M1-Pro gains of roughly:
- Q4 target shape: +10%;
- Q5: +21%;
- Q6: +16%;
- Q8: +12%.

Therefore the Project-51 M1 engine is **not** a clean-room GEMV project. Base it on current MLX and spend bespoke
effort on:
- Qwen3.8 multi-row long-context GQA verify;
- exact per-tensor DASLab/ByteShape quant mapping;
- MTP/DFlash scheduling;
- resident-prefix/state lifecycle;
- deterministic parser/agent serving.

Single-M1 working target stays 25 TG / 110 cold PP.

### DASLab IQ3_S-MTP becomes the first production-like 27B artifact

Recovered Hugging Face evidence confirms the `-mtp.gguf` builds contain the MTP head directly. IQ3_S-MTP is ~12.1
GB, only ~0.3 GB above target-only IQ3_S.

Use:
- IQ3_S-MTP as first production-like M1/RX test;
- IQ3_S without MTP as target-only control;
- IQ3_XXS-MTP as speed/capacity control;
- ByteShape quality/speed siblings as alternate allocations.

### RX6800 prefill producer now has a real ROCm 27B codebase to mine

TensorFold #100 demonstrates Qwen3.8-27B + DFlash2 on ROCm, including chunk/resume and drafted-vs-serial tests, on a
much stronger R9700 32-GB card. TensorFold #144 adds a ROCm GGUF path with fast W8A8 prefill on Strix Halo.

Do not transfer their rates to RX6800. The durable change is implementation risk: Project 51 can port/mine an
existing ROCm 27B execution path instead of designing the producer from scratch.

The RX producer still earns no target credit until exact gfx1030 + DASLab IQ3_S-MTP cold PP and HIP->M1
continuation-state handoff are measured.

### Dense-27B compressed KV starts at INT8/Q8

TensorFold #247 shows INT8 KV materially lowers long-context dense-27B attention cost while preserving prompt speed
and passing the reported needle/task samples. It is not source-equivalent proof, but it is the right first compressed
KV control for Project-51's dense lane before Turbo3/4-class experiments.

### Primary Windows planning remains unchanged

Strata #608's new 204800 option reinforces 200K as a comfortable fallback, but its setup estimator remains
deliberately conservative on 64-GB IQ3_S systems. It is not a new physical failure receipt.

Strata #603's large-context PP gain applies to the old/pre-Hopper top-k path; the RTX5070Ti uses the sm_90+ cluster
path and does not inherit those percentages.

Strata #577 is a mapped UD-Q4 file-tier regression; native IQ3 packs improved in the reporter's same 0.1.38 tests.

Strata #606 adds a worthwhile repeated-token/non-finite canary to soak testing, but the report is confounded by a
large VRAM overclock and an old engine, so no stability-prior change.

**No primary fit/admission/stability/TG/PP target or hardware-purchase change.**


## 2026-10-02 23:26 ET consolidation delta — Strata 0.1.38; custom M1 27B verifier lane; RX prefill experiment formalized

### Strata 0.1.38 is the current baseline

The 0.1.38 release commit was created at 2026-10-02 20:54:11 UTC and was missed by the preceding watch pass.
It becomes the exact-box baseline.

The release bundles several known prompt-path improvements (#372/#374/#413/#452), Q5_0 GPU experts, IQ4_XS AVX2
experts, unbuffered Windows loading and peer-device support. No new exact 5070-Ti/IQ3_S/native262K controlled ladder
lands in this pass, so physical-fit/admission/stability/TG/PP planning priors remain unchanged.

Open #510/#525/#537/#572 parser/tool fixes are not credited as shipped merely because they target 0.1.38.

### Single-M1 Qwen3.8-27B is now an explicit custom-engine optimization lane

Recovered MTPLX #506 evidence isolates a concrete pre-M5 long-context bottleneck:
- the packed-GQA q=2..4 verify kernel designed for long dense KV never dispatches in the measured path;
- context-dependent verify traffic scales with MTP draft depth;
- production M3-Max telemetry falls from ~32.9 TG at 4-16K to ~20.2 TG at 64K+;
- the reporter estimates a correct one-sweep verify path could yield ~+30% at 64K and ~+39% at 88K.

Those uplift numbers are estimates on M3, not exact M1 measurements, so the canonical single-M1 25-TG / 110-PP target
does not move.

However this materially changes implementation priority. A Project-51 M1 27B engine should:
- treat multi-row full-attention/GQA verify as a bespoke kernel, not a generic SDPA fallback;
- ensure one long-KV traversal serves the whole accepted/drafted row block;
- benchmark q=2/3/4 and wider DFlash-style blocks;
- log dispatch counts/fallbacks;
- run a 16/32/64/96/128K context ladder with acceptance and total verify-cycle time.

The old MTPLX 2.11.1 semantic-corruption reports (#459/#464) were an M5 NAX kernel accidentally enabled on M1-M4
and were fixed in 2.11.2; do not treat them as evidence that MTP itself is unsafe on M1.

### RX 6800 is promoted to a formal dense-27B prefill-producer experiment

Strata's current RDNA2 documentation now gives a strong gfx1030 anchor:
- RX6900XT-class / 63-GB host / full 131K Flash-Next: 38-42 TG;
- ~330-339 PP with 8K prompt chunks;
- plain hipBLAS, because gfx1030 has no hipBLASLt kernels.

The maintainer additionally reports an exact RX6800 Windows result reaching ~42 TG on 0.1.37 after the current HIP
path improvements.

Separate llama.cpp evidence shows Qwen3.8-27B Q4_K_M on a dual RX6800XT+RX6800 setup at ~230 cold PP for a fresh 15K
prompt. This does not establish single-card PP, but proves dense-27B execution on RDNA2 and provides a scale anchor.

Because DASLab IQ3_S (~11.8 GB) / IQ3_XXS (~10.1 GB) and similar ByteShape packs fit inside one 16-GB RX6800, the
user's Linux RX6800 is now worth testing as a **cold-prefix producer** for a tuned M1 decoder.

No production PP credit yet. Required gates:
1. single-RX6800 local 16/32/64/96/128K cold PP on the exact candidate quant;
2. export of all continuation state, not KV alone;
3. committed-frontier metadata and tokenizer/model identity;
4. import into the M1 engine;
5. Mac-native-vs-imported continuation equivalence;
6. transfer time included in end-to-end TTFT.

### Cross-engine handoff is feasible but HIP->M1 remains unimplemented

TensorFold #77 already established that Qwen3.8-27B CUDA conv/recurrent/KV state maps directly into the corresponding
MLX caches with only batch/axis layout changes. The issue moved implementation to MCDMA rather than rejecting it.

MCDMA has since run a smaller Qwen3-4B Spark-prefill -> Mac-decode request end-to-end, moving ~2.17 GiB in 0.48 s over
RDMA. That is architecture proof, not an RX6800 transport measurement.

Project-51 keeps the existing 32K -> 96/128K bridge qualification sequence and adds HIP/RDNA2 as a producer candidate.
No RX->M1 latency credit is granted until the exact transport and state contract are measured.

**Primary 5070-Ti fit/admission/stability/TG/PP priors, native262K target and hardware-purchase decision remain unchanged.**


## 2026-10-02 20:20 ET consolidation delta — Apple TQ works but does not buy ceiling by arithmetic; hot VRAM release stays out of baseline

### Apple QSA TurboQuant is now measured, but capacity credit requires cold-prefill proof

oMLX #3436 now has live M4 Pro / 64-GB evidence that real QSA TurboQuant works:
- ~84,839-token request;
- measured memory ~55.8 GB at the BF16/full-precision prefill peak;
- ~49.2 GB after 4-bit QSA KV conversion;
- exact needle retrieval at ~64K in the reported test.

The important negative result is stronger than the post-prefill saving: the author also tested quantizing during
prefill and **it did not move the practical context ceiling**. Project-51 therefore does not award context-capacity
credit from KV bytes alone. A compressed-KV lane must prove lower **cold-prefill transient peak** on the actual runtime.

oMLX #3437 independently walks a previous single-64GB Apple ~200K+ projection back to a measured ~121-122K ceiling
for Flash-Next oQ2 with streamed experts on one 64-GB M4 Pro. Chunked-prefill transient memory, not resident expert
weight arithmetic, is the limiting wall.

This does **not** lower the dual-M1/TB4 target: it is a different machine/topology/runtime/quant. It does remove a
bad inference path. The dual-node 200K+ target must be established by a true two-node cold admission ladder rather
than extrapolating from streamed weights or TurboQuant cache size.

### Strata hot expert-cache release is useful but excluded from certification

Strata #563 can unmap the expert-cache VRAM while leaving the model/session loaded and refill it later at the same
virtual addresses. The reported 3090 test gives back 14.5 GiB in ~50 ms and refills in 1.7-2.5 s with byte-identical
slots over three cycles.

However, a refill while another Windows application still occupies the card can trigger WDDM shared-memory spill and
drop decode to ~10-17 TG. Keep the feature OFF for the primary Project-51 baseline. If later enabled for workstation
sharing, admission after refill must verify dedicated/shared VRAM before servicing inference.

### Correct a TensorFold resume interpretation

TensorFold #287 demonstrates that an earlier 32K "resumed turn re-prefills" result was caused by **editing the tail of
the last message**, not by an ordinary append-style multi-turn resume. Ordinary append resumes were already fast on
0.6.2; the PR adds an earlier checkpoint specifically for tail-edit clients.

Do not use that old benchmark as evidence of general Mac resume failure. Separate >100K retention/admission evidence
still justifies the broader Project-51 resume-equivalence gate.

### Restore should validate before becoming serviceable

vLLM #59832 adds a private recovered-output canary before a snapshot-restored engine opens HTTP. Carry this design
principle into future Strata conversation-cache qualification: a restored 200-262K agent state should pass a known
deterministic continuation canary before it is admitted as production state.

**Primary 5070-Ti fit/admission/stability/TG/PP priors, native262K target and hardware-purchase decision remain unchanged.**


## 2026-10-02 19:25 ET consolidation delta — FP8 PLE becomes preferred fidelity candidate; agent/parser and deterministic-residency gates tighten

### PLE precision is now a first-class quality lever

Strata #464 now carries stronger evidence that checkpoint-native PLE precision matters materially:
- stock IQ4_NL vs BF16 first-window KL is reported at 0.156 / 0.0030 / 0.220 on 2K / 16K / 37K prompts, with the
  top token unchanged in each probe;
- an independent 0.1.37 / RTX5090 NVFP4-derived measurement reports answer-level FP8-vs-BF16 median KL ~0.00087,
  on the same scale as BF16-vs-BF16/cache-size noise (~0.00080);
- BF16 prompt cost remains within roughly +/-2.3% of stock IQ4_NL through a 232K-class sweep.

This does **not** prove FP8 PLE equivalence on the exact IQ3_S target. It changes the qualification order:
1. stock IQ4_NL PLE for compatibility/performance;
2. **native FP8 PLE as the preferred production-fidelity candidate**;
3. BF16 PLE as the source-of-record control.

The exact IQ3_S lane must still measure long-agent KL/logit/top-flip/trajectory behavior. The important engineering
point is that PLE fidelity can likely be improved without increasing the 54.8-GB transformer arena or breaking the
native262K physical-fit case.

### Controlled quality runs must keep adaptive residency frozen

Strata #463 now has independent evidence that the nonblocking adaptive-swap timing can fork greedy output.
Strata #550 adds a second race: the expert-residency table itself is uploaded on a legacy stream and can be read from
a non-blocking compute stream before DMA completion after swap/trim/refill.

Therefore the Project-51 AA/source-certification lane explicitly keeps:
- `--adapt-swaps 0`;
- deterministic/fixed expert cache placement;
- `--pcie-frac 0` for the strict arithmetic gate;
- fresh process / prompt cache off where already specified.

Adaptive residency is qualified later as a production-performance mode, not allowed to contaminate the fidelity
baseline.

### Agent parser certification is now a discrete blocker independent of hardware viability

Strata #537 reproduces, on v0.1.37 + IQ3_S, both:
- quoted/self-generated `</think>` text ending or leaking reasoning incorrectly;
- unfinished tool-call structures disappearing behind an empty clean-stop response.

vLLM #59821 independently shows the other side of the parser ambiguity: a quoted `<tool_call>` inside reasoning must
remain reasoning while a genuine implicit-end call must still execute.

The Project-51 agent parser suite must therefore test literal and generated think tags, quoted tool markup, genuine
implicit tool calls, malformed historical calls, unfinished current calls, and ordinary well-formed tool loops.
Do not call the local runtime production-agent-ready until these pass, even if raw model/runtime stability is good.

### sm_120 custom-build sanity becomes mandatory before interpreting PP

Strata #542 shows a CUDA 13-header / CUDA12-runtime ABI mismatch can make shared-memory capacity read as 1 byte,
silently disable IQ MMQ, and cut prefill roughly 4x. The official prebuilt was not the failing path.

Any custom 5070-Ti build must record linked/runtime CUDA, sanity-check GPU properties and reject impossible values
before a PP measurement can enter Project-51 planning.

### Long-context restore remains a separate qualification target

New official-v0.1.37 Windows data in Strata #189 shows correct 57.7K conversation-cache restore on an RTX4070 Laptop /
64GB system, so #528 is not evidence that all parking is broken. But #528's ~100K RTX5090 restored-decode collapse
remains unresolved, and mlx-serve #706 independently reports one corrupted Flash-Next hot-cache restore on M5 Max.

Initial production baseline therefore still leaves conversation parking OFF. Resume equivalence must be proven at the
actual 200-262K agent regime before parking earns production status.

**No physical-fit, admission, zero-stall, TG/PP-center, context-target or hardware-purchase change.**


## 2026-10-02 16:03 ET consolidation delta — 0.1.37 self-healing arrives; parking disabled; xhigh budget made explicit

### Strata 0.1.37 becomes the exact-box baseline

The 0.1.37 release commit was created before the previous hard boundary but was missed by that pass. A new strict-window
maintainer update on #481 confirms that 0.1.37 is the release carrying the server-side safety net.

The implementation ends a request whose engine goes silent for too long, kills the engine, and lets the next request
restart it. The default silence threshold is 300 s, with larger allowances while long prompt chunks are being read.

The underlying #481 server/engine lost-step root cause is still open and there is no real post-release recurrence/soak.
Therefore:
- physical fit stays ~95%;
- Windows full-context admission stays ~90%;
- 8 h zero-stall stays ~75%;
- 24 h zero-stall stays ~55%.

Replace the old ambiguous "<60 s built-in recovery" planning line with two clearer claims:
- **automatic #481-style containment/no-manual-service-restart: ~85% planning confidence**;
- **sub-60 s recovery: not yet qualified and not the shipped default** (default detection is 300 s).

Production qualification should lower `engine_silence_s` only after checking cold/slow-prompt behavior, then measure
stall->error, next-request->READY, prefix restoration/re-read and whether any human action is required.

### Conversation parking is not production-safe yet

Strata #528 reports a severe restored-conversation decode regression on 0.1.36 / Windows / RTX 5090 / IQ3_XXS:
roughly **18-31 TG after parking restore versus ~87-116 TG using ordinary prompt reuse** on the same ~100K
conversation. Fresh ~100K decoding is also fast.

Until the restore path is fixed and qualified:
- set conversation parking/cache **OFF** in the first Project-51 production baseline;
- ordinary prompt/prefix reuse remains allowed;
- restore-vs-reprefill A/B becomes an explicit later gate.

This is an optional-feature performance failure, not evidence against native262K physical fit.

### High/xhigh needs an explicit reasoning budget

Strata #530 reports repeated high/xhigh requests ending at `max_tokens` with empty final content because reasoning
consumed the whole allowance. Older #123 confirms `reasoning_budget_tokens` is supported since 0.1.31 but is off by
default.

Project-51 high/xhigh requests now require an explicit reasoning budget until Strata supplies a safe default/warning.
Record `finish_reason`, reasoning-token count and visible-answer-token count during certification. Do not diagnose an
empty length-terminated response as an IQ3_S quality failure until this configuration error is excluded.

### Agent surface gets one more vision-tool gate

Strata #529 shows that an Anthropic `tool_result` containing an image can lose the image before the vision encoder.
The open patch fixes the Claude-Code `Read` screenshot path. If screenshot-driven QA enters the certification suite,
#529-equivalent behavior must be present.

**No TG/PP center, native262K target, protected-K policy, physical-fit prior or hardware-purchase change.**


## 2026-10-02 15:02 ET consolidation delta — 0.1.36 baseline; #481 still pending; agent-tool parser gate added

### Current exact-box baseline is Strata 0.1.36

Recovered release evidence shows engine 0.1.36 existed before the previous pass's cutoff. The prior watch chain's
"0.1.35 latest" statement was stale.

0.1.36 becomes the current exact-box qualification baseline. Its release commit includes cancelled-prompt accounting,
draft-head failure guidance, update scripts and learned expert-profile persistence. The subsequent 0.1.36 speed merge
adds RTX-50-class decode kernels and optional fused native-IQ prompt experts.

The release commit does **not** include #481's server/engine lost-step recovery, and #481 has no post-boundary
confirmation that 0.1.36 fixes it. Keep:
- IQ3_S/native262K physical fit: ~95%;
- Windows full-context admission: ~90%;
- 8 h zero-stall: ~75%;
- 24 h zero-stall: ~55%;
- current-release built-in <60 s recovery: ~55%.

### RTX-50 decode work is favorable but does not justify an IQ3_S TG-center move yet

The 0.1.36 cluster kernels are bitwise against the prior QSA top-k / greedy argmax paths in their parity harness.
On an RTX 5070, QSA top-k kernel time drops from roughly 200 -> 22 us at 262K and greedy argmax from ~39.6 -> 5.9 us.

This is exactly the right GPU generation for the user's 5070 Ti, but these are subphase numbers.
Do not convert them directly into full-request IQ3_S TG. Measure on the exact box first.

### Keep STRATA_PF_FUSED=1 out of the source-certification baseline

The optional native-IQ fused prompt kernels do not help IQ3_S on the published exact RTX 5070 A/B:
~ -0.2% at 4K and -1.4% at 32K. The fused path is numerically close to the default but not bit-identical; one IQ3_S
greedy comparison diverged after a 31-token common prefix.

Therefore:
- canonical IQ3_S certification uses the default native-IQ prompt path;
- STRATA_PF_FUSED=1 is a separate performance/quality experiment only;
- no PP-center change.

### Add agent tool-call parsing to the production-readiness gate

Strata PR #525 documents a real Qwen3.8-Flash-Next failure mode where a tool call begins before the model emits
`</think>`; the current parser can then emit the complete tool call as reasoning and an agent silently stops because
it sees no executable call.

The open patch treats `<tool_call>` inside reasoning as an implicit think end. This is directly relevant to the
user's long QA/coding-agent workload.

Production-agent certification now explicitly requires:
- #510-equivalent safe handling of malformed/partial historical tool arguments;
- #525-equivalent reasoning->tool boundary handling;
- repeated long tool-loop replay under xhigh/high reasoning.

These are agent-surface gates, not reasons to lower physical-fit or raw runtime-stability priors.

### Apple adjacent runtimes reinforce the retained-context/accounting gate

TensorFold #271 and oMLX #4213 both show that a model's nominal/native context and host memory size do not guarantee a
large **resumable** agent window. TensorFold 0.6.0 can actually report a smaller retained window when the memory budget
is raised because its prefill chunk choice consumes more working memory; oMLX 0.7.0 can reject a ~139K Flash-Next
session through its dynamic guard on a 128-GB M5 Max.

No Windows/Strata target movement. Keep measuring cold admission, retained continuation state, restore, and subsequent
turn behavior separately.

**No hardware-purchase, native262K-context, protected-K, TG/PP-center, or fit-prior change in this consolidation.**


## 2026-10-02 12:59 ET consolidation delta — IQ3_S/full-context fit rises to ~95%; #500 headline de-risked

### Same-memory-shape IQ3_S evidence closes most of the remaining physical-fit gap

Recovered Strata #406 evidence includes a Windows user with **64 GB RAM + 16 GB VRAM + IQ3_S** who manually set
the context to 256K and reports that it works fine with only a slight performance hit. The original Linux/64-GB
IQ3_S reporter ran full native context with >6 GB free. Strata 0.1.33 then changed setup to preserve a user-selected
262,144 context rather than forcibly reducing it to 128K.

This is not the user's exact RTX 5070 Ti, but it is the missing **same OS + same host RAM + same VRAM capacity +
same quant** memory-shape receipt. Combined with:
- exact 5070 Ti / ~63-GB Windows / native262K operation on IQ3_XXS (#31);
- IQ3_S through a real ~250K prompt on 11-GB VRAM (#469);
- exact 5070 Ti 257,466-token cold execution on IQ3_XXS (#200);

the Project-51 **IQ3_S/native262K physical-fit prior rises from ~90% to ~95%**.

Windows 16-GB/64-GB full-context admission planning confidence rises from **~85% to ~90%**.
This is still not exact-box certification: the user's own cold ~250K IQ3_S prompt must survive with measured RAM,
commit, hard faults, WDDM shared memory and late transient peaks.

### #481 now has a planned recovery path, but do not pre-credit an unreleased fix

The maintainer resolved #481's stack to an untimed condition-variable wait where engine and server appear to have
lost step. The next release is intended to restart the engine when a request has no output for too long or a stop is
never acknowledged.

Until that release ships and is soaked, keep:
- 8 h zero-stall: ~75%;
- 24 h zero-stall: ~55%;
- current-release built-in <60 s recovery: ~55%.

Once the release lands, immediately test the exact #481 stress shape: long xhigh thinking, heavy retained prefix,
abort/cancel, immediate next request and repeated tool turns.

### #500 remains a mechanism candidate, not a throughput prior

An independent RX 7900 XTX / IQ3_S measurement of PR #500 reports roughly -2.3% decode and -0.6% 32K prefill.
On that machine the quant segment is too small for the extra pool-phase protocol to pay.

Therefore the original +69-78% result is explicitly **excluded** from Project-51 TG forecasting.
Retain the patch only as an exact-box A/B candidate; the user's Ultra-7/DDR5 host may behave differently.

### Low-bit MTP exactness remains a first-class quality gate

oMLX #4209 reports that a uniform 4-bit Qwen3.8-Flash-Next checkpoint changes greedy output with Lightning MTP on
versus off, while a 5-bit checkpoint is byte-identical on the same four prompts.

Do not transfer this as a Strata defect. Carry the architectural lesson: the production quant must pass exact
plain-vs-MTP continuation checks on the served runtime, especially at low precision.

**No mature TG/PP center, hardware-purchase decision, protected-K policy or native262K production target changes.**


## 2026-10-02 10:24 ET consolidation delta — oMLX gets a real Flash-Next TQ-QSA branch; Strata CPU lever corrected

### oMLX now has a direct Qwen4Exp / Flash-Next TurboQuant-QSA integration branch

oMLX PR #4206 is the first source-visible adjacent-runtime implementation in the watch chain that wires TurboQuant
through Qwen4Exp's QSA path rather than treating it as generic dense-attention KV only. The diff adds
`TurboQuantQSAKVCache`, QSA-aware block/prefix-cache payload reconstruction, and fused TQ-enabled prefill plumbing
for both NAX and simdgroup paths. The PR also adds YaRN handling above the native 262,144 window.

This is **open / unmerged**, has no M1 Max receipt and has no Project-51-grade long-agent quality/KL result.
Its M5-Max 1M/TQ4 claim is outside the production target. Project-51 therefore adds #4206 as the active Apple
TurboQuant-QSA research branch but keeps **native262K first** and requires an exact M1/simdgroup PP/TG + fidelity run
before any dual-M1 target changes.

This does not change the Windows plan: stock Strata INT8/K8V4 first, custom TurboQuant only if measured headroom
requires it.

### Strata's CPU-pool bottleneck is real, but host-thread pinning is not the lever

Strata #494 established that the CPU expert pool can consume about half a fresh verify round on a constrained-GPU
host. PR #501 measured the proposed serve-host pin explicitly and found the thread was already pinned through the
session scratch; same-binary explicit-pin A/B was ~0 performance and the PR was closed unmerged.

Durable correction: do **not** carry "pin the serve host" as a speed target. The remaining CPU-side opportunities
are pool arithmetic, memory bandwidth, expert-cache behavior and serialized work between phases.

PR #500 identifies one such serialized phase: intermediate activation quantization between gate/up and down was
performed serially by the host and the patch parallelizes it through ExpertPool workers. The source mechanism is
credible. Its reported +69-78% end-to-end decode improvement is **not certified** because the performance arms also
change expert-cache hit rate (~80-85% -> ~93-95%) and MTP acceptance (50-60% -> ~61-68%). Those changes violate the
spirit of the fixed-residency A/B needed to isolate one arithmetic barrier.

Before using #500 numerically, rerun with fixed expert residency, adapt-swaps off, pcie-frac 0 for the deterministic
arm, prompt cache off, identical token stream, and direct phase timing.

### Another Windows 16-GB IQ3_S receipt, but no exact-box prior movement

Strata PR #499 runs IQ3_S on a Windows RX 9070 XT 16 GB with 128 GiB host RAM at a 65,536-token window. It reports
45.2 TG median decode, ~370 PP at 4K and ~602 PP at 32K, with a 46.84-GiB host expert arena and ~9.48-GiB GPU expert
cache.

This supports operational maturity of IQ3_S on a 16-GB Windows GPU but is neither a 64-GB-host nor native262K
receipt. The RTX-5070-Ti/64-GB physical-fit prior remains **~90%**.

### Compressed-KV lesson strengthens: native kernels/layout matter as much as bits

vLLM PR #59774 introduces a native RDNA3 3-bit KV backend and reports much faster 380K attention than its TurboQuant
K3/V4 control at roughly similar capacity, plus lower NLL drift for some formats. Those AMD numbers do not transfer to
CUDA/Strata.

The durable mechanism lesson is that a generic compressed representation can lose badly if the runtime pays
dequantization/metadata/synchronization costs. This further supports Project-51's order:
**measure Strata INT8/K8V4 first; only port TurboQuant if the capacity need survives measurement, and fuse it into the
actual QSA prompt/verify paths rather than treating compression alone as the win.**

**No canonical TG/PP center, fit/stability prior, hardware-purchase decision, protected-K policy or native262K
production target changes in this pass.**



## 2026-10-02 08:27 ET consolidation delta — transient/calibration gates tighten; MLX gets a batch-shape exactness gate

### Exact-box fit prior stays at ~90%, but the late-allocation gate gets stronger

Strata #486 is a new native-262K failure report on a very different topology: Linux, 2x modified RTX 2080 Ti 22-GB
cards, IQ3_XXS, vision enabled, layer split, INT8 KV and MTP spec4. A late ~1.43-GiB weight-arena cudaMalloc fails
at 262,144 and the host can become unresponsive; 204,800 is stable.

This does **not** reverse #469 or lower the current ~90% physical-fit prior for the user's single RTX 5070 Ti 16-GB /
64-GB, text-first IQ3_S lane. It does strengthen an existing rule: admission is not proven until a real ~250K cold
prompt survives its transient prefill/indexer/weight-arena peak. Keep the first exact-box run vision OFF and MTP OFF,
then add MTP.

### Do not trust a single automatic PCIe fraction on v0.1.35

Strata #485 measures the same RTX A3000 / PCIe 4.0 x16 host at 18.5, 6.9 and 5.8 GB/s across separate startup probes.
The low readings select pcie_frac around 0.12-0.15, while the host's decode calibration peaks around 0.35
(32.7 TG versus materially lower values around the under-selected region). Open PR #487 primes the link and uses the
median of five bursts.

Until a released baseline contains this fix, exact-box qualification records the startup probe on multiple fresh starts
and runs tools/calibrate.py when it is unstable. One auto pcie_frac value is not treated as hardware truth.

### CPU/DRAM path remains first-order on low-VRAM Flash-Next

Strata #489/#494 profile a 12-GB A3000 + i7-12850HX IQ3_XXS lane. In a fresh-decode window at hit_rate 0.354,
the CPU expert pool consumes 41.6 ms / 53% of a 78.1-ms round while the GPU term is 26.7 ms / 34%.
This supports treating the user's stronger Ultra-7/DDR5 host as a potentially material decode advantage over weak-host
receipts, but it is not an exact-box result and does not move the IQ3_S TG centers.

Open PR #484 also adds conversation-cache counters for prompt reuse, switch restores, parked slots, cache RAM and
evictions. Use them in the retained-prefix harness if/when they reach a stable release.

### Long-agent soak remains mandatory; cross-runtime evidence strengthens the stress shape

Strata #481 still has no identified fix. A second terse "me too" is not enough to move the ~75% / ~55% 8 h / 24 h
zero-stall priors.

vLLM #59768 is separate-runtime evidence: Qwen3.8-Flash-Next with MTP, 80K-185K agent requests, 92-98% GPU KV
pressure and a 74K-141K asynchronous CPU->GPU prefix restore repeatedly hits an illegal-memory-access crash.
Do not transfer this as a Strata failure probability. Add its **restore + high pressure + MTP + immediate decode**
shape to the Project-51 soak matrix.

### MLX certified comparisons gain a batch-shape determinism gate

MLX #4613 reports that 0.32.3 split-K quantized_matmul stores partial sums in the input dtype, so BF16/FP16 rounds
each partition before the final reduction. The split factor depends on M, and the report demonstrates the same row
changing when evaluated alone versus batched.

This is not Flash-Next quality evidence, but it can contaminate Project-51 MLX fidelity A/Bs. Certified MLX
comparisons now:
- pin the MLX revision;
- record batch/row shape;
- compare identical tokens alone versus batched;
- hold batching constant before attributing logit/trajectory differences to quant/KV changes.

### Apple MTP telemetry remains first-class

oMLX #4202 reports a custom-FP16 M2 Ultra lane moving from 0/12 to 9/12 MTP-parking events and roughly -10% median
decode at 32K/64K after a v0.7.0-based rebuild. The report is explicitly confounded and does not move dual-M1 targets.
It reinforces logging MTP engaged/parked state, acceptance and verify-cycle cost under a pinned runtime revision.

mlx-serve #687, updated in this window, further shows that cold PLE/n-gram page residency can dominate TTFT; its
large diagnostic gains were measured with warming disabled and the proper warmed A/B is still pending. Keep cold-table
startup and warmed steady-state measurements separate.

**No TG/PP center, hardware-purchase decision, TurboQuant order, K-precision policy or 262,144 production-context
target changes in this pass.**



## 2026-10-02 05:52 ET consolidation delta — IQ3_S 262K fit strengthens; long-agent stability weakens

### Physical fit moves upward

Strata #469 runs IQ3_S at native262K on an RTX 2080 Ti 11 GB. A real 250K cold prompt runs 466.6 PP / 31.8 TG; the
250,463-token follow-up reuses 249,993 tokens and begins answering in 4.55 s. Engine RSS remains roughly
**52.3-52.9 GiB**, with 3.09 GiB of streamed KV pinned in host RAM.

The host has 128 GB, so this is not an exact 64-GB-host proof. However, the target 5070 Ti has 5 GB more VRAM for
expert residency. Combined with v0.1.35's Windows low-RAM/resident-tier fix, the physical-fit/admission prior for
**5070 Ti 16 GB + 64 GB + IQ3_S + native262K** rises to **~90%**.

### Production stability moves down

Strata #481 reports repeated permanent deadlocks on a 5060 Ti 16 GB / 64 GB / Windows coding-agent box under
34K-85K heavy-prefix prompts and long reasoning streams. The watchdog does not fire and the Python server does not
recover after the engine is killed without a full service restart.

At this cutoff no v0.1.35 fix is identified.

Planning confidence:
- 8 h zero-stall soak: **~75%**;
- 24 h zero-stall soak: **~55%**;
- Windows auto-admission: **~85%**;
- built-in recovery under 60 s: **~55%**.

The exact-box soak must include long xhigh/high reasoning, tool loops, prefix reuse, cancellation and immediate retry.
Use an external supervisor for early production testing.

### BF16 PLE becomes a first-class fidelity control

Strata #464 can stream the checkpoint's original BF16 PLE table. It is 102.4 GB on disk versus 28.8 GB for the
DASLab IQ4_NL PLE, but the reported prompt-speed difference is within about ±2.3% across 9K-237K.

Representation changes are nontrivial: 14.6% of measured routing entries differ and every probed first-window logit
differs (mean absolute delta ~0.22, max 1.69). No accuracy result proves BF16 better.

Add BF16 PLE as a **source-of-record AA/agent control**; keep IQ4_NL production-default unless the control shows a
meaningful end-to-end gain.

### Draft-vocab size becomes an exact-box headroom lever

Strata #474 reports IQ3_S/262K on a 12-GB RTX 3060 failing MTP startup with the default CJK draft head (~348 MiB),
then starting with the English head (~133 MiB). For the user's work/code lane, the English draft vocabulary is the
first emergency VRAM lever if MTP cannot bind. Keep the larger vocabulary for multilingual qualification.

vLLM #59740 independently validates reduced Flash-Next draft vocabulary as a real mechanism, but its measured speed
gain is not transferred to Strata.

### Adaptive-residency exactness remains gated

Strata #462/#463 localize an adaptive expert-copy race that changes CPU-vs-GPU execution and can fork greedy output.
The proposed wait makes the reported test reproducible at under 0.3% cost, but #463 remains open at this cutoff.

Certified P51 comparisons continue to disable adaptive swaps and freeze residency.

### Agentic IQ3_S receives one useful but small receipt

Strata #483 reports a small semver coding-agent task on 2x 5060 Ti 16 GB: IQ3_S medium and xhigh both score 55/55,
while Qwen3.8-27B Q6 xhigh also scores 55/55 but takes about twice as long in that one run. This supports practical
agentic viability but is n=1 on a ceiling task, so no AA/intelligence-prior movement.

### Extreme context remains out of scope

Strata #466 demonstrates IQ3_S at roughly 1.048M real prompt tokens under YaRN x4 on a 5090/122-GB host. Project-51
stays at **native262K**.

**Mature TG/PP centers remain unchanged.**


## 2026-10-02 00:18 ET consolidation delta — Strata 0.1.34, exact 5070-Ti prompt receipts, full-window IQ3_S

### Strata 0.1.34 is now the exact-box baseline

v0.1.33 made the 64-GB setup policy advisory: an explicit native 262,144 context is kept instead of being forced down
to 128K, resident-budget clamping is hardened, and the v0.1.32 Windows vision helper regression is fixed. v0.1.34 adds
the MMQ tile fallback and fast cancellation of disconnected requests while retaining the v0.1.33 answer/speed gate.

Project-51 can therefore request native 262K through setup directly. First qualification remains text-only to maximize
VRAM/expert-cache headroom, but vision is no longer excluded because of the v0.1.32 AVX-512 bug.

Deterministic server A/Bs now freeze all known state-dependent arithmetic:
**fixed expert cache, --prompt-cache 0, --adapt-swaps 0, --pcie-frac 0, STRATA_IQ_MT_MIN=1**, plus fresh process
state when testing persistence itself.

### Exact RTX 5070 Ti 16-GB prompt-path evidence now brackets the weak-host floor

Strata #439/#452/#453 all use an RTX 5070 Ti 16 GB on PCIe 3.0 x16 with a Ryzen 5900XT and DDR4-2133. That host is
materially weaker than the user's DDR5 Ultra-7 box.

On IQ3_XXS:
- grouped native expert gathers move a roughly 30K prompt **1,633 -> 1,702 PP** and are reported bit-identical;
- Q4_0 streamed-KV tensor-core prompt attention moves 8K-30K prompts from roughly **1.58-1.60K** to
  **about 1.88-1.90K PP**, with 15/15 needle passes but non-bitwise continuations;
- batched MTP-draft writes into the streamed KV ring give a repeatable **+4.6-4.7%**, reaching roughly
  **1.73-1.76K PP** in its independent A/B, with reported decode samples around 46-60 TG.

Do not sum these gains: the combined arm was not measured. Do not replace the canonical PP centers: older exact-card
receipts still show about 3.0K around 60K and 2,668 PP at 257K on a faster host. The durable conclusion is that
**host/link bandwidth plus prompt-path implementation can move same-GPU PP by nearly 2x**, so exact-box measurement
remains mandatory.

### IQ3_S now has a real prompt at the edge of the native window

Strata #440 runs DASLab IQ3_S on one RTX 5090 / 96-GB host at max-context 262,144. Needle tests use
**261,669-261,670 actual prompt tokens** and pass 9/9 across 32K/128K/256K and three depths. The same report measures
6,004 PP / 125 TG at its 128K speed point with the larger prefill chunk and 75-76% MTP acceptance.

This materially strengthens IQ3_S/full-native runtime maturity. It does **not** resolve the user's admission question:
the missing proof is still IQ3_S on **16 GB VRAM + 64 GB RAM** with real Windows desktop headroom.

### Long-context peak memory includes transient QSA/indexer scratch

llama.cpp #29825 halves Qwen4Exp indexer-score compute-buffer use: 11.7 -> 5.6 GiB at 262K/ub4096 in its reported
geometry, without a PP/TG change. #29827 shows a separate quantized-KV FA conversion buffer can reclaim hundreds of MiB
when bounded.

Project-51 admission accounting must therefore report:
- steady weights/expert cache;
- resident + host KV;
- MTP/draft state;
- QSA/indexer structural state;
- **peak prompt/indexer/convert scratch** at the chosen chunk size.

A configuration that fits at idle but OOMs during large prompt chunks does not pass the 262K fit gate.

### TurboQuant active plan protects K

The legacy K6/V4 ladder is superseded. TurboQuant's current high-GQA safeguard upgrades symmetric Turbo K to Q8 at
GQA >= 6, and Flash-Next is 12:1. Current Strata also has a strong existing INT8-K/K8V4 path.

Active custom sequence, only if stock controls still need more margin:
1. INT8 K/V fidelity control;
2. K8V4 built-in capacity control;
3. optional Q8/INT8-K + Turbo4-V parity bridge;
4. **Q8/INT8-K + Turbo3-V** capacity candidate;
5. compressed/symmetric K only as a research arm after direct long-context KL/logit/agent evidence.

The old K6/V4 quality prior is retained only as historical research context; it is no longer the production candidate.

### TensorFold stable advances to 0.6.1; Apple idle residency becomes a gate

TensorFold 0.6.1 reports up to about 10% one-stream Flash-Next long-context improvement on an M3 Ultra and adds more
CUDA prefix/fork reuse. This does not move dual-M1 targets.

MLX #4609 shows wired memory can be reclaimed after only a few seconds of GPU idle, making the next compute several
times slower in the reporter's test. Project-51 Apple agent certification now includes idle 2s/10s/60s -> next-turn
TTFT/residency, with a runtime heartbeat A/B when available.

A logical cached state is not a production-warm resident agent if macOS has evicted the backing pages and the next
turn must pay a large residency fault.

### Recovered older exact-GPU decode anchor

Strata #127, created Sep 29, ran three independent RTX 5070 Ti 16-GB IQ3_XXS lanes with 262K configured context.
Each completed a real roughly 141K-145K request at **78.4-80.1 TG**. This strengthens the exact-GPU deep-context
decode anchor but does not prove the user's 64-GB host, since the multi-lane system uses a shared host arena.

**Canonical numerical targets remain unchanged.**


## 2026-10-01 15:49 ET consolidation delta — v0.1.32, native-262K IQ3_S feasibility, and Turbo-K demotion

### The exact-box experiment order changes: stock IQ3_S first, TurboQuant second

Recovered TurboQuant source materially changes the proposed KV-port order. The current TurboQuant branch automatically
upgrades symmetric Turbo K+V requests to Q8 K when GQA >= 6 unless its safeguard is explicitly disabled. Its source
comment cites catastrophic Turbo3-K perplexity on a 7:1 Qwen case. Flash-Next's QSA geometry is 24 query heads / 2 KV
heads = 12:1.

TurboQuant PR #197 independently reports that Q8 K + Turbo4 V reduces mean KLD by ~26% versus symmetric Turbo4 and
describes K as the dominant KLD side. Current Strata prompt/verify code also favors an INT8 K path: K8V4 composes INT8 K
with compressed V and stays eligible for the optimized K path, while q4 K disables important prompt/verify fast paths.

Project-51 planning change:
- first prove **IQ3_S + native 262,144** using stock Strata memory/KV modes on the exact 5070-Ti 16-GB / 64-GB box;
- only if KV/expert-cache pressure remains material, prototype **INT8 K + Turbo3 V**, with MTP/draft KV kept INT8;
- symmetric Turbo3 K+V is a research arm, not the production default.

This changes implementation order, **not canonical numerical targets**.

### Native-262K IQ3_S on 64 GB is more plausible, but exact 16-GB-GPU proof is still missing

Strata issue #406 gives direct 64-GB host evidence: an IQ3_S user with 32 GB VRAM reports setup forcing 256K down to
128K, while a manual run-script edit served full native ~256K with >6 GB RAM still free. The extra context reportedly
cost about 1.8 GB over 128K.

This proves setup's conservative cap is not a physical impossibility result. It does not prove the user's 16-GB GPU,
where less expert mass can stay in VRAM and more must fit in host RAM.

Issue #392 adds real coding-agent IQ3_S evidence on 2x 5060-Ti 16 GB / 128 GB RAM: ~47 TG remained around 75K context
during Forge sessions, with hundreds of tool calls. Useful operational evidence, but not an exact-box quality or speed
receipt.

Qualification priority remains **single 5070 Ti + 64 GB + native 262K**, vision off, before buying another GPU or
writing a custom KV codec.

### Strata v0.1.32 is now the text baseline, with a Windows vision exclusion

v0.1.32 published in the strict window. The release includes multi-GPU prompt-path fixes and reports default Q2/IQ3_S
decode +1.5-3.8% versus 0.1.31 at equal expert slots in maintainer testing.

Immediately afterward, #411/#412/#419 established that the released Windows strata-vision.exe executes an unguarded
AVX-512 instruction on non-AVX512 CPUs. The main text engine falls back correctly and remains usable.

Project-51 therefore advances the **text baseline to 0.1.32** but keeps vision disabled on the user's Ultra 7 265F
until the helper is fixed and requalified.

### Memory admission and A/B methodology get stricter

Strata #380 demonstrates on Windows/RX6800 that using a free-VRAM figure which ignores the desktop can overfill the WDDM
budget, migrate engine allocations to shared system memory and make a larger apparent expert cache much slower. The
budget-aware path measured 41.4 TG versus 30.5 TG in that exact HIP test.

The user's 265F has no display iGPU, so the 5070 Ti's desktop/WDDM consumption is part of admission. Do not maximize
expert slots past the real process budget.

Issue #403 shows --resident-budget-gib can clamp exactly to the RAM safety limit and then fail a second availability
check after a small memory change. Leave explicit margin; do not rely on clamp-at-limit semantics.

Issue #410 shows STRATA_IQ_MT_MIN=1 is insufficient for deterministic server A/Bs. Adaptive expert movement changes
whether CPU or GPU evaluates an expert and therefore changes rounding/tokens. Fidelity comparisons require a fixed
expert cache, --adapt-swaps 0, prompt-cache controls, and preferably fresh process/server state. Residual medium-prompt
variation is still under investigation.

### Elastic KV is a speed/capacity lever, not today's low-RAM solution

Strata #378 maps KV physical memory only as context grows. On an emulated 16-GB budget it increases the expert cache
from 3,396 to 5,719 slots and improves short-chat/prompt numbers, but it explicitly requires every expert in RAM and
does not run in the low-RAM tier.

This reinforces the architecture model: KV savings can buy expert-cache residency and speed, but they are not by
themselves the mechanism that makes the user's 64-GB host fit. Do not assign its measured percentages to the 5070 Ti.

### MTP and cache-state certification remain first-order

Strata #382 finds an AMD MTP prompt hang specifically when streamed KV puts the drafter in ring mode; a per-group
fallback ran 30 rounds without hangs.

llama.cpp #29811 finds a separate Flash-Next MTP startup assert caused by constructing QSA k-pool inputs for an MTP block
that does not consume them.

vLLM #59642 reports 0% Flash-Next MTP acceptance in a disaggregated prefill/decode serving configuration.

These are different runtimes/backends, but together reinforce the Project-51 rule: **MTP correctness must be certified
for the exact state topology**, including prompt processing, rollback, cache/restore and any cross-worker handoff.

### Other mechanism evidence

- TensorFold #191 makes Flash-Next EXL3 routed-expert grouping essentially negligible at 1K-2K rows and reduces measured
  8K/32K prompt time ~8-9% on GB10, bit-identically downstream. Mechanism evidence only.
- Strata #407 reduces expert misses/CPU/PCIe substantially without a measurable primary round-time win. Optimize wall
  time, not cache-hit statistics.
- Strata #413 speeds one DeltaNet recurrence kernel ~1.44x but moves whole-engine PP only ~2% on its 4080-S test.
- oMLX #4175 shows a nominal 4-GB hot prefix cache making reconstruction 18-73x slower under memory pressure on an M4
  Max 36 GB. Apple cache tiers must be measured at lookup and reconstruction separately.
- Strata #409 adds experimental DGX Spark/aarch64 support; useful maturity signal, no purchase-case or P51 target change.

**Canonical numerical targets remain unchanged.**


## 2026-10-01 10:26 ET consolidation delta — mainline Flash MTP, Strata prompt-path work, exact RX 6800 anchor

### Flash-Next MTP is now mainline llama.cpp, but prefill must be benchmarked separately

llama.cpp PR #29761 merged in this window. Its published DGX Spark / Flash-Next IQ4_XS sample moves decode
**28.36 -> 43.88 tok/s (1.55x)** at **0.640 acceptance** across 24 small speed-bench prompts.

A post-merge 3-GPU report at a real ~98K prompt, Q8 target + Q4 MTP draft, 262K configured context, measures only
**~332-333 prompt tok/s** with MTP enabled. The same reporter says a non-MTP setup reached ~850 tok/s, but batching
settings also differed, so this is not a clean A/B and the maintainers are still diagnosing scaling.

Project-51 rule: every speculative configuration must report **MTP-on vs MTP-off cold PP and decode separately** at
the target context. A decode multiplier does not authorize assuming prompt processing is unchanged.

### Deep QSA runtime path remains a first-order variable

llama.cpp #29751 merged concurrently and fixes Qwen4Exp hybrid-indexer attention. On DGX Spark / Flash-Next UD-IQ4_XS,
at 131K prior-token depth it changes PP2048 from **370.71 -> 650.60 tok/s** and TG64 from **14.08 -> 21.20 tok/s**
with ub2048 (similar uplift at ub512).

Do not transfer the numbers to 5070 Ti or Apple. The durable conclusion is that deep-context QSA implementation quality
can dominate both prefill and decode enough to invalidate shallow-context extrapolation.

PR #29805 adds another boundary gate: QSA/k-pool models must be tested at **exact cache fill (`n_tokens == n_ctx`)**
because an off-by-one re-pool bound could build one pool beyond the real cache.

### Strata prompt path has two exactness-preserving optimization directions

PR #372 groups streamed native-expert gathers so an MMQ group uses one launch/wait/release instead of one per expert.
On RTX 5090 / IQ2_XS it reports ~**8.6% lower 32K prompt time** and bit-identical first-token logits under a fixed cache.

PR #374 overlaps the first chunk's PLE row fetch with embedding/layer 0 and raises PLE inflight read depth. On the same
class of box it reports **~2.9% lower 32K** and **~5.3% lower 8K** prompt time with bit-identical first-token logits.

These are mechanism evidence only. Project 51 should mine the synchronization/I/O overlap ideas but retain exact-box
PP targets until they reproduce on 5070 Ti.

### Shared expert cache remains the Strata default

Issue #369 shows `--expert-cache-per-layer` is currently incorrect on native/sized packs because per-layer cursors are
not initialized to their layer ranges and the profile fill can terminate when one layer's quota is exhausted.

The proposed fix restores correctness, but at equal ~10.9-GiB VRAM reserve the report measures shared-cache
**20.7 tok/s** versus per-layer **19.1 tok/s**. Treat the fix as correctness, not a speed path; keep shared cache as the
Project-51 default unless exact target hardware proves otherwise.

### Exact RX 6800 short decode now anchors the secondary lane

Strata PR #376 gives an exact RX 6800 physical receipt: with proper HIP release flags, Windows/HIP SDK 7.2 /
Strata 0.1.30 + the Windows HIP work / expert cache 2048 measures **28.1-28.3 tok/s** decode.

A failed first configure can poison the CMake cache so later GPU kernels compile at `-O0`; the same card then runs only
**0.24-0.27 tok/s**. The configure-cache failure mode is reproduced on Linux as well.

This does not prove long-context speed, model-quality parity, or the user's exact Linux/Ryzen configuration. It does
change one planning statement: the lower edge of the existing **~28-36 tok/s** RX-6800 lane is now physically anchored
on the exact GPU rather than wholly transferred from RX 6900 XT. The **~27-34 tok/s filled-128K** and **~220-300 PP**
figures remain inferred.

AMD qualification must record the actual HIP compile flags and rebuild provenance; a successful binary launch is not
evidence that release kernels were produced.

### Cache ownership/recurrent-state gates strengthen again

oMLX #4157 identifies a prefix-cache dedup race where a block ID could be freed/reused between lookup and refcount
acquisition, silently attaching wrong KV on restore. Atomic `block_id + expected_hash` revalidation closes it.

vLLM #53912 is older evidence updated in this window: hybrid GDN/Mamba prefix caching plus MTP can leave state written
over rejected speculative positions reachable through the prefix cache, producing occasional malformed responses.

Project-51 cache certification therefore includes concurrent store/fetch/reconstruct stress and explicitly proves that
**rejected speculative recurrent state cannot become a reusable prefix**.

### Other current signals

- oMLX #4154 rebases the Splash backend integration onto current main; M1 Max 64-GB integration exists for
  Qwen3.8-27B-Splash, but there is no Flash-Next support or clean performance receipt, so no M1 Flash target movement.
- TensorFold #188 supplies useful mixed-width sensitivity evidence on Qwen3.8-27B (KL 0.057/0.016/0.006 for 4/5/6-bit
  g64), but it is not a DASLab Flash source-fidelity result and does not change AA priors.
- vLLM #59605 shows substantial untuned skinny-GEMM headroom on DGX Spark; this reinforces software-maturity caution
  rather than changing Project-51 hardware-buy economics.
- Strata #366 remains a DFlash2 feasibility/planning PR only.
- DASLab GSQ-RCO main remains `ed59f92`; Strata/oMLX/TensorFold stable releases remain 0.1.31/0.7.0/0.6.0.

**Canonical numerical targets remain unchanged.** The only planning-text change is that exact RX-6800 short decode now
anchors the lower edge of its existing secondary range.

## 2026-10-01 07:01 ET consolidation delta — split-GEMM exactness and depth-aware Apple prefill

### Distributed/head-split GEMMs need reduction-algorithm exactness, not just algebraic equivalence

A strict-window update to Strata issue #204 reports an opt-in two-GPU GDN prompt split on 2x RTX 3090 + NVLink,
IQ3_S. Splitting GDN heads across the helper GPU improves prefill versus the same peer-tier build by:
- 8K: **2,202 -> 2,337 tok/s (+6.2%)**;
- 32K: **2,615 -> 2,809 (+7.4%)**;
- 128K: **2,696 -> 2,913 (+8.0%)**;
- decode remains ~102-104 tok/s.

The durable finding is correctness, not the 3090 speed. cuBLAS GemmEx chooses split-K based on GEMM shape, so computing
a row/output subset can use a different split-K/reduction schedule than the unsplit full projection and therefore
produce different bits. The contributor restores GDN-state identity by selecting a cublasLt algorithm whose split-K
matches the full-shape heuristic; 8K and 21K multi-chunk state hashes then match and the long gate passes.

Project-51 rule: any distributed/head/output-row split of a dense projection must either:
1. pin an arithmetic/reduction schedule equivalent to the reference full-shape path; or
2. explicitly certify the altered arithmetic against source/reference behavior.

"Same mathematical GEMM" is not sufficient for source-equivalence. The numeric 3090 gains do not transfer to M1/TB4.

### Strata PR #363 removes fixed verify-window PCIe launch waste, with small end-to-end gain

New PR #363 (10:59:28 UTC) reduces the grouped-expert launch footprint for the verify window's PCIe arm and fuses
SwiGLU + q8_1 work. On RTX 4080 SUPER / IQ3_S:
- empty PCIe grouped call: **16.51 -> 4.01 us**;
- one-group call: **19.11 -> 10.71 us**;
- VRAM call essentially unchanged;
- GPU PCIe-expert stage drops about **0.67 -> 0.20 ms/window**;
- deterministic end-to-end decode improves about **1.1%**, while ordinary request TG remains within large
  request-to-request scatter.

The PR includes bitwise grouped-kernel parity across the supported quant combinations. This is useful verifier-overhead
mining evidence but does not move the 5070-Ti TG target.

### Apple pipeline memory accounting must count only state-bearing layers

oMLX PR #4147 (open) fixes hybrid-model KV accounting that charged every layer as full attention. On a two-node
M5 Pro 64-GB pipeline running Qwen3.8-27B-oQ4e-mtp:
- 262K planner KV reservation falls from **~49 GB/node to ~17 GB/node**;
- a **245,515-token** needle prompt is admitted and answered **3/3**;
- minimum free memory stays ~31% on both nodes, swap flat.

This is the dense 27B hybrid family, not Flash-Next, so there is no numeric transfer to the dual-M1 Flash target.
The transferable rule is geometric: memory admission must charge KV only to full-attention/KV-bearing layers and
recurrent/QSA state according to their own actual storage geometry.

### Deep Apple prefill needs depth-aware command-buffer sizing

oMLX PR #4149 (open) reports the same two M5 Pro 64-GB / TB5 pipeline:
- fixed 1,024-token prefill chunks pass ~124K but a 245K prompt kills one rank via Metal watchdog ~19 minutes in;
- fixed 512 avoids the deep failure but cuts shallow standalone PP roughly **680 -> 380 tok/s**;
- a depth-aware bound keeps 1,024 through ~150K and drops to 512 deeper; the 245,515-token needle then passes **3/3**
  with no rank death.

No M5->M1 throughput percentage is transferred. Project-51 Apple qualification must measure command-buffer duration
as a function of **chunk size x current KV/QSA depth** and allow chunk size to shrink with depth rather than selecting
one shallow-optimal fixed chunk.

### Saved-state success codes are not resume correctness

New llama.cpp issue #29798 is OpenCL/Adreno-specific: q8_0 KV state restore reports the full token count loaded, but
writes through q8_0 tensor views are silently dropped, so the resumed decode sees an empty cache and produces garbage.
CPU q8_0 and OpenCL f16 restore correctly.

This does not affect the current CUDA/Metal lanes directly. It reinforces the existing Project-51 checkpoint rule:
every save/restore path must prove **resume output/state identity versus fresh prefill**; a successful load return value
or correct token count is not certification.

### Strict-window exclusions / negatives

- llama.cpp PR #29761 adds Flash-Next MTP, but its latest update is **11:01:35 UTC**, 32 seconds after this watch's
  11:01:03 cutoff; that update is deliberately excluded and belongs to the next watch.
- DASLab GSQ-RCO main remains `ed59f92`; no new checkpoint/allocation/benchmark in this window.
- Strata latest release remains 0.1.31.
- oMLX remains 0.7.0; PRs #4147/#4149 are open.
- TensorFold remains 0.6.0.
- no strict-window TurboQuant-MLX, MoEspresso, Ishizuki or mlx-serve release/commit affecting Project 51.

**Canonical and secondary numerical targets remain unchanged.**


## 2026-10-01 06:28 ET consolidation delta — Strata 0.1.31, exact RDNA2 anchor, 1M stretch context, Apple long-context concurrency

### Strata production baseline advances to 0.1.31+

Strata 0.1.31 (commit `9259cad4cfa3543cd3b8decab5962672b968c649`, published 05:13:47 UTC)
supersedes 0.1.30 for new Project-51 runs.

For Project 51, the important changes are:
- the #266 late-finalizer/request-status race is fixed;
- Windows verify-stall watchdog exit now releases GPU-side waits before process termination (#267);
- Linux multi-GPU again pins the full expert arena instead of inheriting the Windows 8-GiB cap (#253);
- Windows gets opt-in `STRATA_ARENA_PIN_GIB=auto`, bounded by the shared-GPU-memory budget (#243);
- tagged checkouts now install their own engine/model revisions/dependencies instead of silently taking newest pieces (#214);
- Windows GGUF expert loading is roughly 2x faster on the maintainer's path;
- the experimental mapped/file-tier architecture can run Unsloth UD-Q4_K_XL, a ~111-GB 4-bit Flash-Next artifact,
  on an RTX 5070 12 GB + 64 GB host at roughly 7-8.5 tok/s with a 40-GiB resident-RAM budget.

Release qualification says fixed-cache outputs remain byte-identical to 0.1.30 on Q2_0/IQ3_XXS/IQ3_S/Coder across
nine rounds, and the 64K server sequence again passes retrieval, prompt reuse, tool call, cancellation and sampled reply.

**0.1.31 is the new qualification baseline, not a completed certification.** The user's exact 5070 Ti + 64-GB box
still needs the >=8 h zero-stall soak, rapid abort/retry concurrency, watchdog recovery and Windows pin-budget admission
tests. The release closes known implementation holes; it does not substitute for exact-box reproduction.

### Exact RDNA2 evidence materially upgrades the RX 6800 secondary lane

Strata PR #311 was created just before the previous hard boundary and updated inside this window, so classify its
performance receipt as **RECOVERED CURRENT / UPDATE**, not NEW.

It adds experimental gfx1030 support and reports on:
- RX 6900 XT 16 GB (gfx1030);
- i7-13700KF, AVX2;
- 63 GB RAM;
- NixOS / ROCm 7.2.3;
- Swift 1.5 IQ3_XXS;
- genuine 131,072-token context, 32K resident KV.

Measured:
- **38-42 tok/s decode with the default 15 CPU-pool workers, even with the 131K context full**;
- 35-37 tok/s with 8 workers; oversubscribing to 24 workers falls to 26-28;
- **246 tok/s prefill at ~2K**;
- **330-339 tok/s** with auto 8,192-token chunks at ~8K/16K;
- decode after the 16K prefill reaches 45.5 tok/s.

This invalidates the previous 8-18 tok/s planning range for the user's RX 6800. The exact card is one tier down from
the 6900 XT (fewer CUs/lower compute, similar memory bus), and the user's Ryzen generation is unspecified, so do not
copy 38-42 directly.

Revised RX 6800 + 64-GB DDR4 planning lane:
- short-to-128K decode: **~28-36 tok/s**, planning center ~32;
- 128K filled-context decode: **~27-34 tok/s**;
- cold prefill: **~220-300 tok/s** order-of-magnitude;
- 64K-128K is now a realistic first-class operating range rather than merely a feasibility experiment.

Confidence is still moderate rather than high because:
1. the PR is open/unmerged;
2. the exact receipt is RX 6900 XT, not RX 6800;
3. it uses Swift 1.5 IQ3_XXS rather than the canonical DASLab base IQ3_XXS;
4. setup's gfx1030 path and quality benchmarks were not validated in the report.

### Exact 5070 Ti reaches 1M context experimentally; native 262K remains the production target

New Strata issue #348 uses the same GPU class as the Project-51 NVIDIA target:
- RTX 5070 Ti 16 GB;
- Ryzen 7 7700;
- 93 GB host RAM;
- IQ3_XXS;
- INT8 streamed KV with 32K resident;
- MTP S=4;
- YaRN x4 to a 1,048,576-token window.

Physical result:
- 1,037,660-token prompt reads from zero in **626 s = 1,657 tok/s**;
- pinned KV is **12.38 GiB at ~1M** versus 3.09 GiB at 262K;
- GPU VRAM stays flat under streaming;
- retrieval is **8/10 at ~1.04M** on the issue's adversarial exact-value test.

Quality caveat is decisive:
- at ~156K, the scaled run scores **6/10** where the prior unscaled run scored **8/10**;
- the reporter therefore keeps production unscaled at 262K.

Project-51 interpretation: 1M is now physically credible as a dedicated long-document **stretch lane** on 16-GB
Blackwell, but it does not promote the headline context. Native unscaled 262K remains the production target because
YaRN changes model behavior even inside the trained range. The 93-GB host also prevents transferring 1M fit to the
user's 64-GB host.

### oMLX long-context batched Lightning-MTP can become net-negative

oMLX issue #4141 measures Qwen3.8-Flash-Next oQ4e on M5 Ultra at a 100K shared prefix + 2K private suffix:
- 1 session: MTP **115.5** vs no-MTP **93.5 tok/s**;
- 2 sessions: **107.1 vs 124.1**;
- 4 sessions: **123.2 vs 161.3**;
- 8 sessions: **150.9 vs 228.3** aggregate.

The dominant mechanism is ragged rollback. At eight ~100K rows, each verify cycle's cache finalization physically rolls
the whole K/V and QSA indexer banks:
- verify attention: ~33.1 ms;
- rollback: **~110.3 ms**.

A temporary "MTP only for singleton" switch restores roughly 122.7 / 155.5 / 223.6 tok/s at 2/4/8 sessions.

This does not move the Project-51 B1 headline, but it adds a hard multi-agent rule: **long-context MTP must demonstrate
aggregate gain at B2/B4/B8 after rollback/state-commit costs; singleton wins do not authorize batched speculation.**
An O(1) logical rotation/offset scheme is the right mechanism class; copying the whole retained bank per cycle is not.

### oMLX PLE-offload warmth can dominate apparent TG on capacity-limited Macs

Issue #4140 on an M3 Ultra 96 GB / oMLX 0.7.0 / Flash-Next oQ4e-mtp reports:
- fresh short requests with PLE offloaded: roughly **62.2-64.6 tok/s** initially;
- byte-identical immediate replays: **80.1-80.8 tok/s**;
- fresh-request slowdown tracks process page-ins very closely in that experiment.

The report does not yet prove every page-in is a PLE decode fault, but it establishes a strong confounder for
Project-51's 64-GB Apple lane: an offloaded model can have materially different **cold-PLE** and **warm-PLE** decode
rates even when prompt shape is tiny.

Apple qualification therefore records:
1. cold/fresh PLE residency state;
2. warmed identical-replay state;
3. page-in/read telemetry where available;
4. B1/B2/B4/B8 separately.

Do not compare an MTP-on warm replay to an MTP-off cold request and call the delta speculative speedup.

### New Strata low-cost and multi-GPU stretch receipts stay outside canonical targets

- Issue #359 reports 3x RTX 3090 + IQ4 at a 1M configured context: >120 tok/s at short context and ~60 tok/s near 1M.
  It is a single community report without a controlled prompt-depth/quality protocol, so it is stretch evidence only.
- The pruned-Q2 8-GB experiment reports further engineering to ~35 tok/s and an estimated 400+ tok/s prefill, and
  speculates 6-GB VRAM may be possible. Quality remains the unresolved question; no AA credit.
- Issue #349 reports RX 9070 16 GB + 64 GB host running Swift IQ3_XXS around 55-70 tok/s at ordinary agent depths,
  reinforcing AMD viability but not transferring numerically to RDNA2.

### Strata-side experimental work worth tracking, but no target credit yet

- PR #353 rebases NVFP4 routed experts onto 0.1.31. On RTX 5090, an 8K prefill reports **4,231 tok/s W4A8** and
  **4,583 W4A4**, same decode, but run-to-run divergence can occur because CPU/GPU NVFP4 expert rows are only
  tolerance-equal and expert-miss ownership is timing-dependent. Fixed expert-cache size is required for identity tests.
- PR #293 adds opt-in Hadamard rotation to INT8 KV. Attention-output error improves in one local microtest, but
  end-to-end first-token KL **improves for NVFP4 and worsens for IQ2_XS**. Keep rotation model/quant-specific and
  quality-gated; lower local tensor error is not sufficient.
- PR #282 raises auto prefill chunks to 16K/32K. On RTX 5090 it reports ~15% faster 32K IQ2_XS prefill and much larger
  gain on an NVFP4 pack, but one-vs-four chunks can change summation order and generated tokens. It therefore needs
  source-equivalence qualification before production credit.
- Issue #347 is only a request to explore DFlash2 support; no implementation or benchmark exists yet.

### Other strict-window mechanisms

- SGLang PR #41175's full optimization series reports B200x4 Qwen3.8-Flash-Next NVFP4 NEXTN TPOT 1.6936 ms vs
  normal decode 4.1270 ms (590 vs 242 tok/s derived), with real AIME-style integration accuracy 95.00% vs 95.42%.
  The performance run uses simulated acceptance 3.3, so this is datacenter mechanism evidence, not consumer transfer.
- vLLM issue #59534, intentionally excluded by eight seconds from the prior watch, reports a FlashAttention
  per-call K/V-view reconstruction regression; caching those views cuts TTFT p50 12-16% in a local 8xH100 patch.
  Low transfer to P51, but another example that host-side bookkeeping can matter for short prefill.
- DASLab Flash-Next GSQ-RCO still points at `ed59f92`; no new checkpoint/allocation/benchmark in this window.
- TensorFold remains 0.6.0, oMLX remains 0.7.0, and no material strict-window TurboQuant-MLX/MoEspresso/Ishizuki
  release changes the canonical targets.

**Canonical 5070-Ti and dual-M1 numerical targets remain unchanged.** The material planning change is the RDNA2
secondary lane and the runtime baseline/gating updates above.


## 2026-09-30 23:57 ET consolidation delta — Victoria/QAD lane, MTP-asset integrity, 64-GB admission reality

### Victoria creates a separate post-compression-recovery lane, not a DASLab-fidelity result

The rmonsurate/Victoria release is now tracked as an explicit **capability-per-byte / post-compression-training**
control alongside the pure post-training-quantization ladder.

Victoria starts from Qwen3.8-Flash-Next, removes 44% of routed experts (512 -> 288 per layer) with REAP, keeps the
same 5.9B active parameters/token, then retrains the compressed model at 4-bit using quantization-aware distillation
on 128M tokens of coding/tool-use data. The published builds are different checkpoints:
- NVFP4: 48.0 GiB of weights including the draft head + 95.4 GiB n-gram lookup table;
- GGUF Q4_K_M: 49.17 GiB resident weights, with a smaller 107.20-GB download using an 8-bit lookup table.

Quality is strong but clearly not source-equivalent:
- NVFP4 Terminal-Bench 2.1: **70.04% avg@3** (75.3 / 68.5 / 66.3), HumanEval **97.0%**;
- GGUF Q4_K_M Terminal-Bench: **75.28% (67/89)** vs original Flash-Next **88.76% (79/89)**,
  i.e. **84.8% of the source Terminal-Bench score**; HumanEval **93.2% avg@5**.

The draft-head speed result must be decomposed correctly. On one B300:
- no draft head: **134.7 tok/s**;
- pruned/unretrained draft head: **269.3 tok/s**, 64.1% acceptance;
- retrained shipped head: **279.6 tok/s**, 67.6% acceptance.

Thus most of the 2.08x gain comes from having MTP at all; retraining the head adds about 3.8% over the unretrained
pruned head. On one M3 Max 128 GB, the GGUF head moves ~26.8-27.8 -> 34.3-38.0 tok/s with 70.4% acceptance.
Those numbers are **not** transferred to M1 Max.

Project-51 interpretation:
- DASLab IQ3_XXS remains the primary **source-fidelity** hypothesis.
- Victoria becomes a secondary **useful-capability-per-byte** arm.
- After the pure PTQ ladder is frozen, run the same AA/agent/retrieval/tool suite on Victoria and report
  source-fidelity and absolute capability separately.
- A future research lane may combine sensitivity-aware pruning/allocation + GSQ/RCO + post-quant QAD + a final-model
  draft-head retrain, but no canonical hardware or AA target is assigned yet.

### Strata #327 adds a mandatory MTP-asset integrity gate

A Windows RTX 5090 Laptop 24-GB report found a silent corruption path in `tools/mtp_fetch.py`: an HF mirror ignored
the HTTP Range header and returned HTTP 200/full-file data, while the downloader saved the first requested-length
bytes. 20 of 31 fetched `mtp.*` blobs therefore contained safetensors header/unrelated shard bytes rather than the
requested tensor ranges.

The failure was deceptive:
- the main model loaded and decoded normally;
- file sizes matched the requested lengths;
- the local manifest hash matched the **wrong downloaded bytes**;
- default logs showed `drafts accepted 0 of 0`, and forced windows showed 0/765 accepted;
- corrupt draft tensors contained NaNs/infs.

After re-fetching the affected ~110 MB:
- forced-window test: **42.7 -> 69.9 tok/s**, acceptance 0 -> 31.8%;
- ordinary serve: Q2_0 **93.5 tok/s** with 44-54% acceptance; IQ3_XXS **77.4 tok/s** with 59-71% acceptance.

Project-51 MTP qualification must therefore validate the **artifact**, not merely runtime code:
1. range fetches must prove HTTP 206 / correct `Content-Range` (or use full-file verified extraction);
2. record authoritative source revision plus expected tensor byte ranges/hashes;
3. sanity-scan draft tensors for finite scales/norms before serving;
4. distinguish **0 offered** from **0 accepted** in telemetry;
5. do not diagnose low acceptance as a verifier/model problem until draft assets pass integrity checks.

This joins draft-vocabulary coverage and width-invariant target arithmetic as a precondition for any MTP speed claim.

### TensorFold 0.6.0 still overpromises Flash-Next fit on one real 64-GB Mac

Issue #95 has a strict-window M5 Pro 64-GB retest on TensorFold 0.6.0. With Flash-Next, PLE on SSD and a 24-GiB
SSD-expert pool, the server advertises a 65,536-token window, but:
- after a 15-token warm request, a 65,380-token prompt is refused with a reported fit around 50,624;
- a 50,618-token prompt can be admitted, prefill for ~4.5 minutes, then be refused with a lower fit estimate;
- as the first request, a 65,383-token prompt can also prefill for ~5.8 minutes and then be refused;
- a 34K turn does resume correctly in ~2.0 s.

The reporter identifies one contributor: sparse-attention indexer memory is profiled per valid token while the cache
allocates in 256-position capacity steps, so a tiny request can inflate the remembered per-token cache cost by ~2.8x.
That alone does not explain the final-chunk refusal.

This is M5 Pro rather than M1 Max, but the bug is memory-accounting logic. Project-51 64-GB Apple certification must
therefore test **window-edge admission as the first request, after a tiny request, after a retained conversation, and
through final prefill completion**. An advertised context window is not capacity evidence until all four agree.

### TensorFold Flash-Next CUDA does not yet share a common agent system prefix across new conversations

Issue #169 on one DGX Spark gives a useful agent-workload control. With a common ~30.7K system+tool block and ~35.7K
total prompts:
- Flash-Next CUDA 0.5.0/0.6.0: new conversation gets **0 cached**, ~23.5 s; next turn of the same conversation resumes,
  ~0.24 s;
- Qwen3.8-27B: new conversation reuses ~30.7K, ~4.2 s; same-conversation next turn ~0.4 s.

Flash-Next currently remembers admitted prompt ends, not message-start/system-prefix states. This directly supports
Project-51's existing rule that a logical common prefix does not earn multi-agent capacity/latency credit unless the
runtime actually checkpoints/shares it. Add an explicit **new-conversation common-system-prefix reuse** test.

### Strata 0.1.30 still has independent multi-session server-state evidence

Issue #328 reproduces `KeyError: 'tail'` on Strata 0.1.30 with multiple OpenAI sessions (RTX A4500, Linux,
IQ3_S/262K). The engine remains healthy; an HTTP streaming handler loses bookkeeping state. This is consistent with
the already-tracked request-finalization/status-ownership family around #266. It reinforces the decision not to
promote 0.1.30 as agent-production-safe before the 0.1.31 request-id fix is released and reproduced.

### New artifact-compatibility issue is third-party specific, canonical DASLab unaffected

Strata #326 shows OrcaRouter IQ3_XXS `--compat-bf16` packs can become unloadable from 0.1.25 onward because the
packer writes `blk.1.ple_key.weight` as BF16 while native loading now treats IQ3_XXS/IQ4_XS PLE keys as native and
skips/rejects that packed row. The official GSQ-RCO files use the canonical native PLE path and are not implicated.
This reinforces the tensor-kind/file-interpretation gate rather than changing the DASLab target.

### Independent IQ2_XS coding run is fast but illustrates why physical speed cannot stand in for capability

Strata #316 reports a reproducible RTX 4090 / 64-GB Linux agent run on original Flash-Next IQ2_XS:
- 37,449 output tokens across 80 responses;
- weighted generation rate **166.36 tok/s** using Strata's predicted decode time, not whole-request wall throughput;
- 84.9% MTP acceptance;
- 12.8-minute harness time.

The generated browser game executed but was rejected for poor physics/game feel. This is one uncontrolled task and
used reasoning off, so it is **not** an IQ2_XS quality score. It is a useful reminder that very high agent-loop
throughput does not establish coding/agent quality.

### Apple/Metal compiler correctness warning is M3-specific, not transferred to M1

MLX issue #4603 reports a deterministic macOS 27.0 / M3 Ultra runtime-Metal-compiler bug where a custom 6-bit
`mx.fast.metal_kernel` using `MathModeSafe` returns entire wrong rows. The same source is exact under Relaxed/Fast,
on M2 Max, and when shader validation perturbs code generation. An MLX-free Metal reproducer points to the OS
compiler rather than MLX.

No M1 failure is demonstrated, so there is no M1 target movement. It does reinforce the Project-51 requirement that
custom Metal kernels be validated **on the exact hardware + OS + compiler mode**, with row-level arithmetic controls;
the name "Safe" is not a correctness proof.

### Low-transfer upstream signals

- vLLM PR #59214 merged at 03:40:55 UTC and adds B200/SM100 Qwen4Exp skinny-BF16 GEMM plans; many M=1-8
  microkernels improve roughly 1.2-2.7x vs cuBLAS. This is useful small-row specialization evidence, not a numerical
  transfer to sm_120 or Apple7.
- SGLang's strict-window commits are not material to the consumer Flash-Next targets.
- A vLLM FlashAttention KV-view-cache issue was created at **03:57:25 UTC**, eight seconds after this watch cutoff,
  and is deliberately excluded from this window.

### Strict-window source state

Strata latest release remains **0.1.30**; 0.1.31 is still not released by the cutoff.

TensorFold latest release remains **0.6.0**.

oMLX latest stable remains **0.7.0**; no strict-window performance/correctness commit relevant to the Flash target.

DASLab Flash-Next GSQ-RCO still has main at `ed59f92`; no new checkpoint/allocation/benchmark landed in the strict
window. TurboQuant-MLX, MoEspresso and Ishizuki likewise have no material strict-window update.

**Canonical numerical Project-51 targets remain unchanged.**


## 2026-09-30 19:19 ET consolidation delta — TensorFold 0.6.0, deep-QSA prefill, artifact-kind validation

### TensorFold 0.6.0 lands as a meaningful experimental-runtime baseline

TensorFold 0.6.0 (commit `c4646171139ee8a3c38103eaa1699dad226ec12b`, release published 21:31:05 UTC)
adds several mechanisms relevant to Project 51, but does not replace oMLX 0.7.0 as the stable Apple comparison baseline.

Relevant release evidence:
- CUDA now includes RTX 40 / sm_89; on one RTX 4090 the 27B runs a 40,182-token DFlash2 window with drafted replies
  equal to serial, fresh/resume equivalence, 2.4-2.6k tok/s prompt fill from 2K-32K, and 64-86 tok/s decode.
- Under `--parallel`, Flash-Next prompts can fill inside live decode rounds rather than globally stopping replies;
  a DGX Spark report gives 2.8-3.1x lower first-token delay, while an M3 Ultra queueing example drops median short-job
  TTFT from 113 s to 9.9 s.
- More engines retain/resume prompt state; an 18.7K Flash-Next resend is reported 8.3 s -> 0.08 s with a fresh run's reply.
- CUDA prompt arithmetic defaults to bf16 rather than FP8; on the 27B the release reports KL 0.0031 vs an fp32
  reference for bf16 prompt rows, versus 0.0624 for FP8.
- On pre-M5 Macs, one-stream copy windows widen and concurrent Flash-Next rounds use matrix units. An M3 Ultra edit
  is reported 190 -> 233 tok/s. This is mechanism evidence only, not an M1 numerical transfer.
- Flash-Next CUDA NVFP4 is reported 4.9-7.1% faster decode and 15-16% faster 2K-16K prompt fill, bit-identical.

0.6.0 therefore strengthens the implementation path around concurrency, resumed state and pre-M5 matrix usage.
It does **not** move the dual-M1 40-TG/400-PP target because there is still no exact dual-M1-Max, filled-128K receipt.

### Deep-context pre-M5 QSA prefill needs its own certification gate

mlx-serve issue #658 gives a same-box M3 Ultra comparison at depth:
- cold 59.7K prefill: mlx-serve ~1,190 tok/s, oMLX ~1,230;
- 60K -> 99K suffix prefill: mlx-serve ~570 tok/s, oMLX ~1,190;
- decode at 99K remains similar, ~56-67 vs ~64 tok/s.

The reporter attributes the collapse to mlx-serve's non-NAX pre-M5 path retaining an 8,192-key gather floor / older
QSA kernel beyond the sparse transition, while oMLX 0.7.0 carries sparse prefill gather and wider native QSA tiles
across Macs. The exact root cause is not yet maintainer-confirmed, so transfer the **test shape**, not the diagnosis.

Project-51 Apple PP qualification must include both:
1. genuinely cold long prefill; and
2. **deep suffix prefill after a retained 60K+ prefix**, e.g. 60K -> 96K/100K.

A runtime that meets the cold PP target but collapses after entering the sparse-QSA regime does not pass the Apple
prefill gate. This is especially relevant to a custom M1 implementation, where M5/NAX-specific fast paths cannot be assumed.

### TensorFold's refused-checkpoint bug is confirmed to persist in 0.6.0

The TensorFold maintainer confirmed issue #155 still applies to 0.6.0: if `allow_checkpoint` refuses a boundary
capture, it is silently skipped and the normal spill path never sees it. The requested upstream fix has three
important properties:
- log one refusal reason per request;
- hand spill writes to a bounded asynchronous writer instead of blocking the engine/decode thread;
- test that a refused boundary capture spills and the next turn resumes from disk with the same token SHA as fresh prefill.

Project-51's resident-agent gate therefore remains strict: capture refusal is a first-class persistence event, not
an eviction detail.

### RTX 4090 gives a strong consumer 24-GB Strata throughput/cache receipt, not a long-context ruler

Strata issue #307/#308 reports native Windows / RTX 4090 24 GB / i9-13900K / 64-GB DDR5 with a 128K-configured
Flash-Next setup:
- IQ2_XS: 106.1 tok/s whole request, ~115 peak, 95.5% expert-cache hit;
- IQ3_XXS: **98.1 tok/s whole request**, ~120 peak, 91.9% expert-cache hit;
- IQ3_XXS generated 11,485 tokens in 118 s on the reported close-reading task.

This is useful evidence that a 24-GB card can keep enough of IQ3_XXS hot to sustain ~100 tok/s-class real requests.
The actual prompt depth is not stated, so **128K configured context must not be read as 128K filled context**. No
5070-Ti TG target moves.

### Pruning buys extreme hardware cost at selective capability loss

Follow-up to Strata issue #298 adds preliminary quality:
- pruned Q2 Flash-Next on RTX 2060 8 GB: HumanEval **92.7%** over 164 problems at ~28.9 tok/s;
- GPQA-Diamond: **25% on only 20 questions** at ~30.9 tok/s;
- the reporter's Qwen3.6-35B-A3B control scores 35% on the same tiny GPQA subset.

The sample is too small for a stable GPQA estimate, but it demonstrates the expected trade: expert pruning can
preserve a narrow capability (coding) while damaging another (hard reasoning). Do not use the pruned-Q2 result as
evidence for unpruned DASLab IQ3_XXS quality.

### New Strata artifact-kind bug does not hit the official DASLab IQ3_XXS artifact, but becomes a loader-certification test

Strata issue #303 reports an Unsloth UD-IQ3_XXS artifact whose `blk.1.ple_conv1d.weight` is F32 while the runtime
passes its raw bits to an F16 convolution kernel, producing coherent-looking execution infrastructure but garbage
model output. Synthetic F16 parity fixtures all pass, illustrating that kernel parity alone cannot validate file-format
interpretation.

The official ISTA-DASLab Flash-Next GSQ-RCO allocation for IQ3_XXS explicitly lists
`blk.1.ple_conv1d.weight: F16` (commit `fb6d866`), so this exact F32/raw-F16 defect **does not apply to our canonical
DASLab IQ3_XXS checkpoint**. The same is true in the published IQ2_XS/Q2_0 allocations.

Even so, Project-51 source-equivalence certification should record and assert the actual GGUF tensor kind/byte count
for critical PLE/GDN/QSA tensors before runtime execution. A green synthetic parity suite is not enough.

### Linux layer-split pinning evidence reinforces platform-specific host-memory policy

Strata issue #306, on an older 0.1.24 2x V100 / 62-GB Linux configuration, reports an unconditional 8-GiB host-pin
cap (introduced for WDDM) reducing 28K prefill from 932 tok/s single-card to 378 tok/s in the split; removing the cap
on Linux and allowing full arena pinning yields 976 tok/s and 35.2 tok/s no-MTP decode. The same report also finds
prompt-borrow sizing inconsistencies.

This is old-release / manually patched / different-hardware evidence, so it does not become a Project-51 speed
number. It reinforces the existing rule: host-registration policy must be OS/topology-specific and Linux memlock
limits must be measured rather than inheriting Windows/WDDM caps.

### oMLX batch-realignment short-stop signal remains unresolved

oMLX issue #4036 receives stronger corpus evidence on 0.7.0rc1-era M1 Max agent traffic: 1,038 generation-row
realignment warnings and 7 of 10 <=10-token long-prompt completions occurring within 5 s of a realign. However, a
40-iteration targeted stress loop produced 203 realigns and zero short stops, and a real agent request with the same
cached-prefix/small-suffix shape also completed normally. Realignment is therefore correlated but not demonstrated
causal.

For Project-51 Apple agent testing, retain a simple invariant: suspiciously short `finish_reason=stop` completions on
large prompts must be preserved with scheduler/cache traces and raw model text; do not silently score them as model
behavior until runtime truncation is excluded.

### Strict-window negative / DASLab state

The official DASLab Flash-Next GSQ-RCO commit history still tops at `ed59f92`; no new checkpoint, allocation,
source-paired long-context result or benchmark landed in this strict window. The official IQ3_XXS PLE dtype check
above is **RECOVERED CURRENT** evidence from the existing `fb6d866` allocation, not a new DASLab release.

No Project-51-relevant strict-window update was found in TurboQuant-MLX, MoEspresso or Ishizuki. MLX core itself had
no relevant new Flash-Next change in the window.

**Canonical numerical targets remain unchanged.**


## 2026-09-30 16:42 ET consolidation delta — Strata 0.1.30, exactness mode, state-retention gates

### Strata production baseline advances to 0.1.30+

Strata 0.1.30 (commit `30ec18ec7094550fcc594fd948220d511d80464e`, release published 17:50:57 UTC)
supersedes 0.1.29 for new Project-51 runs. It keeps fixed-cache output byte-identical to 0.1.29 on the four release
quants while adding several mechanisms directly relevant to the project:

- short 1K-4K prompt streaming uses 1,024-token chunks and is reported +17-28% on the maintainer's RTX 5070;
- layer-split cards keep only their own session state and borrow only their own prompt-cache tail;
- low-RAM mode gains a resident variant that copies the non-GPU expert complement into ordinary RAM;
- bounded multi-conversation caching can park several conversations in RAM and avoid full prompt rereads;
- AMD RDNA4 support lands, and the gfx1100 HIP verify failure reported against 0.1.29 is confirmed fixed on 0.1.30;
- most importantly for certification, `STRATA_IQ_MT_MIN=1` makes native i-quant CPU expert arithmetic width-invariant
  so target outputs no longer depend on the speculative verify width.

The width-invariant mode costs roughly 1-3% decode on IQ3_S/AVX-512 in the maintainer's test; IQ3_XXS was reported
around +3% and other arms were within noise. For Project-51 AA/source-equivalence/MTP certification this mode now
replaces the older broad `STRATA_NO_IQ512/256/IQ4NL` workaround as the preferred exactness control.

The 1K-4K prompt gains do **not** move the 32K/64K/128K/262K cold-PP centers. They are a short-prompt optimization,
not a new long-context ruler.

### Stability gate remains open; the failure taxonomy is now more precise

Issue #251 was closed after the maintainer clarified that its 13.2K hang was in the **batched prompt path**, not the
verify window: the logged verify-window position belonged to the previous request. That prompt path changed in
0.1.30, but the reporter has not yet provided a 0.1.30 retest. Keep repeated cold long-prompt starts in the soak.

Issue #266's abort/immediate-retry race is confirmed: the old request releases the queue lock before its `finally`
cleans shared status, allowing it to clear the next request. The maintainer says 0.1.31 will give each request an id
and ownership-scoped cleanup. Until a released build is verified, rapid abort -> immediate retry remains mandatory.

Issue #267 adds a Windows safety consequence to verify-window stalls: on one RTX 4080 SUPER / 0.1.24 run, the watchdog
killed the process while GPU kernels were still spinning on host-mapped flags and the device remained lost until a
physical power cycle. The maintainer says 0.1.31 will bound the final wait and release all flags before watchdog exit.
Do not treat watchdog recovery as safe until that behavior is reproduced on a released build.

Issue #243's Windows pin-budget failure is also assigned a 0.1.31 fix: cap sliced host registration below the shared
GPU-memory budget and honor `STRATA_ARENA_PIN_GIB`. This remains pending, not a 0.1.30 qualification result.

### AMD HIP gets a useful 0.1.30 recovery receipt

Strata #273 reproduces a 0.1.29 gfx1100 RX 7900 XTX failure in the first verify launch, then confirms the same box and
Coder IQ1_M pack serve successfully on 0.1.30. With a 64K window and INT8 streaming KV, the reporter measured:
- prefill from 98 tok/s at 467 tokens to 856 tok/s at a 49K prompt;
- decode 17.7 tok/s at 467, 46.0 at 6.7K, 60.5 at 26.8K, and 35.4 at 49K;
- 93.3-97.1% expert-cache hit with 17.42 GiB of experts resident in 24-GB VRAM;
- OpenAI and Anthropic endpoints plus a tool-call smoke test working through 49,005 prompt tokens.

This strengthens the AMD runtime case but does not numerically transfer to RDNA2/RX 6800.

### An 8-GB consumer-GPU pruning result pushes the cost floor lower, quality unknown

New issue #298 reports a community-pruned Q2 Flash-Next variant on an RTX 2060 8 GiB at about **30 tok/s decode** and
**150 tok/s prefill**, with roughly **17.6 GiB resident system RAM** and a 128K context. The remaining ~26.8-GiB PLE
can be served from NVMe. The reporter explicitly says coding quality versus Qwen3.6-35B is still under test.

Treat this as a striking cost/capacity proof-of-concept, **not** a frontier-quality receipt and not evidence for the
unpruned DASLab IQ3_XXS AA prior.

### Apple capacity and runtime routing updates

oMLX issue #3917 now has a 0.7.0 receipt on an M4 Max 64-GB machine: the reporter can complete the full 256K context
benchmark for Qwen3.8-27B oQ6e-mtp using the new aggressive memory tier. The balanced tier spends long stretches near
its soft cap and makes little prefill progress. This is a strong 64-GB Apple capacity receipt for the 27B family,
not a Flash-Next 125B or exact-M1-Max throughput result.

oMLX issue #4132 proposes managing Splash/splash-m1 as a per-model backend. The implementation is reported working on
an M1 Max for Qwen3.8-27B/Qwen3.6-35B-A3B. This is interesting for the M1 fleet but does not yet serve Flash-Next, so
it earns no headline target credit.

### Resident-agent correctness gets a concrete negative test

TensorFold issue #155 shows that under memory pressure, a boundary checkpoint capture can be refused and silently
dropped before it ever reaches the configured SSD spill callback. The request completes, but the next turn has zero
resume coverage and cold-prefills the entire conversation; reported 89K-179K conversations then took 231-496 seconds
to rebuild on an M3 Ultra.

Project-51 resident-agent certification must therefore test **checkpoint-capture refusal**, not only eviction:
a refused checkpoint must either spill durably or fail/report loudly. Silent loss followed by a full hidden re-prefill
does not count as retained/resumable agent state.

TensorFold 0.5.0 also resolves the earlier two-Spark TP2 startup hang from issue #107; that is stability evidence for
the Spark lane, not enough to alter the current buy/no-buy economics.

### Other strict-window signals

SGLang issue #41919 publishes a careful B200 TP1 NVFP4 Qwen3.8-Flash-Next benchmark and GSM8K run. It is useful as a
datacenter throughput/reference point but does not transfer to consumer hardware targets.

DASLab's Flash-Next GSQ-RCO model history is unchanged: latest main commit remains `ed59f92`; no strict-window
checkpoint, RCO allocation, source-paired long-context result, or new benchmark landed. TurboQuant-MLX, MoEspresso,
mlx-serve and Ishizuki likewise have no Project-51-relevant strict-window update.

**Canonical numerical targets remain unchanged.** This delta promotes runtime baselines and exactness/state-retention
gates; it does not move 5070-Ti PP centers, dual-M1 40-TG/400-PP goals, AA priors, or the K6/V4 prior.


## 2026-09-30 12:39 ET consolidation delta — corrected AMD long-context MTP result and RX 6800 secondary lane

### vLLM #59448 correction strengthens the long-context MTP mechanism case

A 16:38:43 UTC correction to issue #59054 replaces the earlier short-sample 32K serving number for PR #59448.
On the same gfx1151 / Qwen3.8-27B / MTP-k=3 setup, steady-state measurement over 160 generated tokens with the first
five steps excluded gives:
- stock 2D verify gate: **581 ms/step, 3.2 accepted tokens/step, ~5.5 tok/s**;
- corrected 3D verify + masked-segment guards: **162 ms/step, 3.3 tokens/step, ~20.5 tok/s**;
- no speculative decoding: **92 ms/step, 10.9 tok/s**.

Thus the corrected kernel changes MTP from roughly a 2x loss into a **~1.9x steady-state gain over no-spec at 32K**
on that AMD RDNA3.5 box. The earlier statement that fixed MTP remained slower than no-spec at 32K is retired.
This remains architecture/runtime transfer evidence only; no Project-51 NVIDIA or Apple TG target moves.

### Secondary AMD lane — RX 6800 16 GB + 64 GB DDR4

This is a **low-confidence planning lane**, not a canonical target.

Current upstream Strata HIP documentation supports the RX 7900 XT/XTX gfx1100 Linux path, not RDNA2 gfx1030.
A community RDNA2 gfx1031 RX 6700 XT port has nevertheless served IQ3_XXS short prompts with MTP at **6-10 tok/s**
and high draft acceptance, but its ~1K+ multi-chunk prefill currently hits a routed-id failure. Exact RX 6800/gfx1030
Strata execution is therefore **not currently certified**.

For a fixed/tuned Linux RDNA2 port, the planning range for an RX 6800 16 GB with 64 GB DDR4 is:
- short / <=32K decode: roughly **12-18 tok/s**;
- ~64K decode: roughly **10-15 tok/s**;
- ~128K decode: roughly **8-12 tok/s**;
- cold prefill: order-of-magnitude **~150-350 tok/s**, strongly dependent on HIP dense kernels, CPU/DDR4, SSD residency
  and expert-cache hit rate.

A current minimally tuned/community RDNA2 build should be expected closer to **8-14 tok/s** short-context until the
long-prefill bug and architecture-specific tuning are resolved. The 64-GB upgrade primarily changes *feasibility and
residency* rather than raw GPU speed: it can keep much more of the CPU-expert complement resident and avoid pathological
SSD/page-fault behavior. Full 262K is not a comfortable 64-GB target on this 16-GB card; treat 64K-128K as the practical
first qualification range and 262K as a low-RAM/mmap experiment.

Evidence anchors:
- Strata issue #259: RX 6700 XT gfx1031 community port, IQ3_XXS, 6-10 tok/s short decode; long-prefill routed-id failure.
- Strata AMD_HIP_PERFORMANCE: RX 7900 XTX gfx1100 / 64-GB host, tuned IQ3_XXS path at 55-59 tok/s on 4K-9K fresh requests.
- Strata PR #247: RX 9070 16 GB / gfx1201, ~238 tok/s prefill and ~23 tok/s decode on a 4,445-token prompt.
- Strata PR #256: RX 9060 XT 16 GB / gfx1200, IQ1_M, 27-31 tok/s decode and 540-753 tok/s prefill.
- llama.cpp community RX 6800/6800 XT Qwen3.8 evidence confirms gfx1030 ROCm is viable but does not transfer directly
  to sparse Flash-Next/Strata expert-cache economics.

## 2026-09-30 12:22 ET consolidation delta — Strata 0.1.29, oMLX 0.7.0, and long-context verify gates

### Strata production baseline advances to 0.1.29+, but the stall family remains open

Strata 0.1.29 (commit `d6708a4aae15b4860000d54c8af9e84d684bce09`) is now the production baseline for new
Project-51 Strata runs. The release keeps fixed-cache output byte-identical to 0.1.28 on Q2_0/IQ3_XXS/IQ3_S/Coder
while adding faster QSA verify-window scoring, a software-pipelined prompt GDN recurrence, AVX2 expert-row prefetch,
and a faster sampled-token selector. The sampled selector is explicitly workload-dependent: on an RTX 5070 the
published Q2_0 gain ranges from about +4% at top-k 20 to +38-42% at top-k 64, while greedy decoding is unchanged.
Do not turn those sampling gains into a generic TG multiplier.

0.1.29 does **not** close the stability gate. Issue #251 reproduces a long-prompt stall on 0.1.29 with IQ3_XXS,
CUDA 13.0.2, a 4070 Ti SUPER 16 GB and 128 GB RAM: all 24 expert jobs finish, workers sleep, the GPU reaches layer
48, and the verify window remains stuck until the watchdog fires. Project-51 therefore keeps the exact-box >=8 h
soak, repeated cold long prompts, and watchdog-free completion as promotion requirements.

Issue #266 adds an agent-specific server race: a cancelled/aborted request whose generator finalizes after the next
request starts can clear the new request's status and produce `KeyError: 'tail'` / `RemoteDisconnected`. Add
rapid stream-abort -> immediate retry cycles to the agent soak; cancellation recovery is not certified merely by the
0.1.29 release's ordinary cancelled-prompt test.

### Windows 64-GB host admission now has a concrete host-registration failure mode

Strata issue #243 reports a single-GPU Windows 11 / 63.3-GB-RAM / RTX 4090 IQ3_XXS box where a failed whole-arena
`cudaHostRegister` followed by 28 GiB of sliced registration leaves every later `cudaMalloc` failing despite
roughly 19 GiB free VRAM and substantial free host memory/commit. Capping registered expert-arena memory at 8 GiB
lets the same machine reach READY in 51 s and serve at 40-44 tok/s. This is not an exact 5070-Ti receipt and it is
only a 131K configuration, so the ~90% conditional 262K/64-GB fit prior stays unchanged. It does make Windows host
pinning policy an explicit admission variable for the exact-box qualification.

The opposite OS-specific effect exists on Linux multi-GPU: issue #253 reports the same 8-GiB cap causing a Q2_0
32K prefill collapse from a locally patched 2,109.8 tok/s to 664.9 tok/s because expert-copy waits dominate.
Treat the pin cap as platform/topology-specific, not a universal tuning knob.

### Apple baseline advances to oMLX 0.7.0; M1-M4 mixed-width matrix use becomes a direct test

oMLX 0.7.0 is now the stable Apple baseline. Relevant durable properties include exact single-request Lightning-MTP
verify rows, the served-equivalent fused GDN norm fix, rebuilt memory admission, and an M1-Max native decode-attention
correctness fix. The release is a baseline promotion, not a new dual-M1 128K TG/PP receipt.

TensorFold PR #149 exposes a concrete pre-M5 Flash-Next inefficiency: 5/6/8-bit dense projections in mixed checkpoints
can fall through a row-at-a-time path rather than the matrix-unit backend. Its opt-in matrix path is bit-identical
between a 16-row window and 16 one-row steps in its tests. On M3 Ultra / Qwen3.8-Flash-Next oQ4e, the reported ranges
move from 83-111 -> 89-130 tok/s for one stream and 121-126 -> 140-168 for N=4, with only a small prefill change.
Those M3 Ultra numbers do **not** transfer numerically to M1 Max, but the mechanism is now a high-priority exact-M1
experiment at S=1 and MTP verify widths.

### Long-context MTP correctness remains a separate state-and-reduction problem

vLLM PR #59448 shows that short speculative verify queries can fall onto a path that walks the entire KV history;
on an AMD Strix Halo Qwen3.8-27B test, moving q_len=4 verify to a split-KV path produces large kernel-only gains at
long context, yet greedy continuations sometimes change because the reduction order changes. This is mechanism
evidence only, not a Project-51 speed transfer. Preserve source-equivalence tests when changing verify reductions.

SGLang PR #40001 independently shows that hybrid recurrent state under pipeline-parallel speculative decoding can
silently lose accuracy even while acceptance length looks normal when accepted GDN/KDA/Mamba state is not committed
on every stage or is paired with the wrong in-flight micro-batch. Project-51 continues to treat recurrent/QSA/MTP
state correctness as a first-class certification axis, separate from KV fit and acceptance rate.

### Strict-window negatives

No strict-window commit was found for the DASLab Flash-Next GSQ-RCO checkpoint, TurboQuant-MLX, MoEspresso,
mlx-serve, or Ishizuki. The latest commits observed for those projects remain outside this window
(DASLab `ed59f92`; TurboQuant-MLX 2026-09-19; MoEspresso 2026-09-24; mlx-serve 2026-09-30 00:50 UTC;
Ishizuki 2026-09-26).

**Numerical Project-51 targets do not move in this consolidation.** The new evidence changes baselines and
qualification gates, not the measured 5070-Ti PP centers, dual-M1 TG/PP target, AA priors, or K6/V4 quality prior.


## 2026-09-30 06:55 ET consolidation delta — Strata 0.1.28 and arithmetic-exact verifier gates

### Strata production baseline is now 0.1.28+

Strata 0.1.28 fixes the 0.1.27 draft-head VRAM-accounting regression: the expert cache now subtracts the MTP
draft head before sizing itself, so the configured reserve remains free instead of being consumed later. The old
1,058-1,100 MiB manual reserve is retained as a **0.1.27 diagnostic/control**, not the normal post-0.1.28 setup.

0.1.28 also clears stale cancellation/error state between requests, protects /status with the API key, refuses
explicit empty keys, fixes tool-call truncation when argument values contain literal closing-tag text, persists
installed-model host/API-key options, and reports the engine's actual final error on exit.

For multilingual/source-quality qualification, keep the default CJK-capable draft. The English/code-only draft is
an explicit capacity/performance arm: it saves about 110 MiB and is reported 1-2% faster on English, but
Chinese/Japanese/Korean receive almost no useful drafts.

### The 64-GB-host question has a new partial receipt, not a 262K proof

Strata issue #224 runs the native IQ3_XXS pack on an exact RTX 5070 Ti with a **62-GB Linux host**, INT8 KV and a
32K resident window. The self-built CUDA-12.8 engine faults in batched PLE on long prompts, but disabling the
batched PLE path completes an **11,105-token** prompt. This proves the near-target host class can at least load and
execute IQ3_XXS, but it is **not** a filled-262K receipt and does not move the ~90% conditional 262K/64-GB fit prior.

CUDA 12.8 remains outside the qualified RTX-50 lane. Reproduce #224 on CUDA 13.x before treating it as a current
general Strata defect.

### First-request/prompt stability is still an open qualification gate

Issue #217 was closed with 0.1.28 because its original report had exhausted VRAM and a stale stage label. A later
strict-window report still reproduces a driver-spin stall on **0.1.27** with more than 1.1 GiB free. Because that
later arm has not been rerun on 0.1.28, keep repeated cold-long-prompt starts and cancellation/retry cycles inside
the exact-box soak.

### Apple verifier exactness now includes GDN activation arithmetic

oMLX PR #4122 reproduces on **M1 Max 64 GB** that a fused speculative GDN norm can differ from the served SiLU graph
by one ULP at FP16/BF16 output solely because of a different float32 exponential implementation. A real checkpoint
matched 1,950 decode norm checks after selecting the served-equivalent expression.

Project-51 source-equivalence/MTP certification therefore requires **served-vs-fused GDN arithmetic parity**, not
only close float32 values or matching short text.

oMLX PR #3582 also makes the hardware boundary explicit: Affine4/Affine8 KV is aimed at M5; on M1-M4 the portable
path is a correctness fallback and TurboQuant remains the recommended compressed-KV route. Do not transfer M5
Affine capacity results into the dual-M1 plan.


## Certified exact 27B verifier state — external research cannot modify this

Current promoted stack:

- P58 FP16 GDN verifier prework
- P61 HPT2 HEADPAIR SDPA
- P69B3 SG2R4 Q8 M4 projection
- P69B6 DUAL64 verifier MLP
- P69B11 QKV(KP2)+Z(KP1) projection bundle
- P69B12 B/A idle-SIMD piggyback
- fixed D3 / verifier M4

P69B11/P69B12 remain effectively tied near 19.55 tok/s on the frozen 29,297-token ruler;
P69B12 remains promoted because its paired certification is stronger causal evidence.

**Next exact-verifier work is P69B13 using existing profiling only.** Do not rerun P69B7
profiling or reopen closed P69B5/P69B6-D/P69B8/P69B9/P69B10-C/P69B11/P69B12 work.

## Durable exact-hardware anchors — 2x M1 Max 64 GB / Thunderbolt 4

### KNOWN since 2026-08-01 — DS4 #607, pre-0731

Source: https://github.com/antirez/ds4/issues/607

- 2x MacBook Pro M1 Max 64 GB
- direct TB4
- serial layer/pipeline split 0:23 / 24:output
- fully resident q2-q4-imatrix, ctx 65,536, 32-bit distributed activations
- long-document decode: 10.03 / 10.07 tok/s
- code decode: 11.00-12.95 tok/s
- long-prompt prefill: 153.7-162.7 tok/s

This predates 0731. It is a topology/economics anchor, not a 0731 result. Plain serial layer
PP on exact M1-Max/TB4 hardware is a low-teens dependent-chain decode system, not a near-2x
multiplier.

### KNOWN — DS4 #922, exact 0731 long-context receipt

Source: https://github.com/antirez/ds4/issues/922

- 2x M1 Max 64 GB / TB4
- DeepSeek-V4-Flash-0731 Quality128, 95.76 GiB
- layers 0:22 / 23:output
- 8-bit distributed activations
- ctx allocation 262,144
- 34,384-token distributed prefill: ~152 tok/s, ~225 s
- 51K CLI prompt succeeds
- external USB SSD mmap caused post-prefill SIGBUS; internal NVMe removed the failure
- TSO=0 and removal of a ~46 GB background memory consumer also mattered to stability

Still no completion-token count or sustained decode TG. Never infer TG from the reported
257-second successful end-to-end completion.

### KNOWN — exact dual-M1 Flash-Next RPC correctness

Source: https://github.com/ggml-org/llama.cpp/issues/27993

Exact 2x M1 Max 64 GB / point-to-point TB4 with Qwen3.8-Flash-Next UD-IQ4_XS. PR #27960
fixed deterministic all-zero output beyond roughly 2K prompt length. 2.5K/4K and q8 KV runs
then became coherent. A 115K/256K needle was started, but no result or sustained TG has been
published.

Distributed recurrent/QSA correctness remains a mandatory bring-up gate before throughput.

## Durable single-M1 Flash-Next calibration

Reproducible M1 Max 64 GB custom llama.cpp work anchors the hardware class:

- target-only ~10.9 tok/s @4K, ~10.0 @32K, ~9.2 @64K, ~8.0 @128K
- native MTP ~17.6 tok/s @4K and ~13 tok/s @128K in the reproducible sweep
- later tuned same-author configuration around 12.9 target-only / ~22 MTP
- prefill roughly 150-180+ tok/s depending on context/configuration

Flash-Next's sparse PLE/n-gram table is a much better SSD-offload candidate than routed
experts: tiny indexed reads can be cheap while expert streaming repeatedly touches much
larger weight volumes.

## Established Flash-Next optimization seams

Future passes should seek status/performance updates rather than rediscover these:

- exact/direct QSA scoring and deterministic selection
- gathered/selected-KV sparse attention instead of full-context masked attention
- QSA/indexer top-k acceleration
- resident PLE / GDN / hyperconnection projections
- batched SSD-backed PLE gather without host synchronization
- MTP prompt-history sidecar / warm-prefix restoration
- recurrent speculative checkpoints kept on-device
- context-adaptive verify width/depth
- compiled multi-row decode and reduced host dispatch
- n-gram-history self-speculation for repeated code/agent workloads
- exact resident prefix/cache reuse
- per-projection mixed quantization as a separate lossy capacity track
- stage-local recurrent state under PP; avoid chatty TB4 collectives
- continuous-batching QSA/cache state must be explicitly ragged-row safe
- MTP economics must be qualified separately for greedy and real sampling settings

### 2026-09-30 08:40 UTC exact-5070Ti filled-257K / PP recalibration update

- **NEW — first exact RTX 5070 Ti Strata receipt at genuinely filled near-native context:** Strata issue #200 reports **RTX 5070 Ti 16 GB (sm_120), Ryzen 7 7700, 93 GB RAM, Ubuntu 24.04, CUDA 13.2, IQ3_XXS native pack, streamed INT8 KV with 32,768 resident cells, MTP spec4, context 262,144**. A **257,466-token prompt was read from zero in 96.5 s = 2,668 PP**. This is genuine deep-context work, not allocation-only. Output at ~151K–257K was **95–118 TG**, but the reporter explicitly says these were list-style answers with unusually favorable draft acceptance; treat that TG range as an optimistic workload receipt, not a generic 262K center.
- **Host-memory evidence from the same exact-card run:** pinned K/V was **1.55 GiB @128K / 3.09 GiB @262K**; after load, the 93-GB machine reported roughly **44 GB / 43 GB system RAM available** at 128K/262K respectively. That implies the loaded model/runtime footprint itself is nowhere near 93 GB and materially narrows the 64-GB uncertainty. It still does **not** prove a 64-GB machine because transient load/staging and OS headroom may differ.
- **P51 fit recalibration:** exact GPU + native-context feasibility is now physically proven. For the actual Project-51 target — IQ3_XXS + compressed/streamed KV on 5070 Ti 16 GB + 64-GB host — move the conditional physical-fit prior **~85% -> ~90%**. The only major physical-fit unknown is now the smaller host's peak simultaneous allocation/staging, not VRAM or 262K execution correctness.
- **NEW — exact-card PP targets were stale low:** issue #199 on the same RTX 5070 Ti / IQ3_XXS path measures two ~60K prompts read from zero at **2,993 / 3,000 PP** with a safe 1,058-MiB VRAM reserve; issue #200 measures **2,668 PP at 257K from zero**. The old P51 IQ3_XXS PP centers (1,650 / 1,550 / 1,500 at 32/64/128K) are no longer credible for current Strata on this GPU class. New planning centers: **~3,000 PP @32K, ~2,900 @64K, ~2,750 @128K, ~2,500 @262K**. These are production-planning centers with a Windows/64-GB haircut, not claims that every workload or host reaches the Linux measurements.
- **NEW — long-context retrieval quality degrades with length even when KV precision does not explain it:** issue #200's adversarial exact-value retrieval test scores INT8 KV **10/10 @29K, 9/10 @73K, 8/10 @151K, 6/10 @257K**. At 151K, FP16 KV gives the **same 8/10 and the same two wrong answers**; at 257K FP16 is **7/10 vs INT8 6/10**, while costing **18–20% PP** and leaving TG unchanged. P51 consequence: keep INT8 as the source-quality control; do not assume higher KV precision fixes semantic long-context decay. 262K certification needs MRCR/needle/agent continuity and compaction policy, not just cache-precision A/B.
- **NEW — 16-GB VRAM reserve needs to account for the larger CJK MTP draft:** issue #199 measures 0.1.27 + `rt-cjk` + vision + IQ3_XXS on RTX 5070 Ti with only **154–156 MiB free** under setup's old 700-MiB reserve, below Strata's own 256-MiB low-headroom threshold. Raising reserve to **1,058 MiB** leaves **~510 MiB free**, costs only ~**2% PP**, and does not reduce TG in the reported runs. P51 production rule: for vision + CJK draft on 16-GB Blackwell, start around **1.0–1.1 GiB reserve** and record actual post-load free VRAM; do not maximize expert slots into the stall-warning region.
- **NEW — Strata sm_120 Linux toolchain gate:** issue #220 reports engine 0.1.27 built with **CUDA 12.8** on an RTX PRO 5000 Blackwell deterministically crashing in MTP prefill with an illegal memory access; rebuilding the same source with **CUDA 13.0** makes a 17,104-token prompt run at **2,473 PP / 98 TG**. P51 rule: Strata sm_120 builds require CUDA 13.x qualification; record toolkit/runtime with every result. Keep this separate from the existing llama.cpp IQ-compiler rule requiring CUDA 13.2.2+ for the known silent IQ corruption bug.
- **NEW — Strata 0.1.27 still has an unresolved first-request batched-prefill stall on another 16-GB NVIDIA card:** issue #217 reproduces a watchdog stall on RTX 5060 Ti / Swift IQ2_XS before generation, with the GPU ring fired but plan/copy flags still zero. It survives prior generation-stall and stale-error fixes. No exact-5070Ti reproduction yet, so no target-number penalty, but current production promotion still requires the user's own >=8h soak plus repeated cold long-prompt starts.
- **NEW — oMLX Qwen3.8-Flash-Next B8 shows shared MTP can lose to MTP-off:** issue #4111 on M5 Ultra reports **272 TG aggregate with MTP vs 293 TG MTP-off** at eight concurrent requests. A depth-3 shared verify of 8 requests costs **81.5 ms** vs **23.9 ms** for an ordinary 8-row decode step, and even parked MTP adds head-maintenance overhead (**25.1 vs 23.6 ms** per 8-row ordinary step). P51 scheduler rule strengthened: verifier depth/enablement is a **batch-size and context dependent decision**; carry a proven “park MTP” verdict across stable cohorts rather than relearning through many losing cycles.
- **NEW — mlx-serve exposes a >32K-row sorted-gather parity failure on M5 Max:** issue #649 finds the segmented NAX sorted gather differs from stock at **33,010 rows, n=64, k=128, 4-bit/group64** while 81,920-row Flash-shaped large-N/K cases pass. P51 Apple gate: kernel certification must sweep both **row-count boundaries and small-N/K tiles**; passing the long-context production shape does not prove neighboring verifier/prefill tail shapes.
- **NEW — SGLang PD/HiCache restore now clamps to the frontier promised at admission:** commit `51cae5f3` fixes a race where the radix tree grows while an L3->L2 restore is pending, causing a later rematch to return more tokens than prefill had committed to the decode request. P51 transfer/root rule: once a restore/import frontier is promised, later cache growth may not silently advance it; imported state is valid only through the **committed promised frontier**, even if a fresh lookup can match more tokens.
- **NEW — SGLang adds nightly Qwen3.8-Flash-Next-FP8 graph-mode accuracy on AMD:** commit `b87a241a` runs GSM8K + multimodal smoke on MI35x TP1 and MI30x TP2+EP2 with EAGLE speculation and graph decode. Across ROCm 10/7.2.0/7.2.4 the reported GSM8K is **0.968–0.971**. This is useful cross-backend model/runtime correctness evidence, not a P51 NVIDIA/Apple performance transfer.
- **SAME-DAY CURRENT — community Strata adoption on 64-GB hosts continues, but no new exact 64-GB filled-262K IQ3_XXS receipt was found.** A current Reddit report shows RTX 5070 Ti 12-GB-class/64-GB systems running IQ3_XXS at shorter depths and users reporting large Strata speedups; useful adoption signal only.
- **No new exact dual-M1 filled-128K receipt; no new DASLab source-paired 262K semantic-quality certification; no strict-window TurboQuant Flash K6/V4 implementation.**

**Target effect:** IQ3_XXS PP centers move to **3,000 / 2,900 / 2,750 / 2,500** at 32K / 64K / 128K / 262K. Conditional 5070Ti+64GB compressed-streaming 262K physical-fit prior moves **~85% -> ~90%**. TG centers and AA priors remain unchanged pending a controlled workload at 257K.

### 2026-09-30 05:37 UTC QSA-FP8 / long-context batching / snapshot exactness update

- **NEW — SGLang Qwen3.8-Flash-Next compressed-QSA indexer cache can use FP8 e4m3 with strong real-task parity:** merged PR #39614 stores only the **compressed QSA index keys and index query** as plain e4m3; the pending raw-key ring stays BF16, group mean/norm/RoPE compute stays BF16/FP32, and sparse attention's main KV cache is unaffected. On Qwen3.8-Flash-Next-FP8 / B300, BF16-indexer vs FP8-indexer results were: GSM8K **97.80 vs 97.65**, AIME26 xhigh pass@1 **98.33 vs 99.17**, GPQA-D xhigh pass@1 **92.11 vs 91.98**, majority@8 **93.18 vs 92.93**. This is the first strong evidence that one piece of QSA state need not remain BF16 for source-like behavior.
- **QSA-state contract refinement:** keep **logical/structural indexer state exact** — block positions, pending-ring lineage, spare/dead row identity, page/slot mapping, checkpoint frontier. But allow the **compressed normalized index-key rows** themselves to enter a qualified FP8-storage lane. Do not conflate this with quantizing the full-attention K/V payload or with reconstructing indexer state from generic KV.
- **Memory effect is modest but real:** for the Qwen4/Qwen3.8 compressed profile used by SGLang (1 index KV head, 128 dim, compression ratio 4) and 12 QSA/full-attention layers, BF16 compressed-key storage is about **768 B/token** and FP8 about **384 B/token**, so at 262,144 tokens the theoretical reduction is about **96 MiB**. The pending ring remains BF16. This is useful margin, not the primary 64-GB-fit lever. Current SGLang FP8 scoring is gated to SM90/SM100, **not RTX 5070 Ti sm_120**, so Project 51 must separately qualify/implement the Blackwell path before taking the memory credit on the user's box.
- **NEW — SGLang fuses QSA KV preparation / sparse block expansion and Qwen3.8 graph-replay metadata:** strict-window commits #40972/#41173 reduce the number of expansion/packing launches and preserve graph-stable QSA metadata across draft steps. P51 implication: with compressed/selective KV, carry compressed block identities as long as possible and expand/gather only at the final attention boundary; verifier rows must share graph-stable logical->physical metadata rather than rebuild it independently.
- **NEW — vLLM HiSparse proves MTP verification rows need one per-request residency union:** PR #59235 fixes a race where multiple verification rows of the same request independently claimed/evicted shared hot-cache slots. The new kernel unions all rows' selected host pages, resolves the union once, loads a shared page once, then maps each row onto the stable result. Race failed **30/30** on the old kernel and passes on H100/H200/B200; steady H100 residency time improved **155->64 us (1 req), 185->87 us (8), 264->167 us (32), 373->268 us (64)**. P51 rule: any MTP/S>1 sparse state working set — KV, QSA-selected pages, or expert residency — must be planned as the **union across the verification window** before mutation/eviction, not independently per row.
- **NEW — vLLM HiSparse host tier now refuses GPU-only pages:** PR #59036 makes host backing a hard admission invariant; every GPU page must have a host block so it can later be written back/reclaimed. In-flight spill ownership also blocks premature reuse. P51 rule: tiered state counts as evictable only when durable backing is already reserved/owned; never admit a GPU-only page and assume future host capacity will appear.
- **NEW — oMLX split-GDN exact-prefix persistence:** commit `cb157991` persists the exact terminal recurrent state for static/system-tool prefixes in an SSD sidecar. Split-GDN exact-prefix blocks are domain-separated from ordinary partial-prefix matching, and non-recurrent placeholder blocks cannot be reused as generic state. This is directly aligned with P51's persistent canonical root: exact static-root images need a separate identity/domain from ordinary token-prefix cache entries.
- **NEW — oMLX fixes recurrent tail accumulation:** `a28e5a87` applies tail-tip lineage to every layout, not only rotating-attention models. Hybrid GDN/QSA layouts had been retaining one full-state tail per turn indefinitely; now the previous turn remains as edited-turn fallback and the one two turns back is deleted with its GDN sidecar. P51 rule: root/private-suffix persistence needs an explicit **tail-generation retention policy**; “cache every valid state” silently destroys long-running resident capacity.
- **NEW — Strata unified conversation snapshot PR #189 reaches a 119,987-token soak with IQ3_S:** on RTX 4090 / 0.1.27, the shared snapshot core covers main+draft KV, GDN/PLE, indexer state including spare key, retained checkpoints, INT8 streamed/ring and K8V4 identity-layout cases. Thirty A/B/A-style cycles span **2,026 / 39,985 / 119,987-token** contexts with exact baseline output/state parity and stable retained payload. Physical-RAM admission checks Linux/Windows, invalid images fail before writes, and transfer failure is fatal instead of partial continuation. This materially strengthens the persistent-agent-root/state-image design, but is not a throughput or exact-user-hardware receipt.
- **NEW — Strata cancellation bug + exact 5070-Ti recovery receipt:** issue #183 / PR #194 validates on **RTX 5070 Ti 16 GB**, IQ3_XXS native pack, INT8 streamed KV, `--kv-resident 32768`, MTP spec4. Cancelling a 34,719-token prefill previously left stale `err="cancelled"` and killed the next long request; the two-line fix keeps the engine alive, resumes from the **16,384-token checkpoint**, and produces the same 64 token IDs as a fresh read. This is useful exact-box state/cancellation evidence, but not a 262K-filled receipt.
- **SAME-DAY independent deep-context Strata receipt (different hardware):** issue #183's original reporter runs **IQ3_S, context 262144, streamed INT8 KV / 32K resident** on RTX A4500 20 GB with 377 GB host RAM and shows a cancelled request after processing a **204,456-token prompt at 2,841 PP**. This proves Strata's hybrid state/KV streaming path can execute genuinely deep context with IQ3_S, but the large host RAM prevents direct transfer to the user's 64-GB fit question.
- **RECOVERED CURRENT exact 5070-Ti allocation receipt:** an Unsloth/llama.cpp report configures **UD-IQ3_XXS + Q4_0 KV + 262,144 context** on RTX 5070 Ti 16 GB and runs at **20.44 TG / 129.29 PP**, but the measured prompt is only **2,409 tokens**. Treat this as full-window allocation/startup evidence, **not filled-262K throughput or resident-state evidence**.
- **NEW — long-context Apple batching can collapse below solo:** oMLX issue #4110 on **M1 Ultra 128 GB**, Qwen3.8-27B oQ4e + TQ8 KV, reports solo at ~20K context **21.7 TG**, while two concurrent MTP-off requests fall to **~5.4/5.8 TG each (~11.2 aggregate)**. Short-context two-way reaches **28.9 aggregate**, so the failure is context-dependent; effective bandwidth falls from ~390 GB/s solo to ~110 GB/s batched. P51 implication: do not assume B2/B4 improves aggregate throughput at long context merely because weights are shared. Multi-agent Apple targets require explicit 16K/32K/64K/128K batch ladders, not short-context scaling.
- **NEW — TensorFold two-Spark parallelism shows the opposite when the runtime is healthy:** issue #123 reports Flash-Next TP2 on two DGX Sparks: 1 user **111 TG -> 110**, 2 users **91 -> 111 aggregate**, 4 **92 -> 148**, 8 **91 -> 188**, with byte-identical replies vs draft-off in the tested cases. This is encouraging distributed/concurrent mechanism evidence but cannot cancel the M1-Ultra long-context negative; hardware/runtime/context differ.
- **NEW — mlx-serve multirow HC read optimization is not bit-identical for 8-bit HC weights:** commit `933566c4` saves about **1.00 ms/step at 4 streams** but rare BF16 elements differ by a few ULPs; stacked-one-row equality holds for 4-bit HC or when `MLX_SERVE_HC_UV=0`. P51 Apple AA/source-equivalence rule strengthened: multirow performance kernels that alter reduction/projection numerics must be disabled or separately certified on near-tie real-model trajectories.
- **No strict-window Strata 0.1.28/0.1.29 release, no exact 5070-Ti 64-GB filled-262K IQ3_XXS run, no new public exact-M1-Max ~27-TG receipt, and no new DASLab source-paired 262K semantic-quality result.**

**Target effect:** no TG/PP center change and no change to the ~85% conditional 262K physical-fit prior. Add FP8 compressed-QSA keys as an optional post-baseline memory lane; add union-residency and long-context B2/B4 batching gates; strengthen exact-prefix/root/tail-lifetime rules.

### 2026-09-29 23:52 UTC Flash-TurboQuant physical proof / cache-core update

- **RECOVERED OLDER but target-moving — Flash-Next compressed KV already exists in llama.cpp research forks:** the prior statement that the required Flash/QSA compressed-KV path "does not yet exist" was too broad. It is true for **Strata** and **TurboQuant-MLX**, but at least two public Qwen3.8-Flash-Next llama.cpp research trees have implemented real compressed KV while retaining the model's hybrid sparse-attention machinery. This materially lowers implementation risk for P51: we need a Strata/CUDA adaptation, not a first-ever proof that Flash-Next can carry compressed full-attention KV.
- **Strongest recovered physical receipt — 16-GB GPU + IQ3_XXS + native 262K allocation:** `starsder/qwen3.8-flash-next-inference-research` documents Qwen3.8-Flash-Next **UD-IQ3_XXS**, `-c 262144`, on an **RTX A5000 16 GB** / 128-GB host. Only **12/48 layers** are full-attention KV layers (2 KV heads, head_dim 256). At 256K it records: F16 KV **6.0 GiB**, q8_0 **3.19 GiB**, q4_0 **1.69 GiB**, TBQ4 **1.52 GiB**, TBQ3 **1.15 GiB**. In the historical matrix TBQ3 leaves **51 MoE-cache slots** versus 29 for q8_0 and reports peak GPU memory about **14,496 MiB**. This directly proves that **16-GB VRAM is not the blocker for IQ3-class Flash at full native context when KV is compressed**. Host RAM was 128 GB, so it does not by itself prove the user's 64-GB host fit.
- **Recovered TBQ3 quality receipt — useful but not AA certification:** same research tree's controlled short PPL/KLD matrix gives f16 PPL **2.0120**, q8_0 **2.0128 / mean KLD 0.03085**, q4_0 **2.0234 / 0.05689**, and TBQ3 **2.0728 / 0.11640**. TBQ3 is therefore a real capacity format, not quality-neutral on that fixture. TBQ4 was broken/unusable in that branch's tested FA path (single-chunk PPL ~63.7), so do not treat its 1.52-GiB capacity number as a valid quality receipt.
- **Independent second Flash-TurboQuant implementation — `thadreber-web/llama.cpp-qwen38-flash-next`:** Turbo3 K+V on Qwen3.8-Flash-Next measured **40.57 vs 40.02 TG** for q8_0 (n=10; statistically indistinguishable) and saved **341 MiB** in the tested 131K-class serving configuration. A later same-binary quality check reports about **+2.56% PPL vs q8_0**. The implementation explicitly avoids double Hadamard rotation and integrates recurrent-state rollback for MTP. This independently corroborates that Flash-aware TurboQuant KV is implementable and useful for memory even when it gives no speedup.
- **Geometry correction strengthens the fit model:** Qwen3.8-Flash-Next has only **12 full-attention layers**, not 48 KV-bearing layers. This explains why KV is only a few GiB even at 262K and why KV compression buys roughly 1-2 GiB rather than tens of GiB. P51's Strata-specific 3.6-GB INT8 figure remains the direct planning anchor because Strata includes its own block/draft/streaming overhead; the llama.cpp q8_0 **3.19-GiB** figure is a useful lower cross-runtime anchor.
- **262K fit prior moves:** conditional on implementing compressed host KV without a full expanded duplicate, the overall **IQ3_XXS + 262K + 16-GB GPU + 64-GB host physical-fit prior rises from ~75-80% to ~85%**. GPU-side feasibility is now effectively high-confidence; remaining risk is host-RAM admission/staging and Strata integration, not VRAM capacity.
- **K6/V4 remains the preferred custom quality rung:** existing Flash implementations expose roughly 3- and 4-bit TurboQuant-like formats, not P51's proposed 6-bit-K / 4-bit-V mix. The observed TBQ3 PPL/KLD degradation is a reason **not** to jump directly to 3-bit K/V. K6/V4 remains a conservative intermediate whose long-context/source-like quality still needs direct Flash measurements. Do not raise its AA prior merely because TBQ3 fits.
- **Porting strategy update:** mine the existing qwen4exp llama.cpp TBQ plumbing for cache geometry, rotation ownership, CUDA encode/decode, FA integration and QSA separation; do not model the Strata work on TurboQuant-MLX's generic `KVCache` replacement, which intentionally skips Flash's `_AttnCache`.
- **RECOVERED CURRENT — Strata 0.1.27 officially ships the CJK draft-subset fix:** release commit `a7908053` landed at **20:58:59 UTC**, before this pass's hard boundary, so classify RECOVERED CURRENT. Setup now replaces known older draft vocabularies with a subset including Chinese, Japanese and Korean. This promotes our earlier #137 finding from external patch evidence to shipped Strata behavior; domain/output-vocabulary coverage remains a general certification gate.
- **NEW strict-window Strata snapshot-core convergence:** #57 now reports a unified RAM + optional NVMe implementation on the shared snapshot API, with bounded staging, integrity/compatibility checks, atomic disk writes and quotas. Host-level serialization/corruption/restart/eviction/admission tests pass; full GPU/model validation for K8V4, batched draft KV and disk restart parity is still pending. A separate Windows 0.1.27 low-RAM snapshot test on RTX 4070 Laptop / 64 GB reused 3,216 of 3,223 tokens after three unrelated calls and returned in **0.8-1.4 s vs 10.7-11.9 s cold**, but this is only a 3.2K bounded fixture.
- **NEW strict-window TensorFold real-64GB memory-accounting warning:** on M5 Pro 64 GB / Flash-Next SSD experts, 0.4.0 fixed kept-prompt reuse at ~34.4K (**2.18 s resumed vs 195.4 s cold**) but still advertised a **65,536** window while refusing a 65,378-token request at an admission limit of **51,392** on a fresh server. P51 rule reinforced: advertised/resident-context capacity must be derived from the same live accounting used for admission and checkpoint retention; startup fit estimates are not capacity evidence.
- **NEW strict-window SGLang GDN verifier tuning:** SM90 target-verify recurrent GDN now uses a narrow BV=4 launch for N<=64 only after bit-exact tests against the previous BV=32 result across tree/non-tree verification. Cross-hardware only, but it reinforces P69's rule: verifier-specific launch tuning is allowed only behind exact output/state parity.
- **NEW strict-window vLLM hybrid-prefix guard:** a prefix-match unit that a single KV cache group cannot honor is now rejected rather than accepted into an inconsistent hybrid-cache configuration. P51 root/cache rule: prefix granularity is part of the cache-state contract; every participating state group must be able to represent the chosen reusable boundary.
- **NEW strict-window Strata AMD independent run:** issue #178 reports a Radeon AI PRO R9700 32 GB / ROCm 7.14 build running Coder IQ1_M at 128K with ~27 GB mapped host RAM, **62.7 PP / 44.7 TG** and 12/14 MTP acceptance. Useful evidence that Strata's architecture is not CUDA-only theater; no target effect for the user's NVIDIA lane.
- **No strict-window exact 5070-Ti 262K IQ3_XXS run, no new public M1-Max ~27-TG receipt, and no new official DASLab source-paired 262K semantic-quality result.**

**Target effect:** keep all existing TG/PP centers. Raise only the conditional physical-fit prior for **IQ3_XXS + genuine 262K + compressed Flash-aware KV on the user's 16-GB/64-GB box** to **~85%**. The quality and production-readiness gates remain separate.

### 2026-09-29 21:50 UTC compressed-KV / 262K-IQ3_XXS target update

- **PROJECT TARGET PROMOTION — IQ3_XXS + native 262K on RTX 5070 Ti / 64-GB host:** the preferred capacity direction is now to preserve the **3.00-bpw GSQ-RCO IQ3_XXS transformer** and compress/stream KV rather than immediately dropping weights to IQ2_XS. Stock Strata's current cap is conservative admission policy, not proof of a hard physical impossibility: `setup.py` models IQ3_XXS at **60 GB normal RAM / 42.9 GB expert arena**, INT8 streamed KV at ~**13.7 KB/token** (~3.6 GB at 262K), plus a ~1-GB admission margin. That simple sum lands around **64.6 GB**, explaining the forced 128K cap on <90-GB hosts.
- **RECOVERED CURRENT — TurboQuant-MLX Flash-Next audit corrects an important assumption:** although TurboQuant-MLX supports Qwen3.8-Flash-Next weights, **`--kv-bits` currently has no effect on Flash-Next**. Flash uses an `_AttnCache` subclass that carries the QSA sparse-indexer keys; replacing it with the generic TurboQuant cache previously dropped those keys and silently changed decode into effectively dense attention. The runtime now refuses to convert that subclass. Therefore P51's compressed-KV lane requires a **Flash/QSA-aware cache that preserves indexer state separately**, not a command-line toggle on an existing implementation.
- **TurboQuant 6-bit is implemented generically, but physical storage is not ideal 6.0 bpv:** the MLX codec accepts 1-8-bit Lloyd-Max codebooks, including 6 bit. Its generic uint32 packing stores only **5 six-bit indices per word**, so K6 indices consume **6.4 physical bits/value**. With one FP16 scale per 64-value group, K6 is ~**6.65 bpv** and V4 ~**4.25 bpv**; equal-sized K/V therefore make **K6/V4 ~5.45 bpv effective storage**, not 5.0.
- **Revised 262K memory prior:** if a Flash-aware K6/V4 codec replaces Strata's current INT8 QSA KV with comparable geometry, the first-order storage ratio is roughly **5.45 / ~8.25 ~= 0.66**. The current ~3.6-GB 262K INT8 host KV would therefore be roughly **~2.4 GB**, saving about **~1.2 GB**. K6/K6 is closer to ~6.65 bpv / ~2.9 GB and probably buys too little margin; K4/V4 is ~4.25 bpv / ~1.9 GB but has a materially higher quality risk. These are **format-level estimates**, not measured Flash receipts.
- **Quality evidence argues against jumping straight to 3-bit KV:** the broader 2026 TurboQuant ecosystem now treats FP8 as the quality baseline when 2x compression is enough and, in independent long-context evaluations, prefers a 4-bit no-QJL/norm-corrected lane over 3-bit variants; reported 3-bit modes can lose **15-25 benchmark points at >=128K** on some models. A separate 8-model reference study finds optimal K/V bits are architecture-dependent: examples include **K6/V4**, **K6/V3**, and Qwen-family cases requiring **K8/V4**. P51 should therefore test K6/V4 as a research rung, not assume it is source-like.
- **Flash-specific protected state remains non-negotiable:** QSA/indexer selection state, its spare/dead row identity, recurrent/GDN state, MTP/draft state and checkpoint/frontier identity stay outside the lossy KV codec. Compress only the full-attention K/V payload first; do not let a generic cache replacement erase or reconstruct QSA metadata.
- **Compressed streaming is part of the target identity:** a 262K success only counts if compressed KV remains compressed in host storage and across the hot transfer path. Dequantizing the entire 262K history into a persistent/large temporary buffer defeats the RAM target. Preferred implementation: compressed host pages -> gather only selected/resident cells -> dequantize into registers/shared scratch for attention. The resident GPU KV window can remain ~32K initially; any VRAM saved should be reinvested in hot experts or a larger resident window.
- **Feasibility split:** physical-fit feasibility for **IQ3_XXS + 262K + ~5.5-bpv K/V on 64 GB** is now a first-class planning target at roughly **~75-80%** conditional on a correct Flash-aware implementation. Source-like long-horizon quality for K6/V4 is lower-confidence (**~60-70% prior**) until Qwen3.8-Flash-Next 262K AA/retrieval/agent tests exist. End-to-end production readiness is lower still because no current Strata/TurboQuant Flash implementation provides the required compressed-QSA streaming path.
- **RECOVERED CURRENT — TurboQuant-MLX weight result is useful but not KV evidence:** its published Flash-Next 52.0-GiB TQ mixed-weight build runs fully resident on 64-GB Apple hardware, and n-gram SSD offload cuts active memory **52.01 -> 34.13 GiB** bit-identically for that runtime. This supports aggressive memory engineering around Flash but must not be cited as proof of compressed Flash KV.
- **NEW strict-window vLLM Mamba checkpoint fix — `d882bddb`:** sparse checkpoint retention could drop the reusable **prompt-end** recurrent checkpoint because the final partial prompt block looked transient. vLLM now explicitly preserves the computed prompt-end checkpoint and verifies a follower resumes from it. P51 root/cache rule strengthened: sparse retention may discard intermediate boundaries, but the canonical materialized prompt-end frontier must be pinned independently.
- **NEW strict-window SGLang DFlash auxiliary-state sharing — `84523d67`:** multiple decode CUDA-graph sizes now share one preallocated packed auxiliary-hidden-state output for DFlash target->draft transfer rather than each graph pinning its own buffer. The draft consumes the buffer before the next target forward overwrites it. P51 rule: verifier/drafter auxiliary state can be **single-owner, cycle-scoped scratch** when lifetime is proven; do not multiply resident memory by graph/S variants unnecessarily.
- **NEW strict-window mlx-serve NAX canary follow-up — `ff7f359b`:** a per-shape kernel config cache was growing with every prompt row count and canary error handling could consume a prior operation's latched Metal error. Configs are now per-call and canaries drop only errors they raised. P51 lesson: parity/fallback canaries must not hide unrelated forward failures, and shape-keyed runtime caches need bounded lifetime.
- **No strict-window new exact-M1-Max Flash receipt, no new Strata 0.1.26 exact-user-box 262K IQ3 receipt, and no new official DASLab Flash IQ3_S long-context source-paired semantic result.**

**Target effect:** add **IQ3_XXS 3.00-bpw + native 262K + Flash-aware compressed KV** as the preferred 5070-Ti/64-GB maximum-context research lane. Keep INT8 at 128K as the source-quality control, K8V4 as the currently implemented Strata capacity control, and treat K6/V4 as the first custom TurboQuant-style candidate. No existing TG/PP center moves until a physical 262K IQ3_XXS run exists.

### 2026-09-29 20:40 UTC Strata-0.1.26 PP / width-invariance / transfer-region update

- **NEW strict-window Strata 0.1.26 full prompt matrix:** on the same weaker RTX 5070 12 GB / Ryzen 5 7600 / 64-GB Windows calibration box and the same code-agent prompts, IQ3_XXS now measures **1,745 / 1,609 / 1,602 PP** at 32K / 64K / 128K and IQ3_S **1,624 / 1,640 / 1,443 PP**. Versus 0.1.22, the documented prompt gains at 32K-128K are **8-28%** depending on quant/context. These receipts materially clear the existing P51 5070-Ti PP centers and justify another conservative PP true-up.
- **0.1.26 mechanism attribution:** the new matrix combines 0.1.24 tensor-core QSA selection, 0.1.25 mapped grouping tables/fused norms and 0.1.26's batched MTP draft-layer prompt pass. The 0.1.26 engine release commit itself landed at **18:01:05 UTC**, before this pass's strict boundary; classify it **RECOVERED CURRENT**, while the full speed-table publication at **20:09:44 UTC** is NEW for this pass.
- **Output TG is not promoted from the 12-GB matrix:** IQ3_XXS is only **58.5 / 57.2 / 49.0 TG** at 32K / 64K / 128K and IQ3_S **48.3 / 46.3 / 45.5 TG** on this weaker card. The exact-GPU-class RTX 5070 Ti 128K IQ3_XXS receipt at 79.7 TG remains the stronger P51 decode anchor. The new matrix is a **PP target mover only**.
- **UPDATE — verifier width changes native CPU expert arithmetic in current Strata:** issue #152 demonstrates that singleton native i-quant expert groups use ggml `vec_dot` while groups with `nt>=2` use custom AVX paths whose FP32 reduction order differs. Replaying fixed rows produced **9,566 differing cells** between singleton and grouped execution; forcing ggml `vec_dot` at widths 1/2/4 restores bitwise equality, and a fixed 21,999-token greedy prompt then matches plain/MTP target tokens. The maintainer confirmed the bug in this strict window. Temporary width-invariant mode: **`STRATA_NO_IQ512=1 STRATA_NO_IQ256=1 STRATA_NO_IQ4NL=1`** at some CPU-speed cost.
- **P51 exactness consequence:** target-model arithmetic may not depend on speculative/verifier width. All source-equivalence/AA/MTP acceptance certification must use a width-invariant expert path or a fixed upstream engine. Published default-path TG remains a valid physical speed receipt, but it is **not an exact-serial quality certificate** while this bug is present.
- **NEW Strata low-RAM operational lane:** 0.1.26 can mmap `experts.bin` instead of pinning the whole expert corpus in committed RAM when experts + OS headroom do not fit. On the Coder example, committed memory falls roughly **36 -> 13 GB** with the same answers. Large GPUs can remain near normal speed; smaller GPUs fetch more experts from SSD and can slow substantially. For the user's 64-GB host, this is an **admission/stability fallback** for tight IQ3_S configurations, not the canonical performance baseline.
- **Windows memory-accounting clarification:** a same-day Strata maintainer response confirms Task Manager "shared GPU memory" can be the same pinned expert RAM counted again, while Windows also charges VRAM against commit/pagefile accounting. P51 Windows admission should key on **actual physical availability/page activity**, not naïvely sum Task Manager RAM + shared GPU + commit as independent resident bytes.
- **NEW vLLM Mooncake packed hybrid/MLA transfer work — `faacc135`:** transfer metadata now carries layer identity, KV-group/shared-group identity and row offsets for packed hybrid cache views; contiguous compatible slices are coalesced into fewer transfer regions, while heterogeneous-PP peers copy only their shared layer span. Mismatched same-PP layouts fail closed; hetero PP with no common layers is an empty success. P51 handoff rule strengthened: coalescing is an optimization **after** semantic region alignment — never infer transfer identity from physical contiguity alone.
- **Transfer-region contract refinement:** packed/hybrid state transfer keys should include component/layer/group/row-offset identity and block stride. Coalesce only adjacent regions that remain inside the same packed row/group semantics; a producer/consumer PP mismatch may legally omit non-shared layers but must never silently reinterpret row layout.
- **SAME-DAY CURRENT:** Strata has a new planned RTX 3090 / dual-3090 0.1.26 benchmark contribution, but no measurements yet; no target effect.
- **No new public exact-M1-Max ~27-TG fork/settings/context receipt** and no new official DASLab Flash IQ3_S source-paired long-context semantic-quality result in this pass.

**Target effect:** raise Strata cold-PP centers only. Proposed mature centers become IQ3_XXS **1,650 / 1,550 / 1,500 PP** at 32K / 64K / 128K, and IQ3_S **1,550 / 1,550 / 1,350 PP**. Keep every TG center, AA prior and dual-M1 headline unchanged. Add width-invariant native-expert arithmetic as a mandatory AA/speculation certification gate.

### 2026-09-29 19:09 UTC TensorFold-0.4 / Strata-0.1.25 / mixed-bit-state update

- **NEW TensorFold 0.4.0 makes the Apple7 mixed-bit premise concrete:** on **M1-M4**, Flash-Next now loads MLX affine **2/3/4/5/6/8-bit and per-module mixed checkpoints**, with 4-bit group-32 keeping its existing kernels and higher-width modules using row-exact kernels. TensorFold also moves pre-M5 5/6/8-bit linears onto matrix units. On M3 Ultra / dense Qwen3.8-27B, oQ4e 8-row verify falls **40.8 -> 31.9 ms**, lands within **1-5% of 4-bit** across widths, and sampled DFlash2 code is reported **14% faster** (chat +5-7%, greedy code level) while drafted replies remain equal to that runtime's serial reference. This is **cross-chip/runtime mechanism evidence**, not an M1 Flash TG receipt, but it removes a major implementation-risk objection to P51's protected high-precision islands inside a ~3.3-3.6-bpw mixed artifact.
- **TensorFold 0.4.0 Flash-specific pre-M5 work:** Flash-Next is reported **2-7% faster on M1-M4** on M3 Ultra from attention-gate merge fusion, fused PLE/router work and cheaper 4-bit multi-row dots, while preserving the runtime's serial equivalence. Do not transfer the M3 percentage numerically to M1; promote the kernels/format support as Apple7 mining evidence only.
- **TensorFold concurrency/admission evidence:** on a 64-GB Mac, dense 27B now serves **16 streams at 32K** where 0.3.x served 4-9, by charging stream memory as it grows and pricing shared-round workspace across the streams that use it. This supports P51's principle that concurrency capacity must be based on **incremental live-state + shared working-set accounting**, not reserving every stream's maximum reply up front.
- **NEW Strata 0.1.25 prompt fusion:** bit-identical hyper-connection changes remove an FP32 normalized-row copy and fuse a half's write with the next half's norm. The published F-1+F-2 A/B is **+4.0% @32K / +3.3% @128K** on the tested prompt path. This is useful common-path headroom but does not move the IQ3 PP centers without a new same-quant 0.1.25 matrix.
- **NEW Strata K8V4 KV mode becomes the preferred capacity experiment:** keys remain **INT8** so attention-score precision follows the INT8 path; values use Hadamard-rotated Q4_0. Footprint is **816 B/cell vs 1,056 B/cell for INT8 (~23% less)**. On RTX 3090 / Coder IQ1_M at ~198K, docs report **99 TG vs 85 TG INT8**, same needle result and **2-5% slower prefill**; the implementation commit reports 1.39 GB KV @131K vs 1.80 GB INT8 and 25/26 needles at ~198K. This is not enough to make K8V4 the quality default: no long-horizon/AA semantic qualification, no KV streaming support, and the decode uplift may come from freeing expert residency. P51 should test **INT8 K + Q4 V before full Q4 KV** whenever long-context capacity is the goal.
- **UPDATE exact 5070-Ti multilingual MTP fix:** a second Windows RTX 5070 Ti reproduction expands the shipped 40,525-id English-heavy draft subset to **106,285 ids** by adding Han/kana/Hangul/CJK punctuation. Head size rises **52.6 -> 137.9 MiB** but expert-cache slots remain **5,627**, unlike the full 322.1-MiB head which loses 76 slots. On an 8-request English->Chinese translation job, mean decode moves **68.1 -> 99.0 TG (+45.4%)**, acceptance **34-36% -> 70-77%**, and wall time **108.9 -> 78.5 s**; the expanded subset slightly beats the full head (96.4 TG). The correct production rule is therefore **domain-aware compact candidate expansion first, full-head fail-open second**.
- **Draft coverage is output-distribution dependent, not prompt-language dependent:** in that reproduction, English code is essentially unchanged while Chinese-heavy outputs gain the most; a Chinese-instruction coding task gains only in proportion to the Han share of emitted tokens. P51's candidate-space audit should be computed over **actual target-output token occurrences/kinds**, not merely prompt corpus language.
- **UPDATE Strata NVMe delta tier exposes two correctness/performance gaps before promotion:** the #52 branch now appends delta KV chunks rather than rewriting a ~2-GB file every turn, but still synchronously writes an approximately **113-MB mutable State record per turn** and stages the assembled image in RAM (~**2.3 GB at 142K**) on restore. More importantly, its new delta manifest is bound to a weight-set fingerprint + KV quant, while the older v3 fallback used for very long sessions remains **geometry-only / weight-blind**, which could silently restore same-geometry state into different weights. P51 persistent formats must **never permit a legacy/overflow fallback to weaken model/quant/schema identity**; unsupported old state should hard-miss rather than promote.
- **NEW MLX-Serve B2-B4 QSA mechanism:** one fused sparse-QSA split+merge launch now serves **2-4 quantized S=1 decode slots**, bit-identical to the previous per-slot launches. This is directly aligned with the P51 multi-agent aggregate lane, but no end-to-end B2/B4 throughput receipt accompanies the commit, so the aggregate confidence ladder does not move.
- **NEW MLX-Serve Flash prefill mining:** on M5 Ultra/mid48, the occupancy-tuned QSA tensor-unit path makes the QSA stage dramatically cheaper and the commit reports **+22.6% Flash-Next prefill**; the separately ported segmented sorted-MoE gather/row-map/fused-SwiGLU stack reports **+10.5% Flash-Next prefill**. Both use first-use parity/fallback gates. Cross-chip only; they strengthen the 400-PP Apple mining plan, not the M1 target directly.
- **Memory accounting rule reinforced — MLX-Serve `f5acdade`:** make-room eviction must clear the allocator cache before the next model's OS-level memory preflight; bookkeeping that says memory is free is insufficient if the allocator still parks the pages. P51 resident-agent admission should distinguish **logical free**, runtime allocator cache and OS-reclaimable/physical free memory.
- **SAME-DAY CURRENT dense27B warning:** a current Splash discussion reports very high Mac throughput but at least one user finds Splash-tuned 27B behavior behind base on debugging/code analysis. Treat as anecdotal but consistent with P51's rule that runtime/quant throughput claims need artifact-producing and source-paired quality gates.
- **No new public exact-M1-Max ~27-TG fork/settings/context receipt** and no new DASLab Flash IQ3_S source-paired 32K/64K/128K/262K semantic-quality result in this pass.

**Target effect:** no headline TG/PP or AA probability change. Durable planning changes are (1) mixed 2-8-bit row-exact execution on pre-M5 Macs is now a demonstrated runtime capability, (2) **K8V4 replaces full-Q4 KV as the preferred long-context capacity experiment** while INT8 remains the quality baseline, and (3) multilingual/speculative candidate vocabularies should be compactly expanded by output domain before falling back to the full head.

### 2026-09-29 15:03 UTC exact-5070Ti / MTP-vocab / agent-eval update

- **NEW exact-GPU-class Strata 0.1.24 IQ3_XXS receipt — RTX 5070 Ti 16 GB:** issue #137 reports a physical RTX 5070 Ti (PCIe 5 x16) + Ryzen 7 7700 + 96 GB DDR5-5200, engine 0.1.24, IQ3_XXS, INT8 KV, max context 131,072. Against the author's tuned llama.cpp fork on the same box/model class, Strata is reported at **79.7 TG @128K** versus **81.3 TG** for the fork. This directly closes much of the previous 128K extrapolation gap for the P51 5070-Ti lane. Keep the mature IQ3_XXS 128K center at **78 TG** but raise confidence; one domain-specific physical report is not enough to move the center or the 90-TG stretch.
- **NEW MTP draft-vocabulary failure mode — same receipt:** Strata's bundled `draft_vocab.bin` contains **40,525 token ids but only 27 tokens containing a CJK character**, while the full tokenizer vocabulary contains **55,328** CJK-bearing tokens. Chinese-output draft acceptance collapses because the MTP head cannot propose most valid target tokens. Removing the subset vocabulary and using the full native head changes three fixed Chinese/mixed prompts from **76.8 average TG -> 87.7 TG (+14%)**; draft counts rise sharply, with no reported VRAM penalty. P51 rule: **draft candidate-space coverage is part of speculative identity**. Qualification must include output-language/domain coverage and a full-head/fail-open fallback; low acceptance is not automatically a model or verifier-kernel problem.
- **Speculation width interaction from the same exact 5070-Ti box:** with the broken subset head, spec2 ~= spec4 (**76.2 vs 76.8 TG**); with the full head, spec4 is modestly better (**87.7 vs 85.8 TG**). This is a reminder that optimizing verifier width before fixing draft candidate coverage can produce false conclusions about S/acceptance efficiency.
- **Expert-path bottleneck negative result:** the same author locally tried top-8 routed experts instead of top-10 for decode and measured **76.7 vs 76.8 TG** in Strata, despite a +10-18% gain in their llama.cpp fork. P51 interpretation: routed-expert count is runtime-sensitive; do not assume expert-byte reduction maps to decode TG when CPU/GPU handoff, verification or sparse-attention work is dominant.
- **NEW real-agent cache failure evidence — Strata #143:** an OpenClaw + IQ3_S / 262K workload repeatedly re-prefills **150K-168K** prompts (~100+ s each) instead of hitting a long conversation checkpoint. The user suspects early serialization drift and asks for first-mismatch diagnostics. This does not refute #57's snapshot correctness; it proves that exact-prefix caches need observability. P51 cache/root telemetry should expose **candidate checkpoint id, matched token count, first mismatch position/reason, identity-field mismatch and reuse decision** so client rendering drift is distinguishable from state-cache failure.
- **NEW mlx-serve real coding-agent eval harness — `99cfc748`:** larger runtime/quant changes are now tested by having Pi build a real TypeScript/Vite artifact, compiling/rendering it, and grading checkable visual claims over multiple frames. The maintainers explicitly note that packs/samplers/speculation/templates can leave tok/s and MMLU flat while causing loops, early exits or worse artifacts. Minimum recommendation is **>=5 runs/arm**, with build success, turns/source-lines/end-state plus claim-level judge results. P51 AA certification should retain paired source-vs-quant micro/benchmark tests but add at least one **artifact-producing agent task with repeated runs** for changes to quant allocation, sampler, speculative acceptance, template or KV precision.
- **Agent-eval harness caught a methodology bug:** its first version hardcoded a 262K Pi context / 32K output cap, causing 32K/64K servers to return 400s that looked like agent early exits. It now derives context/reserve from the server launch config. P51 rule: agent evaluation must bind the client's compaction/output budget to the server's actual context contract; otherwise runtime-capacity errors contaminate quality labels.
- **RECOVERED CURRENT — M2 Max 96-GB Flash-Next REAP-288 Q4:** a same-day community report measures about **25 TG** for Flash-Next REAP-288 Q4 on M2 Max 96 GB and ~21 TG for dense 27B Q4. Useful Apple-family transfer evidence that Flash can outrun dense 27B under a suitably pruned/quantized artifact, but no filled-128K denominator or M1 result; do not move the dual-M1 target.
- **No strict-window M1-Max ~27-TG fork publication** and no new DASLab Flash IQ3_S source-paired 32K/64K/128K/262K quality result found.

**Target effect:** keep Strata IQ3_XXS **78 TG @128K** but raise its planning confidence from ~65% to **~85%** because the exact GPU class now physically measures 79.7 TG there. Add multilingual/domain draft-vocabulary coverage to the speculative-production gates. All other TG/PP centers and AA priors remain unchanged.

### 2026-09-29 12:57 UTC full Strata PP ladder / parked-state / verifier-semantics update

- **NEW full Strata 0.1.22 prompt matrix on the weaker RTX 5070 12 GB:** IQ3_XXS measures **1,555 / 1,449 / 1,386 PP** at 32K / 64K / 128K; IQ3_S measures **1,499 / 1,285 / 1,245 PP**. These are one-shot code-agent prompts on Windows 10 / Ryzen 5 7600 / 64 GB DDR5-5200, MTP spec4, INT8 KV above 4K and KV streaming from 64K. Every row clears the prior P51 5070-Ti cold-PP center, so the PP targets can be raised conservatively. Output TG is unchanged and remains text/acceptance dependent.
- **NEW Strata 0.1.24 long-prompt QSA selection:** on RTX 5070 / Q2_0, the selection path moves **32K 1,742 -> 1,797 PP** and **128K 1,608 -> 1,843 PP**, TTFT **82.7 -> 72.3 s** at 128K. Register top-k keeps selected ids exact; the block-score GEMM uses 3x-TF32 and is not bitwise. Needles remain 15/15, 16K continuation 32/32 identical, while 32K top-1 remains the same with **KL ~0.03**. P51 rule: exact selection ids do not imply exact model logits when the scoring arithmetic changes; treat this as an approximate prompt-only lane and certify trajectories separately.
- **NEW Strata multi-conversation shared-core physical proof:** the #57 shared-core branch now preserves complete used-page session state including QSA KV/stream maps, indexer state **including the per-sequence spare key `idx_dead`**, GDN/PLE, MTP, checkpoints and compatibility identity. A missing `idx_dead` field was found during audit because equal-opening-token fixtures had masked it; this independently validates P51's rule that every latent/indexer spare row must be fingerprinted and restored explicitly.
- **Tier-1 parked-agent soak now strong:** Linux / RTX 4090 / IQ3_S passed **30 A->B->A returns** across ~2,026 / 39,985 / **119,987 tokens**, including streamed KV, expected secret-word answers, exact baseline output/state parity and stable retained payload. At 51,133 cached tokens, return after B reuses the full prefix and processes 22 new tokens in **1.237 s**; checkpoint return processes seven new tokens in **0.566 s**. This is same-runtime RAM parking, not restart persistence and not Apple timing, but it is direct proof that a ~120K full hybrid conversation can be parked/restored repeatedly without re-prefill.
- **Shared-core admission/failure semantics matured:** Linux and Windows physical-memory admission are now explicit; unknown telemetry declines admission; invalid images are prevalidated before writes; transfer failure is treated as fatal/fail-closed rather than pretending rollback; component fixtures cover zero-QSA, 256/512-expert geometries, FP16/INT8/Q4 and distinct spare keys. Windows admission helper has separate MSVC coverage. P51 root/state import should mirror this distinction between **invalid-before-write** and **failure-during-transfer**.
- **NVMe tier convergence:** Strata #52's whole-session NVMe cache already demonstrated restart promotion (13 fresh tokens after restore in ~350 ms in its earlier simple design) and round-robin ~110K sessions. The author now has the simple NVMe cache working against the #57 shared snapshot API and is replacing full-snapshot-per-turn writes with a **delta-based cache** to reduce NVMe traffic and fork duplication. Treat delta persistence as work-in-progress until its bounded staging / atomic identity / durability tests land.
- **NEW oMLX greedy verifier semantic bug — `26375259`:** serial MLX greedy sampling takes argmax **after** bf16 `logits - logsumexp(logits)`; row-exact Lightning verify had taken argmax of raw logits. Adjacent bf16 logits can collapse to one rounded log-probability, changing the tie winner even with otherwise exact row kernels. Both verify paths now choose from the same log-probabilities as serial decode. P51 exact-verifier rule: **acceptance/token equality must reproduce the serial sampler's numerical pipeline, not merely raw-logit argmax**.
- **oMLX row-exact format rule corrected:** MLX 0.32.2 uses qmv_fast K alignment **512 for 4/5-bit but 256 for 6/8-bit**. A verifier that keyed all widths to K%512 could execute different arithmetic from serial one-row decode. This is latent for current Flash-Next served shapes but directly relevant to heterogeneous P51 mixed-bit verification. Kernel-choice identity is part of exactness.
- **NEW oMLX late-join handoff — `65515c3c`:** a filtered shared-MTP batch could leave a singleton then replay its entire history when a pending request joined. A production ~111K row re-prefilled for ~2 minutes, held both responses to **122 s TTFT**, and raised process memory 88 -> 116 GB. Because the survivor is already at a drained verify frontier, oMLX now hands it off with at most one forward instead of replay. P51 rule strengthened: when a state machine is at a materialized/drained committed frontier, **handoff the live state; do not reconstruct it by history replay**.
- **NEW SGLang peer-snapshot bootstrap series:** a booting router rank subscribes before fetching a peer snapshot, holds incoming delta batches, vets the snapshot before tree mutation, applies it on the single writer, proves watermark continuity, then releases held events. This is strong cross-runtime corroboration for the P51 CUDA->Apple/persistent-state transaction model: subscribe/capture deltas before snapshot, validate whole image, apply atomically on one state owner, prove splice continuity, then expose it.
- **SAME-DAY CURRENT stronger-Apple evidence:** a self-reported M3 Ultra 96-GB Q4 Flash-Next full-262K run reports **55-60 TG decode, ~667 cold PP and ~0.3-0.8 s cached-turn prefill**, with ~90% GPU memory allocation and little desktop headroom. Useful as long-context Apple transfer evidence only; it is M3 Ultra, not exact M1/TB4.
- **RECOVERED CURRENT — TensorFold 0.3.6.3 exact NVFP4 Flash CUDA:** published Flash-Next NVFP4 checkpoints now run on one CUDA GPU with drafted replies equal to serial, resumed prompts equal fresh, and **84/84 concurrent streams equal their solo runs**. On one DGX Spark the NVFP4 path decodes **1.13-1.52x vLLM** on the same checkpoint. Two-rank NVFP4, PLE-on-SSD and images are still refused pending qualification. P51 consequence: useful exact-concurrency and Blackwell-format evidence, but not an exact 5070-Ti ladder.
- **RECOVERED CURRENT — TensorFold decode-share scheduling:** on M3 Ultra, long prompt prefill is chunked so already-running replies receive rounds between chunks. With three incoming ~17K prompts, the running reply's longest pause falls **164 s -> 7 s** while the request-alone time is unchanged. This strongly supports phase-interleaving/fairness as a production-agent target separate from aggregate PP.
- **RECOVERED CURRENT — TensorFold warm long conversations:** under an emulated 64-GB budget on M3 Ultra, one Qwen3.8-27B conversation grows to **143K tokens** and resumed turns remain **38-46 s**, where 0.3.6.2 had fallen back to full re-prefill beyond ~100K. The fix avoids evicting good checkpoints before confirming the new one fits and shrinks DFlash2 prompt-tap state from 114 KB/token to 64 KB/token. Cross-hardware evidence, but it reinforces P51's resident/resumable-capacity distinction.
- **RECOVERED CURRENT — TensorFold M1-M4 prompt-kernel work:** Flash-Next MoE prompt tiles are scheduled per expert and QSA block-score/top-k prompt kernels are specialized for M1-M4, preserving bits; M3 Ultra Flash prompt speed improves only a few percent. This is useful implementation corroboration, not a new M1 Max end-to-end receipt.
- **No new reproducible exact-M1-Max Flash receipt** in this window. The ~27-TG M1-Max comment remains unpublished and does not move the dual-M1 probability ladder.

**Target effect:** raise Strata cold-PP centers based on the full physical 12-GB RTX 5070 matrix; do not move Strata TG, AA priors, or dual-M1 Flash TG/PP. Persistent RAM parked-state confidence is materially stronger, but same-runtime RTX timing is not credited as Apple restore latency.

### 2026-09-29 10:01 UTC Strata-0.1.22 / Swift-Flash / checkpoint update

- **NEW Strata 0.1.22 prompt path (strict window):** the 12-GB RTX 5070 path now has several measured prompt-side gains. Exact intermediate receipts include IQ3_S 32K **1143 -> 1213 PP** from the asynchronous expert issuer, Q2_0 32K **1386 -> 1646 PP** from tensor-core QSA attention, and a Q2_0 128K prompt **1144 -> 1596 PP (+39.5%)** on the combined branch. The 128K run's KV staging was only **1.331 s of 81.3 s (~1.6%)**, so further gains there are not primarily a KV-copy problem. This physically clears the current P51 **IQ3_S 32K >=1200 PP** target on a weaker 12-GB 5070, raising confidence in that target; it does **not** yet justify raising the 64K/128K IQ3_S or IQ3_XXS PP centers without a final same-quant matrix.
- **Prompt attention precision tradeoff is explicit:** Strata's new QSA prompt-attention kernel uses FP16 tensor-core MMA with FP32 accumulation and measures **3.2e-6 relative error vs FP64** (old FP32 kernel 2.5e-6). On Q2_0 32K it reduces attention 5216 -> 1318 ms and prompt 1386 -> 1646 PP. It is intentionally not bitwise; the model amplifies summation-order differences even when kernel error remains tiny. P51 rule: prompt-only approximate/fp32-level paths require full-state/logit/trajectory gates and must stay separate from exact verifier certification.
- **Strata decode regression scare resolved:** a same-box release A/B on RTX 5070 Q2_0 measured 0.1.13 at 73.1/76.2 TG and 0.1.21 at 73.8/74.3 TG. The reported ~50% user regression was not reproduced. This supports treating 0.1.22 as prompt-side progress rather than a decode-target reset.
- **RECOVERED CURRENT — Swift 1.5 Flash-Next becomes a first-class alternate Flash checkpoint:** UkisAI's BF16 xhigh comparison at 262K shows GPQA-D **89.80 -> 89.60** while mean thinking tokens fall **17,683 -> 7,823 (-55.8%)**; LiveCodeBench v6 **88.40 -> 90.39** with **-44.8%** mean thinking tokens; AIME mean tokens **-31.3%**, HMMT **-35.1%**, MMLU-Pro **-57.0%**. Terminal-Bench 2.1 improves **67.64 -> 69.66** but mean total output tokens rise **11.9%**, so the efficiency gain is workload-dependent and not universal.
- **Independent agentic corroboration — Swift Flash Aider:** one paired community run at xhigh reports base Flash **90.7% retry pass, 17,646 tokens/case, 1542 s/case** versus Swift Flash **86.9%, 6,991 tokens/case, 608 s/case**; paired n=107 gives 99 agreements, 2 Swift gains, 6 losses, McNemar p~0.29. Treat this as strong task-seconds evidence, not proof of exact equivalence. It supports an alternate production lane where solved-task wall time and tokens/solve are primary metrics.
- **Swift Flash physical speed per token appears unchanged in Strata:** on the same engine/quant family, Strata documents 4K IQ2_XS at **465 PP / 78.7 TG** for Swift versus **467 / 78.3** for base. This makes Swift's task-time advantage mostly a token-demand effect rather than a faster architecture.
- **Swift Flash compact quant caveat:** current Swift-specific GSQ-RCO releases are IQ3_XXS **75.97 GB**, IQ2_XS **68.15 GB**, Q2_0 **66.55 GB**. Their published refinement/KLD work is mostly 512-token; it explicitly does **not** establish long-context capability parity. Standard GGUFs do publish 32K KLD, but that does not certify the compact GSQ-RCO long-context lane. P51 must separately certify the chosen Swift compact quant at xhigh, 128K+, tools, MTP acceptance and repeated-agent trajectories.
- **NEW vLLM recurrent prefill-checkpoint corroboration — `3e2a7e74`:** GLM-5.3 FlashKDA now exports both convolution and recurrent checkpoint state at aligned prefill offsets, and tests resumed suffixes against uninterrupted prefill with and without speculative rows. This independently reinforces the P51 full-state root rule: recurrent checkpoint state must be materialized at a valid prefix boundary, not reconstructed from KV alone.
- **NEW llama.cpp Metal FWHT optimization — `18bbc46b`:** 512-wide FWHT moved from the one-simdgroup path to the 256-thread threadgroup kernel. No end-to-end Qwen receipt is published, so this is only implementation support for the rotated/Hadamard low-bit search lane, not a target-moving result.
- **RECOVERED newer-Apple Flash fork, not M1 evidence:** a public M5 Pro 64-GB llama.cpp fork reports ~367 PP @4K, **27.6 TG** with depth-3 MTP, **18-18.6 TG** target-only, and **20.6 TG at ~29K real-chat context**. Gathered sparse attention is reported +19% at 62K and +50% at 130K, Metal MoE fusion +5-9%. Useful mechanism evidence, but it is **M5 Pro**, not the previously discussed M1-Max anecdote, so it does not move Apple7 calibration.
- **No reproducible M1-Max 27-TG fork landed in-window.** The prior exact-chip report remains a lead only.

**Target effect:** add a **Swift-Flash effective-task-throughput lane** parallel to base Flash; physical 40-TG/400-PP dual-M1 targets remain unchanged. Raise only the **Strata IQ3_S ~32K PP >=1200 planning confidence** based on the direct weaker-card receipt; long-context Strata PP centers and all TG centers stay unchanged.

### 2026-09-29 06:21 UTC protected-islands / heterogeneous-PP / task-throughput update

- **NEW direct Flash mixed-precision allocation evidence — mlx-serve `65b9c2e0` (M5 Ultra):** a `mid48` repack moves 2.88 GB of non-expert projections from 8-bit to 4-bit while keeping **lm_head, embeddings, hyper-connections, router gate, GDN in_proj_a/b, attention k/v, indexer, PLE and the MTP head at 8-bit**. The pack shrinks 75.30 -> **73.86 GB** and S=1/S=4 forward time improves **11.2% / 4.9%**, while MMLU-Pro-400 is 346 versus 340/338 controls. An all-4-bit non-expert control is faster still at S=1 (-14.7%) but emits **12.8% more tokens** and hits the 8,192-token cap on 7 questions. **P51 quant rule strengthened:** protect hyperconnection/router/recurrent-control/indexer/PLE/MTP islands; compress bulk q/o/GDN-body/shared-expert paths more aggressively only after xhigh agent certification.
- **Verifier-format coupling is now explicit:** mid48's faster target forward produces **no 4-stream decode gain (39.0 vs 38.9-39.1 TG/request)** because the joined verifier supports only 8-bit weights, forcing the new 4-bit projections onto a slower per-request verify path. A 4-bit verifyQMM probe gained ~4.8% at four streams but was not bit-exact and was rejected. P51 must optimize **quant allocation x verifier-kernel support jointly**; a smaller/faster target quant does not count if it de-optimizes or numerically changes verification.
- **NEW heterogeneous layer-PP receipt — Strata 0.1.21 / `f1b1d961`:** on Windows with RTX 5080 x16 + RTX 3090 x4 Gen4, Coder IQ1_M at 32K/int8-KV/spec4 is split by contiguous layers, with each stage owning its session state, verify window and expert cache and only one residual hand-off per verify window. Best K=26 measures **2,039 PP @16K / 2,357 PP @28K** versus 2,045/2,005 on the 0.1.20 5080 control, and **83.8 story / 109.7 code TG** versus 83.2/88.2. Same-GPU split is 10/10 byte-identical; cross-GPU expert execution changes rounding. A slower third 2080 Ti hurts decode. **P51 topology rule:** stage-local residency plus infrequent hand-off can make weak interconnect useful, but stage compute balance dominates once expert residency saturates; never add a slow stage merely for capacity if faster stages already hold the hot set.
- **NEW exact-chip Apple7 lead, not yet a receipt:** a MoEspresso user reports an unpublished fork reaching **~27 TG on an M1 Max 32-core** after a kernel rewrite, up from their earlier ~14 TG tuning. No fork, context depth, MTP/acceptance settings or reproducible command is public yet. Track as a high-priority Apple7 upside lead; **do not move the single-M1 Flash calibration or dual-M1 40-TG confidence until the fork/settings land**. Source: https://www.reddit.com/r/LocalLLaMA/comments/1wrqql8/qwen38flashnext_125b_at_1215_toks_on_a_2021_32gb/
- **NEW high-end Flash concurrency receipt — 4x R9700:** a current TP4 deployment of tcclaviger's MXFP4/FP8 Flash-Next reports **150+ TG single stream, ~100 TG each at 3-5 concurrent streams, and 10K+ PP**, with ~7.8 GB total KV allocation said to support roughly four 262,144-token sessions while each 32-GB card sits near 31.5 GB used. This is valuable evidence that Flash-Next's sparse state can support high aggregate agent throughput; it is **not numerically transferable** to M1/TB4 or a single 5070 Ti. Source: https://www.reddit.com/r/LocalLLaMA/comments/1wsxgbo/first_few_days_of_qwen38flashnext_on_4x_r9700_its/
- **RECOVERED CURRENT Swift task-throughput anchor:** a ~630-task RTX 3090 HyperQwen comparison measures base Qwen at **108.1 s/task, 8,985 output tokens/task, 112.1 TG** versus Swift 1.5 at roughly **68-72 s/task, 5.67-5.75K tokens/task, ~104 TG** depending head quant. Swift is physically slower per token yet finishes the workload roughly one-third sooner because it emits far fewer tokens. This materially strengthens the already-promoted **effective solved-task throughput** lane; physical TG remains separate and base Qwen remains the quality control. Source: https://www.reddit.com/r/LocalLLaMA/comments/1wsqjku/swift_15_hyperqwen_37_less_task_completion_time/
- **NEW phase-specific collective rule — SGLang `c7be3e93`:** on an 8x sm120 switch-free PCIe host, FlashInfer PCIe-IPC all-reduce is dramatically faster than NCCL for decode-size reductions. But sizing the workspace for prefill hurts TTFT **1910 -> 3176 ms** and at 128K/C4 regresses TPOT ~45%; a decode-sized workspace yields **1849-ms TTFT / 13.62-ms TPOT / 48.05 output TG** versus NCCL's 1910/21.14/35.02. P51 rule: communication kernels/workspaces must be selected and budgeted by **phase and verify/decode row shape**, not one maximum prefill geometry.
- **NEW long-context attention corroboration — oMLX `07d88dbd` (MiMo/M5 Ultra, cross-model):** a split-key matrix attention path changes end-to-end decode **108.6 -> 111.7 TG @8K, 73.9 -> 88.4 @64K, 40.2 -> 69.0 @256K** while prefill is unchanged. This reinforces the existing P51 rule that long-context decode/verify attention needs its own execution plan; do not transfer MiMo/M5 percentages to Qwen/Apple7.
- **NEW speculative metadata reuse — vLLM `35d6fb31`:** fused multi-step draft decode can reuse one decode-metadata build while sequence lengths advance in place and block tables remain fixed. Treat speculative metadata as persistent per verify cycle where its invariants permit; do not rebuild it mechanically each draft step.

**Target effect:** none. The new evidence strengthens protected-island quantization, stage-local heterogeneous PP, Swift task-efficiency and long-context/concurrency mechanism confidence, but there is still no reproducible new exact 2x-M1/TB4 Flash receipt or exact-user-5070Ti Strata ladder that warrants moving canonical TG/PP probabilities.

### 2026-09-29 02:19 UTC persistent-root / Swift / exact-state update

- **PERSISTENT CANONICAL AGENT-ROOT IMAGE PROMOTED:** stable system/tool/extension prefixes should be materialized once as complete hybrid state, persisted across process restarts, and restored/cloned for new agent sessions instead of paying cold prefill repeatedly. Treat three mechanisms separately: (1) logical prefix reuse, (2) persistent forkable root images that save compute/TTFT but normally materialize a private copy per agent, and (3) the final physical shared-root/COW design that stores one immutable root while independent private suffixes branch from it. Only (3) earns shared-memory capacity credit.
- **Direct restart-safe evidence is now multi-runtime:** patched llama.cpp Qwen3.8-Flash-Next restored a 5,892-token hybrid checkpoint in ~153 ms and then processed only 4 tokens / ~508 ms versus ~19.1 s cold; stock slot restore silently re-prefilled because recurrent context checkpoints were not persisted. TensorFold independently spills a 35,583-token Qwen3.8-27B conversation (2.2-2.4 GiB) to NVMe in ~0.18-0.19 s, reloads it in ~0.24 s and answers in ~2.3 s versus 26.2 s cold, byte-identical. NInfer independently persists paged target+MTP KV, GDN state, MTP tail hidden, checkpoint ring and prefix identity; a 6.9K session is ~416 MiB, saves in ~0.24 s and restores in ~0.12 s. These are same-runtime checkpoints, not CUDA->MLX portability proof.
- **Pi root-cache pattern is operationally useful:** a user-supplied Pi extension uses llama.cpp slot persistence plus 32 context checkpoints / 4,096-token minimum checkpoint spacing to reuse an invariant Qwen3.8-27B system+tools root across different Pi sessions and restarts. Its fragility to prompt-rendering changes (for example cwd/template changes) confirms that the root identity must hash exact model/quant/tokenizer/template/system/tools/extensions/reasoning/runtime-state schema. Any mismatch is a hard miss.
- **FULL-STATE CONTRACT REAFFIRMED:** target KV alone is insufficient. llama.cpp still has a separate open gap where a slot save/restore can omit live draft-model `ctx_dft` state; P51 persistent roots and CUDA->Apple imports must include target attention KV, recurrent/GDN state, QSA/indexer state where applicable, checkpoint metadata, MTP/draft state, positions/RoPE lineage, sampling/behavioral identity and the materialized committed frontier. Incomplete state must fail closed to replay/re-prefill.
- **SGLang Rust TreeCore corroboration (strict-window NEW, 02:18:57 UTC):** SGLang made its Rust radix-tree core the default and now explicitly pauses internal Mamba/SWA eviction for host backup before tombstoning device state, including SWA relocation/rotation-base handling. P51 rule: eviction/demotion of a shared or persistent root cannot free hybrid internal state until the backup transaction is complete; metadata for physical location may need refresh after allocator compaction.
- **Swift 1.5 becomes a first-class alternate 27B checkpoint lane, not a TG claim:** UkisAI's Qwen3.8-27B derivative keeps the base architecture/MTP lineage while materially reducing reasoning-token demand on xhigh BF16 evaluation; published mean-token reductions vary by workload (~16-54%) rather than being one universal 58.5%. LiveCodeBench improves while using ~24.5% fewer mean tokens, and Terminal-Bench improves with ~16% fewer. P51 should therefore measure solved-task wall time, reasoning tokens and tool trajectory length beside physical TG/PP. Base Qwen3.8-27B remains the control; Swift cannot replace it until the xhigh AA/tool/long-context suite passes.
- **Swift quant lane:** Swift-specific GSQ-RCO IQ3_S+MTP is ~12.12 GB and is an attractive Apple capacity artifact, but its published low-bit distribution tests are short-context. Use the allocation as a prior for a P51 mixed-bit Swift artifact; require the same xhigh, long-context, tool, MTP-acceptance and repeated-agent certification as base.
- **SSD expert streaming is mechanism evidence, not a new long-context speed anchor:** InferredThoughts runs full 176.9B Flash-Next on a 16-GB RTX 5060 Ti by keeping only ~20 GiB model data resident and streaming experts/ngram rows from NVMe. Its own depth table falls from 10.40 TG near 0.2K to 8.35 at ~6K and 6.88 at ~29K; cold PP is ~49.2. Promote GCLOCK-like dynamic expert residency, layer-ahead prefetch and explicit SSD-bytes/token accounting as research seams, but do not transfer the 9-10 TG headline to 128K or to Apple.
- **STRICT-WINDOW DFlash2 quant guard — mlx-serve `cb24806f` (02:07:33 UTC):** DFlash2 selector predecessor/successor codebooks are consumed by dense gather and a generically quantized packed codebook can make every draft invalid. The loader now refuses the shape at startup. P51 allocator rule: keep tiny selector/codebook/control tables in dense BF16/F16 unless the runtime has an explicitly qualified quantized-gather path; fail at load rather than interpreting zero acceptance as model quality.
- **STRICT-WINDOW exact-fusion evidence — oMLX `4626613b` (02:12:26 UTC):** the GLM-5.3 stack demonstrates that exact decode/verify fusion can remove thousands of host/GPU dispatches while retaining bitwise reference arithmetic; on M5 Ultra an earlier fused stage in this stack moved greedy decode from 38.9/38.7/32.7 to 51.7/51.2/49.0 TG at pp200/1024/4096. The combined work also found several attractive fused paths slower in-model despite microbench appeal and leaves them default-off, and uses first-use exactness checks/fallbacks. Cross-model lesson only: fuse the actual dependent chain, certify real-model parity, and keep a per-family fallback; do not transfer M5/GLM percentages to M1/Qwen.
- **RECOVERED 3-bit quant warning/opportunity:** a separate R9700 W3A4 rotated-INT3 Qwen3.8-27B release (~3.1 bpw) keeps 61,440-token needle retrieval at 100% and GSM8K/HumanEval within paired uncertainty versus its MXFP4 control, but loses a statistically significant ~2.9 points on the reported MMLU-Pro subset. This supports continued protected-island / rotation experiments below 4 bits while reinforcing that retrieval parity is not source-like intelligence certification.

**Target effect:** physical TG/PP centers remain unchanged. Durable planning changes are the new persistent-root-image objective and the Swift effective-task-throughput lane. Persistent-root restore latency is a separate metric from honest cold PP; Swift token-efficiency is a separate metric from physical TG.

### 2026-09-22 15:59 UTC warm-prefix / hybrid-draft-state / Apple7 DFlash2 update

- **NEW exact-window merged warm-tail reuse — oMLX #3835 / commit `8288884d9b4f`:** paged prefix caching now preserves a short terminal tail snapshot immediately before the chat template's generation prompt instead of re-prefilling everything after the last full 2K/4K block. On Qwen3.6-35B-A3B at a 13.4K prompt, next-turn re-prefill falls **1,174 -> 37 tokens** and TTFT **0.83 -> 0.42 s**. Ten-turn 100K-164K conversations with Lightning MTP across Qwen3.8-27B, Flash-Next and DeepSeek-V4.1 reused the previous prompt minus the generation marker and recovered correctly after forced partial misses. **P51 rule:** cache identity/publication must include a verified terminal-tail lineage, and generation-prompt boundaries deserve explicit snapshots rather than rounding every reusable prefix down to the full-block grid.
- **NEW exact-window hybrid draft-prefix repair — oMLX #3840/#3842:** SpecPrefill's Qwen3.8 hybrid draft path had two independent defects: it inferred logical position from `cache[0]` even when layer 0 is recurrent and has no offset, and draft stores published no recurrent boundary snapshot. The combination made restored draft-cache state either silently treated as empty or rejected as placeholder state. #3840 derives position from actual attention layers and fails closed on indeterminate state; #3842 captures reusable recurrent state at a reachable boundary. In one 27B-target/0.8B-draft run, draft-cache hits change **0 -> 23 of 27 scorings**, with representative warm scoring reductions from multi-second full-prefill costs to **~0.3-0.8 s** and 38.7 s actual versus 140.4 s baseline-equivalent across that treatment trajectory. **P51 rule:** target prefix reuse and draft/speculative prefix reuse are separate state machines; hybrid draft caches require their own recurrent checkpoint at an actually reachable token boundary.
- **RECOVERED exact M1 DFlash2 precision trap / opportunity — incoai Qwen3.8-27B-DFlash2 discussion #3:** on an M1 Max 32 GB, an older oMLX DFlash2 path automatically cast a quantized draft to **FP16** because BF16 is emulated on M1/M2; the fused DFlash2 forward produced NaNs, acceptance collapsed to **0%**, and speculation became far slower than plain decode. BF16 stayed finite, while forcing quantized weights with **FP32 activations (`w4a32`)** reproduced BF16-like acceptance and the reporter measured roughly **25 TG**, slightly above the plain ~19.6-TG arm in that debugging session. **P51 Apple7 DFlash2 rule:** activation precision is part of drafter identity. Before any throughput result, assert finite hidden/logit tensors and nonzero acceptance; benchmark FP32-activation and BF16-reference drafts before considering FP16. Do not diagnose a zero-acceptance Apple7 run as 'DFlash2 does not work on M1' until this gate passes.
- **DFlash2 + low-bit target remains a legitimate 27B branch:** llama.cpp's merged DFlash2 implementation already verifies blocks against the target and accepts independently quantized draft weights; the official Q4 target study reports **1.77-1.85x AR** on M5 Pro. Public IQ3_S target packages are explicitly paired with external DFlash2 drafts, so DASLab/GSQ-RCO does not need an embedded MTP head to test this topology. There is still **no clean DASLab+DFlash2 M1 Max receipt**, so P51 must measure it rather than transfer CUDA/M5 multipliers.
- **UPDATED PLE-metadata lesson — vLLM #58114:** the Qwen3.8 PLE builder optimization now has end-to-end GB200 data. The microbuilder is ~32-48% faster, but serving is **-1.52% output TG at C1** and **+4.96% at C8** in the reported ABBA. This is a strong warning against converting metadata microbench wins directly into B1 forecasts; PLE/runtime metadata work must be certified at the actual concurrency/verify-width shape.

**Target effect:** none. These results materially improve warm-agent TTFT/speculative-state reuse and make the Apple7 DFlash2 experiment more concrete, but they do not replace the current cold-PP/B1 target receipts. Single-M1 27B remains 25 TG (~65% >=25 planning confidence), and dual-M1 Flash remains 40 TG @ ~128K / 400 cold PP / ~70% >=40 planning confidence.
### 2026-09-22 10:43 UTC hardware-policy / Blackwell-IQ correctness guard update

- **NEW exact-window 5070-Ti-relevant toolchain guard — llama.cpp #28581 / #28784:** consumer Blackwell `sm_120` can silently produce garbage for `IQ1_S` / `IQ2_S` / `IQ3_S` tensors when llama.cpp is compiled with **nvcc 13.2.51 or 13.2.78 (CUDA 13.2.0/13.2.1)**. Independent reproductions on RTX 5060 Ti and RTX 5080 show both `MUL_MAT` and `MUL_MAT_ID` failing with large numerical error, while sibling `IQ3_XXS`, `IQ4_XS`, XS-family and K-quants remain correct. The same source tree built with **CUDA 13.2.2 (nvcc 13.2.86) or newer 13.3/13.4** passes and restores coherent Qwen3.8-27B generation. PR #28784 implements a `__byte_perm` workaround but was closed unmerged after the compiler fix was established. **P51 5070-Ti rule:** the DASLab/GSQ-RCO `IQ3_S` lane must record CUDA/nvcc identity and run the IQ `MUL_MAT` + `MUL_MAT_ID` correctness gate before any benchmark. Do not interpret garbage/low quality from the broken toolchain as quant degradation.
- **NEW exact-window Apple kernel-policy identity rule — Splash #96:** on an M3 Ultra Apple9 **60-core** GPU, Splash 1.0.2's newer matrix-decode policy gives silent garbage at B1 with **0 draft acceptance** and kills the engine at B>=2, while 1.0/1.0.1 on the same machine/model are correct. The reporter points to a policy validated on smaller Apple9 configurations; this mirrors #95's Apple7 real-model failure despite passing unit kernels. P51 must key kernel-policy certification by at least **Apple GPU family + GPU core count + batch/verify width + model/quant identity**, and preserve an escape/fallback policy. 'Apple9 validated' or 'Apple7 validated' is not sufficient by itself.
- **NEW exact-window Splash scheduler work #97/#98/#99:** current changes only pre-reserve small scheduler/admission containers and propose removing temporary prefill-admission `Request` copies. Focused tests pass, but **no end-to-end speed result exists yet**; the authors explicitly removed a cache-probe optimization that risked turning one deep-state lookup into per-page lookups on long prompts. Track as a CPU-overhead candidate for Apple7, not performance evidence.

**Target effect:** none. No new dual-M1/TB4 Flash receipt, no new exact M1 27B speed receipt beyond #95, and no 5070-Ti throughput result displaced the current frontier.
### 2026-09-22 09:29 UTC Apple7 Splash / dynamic-expert-residency update

- **NEW exact M1 Max 64 GB / Qwen3.8-27B evidence — Splash #95:** on an M1 Max 32-core GPU / 64 GB, the existing Splash Q4 engine runs correctly after lowering the Apple-family gate and selecting an Apple7-specific kernel policy; the report says **no kernel implementation changes were required**, only policy choices. Full Metal engine tests pass. Tuned end-to-end decode across three short prompts improves from **23.2 / 14.0 / 23.7 TG** to **25.7 / 15.4 / 25.8 TG**; the tuned three-prompt mean is ~22.3 TG. A 7,244-token cold prompt improves from **~34 PP (211.6 s TTFT)** to **~49 PP (146.6 s)**. The tuned policy is byte-identical to the untuned Apple7 build on the reporter's greedy single-request and 3-concurrent-request A/B.
- **Apple7 numerical warning — real-model parity outranks kernel unit tests:** enabling the newer `LinearTile::Simdgroup` decode policy on Apple7 passes its 672-case kernel test yet produces obviously wrong real-model greedy text, multi-lane divergence, and only **8.6-9.8 TG**. `tune-kernels` also flags the affected M24 candidates. P51 must therefore require real-model greedy/logit/trajectory parity before promoting any Apple7 tile/fusion even when isolated kernel tests pass.
- **P70 sequencing change:** first reproduce/port the measured Apple7 policy from `paperniuk/splash` commit `8b76480b0e9a` — N128x8 prefill where supported and Split64x8 one-lane decode for eligible projections — before writing a new persistent Q8 verifier kernel. This materially lowers the engineering-risk estimate for bringing Splash-style mechanisms to M1, but does **not** prove full Flash-Next or PP2/TB4 throughput.
- **Single-M1 27B planning update:** exact-hardware evidence now reaches ~25.8 TG on two of three prompts, while one prompt remains acceptance-limited at 15.4 TG. Raise mature **>=22 TG confidence ~80% -> ~90%** and **>=25 TG confidence ~55-60% -> ~65%**. Keep the 25-TG working target, >=28/30 stretch cells, and 110-PP target unchanged.
- **RECOVERED direct Flash expert-residency evidence — llama.cpp #27861:** Qwen3.8-Flash-Next routing over a 54K-record mixed workload shows weak transferable **static** expert skew (top-32 learned on half covers only ~10% of the other half) but strong **temporal locality** (simulated per-layer LRU-64 ~67% hit, LRU-128 ~81%). A GPU-resident cache for host-offloaded experts raises one 2x3090 Flash setup **18.4 -> 24.2 TG (+31%)** with 48 slots/layer (~4.1 GiB VRAM). Community follow-ups show that admission/churn policy, staging/fences, speculative small-batch correctness and physical residency thresholds can dominate the benefit. This is not M1 evidence, but it makes **dynamic expert residency** a legitimate P51 research branch: keep all 512 experts, tier hot experts rather than pruning them permanently, and measure hit rate, bytes promoted, upload/eviction churn, speculative compatibility and agent-quality parity.

**Dual-M1 Flash target effect:** none. The Apple7 result removes a major 'newer-Metal-only' mechanism concern, but the decisive full-model PP2/TB4 measurement remains absent.
### 2026-09-22 06:05 UTC primary-lane Q8-upstream / single-M1-Flash / 5070-Ti update

- **NEW exact-window upstream Q8-27B path — Splash #94:** the previously external `npanj` Q8 work is now proposed directly against `incoai/splash` as PR #94 (created 2026-09-22 02:53 UTC). It adds schema-5 Q8 packages, Q8 decode/prefill/vocabulary/embedding kernels, and importantly `pack_mixed_q8.py` for **chosen-layer Q8 / mixed-precision packages**. On M5 Pro the PR reports ~37 TG average versus ~61 TG Q4 across the author's broader comparison and fresh E2E probes of **58 TG arithmetic / 46 TG code**. This does **not** solve M1: only Apple10/M5 was tested, Apple9 is explicitly untested, and Splash still has no Apple7/M1 backend. P51 consequence: P70 should track the upstreamable #94 kernel/package design rather than the old fork, especially the mixed-Q8 packaging path, but an Apple7 verifier/kernel port is still required.
- **NEW exact-window KV-format evidence — Splash #91:** Splash now has an optional BF16 target-KV path beside default INT8. Across M3 Max and M5 Pro, INT8 default outputs remain bit-identical to main and measured long-attention / short real-model decode deltas stay roughly within ±1%; BF16 doubles target-KV memory and may be slower deep in context. 128K/256K attention coverage passed, although the full 27B native-256K matrix is incomplete. This supports keeping Q8/INT8-class target KV as the P51 default unless our own long-context quality/acceptance A/B shows a reason to spend BF16 memory; KV format remains part of cache/runtime identity.
- **RECOVERED single-M1 Flash experimental control — Litwein REAP320 FP16/MTPLX:** an M1/M2-native FP16 sibling of a REAP-320 Flash-Next build keeps **320/512 routed experts**, uses 3-bit routed experts plus 5/6/8-bit sensitive tensors, streams the 4-bit PLE table, and reports **3.84 bpw / ~37 GiB resident weights** with a measured **39.7 GiB resident floor**. Its MTPLX contract pins depth-2 MTP and a self-distilled 8-bit drafter trained on long-context agent/reasoning traces. The identical BF16 weights on M4 Pro 48 GB report **~31-35 TG**, **33.8 TG at ~85K**, and ~180-196 PP at 46K; the FP16 pack itself has **no M1/M2 timing**. This is a useful single-M1 Flash runtime/acceptance sandbox, not a production candidate: pruning 192 experts plus 3-bit routed experts is explicitly lossy and no task/AA certification is published.
- **RECOVERED date-only same-card 5070-Ti baseline:** a Sep-22 hands-on using PrismML llama.cpp on an RTX 5070 Ti 16 GB runs stock-family `Qwen3.8-27B UD-IQ3_S` fully on GPU at **65,536 context**, Q4_0 KV, one slot, no vision, using **14,388 MiB during generation** and sustaining **45.29 TG over a 26,620-token generation**. The page exposes the date but not a trustworthy publication time, so this is not treated as exact-window freshness evidence. It does not beat the existing P51 same-card ~51.3 TG @128K custom-MTP receipt; it strengthens IQ3_S as a robust baseline arm.
- **NEW exact-window target/draft identity rule — vLLM #58080:** on Qwen3.8-27B with YaRN extension, applying RoPE overrides to the target but not the MTP draft makes acceptance fall from healthy values below 262,144 to effectively **0% above the draft's native context boundary**, while target output remains correct and draft compute becomes pure overhead. P51 currently targets <=~180K/128K, so this does not alter our performance forecast, but target and draft positional/RoPE configuration must be an exact shared identity and mismatch should fail closed.

**Target effect:** none. No new exact 2x-M1/TB4 Flash receipt, no new exact M1 Flash speed receipt, and no same-card 5070-Ti result beats the current frontier. The additions improve the experiment menu and correctness contracts rather than the numeric planning distribution.
### 2026-09-22 00:18 UTC primary-lane cache-geometry / branch-state update

- **NEW exact-window distributed-geometry fix — vLLM #58021:** following the #58020 bug already in state, vLLM now has an explicit repair pattern: resolve hybrid prefix/cache geometry once in the coordinator, stamp the authoritative scheduler/hash block sizes into every `KVCacheConfig` before worker initialization, require late/restarted workers to adopt the published value, and **fail closed** if a consumer reaches the geometry before resolution or sees a conflicting value. This directly strengthens P51's dual-M1 PP2 rule: target KV, recurrent/GDN, QSA and MTP/checkpoint consumers on both stages must use one versioned geometry chosen by the coordinator; per-stage local inference of hash/checkpoint granularity is forbidden.
- **NEW exact-window branch-isolation rule — mlx-serve #492/#493, Qwen3.8-27B 8-bit:** on M4 Max 64 GB, an ~80K-token multi-turn coding-agent session with multiple hot-prefix entries restored ~79K tokens from a sibling branch and then hallucinated a response to the conversation's original `hi`, ignoring the current tool result. The fix treats MTP/DFlash hidden state as **branch-owned**: on any partial/diverging prefix match, speculative hidden state is discarded rather than adopted from the matched sibling branch, and the target restore point is snapped backward to a safe message boundary before replaying the suffix. P51 warm-agent cache identity must therefore include branch lineage and chat-turn boundary, not only token-prefix equality. A partial prefix match may reuse certified target/cache state, but draft/MTP state cannot cross branches unless lineage is exact.
- **PRIMARY-LANE SEARCH RESULT:** no new qualifying performance commit or receipt after 21:48:06 UTC on `mihailescu2m/llama.cpp`, `npanj/llama.cpp`, Kadir's M1 fork, MTPLX, the Harish 5070-Ti project, DASLab GSQ/RCO, APEX, oMLX, or mlx-serve. No new exact 2x M1 Max/TB4 Flash receipt appeared. The 5070-Ti frontier therefore remains the published ~51.3 TG @128K / ~24.6 @261K IQ3_S+MTP setup, and the single-M1/dual-M1 targets remain unchanged.

**Target effect:** none. This pass improves restore/distributed correctness contracts rather than throughput evidence.
### 2026-09-21 21:48 UTC DGPP two-node long-context / distributed-cache-geometry update

- **RECOVERED materially stronger two-node Flash-Next receipt — DGPP:** the model-specific C++/CUDA DGPP engine runs `nvidia/Qwen3.8-Flash-Next-NVFP4` on **2x DGX Spark / GB10** with tensor parallelism over RoCE, FP8 dense projections, mapped n-gram/PLE, BF16 KV and depth-one MTP. Its shipped two-node campaign reports **62.1-74.9 TG at C1** across five prompt classes and **119.0-136.9 aggregate TG at C4**; the same engine on one Spark reports 42.6-50.3 TG. This proves the previously recorded 41-48 TG dual-Spark SGLang receipts were far from the software ceiling.
- **RECOVERED exact-family deep-context mechanism — DGPP QSA radix selector:** commit `1f357dad7f12` (2026-09-21 04:14 UTC, therefore older than this pass's boundary) replaces a serial/underfilled long-context QSA top-k sort with exact radix selection. On the same 2-Spark NVFP4 deployment, decode pass time changes **43.39 -> 29.55 ms at 129,560 tokens**, **59.38 -> 31.36 ms at 260,062**, and **93.52 -> 37.06 ms at 520,742**, with **15/15 response hashes identical**, identical usage/steps, and tokens/pass staying **1.85-1.92**. That implies roughly **63-65 effective TG near 129K**, **59-61 near 260K**, and **50-52 near 520K**. This is direct evidence that exact QSA selection can become a dominant long-context decode tax and that removing it can keep two-node Flash speculative throughput nearly flat far beyond 128K.
- **P51 forecast effect:** this is still not a numeric Apple transfer: DGPP uses GB10 CUDA kernels and a much faster RoCE fabric with TP rather than Project 51's PP2/TB4 topology. But it is materially stronger exact-family, two-node, long-context evidence than the earlier ~41-42 TG receipt and directly demonstrates that model-specific runtime work can move a dual-node Flash deployment from the 40s into the 60s at P51-relevant context. Raise the P51 planning confidence for **>=40 TG @ ~128K from ~65% to ~70%**, **>=45 from ~40% to ~45%**, and **>=50 from ~20% to ~25%**. Keep >=30/>=35 and cold-PP confidence unchanged.
- **NEW distributed cache-geometry rule — vLLM #58020 (created 2026-09-21 21:44 UTC):** EngineCore can resolve a hybrid prefix-match unit from all cache-group geometries (example: attention block 16 + Mamba block 1600 => authoritative unit 16), while a worker that is not given that resolved value can locally derive 1600. The worker then computes recurrent checkpoint positions on the wrong grid, floors the checkpoint to zero and silently drops it. P51 must propagate **resolved cache/checkpoint geometry from the coordinator to every stage/worker as configuration state**; workers must not independently infer a geometry that the scheduler already resolved, and missing authoritative geometry should fail closed.
- **NEW exact-window wide-batch correctness evidence — DGPP #13/#14:** DGPP merged Qwen C16/MTP3 support for up to 64 verify rows on two Sparks and a conservative sparse-batch compaction scheme. Real Qwen NVFP4 two-node validation reached 16 active requests with matching rank operation streams; final sparse-compaction validation reports zero NLL differences and zero top-1 changes over 50,890 positions. The final compaction policy intentionally makes **no performance claim** after unrestricted contraction failed a numerical gate. P51 consequence: wide verify/batch remapping is a correctness identity; never assume shrinking physical rows is numerically safe merely because state addresses are preserved.
- **PREFILL qualification:** a separate PixelML two-Spark TP2/SGLang recipe reports genuinely uncached client-observed prefill **2,960 tok/s at 16K** with zero cached prompt tokens. DGPP's long-context cold prefill on the QSA campaign is about **1.39K tok/s at 129K**, **1.21K at 260K**, and **0.80K at 521K** (derived from prompt tokens / measured cold seconds). These are strong cross-hardware capacity receipts but do not justify raising P51's 400-PP confidence because Spark compute/fabric is not M1/TB4. They also temper the earlier speculative 5-7K cold-B1 Spark ceiling: that remains unproven.
### 2026-09-21 18:51 UTC distributed Flash / recurrent-cache retention additions

- **RECOVERED direct two-node Flash-Next evidence — 2x DGX Spark:** a production-verified SGLang recipe dated 2026-08-27 runs `Qwen3.8-Flash-Next-NVFP4` across **2x DGX Spark / GB10 128 GB** with **TP=2 over a direct 200G RoCEv2 link**, native **262,144-token** context and NEXTN MTP. A 30-minute soak reports **~41-42 TG single-stream**, **153 TG aggregate at 8 streams**, and sustained speculative accept length **~2.3**. This is the first recovered exact-family two-node receipt in the P51 state that actually clears the 40-TG headline at native context. It is a **distributed-architecture analogue, not a numeric M1 transfer**: the interconnect is roughly an order of magnitude faster than TB4, the parallelism is TP rather than P51's planned PP2, and CUDA/SGLang kernels differ materially. It strengthens the proposition that full Flash-Next + speculation can sustain ~40 in a two-node deployment, while leaving the Apple7/TB4/PP2 execution question unresolved.
- **RECOVERED exact-family recurrent-cache retention evidence — vLLM #57253:** on `Qwen3.8-Flash-Next-FP8`, 4xB200, 256K AgentX replay at concurrency 128, retiring the Mamba/GDN state that had been registered as a prefix-cache boundary dropped steady-state prefix hits to **49.81%**. Protecting the registered boundary while continuing to retire unhashed intermediate states raises hit rate to **77.48%**, request throughput **1.16 -> 1.89/s (+63%)**, mean TTFT **2,986 -> 1,335 ms**, and mean ITL **63.51 -> 36.32 ms** at equal KV capacity. P51 warm-session state retention must distinguish 'not needed by this request's next forward' from 'not needed by any future prefix consumer'; cache-published recurrent/QSA boundaries stay pinned until the cache ownership/retention policy releases them.
- **RECOVERED distributed-layout design prior — vLLM #51548:** node-local pipeline placement explicitly supports deployments where pipeline stages define node boundaries so **only pipeline activations cross nodes**, while expert/data-parallel communication stays node-local. No performance results are provided, so this is not evidence for P51 TG; it independently validates the architectural reason to prefer PP2 over chatty cross-node TP on a slow TB4 fabric.

**Target effect:** no numeric change. The dual-Spark receipt is materially relevant distributed evidence, but different silicon, TP semantics and 200G fabric prevent a justified change to the current 40-TG @ ~128K confidence ladder. It strengthens the mechanism case, not the target denominator.
### 2026-09-21 17:23 UTC recovered hybrid-prefix replay-boundary rule

- **RECOVERED OLDER EVIDENCE — vLLM #52244:** hybrid full-attention + GDN prefix caching under MTP can have useful state in both cache groups yet still intersect down to an older full page or **zero** if recurrent state is published at the prompt tail rather than at the actual replay landing position after the mandatory last-token cap and MTP/EAGLE rewind. On Qwen3.5-122B-A10B with a 1,072-token GDN page and 67-token fine-grained hash unit, page-boundary replays such as 1,072 and 2,144 tokens went **0 -> 938** and **0 -> 2,010** cached tokens after publishing the rewound GDN state and a reachable full-attention partial tail. A 132-length sweep then landed exactly on the replay ceiling, and temperature-0 outputs on real cache hits were byte-identical in the reported quality check.
- **P51 rule:** prefix/checkpoint publication must be keyed to the **deepest position the consumer can actually resume from**, including last-token replay, speculative rewind, per-group page/hash geometry and recurrent-state availability. Target KV, QSA/recurrent state and draft/MTP state must advertise compatible committed boundaries before the coordinator intersects them. Do not publish a semantically unreachable prompt-tail state merely because it exists physically.

**Target effect:** none. This strengthens the warm-session restore/canonical-state correctness model already in force; it does not move TG/PP or quality confidence.
### 2026-09-21 16:46 UTC Splash-Q8 / warm-MTP / runtime-behavior update

- **RECOVERED stronger-Apple Q8-27B mechanism evidence — Splash-HQ:** a Sep-21 community report on M5 Pro 64 GB uses a model-specific C++/Metal Splash fork with native group-64 Q8 tiled kernels and a 27 GB Qwen3.8-27B target. Across five short task prompts it reports **36.9 TG average**, including **54.8 TG** on the math prompt, versus **26.5 TG** for MTPLX on the same 8-bit base weights; a compressed-Q8 Splash arm reports 36.5 TG. Live context telemetry reaches 190,016 tokens, with deep-context samples mostly in the low-20s to low-30s TG plus cache-hit spikes. Treat this as a **mechanism blueprint, not M1 proof**: the current Splash runtime hard-requires Apple GPU family 9 / M3-or-newer and its Q8 path uses newer Metal tensor/matmul machinery. Project 51's single-M1 27B target remains 25 TG; after P69B13, add a P70 Splash-mechanism campaign that first measures cycle time, dispatch/materialization gaps and accepted tokens/cycle, then tests an Apple7-specific persistent/small-M Q8 kernel only if profiling justifies it.
- **NEW runtime-behavior gate — Splash #90:** on identical Qwen3.6-35B-A3B weights and one fixed Claude Code task, LM Studio completed in **60 turns / 4m38s**, while three Splash runs took **110 turns / 34m09s**, **113 turns / 40m timeout**, and **207+ turns before manual stop**, despite Splash reporting **232 TG**, ~3,400 PP and a 91.8% prefix-cache hit rate. The reporter ruled out different weights, obvious template differences, retries, memory pressure and engine failures; the proposed speculative-distribution explanation is still unproven. Project 51 must therefore certify **end-to-end multi-turn agent trajectories** for runtime/speculative optimizations. Same weights, strong token-level speed and short greedy checks are insufficient to prove behavioral equivalence.
- **NEW warm-path MTP state evidence — oMLX #3770 comments:** on M3 Ultra Flash-Next oQ4e-mtp, current main with the known fixes is faster than dev3 with caching disabled (~119 vs ~110 TG), but a repeated-prompt prefix-cache-hit arm reports **dev3 ~168 TG vs current main ~115 TG**. The evidence indicates a lost warm-path MTP-state acceleration rather than a target decode regression. Project 51 must benchmark **cold/no-cache and repeated identical warm turns separately** and treat restored draft/MTP/recurrent state as part of performance identity; a cache restore that fixes TTFT but fails to restore speculative decode acceleration is incomplete.
- **NEW batch verify evidence — oMLX #3797:** a new M3 Ultra batched-DFlash path adds small-M 4/5-bit verify kernels for 7..24 rows. Qwen3.8-27B aggregate B=4 rises from **83.7 TG** on the old single-stream DFlash engine to **160.7 TG** on batched DFlash2; the Lightning-MTP kernel arm rises **112.0 -> 166.3 TG** at B=4 while B=1 is essentially flat. This is not a Project 51 B1 target change, but it strengthens the rule that multi-request serving needs row-count-specific verify kernels and shared weight traversal rather than one independent verifier pass per request.
- **NEW/confirmed M1 numerical-portability warning — DS4 #1039:** current DS4 main now passes the previously failing M1 Ultra router numerical test after replacing the unstable small-logit softplus evaluation with a log1p-style accurate path. The original pre-M5 discrepancy was large enough to shift one router probability by about 0.5%. Any Apple7-specific Project 51 kernel work must use stable elementary-function formulations and certify against an accurate host/reference oracle; arithmetic that happens to agree on M3/M5 is not automatically portable to M1.
- **MINOR direct model evidence — llama.cpp f4e276a:** vectorizing contiguous conversion on gfx1151 improves Qwen3.8-Flash-Next IQ3_XXS **PP by ~1.26% but TG by only ~0.14%**. This reinforces that prefill-copy work and decode bottlenecks must be optimized separately; it does not transfer numerically to M1.

**Target effect:** no numeric TG/PP or quality-confidence change. The fresh evidence changes the **test plan and certification rules**, not the canonical 40 TG @ ~128K / 400 cold-PP Flash targets or the 25-TG single-M1 27B target.
### 2026-09-21 12:18 UTC DASLab Flash-Next GSQ/RCO qualification update

- **DIRECT Flash allocation evidence strengthened:** ISTA-DASLab's official Flash-Next GSQ/RCO release searches 352 groups; ~95% of searchable weight mass is in routed experts. Its 3.00-bpw IQ3_XXS allocation keeps HC projections/injections and QSA indexer projections at BF16, HC/recurrent/indexer norms/state at F32/BF16, full-attention mostly Q4-Q6 class, shared experts above most routed experts, and routed gate/up expert mass around ~2-bit classes. This strongly validates P51's protected-island / aggressive-routed-expert strategy.
- **QUALITY CAVEAT PROMOTED:** the official 99.4%-of-BF16 AIME25/GPQA-D/LCB-v6 result is primarily **xhigh-reasoning** evidence. DASLab explicitly says calibration used xhigh traces and acknowledges that medium reasoning effort can degrade substantially more; multiple community tests observed this. P51 quant certification must therefore include medium/xhigh/thinking-off rows and agentic token-budget behavior. The 3.00-bpw release is an allocation prior, not >=38 AA certification.
- **FORMAT-COST EVIDENCE:** DASLab's own 55-prompt panel reports Q2_0 2.40 bpw at 367.49 PP / 93.79 TG versus IQ2_XS 2.50 bpw at 108.19 / 70.30, despite only 1.6 GB size difference. Their explanation is quant-format lookup cost. P51's allocator must optimize **actual M1 us/token and hot bytes**, not nominal BPW.
- **MTP remains uncertified for official Flash GSQ/RCO:** unlike DASLab 27B, the Flash release has no official MTP-integrated build/result at this cutoff. Target quality does not imply target/draft agreement; MTP precision and acceptance remain separate optimization identities.
- **PLE remains separate:** DASLab holds the 51.2B n-gram table at fixed IQ4_NL in all evaluated Flash builds. This is useful capacity evidence but does not supersede P51's deep-context Q8-vs-lower-bit PLE acceptance matrix.
- **SEARCH SPACE EXPANDED, production start unchanged:** keep ~4.6-4.9 hot-trunk / MTPLX-Optimized-class as the quality-first production starting region, but add RCO-style ~4.3/~4.0/~3.5/~3.0 experimental allocations where MLX/M1 kernels are efficient. Promote only after >=38 behavioral + long-context + MTP/state certification.

### 2026-09-21 12:03 UTC sparse-canonicalization / failure-cleanup / profile-parity additions

- **NEW canonical-state debt rule — oMLX #3793:** sparse prefill can answer the foreground turn while leaving no independently restorable canonical prefix. P51 should track canonicalization debt separately from request completion and may repay it with bounded, cancellable, machine-idle dense rereads. Advance committed prefix only after the normal cache can read the published block back successfully, and publish hybrid KV + recurrent/GDN/QSA state only at versioned committed boundaries. Background recovery budget must be process-global across engines; execution slice size bounds collision severity.
- **NEW shared-mutation cleanup rule — oMLX #3792:** OOM requeue cleared SpecPrefill ownership without removing the shared RoPE offset wrapper, allowing stale numerical state to leak into later requests. Any request-scoped model/runtime mutation must be reverted while ownership is still provable, before requeue/preemption/cancel/error clears the owner token.
- **NEW profile-before-cache rule — vLLM #57926:** memory profiling that omits serving/warmup sampler work can over-allocate KV and OOM only after cache allocation. P51 admission profiling must exercise actual sampling/logit processing, MTP verify/rollback, QSA/indexer, grammar/tool, recurrent and PP2 workspace paths before assigning remaining memory to long-context state.
- **NEW incremental-prefix planner rule — vLLM #57930:** rescanning already-durable prefix pages and repeating shared materialization once per cache group can dominate scheduler CPU. P51 restore/recovery bookkeeping should use monotonic durable/import cursors and deduplicate shared operations while preserving each target/draft group's native geometry.
- **NEW restored-replay optimization hypothesis — vLLM #57939:** a certified one-token landing replay after a complete imported prefix may be physically decode-shaped even though logically part of prefill. Permit compiled decode treatment only after exact state-identity and numerical-parity certification; partial/failed/preempted/speculative replay must fail closed.

### 2026-09-21 10:36 UTC MTP-recovery / direct-RCO-Flash / recurrent-transfer additions

- **NEW current Apple Flash MTP — oMLX #3791:** Qwen3.8-Flash-Next-oQ4e-mtp on M3 Ultra recovered from 94.34 TG to **116.42-117.13 TG** by eliminating short-block gate/up materialization, reusing verifier fused paths and restoring fused router top-k; MTP acceptance stayed ~90-92%. Audit verify/history-fold copies and fused-path engagement separately from target-only decode. Router fusion changes arithmetic/order and therefore requires behavior + acceptance recertification.
- **NEW quality-first KV mechanism — mlx-serve f66634e:** optimized KV8 attention on M4 Max Qwen3.8-27B improved MTP decode **45->55 @16K** and **37->51 @32K**, beating BF16 KV at 32K on that path. Keep Q8 KV as the default quality baseline until lower precision proves necessary; first optimize dequant/attention kernels.
- **NEW speculative cache-integrity rule — vLLM #56734:** dummy draft steps can write through stale block-table rows and poison cached drafter KV, producing request-local 0% MTP acceptance until cache reset. Padding/warmup/dummy/cancelled rows must be write-inert unless they own a live slot.
- **NEW recurrent-transfer evidence — vLLM #51052:** cross-node/pipeline restore must transfer recurrent conv/SSM state alongside attention KV and define an exact replay landing boundary; KV hit alone is not a valid hybrid-model checkpoint.
- **NEW Apple-family kernel evidence — Splash #88:** Apple9 Q4/MoE decode gains can be very large, but split-K was withdrawn after prompt-specific speculative-acceptance regressions. Arithmetic-changing M1 kernels need rollback toggles and MTP/behavior gates.
- **RECOVERED direct Flash quant evidence — ISTA-DASLab GSQ/RCO:** exact Qwen3.8-Flash-Next **3.00-bpw transformer** allocation retains **99.4% of BF16** on AIME25/GPQA-D/LCB-v6 task average. Public allocation strongly protects HC/recurrent/indexer/control tensors while driving routed expert mass toward ~2-bit classes. Add GSQ/RCO as a first-class sensitivity/allocation prior beside APEX. This is not AA certification and has no MTP-head result.
- **USER-SUPPLIED M3 Ultra cross-runtime receipt:** mlx-serve mixed-4/8 Flash MTP reports **113.1 TG think-off / ~70 TG xhigh**, ~960 PP cold @64K and ~892 PP on a 258K request with 64K cached. Together with oMLX #3791 it strengthens the upside tail, not exact dual-M1 confidence.

### 2026-09-20 19:37 UTC routing-layout / cache-geometry / PLE-quality additions

- **NEW MoE routing correctness — vLLM #57823:** compiled router logits can have padded physical row strides; assuming packed `row * num_experts` silently changed expert selection. P51 >=38 certification must prove eager/reference vs compiled/fused router-selection parity under padded/aligned layouts before attributing any behavior change to quantization.
- **NEW mixed cache geometry — vLLM #57824:** speculative/draft and target cache groups may have different tokens-per-block. Sleep/offload/checkpoint state must use per-group native block geometry or an explicitly versioned canonical form; one target-derived token/block conversion is not safe.
- **NEW nearer-Apple transfer — Splash #43:** capability-gated Splash backend now validates on M2 Max / Apple8, but has no real-model throughput/quality receipt and still provides no M1 proof. Confidence unchanged.
- **NEW Metal observability rule — Splash #44:** command completion/watchdog disarm must precede memory telemetry. Diagnostics cannot sit on the GPU-completion critical path.
- **RECOVERED PLE quality warning:** provenance-verified Strix Halo Flash-Next runs report a 128K MTP reversal between Q8 PLE and IQ4_NL PLE (26.9 vs 18.6 tok/s in one run; mechanism/ratio explicitly unverified, n=1). PLE/ngram precision remains separately accounted from hot-trunk BPW but must be qualified as a **long-context MTP/quality dimension**, not treated as capacity-only.

### 2026-09-20 18:18 UTC quality-floor / batch-invariance / resume-retention additions

- **USER QUALITY TARGET PROMOTED:** production Flash quant must preserve **>=38 AA-class behavior**, with **39-40 preferred**. Current source Flash-Next remains AA Intelligence Index **40**. Quant optimization is now lexicographic: pass the quality floor first, then maximize M1 TG. Candidates below 38 remain experimental speed quants even if faster.
- **NEW in-flight retention — vLLM #57813:** unfinished requests can preferentially pin CPU-offloaded chunks they will resume from, with pressure fallback. P51 sleep/rewind tiers should use request lifetime as an eviction signal so active coding-agent checkpoints outlive completed/background sessions without becoming unevictable.
- **NEW quality/determinism gate — vLLM #57815:** sparse-indexer backend/algorithm selection can vary with batch rows, padded width and concurrency, silently changing selected attention keys even at greedy temperature. P51 >=38 certification must compare B1/B2/B4 + mixed-length batches at QSA-selection/logit/recurrent/MTP levels or pin a genuinely batch-invariant path.
- **NEW PP2 constraint — vLLM #57817:** generic GPU n-gram speculative state is not automatically PP-safe; sampled/draft-token state must be transported/owned explicitly. This is distinct from Flash-Next's PLE/n-gram embedding sidecar, but any P51 n-gram self-speculation under PP2 needs an explicit state-transport design.
- **UPDATE SSD checkpoint viability — Splash #3:** bounded SSD caching now covers KV plus recurrent state with shared-prefix restores, cancellation/failure handling and 128K real-model validation. This strengthens the P51 sleep-idle tier without changing TG/PP targets.

### 2026-09-20 15:28 UTC sleep-preserved prefix tier addition

- **NEW agent sleep/wake rule — vLLM #57810:** accelerator pause/sleep can release device KV and working memory while preserving the external CPU/SSD prefix tier. P51 should distinguish **hot idle**, **sleep idle** and **cold**; `sup` can wake from sleep idle by restoring certified prefix/checkpoint material instead of cold-prefilling. Retained state must be namespaced by model/weights, quant, tokenizer/template, stable-prefix hash, runtime schema and PP2/recurrent-QSA format, and explicitly invalidated when any identity changes. Sleep itself must not imply cache invalidation.

### 2026-09-20 14:50 UTC verify-fusion / warmup-lifetime additions

- **NEW direct Flash verify-fusion fix — oMLX #3776:** Qwen4Exp's post-upgrade verifier uses L2 normalization, so the old RMS-compatible fused GDN prework gate silently failed. A bit-exact L2 fused variant restores T=4 Apple-Silicon verify backbone from **38.9-43.2 -> 33.7-36.1 ms/cycle**, back near the 33.5-34 ms pre-upgrade band, with ~70-77% acceptance unchanged. P51 fast paths must match the active numerical contract rather than simply relax compatibility gates, and must expose engagement/rejection diagnostics.
- **NEW warmup pointer-lifetime bug — vLLM #57807:** dummy graph warmup can initialize a shared hybrid-state context against temporary block-table/cache pointers that later survive into serving. P51 `sup` prewarm must separate compile/warmup artifacts from live state bindings and tear down/rebind every temporary cache/QSA/recurrent pointer before admitting a real request.
- **UPDATE sparse scoring — vLLM #54335/#56984:** selected-token prefill scoring can avoid generic full-row/full-vocab logprob cost, but prefix/session reuse complicates row ownership; skipped rows must never be returned as fabricated scores. Keep classifier candidate domains small and tensorized because nested Python per-row metadata can dominate serialization/copy time.

### 2026-09-20 13:58 UTC rewindable-agent / Apple-runtime additions

- **NEW DS4 #1089:** M5 Max / Metal / ~21K tool chat rewinds a live V4.1 session to the safe shared prefix instead of replaying full client-rendered history. Batched turn 2 re-read **21,357 tokens / 197.6 s -> 95 / 7.4 s**; turn 3 **21,445 / 196.3 s -> 89 / 6.9 s**. P51 `sup` should preserve a rewindable active-session checkpoint and >=2 live slots when auxiliary calls could evict it.
- **NEW exact Qwen3.8 cache rule — vLLM #57128:** after MTP rejection, skip the newest matched recurrent checkpoint if it can contain rejected draft state; do not blindly subtract a token/hash margin because real checkpoints are sparse. Live ~24K shared-prefix case reused **15,440/~18,528** available tokens and cut ~77 s cold to 30-32 s warm on 2x5060Ti.
- **NEW Apple admission/MTP evidence — mlx-serve 06d53afb:** re-bill requests against live wired memory immediately before prefill; stale concurrent admission of four 64K prompts could kernel-panic macOS. M4 Max MTP row-batching reports **109->119 aggregate tok/s** at N=4 and a four-stream policy **64->122 tok/s**. Directional only for M1.
- **NEW Apple prefill tuning method — Splash #36:** M4 Max Apple9 Q4 prefill measured N128/4-simdgroup ahead of N256/8; cold 128K GPU prefill **-2.3%**, 2K-50K ~**-3.6 to -3.7%**, bit-identical. M1 must tune actual contention/continuation row sizes rather than inherit M4 constants.
- **UPDATE:** vLLM #56810 merged cache-class separation; #43310 merged per-request speculative metrics; #56742 explicitly places Qwen4Exp MTP buffers and warms its target kernels; #56698 reinforces that profiled KV maximum is only an upper bound under activation/allocator/concurrency pressure.
- **NEW agent preparation:** Splash #32/#33/#34/#35 add bounded tokenization reuse, phase latency histograms, contention-aware prefill and single-flight grammar compilation. Extend `sup` prewarm beyond model state to stable tokenizer/grammar/tool-schema artifacts.

### 2026-09-20 10:43 UTC cache-integrity / workspace / score-only additions

- **NEW prefix-cache integrity failure — vLLM #57477:** a padded-stride bug in GLM-5.3-Flash tail seeding silently overwrote long-lived cached indexer pages while prefix-cache hit metrics remained healthy. Under allocator churn a cached 14.5K system prompt degraded from 7/7 to **1/7** final lookups; fixed branch stayed **7/7**, and a fresh cache-salt copy was also 7/7. P51 `sup` prewarm must validate **semantic state integrity under churn**, not merely cache hits: long-lived-prefix stress, fresh-namespace control, stage stride/layout identity and behavioral probes are mandatory.
- **NEW tiny-metadata fusion with bounded E2E transfer — vLLM #57534:** 12 kpool slot-mapping launches became 1, removing roughly **0.44 ms CPU enqueue/step with MTP k=1**, but most E2E points remained within noise. Continue profiling/fusing QSA/MTP/rollback/stage-handoff metadata, but promote only E2E TG.
- **NEW persistent-workspace lifetime result — vLLM #57421:** sharing compatible Humming MoE scratch across 40 sequential layers cut scratch storage **10,330.684 -> 258.267 MiB (-97.5%)** and live allocation by **9.836 GiB** at 8192 max batched tokens. Audit Flash PP-stage scratch by lifetime rather than layer ownership; isolate concurrent lanes/ubatches/spec slots.
- **NEW topology-sensitive precision result — vLLM #54894:** replacing BF16 `wo_a` with native FP8 produced materially larger gains under **TP1/PP8 (~6% prefill class)** than TP8/PP1 (~1-2%), with matched full GSM8K on the older checkpoint. P51 quant allocation should include **PP2-stage-local timing** as an objective; single-node B1 timing alone can miss pipeline value.
- **NEW score-only agent primitive — Splash #12:** resident model can score 2-255 answer tokens on the final prefill chunk with **zero output tokens**, while retaining prefix reuse/scheduling/cancellation. This is a strong architecture candidate for tool/skill routing, failure classification, guardrails and compact/retrieve/continue decisions over a warm `sup` prefix. It is not Jev quality parity; calibrate separately.
- **UPDATED exactness caution — vLLM #57756:** an initially promising fused sparse-decode path had to restore baseline split boundaries/reduction order for exactness; corrected fast path is now **shape-gated** and prior service/eval tables are being rerun. Do not retain pre-fix 3.5% service numbers as evidence.
- **UPDATED compile-state caution — vLLM #57451:** request-dependent row/rotation state read inside unsafe compiled code can freeze at trace time; the parent V4.1 failure reportedly lost **0.087 GSM8K** while remaining fluent. Compiled P51 paths must not freeze decode/verify rows, spec width, QSA active rows, rollback state or cache ownership.

### 2026-09-20 08:31 UTC quant-frontier / wake-prewarm additions

- **Quant identity correction:** MTPLX Bare is explicitly **flat 4-bit** for all MoE experts/dense matrices (64-weight groups) with 16-bit GDN/recurrent/norm/QSA-indexer/MTP islands; MTPLX Optimized is explicitly **dynamic 4-bit with Q8 QSA attention**, not a uniform Q5. Treat Bare and Optimized as concrete MLX lower/upper protection endpoints.
- **M1 BF16->FP16 first experiment:** older MLX PR #4216 measured M1 Max INT4/group-32 QMM at **30.6 ms stock BF16 vs 17.2 ms stock FP16 vs 17.32 ms BF16-I/O + FP16 tiles/FP32 accumulate**. First P51 artifact experiment should preserve quantized tensors and make the remaining 16-bit path M1-FP16-native where behavior remains certified.
- **APEX methodology promoted:** mine `localai-org/apex-quant` for perturbation/sensitivity tooling, not preset GGUF recipes. Qwen3.8-27B measurements show a **15.3x** per-byte sensitivity spread and **2.63x** edge-vs-middle FFN sensitivity, but also prove sensitivity is convex and that clever redistribution can lose at a mild Q4 band. P51 should optimize **behavioral quality + MTP acceptance per M1 hot-byte/us saved**, using local perturbations around Bare Q4.
- **Flash APEX tensor prior:** Myric MIDDLE maps 51.2B PLE and 40.265B down experts to Q4_0, 80.531B gate/up experts across IQ4_XS/IQ3_XXS, tiny dense/shared/attention paths to Q6/Q8/F32, and QSA indexer projections to BF16. Row widths **640 (down)** and **160 (PLE)** block many 256-element quant formats while gate/up rows at 2560 remain flexible. Its MTP head is absent, so it is a tensor-role prior, not a P51 quality/speed certificate.
- **Search-band refinement:** keep **4.6-4.9 hot-trunk BPW** as the initial deployment search band, but explicitly test APEX-inspired **~4.3-4.6** experimental arms if M1 kernels make lower-bit gate/up formats faster. Whole-file BPW is not the objective; PLE precision/placement and MTP precision remain separate identities.
- **Agent wake/prewarm protocol:** a trivial Slack/Telegram/iMessage opener such as **"sup"** can trigger stable system/tool/skill/repo-prefix materialization before the real task arrives. Restore/recompute recurrent + QSA/indexer state at a certified boundary, warm verifier/stage buffers, then append the real task when received. Measure wake->ready, restored vs recomputed tokens, physical PP rows, real-task->TTFT, false-wake cost and invalidation rate. Keep this separate from the honest **400 cold-PP** target.
- **NEW exact-family long-context mechanism — llama.cpp #28770:** sparse FA for Qwen4Exp merged 08:08 UTC; on DGX Spark it changed qwen4exp TG **12.00 -> 14.19 at 100K (+18%)** and a PP-shaped 100K test **252.81 -> 318.28 (+26%)**. Different hardware/quant, but it confirms full-cache rescoring becomes a material long-context tax.
- **NEW speculative serial-cost evidence — vLLM #57770:** split-vocabulary greedy draft argmax reduced one full-vocab selection from **43.424 -> 4.352 us at M=1** and **44.415 -> 7.968 us at M=32**. Small draft-selection costs multiply by speculative depth and belong in the verifier profile after larger costs are removed.
- **Splash #16/#18 are now merged:** live-producer prefix reuse and work-budgeted prefill admission are no longer just PR concepts. Splash #22 additionally defers full-history preparation until needed, supporting P51's split policy: prewarm invariant context early, expand mutable history lazily.

### 2026-09-20 05:46 UTC Flash MTP transaction / verify fast-path additions

- **NEW exact Apple Flash regression — oMLX #3770:** M5 Max 128 GB / Flash-Next-oQ4e-mtp dropped **92.6 -> 68.2 TG on code** and **59.1 -> 51.2 on prose** after a runtime integration began opening `SpeculativeCacheTransaction` on every hidden-state forward, including one-token decode and draft calls where rollback cannot occur. That enabled GDN history recording and forced target-verify paths on non-verify work, causing the depth controller to park MTP after 21 cycles. Moving transaction creation to real multi-token verify only recovered **79.8 / 54.6 TG**, **2.4-2.8 tokens/cycle**, **91-95% acceptance** and sustained MTP. Durable rule: **transaction/rollback scope is benchmark identity**; target, draft and verify forwards plus transaction starts/aborts/park cycles must be counted separately.
- **NEW exact Apple Flash verify fast-path regression — oMLX #3771:** with #3770 fixed, dev4 still failed to engage fused GDN verify prework on all 36 GDN layers because eligibility used exact method identity and Qwen4Exp overrides the normalization method. On M5 Max code/prose, dev4 + lazy transaction measured **77.4/57.7 TG**; removing the false gate restored fused verify prework and **81.1/58.8 TG**, versus **96.4/66.6** on the pre-#3719 build. This extends the #3760 lesson from exact-type B1 gates to exact-method verify gates: **fast-path eligibility should be semantic/capability based, and decode vs verify kernel engagement must be instrumented independently**.
- **NEW speculative numerical-exactness warning — llama.cpp #29168:** on CUDA Gemma4 MoE, a target-side weighted-expert reduction fusion changed the numerical path used under speculation: acceptance **0.823 -> 0.481**, MTP **46.35 -> 35.36-36.73 TG**, and drafted greedy output stopped matching plain greedy, while no-draft speed stayed ~37-38 TG. Durable rule: every fusion that differs between plain target and verify target must pass greedy/logit parity plus acceptance/tokens-per-cycle checks; an acceptance collapse can be a **target-path mismatch**, not weak drafting.
- **NEW concurrent-prefix / admission architecture — Splash #16/#18:** waiting requests can attach to a live producer's certified prefix recovery points instead of duplicating cold prefill, and long-prefill admission is budgeted by remaining work/rows rather than merely consuming every state cell. Project 51 should measure **physical prefill rows**, producer/waiter TTFT, cancellation fallback and decode responsiveness; state slots, resident bytes and PP work are distinct scheduler resources.
- **NEW sparse metadata reuse with explicit negative E2E transfer — vLLM #57434:** DeepSeek-V4.1 reduced ragged top-k metadata builds from **38 consumer layers to 8 source results**, cutting launches **380 -> 80 per 10 steps** and removing **250.2 us/step** of GPU work, yet paired E2E step time did not resolve the gain because the loop was partly host-bound. Durable rule: memoize query-independent metadata at source lifetime, but **never promote kernel-time savings to TG without E2E proof**.
- **NEW cross-backend quality reminder — DS4 #1073 strict-window comment:** the current draft Metal-optimization branch on DGX Spark tied main on CUDA speed but produced prompt-length-dependent greedy logit/output divergence. Project 51's frozen quality gate must cover every backend/topology whose semantics we claim to preserve, even when the optimization targets another backend.

### 2026-09-20 01:18 UTC multi-sequence QSA / memory-pressure additions

- **NEW exact-model-family QSA concurrency bug — llama.cpp #29166:** Qwen4Exp `set_input_qsa` per-block bias indexed per-sequence bid arrays by block number. With multiple live sequences in a unified cache, block and bid identities diverge, so a block can inherit another sequence's visibility. A two-live-sequence concurrent repro was **2/4 correct before -> 4/4 after** an inverse block->owning-bid map. Durable rule: **QSA block visibility is keyed by sequence identity + block identity**, and Project 51 multi-row qualification must include independent sequences occupying overlapping position ranges.
- **RECOVERED older long-context optimization + NEW concurrency correction — llama.cpp #28699:** incremental pooled QSA block-summary caching avoids recomputing summaries over the whole context every token/layer. The older 8-GPU Flash-Next/Q8-KV/MTP-n_max2 A/B measured **22.25 -> 24.33 TG at 63K (+9.3%)** and **25.41 -> 27.80 at 114K (+9.4%)**, with bit-identical greedy output; do not transfer the percentage to M1. The implementation also found a single cross-device pooled-indexer buffer could cost roughly **2x decode** on a split setup, supporting **stage-local QSA summary/indexer buffers under PP2**. A strict-window follow-up found pooled rows also need per-sequence ownership; its concurrent shape improved **2/4 wrong -> 4/4 correct** after per-sequence row windows/own-block fill.
- **NEW Apple-runtime memory-pressure evidence — Splash #13/#15:** under advisory host pressure, preserve the newest ordinary recurrent-state resume publication ahead of disposable speculative checkpoints; otherwise hybrid follow-ups can replay the whole prompt. M5 Pro 48 GiB / 27B testing changed an 8K cached follow-up from **22.2/21.2 s with no hit -> 3.03/3.02 s with 8,160 tokens resumed**. Separate two-request testing showed work-aware prefill suspension finishing two 48,022-token prompts in **279 s / exactly 96,044 physical prefill rows**, versus the old path still running at 360 s after **129,942 rows**. Durable rule: reclaim semantic value and record **physical prefill rows vs logical prompt tokens**.
- **NEW speculative-state sizing evidence — vLLM #57721 + Apple confirmation from llama.cpp #28433:** hybrid recurrent page planning that omitted speculative widening fit n_spec=1 but failed n_spec=2 (**819,200 B planned vs 819,712 B required** in the reported case). Separately, an M3 Pro/Metal comment confirms draft-MTP can reserve the target model's total `n_ctx` rather than a bounded/per-sequence draft window. Durable rule: fit/admission is qualified at the **maximum speculative width/depth actually enabled**, while target and draft/verifier context reserves remain separate identities.
- **NEW cold-baseline/cache lifecycle evidence — vLLM #57727 + llama.cpp #29163:** vLLM's prefix-cache reset can clear the GPU tier while a CPU offload tier still serves **1,008/1,024** tokens; a fresh cache salt produced the truly cold path. llama.cpp separately reports HTTP cancellation causing full conversation re-prefill on the next continuation. Durable rules: **cold PP proves every reusable tier cold (or uses a fresh namespace with zero-hit telemetry)**, and agent qualification includes cancellation/interruption followed by immediate continuation.
- **RECOVERED current heterogeneous-quant precedent:** `Vontra/Qwen3.8-Flash-Next-MLX-oQ4` uses a 4-bit affine base with **228 sensitivity-protected modules at 5/8-bit**. Its evidence predates this watch and is not a Project 51 quality/performance ruler, but it supports the feasibility of an APEX/I-Balanced-style Flash-Next MLX artifact. Keep Project 51's stronger identity: ~4.6-4.9 **hot-trunk** BPW with PLE/ngram placement, MTP precision and QSA/indexer precision accounted separately.

### 2026-09-19 22:24 UTC extreme-context packed-KV / multi-row MTP additions

- **NEW stronger-Apple 1M-context Flash receipt — oMLX #3594 / commit `2b8bd0783d37` (2026-09-19 21:50:56 UTC):** Qwen3.8-Flash-Next on **M5 Max 128 GB** serves a **1,004,168-token** prefill with 4-bit TurboQuant QSA K/V, dense QSA indexer sidecar, PLE SSD offload and optional Lightning MTP. The commit reports roughly **950-1250 PP tok/s**, about **14 GB packed KV residency versus 28+ GB dense fp16**, zero memory-guard rejections, and successful needle recall for markers written under an ~870K packed window. A 900K agentic suite completed 41 warm turns; forced cache invalidations re-prefilled ~888K tokens at roughly **1020 PP**, while the warm control reused **99.9%** of tokens with **59x lower TTFT**. This is strong architecture/capacity evidence, not M1/TB4 or deployment-quant proof. Durable rule: **for extreme context, keep QSA selection/indexer state dense while quantizing only the gathered K/V payload**, and bound MTP prompt priming independently (the tested setting uses `mtp_prime_window=65536`). Only the 4-bit TurboQuant path is qualified by this receipt; B>1 packed batching is still serialized.
- **RECOVERED OLDER multi-request Flash MTP evidence — oMLX #3695:** M3 Ultra 512 GB / Qwen3.8-Flash-Next-oQ4e-mtp measured whole-response aggregate throughput **54.12 -> 82.98 TG at B1, 71.74 -> 96.32 at B2, 95.51 -> 107.45 at B3, and 111.14 -> 116.47 at B4** with multi-request Lightning MTP. The marginal MTP benefit falls sharply with concurrency (**+53.3% B1, +34.3% B2, +12.5% B3, +4.8% B4**). This strengthens the existing scheduler rule: **MTP and ordinary batching are competing occupancy policies, not additive multipliers**; benchmark per-concurrency crossover and allow dynamic disable/parking.
- **NEW ragged-cache correctness evidence:** oMLX #3533 received a 2026-09-19 19:31 UTC design correction stating that fused multi-row MTP must validate ragged rollback support **before** mutating the cache and must compute per-row stop/length emission counts **before** constructing the rollback vector. oMLX #3767 separately reports a reproducible M5 Max Qwen3.8-27B multi-request Lightning-MTP crash where TurboQuant `trim()` treats a per-row offset vector as a scalar; Flash-Next qwen4_exp was a 4/4-success control in that report. Durable rule: every batched speculative cache API—trim, rollback, finalize, late join, stop handling—must be explicitly vector/ragged-row safe; never silently degrade a per-row rewind to one uniform scalar trim.
- **NEW PP2 speculative-corruption warning — vLLM #57716:** a B200 **TP8xPP2** Kimi-K3 + DSpark report reproduces all-NaN target rows under concurrent verify load and traces them to poisoned latent-KV page bytes; masked invalid columns are not safe because the P·V path can still propagate **0 × NaN = NaN**. This is different hardware/model and not a Flash speed receipt, but Project 51 PP2 qualification should sanitize newly allocated/reused KV pages, assert finiteness at stage boundaries, and test mixed prefill+decode/spec rows under concurrency before accepting occupancy results.
- **RECOVERED sparse-indexer ragged rule — vLLM #52500, merged 2026-09-19 20:14 UTC:** ragged decode batches can reach the sparse indexer with token count not divisible by batch width even when metadata says padding is unnecessary. The fix forces the padded path when `num_decode_tokens % batch != 0`. Evidence predates this strict window, so the merge is not reclassified as NEW; it strengthens Project 51's existing requirement that QSA/indexer kernels must not infer uniform row geometry from one metadata flag.
- **CORRECTION — llama.cpp #29092 upstream GDN leak attribution narrowed:** strict-window follow-up tests show stock llama.cpp builds are clean on gfx1151 under both system ROCm 7.1 and Ollama's bundled ROCm 7.2, while the Ollama 0.34.1 bundled `llama-server/libggml-hip` still leaks prior-request GDN state. Treat the reported cross-request leak as **Ollama-build-specific until contrary evidence appears**, not a current upstream llama.cpp/GDN source defect.

### 2026-09-19 18:44 UTC exact-M1 MTP-depth / chunk-parity additions

- **NEW exact-M1 Qwen4Exp optimization evidence — DS4 #1056:** a 2026-09-19 18:21:45 UTC M1 Max 64 GB rerun of `11811b9` versus `antirez/main@8db1d1d`, with effective chunk size pinned in both arms, reports resident target-only decode gains of **+15.2% @575 tokens, +14.1% @5,760, +13.5% @17,408/ctx32K** and MTP-on gains of **+15.5%, +15.6%, +7.7%** respectively. The deepest MTP acceptance moved from an earlier optimized **70.8% (51/72)** back to **59.0% (46/78)**, approximately the base **59.5% (47/79)**, while the 5,760-token cell improved to **83.6% (56/67)**. This is exact target-generation hardware/model-family evidence but Q2, single-node and <=32K, not the Project 51 ~4.6-4.9 hot-trunk / ~128K / dual-M1 topology. Durable rule: **MTP/verify improvements must be qualified at multiple prompt depths with target-only TG, MTP TG, acceptance/tokens-per-cycle and rollback/verify counters together; medium-context acceptance does not transfer to deep context.** No target-confidence change until the ~128K/PP2 interaction is measured.
- **Chunked-prefill parity can be an explicit correctness gate:** the same #1056 rerun shows `11811b9` at 5,760 tokens is **bit-identical to an unchunked reference** at chunks 8192/2048/128, while main differs by up to **0.594551 / 1.132671 logits** at 2048/128. At 17,408 tokens the PR is cross-chunk invariant (spread **0.000000**) but an absolute one-pass reference does not fit on 64 GB. Durable rule: compare performance-oriented chunked PP to an unchunked reference when feasible; when it does not fit, label cross-chunk invariance as weaker than absolute parity.
- **PP2/MTP instrumentation implication:** Project 51 distributed speculative experiments must log per-stage proposal/verify occupancy and bubble time in addition to acceptance. A faster target stage with lower deep-context acceptance can reduce or erase the expected PP2 win even when single-node target decode improves.
- **Fresh llama.cpp MTP regression — #29148:** build b10991+ is reported to stop loading Qwen3.8-Flash-Next Q4_K_XL with MTP on Strix Halo/Vulkan. Root cause is unresolved and it is non-Apple, so it does not move targets, but it reinforces the existing rule that every candidate runtime SHA needs a Flash+MTP load/graph-build smoke test before throughput qualification.

### 2026-09-19 17:24 UTC verify-wave transfer qualification / compact-draft additions

- **Splash transfer qualification correction:** the current public Splash README requires **Apple M3 or newer**, and strict-window issue #9 (created 2026-09-19 16:04 UTC) explicitly requests an **Apple GPU family 8 / M2 Ultra backend**. Therefore Splash's exact Metal kernels/presets are **not directly portable evidence for M1 Max**. Its Project 51 value is architectural/methodological: dedicated verify-row kernels, bounded draft context, speculative-wave scheduling, quantized-KV reuse, and representative-shape autotuning. The direct M1 evidence for verify-side headroom remains Project 51's own 27B campaigns; Splash is corroboration, not the M1 ruler. This correction does **not** reverse the current ~65% 40-TG confidence because that confidence also rests on exact M1 verifier gains and independent multi-row evidence, but future references must not call Splash an M1-generation result.
- **STRICT-WINDOW / duplicate-writeup mechanism evidence — vLLM #57703:** a new ROCm PR (created 17:08 UTC, closed as duplicate of older #56861/#57085) documents the same multi-token verification problem Project 51 is targeting: expanding K verify tokens into K single-query rows repeatedly reads nearly the same committed KV prefix. The native block path keeps the K-query verify group together and amortizes the prefix read; an experimental two-stage form separates **stage A = common committed prefix** from **stage B = small causal draft window**, then merges output/LSE. Directional MI355X measurements report c1 **15.23 -> 19.15 TG (+25.7%)** and much larger aggregate gains, but the author explicitly notes the fixed-probe arms were not perfectly isolated. A real 1P1D TP8/DCP8 Kimi-K3 deployment with DSpark K4 reported **623.58 output tok/s vs 487.44 no-spec** at c48 over 1200 s with acceptance length ~3.37. Because #57703 is a duplicate and its measurements were collected on an earlier integration base, treat this as **recovered/confirmatory mechanism evidence, not a new target-speed receipt**.
- **Project 51 verify-wave rule strengthened:** for multi-row verification, separate the **shared committed-history work** from the **tiny candidate-tail causal work** wherever semantics permit. For Flash/QSA this does not mean attention output is identical across candidate rows; query-dependent QSA selection still matters. It means block-key/indexer reads, selected-page staging, common-prefix metadata and KV traversal should be designed to reuse work across the verify block rather than serially replaying the whole prefix for each row.
- **NEW compact-draft-vocabulary opportunity — llama.cpp #29143/#29145:** Qwen3.5 MTP sidecars can use a trimmed draft vocabulary (example **32,768 vs 152,064** target vocab) with a `d2t` mapping. The PR sizes the draft LM head to the compact vocabulary and scatters draft logits into a full-vocabulary -inf canvas before target sampling. It reports **102.2-113.9 TG vs ~44.5 TG autoregressive** on dual RTX PRO 6000-class GPUs with up to **82.89% acceptance**, but that comparison does **not isolate vocabulary trimming from MTP itself**, so no speed percentage transfers. Project 51 should nevertheless consider draft-vocab pruning as a separate MTP-side optimization because the draft LM-head projection is paid every proposal cycle. Qualification must check d2t mapping, unsupported-token behavior, acceptance, and scatter cost.
- **RECOVERED OLDER EVIDENCE — Unsloth Flash MTP carry failure/fix:** Unsloth llama.cpp PR #220 (merged 2026-09-18 10:18 UTC) explains that an upstream Qwen4Exp HC gamma schema change left the fork-only MTP head with a stale shape, causing MTP model-load aborts. A second bug made the fit estimator omit memory for a borrowing/shared draft head. Repinning to the fixed head restored B200 Q4 Flash MTP to **61.2-63.6 TG**; an older working prebuilt measured **60.7 TG with MTP vs 43.8 without**. The later Unsloth release's “2x faster MTP hotfix” language should therefore be read primarily as **restoring a broken MTP carry**, not evidence of a fresh 2x algorithmic optimization. Durable rule: trunk architecture/schema changes require explicit MTP-side ABI/shape parity tests, and fit/admission must budget borrowed/shared draft tensors even when the draft artifact does not own a duplicate tensor.
- **CURRENT-DAY, timestamp-not-qualified Apple8 receipt:** oMLX's public benchmark site currently shows a 2026-09-19 **M2 Ultra 76c / 192 GB** Qwen3.8-Flash-Next-oQ4e-fp16-mtp session on dev4: **20.5 TG @1K, 22.3 @4K, 23.9 @16K**, with **621.8 PP @16K**. Its batching panel reports **20.5 B1 -> 39.8 B2 (1.94x) -> 42.7 B4 (2.08x)**. The public page exposes the date but not a source timestamp precise enough to place the measurement inside this strict window, so it is not counted as strict-window NEW. It is useful Apple8 evidence that MTP/batching can nearly double from B1 to B2 and then saturate rapidly; it is not M1/TB4 or ~128K evidence and does not move the B1/B2-B4 ladders.
- **STRICT-WINDOW anecdote rejected for forecasting:** a new Reddit post reports >70 TG after Unsloth v0.1.811-beta where the same user previously saw 20-50 TG, but no hardware, quant, context, output length or controlled A/B was supplied by cutoff. A Strix Halo commenter reports ~30 TG. Keep as ecosystem smoke only; no Project 51 numeric credit.

### 2026-09-19 15:55 UTC runtime-path eligibility / fusion-concurrency additions

- **NEW exact Apple Flash regression diagnosis — oMLX #3760:** the previously measured Qwen3.8-Flash-Next dev4 decode regression was traced to a runtime-wrapper interaction, not a fundamental mlx-vlm slowdown. Reclassing quantized projections to `_VLMQuantizedPrefillLinear` made a fast-path gate using exact type identity (`type(linear) is nn.QuantizedLinear`) fail, so all **36 GDN layers** stopped using the fused B1/T1 GDN decode prework/norm-gate path. The wrapper also performed about **470 environment lookups per generated token** across ~230 projection calls. Fixing the gate to accept subclasses and hoisting environment reads restores M3 Ultra Flash-Next oQ4e MTP-off decode from **45.8/48.1 -> 51.8/51.7 TG @4K** and **42.6/45.0 -> 48.2/48.5 @16K**, essentially back to dev2. Durable rule: **resolved fast-path eligibility and hot-loop configuration lookup counts are benchmark identity**; wrapper/reclass changes must have explicit kernel-engagement counters.
- **NEW Metal fusion-concurrency regression lesson — llama.cpp #29134:** a generic Metal fusion-table refactor reduced Gemma-4-26B-A4B decode from about **85.2 -> 79.4 TG (-6.8%)** even though the same fused kernels still matched. Root cause was packing multiple adjacent fusion patterns into one structural pack, reducing reorder/concurrency freedom (**720 -> 662 concurrent nodes/decode graph**). Packing one fused-kernel pattern per structural pack restores **85.0 TG** while retaining later PP gains. The same patch is neutral on Qwen3.8-Flash-Next UD-Q3_K_XL (**36.46 -> 36.77 TG; 654 -> 656 PP**), so this is not a hidden Flash speedup. Durable rule: **more fusion is not automatically faster**; Project 51 fusion A/Bs must record graph concurrency/overlap, not only fusion counts.
- **NEW sparse-indexer workspace sizing evidence — vLLM #57701:** GLM5.3's sparse indexer had decode workspace sized to raw max model length even though the actual KeyPool is compressed by `index_kpool=4`. Sizing to pooled length is bit-identical and reduces the profiled decode workspace by **512 MiB at 262K** and **3072 MiB at 1,048,576**, with essentially unchanged kernel latency. This is not Qwen4Exp evidence, but Project 51 should audit every QSA/indexer scratch allocation against **effective selected/pooled length**, not nominal context length.
- **NEW agent live-prefix checkpoint evidence — DS4 #1093/#1092:** GLM tool turns were clearing the live checkpoint when the client omitted generated reasoning from the replayed assistant message. On M4 Max / GLM-5.3-Flash Q2 / MTP, preserving a visible tool-turn checkpoint reduced one follow-up from **765 re-prefilled tokens / 4.2 s** to **84 tokens / 1.2 s**; the production symptom had fallen from a ~50.7K live frontier to a 20.5K disk block, causing ~30K tokens / ~100 s of repeated prefill. Project 51 agent cache qualification must treat the **visible client-replay surface** as a first-class checkpoint key and test reasoning-omitting tool clients explicitly.
- **NEW 27B ANE+DFlash mixed result — oMLX #3761:** M5 Pro 64 GB, Qwen3.8-27B-4bit + DFlash2, three alternating pairs. ANE prefill at 8K improves **493.7 -> 536.5 PP (+8.7%)** but generation falls **39.6 -> 35.1 TG (-11.4%)**, for **4.6% lower total request time**; at 4K prefill falls **513.9 -> 454.1 (-11.6%)** and total time worsens **9.5%**. ANE adds ~**3.83 GB** peak memory. No target change: phase-local acceleration can lose end-to-end because of memory/dispatch interaction; require total-request and generation checks beside PP.
- **RECOVERED OLDER EVIDENCE — long-context sparse-QSA CUDA real workload:** a Reddit post timestamped **2026-09-19 05:05:20 UTC** (therefore older than the prior hard boundary and not strict-window NEW) reports Qwen3.8-Flash-Next UD-Q3_K_XL with MTP off on RTX PRO 4500 32 GB + 64 GB RAM sustaining **27.9 TG token-weighted** over 35 agent requests as context grows **116K -> 148K** (27.7 / 28.5 / 27.5 by context bucket). It attributes flat long-context decode to sparse QSA + persistent block-key caching; warm PLE disk traffic was only ~5 GB/52 min. On that CUDA setup F16 KV beat Q8_0 **38.1 vs 33.4 TG** at ~49K prompt/65K context while costing ~808 MiB more. The sparse-QSA patch is explicitly experimental and long-context parity was not certified, so this is mechanism support only: benchmark KV precision as a speed/fit trade, and never assume Q8 KV is free.

### 2026-09-19 recovered Splash evidence — speculative-cycle architecture

- **RECOVERED OLDER EVIDENCE, not strict-window evidence:** `incoai/splash` was published before the current 11:04 UTC freshness boundary, but its public runtime/source was only fully audited afterward. It is therefore recorded as recovered evidence and does not advance the external-search boundary.
- Splash's Qwen3.8-27B path is a highly model-specialized Apple runtime rather than a generic backend. Its decode path makes speculation mandatory and hard-codes **8 target verify rows / 7 proposal tokens**, with separate Q4 decode/verify kernels, Q8 paged target KV read directly by verify attention, bounded draft attention state, one-cycle state commit, and model/hardware-specific offline kernel selection.
- The key Project 51 transfer is **mechanism validation, not the 144-TG number**. Splash demonstrates that on Apple Silicon a mature runtime can get most of its effective-generation gain from reducing the cost of a multi-row target verification pass and increasing useful accepted tokens per target pass, even when ordinary target B1 bandwidth remains the fundamental floor.
- This independently matches two existing Project 51 signals: (1) our own two Qwen3.8-27B tuning campaigns produced their meaningful gains primarily on the MTP/verify side; and (2) llama.cpp #29110 moves Qwen3.8-27B at 131K from **32.5 -> 44.5 TG (+37%)** at MTP depth 2 while the n_max=1 path barely changes (**34.2 -> 35.4**). The three lines of evidence converge on verify-side specialization as a real Apple optimization surface.
- Splash's public source also validates several concrete future Project 51 tactics: treat the speculative **wave** as the scheduling unit; tune verify kernels separately by row width and history bucket; reuse quantized KV/history across all rows of a verify wave; keep draft-context cost bounded independently of target context; tune on actual representative model weights/layers rather than one synthetic shape; and qualify candidates using paired alternating A/B timing plus exact-output checks.
- **Forecast effect:** this does not justify transferring Splash's 144-TG M5-Max headline or raising the headline target above 40 TG. It does justify a modest confidence expansion because the exact mechanism required by the dual-M1 thesis is now independently demonstrated in a mature Apple runtime. Project 51 40-TG planning confidence moves **~60% -> ~65%**, >=35 moves **~80% -> ~85%**, >=45 **~35% -> ~40%**, and >=50 to **~20%**. Cold-PP confidence is unchanged.

### 2026-09-19 11:04 UTC upstream Qwen4Exp Metal additions

- **NEW upstream post-Kadir Metal fusion work is now directly applicable to qwen4exp graphs.** llama.cpp commit `5b59b83f4e2101ea173d4f853a0522d9971f48c6` / PR #28948 merged at **2026-09-19 10:14:44 UTC** and adds Metal top-k MoE routing fusion, MoE weighted-reduction fusion, RMS_NORM+SCALE fusion, and SSM_CONV+SiLU fusion plus safer fusion/reorder infrastructure. The merged Metal fusion baseline explicitly contains `qwen4exp` patterns for **MUL+ADD, RMS_NORM+SCALE, SOFT_MAX+ARGSORT+GET_ROWS+SUM_ROWS+CLAMP+DIV, and SSM_CONV+UNARY**, so this is not merely transfer from unrelated architectures.
- #28948 publishes no direct Qwen3.8-Flash-Next benchmark. Related Apple measurements show the same generic patch gives **+12-16% TG** on Qwen3.5-MoE 35B on M2 Ultra/M5 Max, about **+3-5%** on dense Qwen3.5 27B, and smaller gains on DeepSeek4/Gemma depending shape. Do **not** transfer these percentages to Flash or add them to Kadir. The correct interpretation is narrower: there is now verifiable **post-2026-09-08 upstream optimization headroom in graph patterns Flash-Next actually uses**, supporting the upper end of the existing ~5-15% single-node target-only headroom estimate until a physical Flash A/B exists.
- **NEW qwen4exp HC backend support:** llama.cpp commit `59fc5a1ca3842241dd53617ae2ae030c1a015061` / PR #29000 merged at **2026-09-19 08:27:31 UTC** and adds Metal support for the qwen4exp gated `hc_pre` variant (sigmoid gate + scale) and identity `hc_post` variant. No performance numbers were posted. This improves upstream architectural coverage but is not itself speed evidence.
- **Kadir overlap remains uncertain rather than zero.** His frozen September 8 fork already carried custom qwen4exp HC/QSA/Metal work, so some conceptual overlap with today's upstream fusion campaign is possible. However, today's generic fusion infrastructure and qwen4exp fusion-baseline coverage post-date his runtime. Project 51 should benchmark **Kadir frozen -> current upstream/fusion backport** as a controlled A/B instead of assuming either full additivity or full duplication.
- **NEW runtime-regression methodology evidence:** vLLM #57680 reports Qwen3.6-35B-A3B-FP8 on one H100 dropping from **148.3 -> 41.4 TG at c=1** and **1295 -> 362 TG at c=12** between vLLM 0.26 and 0.29 despite nominally identical attention/MoE/cudagraph backends. CPU-side `aten::copy_` call count falls while mean wait per call rises **109.5 -> 563.1 us**, indicating GPU completion latency rather than extra copies. 0.29 also alternates between ~41 and ~61 TG request-by-request. This reinforces two Project 51 rules already in force: exact dependency/runtime SHA is benchmark identity, and repeated runs must preserve/report multimodal or bimodal distributions rather than hiding them behind one median.
- **Agent-history hygiene transfer:** oMLX #3758 shows a long-agent DeepSeek-V4.1 session where one stochastic reasoning loop is replayed back through `reasoning_content`, creating a self-reinforcing few-shot attractor; a 40,583-token loop ran at **99.4% MTP acceptance / 5.80 tokens per cycle** because the target itself wanted the repeated text. This is not Flash performance evidence, but Project 51 agent evaluation should cap/strip historical private reasoning and distinguish high MTP acceptance from semantic health: speculation can accelerate a pathological target trajectory perfectly.

### 2026-09-19 07:51 UTC Flash quant / Metal-MTP additions

- **Flash quant identity is now component-wise, not one whole-file BPW number.** Project 51 will record **hot compute-trunk BPW**, **PLE/ngram BPW + placement**, and **MTP BPW** separately. Whole-file BPW can be misleading because Flash carries roughly 51.2B PLE/ngram parameters that can live on SSD/offload paths. oQ5e remains the quality/certification comparator; oQ4e remains the aggressive performance comparator; the intended deployment lane is a **custom mixed quant around ~4.6-4.9 hot-trunk BPW**, with sensitive QSA/GDN/HC/router/head/MTP tensors allowed more precision.
- **AtomicChat 4.27 should not be read as a 4.27-bpw hot trunk.** Its published recipe spends roughly 6-bit-class precision on the giant PLE table and much lower precision on much of the expert trunk. Using 177B total parameters and 51.2B PLE parameters, a simple arithmetic back-out places the non-PLE remainder around the mid-3-bit range (~3.6 bpw before file-format nuances). This is an engineering estimate, not artifact-reported hot-trunk BPW.
- **Fresh custom-quant allocation evidence — nitinpanj Flash-Next V3:** a 95.5-GiB checkpoint for 64-GB Apple Silicon starts from Q4_0, upgrades output.weight to Q8_0, and splices UD-IQ4_XS into resident **attn, hc, token_embd, ssm_out, shexp** groups. Paired 40-chunk perplexity improves **5.2777 -> 4.3148 (-17.8%)**, better on **40/40** chunks, while draft acceptance improves **0.751 -> 0.817** for only **-2.7% decode speed** and +1.69 GiB disk. This strongly supports role-aware custom quantization rather than uniform bit allocation.
- On **M5 Pro 64 GB**, the same fork reports about **18.0-18.6 target-only TG**, **~27.6 TG with MTP**, **~367 PP at 4K**, and **~20.6 TG at 29K real chat context** with internal-SSD expert streaming. MTP depth 3 is reported optimal; depth 4 was slower. This is stronger-chip / different-topology transfer evidence, not an M1 target receipt.
- **NEW exact Apple Flash runtime regression:** oMLX #3755, M3 Ultra 96 GB / Flash-Next-oQ4e-mtp / MTP off / SSD n-gram offload, reports ~128K cold decode **41.3 -> 37.6 TG (-9.0%)** and warm **~41.0 -> 36.5 (-10.9%)** on dev4 versus the earlier tested build; 16K cold is **49.2 -> 45.6 (-7.4%)**. Prefill is **+3-7% faster** and model residency remains ~68 GB. Keep exact oMLX/MLX version pinning and deep-context decode A/Bs mandatory.
- **NEW Metal MTP-verify kernel evidence:** llama.cpp #29110 adds multi-column Q4_0/Q8_0 mat-vec kernels for verify rows 2..8 on M3 Ultra. On Qwen3.8-27B Q8_0 at 131K, MTP depth 2 improves **32.5 -> 44.5 TG (+37%)** with acceptance **0.836** and byte-identical output; on an 89,575-token code prompt it improves **17.06 -> 20.28 TG (+19%)** with acceptance unchanged at 0.678. It is not Flash-Next, but it is direct Apple evidence that small-row verify memory traffic can be a large removable bottleneck.
- **NEW recurrent rollback correctness evidence:** llama.cpp #29117 shows hybrid/recurrent partial rollback can silently restore the wrong snapshot after intervening single-token decode steps. Its provenance/index-shift approach makes **9/9** external rollback cells exact on lfm2moe/qwen35 where the previous path produced stale/refused states. Project 51 speculative rejection/edit-turn rollback must carry explicit state provenance and fail closed to re-prefill when the exact prior state no longer exists.
- **NEW distributed hybrid-state geometry evidence:** vLLM #57661 reports DeepSeek-V4.1-Flash NIXL P/D output corruption because transfer regions sharing a base address had different block lengths. Deduplicating by **(base_addr, block_len)** fixes the physical reproduction. Project 51 distributed state identity must include offset/stride/block length and not infer semantic identity from shared backing storage alone.
- **NEW dynamic-speculation admission evidence:** vLLM #57658 makes Hybrid Mamba admission use the scheduler's actual step-local speculative K instead of max K. Its Qwen3.5 DFlash throughput rises **414.8 -> 752.6 tok/s** at concurrency 16 and **392.2 -> 950.2** at 32 by admitting more work. Do not transfer the percentages to Flash B1; do carry the rule that B2-B4 admission must budget the **effective per-step verify width**, not a static worst-case K.
- **Metal fusion headroom remains plausible after Kadir:** DS4 #1090 archives M3 Ultra campaigns with GLM-5.3-Flash Q4 decode **+28.5-29.6%** and DeepSeek-V4.1-Flash Q4 about **+36-37%** from HC/KDA/projection fusion, sparse attention and router/shared-expert work. These are different models and historical baselines, so they do not move Project 51 targets or imply Kadir has 30% easy headroom.


### 2026-09-18 23:56 UTC interpretation correction — qwen38-mac-fast tuning depth

- Re-review of `kadirbalalan/llama.cpp` shows the recovered 23.31 TG @117,764 receipt is already a **substantially tuned single-M1 stack**, not a near-stock baseline. Its lineage includes a large Qwen4Exp Metal optimization patch, indexed sparse attention, QSA block scoring, Qwen hyperconnection kernels, direct PLE staging/reader support, and a dedicated Q8 selected-row gather/dequant path. The final runtime was explicitly frozen as an indexed-Q8 Metal fast path.
- Therefore the receipt remains strong evidence for the **single-M1 physical floor**, but should not be used to assume another large easy target-only speedup on the same Mac. Realistic remaining single-node target-only headroom is more plausibly incremental (~5-15% typical, larger only if a currently unknown bottleneck is found), while larger effective-TG gains depend on MTP acceptance/verify cost and the second Mac's ability to stay occupied through multi-row pipeline overlap.
- Numeric targets stay **40 TG @~128K / 400 cold PP**. Planning confidence is recalibrated to about **60% for 40 TG** and **70% for 400 PP**. This is an interpretation correction using already-known evidence; the external-search freshness boundary does not change.

### 2026-09-18 21:34 UTC Flash / recurrent-state additions

- **2026-09-18 post-audit qualification correction for the Kadir M1 receipt:** the frozen benchmark branch is substantially more tuned than a stock llama.cpp run. It inherits Tarruda's large Qwen4Exp Metal optimization patch (model-specific QSA block scoring, indexed sparse FA, HC reduce/combine and related graph work), includes QSA/PLE graph-input reuse, direct PLE staging, direct-reader support, a Q8 selected-row gather/dequant Metal kernel, Q8 KV, single-slot/cache-RAM-zero serving, and the packed/cached QSA path. Therefore **23.3 TG @117.8K should not be treated as a lightly tuned baseline with 20-30% obvious target-only headroom**. A reasonable remaining target-only M1 optimization allowance is closer to **~5-15% likely, ~20% stretch** on the same 4.27-bpw lane before fundamentally new speculative/distributed machinery.
- **Correctness caveat on that receipt:** the final runtime commit `535e1f69d...` has parent `43cb304d...`, whose commit message explicitly says **"WIP: packed QSA indexer V cache experiment — deterministic parity is not yet proven. Do not merge into stable."** The final Q8-fast-path commit does not remove that experiment, and the frozen `qwen4exp.cpp` automatically takes the cached-QSA path under sparse-QSA conditions. No later parity-certification commit exists in the frozen branch history. Thus the 23.3-TG result remains a real physical throughput receipt, but **not a Project-51-quality-certified semantic ruler** until the packed-QSA/cached-indexer path passes deterministic/logit parity tests.
- **The main unharvested headroom is not ordinary target decode.** Published profile explicitly keeps **MTP OFF** and n-gram speculation OFF. Although the fork contains Qwen4Exp MTP support, its MTP graph states a v1 simplification: the draft block **attends densely** and has a TODO to wire QSA for long-context draft fidelity. At ~128K this makes the shipped MTP path unsuitable as evidence for easy speculative gain. Modern sparse/draft-aware MTP, adaptive verify width/depth, final-token-aware PLE staging, and PP2 multi-row overlap are separate engineering work, not toggles the author simply forgot to enable.
- **RECOVERED OLDER EVIDENCE — strongest modern single-M1 long-context Flash receipt:** `kadirbalalan/qwen38-mac-fast`, commit `feeb3d57bf340f027f55eb56760c736cd80c4326` dated **2026-09-08**, publishes raw controlled JSON for Qwen3.8-Flash-Next on **one M1 Max 64 GB** using AtomicChat **AD-4.27bpw-Q4_K_M-M64**, Q8_0 K/V, Flash Attention, one slot, Metal indexed QSA with Q8 selected-row gather/dequant, direct PLE `--lazy-mode on-direct`, batch/ubatch 512/256, **MTP OFF**, runtime commit `535e1f69d4bdf9c9aa51619636595d155ff02ccf`. Controlled 384-token generations measure **23.80 TG / 208.84 PP at 84,984 prompt tokens**, **23.79 / 206.87 at 93,212**, **23.47 / 205.27 at 101,396**, **23.28 / 202.46 at 109,580**, and **23.31 / 203.18 at 117,764** using on-direct PLE. A 148,476-token stress run measures **20.51 TG / 152.03 PP**. This is exact target-generation hardware, exact model family, near-target quant precision and long context, with checked-in raw receipts; it is the most relevant single-M1 physical anchor currently known. It is **not** exact Q5, not dual-M1/TB4, and the machine reports ~11 GB system swap during the controlled long-context runs, so do not double the result or transfer it directly.
- The same recovered receipt shows Q8 KV is nearly free in speed at ~77K: F16 KV **24.01 TG / 209.78 PP**, Q8 KV **23.92 / 211.00**, while system-wide wired memory drops about **1.0 GiB**. This supports Q8 KV as the default long-context M1 capacity lane unless a target-topology A/B says otherwise.
- **Flash planning confidence rises, target does not:** the direct single-M1 4.27-bpw receipt removes much of the previous uncertainty about whether modern indexed-QSA/direct-PLE execution can sustain low-20s TG and ~200 PP near 128K on M1. The remaining gap is specifically Q4.27->Q5-class bandwidth/quality economics plus PP2/TB4/state/MTP overlap. After the post-audit parity caveat, durable planning confidence is moderated to about **60% for 40 TG @~128K** and **~70-75% for 400 cold PP**. The physical throughput is real, but Project 51 should not grant it full semantic-certification weight until packed-QSA parity is proven.
- **Plain MTP must not inherit EAGLE draft-KV assumptions.** vLLM #57616, on Qwen3.8-Flash-Next NVFP4 / GB10 / MTP k=3 / 262K, shows plain MTP shares target KV and has no separate draft KV group. A conservative “no draft group identified => all groups are EAGLE” fallback caused **zero prefix-cache insertions/hits**. The fix restores **6400/12778 = 50.1%** cache hits and repeat-prompt TTFT **3.6 -> 1.6 s** with MTP acceptance unchanged at 44.5%. Project 51 cache logic must model native MTP as target-state speculation unless an actual separate draft state exists; EAGLE/DFlash fallbacks cannot be applied generically to every speculative method.
- **PLE staging for verify must occur after the draft tokens are known.** vLLM #57608 uses Qwen3.8-Flash-Next NVFP4 on GB10 with disk-backed PLE and MTP k=3. Staging PLE rows in `prepare_inputs` before draft proposal omits the draft-token tail from verify inputs and drops acceptance **44.5% -> 34.6%** with visible quality regression. Computing rows at the true verify frontier inside piecewise eager segments is correct but costs about **7% decode throughput** versus FULL_DECODE_ONLY graphs. Project 51 must stage any token-indexed PLE/QSA side data from the **final verify token sequence**, not from pre-draft target inputs; draft->verify becomes an explicit host/preparation boundary when side data depends on proposed token IDs.
- **Lookahead allocation is part of recurrent-state correctness.** vLLM #57605 shows Mamba/GDN align-mode lookahead crossing a page-aligned main-model boundary can either write into a recycled stale block or displace the worker's running-state column with a null slot. On a 4-node Thor GLM-5.3-Flash cluster this caused deterministic **0% spec acceptance** after boundary-ending chunks. After next-page materialization + padding from main-model length, the full prompt-size ladder and a **22-turn / 360K-prompt-token** conversation remain coherent with mean acceptance length ~3. Project 51 recurrent-state qualification must include page-aligned chunk endings with lookahead/speculation and verify physical block-table ownership of the next state page.
- **Cross-request recurrent-state reset is a privacy/correctness gate, not merely a speed test.** llama.cpp #29092 reports Qwen3.6-35B-A3B and **Qwen3.8-27B** on HIP/gfx1151 with fused Gated DeltaNet carrying previous-request recurrent state into a reused server slot. At temperature 0, later requests can emit earlier prompts' text verbatim even after full `memory_seq_rm [0,end)`; disabling the fused GDN path clears the three-request repro on the older build. Across 29 unrelated documents the contamination accumulates into degraded output. Although this is HIP rather than Metal and not Flash-Next, the mechanism is directly relevant: Project 51 must run multi-user slot-reuse probes with disjoint synthetic vocabularies and assert zero cross-request state leakage after cache reset, checkpoint restore, cancellation and slot reuse.
- **oMLX dev4 has a separate MTP state/correctness regression beyond raw verify cost.** #3742 bisects Qwen3.6-35B-A3B Lightning MTP acceptance from **72.5% -> 34.7%**, tokens/cycle **2.48 -> 1.44**, and mean TG **116.7 -> 70.0** to the mlx-vlm upgrade in commit `a1663771`, while backbone/cycle stays **18.16 -> 18.47 ms** and prefill is unchanged. This signature points to draft/verify state or rollback divergence, reinforcing that acceptance is a correctness-sensitive state metric, not just a performance metric.
- **oMLX dev4 Flash loader compatibility is currently unstable.** #3748 reports `pipenetwork/Qwen3.8-Flash-Next-MLX-mixed-4_8bit` loading/running at ~20 TG on dev2 but failing to load on dev4 because mlx-vlm's generic custom-model loader expects `ModelConfig` that the qwen4_exp module does not define. This is a version-specific loader regression, not a Flash fit/performance conclusion; keep runtime-version pinning mandatory.
- **Distributed autotune cache identity is role-aware, not necessarily byte-identical.** vLLM #57635 refines the prior cache-sync rule: FlashInfer MoE cache keys include TP/EP rank, so broadcasting rank 0's identical cache file to every rank can itself deadlock because peers need rank-specific entries. In an 8xH100 field report, **19 consecutive restarts failed** until the cache directory was removed; then all ranks retuned in ~1 s and the engine became ready in ~20 s. Project 51 should require a complete, topology-stamped **per-rank/per-stage tuning-cache manifest**, with all ranks agreeing on cache epoch/schema/completeness; do **not** require byte-identical cache payloads when the tuning key legitimately includes rank or stage identity.
- **27B side lane — ternary/Hadamard remains worth watching:** mlx-serve commit `bbf652a589d8b7dc2d7e8299581003c14a1bf229` reports Prism Ternary-Bonsai-2-27B on M4 Max with exact 2-bit verify GEMV and MTP depth 2 reaching **73.5 TG** vs 67.9 on the earlier bf16 build, with **271 PP vs 255** on the 512/1K/2K probe set. This is M4/2-bit/short-context transfer evidence, not an M1 27B target receipt, but it strengthens the case for a separate extreme-compression verifier lane.

### 2026-09-18 16:27 UTC runtime / distributed-state additions

- **Shape-aware kernel tuning must execute against runtime shape, not a trace-time dummy shape.** vLLM #57586 shows batch-invariant persistent matmul configs keyed by an M bucket being frozen during `torch.compile` tracing at the dummy compile-time M. On RTX PRO 6000 / SM120, this made the supposedly tuned path **3-6x slower per GEMM** at small decode M. Switching batch-invariant mode to breakable CUDA graphs lets config selection happen at capture time with the real M and reduces decode-heavy latency from **1.4305 -> 0.5211 s (Qwen3-1.7B)**, **2.3578 -> 0.9797 s (4B)**, and **3.4567 -> 1.5818 s (8B)**, leaving only ~4-7% batch-invariance overhead versus BI=0 for the larger two decode cases. This is Blackwell/Qwen3 transfer evidence, not Flash/M1 evidence. Durable rule: any auto-tuned or shape-bucketed kernel path must prove the dispatch decision is made from the **runtime-effective M/N/K**, not frozen during tracing/compilation.
- **Distributed autotune state must be synchronized before any collective-dependent tuning path.** vLLM #57579 documents FlashInfer multi-rank hangs when rank 0 has an autotune cache hit while peers miss and enter tuning collectives. The proposed fix forces all ranks to load the same persisted payload (accepting both FlashInfer/vLLM filenames) or all miss together after clearing rank-local hits. No physical multi-GPU validation was posted by cutoff, so this is a mechanism/correctness rule rather than performance evidence. Project 51 dual-Mac tuning must persist a topology-stamped tuning-cache manifest before a distributed run; rank-local warm caches may not silently select different branches. Cache **schema/epoch/completeness** must agree across ranks, while payload hashes may legitimately differ when keys are rank/stage-specific.
- **A preempted recurrent-state producer must not publish an uncomputed checkpoint.** vLLM #57580 reproduces a Mamba align-mode scheduler case where priority preemption withdraws a request after only **32 computed tokens**, yet a later consumer acquires a **48-token checkpoint** because eager hash registration survives the same-step withdrawal. FCFS control computes the full 48 tokens and is valid. This is CPU scheduler metadata evidence, not model-output corruption proof, but it directly reinforces Project 51's recurrent/GDN state rule: publication/visibility of a recurrent checkpoint must be fenced to confirmed execution completion, and successful refcount/allocation is not proof that state was computed.
- **Compute-buffer reserve and speculative/draft reserve are separate memory identities.** llama.cpp #29086 (closed draft) reports a context-reserve knob freeing about **6.5 GiB** with only ~**1.5% throughput** improvement on its development model by reserving compute buffers below full context and growing later. Critically, applying the same reduced reserve to the speculative-draft context cut decode from **26.8 -> 11.9 TG**; the PR therefore deliberately kept the draft context fully reserved. Project 51 fit tuning must price target and verifier/draft reserve independently: reclaiming apparently idle reserve from the speculative side can destroy decode even when target-only execution looks neutral.

### 2026-09-18 15:03 UTC Flash/runtime additions

- **DS4 M1 throughput correction supersedes the earlier chunk-size regression claim.** A new #1056 M1 Max 64 GB re-run against current branch `04c0867` found that upstream `ds4_engine_generate_argmax` ignored the CLI `--prefill-chunk 128` for Qwen4 unless `DS4_QWEN4_PREFILL_CHUNK` was also set; the previous base-vs-PR comparison was therefore actually **8192 vs 128**, not equal-chunk A/B. With both arms explicitly pinned to the same effective chunk, chunk128 prefill is **127.5 -> 136.6 PP (+7%)**, not a ~52% regression. Durable rule: benchmark receipts must record the **effective runtime-resolved setting**, not merely the CLI argument requested.
- **Corrected exact M1 Max 64 GB Q2 resident A/B:** base `8db1d1d` -> PR `04c0867`, context 16K, chunk2048, 4-observation ABBA/BAAB cells. At 5,760 tokens ordinary prefill/decode is **274.4 -> 288.0 PP (+5%) / 24.96 -> 28.57 TG (+14%)**; MTP decode **27.24 -> 31.75 TG (+17%)** while MTP prefill is **273.5 -> 259.0 (-5.3%)**. At 17,408 tokens ordinary **271.4 -> 285.0 PP (+5%) / 23.39 -> 26.80 TG (+15%)**; MTP decode **24.76 -> 28.41 (+15%)** with MTP prefill **272.6 -> 265.9 (-2.5%)**. Decode ranges did not overlap in these cells. This materially strengthens the modern M1 low-bit runtime anchor but remains Q2 / medium-context transfer evidence, not Q5 @128K proof.
- **Chunk arithmetic remains a correctness issue even though the throughput regression was measurement error.** In the corrected #1056 study, unchunked PR and main agree bit-for-bit, but chunked prefill still differs from the unchunked reference. At 5,760 tokens the PR's chunk128 and chunk2048 results are identical to each other and each sits **0.424518 max-logit** from the unchunked reference; main differs **0.594551 at chunk2048** and **1.132671 at chunk128**. Thus the phase-dispatch fix makes chunked execution self-consistent and closer to unchunked, but a residual chunk-boundary numerical discrepancy remains open.
- **Current oMLX dev4 Flash memory regression needs version pinning.** oMLX #3738 reports M4 Max 64 GB / 0.7.0.dev4 with Qwen3.8-Flash-Next-oQ4e, 25% resident experts, MoE SSD offload and n-gram SSD offload exceeding the process guard during only a 4,096-token prefill inside a 16K context benchmark: **53.9 GB usage vs 53.2 GB hard watermark**, with model eviction. The reporter says the same behavior occurs with a GBP-DE oQ5e artifact and did not occur in dev2 (dev2 was slow). No root cause or fix exists at cutoff. Treat this as a **runtime-version regression**, not evidence that Q5/64GB is intrinsically unfit.
- **oMLX dev4 also has a 27B MTP regression report.** #3737 on M4 Max 64 GB / Qwen3.8-27B-4bit reports VLM MTP TG at 1K/4K/16K changing from **44.2/41.2/42.9 on dev1 -> 35.4/32.4/25.4 on dev4**, while acceptance/tokens-per-round remain essentially unchanged. At 16K, ANE prefill banks were released, PP fell **302 -> 239**, and one unload left ~16.45 GB active until restart. This is exact runtime-regression evidence, not a hardware target change; pin runtime SHA/version in every 27B receipt and record fast-path/bank residency.
- **Auto-calibration itself needs stability qualification.** vLLM #57569's opt-in DMA/Triton KV-load calibration produced unstable crossover picks on GB10: repeated identical 16/32/64 KiB tests selected widely different `min_n` values (e.g. 16 KiB selecting 16 through 256) because Triton medians varied by up to ~6x while DMA stayed within ~2%. Project 51 auto-tuning should require a margin/hysteresis or repeated-consensus decision and persist raw measurement spread; a one-shot threshold learner can make the system less deterministic.
- **Sparse-prefill workspace must be included before cache sizing.** vLLM #57575 identifies GLM sparse-prefill temporaries allocated after startup attention profiling: roughly **288 MiB padded query + 256 MiB output + 128 MiB compact output** for a 4096-token case. The draft fix reserves them before KV sizing but had no GPU validation by cutoff. This strengthens the existing rule that fit certification includes representative sparse-prefill transient/workspace geometry, not only model/KV residency.

### 2026-09-18 13:32 UTC Flash/runtime additions

- **RECOVERED target-quant / same-generation Apple capacity anchor:** a September 7 llama.cpp receipt for Qwen3.8-Flash-Next **Q5_K_M** on an **M1 Ultra 128 GiB** (Metal, MTP depth 2, F16 KV at native 262K, one slot, batch 512 / ubatch 128, temp 0, prompt cache off) measured **176.4 PP / 27.7 TG at 2K**, **175.8 / 31.8 at 8K**, and **100.7 / 12.3 at 261,888 input tokens**. The full-context run recovered 3/3 checkpoint codes, reported 95.5 GiB peak system wired memory, and no swap growth. The source itself labels these figures **historical Q5 performance**. Treat this primarily as a **fit/correctness/capacity receipt**, not a tuned performance anchor: the benchmark used an older llama.cpp path, shallow MTP depth 2, F16 KV, one slot, batch 512 / ubatch 128, no prompt cache, vision loaded, and the deep-context run used an external SSD with only 23 generated tokens. It does not document the modern gathered-QSA / HC-GDN / adaptive-MTP / tuned prefill stack we are targeting.
- **Do not use the historical M1 Ultra Q5 receipt as a tuned-speed counterweight.** It still proves that the target quant fits and functions at native context on M1-generation Apple silicon, but its runtime/recipe is too baseline-oriented to lower the modern dual-M1 forecast by itself. The 40@128K thesis must still be justified from modern gathered/selected QSA, GDN/HC kernels, MTP verification economics, stage-local state and PP2 overlap—not from aggregate bandwidth arithmetic alone.
- **NEW chunk-invariance correctness evidence:** DS4 #1056 commit/comment `2d6a207` separates prefill projection policy from decode/batch policy. On M1 Max 32 GiB Q2 SSD-streaming, prior optimized paths produced max logit drift versus the reference of up to **0.4873 after prefill and 1.3767 during decode**. After phase-correct dispatch, measured prefill max error is about **1-2e-6** and worst 16-step decode error **3.2e-4 to 8.3e-4** across five fixtures; **85 frontiers / 21,107,200 logit pairs** were checked. For the 5,760-token fixture, chunk 128 and chunk 2048 become bit-identical across all 17 measured frontiers. Project 51 must test chunk-size invariance at logit/state level, not final text only.
- **NEW M5 prefill-fusion receipt:** mlx-serve #438 post-merge measurements on M5 Max 128 GB / Flash-Next mixed-4/8, MTP/PLD off, prefix cache off, prefill chunk 8192: HC+GDN fusions measure **1488 -> 1618 PP (+8.7%) at ~16.4K** and **1628 -> 1850 (+13.6%) at ~32.8K**. Fusion-ON stays at **1873 PP around 65.5K** and **1858 PP around 131K**; decode remains 51-55 TG in both arms. #460 records a further combined, non-isolated 64,947-token prefill change **2163.9 -> 2323.4 PP** for several still-unseparated paths. This strengthens long-context prefill architecture headroom but is stronger-chip/non-Q5 transfer evidence.
- **NEW async chunked-prefill correctness gate:** vLLM #57562 shows a Qwen3.6 hybrid GDN model with async scheduling returning sampled tokens while a request is still mid-prefill under concurrent multi-chunk traffic. In a 12-request load there were **44 placeholder underflows**; ~143K prompts produced ~14 occurrences, ~42K produced 4-5, ~9K produced 1, and single-chunk prompts produced 0. Prefix-cache disable does not fix it; disabling async scheduling completes **24/24** with no underflow and reported throughput cost below the test's noise floor. Project 51 must assert that incomplete prefill rows cannot emit/commit decode tokens under mixed-length concurrency, even with speculation disabled.
- **NEW memory-guard distinction:** oMLX #3732 fixes a path where a moving dynamic memory ceiling could abort concurrent long prefills while several GiB of MLX Metal buffers were still reclaimable. Emergency abort uses the stable physical/Metal cap; dynamic ceiling remains an admission/pressure signal, and soft pressure requests pooled-buffer reclamation first. No live large-model A/B exists yet, so this is a correctness/lifecycle rule rather than performance evidence.
- **Backend-specific overlap thresholds remain hardware identity.** DS4 #1083 on DGX Spark/DeepSeek V4.1 Q2 SSD streaming overlaps resident expert compute with miss reads and reports repeated **~6.9-8.0% decode gains vs current base** (older comparisons 6.5-12.3%), byte-identical output. A Metal-inspired threshold reduced the CUDA gain to ~4%, demonstrating that overlap admission thresholds must be backend-measured rather than copied across Metal/CUDA. This is transfer evidence only for Flash's offload scheduler.

### 2026-09-18 09:21 UTC Flash/runtime additions

- **Exact M1 Max 64 GB DS4 Q2 calibration strengthened.** DS4 #1068 records `Qwen3.8-Flash-Next-Q2.gguf` on an M1 Max 64 GB, Metal, 41.72 GiB resident with n-grams disk-only. Main at `8db1d1d` measures roughly **24.15-24.46 TG** from 2K through 16K and **~275 PP**, with an ordinary 32,113-token prompt at **271.94 PP / 22.76 TG**. Built-in MTP reaches **33.19 TG** on highly predictable output and **28.91 TG** on prose. This remains Q2, not the canonical Q5 lane.
- A later corrected #1056/#1068 M1 Max 64 GB resident A/B supersedes the first comment: with the effective prefill chunk pinned identically, 5,760-token ordinary decode is **24.96 -> 28.57 TG** and MTP **27.24 -> 31.75 TG**; at 17,408 ordinary **23.39 -> 26.80** and MTP **24.76 -> 28.41**. Ordinary prefill improves about **+5%** at both real-prompt cells. This strengthens M1-generation headroom but remains Q2/medium-context transfer evidence.
- **SUPERSEDED measurement:** the earlier apparent resident-prefill regression at chunk128 (**282 -> 136 PP**) was later traced to a benchmark configuration mismatch: base ignored the CLI chunk flag and actually used 8192 while the PR used 128. With effective chunk128 pinned in both arms, the PR is faster (**127.5 -> 136.6 PP**). Chunk width still matters to absolute throughput and numerical state, so it remains benchmark identity, but this specific regression claim is retracted.
- **PLE offload should use split-phase async start/finalize when possible.** vLLM #57497 on one MI300X with Qwen3.8-Flash-Next-FP8 keeps the ~51 GiB PLE table in pinned host memory, reports bit-identical top-8 logprobs versus device-resident PLE, exact needles at 105K and 209K, and cuts 16K TTFT from **3.5 s synchronous -> 1.9 s async** while decode remains ~**77-84 TG**. This is non-Apple evidence, but strongly supports launching the next PLE gather early and joining only at consumption.
- **Sparse-table offload can be capacity-positive without a decode tax when prefetch fully hides it.** vLLM #57491 moves DeepSeek-V4.1 Engram tables off MI355X VRAM. TP4 KV capacity rises **4.325M -> 6.195M tokens (+43.2%)** while 4096-in/512-out C8 serving stays statistically flat at ~**620.6 output tok/s** and mean TPOT ~**11.35 ms**. This is DeepSeek/ROCm transfer evidence, not a Flash target receipt.
- **Scheduler admission latency is separate from model PP.** oMLX #3726 fixed a case where an already-cache-hit classifier request with only 1,161 tokens left to prefill waited about 50 s behind decode/chunked-prefill debt. In a Qwen3.5 9B controlled test, first-token latency changed **8.86 -> 0.73 s** with Lightning MTP off and **7.28 -> 1.16 s** with it. Project 51 interactive qualification must record queue/admission-to-first-prefill delay separately from PP and TTFT.
- **Cross-request determinism must be tested even with prefix caching disabled.** vLLM #57493 shows ROCm paged attention on gfx1151 returning four distinct decode-step logprobs and two greedy completions for the same probe after varying filler requests, with max_num_seqs=1, eager mode and prefix cache off; Triton attention is 20/20 identical. Project 51 must run fixed greedy/logprob probes after variable filler traffic and after allocator/cache churn to detect stale scratch or hidden kernel state, not only explicit prefix-cache corruption.

### 2026-09-18 recovered exact M1 long-context Flash anchor

- **Single M1 Max 64 GB / llama.cpp Metal / Flash-Next low-bit physical receipt:** a community PLE-last GGUF repack of the full model reports Q2_K_XL at about **21 tok/s decode and ~200 tok/s prefill**, with **128K context at the same ~21 tok/s decode rate**; a separate MTP sidecar reaches about **24 tok/s on code**. The ~27 GiB PLE/n-gram table stays mmap/SSD-backed and wired use is reported around **44-48 GB**. This is exact M1-generation hardware and exact model family, but **not the canonical Q5 target lane**: Q2/IQ1 weight precision materially changes bandwidth/quality economics. Treat it as a silicon/runtime/offload anchor, not a direct Q5 forecast.
- The same source's small quality checks (GSM8K 40 items, HumanEval 20 items, perplexity) are useful smoke evidence only and do not promote Q2/IQ1 into the production quality lane.
- **Nominal quant label is insufficient topology identity.** Public M5 Max oQ5e artifacts span materially different long-context outcomes (for example ~25.8 TG at 131K on one oQ5e card versus the previously recorded 47.3 TG at 128K on another). Record artifact/revision, sensitivity/imatrix provenance, oMLX/runtime version, MTP state, KV quant, PLE/offload policy, sampling/thinking state, and fast-path eligibility before comparing “Q5” numbers.
- **Sparse-cache physical stride is semantic state.** vLLM #57477 showed a GLM sparse-indexer tail seed writing with a dense stride into a padded shared pool, silently corrupting unrelated prefix-cached indexer pages. Project 51 cache qualification must assert logical block id -> physical stride/offset mapping and verify that unrelated requests cannot mutate hot cached-prefix pages.

### 2026-09-18 durable Flash lane / runtime corrections

- **Canonical Flash quant identity is Q5-class / eventual ~5.x BPW.** Do not describe Q6/Q8 as the preferred Flash-Next lane. oQ4e is a speed/quality comparator; Q6/Q8 remains relevant only where separately named (for example smaller 27B lanes/verifier work).
- Recovered exact stronger-Apple target-lane receipt: M5 Max 128 GB / oMLX 0.7.0.dev2 / Qwen3.8-Flash-Next-Uncensored-oQ5e, MTP/DFlash/spec-prefill/ANE/TurboQuant disabled, measured **47.3 TG / 1,203 PP at 128K** and **47.4 TG / 1,236 PP at 200K**. This raises architecture confidence but is not dual-M1/TB4 evidence.
- A transient optimized-path exception must not become a silent process-lifetime performance mode. oMLX commit `9052b3952d1af3258fe85939b4fefbcc6c6c3e28` fixed a Qwen4 hyper-connection path where one exception permanently disabled fused optimization for every later Qwen4 call in the process. Long-session qualification must record optimization eligibility/fallback state and verify recovery after a one-shot injected failure.
- Shared MTP verify must keep row-local boundary work row-local. oMLX #3724 showed that a one-row paged-boundary forward on the whole batch cache could broadcast a KV write across rows and collapse GDN state. Boundary emits/rollback/replay that are semantically per-row must use extracted private row state and explicit merge-back; cache padding identity must be refreshed after ragged finalize when the model caches metadata by array identity.

## Long-context QSA evidence

### llama.cpp #28213 — gathered selected-K/V decode

Source: https://github.com/ggml-org/llama.cpp/pull/28213

Dual A6000, IQ4_XS, q8 KV, temp 0:

- 31K: 36.5 -> 38.5 tok/s (+6%)
- 62K: 26.5 -> 31.6 tok/s (+19%)
- 130K: 15.7 -> 23.6 tok/s (+50%)

At 130K it also removes roughly 17 MB of attention-mask upload per token. Not Apple
evidence, but strong architecture evidence that selected-KV gather is the correct long-context
shape.

### oMLX #3320 — direct-QSA wide-MTP evidence is under requalification

Source: https://github.com/jundot/omlx/pull/3320

A later low-margin workload exposed a parity failure in the prior fast wide-verifier evidence.
The PR remains draft until exact 10K-220K output-hash/cache-state/selector/prefill/decode gates
are refreshed. Preserve the architecture signal, but do not overweight its most aggressive
throughput numbers until requalified.

### oMLX #3355 + #3351 — merged long-context gathered-prefill serving stack

Sources:
- https://github.com/jundot/omlx/pull/3355
- https://github.com/jundot/omlx/pull/3351

#3355 preserves gathered text prefill through mRoPE rebinds. Physical M3 Ultra evidence:

- 19,992 uncached tokens: 892.56 tok/s
- 219,994 uncached tokens: 885.27 tok/s overall
- pure-model windows: 944.69 tok/s at 0-8K -> 851.68 at 213-220K
- exact cached repeat: 19,991/19,992 tokens reused, 0.15 s model TTFT, identical output hash

#3351 fixes gathered-QSA memory admission. A real 233,472-token cached prefix + 5,244-token
continuation had been falsely rejected because a stale dense transient predicted 90.45 GB.
Representative Q=4096 / KV=233,472 gathered static pricing is ~4.04 GB versus 46.41 GB dense,
while image paths remain dense and recurrent fixed state is still charged.

Durable conclusion: long-agent continuation/prefill robustness has improved materially, but
this does not directly raise M1 decode forecasts.

## Flash-Next continuous batching — corrected current state

### MERGED foundation #3246 — mixed-length continuous batching works

Source: https://github.com/jundot/omlx/pull/3246

Merged 2026-08-29. It fixed the actual qwen4_exp continuous-batching join chain:

- honor model-owned `to_batch()` for warm QSA singleton joins;
- aligned scalar `past_len` for ragged QSA batches;
- skip singleton MTP fold on mid-cycle joins;
- slice BatchQSAKVCache indexer arrays during trim.

Physical M3 Ultra validation ran a 14K request decoding 500 tokens while four short requests
joined mid-flight and completed. Residual corruption/recovery events were eliminated, with
reported join latency dropping from up to ~13 s to ~2 s.

### CORRECTION — #3368 was superseded, not a new prerequisite

Source: https://github.com/jundot/omlx/pull/3368

The maintainer closed it without merge because #3246 already handled the production ragged
QSA offset/indexer path. The proposed tests passed unchanged on main because they exercised a
local mask copy rather than the production method. Do not cite #3368 as evidence that current
main lacked fundamental per-row QSA safety.

### MERGED #3369 — remaining BatchQSAKVCache join hardening

Source: https://github.com/jundot/omlx/pull/3369

Merged 2026-09-02 as `2246290a1000ef50317151868b20537dd7e0e4c2`. It promotes mixed text/MRoPE
position ranks correctly and separates actual indexer length from KV offset during joins.

### OPEN #3334 — compiled multi-row decode reduces host dispatch, not yet E2E

Source: https://github.com/jundot/omlx/pull/3334

M3 Ultra / Qwen3.8-Flash-Next oQ4e, B4:

- host dispatch 8.8 -> 2.0 ms (-77%)
- pure decode step 54.5 -> 44.4 ms (-18%)
- bit-exact controlled path at 2K and 16K

Repeated HTTP B1/B2/B4/B8 A/Bs were only 0.93-1.02x versus control, so the PR explicitly
makes no E2E speedup claim. Compiled batching remains a credible host-overhead seam, not a
forecasted multiplier.

### RECOVERED #3265 — batched depth-1 MTP is silicon/economics sensitive

Source: https://github.com/jundot/omlx/pull/3265

M3 Ultra report:

- batched acceptance ~56% vs ~61% single-stream
- four concurrent requests roughly +70-90% aggregate vs plain batching in the reported setup

Independent M1 Ultra result, directly relevant to M1-generation economics:

- B8, 580 cycles
- acceptance 52.4%, zero fallbacks
- batched MTP 38.50 / 36.03 tok/s
- plain-batched baseline 57.09 tok/s
- draft-head work ~12,226 ms vs verifier ~10,196 ms

The draft head cost approximately as much as verification, so MTP was net-negative despite
reasonable acceptance. Do not make MTP mandatory under concurrency on M1 Max.

### NEW CAUTION #3370 — temp>0 may collapse current Lightning-MTP acceptance

Source: https://github.com/jundot/omlx/issues/3370

Unconfirmed user report on M3 Ultra / Qwen3.8-Flash-Next-oQ8-MTP:

- temp=0: 295/295 accepted, 3.88 tok/cycle, ~70.7 tok/s
- temp=0.3: 0/387 accepted, 1.01 tok/cycle, ~21 tok/s
- temp=0.7: 0/311 accepted, 1.01 tok/cycle, ~21 tok/s

The reporter suspects exact-match/greedy-only acceptance rather than proper stochastic
rejection sampling, but there is no maintainer confirmation. Treat as a benchmark requirement:
measure temp=0 and the actual agent sampling configuration separately.

## SSD-backed PLE evidence

### NEW #3372 — batch sharded PLE embedding gather

Source: https://github.com/jundot/omlx/pull/3372

The old SSD-backed PLE path called `.tolist()` on IDs and then performed per-ID shard scans,
forcing a GPU/host synchronization and serializing many tiny mmap faults. The new path buckets
IDs by shard, warms them with threaded pread, dequantizes once, and keeps a bounded hot-row LRU.

M5 Max 128 GB, 92K warm prefix, 600 generated tokens, paired/interleaved:

- 35.42 -> 37.32 tok/s
- +1.90 tok/s / +5.4%
- reported 95% CI [+0.13, +3.78] tok/s

Do not transfer the M5 percentage directly to M1. The portable lesson is that if M1 requires
SSD-backed PLE, host readback + row-at-a-time shard faults should be removed before distributed
tuning.

## Distributed concurrency evidence

### oMLX Cluster v2 #3118 — stronger-hardware architecture calibration

Source: https://github.com/jundot/omlx/pull/3118

Physical pair: M3 Ultra 256 GB + M5 Max 128 GB / TB5 JACCL-RDMA, ~6.1-6.5 GB/s and
27-31 us. Absolute numbers are not transferrable to M1/TB4.

DeepSeek-V4 TP2 evidence:

- cold prefill ~732.49 tok/s @30K, ~684.66 @100K
- non-MTP B1 decode ~29-31 tok/s
- non-MTP aggregate B1/B2/B4 ~31.22 / 47.35 / 75.22 tok/s
- fixed-depth-5 high-acceptance MTP ~79.8-80.6 tok/s raw

Most transferable result: until true N x M speculative verification exists, the final policy
caps the MTP lane to one and arbitrates concurrent work around it. Cached B1/B2/B4 aggregate
wall rates are ~75.1 / 75.2 / 73.1 tok/s. The PR explicitly calls this serialized throughput
arbitration, not simultaneous batched-MTP scaling.

Qwen3.8-27B Phase-split evidence in the same branch:

- 9,410-token cold prefill compute ~991.36 tok/s
- decode ~29.59 tok/s
- cache handoff 7.34 GB/s
- exact-prefix wall 12.31 s -> 1.40 s
- B4 queued throughput ~1.29x sequential stage time

Single-node donor-head Lightning MTP works, but Qwen TP2 MTP physically stalled at the first
`return_hidden`/rollback graph and was reverted/fail-closed. Distributed target execution and
distributed speculative lifecycle are separate qualification problems.

### DS4 #861 — distributed batched-serving L0

Source: https://github.com/antirez/ds4/pull/861

Known Strix-Halo topology: layer-split pipeline ~222 tok/s average prefill / 260 peak and
13.6 tok/s decode, while TP is link/RTT-heavy. Current distributed multi-session serving
shares a worker registry and multiplexes session/request IDs, but decode remains serialized and
coalescing/mixed-prefill are disabled until row-batched spans land.

## M1 Max 27B ordinary-batching feasibility anchors

Recovered oMLX benchmark records show useful but configuration-sensitive M1 Max target-batch
headroom. Example B1/B2/B4 rows:

- 18.9 / 22.0 / 44.9 tok/s
- 18.1 / 31.0 / 63.8 tok/s
- 16.2 / 26.4 / 45.1 tok/s
- 15.5 / 31.9 / 61.7 tok/s

Another M1 Max 64 GB record showed only ~19.0 / 22.3 / 23.7. Durable conclusion: ordinary
multi-row execution can scale significantly on M1 Max, but the multiplier is runtime/model/
configuration sensitive. These 27B records are not direct Flash-Next proof.

## Qwen3.8-27B external exact frontier

Layr challenge remains unchanged as of this consolidation:

- best score `3.7291100105909`
- #1481 newest visible submission
- no newer promoted exact result

No external result changes P69B13 selection.

## Current dual-M1 Flash-Next planning ladder

These are engineering planning probabilities, not statistical confidence intervals. Assumptions:
mature 2x M1 Max 64 GB / TB4, short-to-medium B1 coding/agent workload, best single-node
kernels first, recurrent state kept local, and PP overlap used where it actually pays.

### B1 short/medium context — unchanged

| Mature B1 target | Confidence |
|---|---:|
| >=30 tok/s | ~90% |
| >=35 tok/s | ~75-80% |
| >=40 tok/s | ~55-60% |
| >=45 tok/s | ~30-35% |
| >=50 tok/s | ~15% |

### B1 around 128K — unchanged

| Mature B1 target | Confidence |
|---|---:|
| >=20 tok/s | ~85% |
| >=25 tok/s | ~65% |
| >=30 tok/s | ~40% |
| >=35 tok/s | ~20% |

### Mature B2-B4 aggregate — unchanged from midnight trim

| Aggregate target | Confidence |
|---|---:|
| >=50 tok/s | ~85% |
| >=60 tok/s | ~70-75% |
| >=70 tok/s | ~50-55% |
| >=80 tok/s | ~30-35% |
| >=90 tok/s | ~15% |

**Rationale correction:** plain Flash-Next continuous-batching correctness is stronger than the
midnight note stated because #3246 had already landed and #3369 has now merged. We retain the
aggregate trim because the direct M1-generation batched-MTP result remains negative, #3334 has
no E2E gain yet, and there is still no direct M1-Max Flash-Next B2/B4 throughput receipt.

Concurrency remains a scheduler/topology optimization, not an automatic MTP multiplier.

## Current topology / serving decision

- **PP2 remains primary** for the dual-M1 Flash-Next experiment.
- **TP2 remains a falsification/control benchmark.**
- Prove single-M1 and PP2 target-only correctness/performance first.
- Benchmark B2/B4 plain target batching separately from MTP.
- Under load, choose the best measured policy among:
  1. plain multi-row target batching;
  2. singleton profitable MTP lane plus queued/arbitrated independent work;
  3. batched depth-1 MTP;
  4. context/acceptance/sampling-driven dynamic MTP disable.

Do not assume "MTP everywhere" is optimal on M1 Max.

## Bring-up invariants / highest-value missing measurements

- internal NVMe for long-lived model/vocab mappings
- explicit TB4 TSO check
- background-memory audit
- deep-context needle/correctness before speed
- single-M1 target-only + MTP baselines first
- MTP at temp=0 **and** intended agent sampling
- current-main single-M1 B2/B4 plain batching
- SSD-PLE gather A/B if PLE is offloaded
- PP2 target-only before PP2+MTP
- B1/B2/B4/B6 ladder
- stage-local recurrent/GDN rollback state
- separate resident-session count from active decode
- record acceptance, committed tokens/cycle, stage idle %, and actual TB4 bytes/round

Highest-value missing measurements:

1. exact Flash-Next 2x M1 Max/TB4 target-only B1 TG;
2. exact Flash-Next 2x M1 Max/TB4 MTP B1 TG;
3. single-M1 Flash-Next B2/B4 plain batching on current main after #3246/#3369/#3355;
4. M1 Max plain batching vs singleton-MTP-lane vs batched-depth-1 MTP;
5. M1 Max MTP temp=0 vs realistic agent sampling acceptance/economics;
6. PP2 B2/B4 aggregate with stage-idle % and actual TB4 traffic.


### 2026-09-23 07:55 UTC xhigh quant / PP2 / verifier-economics consolidation

- **Production distribution is now xhigh-specific.** P51 no longer spends bandwidth solely to preserve medium reasoning. The production quant objective is the minimum Apple execution cost that remains source-like at xhigh across hard reasoning, coding, tool use, long-context retrieval and multi-turn agent trajectories. Medium/thinking-off remain diagnostic cross-tests for calibration-domain specialization, not production admission requirements.
- **Current quant search hypothesis:** start near ~3.5 average transformer BPW and test approximately 3.0/3.2/3.4/3.6 heterogeneous arms. The current likely source-like xhigh frontier is estimated around **3.3-3.6 average BPW**; this is an engineering hypothesis, not AA certification. Preserve QSA/indexer, recurrent/GDN-sensitive tensors, norms, router/shared experts, output/head and MTP-sensitive paths; compress routed expert mass most aggressively.
- **SiliconSpecies Swift/Splash:** reverse-engineered Splash packaging is operational and exposes a high-leverage norm-storage semantic (most BF16 norms use gamma+1, GDN norm excepted). The saturated 95/95 quality suite is a catastrophic-conversion guard, not source-intelligence certification. Keep real-model greedy/logit/agent parity above isolated kernel tests.
- **EXL3:** current converter/optimizer supports heterogeneous per-tensor recipes, HQ promotion and separate head/MTP/ngram precision. Treat trellis/KLD machinery as an allocation/runtime challenger, not proof that nominal EXL3 BPW maps directly to agent intelligence. PonyExl3 proves Metal execution viability but does not currently replace Apple7 production paths.
- **oMLX #3520 merged gathered-QSA:** removes full-cache transpose/copy from small-row decode/verify gathers. M5 Max reports +18% at ~134K and +28% at ~229K serial decode, +25%/+36% under adaptive MTP. Use stored-layout gather for small verify/decode widths and a width/context-sensitive alternate path for larger prefill widths. Do not transfer percentages to M1.
- **oMLX #3374 verify economics:** measured Flash-Next depth-5 verify cost on M3 Ultra is ~2.3x a target forward: +0.5x GDN sequential recurrence, +0.6x MoE expert union, +0.2x QSA indexer. Proposed MoE union dedup + chunked/TreeWY-style GDN verify target ~1.5x; 2.3x is measured, 1.5x is a hypothesis. This is now the central mechanism behind the ~40-TG thesis.
- **SGLang #39393 PP2:** Qwen4-Exp / Flash-Next PP2 is demonstrated across two physical nodes with temperature-0 correctness and production-like replay. The mHC boundary carries the wide hidden-state representation rather than a normal hidden+residual contract. PP2 feasibility is now high confidence; M1/TB4 throughput remains unmeasured.
- **SGLang #37792 expert residency:** at a 184/512-expert resident floor, ~84.3% routing mass is served locally and remote expert traffic collapses from 26 GB/token to 0.31 GB/token on the reported 24-GB GPU setup. Preserve stage-local dynamic expert residency as an architectural feature; never fetch experts across TB4.
- **flashnext-hybrid:** thin-link hybrid deployment independently shows high draft acceptance can still reduce throughput when speculative widths fragment target batches. Maximize accepted useful tokens per expensive target verification batch, not nominal acceptance. This strengthens multi-row PP2 verify scheduling.
- **oMLX #3771:** current public runtime still contains substantial verify-path regressions/fast-path misses. Instrument target/draft/verify fast-path engagement separately and treat public runtime TG as a moving implementation point, not a ceiling.
- **Qwen4:** Flash-Next remains the public architectural preview. Preserve PP2 stage ownership, external lookup placement, dynamic expert residency and heterogeneous allocation because these abstractions are more likely to transfer than whole-file quant assumptions.

**Planning effect:** retain **~70% confidence for >=40 TG @ ~128K** and the **400 cold-PP** working target. The new evidence improves architectural confidence and implementation specificity more than it changes the numeric forecast.


### 2026-09-23 10:19 UTC transport / PLE-bounds / quantized-DFlash loader update

- **NEW oMLX #3869/#3870 distributed-transport direction:** pipeline edges can be independently moved off the ordinary ring; #3870 additionally piggybacks sampled tokens and adds remote-prefill KV handoff. Current evidence is stand-in/integration correctness only, not ConnectX/vLLM hardware throughput. P51 transferable rule: stage-edge transport is per-edge state, must be preflight-verified, must fail back cleanly, and should carry control/token metadata on already-required activation messages where possible. No numeric forecast credit.
- **NEW vLLM #58325 PLE work-bounds rule:** Qwen4Exp PLE preprocessing must slice persistent workspaces to actual live token count rather than configured `max_num_batched_tokens`. The current PR is designed bit-identical but has no ROCm E2E result yet. Add actual-live-row/token bounds to every PLE/QSA/indexer profile.
- **NEW SGLang #40883 packed target-head evidence:** Qwen3.8-27B W8A16 packed `lm_head` can serve NEXTN and DFlash2 with essentially unchanged acceptance when the target quant method is used rather than requiring a dense `.weight`. Keep output/head protected, but allow an eventual Q8/W8 experimental head arm after xhigh/agent parity.
- **NEW SGLang #40884 draft-loader identity rule:** quantized DFlash2 drafts can preserve BF16-like acceptance only if module names used for quantization match checkpoint tensor names and unsupported tensor/layout mismatches fail closed instead of being silently dropped. Add a tensor-consumption/module-identity audit before finite-state and acceptance checks on Apple7 drafts.
- **RECOVERED exact-chip evidence — oMLX #3853:** on M1 Max 64 GB, automatically routing eligible Qwen3.5/3.6 FP16 B1/T1 GDN decode through the fused prework kernel improves whole-server decode ~5.8-6.2% across mixed 4/5/6-bit conversions with extensive numerical/server validation. This is same-chip / nearby-GDN evidence only; Flash-Next uses a distinct Qwen4 route, so do not transfer the percentage or raise the Flash target.
- **NEW llama.cpp #29305 quant-harness opportunity:** source-model tokens/logits can be cached once and reused to compare later conversion candidates. P51 should freeze a source-logit artifact for the quant allocation sweep, but retain the hierarchy: xhigh/agent behavioral evaluation > hard task behavior > held-out sequence behavior > KLD/logit divergence > PPL.
- **NEW negative cross-family evidence — llama.cpp #29298:** a sparse-FA prefill gate materially improves DeepSeek-V4 long-context PP (+23% at ~65K depth, +42% at ~131K) while the submitted Qwen4Exp benchmark remains ~1.00x. Do not transfer sparse-attention kernel wins across hybrid architectures without direct Qwen4Exp measurement.

**Target effect:** none. No exact dual-M1 Flash receipt and no new DASLab/xhigh quality result appeared. Keep the xhigh ~3.0-3.6 search, ~3.3-3.6 source-like frontier hypothesis, 40 TG @ ~128K / 400 cold PP, and ~70% >=40 planning confidence.


### 2026-09-23 13:53 UTC QSA restore / KV ownership / long-agent speculation update

- **DIRECT exact-family warm-restore rule — SGLang #40916:** Qwen3.8-Flash-Next host restore that reloads KV but leaves QSA compressed index keys stale shows KL ~0.39-0.87 versus a warm reference. Restoring a separately declared QSA compressed-key pool yields KL 2.9e-3/4.3e-3/5.9e-3 with matching argmax; packed-MTP acceptance is exactly 3.317 warm vs 3.317 host. QSA compressed/indexer keys are therefore mandatory durable state, not reconstructible decoration. A target-KV cache hit is invalid if the QSA sidecar is stale/missing.
- **STATE-MANIFEST architecture — SGLang #40913-#40917:** dependent KV/indexer/draft/Mamba/QSA pools should be explicitly declared with geometry/ownership and fail closed if a required pool is absent. P51 warm/sleep checkpoints should use a typed state manifest covering target KV, QSA/indexer state, recurrent/GDN state, PLE/history dependencies, draft/MTP state and PP-stage ownership.
- **KV-PP / LayerSplit transfer evidence — vLLM #58329:** layer-owned KV can materially raise cache capacity and HBM prefix-hit rate in cache-capacity-bound, ~90%-reuse workloads (supporting Ascend data: +46.65% one-node and +45.42% two-node input throughput), but cited non-pooling tests lose 2.30%-12.77%. P51 lesson: ownership bundles include KV+indexer+scales, but per-token remote KV broadcast is not a default decode strategy. Preserve stage-local state over TB4.
- **Flash FP16 path — oMLX #3873:** current draft enables FP16 PLE compute dtype and HC kernels while preserving packed oQ weights; current-main FP16 GDN/L2 verify/MTP acceptance is explicitly unfinished. Historical M2 Ultra dev2 data shows ~+38% PP and ~+13-15% decode at ~31K-62K but regresses ~4K decode; treat as motivation only. Keep M1-FP16 protected-island baseline high priority, with zero forecast credit until current-main real-model acceptance.
- **UPDATE oMLX #3869:** first MCDMA stage-edge transport is now represented in main; broader #3870 all-hop/token/remote-prefill work still lacks real ConnectX/live-vLLM hardware evidence. Message-contract confidence rises, throughput confidence does not.
- **27B long-agent speculation — EXL3 #403:** on RTX 3090 / Qwen3.8-27B EXL3 4.0 bpw at 90K-135K, native MTP holds ~69% median acceptance while a third-party DFlash2 EXL3 draft is ~41%; real-session DFlash2 and MTP decode overlap around the 40s TG with no clear DFlash2 E2E win. Keep native MTP as the 5070-Ti production baseline; DFlash2 must win the actual long prefix-cached agent workload before promotion.
- **SPEC correctness — llama.cpp #29313:** stale graph-allocation plans can alias output tensors and cut EAGLE-3 acceptance from alpha~0.53 / mean accepted length 2.10 to alpha~0.251 / 1.33. Add graph/output-liveness/capture identity to the acceptance-collapse diagnostic tree.
- **SPEC telemetry — vLLM #58340:** proposed draft tokens and actually verified draft tokens are different under adaptive verification. P51 must record proposed, verified, accepted/committed tokens, verify-width distribution and verify wall time separately.
- **Quantized draft loader convergence — vLLM #58343:** selector/head allocation must respect the draft quantization configuration and explicit ownership. GPU/model quality validation is still pending, so this adds no performance evidence beyond the already-promoted draft tensor-consumption gate.

**Target effect:** none. No exact dual-M1 Flash receipt and no new DASLab xhigh quality result appeared. Keep xhigh ~3.0-3.6 search, ~3.3-3.6 source-like frontier hypothesis, 40 TG @ ~128K / 400 cold PP, and ~70% >=40 planning confidence.


### 2026-09-23 16:30 UTC warm-cache boundary / sleep persistence / byte-budget update

- **PREFIX-TAIL checkpoint identity — vLLM #58368:** hybrid Mamba/GDN + MTP prefix reuse can match token hashes yet miss the required recurrent checkpoint boundary. A concrete 1,600-token prompt with 64-token hash blocks should reuse 1,536 tokens; saving state at 1,600 instead of the scheduler-shifted 1,536 boundary collapses reuse to zero. P51 cache identity must include logical matched length, actual resume boundary, recurrent/QSA/draft checkpoint token index, block geometry and runtime/model identity.
- **SLEEP/WAKE cache persistence — llama.cpp #29322:** current prompt-cache state can remain allocated throughout sleep and then be discarded during model reload, converting a pre-sleep 4-token warm hit into ~3.6-4.0K re-prefill after wake in the reported Qwen3.8-27B setup. P51's agent-wake acceptance must test the real post-sleep hit, not RAM residency. If a runtime cannot preserve logical cache state across unload/reload, P51 should own typed state persistence externally.
- **BYTE-BASED cache budget — llama.cpp #29324:** recurrent/hybrid cache entries have large fixed per-entry state; ~1.2K-token Qwen3.8-27B prompts grew private memory by ~640 MiB each in the reported setup, with ~27.5 GiB growth after 44 entries under an unbounded-byte cache. P51 cache eviction/capacity must account target KV, QSA/indexer, recurrent/GDN, checkpoint history, draft/MTP and metadata bytes explicitly; token count alone is not a capacity metric.
- **WATCH ONLY — SGLang #40925/#40929:** DSA-indexer and MTP KV-cache sharding work opened in-window, but both PRs currently have empty descriptions, no accuracy/performance evidence and failing CI. Track them for future state-ownership/sharding evidence; do not infer topology or target gains from titles/diff size alone.
- **Metal BF16 depthwise-conv compatibility — llama.cpp #28741:** missing f32 x bf16 mul_mv variants were merged, fixing BF16 depthwise 1D convolution on native-BF16 Metal devices. This is not M1-Max target evidence because the path is guarded by native BF16 capability. It further supports intentional FP16 protected-island compute on Apple7.
- **SECONDARY MiMo speculation evidence — oMLX #3877:** correct speculative serving requires isolated draft state, predictor-index preservation and full rollback after sliding-window cache rotation. MiMo M3-Ultra Lightning-MTP gains (+11% to +20% at 4K-32K) are non-Flash transfer only; author notes long-context token identity still varies across cache/batch conditions, so no P51 target credit.

**Target effect:** none. No new exact dual-M1 Flash receipt and no new DASLab xhigh quality result appeared. Keep xhigh ~3.0-3.6 search, ~3.3-3.6 source-like frontier hypothesis, 40 TG @ ~128K / 400 cold PP, and ~70% >=40 planning confidence.


### 2026-09-23 19:03 UTC Metal batching / PLE-system-cost / external-state-restore update

- **PROVISIONAL Metal long-context batch-risk — llama.cpp #29335:** an M3-Ultra/Qwen3.8-Flash report shows severe degradation when multiple long sequences share one Metal decode batch, while independent singleton processes scale much better. The exact ratios are not promoted because the maintainer says the custom script reports some effects incorrectly and the model is unsupported in that build. P51 nevertheless adds an explicit Apple7 B1/B2/B4/B8 long-context verifier-width benchmark and singleton-process control before PP2 multi-row overlap receives performance credit.
- **PLE microbench != system bottleneck — SGLang #40947:** a shared-host Flash PLE backend cuts gather time from ~11.2 us to ~2.2-3.6 us and removes one TP4 collective/step, yet whole-server decode is only +0.17% and the prefill-heavy workload is -0.26%. Prioritize verifier GDN/MoE, QSA/indexer geometry and PP2 occupancy ahead of PLE-collective elimination unless P51 profiling shows otherwise.
- **Exact-family external restore — vLLM #58413:** Qwen3.8-27B + MTP3 at 100K moves external adoption 0 -> 99,008 tokens by giving align-mode recurrent groups their own hash-block offload geometry. TTFT drops ~11.7-12.3 s -> 377 ms; restored and cold continuations are byte-identical and MTP acceptance remains 2.601. P51 warm state must support per-group checkpoint/chunk geometry rather than one global cache grid.
- **KV-PP concrete planning — vLLM #58428:** target layers receive explicit physical owners, draft/EAGLE state remains rank-local, logical scheduler blocks are decoupled from rank-local physical tensors, and transfer scratch is budgeted separately. PP4 unit tests report ~3.2x logical block-capacity expansion; runtime transport is not implemented, so no performance credit.
- **Progress-based liveness — vLLM #58422:** a Blackwell Qwen3.8 hybrid/MTP deployment can wedge with active requests and a 200 health endpoint while generation counters stop. P51 long-running service health must include forward/token progress and a validated restart+state-restore path, not HTTP/process health alone.
- **Weak CUDA QSA-prefill evidence — llama.cpp #29326:** enabling radix top-k for the Qwen4Exp indexer reportedly improves prompt processing ~20% through ~148K on CUDA. Keep QSA/indexer top-k as a cold-PP seam; no Apple transfer or target credit.

**Target effect:** none. No exact dual-M1 Flash receipt and no new DASLab xhigh result appeared. Keep 40 TG @ ~128K / 400 cold PP and ~70% >=40 planning confidence.


### 2026-09-23 20:42 UTC batching correction / PLE-lifetime / sparse-row-I/O update

- **CORRECTION — llama.cpp #29335 is not evidence of a generic Metal long-context batching collapse.** The reporter reran on current master with `llama-batched-bench` and closed the issue: Qwen3.8-Flash-Next Q8_0 at 32K rises **29.6 -> 38.2 -> 43.8 aggregate TG** for N=1/2/4, and corrected server-only-generation measurements are ~30.0/38.0/43.2. The prior custom script mixed decode timing with other slots' prefill work. Keep the Apple7 B1/B2/B4/B8 verifier-width qualification because exact M1/TB4 speculative multi-row scaling is still unmeasured, but do not treat #29335 as negative batching evidence.
- **Stable async PLE inputs are mandatory — vLLM #58441.** On Qwen3.8-Flash-Next/GB10, a side-stream PLE lookup reading IDs directly from graph-pool storage was nondeterministic (cold==warm **2/8**, max |Δlogprob| **1.41**); copying IDs to a persistent buffer or doing the lookup on the current stream restores **8/8, Δ=0**. P51 asynchronous PLE/QSA/sidecar work must own stable input storage through completion; transient graph/capture allocations cannot be assumed live merely because work was enqueued.
- **File-backed PLE can be viable if row pages are explicitly prefetched — vLLM #58439.** A 47.68-GiB FP8 PLE table mapped directly from safetensors on DGX Spark cuts the prior worker path's steady swap **50-53 -> 5-6 GiB** while keeping summed TTFT and c=16 decode essentially neutral/slightly better. But a cold ~30K prefill is **88 s** with one-by-one GPU page faults versus **~1.6 s** when 64 CPU threads fault the needed rows first. Treat explicit row prefetch as part of the storage design, not an optional optimization.
- **Explicit direct sparse reads gain another implementation anchor — llama.cpp #29030 / `e32c6243d72e`.** Qwen4Exp/Gemma4 lazy rows now use explicit positional reads rather than mmap demand paging; integrated GPUs auto-select lazy rows. Existing Strix-Halo PR data is 181.0->400.8 PP512, 191.7->421.1 PP2048 and 273.8->451.4 PP8192. This is cross-hardware transfer only, but strengthens the P51 requirement to benchmark explicit SSD/host sparse-row gather against demand paging on M1.
- **Speculative padding must preserve recurrent rollback semantics — vLLM #58434.** A one-token prompt tail padded to K+1 for speculation can be misclassified as prefill, causing placeholder draft tokens to be committed into GDN/KDA/Mamba recurrent state. P51 metadata must distinguish committed prompt tokens, proposed tokens and rollback-only padding; a padded tail over prior recurrent state must use a rollback-capable path.
- **Target and draft state/config are separate ownership domains — SGLang #40953/#40955/#40962.** Target-only prefill does not initialize EAGLE draft KV/proposal state; valid decode must transfer the required proposal/state identity or explicitly replay and account the cost. Adaptive target resources must also be built outside draft TP/MoE/A2A contexts. Carry this rule into PP2/MTP state ownership even though the exact EAGLE mechanism is transfer evidence.
- **Cross-family heterogeneous-precision support — DS4 #1011 fresh `57e0b93bf624`.** A Strix-Halo GLM-5.3 mixed artifact uses Q2 routed experts while retaining Q4 for the rest, including MTP. It is much slower than the all-Q2 arm but improves the reported weighted-NLL results. This supports the structural idea of compressing the routed bank hardest while protecting sensitive/nonexpert/MTP paths; it does **not** certify Flash-Next's 3.x-bpw xhigh frontier.
- **M5 wide-query FA tuning — llama.cpp #28439:** fresh tuning reports 882 selected wide-tile cases without a clear loss and 4,956/4,956 tests passing. This reinforces per-device/per-shape Metal tuning for long-context prefill; no M1 target credit.

**Target effect:** none. No new exact dual-M1 Flash receipt and no new DASLab/GSQ xhigh behavioral result appeared. Keep xhigh ~3.0-3.6 search, ~3.3-3.6 source-like frontier hypothesis, **40 TG @ ~128K / 400 cold PP**, and **~70% planning confidence for >=40 TG**.


### 2026-09-24 00:32 UTC exact-family MTP validation / per-region draft-state geometry update

- **Independent exact-family Flash validation — DS4 #1070:** a second Strix-Halo/ROCm system independently reproduces Qwen3.8-Flash-Next Q4 determinism, recovery, tool use, official continuation scores and throughput. Independent speed is **580.26 PP @8K**, **20.59 TG ordinary decode**, and **29.35 TG on the MTP coding workload** (~1.43x that target-only rate). This materially strengthens cross-hardware mechanism confidence for disk-backed n-grams + recurrent state + native MTP, but it is not an M1/128K multiplier and receives no target credit.
- **Draft transfer geometry is per-region — vLLM #58470/#58471:** an MLA target with a GQA DFlash draft cannot share one model-wide TP mapping. Main can either reject the correct geometry or make every decode rank read draft head 0, leaving final target output plausible while acceptance degrades. A separate draft mapping restores NIXL acceptance length **3.221 vs 3.253 local-prefill ground truth** (~1% difference). P51 PP/disaggregated state identity must encode each region's sharding/replication semantics; final text is insufficient to certify draft-state correctness.
- **Verifier-front sharding is real but not automatically large — SGLang #40820:** fresh real-weight B300 TP8 data shows speculative-front projection sharding from **-0.11% to +3.05%** depending on quant/concurrency. Treat verifier decomposition as a measured A/B problem rather than assigning generic distributed multipliers.
- **Deleting standalone verify launches remains worthwhile — SGLang #40961:** folding target-verify SWA writes into an existing kernel improves an 8K/1K workload **+3.31% C1, +2.55% C4, +0.68% C16**. Continue prioritizing launch/fusion removal on the P51 verifier path.
- **Apple dispatch economics are topology identity — mlx-serve #514:** M5 Ultra reports ~**3.1 us** chained-dispatch price and large HC/MoE/GDN fusion payoffs, but persistent cross-grid barriers that are cheap/correct on M5 Max become unsafe or slower on the Ultra. P51 must benchmark Apple7 directly; do not transfer megakernel/barrier assumptions between Apple topologies.
- **Metal kernel resource certification must include verify width + KV format — llama.cpp #29340:** quantized FlashAttention can exceed 32-KiB threadgroup memory at certain width/head shapes; dequant-to-F16 fallback restores safe occupancy. Promoted P51 kernels must validate real threadgroup-memory use across all verifier widths and cache formats, not only unit numerics.
- **Recurrent sidecars are first-class storage bytes — oMLX #3883:** a real 27B MTP cache had **19.36 GB of GDN sidecars vs ~9.24 GB standard KV files**, and generic offline cache observability/purge omitted them. P51 cache accounting/eviction/purge/sleep tooling must enumerate every state class explicitly.
- **Merged DFlash cross-architecture evidence — SGLang #40794:** Kimi-K3 DFlash on B300 reports **4.99 average accept length / 57% acceptance** with 95.7% GSM8K. Keep external-draft speculation as a legitimate branch; no Apple/Flash target credit.

**Target effect:** none. No exact dual-M1/TB4 Flash throughput receipt and no new DASLab/GSQ xhigh behavioral result appeared. Keep **40 TG @ ~128K / 400 cold PP**, **~70% planning confidence for >=40 TG**, and the xhigh heterogeneous search around **3.0-3.6 BPW** with a **~3.3-3.6** source-like frontier hypothesis.


### 2026-09-24 02:09 UTC Apple GDN dispatch / semantic checkpoint / merged QSA-MTP update

- **Exact-family Apple GDN fusion — mlx-serve #517:** Flash-Next non-Hadamard decode moves from three dependent GDN dispatches/layer to two, removing **612 ops/forward**. M5-Ultra plain decode improves **~87.5 -> 90.9 TG (~+3.9%)** and 16K decode improves ~78.4 -> ~81.3 TG, with byte-identical greedy output. This directly supports P51's launch/fusion strategy, but it does not touch verify and M5-Ultra economics do not transfer numerically to M1.
- **Application-directed recurrent checkpoints gain fresh production evidence — vLLM #55697/#55876:** Qwen3.5-35B/L40S in a high-reuse 1-to-N workload reports **5.9 -> 13.8 QPS (2.34x)**, TTFT **482 -> 248 ms**, and prefill work ~11.5K -> 5.36K tokens/batch with accuracy parity. The implementation stack is now on hold pending maintainer architectural approval due complexity. Use this as strong warm-prefix/agent-workload evidence, not cold-PP target credit.
- **Merged exact-family QSA/MTP path — SGLang #38876 / commit 8b5d77c2688e:** the ROCm packed sparse-QSA decode path for Qwen3.8-Flash-Next is now merged. Its older 8x-MI355X full-enablement data are **936 -> 1603 output TG** with EAGLE/MTP and **3.16 accept length** (~1.71x), plus correct 18K sparse decode under graph replay. This is a fresh merge-status update, not new benchmark evidence; no Apple numeric transfer.
- **RECOVERED older critical-path lesson — vLLM #58463:** removing ~**1 ms host metadata work/step** from fused MTP proposal leaves ITL essentially unchanged and throughput within noise on 4xGB200, because the host work is not critical-path. P51 must profile before assigning TG credit to CPU metadata deletion; dependent GPU dispatch reduction remains separately valuable on Apple.
- **oMLX #3883 fix merged:** offline recurrent/GDN sidecars now participate in cache maintenance. Keep recurrent sidecars as first-class lifecycle/accounting state.
- **WATCH ONLY — vLLM #58484:** DSpark aggregated-serving PP support is being reverted for unspecified cleanup. Insufficient evidence for a structural speculation+PP penalty; track without changing confidence.

**Target effect:** none. No exact dual-M1/TB4 Flash receipt and no new DASLab/GSQ xhigh behavioral result appeared. Keep **40 TG @ ~128K / 400 cold PP**, **~70% planning confidence for >=40 TG**, and the xhigh heterogeneous search around **3.0-3.6 BPW** with **~3.3-3.6** as the current source-like hypothesis.


### 2026-09-24 03:31 UTC Apple verify-MoE / speculative rollback / recovered quant-quality update

- **Fresh exact-family Apple verifier evidence — mlx-serve #519:** routing Flash-Next MTP verify rows through an existing fused MoE rows arm cuts whole verify-forward time **~9-13% at S=3/5/7** on M5 Ultra and reports about **+12% llmprobe MTP decode**, with single-run greedy/sampled cells +16-21%. This is directly aligned with the P51 verifier-cost thesis: tiny verify matrices need dedicated dispatch, not sorted/gather chains. No M1 numeric transfer and no target change.
- **Target-only vs verify optimization is now empirically separated — mlx-serve #517 follow-up:** the S=1 GDN fusion moves MTP cells only ~2% within spread and leaves 2K prefill unchanged; #519 is where the MTP-side gain lives. Maintain separate target-only and verifier optimization ledgers.
- **Long-reasoning rollback hazard — vLLM #58454:** fresh discussion plausibly connects speculative kpool ring overwrite to real long GLM-5.3-Flash degeneration reports. The surgical repro shows **106/128 FP8 key bytes wrong** under old sizing and exact equality after enlargement, but production patched A/B remains pending. Add pool-boundary reject/rollback cases to long-xhigh verifier certification.
- **Concrete PLE lifetime implementation — vLLM #58489 (recovered older):** produce PLE prefetch IDs directly into persistent per-layer buffers; no added copy/kernel. Use this as the preferred stable-sidecar pattern.
- **Exact-family verify PLE fusion — SGLang #40041 (recovered older):** ~**2% E2E decode** with unchanged acceptance and AIME26 95%. Another small stacked verifier win.
- **Shared-expert loader integrity — SGLang #40754 merged:** a fused loader silently dropped every shared expert while the server still ran; GSM8K returned to **97.41% vs 97.49% reference** after fixing 1,104 missing mappings. Quant/packing certification must verify protected tensor presence/counts, not just successful load.
- **Quant-fidelity evidence — Agention AP dense-27B (recovered older):** same-size AP encodes improve BF16 KLD materially at several Q3/Q4 tiers; AP IQ3_S 11.21 GiB measures **0.0568/0.0384/0.0528** KLD across held-out/web/wikitext vs GSQ-RCO 11.29 GiB **0.0594/0.0432/0.0665**. This supports deeper 3.x search and tail-KLD screening but is not behavioral/xhigh certification and is not Flash-Next.
- **Behavioral token-efficiency evidence — ThinkingCap dense-27B (recovered older):** xhigh averages **37.2% fewer thinking tokens** for **86.6 -> 85.8 macro accuracy**, while native MTP remains ~**2.6 accepted tokens/step** (53% vs base 54%). Treat as a separate future behavioral-compression branch, not a canonical source-behavior P51 target.

**Target effect:** none. Keep **40 TG @ ~128K / 400 cold PP**, **~70% planning confidence for >=40 TG**, and the xhigh heterogeneous quant search around **3.0-3.6 BPW** with **~3.3-3.6** as the current source-like hypothesis.


### 2026-09-24 04:42 UTC Apple7 headroom / controlled verify-MoE / asymmetric draft-transfer update

- **mlx-serve #519 validation strengthened:** M5-Ultra fused verify-MoE rows now show **+14.3% greedy**, **+14.9% sampled**, and **+10.9% after 32K prompt** in a multi-round served harness. With adaptive depth disabled, acceptance is essentially matched while round time falls **21.1 -> 17.7 ms** (~16%). An M5-Max transfer test gives only 1-5% verify-forward gains and no served win. Dedicated verifier dispatch is real, but policy is hardware-topology specific; qualify Apple7 directly.
- **mlx-serve #517 fresh commit 716c0cd1a7a7:** extends fused GDN prework+recurrence from S=1 into S=2-8 verification while preserving every rollback snapshot. MTP decode improves **~3.6%** and 16K MTP **~4.0%**; S=3/5/7 verify forwards improve ~1.7-2.3%. This directly attacks the sequential GDN verifier component.
- **SGLang #41038/#41040:** asymmetric P/D TP DFlash transfer needs source and destination layout/stride identities separately. TP2->TP4 prototype moved **228/256 -> 256/256 completed transfers**, but exact community-commit GPU/token-equivalence validation is pending. Extend the per-region state-topology rule to explicit source/destination geometry.
- **llama.cpp #28243 fresh exact-family receipt:** Qwen3.8-Flash-Next IQ3_XXS on 2x Arc Pro B70 sees median MTP uplift **+25.5%**, but category range is **+43% file-edit/json to -3.2% reasoning**. Never treat one speculative multiplier as workload-independent; xhigh reasoning must be measured separately.
- **RECOVERED Splash #131 / Apple7 branch:** native M1 Q4 kernels move fixed xhigh five-prompt effective decode **18.9 -> 39.1 TG**, 8K **12.8 -> 26.8**, 32K **12.5 -> 23.8**, and PP **53 -> 142 @2K / 48 -> 110 @32K**. The register-MMA path reaches **7.3-7.4 TFLOPS** on real projections vs 2.4-3.5 for prior MPP. This strongly establishes untapped Apple7-specific kernel headroom, but 39 TG is short-context DFlash-effective throughput, not target-only or 128K Flash evidence.
- **mlx-serve #514 null result:** broad narrow-kernel padding changes forward only **-0.4%** and no decode throughput; targeted critical-chain fusions are the productive unit of optimization.

**Target effect:** none. Keep **40 TG @ ~128K / 400 cold PP**, **~70% planning confidence for >=40 TG**, and **3.0-3.6 BPW** experimental search with **~3.3-3.6** source-like hypothesis. The 27B Apple7+DASLab hybrid lane has higher experimental upside than the canonical 25-TG target, but lacks enough quality + filled-context receipts for formal promotion.


### 2026-09-24 06:15 UTC TurboQuant-KV / packed-projection stacking / state-geometry update

- **NEW DS4 #1115 exact-family Metal TurboQuant KV:** Qwen3.8-Flash-Next now has fused **2-8 bit** packed K/V on Metal while keeping the QSA indexer dense and the last trunk attention + MTP block f16. At 1M context, total state drops from **~33.4 GiB f16** to **22.5 GiB Q8 / 19.7 Q6 / 17.0 Q4 / 15.6 Q3 / 14.2 Q2**. 4-bit is the practical packing/read balance; widths 3/5/6/7 can be slower than 8 because fields straddle u32 words. Durable rule: choose KV width jointly with **pack/unpack geometry**, not byte count alone, and keep selector/recurrent/spec-sensitive state protected.
- **NEW DS4 #1115 renderer/cache identity:** Qwen template Unicode/reasoning/control-token mismatches can shift every downstream token and silently invalidate KV checkpoints. A 167K replay returned to byte-identical rendering; live reuse was **1279/1281**, disk restart **1281/1281**. Exact rendered token stream/template semantics belong in cache identity.
- **UPDATE oMLX #3797 fresh M5 stack:** packed Q4 projections inspired by Splash + speculative overlap raise Qwen3.8-27B oQ4e Lightning-MTP decode **65.7 -> 71.9 TG at B1 (+9.6%)**, **76.7 -> 108.2 at B2 (+41.1%)**, **99.9 -> 145.1 at B4 (+45.2%)**. This is strong evidence that hardware-specific projection kernels and speculation/batching can stack, though only B1 is relevant to single-stream reasoning.
- **NEW oMLX depth-controller rule (95ca02f6):** inherited acceptance estimates may seed the next request, but speculative **timing costs must be remeasured per request/context** before choosing depth. Long-context P51 should treat depth-cost tables as local measurements, not persistent constants.
- **UPDATE SGLang #40204 merge:** dedicated small-M MXFP4 MoE cuts 1-4 token kernel latency **~42-44%**, giving **-12% C1 TPOT** and ~8-11% interactivity gains with real EAGLE MTP. Cross-hardware confirmation that tiny verify matrices deserve their own kernel class.
- **UPDATE SGLang #40337 merge:** mismatched state sizing/addressing geometry caused exact **2x C4 ring allocation**, wasting ~10.5% of each SWA token and up to multiple GiB/rank. State accounting must use the same page/window/ring geometry as actual address translation.
- **UPDATE llama.cpp #29340:** quantized Metal FA overflow cases now have a backend memory-limit assertion even without Metal debug validation.

**Target effect:** none. Keep **40 TG @ ~128K / 400 cold PP**, **~70% planning confidence for >=40 TG**, and **3.0-3.6 BPW** search with **~3.3-3.6** source-like hypothesis. This pass strengthens architecture confidence—especially the "protect sensitive state, compress bulk payload, specialize tiny-row kernels, then stack speculation" synthesis—without providing the exact M1/PP2 receipt needed to move the planning numbers.


### 2026-09-24 08:52 UTC long-context GDN / expert-order verify / sampler-semantics update

- **NEW oMLX #3890 exact-family-community GDN widening:** on M5 Max 128 GB, a Qwen3.8-Flash-Next-family opt8 checkpoint gains **+5.0% @1K, +5.0% @8K, +6.0% @129.8K and +3.6% @255.6K target-only decode** by admitting canonical community affine GDN recipes to the existing fused B1/T1 route. The speedup costs **+1.50 GiB non-evictable resident concat cache** and materially increases memory-pressure events at 64K. P51 rule: evaluate fusion as **TG per resident byte/headroom**, not TG in isolation; on M1 64 GB a few-percent win may be dominated by what those bytes displace.
- **NEW oMLX #3797 commit 485ee0fa verifier-locality mechanism:** a Metal verify kernel orders the same 2-8 row (row, expert) pairs by expert so repeated expert tiles execute back-to-back and can reuse cache, supporting affine 4/5/6/8-bit at group 32/64/128. Outputs are bit-exact versus `gather_qmm`. This concretizes the P51 expert-union/reuse thesis, but no benchmark receipt means **zero TG credit yet**.
- **NEW DS4 #1070 commit e1a9e311 speculative correctness:** Qwen3.8-Flash-Next MTP now applies `ignore_eos` / think-mode stop-token admissibility inside target argmax, draft acceptance and chained-parent generation. P51 verifier certification must inherit the **same admissible-token/stopping policy as target-only sampling**, including EOS suppression, reasoning delimiters and tool termination.
- **UPDATE DS4 #651 distributed field report:** 2x M4 Max 128 GB over a TB5 TCP bridge sustains **22.7 TG TP** versus roughly **19-20 TG server pipeline** on DeepSeek-V4-Flash; no single-node baseline is supplied. A corrected 2x DGX Spark RDMA server run completed **83/83** mixed requests at 131K context/batch2. This supports direct-link distributed feasibility and highlights per-session state admission, but gives no M1/TB4 scaling credit.
- **KNOWN fresh merge:** oMLX #3840/#3842 hybrid draft-cache logical-offset/recurrent-boundary fixes merged in-window; their substantive rules were already durable before this boundary.

**Target effect:** none. Keep **40 TG @ ~128K / 400 cold PP**, **~70% planning confidence for >=40 TG**, and **3.0-3.6 BPW** search with **~3.3-3.6** source-like hypothesis. This pass improves verifier/locality and long-context fusion design confidence without supplying the exact M1/PP2 receipt required to move planning numbers.


### 2026-09-24 10:40 UTC Flash verifier-stack / zero-copy KV / restart-identity update

- **UPDATE oMLX #3797 exact Flash-Next branch-level A/B:** on M5 Max 128 GB, Qwen3.8-Flash-Next oQ4e Lightning-MTP rises **92.8 -> 112.0 TG B1 (+20.7%)**, 112.2 -> 116.2 B2, 118.1 -> 124.6 B4; M3 Ultra B1 rises **96.4 -> 104.8 (+8.7%)**. The branch stacks small-M verify, expert-ordered MoE locality, adaptive depth, runtime overlap and related plumbing. This is strong proof that verifier co-design compounds on Flash-Next itself, but **do not assign the +20.7% to any single mechanism** and do not transfer M5/M3 percentages to M1.
- **NEW oMLX f8f51de verifier zero-copy rule:** ragged verify attention now reads compatible cache backing buffers directly instead of materializing `mx.contiguous` K/V prefix views each cycle. At long context, verifier work must never accidentally include an O(context) KV copy. Profile temporary-copy bytes separately from target weights and actual attention reads.
- **KNOWN/UPDATE oMLX #3853 merged:** the already-recorded M1 Max 64 GB nearby-GDN receipt (~5.8-6.2% decode gain from fused FP16 B1/T1 prework on Qwen3.5/3.6 35B-A3B) is now on main. Still no numeric transfer to Flash-Next/Qwen4.
- **RETRACTED DS4 #1115 restart-cache claim:** the previously reported retention-off restart `0/1033` result was subsequently identified by the PR author as **buggy test logic**, not a confirmed runtime/cache defect. Do not use #1115 as evidence for checkpoint-key failure. The broader cache-identity rule remains supported by other sources.
- **NEW DS4 #1119 cross-family SSD-cache warning:** when prefill's active expert set exceeds the SSD expert-cache capacity, simple LRU can cycle to **0% hits**; a freeze-admission-after-first-batch experiment reports ~110 -> ~400 PP tok/s on GLM-5.3-Flash/RTX Pro 6000. If P51 streams experts/tables, admission must be working-set aware rather than blindly LRU.

**Target effect:** none. Keep **40 TG @ ~128K / 400 cold PP**, **~70% planning confidence for >=40 TG**, and **3.0-3.6 BPW** search with **~3.3-3.6** source-like hypothesis. The exact-family verifier-stack evidence materially strengthens architecture confidence, but the missing receipt remains Apple7/M1 S=2-8 verify cost at long context and dual-M1 PP2 overlap.


### 2026-09-24 17:23 UTC warm-MTP restore / small-M verifier / PLE-fault update

- **NEW oMLX #3895/#3901 warm-agent result:** current main is not slower than dev3 on sustained no-cache Flash-Next in maintainer testing (**103.74 -> 113.36 TG**). The real warm-path bug was target tail-prefix reuse without matching MTP history. #3901 restores exact tail-boundary MTP history and moves a controlled warm request **116.05 -> 133.75 TG**, acceptance **~87 -> ~94%**, with cached tokens and TTFT unchanged. Short warm-burst TG and sustained cold/no-cache TG are distinct performance identities.
- **NEW SGLang #41133/#41134 small-M verifier evidence:** at 72K-200K context on MI355X/Qwen3.5 real MTP, one-launch small-M routing cuts the decode step **~7.5-8.2%** with unchanged acceptance, while small-M FP8 projection/quant fusion cuts another independently measured **~4.4-5.1%**. Cross-hardware only, but strong evidence that S=1-8 verifier overhead is decomposable rather than an immutable matrix/ALU floor.
- **NEW SGLang #41123 exact Flash-Next low-bit acceptance:** MI355X BF16 / FP8 / Quark-MXFP4 mean MTP acceptance is **3.5669 / 3.5690 / 3.5524** on full GSM8K runs, with MXFP4 score 96.65% vs BF16 96.88%. This weakens a blanket low-bit-acceptance-collapse assumption, but is thinking-disabled AMD evidence, not xhigh Apple7 certification.
- **NEW vLLM #54070 fresh PLE fault mitigation:** pageable ~48 GB Flash-Next PLE with 22-39 GB swapped caused ~**17 major faults/token** and a **4.3 ms GPU idle PLE wait**. Batched `MADV_WILLNEED` page prefetch cuts gather **2.94 -> ~1.3 ms**, decode step **19.8 -> 18.0 ms**, major faults ~19 -> ~0; prompt-hint background prefetch cuts 16K prefill **2.06 -> 1.52 s**. P51 must batch/prefetch page intents and measure p99 faults/wait, not rely on mmap alone.
- **NEW DS4 #931 Apple-runtime warning:** M3 Ultra/macOS27 field evidence shows Metal queue-residency configuration can produce minute-scale command submission/completion stalls; disabling only queue residency-set attachment turned a narrow 120-s hang repro into ~5-6-s completions while keeping explicit residency + keepalive. P51 loaded-latency qualification must include idle/resume and memory-pressure residency cases; idle TB4 RTT is not a sufficient jitter model.
- **NEW llama.cpp #29353 GDN chunked-prefill transfer evidence:** Qwen3.8-27B Q8 gains **~11% PP** on RTX PRO 6000/GB10 and **~7% on Strix Halo** from a chunked GDN kernel. Recurrence does not eliminate kernel/chunk optimization headroom, but its non-bit-identical result needs logit/state/chunk-invariance qualification on Apple7.
- **NEW vLLM #58548 retention-geometry rule:** hybrid+EAGLE unset retention can yield **0% prefix hits** when retained checkpoints are unreachable after tail-block drop; defaulting to **6 x block_size** restores practical boundary density. Checkpoint spacing is performance identity, not only capacity.
- **CORRECTION:** prior DS4 #1115 `0/1033` restart-cache failure is retracted; maintainer says the test was buggy.

**Target effect:** none. Keep **40 TG @ ~128K / 400 cold PP**, **~70% planning confidence for >=40 TG**, and the **3.0-3.6 BPW** search with **~3.3-3.6** source-like xhigh hypothesis. This pass strengthens the case that verifier cost and PLE stalls are attackable, while simultaneously making warm-state restoration and Metal residency/jitter explicit qualification gates.


### 2026-09-24 20:14 UTC Flash prefill / prompt-lookup speculation / warm-restart update

- **NEW oMLX #3903 exact Flash-Next prefill:** M5 Max 128 GB / Flash-Next oQ4e-mtp gains **+23.6% @4K, +31.9% @16K, +29.4% @64K** cold prefill (similar with paged cache) by stacking GDN, HC, MoE, QSA, PLE and larger-chunk work. The 8192-token chunk policy costs roughly **+3 GiB peak memory** at 16K/64K. This strongly supports architectural PP headroom but gives no M1 percentage transfer; optimize chunk size against both PP and 64-GB headroom.
- **NEW mlx-serve #523 history/prompt-lookup speculation:** on M5 Ultra Flash-Next, replacing eligible MTP chains with matched earlier prompt/output continuations gives **185.6 -> 216.5 TG (+16.6%)** across 11 agent-style tasks and **+31-48%** on repeat/edit-file workloads, while non-copy work is ~flat. At four streams benefit falls to ~**1.06x** because lookup fires on few grouped rows. Keep this as a workload-selective third arm beside target-only and MTP, using hardware/model-specific measured cost rather than fixed constants.
- **UPDATE oMLX #3901 production warm-state validation:** exact tail-boundary MTP history restore moves warm agent telemetry from **2.34-2.47 -> 3.62-3.92 tokens/cycle** and **71-74% -> 97-100% acceptance**. Restored steady-cycle cost is **26.3 ms vs 26.2 ms natural**, so reconstruction is essentially a one-shot request cost. New gap: after restart, SSD-restored target chains with missing memory-only MTP sidecars can remain permanently suffix-primed; persist sidecars or explicitly draft-replay/rebootstrap once.
- **KNOWN/UPDATE SGLang #40041 merged:** target-verify PLE gate/convolution prep fusion (~2% E2E, unchanged acceptance) is now on main.
- **NEW cross-family Metal llama.cpp #29377:** sparse-FA index movement into threadgroup memory improves DeepSeek-V4-Flash Metal PP **304 -> 348 tok/s (+14.4%) at 65K** while TG is nearly flat. Profile QSA index/metadata traffic separately in Apple7 PP.
- **UPDATE Splash #131 reliability:** one M2 Ultra user reports 32K succeeds but a 64K Splash benchmark enters engine recovery/native transport failure. No root cause yet; Apple-family optimization certification must include filled-context soak/recovery, not just speed.
- **SCREENED DS4 #1120:** M5 shape-specialized microkernels yield only ~1% whole-model benefit despite several larger isolated kernel deltas. Preserve the rule that kernel microbench percentages never add directly to the system TG ledger.

**Target effect:** none. Keep **40 TG @ ~128K / 400 cold PP**, **~70% planning confidence for >=40 TG**, and **3.0-3.6 BPW** search with **~3.3-3.6** source-like hypothesis. The 400-PP mechanism case gets stronger; the 40-TG generic target remains gated by actual Apple7 verifier economics and xhigh acceptance. Prompt lookup is workload-specific upside, not denominator-changing evidence.


### 2026-09-24 22:20 UTC exact-GDN persistence / speculative-control-plane / M1-Ultra depth update

- **NEW oMLX #3908 exact split-GDN prefix persistence:** Qwen3.8-Flash-Next exact static prefixes now persist the **terminal recurrent/GDN state together with KV** using a dedicated hash domain, rather than incorrectly reusing KV alone. Real oQ5e-mtp smoke test restores **13,526 tokens** and cuts repeated request wall **11.064 -> 3.013 s (-72.8%)**. Exact hybrid prefix publication is a semantic checkpoint, not merely a KV cache entry.
- **NEW SGLang #41166-#41175 speculative overhead series:** Qwen3.8-Flash-Next NEXTN now has concrete optimization work across graph-input copies, batch snapshots, KV-allocation transfers, relay stores, hybrid state commits, greedy verify/argmax, QSA metadata, Mamba tracking and NEXTN prep. Isolated examples: state commit **10.00 -> 5.63 us**, greedy verification **8.38 -> 4.50 us**, CPU snapshot **17.84 -> 6.23 us**. Combined B200 performance with **simulated** acceptance 3.3 is 242 -> 590 TG and is **not** transferable; real-thinking AIME26 acceptance on the combined stack is only **~2.146 including bonus token**, a useful caution against optimistic acceptance assumptions.
- **UPDATE mlx-serve #523 hardware-calibrated prompt lookup:** gate now reads live per-chip/model round-cost measurements. Default-sampled 11-task Flash-Next workload remains **~1.17x overall**, copies **~1.33x**, with lookup draft landing **~93.6-94.1%**; individual copy/edit lookup rounds land roughly **95.5-99.3%** of proposed context continuations. Keep as opportunistic third speculation arm, not generic denominator.
- **UPDATE independent M1 Ultra Splash Apple7 result:** short reasoning-off/code cells reach **43.6-98.3 TG**, selected xhigh math **67 TG**, but ~31.95K depth is only **21.2 TG decode / 161 PP**. This independently reinforces both hidden Apple7 headroom and strong context-depth decay; short TG never substitutes for filled-128K qualification.
- **UPDATE warm-restart contract:** production #3901 follow-up confirms restored MTP state has natural-path cycle cost, but SSD-restored target chains with missing memory-only draft sidecars can remain suffix-primed forever after restart. Persist draft state or explicitly re-bootstrap once.
- **KNOWN close-out:** oMLX #3770/#3771 closed; no new planning impact beyond already preserved regression fixes and fused GDN verification.

**Target effect:** none. Keep **40 TG @ ~128K / 400 cold PP**, **~70% planning confidence**, and **3.0-3.6 BPW** search with **~3.3-3.6 source-like hypothesis**. This pass strongly reinforces that speculative cost includes attackable control/state overhead, while the real-thinking acceptance ~2.146 cross-hardware datapoint argues against raising the ~2.4 P51 acceptance planning assumption without actual Apple7 xhigh measurements.


### 2026-09-25 00:45 UTC in-place rollback / KV grouping / FP32-logits update

- **NEW oMLX #3909 dense-Qwen Apple rollback evidence:** text-only Qwen3.8-27B batched MTP was deep-copying the entire shared cache on ragged acceptance. On a 64-GB M-series Mac this drove the MLX pool to **30-40 GB**, caused pressure aborts, and made a ~110-ms step contain only ~38 ms of backbone work. In-place vector rollback cuts pool max to **3.6 GB**, removes pressure aborts and reduces batch-2 step **~110 -> ~62 ms**; shared priming also improves batch-8 **225 -> 192 ms**. P51 verifier rollback must be row-aware/in-place; whole-cache copies are forbidden.
- **NEW vLLM #58638 hybrid-drafter grouping:** a one-layer DFlash KV bucket can force **46 cache groups**, repeating expensive GDN metadata builders every step. Byte-aware grouping cuts Qwen3.6+DFlash from 46 -> 17 groups and B300 c1 **460 -> 733 TG**; a packed 5-group layout reaches **746 TG** while preserving capacity. Group count is a runtime cost and must be optimized jointly with padding bytes/state geometry.
- **NEW Splash #141 output-precision evidence:** retaining target/draft logits as FP32 improves 27B teacher-forced top-1 agreement vs llama.cpp from roughly **98.8-98.9% to 99.3-99.4%** on M3/M5, with median KL falling ~3x and essentially no B1/B2 decode cost. Protect runtime **logit storage/selection precision**, not only lm-head weights.
- **NEW oMLX #3910/#3911 offload telemetry/modeling:** Qwen3.8-Flash-Next-4bit at 50% expert residency measured **87.26% cache hit rate** on one M5 Max request. Proposed speed modeling uses route-trace LRU hit curves + misses/token × expert bytes/bandwidth; prior Qwen3 MoE estimates land close to measured values. If P51 must spill routed experts, use measured route locality and overlap—not residency percentage—as the offload model.
- **UPDATE SGLang #40223 draft-state restore:** every MTP depth's KV + recurrent/conv/temporal state may have separate ownership and indexing; synthetic end-to-end eviction/restore produced byte/logprob-identical output after restoring all draft pools. Warm-state identity is per draft head/pool, not one generic MTP blob.
- **LOWER PRIORITY vLLM #58631/#58633:** additional speculative host/padding work removes ~3.5 us/step/rank and ~34 us/step kernel-side respectively; reinforces control-plane optimization but carries no system TG credit.
- **COMMUNITY background only:** the same-day Strata 12-GB RTX 5070 Flash-Next report gives **65.1 TG / 543 PP at 128K** for its lowest-bit path and **44.8 TG / 414 PP** for IQ3_XXS, but the source lacks a precise publication time relative to this strict watch boundary, so it is not classified NEW.

**Target effect:** none. Keep **40 TG @ ~128K / 400 cold PP**, **~70% planning confidence**, and the **3.0-3.6 BPW / ~3.3-3.6 source-like** quant search. This pass mainly reduces implementation risk: avoid whole-cache rollback, treat cache-group count as a first-class speculative cost, protect FP32 logits, and measure expert locality before considering offload.


### 2026-09-25 07:46 UTC target-only MoE fusion / M4 prompt-lookup / 4-bit-KV capacity update

- **NEW oMLX #3912 exact Flash target-only MoE fusion:** one-token routed experts collapse from five dependent launches to two, yielding **54.9 -> 58.6 TG (+6.1%) @4K** and **53.7 -> 56.8 (+8.2%) @14.6K** on M5 Max with bit-identical output and no meaningful memory tax. With Lightning MTP on, verify rows keep the multi-row path and throughput does **not** measurably improve. Keep S=1 target-only and S=2-8 verifier ledgers separate; target-only kernel wins do not automatically reduce verifier-equivalent cost.
- **UPDATE mlx-serve #523 M4 Max transfer:** Flash-Next prompt/history lookup raises copy/edit workloads from roughly **103-110 TG -> 133-146 TG** while new-code/prose cells stay flat. On Qwen3.8-27B 4-bit, copy/edit is roughly **+50%** with ~98% lookup-draft landing and byte-exact copies. This confirms history speculation across M4/M5 Apple systems but remains workload-specific upside, not generic 40-TG credit.
- **NEW mlx-serve #528 long-agent admission bug:** a 197,945-token Flash-Next request restores **193,961 tokens from SSD** but disk-restored rows are not credited as owned, so admission double-bills the whole prompt, evicts ~9.5 GB of hot cache, then refuses the request. Post-restore ownership/pinning must be authoritative for admission; restored rows are counted exactly once and destructive eviction must wait until final fit is known.
- **NEW vLLM #57057 exact Flash-Next 4-bit KV:** UltraQuant Q4 KV at 262K matches FP8 GPQA-D within sampling noise and is slightly slower at low concurrency (~-2.7%) but avoids the FP8 eviction wall at high concurrency. Treat low-bit KV primarily as **capacity/headroom**, not automatic B1 speed; saved bytes may be more valuable as protected weight precision or state margin on 64-GB M1.
- **NEW unresolved oMLX #3917:** M4 Max 64-GB user reports Qwen3.8-27B max-context regression under simultaneous runtime/macOS/quant changes; current logs fail on prefill transient headroom near 98K processed tokens. No root cause and no Flash/M1 transfer. Final P51 context certification must include steady bytes **and prefill transient workspace** under the exact shipping OS/runtime.
- **KNOWN vLLM #58439:** checkpoint-mapped file-backed PLE still passes 76 tests after the persistent-prefetch-id change; prior file-backed/prefetch conclusion unchanged.
- **PUBLIC background:** DASLab's dense-27B NVFP4 prefiller reinforces a phase-specific representation idea—very-low-bit resident decode plus higher-quality streamed prefill—but its code repo had no in-window commit and the released path is Blackwell-specific. No Flash target effect.

**Target effect:** none. Keep **40 TG @ ~128K / 400 cold PP**, **~70% planning confidence**, and the **3.0-3.6 BPW / ~3.3-3.6 source-like** quant search. This pass mostly improves regime accounting: separate S=1 from verify, treat low-bit KV as capacity, and make warm-state ownership authoritative for long-agent admission.

### 2026-09-25 14:59 UTC LiLiCorr / nearer-Apple Flash update

- **NEW serving-path branch — vLLM LiLiCorr (`73a78e6f1f38e280986b81e0f2a9aa5e1ee6fe47`):** vLLM now supports a `LiLiCorrDraftModel` on top of the DFlash backbone. LiLiCorr keeps top-k candidates at each parallel draft position, scores the candidate lattice with one small correlator pass, and then performs a cheap conditional path walk. The underlying NVIDIA paper reports **+9-19% acceptance length over vanilla DFlash**, about **2.8% correlator latency per drafted block**, and best throughput in **70/72** evaluated benchmark/concurrency settings on H100 with Qwen3-4B/8B. vLLM's new integration supports greedy or probabilistic proposal sampling, quantized draft sublayers with protected floating-point correlator islands, and trained block lengths up to `block_size - 1`; however **compatible LiLiCorr checkpoints are not yet published**, and adaptive verification plus alternate block rejection remain explicitly unvalidated end-to-end.
- **P51 LiLiCorr rule:** track LiLiCorr as an alternative trained-drafter branch for the 27B/CUDA lane and as design evidence for Flash speculative control, but give it **zero Apple or Flash-Next performance credit** until a compatible Qwen3.8 checkpoint exists and the correlator/draft path is ported and measured on the target runtime. If tested, record trained block size, candidate top-k, proposal sampling mode, rejection method, correlator precision islands, acceptance length, draft cost, and target verify cost separately. Do not assume a paper's H100 gain transfers to Apple7 or to hybrid Flash-Next recurrent/QSA state.
- **RECOVERED OLDER nearer-Apple receipt — oMLX M2 Max 96 GB / Flash-Next oQ4e + Lightning MTP:** a 2026-09-24 public benchmark on **M2 Max 38-core / 96 GB** reports **33.2 TG / 292.5 PP at 64K**, with TG **38.4 @1K, 36.6 @4K, 38.6 @8K, 29.5 @16K, 31.6 @32K, 33.2 @64K** and peak memory **79.8 GB** at 64K. This is materially nearer to M1 than M4/M5 evidence and shows a single pre-M3 Apple generation sustaining low-30s Flash MTP at 64K, but it is still **Apple8 rather than Apple7, 38 GPU cores rather than 32, 96 GB rather than 64 GB, Q4e rather than the P51 custom quant, and only 64K rather than the 128K headline denominator**.
- **Target effect:** none. The M2 receipt modestly strengthens architectural plausibility but does not close the 128K Apple7/PP2/TB4 gap. Keep dual-M1 Flash at **40 TG @ ~128K / 400 cold PP / ~70% planning confidence**, with the same ~39-41 center, ~30-32 mature downside and ~24-27 target-only fallback.

### 2026-09-25 18:16 UTC mixed-MTP-quant / speculative-side-state / allocator update

- **NEW exact Qwen3.8-family mixed-draft quant evidence — SGLang `0154f72b48d54e96df7dac69bd7677156c2dc1b6`:** the AMD Quark **Qwen3.8-2.4T-A95B MXFP4** checkpoint keeps the MTP routed experts quantized while excluding the draft attention projections, shared expert, shared-expert gate and FC into BF16. The prior loader saw any `mtp.*` exclusion and incorrectly dequantized the entire draft, causing expert-shard shape mismatch. The fix treats routed-expert exclusions as the signal for an all-BF16 draft and preserves per-layer exclusions independently. **P51 rule:** MTP/draft precision identity is a **per-submodule precision map**, not one draft-wide quant label. Protect sensitive attention/shared/head/control islands while allowing the large routed-expert mass to remain low-bit when checkpoint evidence supports it. Fused-module names must be expanded through the target model's packed-module mapping before matching precision exclusions.
- **NEW speculative side-state lifetime rule — vLLM `2617fe938355594c48d4512a2ef6b470962aac1a`:** GLM-5.3-Flash speculative decoding could corrupt its K-pool tail state when a draft token completed a pool and was then rejected: later draft tokens overwrote ring slots needed to redo the rejected completion. The corrected ring is sized to survive the speculative horizon and chosen to divide the attention block, avoiding both overwrite and a large LCM-driven prefix-cache granularity penalty. **P51 rule:** every recurrent/QSA/side-state scratch ring must retain all source state needed across the maximum rollback horizon; capacity must be derived from base state span + current speculative width, and its geometry must be compatible with prefix/cache block geometry. Never size a rollback ring only for the non-speculative state span.
- **NEW capacity-certification rule — vLLM `6491f481a7c0fb3aa77bbc6649584b545c65c871`:** during startup memory profiling, stepwise-growing workspaces can free multi-GiB allocator blocks that are subsequently split by a small allocation; that small survivor can pin the whole segment past `empty_cache()`, making the profiler report the segment as persistent consumption and silently shrink the KV-cache budget. vLLM now temporarily limits native CUDA/ROCm allocator splitting during the profile run. **P51 rule:** context-fit certification must distinguish true live/resident bytes from allocator-retained/fragmented capacity. Record allocator/pool state and repeat fit measurements after a clean/controlled allocation policy before concluding that a quant or runtime has lost context capacity.
- **Target effect:** none. These are correctness/capacity/quant-identity rules, not new Apple7 or dual-M1 performance receipts. Keep **40 TG @ ~128K / 400 cold PP / ~70% >=40 planning confidence** and the current xhigh quant search.

### 2026-09-25 19:36 UTC independent M1 replication / Splash upstream integration update

- **RECOVERED SAME-DAY independent M1 Max replication — Reddit `1wpza1i`:** a second user benchmarked the M1/M2 Splash fork on a **2021 M1 Max, 24-core GPU, 64 GB**, using the prebuilt `splash-m1 1.0.2-m1`. Qwen3.8-27B results: **32.8 TG** on npanj's five-prompt average, **46.6** math, **61.3** short code, **18.3** short prose, **21.6 @8K** code explanation, **17.1 @32K**, **62.3 aggregate TG at B4**, and **101 PP @8K**. The same post reports 217 extraction/matching/counting/confabulation items plus 50 GSM8K with reasoning off, with Splash essentially tied to the compared stock 4-bit MLX quant. The result is about **0.84x** the original 32-core M1 Max fork numbers, consistent with the smaller GPU. Reddit exposes only day-level timing for the post/comment surface, so this is durable recovered same-day evidence, not a strict-window timestamp claim.
- **RECOVERED SAME-DAY M1 Ultra user runs — comments on Reddit `1woq7cd`:** an M1 Ultra 64-GB user reports a tiny-context Splash chat response around **64 TG**, and on a repeated real image-analysis task reports **36.4 TG** with **13.4 s TTFT** and **48.4 TG** with **5.8 s TTFT** for ~955 input tokens and ~1.0-1.2K output tokens. The same user says total image-analysis wall time was much worse than their regular MLX path, reinforcing that high decode TG can coexist with poor prefill/vision/TTFT. Another M1 Max 32-GB user reports the fork is faster and more consistent than oMLX/MTPLX but gives no numeric run. A promised 32-core M1 Max rerun and M2/M2-Ultra runs had **not** posted numbers at cutoff.
- **P51 Apple7 consequence:** the 24-core replication materially reduces the risk that the original 32-core M1 result was a one-machine anomaly and provides independent evidence that Apple7 custom kernels retain useful B4 aggregate throughput. It also reinforces the central warning that Apple7 **prefill/TTFT remains the weak side**. This strengthens confidence in the existence of Apple7 verifier/kernel headroom but does **not** numerically transfer to Flash-Next PP2/TB4 or the 128K headline target.
- **NEW upstream Splash integration — commits `804bb36b523`, `df5462049fc`, `514e5844062`, `bfc3103e79d`, `06cafcb1e1c`:** upstream merged a batch of runtime work including few-row RMS norms staged in threadgroup memory, preparing DFlash2 drafts directly from their source checkpoints, keeping model weights Metal-resident between requests, stronger scheduler/KV/memory-governor correctness, and explicit GGUF-vs-llama.cpp comparison documentation. The staged norm code reports **1.3-2.6x** kernel-level improvement for dependent <=2048-column, <=64-row norms on M3 Max/M5 Pro; those measurements are stronger-chip transfer only and may predate the merge timestamp.
- **P51 drafter consequence:** checkpoint-native DFlash2 preparation and `--draft-model` make the upstream runtime a cleaner experimental host for separately quantized/custom drafts. Preserve the source checkpoint identity and prepared-draft quantization map as part of the experiment manifest; do not treat a prepared Q4 draft as the same identity as its BF16 source checkpoint.
- **Target effect:** none. Keep dual-M1 Flash at **40 TG @ ~128K / 400 cold PP / ~70% >=40 planning confidence**. The new independent M1 data improves confidence in Apple7 kernel portability, but the decisive unknown remains Flash-Next on two M1 Max nodes with deep-context S=2-8 verification and PP2/TB4 overlap.

### 2026-09-25 22:17 UTC verify-group-width / dual-die Apple policy update

- **NEW exact-window Flash-Next verify-group evidence — mlx-serve #534 (`2a93a011ec1d3ce61372952d3adca198c0cb95fa`):** on **M5 Ultra 256 GB / macOS 27 / Flash-Next mixed-4/8bit / MTP typical 0.2**, nine fused MTP verify kernels help only when the dual-die `applegpu_g17d` runs a grouped verify. Median 400-token code runs report **+4% aggregate TG at 2 streams, +13% at 4, +1% at 8, and unchanged at 1**. Earlier ungated runs showed the same kernels can slow solo sampled decode by **5-7%**. The merged policy therefore enables them on g17d only for `group_rows > 1`; single-die M5 keeps them enabled normally. A solo-opcount check confirms the gated path is byte-identical in per-forward operation counts to base.
- **P51 verifier-policy rule:** kernel selection must be keyed by **GPU family/topology + actual verify-group width**, and possibly model/quant identity; do not promote a fused S>1 path globally from a single-row microbenchmark or a single width. Benchmark S/row groups separately because gains are **non-monotonic** (here 2:+4%, 4:+13%, 8:+1%) and a path that wins grouped verification can regress B1/solo. This is directly relevant to PP2's intended multi-row verifier overlap, but the M5 Ultra concurrency result is still stronger-chip/different-topology transfer evidence rather than an M1 PP2 receipt.
- **RECOVERED SAME-DAY low-value M1 comment:** an r/oMLX commenter with **M1 Max 64 GB** posts an MTPLX screenshot around **29 TG** for an 8-bit Qwen3.8-27B setup described as FP16-adapted for M1. No filled-context, PP, MTP acceptance/depth, output length or exact runtime recipe is exposed in the searchable comment, so this is not used for planning.
- **Target effect:** none. Keep dual-M1 Flash at **40 TG @ ~128K / 400 cold PP / ~70% >=40 planning confidence**. #534 strengthens the mechanism case that grouped verify deserves its own optimized policy, but supplies no Apple7/TB4/128K measurement.

### 2026-09-26 09:37 UTC Apple7 small-row / REAP320 negative-control / adaptive-verification update

- **NEW exact-window Apple7 small-row evidence — mlx-serve #530 (`55d834b0460a83542107a875262daccaa05321b1`):** a generation-specific 2-bit ternary GEMV decodes each packed word once and reuses it across **1-8 activation rows**. On **M1 Ultra 64-core / 128 GB** with Bonsai 2 27B, plain B1 moves **44.5 -> 49.2 TG (+10%)**, B2 **50.8 -> 52.7 (+4%)**, B4 **44.5 -> 57.0 (+28%)**; MTP B1 **47.0 -> 48.9 (+4%)** and MTP B2 **38.6 -> 45.9 (+19%)**. Bonsai 1 27B, previously stock MLX, moves **34.2 -> 45.2 B1 (+32%)**, **34.0 -> 44.8 B2 (+32%)**, **38.1 -> 52.5 B4 (+38%)**. The same code explicitly routes narrow outputs (`N < 2048`, including GDN a/b and attention k/v) back to stock because stock is up to **2x faster** there. The rejected fused gate/up+SwiGLU prototype was ~0% on M1 Ultra. **P51 rule:** small-row kernels need tensor-shape- and row-width-specific dispatch; 'fuse/reuse weights across rows' is a real Apple7 lever, but not all projections benefit and fused-MLP wins on newer Apple cannot be assumed on M1.
- **RECOVERED OLDER exact M1 Flash-Next negative control — oMLX community benchmark dated 2026-09-25:** **M1 Max 32-core / 64 GB** running `Qwen3.8-Flash-Next-REAP320-oQ3e-fp16-DWQ-MTP-Vision-MLX` reports **192.9 PP / 10.0 TG @8K**, another **140.7 / 5.5 @8K**, and **146.6 / 5.7 @16K**. This is the first surfaced exact-M1 Flash-Next timing for that REAP320 MLX package, but it is **not a clean physical Flash floor**: the FP16 oMLX repo is **71.7 GB on disk** on a 64-GB machine and includes the vision/PLE layout, while the sister MTPLX pack explicitly separates the ~32-GB n-gram table for SSD streaming and measures a **39.7-GiB resident floor**. The same family on M4 Pro/MTPLX sustains ~31-35 TG through ~85K. Treat the M1 numbers as a runtime/layout/residency warning until memory residency, PLE offload, vision-engine selection, MTP engagement/acceptance and swap are known.
- **P51 consequence of the REAP320 control:** a low-BPW/pruned checkpoint by itself does not guarantee fast Apple7 decode; the **physical resident set and execution lane** dominate. P51 certification must log mapped/file bytes separately from wired/resident bytes, whether PLE is direct-resident versus SSD streamed, whether vision/VLM mode changes the text engine/MTP path, and actual MTP engagement/acceptance. Do not lower the 24-27 target-only fallback or 40-TG PP2 target from an overcommitted/ambiguous package run.
- **NEW exact-window adaptive-verification infrastructure — vLLM #57263 (`a4eb3f25d6f9b3cad7ecf5390423d853935fcaeb`):** Gemma4 DSpark K=7 now supports variable-length adaptive verification under full decode graphs by exposing each attention backend's maximum graph-safe per-request query length. Mixed prefill/decode batches are explicitly excluded from those varlen decode graphs. Full GSM8K gives **62.77% fixed DSpark vs 62.62% adaptive** (difference statistically non-significant in the PR), while adaptive verification preserves exact graph capture for decode-only steps. **P51 rule:** adaptive S must be constrained by the backend/kernel's graph-safe row-width domain and must not silently route short prefills through a decode-only graph. Keep verification width as an explicit runtime state feeding kernel-policy selection.
- **NEW restore-failure correctness rule — llama.cpp `08618ff8e735141d8e4e5be28e6d6af170e4757b`:** failed state restores can leave partially written K/V, hybrid-attention, MLA/DSA, or recurrent state behind unless every already-applied component is cleared and deferred writes are discarded. P51 warm-prefix / checkpoint restore must be transactional: either all target + recurrent/QSA/MTP state commits, or every touched range is invalidated/zeroed before the request can continue.
- **NEW integrated stronger-chip ceiling — mlx-serve v26.9.6 (`1745ffe89e4670f1e0c6de22c75a9875b27399de`):** the release combines prompt/history lookup, one-dispatch GDN, grouped fused verify and related Flash-Next work. On **M5 Ultra**, mixed-4/8-bit Flash-Next + MTP reports a normal peak around **219 TG B1, 227 aggregate TG B4, 3150 PP @8K**; copy/edit workloads can reach higher because prompt lookup drafts from conversation history. This is an integrated software-ceiling receipt, not an M1 transfer multiplier.
- **Target effect:** none. Keep dual-M1 Flash at **40 TG @ ~128K / 400 cold PP / ~70% >=40 planning confidence**, center ~39-41, mature downside ~30-32, target-only fallback ~24-27. The new evidence increases confidence that Apple7 has removable small-row kernel overhead, while the exact M1 Flash REAP320 run emphasizes that PLE/residency/runtime identity can sink performance if the memory plan is wrong.

### 2026-09-26 13:10 UTC Apple7 attention / disk-checkpoint steady-state update

- **RECOVERED OLDER exact Apple7 long-context attention evidence — Splash-M1 1.0.2-m1.1 / commit `5967821462f2be152bab3feb4174e11dd6f1ada1`:** the M1/M2 fork replaces the remaining Apple MPP attention path with register-matrix kernels using exact-half KV values and FP32 matrix accumulation. On the same **M1 Max 32-core / 64 GB** and Qwen3.8-27B Splash lane, short decode stays ~40 TG, but **51K decode rises 20 -> 25 TG** and a cold **38K TTFT falls 359 -> 312 s**. Per-layer attention is reported **1.85-1.95x faster** for decode/verify and prompt processing from **8K through 176K**; at 176K one 27B decode step's attention component falls from about **215 ms -> 116 ms**. The release was published **2026-09-25 21:02:13 UTC**, before the prior hard boundary, so this is RECOVERED OLDER rather than NEW.
- **RECOVERED SAME-DAY depth curve from the Part-2 agent run:** on that optimized M1 Max lane, Qwen3.8-27B OpenCode medians are about **30 TG at 30-64K, 20 at 64-96K, 20 at 96-128K, and 14 at 128-157K**, with some 150K+ turns exceeding 25 TG depending on draftability. This is dense-27B/DFlash evidence, not Flash-Next/QSA, but it proves Apple7 attention optimization continues to matter far beyond 64K and also shows that full long-context task speed still declines substantially after the attention kernel is improved.
- **Independent same-day confirmation remains shallow-context:** a Part-2 commenter on M1 Max reports **38.9 TG** for a request with **6,929 input tokens / 6,272 cached / 939 output / TTFT 7.1 s**. Useful as an install/repro check, not a deep-context receipt.
- **P51 consequence:** long-context Apple7 attention is no longer an entirely opaque bottleneck. Register-matrix attention can almost halve the per-layer attention component through 176K, which strengthens transfer confidence for an Apple7-optimized QSA/full-attention path. But the dense-27B 128-157K curve also cautions that attention optimization alone does not deliver 40 TG. Keep Flash's sparse-attention architecture, custom quant and PP2 multi-row verify as separate required gains.
- **NEW exact-window SSD checkpoint steady-state evidence — Splash `85e1ba3c380a5ef4f402a19c43e31df68292a65a`:** a disk tier that only consumes free quota stopped accepting rolling checkpoints once cached prefixes filled it, causing every memory suspension to replay the entire prompt. Allowing one rolling checkpoint to replace older LRU disk copies on a **24-GB M6 / Qwen3.8-27B UD-IQ3_XXS / 2-GB disk tier** changes a 60K request from **514 -> 263 s TTFT**, **96,888 -> 39,576 replayed tokens**, and **19 -> 0 failed checkpoints**. The request keeps only one rolling checkpoint and retires the prior checkpoint first, limiting collateral eviction to about one state cell (**187 MiB** in that model).
- **P51 SSD-state rule:** persistent SSD tiers must have an explicit replacement policy for progress checkpoints; 'write only into free quota' fails at normal steady-state occupancy. Rolling checkpoint admission should reserve/reclaim one bounded state-sized unit and prefer replacing stale progress/cached-state copies without destroying active-prefix lineage.
- **NEW exact-window numerical fail-loud rule — Splash `4ab94eb105d27d7f059a98b1852b7e511bce0e71`:** an entirely non-finite logits row could leave the sampling sentinel `0xffffffff`, which previously flowed into token history and could be clamped into the next verify input. Splash now fails only the poisoned lane when output token >= vocabulary size and publishes no cache/output for that lane. **P51 rule:** aggressive quant/kernel experiments must validate post-sampling token range and finite-logit invariants before committing target/draft state; corrupt lanes fail closed without contaminating shared cache or peer lanes.
- **Target effect:** none. Keep dual-M1 Flash at **40 TG @ ~128K / 400 cold PP / ~70% >=40 planning confidence**, center ~39-41, mature downside ~30-32, target-only fallback ~24-27. The recovered Apple7 attention result reduces one specific long-context software uncertainty, but the fresh dense-27B depth curve is not evidence that a single M1 node can sustain 40 at 128K.

### 2026-09-26 15:28 UTC QSA/verify control-path + long-agent compaction update

- **NEW exact-window Flash-Next QSA control-path evidence — mlx-serve #556 (`364b9fd0760bc123b308ec735e5451b67a49d4b6`):** each of Flash-Next's 12 QSA layers maintained the newly pooled index keys with roughly a **10-kernel dependent chain** (`astype -> mean -> astype -> rms_norm -> rope...`). A bit-identical fused kernel reduces that to one dispatch/layer. On **M5 Ultra / Flash-Next mixed-4/8bit / S=4 / kv=16K**, total forward falls **20.63 -> 20.25 ms** and GPU time **18.99-19.20 -> 18.59-18.70 ms**. The implementation deliberately preserves every BF16 rounding point because pooled keys feed top-k block selection; ratios >8 and M-RoPE keep the composed path. Block count is a runtime scalar rather than a template to avoid per-count Metal JIT proliferation. **P51 rule:** QSA index maintenance belongs in the verifier cost model; fuse dependent control/state chains only with selection-bit-identity, and never template a per-call block count.
- **NEW exact-window dense-verify attention evidence — mlx-serve #554 (`080a62e2f2d78359146b8411f9f5de9c89187eb9`):** Flash-Next has GQA=12, so an S=4 dense causal verify exceeded MLX's vector-SDPA `qL*gqa <= 32` envelope and fell into an ~8-dispatch unfused path. Splitting S=4 into two 2-row groups keeps both on the vector kernel. On M5 Ultra at kv=1500, GPU forward improves **17.13 -> 16.71 ms** (~0.42 ms); every split run beat every control run. The path is gated to the measured hd=256 shape and yields to NAX where NAX is already faster. **P51 rule:** verifier attention dispatch must be keyed by `(head_dim, GQA, S, KV regime, fused-kernel availability)`, not merely S.
- **NEW exact-window host/GPU-overlap evidence — mlx-serve #545 (`22749988bdc814bf0a63d45121430b2d0f38c627`):** solo greedy Flash-Next MTP now builds the next draft chain from lazy GPU verify results before the host acceptance read, moving predraft tail work from roughly **1.26 -> 0.53 ms** and improving the fixed-prompt greedy run by about **2.6%** (roughly 185-188 -> 192 TG on M5 Ultra). The next chain is kept or transactionally discarded/truncated after the host verdict; sampled/grouped/lookup/planner-owned paths retain the old flow. **P51 rule:** once verifier kernels approach the target budget, overlap draft-chain construction with the outstanding verdict rather than serializing it behind the host read; speculative prework must have a cheap exact rollback path.
- **SAME-DAY CURRENT long-agent reliability evidence — r/oMLX `1wqkqeu`:** one user reports **Jundot Flash-Next oQ4e-mtp**, latest oMLX, **262K context**, n-gram SSD offload, Pi defaults plus `pi-goal-x + pi-blackhole`, with a personal record of **14 compactions** and repeated unattended overnight runs without runtime failure. They report about **70 TG**, but the comment chain does not unambiguously confirm the hardware, so do not attach that number to M5 Max. This is the strongest surfaced multi-compaction survival receipt, but it is anecdotal.
- **Same thread exposes a crucial failure mode:** another user on **Jundot oQ4e / oMLX 0.7.0-dev4 / MTP / 262K single slot** reports that 2-slot planner/developer caused OOM, while a 100K setup survived **3-4 compactions** but later reverted prior commits because the agent concluded existing work was bad. **P51 certification must split `runtime continuity` from `semantic continuity`:** after every compaction, validate goal/work-note lineage, repo HEAD/diff awareness, accepted decisions, active task, and no destructive regression. A process that stays alive but forgets or reverses correct work has failed.
- **Pi-blackhole/goal-x architecture is directly relevant to the harness layer:** `pi-blackhole` uses deterministic structural compaction plus observational memory that survives compactions; `pi-goal-x` persists the objective/tasks to disk across context churn. Treat durable goal/work-note/transcript-recall state as **out-of-context sidecar state**, analogous to our runtime recurrent/prefix state, rather than relying on repeated free-form LLM summaries alone.
- **Community capacity/speed tradeoff from the same thread:** an M4 Max user reports oQ5e + oMLX 0.7.0-rc1 at about **150K** max context; an M5 Max 128-GB user reports oMLX Flash barely ~40 TG versus MTPLX often 60+, but says oMLX saves **~20-30 GB RAM** through SSD offload. Treat these as anecdotal, not benchmark-grade, but they reinforce the explicit speed/residency tradeoff already in P51.
- **Target effect:** none. Keep **40 TG @ ~128K / 400 cold PP / ~70% >=40 planning confidence**. The three exact-family M5 changes remove roughly sub-ms control/attention/tail costs in the desired direction, but no Apple7/TB4 receipt exists. The Reddit thread strengthens the long-agent certification design rather than the physical throughput forecast.

### 2026-09-26 17:56 UTC non-NAX speculative decode / PLE synchronization / dense-QSA update

- **NEW exact-window oMLX non-NAX speculative-decode evidence — #3958 (`043f1d9d3cb3bf20f81d8602a8bd9cbc3476b267`):** the patch explicitly widens Qwen3.8 verify optimizations beyond NAX devices and adds fp16 coverage for older Macs. On **M2 Max 38-core / 96 GB / Qwen3.8-27B oQ4e fp16**, DFlash2 improves **20.4 -> 29.5 TG short, 12.8 -> 23.0 @4K, 11.8 -> 16.8 @16K, 7.9 -> 18.1 @64K**; Lightning MTP improves **19.4 -> 26.7 short, 18.7 -> 23.1 @4K, 15.0 -> 26.0 @16K, 10.8 -> 14.2 @64K**. The same patch improves **Flash-Next oQ4e Lightning MTP** on M3 Ultra from **47.6 -> 63.0 TG @64K (+32%)** and on M5 Max from **63.0 -> 66.7 @64K (+6%)**. No exact Flash-Next M1/M2 number is supplied, so this is transfer evidence, not a direct M1 receipt.
- **Mechanism from oMLX #3958:** verify attention moves to a GQA-shared tensor-op kernel; Lightning MTP uses a coarse 3-bit lm_head candidate pass followed by exact rescoring; MTP head KV uses a small tail cache instead of whole-head copies; GDN verify becomes one fused launch/layer with lazy replay for commit; QSA native score/top-k/sparse-GQA thresholds are measured per GPU rather than enabled only by NAX capability; parked MTP keeps head history so re-entry acceptance does not reset. **P51 rule:** capability detection is insufficient—older Apple needs its own measured row-count/verify-path thresholds, fp16 activation semantics and park/re-entry state continuity.
- **NEW exact-window dense-bf16 QSA verify evidence — mlx-serve #555 (`9a54673750087da49d890063e007ea61947d132e`):** default bf16 KV previously missed the fused split-K QSA verify kernel. On **M5 Ultra / Flash-Next mixed4/8 + MTP**, median decode after 32K improves roughly **95.1 -> 106.3 TG**, and after 64K **92.1 -> 103.6 TG** (~12%). The new path serves S=2..15 at every KV past the QSA indexer budget and handles unaligned views in-kernel rather than trusting host-visible strides. **P51 rule:** default KV format must be on the optimized sparse-verify path; scheduler memory billing must follow the actual O(budget) keys read rather than raw KV length.
- **NEW exact-window PLE placement/synchronization evidence — mlx-serve #539 (`e541ec86641349d5187cb120d1f405eba1068302`):** moving PLE n-gram hash/gather/dequant onto the GPU and wrapping the **29.8-GB** mmapped table as one no-copy Metal buffer removes a host draft-ID read between draft chain and verify. On the M5 Ultra context ladder, at ~104K effective prompt tokens decode moves **93.06 -> 107.14 TG (+15.1%)** and prefill **3377 -> 3432 PP**; the fixed 8K harness reports **3153 -> 3361 PP**. Raw PLE work was only ~0.3 ms, but the CPU path also forced ~0.2 ms synchronization per round and serialized the chain. **Correction to prior P51 rule:** raw PLE gather cost can be ~1% while PLE *placement* still has double-digit decode impact because of dependency-induced host synchronization. Measure `PLE compute + forced barrier`, not gather time alone.
- **P51 PLE memory implication:** do **not** infer that each 64-GB M1 should resident-map a ~30-GB PLE table. #539's M5 Ultra has ample memory and explicitly gates the GPU arm on working set. For P51's SSD-backed PLE design, the goal is to eliminate the mid-round host dependency—via asynchronous/prefetched GPU-visible lookup, staged hot working set, or another no-host-read design—while keeping PLE residency within the real 128K memory budget. Re-run the memory model before promoting a fully resident PLE arm.
- **NEW scheduler/agent QoS evidence — mlx-serve #568 (`3f7f0d9eb119240e5649e878342a167d9beea5d2`):** a long prefill can freeze existing decoding streams because chunk boundaries previously hosted only a few decode ticks. A configurable decode share trades the new request's TTFT for live-agent responsiveness and caps active prefill chunks while decoders exist. **P51 multi-agent rule:** benchmark throughput and interactive starvation separately; PP maximization must not make an existing agent unresponsive during another slot's long prefill.
- **Target effect:** none. Keep **40 TG @ ~128K / 400 cold PP / ~70% >=40 planning confidence**, center ~39-41, downside ~30-32, target-only fallback ~24-27. The non-NAX oMLX work strengthens transfer plausibility to older Apple, while #539/#555 reveal additional exact-family long-context seams; neither supplies the missing exact Flash-Next + M1 + ~128K + PP2/TB4 receipt.

### 2026-09-27 02:24 UTC M1 offload-MTP / QSA workspace / Ishizuki audit update

- **NEW exact-window M1 Flash-Next + expert-offload MTP receipt — oMLX #3935 (`a6d0b8046c8911f2e6e45efd4e6b650665dceb2c`):** on **M1 Max 64 GB / Jundot Qwen3.8-Flash-Next-oQ4e-mtp / PLE SSD / 60% experts resident / 500-token coding prompt**, expert offload with MTP off is **14.3-14.6 TG**; keeping the native MTP head resident and using adaptive MTP reaches **16.3-16.4 TG** in the final branch, with earlier runs **17.0-17.3 TG, 1.87 committed tokens/cycle, 69.5% acceptance**. Fixed depth 2 reached ~17.0 while depth 3 fell to ~15.0 because longer verify windows route to more distinct experts and increase misses. **P51 rule:** if any backbone component is streamed/offloaded, keep the draft/MTP head resident and make verify-width control account for *bytes fetched / distinct experts touched*, not acceptance alone. This is exact M1 + exact Flash-family evidence, but its short prompt and expert-offloaded topology are not a 128K PP2 receipt.
- **NEW QSA allocator-fragmentation evidence — vLLM #57105 (`7a877ae34dcf4a7d46de08eb16db4699e1e0047c`):** a variable QSA-indexer logits workspace accumulated allocator segments as context grew. In a GB10 direct-kernel walk to **166.4K**, stock reserved memory reached **13,556 MiB / 55 segments**, while reserving one worst-case workspace held it at **534 MiB / 3 segments**. **P51 rule:** QSA score/index workspaces should be stable/reused reservations sized from an explicit ceiling, not per-length growth allocations; memory certification must separate logical live bytes from allocator fragmentation/reserved-pool bytes.
- **NEW long-context memory-admission evidence — oMLX #3933 (`86ddbff225242c09fecd13c16f7ad2fb1c4e5217`):** MLX-counter-based usage, one-time full-prompt KV capacity reservation and consistent admission/headroom rules eliminate mid-prefill aborts. On M5 Max the Qwen3.8-27B 44-GB context bench goes **143,360 -> 262,144** first-attempt; Flash-Next 99-GB resident-ngram under aggressive/context reaches **262,144** instead of model eviction, while safe mode moves n-gram to SSD and avoids swap. **P51 rule:** budget separately for steady state, prefill transient workspace, allocator pool/fragmentation and guard margin; reserve long-lived KV/state geometry early enough that repeated growth cannot strand whole old copies in the allocator pool.
- **NEW prefill-QSA tile evidence — oMLX #3934 (`2a3d08935fe40ab11451ed3dbd3db04d2c1fb914`):** on M3 Ultra, wider native QSA query tiles reduce the sparse-QSA pipeline by **11-17%** at 8K-32K K/M shapes and produce ~**+2.6-3.0%** end-to-end 24K/32K prefill while keeping the FP32 score sheet under an explicit memory ceiling. **P51 rule:** prefill query-tile width is a `(KV length, score-sheet budget, GPU)` policy, not one fixed chunk width.
- **NEW portability reminder — mlx-serve #558 (`3dc1dab54e7bb12e90ad62de1f4766dd7114c8c7`):** folding GDN verify recurrence + norm/gate + rollback-concat saves only **~0.046 ms / 0.3%** on M5 Ultra and requires a 1024-thread threadgroup; a CI GPU exposes an **896-thread** pipeline limit and must decline to the old path. **P51 rule:** probe actual per-pipeline threadgroup limits and fail back cleanly; never infer launch support from Apple generation alone.
- **ISHIZUKI AUDIT — strong Apple7 mechanism evidence, not an exact Flash-128K receipt:** current `struffl/ishizuki` has custom few-row affine/GGUF verify kernels, DFlash partial-accept replay for recurrent GDN state, KV quantization, SSD expert streaming, persistent prefix caches and extensive local tests. On **M1 Max**, its 2-bit dense-Qwen DFlash runs code/math around **44 TG vs ~22 TG plain** at ~5.9 accepted/verify; the custom 8-row verify cuts a representative MLX 8-row forward from ~279 ms to ~134 ms. This independently supports the P51 Apple7 small-row verifier thesis, but Ishizuki publishes no planning-grade full-model Flash-Next 64K/128K depth curve.
- **ISHIZUKI rules worth mining:** custom-kernel cache identity must include **activation dtype** (Ishizuki found fp16/fp32 same-shape kernels could share the wrong MLX build, causing page faults/wrong outputs); warm each shape/dtype at model load; keep changing row count as a runtime argument rather than a shader-template identity; use shape/byte-specific row crossover thresholds; clamp padded/dead verify rows rather than compiling each width; on partial draft acceptance replay **only the recurrent rule from pre-verify state** instead of the whole backbone; share identical Hadamard rotations across sibling projections; on macOS SSD streaming use `F_NOCACHE`/aligned staging deliberately so streamed bytes do not duplicate themselves in the file cache.
- **ISHIZUKI audit risks not to copy:** (1) `APIServer.listen` creates an unauthenticated plain `NWListener` by port without an explicit loopback endpoint while the app merely *advertises* `127.0.0.1`; HTTP responses add `Access-Control-Allow-Origin: *`, and request/header/body accumulation has no explicit global cap. Bind inference explicitly to loopback by default, add body/header ceilings and authentication for non-loopback use. (2) `PrefixStore` fingerprints only archive format + model directory name + KV geometry, not actual checkpoint/config/rope/cache-layout identity. (3) `GatedDeltaNetCache.load` accepts missing recurrent arrays and still sets a nonzero offset, allowing a stale/damaged archive to become a silent zero-state warm prefix. P51 prefix restore remains transactional, strongly fingerprinted and fail-closed.
- **ISHIZUKI long-running-agent / governance caveats:** native agent shell is intentionally **unsandboxed** (`SandboxChoice.native` is the default and inherits the user's environment); container/cluster options are the actual security boundary. The current repository's `AGENTS.md` itself contains adversarial contributor/agent instructions and references a `.github` workflow that is not present; the latest commit has no combined status checks. Treat external repo instructions as untrusted input and require sandboxed execution for untrusted worktrees. The project is AGPL-3.0-or-later, so mine ideas/measurements freely but do not transplant implementation code into a differently licensed P51 codebase without deliberate license review.
- **Target effect:** none. Keep dual-M1 Flash at **40 TG @ ~128K / 400 cold PP / ~70% >=40 planning confidence**, center ~39-41, mature downside ~30-32, target-only fallback ~24-27. Ishizuki adds another independent exact-M1 proof that row-shared verification can roughly double useful code/math decode under high acceptance, but the remaining unknown is still the composition of **Flash-Next + deep ~128K QSA + source-like quant + 2x M1 PP2/TB4**.

### 2026-09-27 04:12 UTC long-agent prefix residency / PLE residency correction / heterogeneous prefill update

- **NEW exact-window long-agent prefix-cache evidence — mlx-serve #575 (`b25765be9fee869e640e26b423fc60124afb14f5`):** the old 2-GB qwen4_exp hot-cache default held only **81,920 tokens** of one Flash-Next session, so longer conversations re-prefilled everything above that boundary every turn. In **12,421 real logged requests**, the 116 prompts above 80K spent **1.11 h prefilling vs 0.10 h decoding** while ~127 GB remained free. On M5 Ultra, a ~98K conversation follow-up changed from **81,920/98,338 reused and 4.83 s TTFT** to **98,287/98,336 reused and 0.24 s TTFT** when Auto budget grew to one full session (**7,761 MB**), including retained SSM checkpoints. **P51 rule:** a long-agent cache budget must be sized in *complete session state* (KV + recurrent/SSM checkpoints), not nominal KV alone; if memory permits, one active conversation should not be silently trimmed below its working context.
- **NEW exact-window correction to the PLE-GPU idea — mlx-serve `d500d429989a25d2571f9ef10b1ae81960b4fa32`:** `--ple-gpu` is now **opt-in/off by default**. A no-copy ~30-GB PLE mapping becomes resident on the **first GPU forward**; a static working-set gate had allowed it on a 128-GB Mac with only ~10 GB genuinely free, and the first 13-token prefill took **19-106 s** under memory pressure. The host gather faults in only the rows actually read. **P51 correction:** #539's +15% deep-context decode proves that removing the PLE host barrier can matter, but resident-mapping the whole table is a bad default on constrained Macs. For dual 64-GB M1s, keep PLE SSD-backed / demand-paged and pursue a no-host-barrier hot/staged subset rather than full residency.
- **NEW strict-window recurrent-prefill mechanism evidence — mlx-serve #574 (`0ae3f66b57df43d07383d9a1c736bedb0d423fdc`):** on M5 Max / Nemotron-H, changing a Mamba2 prefill from ~12 dispatches per token/layer + periodic host evals to one kernel that walks the whole chunk in 16-row passes raises 4K prefill from roughly **407-444 PP to 3,571-3,987 PP (~9x)** while keeping the recurrent state in registers. This is not Qwen GDN and gets no numeric P51 credit, but it strongly reinforces the hypothesis that recurrent prefill can be **launch/control bound** and that whole-chunk sequential-state kernels are worth a dedicated Apple7 experiment.
- **RECOVERED OLDER exact hybrid PD evidence — SGLang #36651 (merged 2026-09-12):** Qwen3.8-Flash-Next PD disaggregation transfers the model's state beyond ordinary KV: **PLE short-convolution + n-gram history, QSA pending raw-key/RoPE ring, compressed QSA keys, normal attention KV, and global attention/QSA metadata**. Matching TP4->TP4 aggregate-vs-PD production validation passed all **12 cases / 84 requests / 2,730 generated tokens with zero output-token-sequence mismatches**. Heterogeneous Mooncake TP1<->TP4 variants also achieved exact output-token parity.
- **RECOVERED OLDER prefill-PP + MTP composition — SGLang #40501 (merged 2026-09-22):** Flash-Next PD **prefill TP2xPP2 + native MTP -> decode TP4 + MTP** scores **0.980 GSM8K-200 with accept length 3.16**, matching the TP4 aggregate reference (0.980 / 3.16). It also transfers the MTP draft's QSA pending/RoPE/compressed-key state. **P51 implication:** hybrid-model prefill/decode separation is already demonstrated as a correctness-preserving architecture; the new 5070-Ti-prefill -> M1-decode lane is primarily a **cross-runtime canonical-state serialization** problem, not a question of whether Qwen hybrid state can cross the boundary.
- **27B heterogeneous P/D experiment lane:** prototype **32K CUDA prefill -> canonical state export -> MLX import -> next-token/logit parity**, then extend to 96K and bidirectional multi-turn mirroring only after parity. Wire identity should include a strong model/quant/config fingerprint + token lineage + positions/RoPE + each attention KV layer + each recurrent/GDN conv/temporal state + draft/MTP state if warmed. No performance target credit until CUDA->MLX numerical continuity is demonstrated.
- **NEW minor transport robustness — vLLM `fff03267dae61d03615225c2f48a06082d842e2d`:** NIXL now drops dead-peer state immediately instead of waiting for TTL. For any P51 remote-prefill prototype, peer/session state must be explicitly invalidated on disconnect so stale remote cache handles cannot survive a failed prefiller.
- **Target effect:** none. Keep dual-M1 Flash **40 TG @ ~128K / 400 cold PP / ~70% >=40 confidence** and single-M1 27B **25 TG** canonical. This pass strengthens the case that long-agent UX is currently dominated by *state reuse and prefill architecture* more than by another few TG of decode.

### 2026-09-27 10:23 UTC live-state accounting / transferred-state readiness update

- **NEW exact-window live-state accounting — mlx-serve `4e00f2af7a64fd846d31cfaa90247586cf853ca2`:** `/props` now counts **live requests' KV plus recurrent/QSA state**, including a slot while it is still mid-prefill, separately from activations. Restored shared views are skipped so the donor hot-cache entry is not double-billed. **P51 rule:** memory admission/telemetry must distinguish weights, persistent/shared prefix state, request-owned live KV+recurrent state, and transient activations/workspace; shared restored state has exactly one owner for residency accounting.
- **NEW exact-window transfer-readiness correctness — SGLang `38d865489af5ce7b1885577aa834b0d34dd99438`:** low-ratio sparse index-K access now explicitly waits for that layer's HiCache transfer to complete before dequantized or FP4 index rows can be read. **P51 heterogeneous-prefill rule:** a state object being logically registered or its metadata arriving is not enough; every CUDA->MLX imported layer/component needs an explicit completion/visibility state before any QSA/index/recurrent consumer may read it.
- **NEW exact-window prefix ownership rule — SGLang `d27efca3536e3fe084fe654a68d494d95af030a9`:** a prefix matched from the shared radix tree remains tree-owned when a request finishes; the request frees only its private suffix and **unpins** the protected prefix rather than freeing it. **P51 rule:** mirrored/persistent prefix state needs explicit ownership separate from request lifetime. Request completion releases references/pins, not shared state storage, preventing both double-free and needless re-prefill.
- **NEW exact-window transport-efficiency note — llama.cpp `d7fb90e8e2494b2908934d956a3202fd60152ee0`:** Linux RDMA RPC now spins briefly under load then sleeps on a completion channel when idle; the Apple Thunderbolt RDMA path is explicitly left with a TODO for equivalent non-spinning completion behavior. **P51 implication:** a CUDA-prefill or dual-M1 state link should use event/completion-driven idle waits rather than permanent polling; transport CPU burn is part of system efficiency even if it does not change raw TG.
- **KNOWN MERGE, not new evidence — SGLang `aa7a976807ea71320027713a8b90cf91cc1503c4`:** the previously recorded Qwen3.8 small CUDA-graph copy fusion (#41166) merged in this window. Its ~11 us -> ~1.4 us copy result and control-overhead lesson were already in canonical state, so no duplicate target credit.
- **Community/Ishizuki result:** no new planning-grade independent M1/M2 64K-128K receipt, no new Ishizuki commit, and no new MTPLX/Splash measurement after the prior boundary.
- **Target effect:** none. Keep dual-M1 Flash **40 TG @ ~128K / 400 cold PP / ~70% >=40 confidence** and single-M1 27B **25 TG** canonical. This pass mainly hardens the state-transfer/cache-lifetime model needed for the 5070 Ti prefill -> M1 decode experiment.

### 2026-09-27 11:03 UTC Strata/DASLab/TensorFold secondary-lane consolidation

- **STRICT WINDOW:** no qualifying primary-lane performance/correctness commit landed between **2026-09-27 10:23:44 UTC and 11:03:54 UTC**. One SGLang diffusion commit was unrelated. The items below are **RECOVERED CURRENT / SECONDARY-LANE** evidence intentionally added because they materially affect the RTX 5070 Ti and M1 27B plans.
- **RECOVERED CURRENT — Strata makes low-VRAM Flash-Next a serious local serving lane:** `Niko1221/Strata` on **RTX 5070 12 GB + Ryzen 7600 + 64 GB DDR5** reports at **128K context**: Q2_0 **65.1 TG / 543 PP**, IQ2_XS **52.0 / 472**, IQ3_XXS **44.8 / 414**, IQ3_S **42.2 / 378**. At short context the same rows are ~95/78/66/54 TG. This is a complete Flash-Next runtime, not merely a prefiller.
- **Strata architecture relevant to P51:** GPU holds always-used attention/GDN/router/shared-expert/output/MTP work plus a hot expert cache; RAM holds all routed experts and CPU computes misses concurrently; the 28.8-GB PLE/ngram shard remains SSD-backed; MTP drafts up to 3 tokens; prompt lookup drafts up to 5 only when measured surplus is positive. At >=64K, KV streaming keeps only the heavily read part resident in VRAM, freeing space for experts.
- **Strata long-context memory result:** Q2_0 at 262K improves **50.9 -> 62.6 TG** when KV streaming increases GPU-resident experts from **1,589 -> 3,872**. This is strong evidence that moving *cold* KV out of scarce VRAM can improve decode when the reclaimed VRAM buys more hot MoE experts. The lesson is model/topology-specific; do not transfer the exact gain to dense 27B.
- **Strata prompt-lookup receipt:** current engine reports code edits **6-11% faster**, with unrelated text unchanged, using measured acceptance/cost gating. This independently supports a coding-agent 'lookup/copy only when surplus > 0' lane rather than globally enabling prompt-copy speculation.
- **Strata KV-quality rule:** optional Q4_0 KV with Hadamard rotation is about **4% faster at 128K** and halves KV memory, but the project reports **+8-12% perplexity on long documents** even though needle tests still pass. For the P51/AA~40 quality lane, Q4 KV is therefore a throughput experiment, **not** a default; retain higher-precision KV until our long-context reasoning/tool/agent certification clears it.
- **RECOVERED CURRENT — DASLab Flash quant quality:** ISTA-DASLab's official Flash-Next GSQ-RCO **IQ3_XXS is 3.00 transformer BPW** and reports task average **92.57 vs BF16 93.12 (99.4%)**, AIME25 **100.00 vs 100.00**, GPQA-D **91.41 vs 91.92**, LiveCodeBench v6 **86.29 vs 87.43**. This makes 3.0 BPW a legitimate **AA~40 candidate arm**, not a certified source-like quant.
- **Important Flash quality caveat:** an independent Hugging Face user reports qualitative degradation on some real workflow/voxel-modeling tests for the official Flash GSQ-RCO IQ3_XXS; DASLab replied that the degradation was unexpected and needed investigation. **P51 rule remains unchanged:** benchmark parity is insufficient for AA~40 certification; require xhigh reasoning/coding/tools/long-context/semantic-continuity tests before promotion.
- **RECOVERED CURRENT — DASLab dense 27B GSQ-RCO strengthens the 3.5-BPW quality thesis:** official **IQ3_S = 3.50 BPW / 11.8 GB**, described as task-lossless: AIME25 **100.00 = BF16**, LiveCodeBench v6 **85.71 = BF16**, GPQA-D **89.39 vs 89.90**, task average **91.70 vs 91.87 (99.8%)**. IQ3_XXS 3.00 BPW is already close, but IQ3_S is the cleaner quality-reference arm for the M1 27B lane.
- **5070 Ti Flash-Next implication:** the weaker RTX 5070 12-GB card already demonstrates **42-45 TG + 378-414 PP at 128K** in Strata's highest-quality currently exposed IQ3 tiers. A 5070 Ti 16-GB should be treated as a **first-class complete Flash runtime candidate**, not merely a prefiller. Any 5070-Ti projection above the measured 5070 table remains an estimate until benchmarked on the user's machine.
- **RECOVERED CURRENT — TensorFold Apple-Silicon reference:** TensorFold publicly reports **Qwen3.8-27B 120-124 TG on M5 Max 128 GB with DFlash2**, versus **27 TG without drafts** for the stated workload. This is stronger-chip evidence only; there is no current planning-grade M1 Max TensorFold receipt, so it receives **zero direct M1 target credit**.
- **TensorFold/DFlash2 mechanism implication:** current DFlash guidance for Apple Silicon says quantized Qwen3.8-27B targets/drafts should use **verify block size <=5** under stock MLX because larger-row quantized matmul becomes inefficient. That aligns with Ishizuki/Splash/oMLX evidence that verifier row width must be tensor/GPU-specific and strengthens the priority of custom Apple7 few-row kernels rather than simply widening speculative blocks.
- **Planning consequence:** do not raise the canonical dual-M1 Flash 40/400 target or single-M1 27B 25-TG target. Add two concrete secondary lanes: (1) **5070 Ti + Strata + DASLab IQ3_S/IQ3_XXS** for practical Flash-Next serving and AA~40 certification; (2) **M1 27B TensorFold/DFlash2-inspired verifier + lookup-copy + whole-chunk recurrent prefill** for research and agent-effective throughput.

### 2026-09-27 12:54 UTC sync-free upper-bound planning / device-clamp update

- **NEW exact-window — vLLM #58684 (`c8d7a7dd13e2b40c013fb6d46be800937e4335fb`):** sparse-attention metadata planning under async scheduling previously did a **blocking D2H copy every metadata build**, including every MTP draft step, because exact per-row `kv_len` lived on device. The fix plans on CPU from a **sync-free upper bound + 32-token slack**, then clamps each work item's exact `kv_end` on GPU from device-resident sequence/layout state. The padded plan is reused across nearby decode/draft steps until the bound no longer fits.
- **Measured transfer evidence (H100 / GLM-5.3-Flash / fp8 KV / MTP-5):** async mean TPOT **11.09 -> 6.86 ms at c=1 (-38%)**, **21.87 -> 17.36 ms at c=8 (-21%)**, **45.04 -> 37.04 ms at c=32 (-18%)**. TTFT also improves; MTP mean acceptance stays ~4.2 and GSM8K is unchanged within run noise. This is stronger-chip/different-architecture evidence only, not direct Apple target credit.
- **P51 rule:** when dynamic exact metadata/state is on GPU, prefer **host-side conservative bounds + GPU-side exact clamp/validation** over a per-step device-to-host synchronization. Make bounded slack a runtime scalar/state, reuse the plan across nearby speculative/decode steps, and fail closed if actual state escapes the certified bound. This directly applies to QSA/index planning, speculative row-count/length metadata, and potentially recurrent/prefix-state admission on Apple.
- **Strict-window scan:** no new qualifying oMLX, mlx-serve, Splash, MTPLX, Ishizuki, Strata, DFlash, DS4, llama.cpp-Apple, DASLab/GSQ, ModelOpt or SGLang primary-lane receipt after the prior boundary. Reddit/community searches surfaced only already-recorded Splash/Strata/Flash threads and no new planning-grade M1/M2 measurement.
- **Target effect:** none. Keep dual-M1 Flash **40 TG @ ~128K / 400 cold PP / ~70% >=40 confidence**, single-M1 27B **25 TG**, and the existing 5070 Ti secondary-lane plan unchanged.

- **Boundary extension checked through 2026-09-27 13:12:54 UTC:** no additional qualifying primary-lane receipt appeared after the 12:54 consolidation. A same-day Ishizuki Reddit comment says Splash was ported into its kernel, but with no new commit/benchmark in this interval it remains watch-only.

### 2026-09-27 17:04 UTC Flash control-path / QSA batching / VRAM-reserve update

- **NEW exact-window — mlx-serve #584 (`42b34e2c7d2d4f6a41e6c0fbf731abb00e7dd31d`):** Qwen3.8-Flash-Next batched decode now launches an async-eval ladder every fourth layer, but only after a deferred **host-filled PLE leaf** has been materialized; evaluating earlier consumed the zero-filled placeholder and changed all 128 tested logits. On M5 Max 128 GB / mixed4-8bit / CPU PLE / MTP off, per-stream decode improved **43.6 -> 46.2 TG** for prose x2, **31.2 -> 32.1** for prose x4, and **41.0 -> 43.4** on an ~8.5K x2 case; serial decode stayed unchanged. **P51 rule:** lazy/asynchronous evaluation is a real several-percent lever, but every host-produced leaf/state has a materialization barrier that must be explicit before an early GPU eval may consume it.
- **NEW exact-window — mlx-serve #580 (`185bfe2cf7352c85c905c17bc0c5d53c7e8c0ee1`):** for **batched** long-context Flash decode, S=1 QSA rows now use the fused split-K sparse-attention kernel instead of a chain of gather/dequant/masked-SDPA kernels. On M5 Max with Q8 KV: four streams at ~11.9K improved **37.3 -> 34.9 ms/step**; around 47.6K the fused arm saved ~**3.0-3.1 ms/step** for four streams and **0.8-1.4 ms** for two; around 95.5K it saved **3.1-3.6 ms** for four streams. A lone stream was neutral/slightly worse, so the floor is lowered only for n>=2. **P51 rule:** QSA dispatch policy must include concurrency/batch topology, not only S and KV length; kernel-chain launch overhead can dominate even when each request contributes only one decode row.
- **NEW exact-window — Strata v0.1.9 (`0680ab633f69deb23ac6c4691737386d459a9843`):** sizing the adaptive expert cache before loading the native output head left only **30 MiB free** for IQ3_S at 128K; the CUDA driver paged GPU memory and the request stalled indefinitely at the first verify window despite GPU showing 100% utilization at low power. Loading the head first and then sizing the cache leaves **480-626 MiB free** with everything loaded; the expert cache is ~8% smaller but decode is not slower (Q2_0 32K measured **78-79 TG median vs 71.7** on v0.1.8 greedy prompts). Startup now warns below **256 MiB** free. **P51/5070-Ti rule:** never size hot expert/KV caches to nominal free VRAM. Reserve post-load headroom for output head, graphs, first-use workspaces, desktop/driver and verification buffers; paging/thrashing can look like 'GPU busy' while forward progress collapses.
- **QUALITY EXCLUSION — Strata experimental speed projection (`9e599c076e2f74a83b8576c5e171f7e99e635062`):** optional control-vector/refusal-direction projection is off by default, costs only 0.2-0.4% per token but reports mean KL **0.063** over 2,557 teacher-forced tokens. This is a behavior-changing intervention, not an inference optimization; keep it **off** for AA~40/source-like certification and performance baselines.
- **Reddit 'silent bottleneck' thread:** direct Reddit retrieval was unavailable at scan time, so no exact quote/number from the post is promoted. Its broad thesis is independently supported by current code: blocking D2H planning sync (#58684), host-filled lazy-state barriers (#584), multi-kernel QSA launch chains (#580), and VRAM paging from insufficient reserve (Strata v0.1.9) all create large losses without changing model FLOPs. Treat the thread as community framing, not evidence.
- **Target effect:** none. Keep dual-M1 Flash **40 TG @ ~128K / 400 cold PP / ~70% >=40 confidence**, single-M1 27B **25 TG**, and the 5070-Ti Strata lane experimental pending exact-hardware/AA~40 certification. This pass lowers confidence that any one roofline metric (bandwidth, FLOPs, nominal VRAM occupancy) is sufficient to predict realized throughput.


### 2026-09-27 17:22 UTC quant-sensitivity / row-invariant verify / hybrid-rollback update

- **RECOVERED CURRENT + UPDATE — mlx-serve #594 tensor-sensitivity map:** M5 Ultra Flash-Next experiments keep head/embed, hyper-connections, router, GDN a/b, attention k/v, indexer, PLE and MTP at 8-bit while lowering GDN qkv/z/out, attention q/o and shared expert to 4-bit. This **mid48** arm cuts S=1 forward GPU time by about **11.2%** and S=4 verify by **4.9%**; its 400-question MMLU-Pro/output-length behavior stays near repeat-run variability, while an all4 arm shows materially larger output-length/runaway changes. **P51 quant rule:** treat GDN qkv/z/out + attention q/o + shared expert as a candidate lower-precision tier, but continue protecting HC/router/GDN-state/indexer/PLE/MTP/head paths. This is a search prior, not AA~40 certification or M1 speed credit.
- **RECOVERED CURRENT — oMLX #4012–#4018 Flash roadmap gives a useful component ruler:** on M5 Ultra/oQ5e at 24K, reported prefill is **3,978 PP with MTP / 4,100 without**, with time split roughly **MoE 39% / GDN 24% / QSA 20% / HC 11%**. The same roadmap calls out MLX command-buffer byte caps, PLE/small-op fusion, hidden gathers/copies and MoE/GDN kernel gaps. **P51 Apple rule:** profile PP by MoE/GDN/QSA/HC/PLE plus command-buffer/host-gap terms before choosing kernels; stronger-chip absolute rates get zero direct M1 credit.
- **RECOVERED CURRENT — row-invariant verification is a correctness requirement, not an aesthetic one:** oMLX #4014 reports Lightning-MTP greedy output diverging from MTP-off on **3/4** realistic prompts at near ties because batched verify arithmetic depends on row count, while a TensorFold row-invariant path is byte-identical to serial on **4/4** of those prompts. P51 verifier certification must compare serial S=1 with S=2–5 verify at logit/token level and keep greedy versus sampled rulers separate.
- **RECOVERED CURRENT — speculation economics are sampling/workload dependent:** oMLX #4021 reports a newer MTP path at roughly **-9.2%** for fixed-depth greedy and **-3%** for adaptive greedy on its M5 Flash workload, while sampled/top-k and one code workload improve. Draft depth/window selection must be conditioned on sampling mode + workload + measured surplus, not promoted globally.
- **RECOVERED OLDER — DFlash #172 hybrid rollback bug:** the HF DFlash loop's normal cache crop can remove rejected attention KV/conv rows while leaving GDN **recurrent state mutated by rejected drafts**. The reporter measures **12–41/384** target-argmax differences under alternate rejection patterns; restoring recurrent state then replaying accepted rows removes the effect. **P51 hard gate:** hybrid rollback must restore every recurrent/conv/temporal component to the committed boundary; attention-KV crop alone is not lossless. Add adversarial partial-acceptance patterns and recurrent-block-boundary cases.
- **RECOVERED CURRENT — vLLM #58894 prefix-hit/DFlash failure independently reinforces the same state-identity rule:** on hybrid GDN, acceptance can collapse permanently to 0% immediately after a prefix-cache hit when recurrent/block geometry is wrong. Prefix state, recurrent checkpoint, draft state and token lineage must share one authoritative geometry, and first-hit transitions must be tested explicitly.
- **UPDATE — Strata #29 long-generation liveness:** an RTX 4090/IQ3_S/262K report sustains ~75 -> high-50s TG before a hard no-progress stall; a newer v0.1.11 attempt is reported to stall again at a different generated-token count. Root cause is open and hardware differs from the user's 5070 Ti, so there is no speed-target credit. **P51/5070-Ti production gate:** add a long-output soak with progress, GPU power/utilization, CPU activity and post-load VRAM/residency telemetry; short 256-token matrices do not establish runtime liveness.
- **Target effect:** none. Keep dual-M1 Flash **40 TG @ ~128K / 400 cold PP / ~70% >=40 confidence**, single-M1 dense 27B **25 TG**, and the 5070-Ti Strata lane experimental until exact-hardware + AA~40 + long-run liveness validation.


### 2026-09-27 18:28 UTC Apple7 command-duration / exact-5070-Ti liveness update

- **NEW exact-window — Splash-M1 1.1 weight-residency correction (c5f93c964e58d3ba45c4e7e617b2e60ccae99b7c):** on **M1 Max 64 GB / Qwen3.8-27B**, removing file-backed weights from the Metal residency set made host-available memory swing by roughly the entire weight footprint while a command ran; on smaller Macs this could push the governor below its 1-GB headroom and deny GDN snapshots, yielding cached 0. Restoring weight residency keeps cache reuse alive; the branch reports ~8K prefill in **61 s**, ~30K in **243 s**, growing-chat cache reuse and a 54/54 smoke eval. This is direct physical evidence in the **~120–130 PP class** and materially strengthens the plausibility of the existing single-M1 **110 PP** target, but the branch/quant is not the frozen P69/AA ruler, so TARGETS is not raised.
- **RECOVERED CURRENT — bounded Apple7 prefill command duration (4083ec6ad33167fe7f0d454b6449ea91f8f2000a):** a full 2,048-row prefill command can take ~12 s around 8K and ~1 minute around 170K on M1, and macOS aborted a long command as ImpactingInteractivity. Dynamically halving isolated work to keep a command around <=5 s is TTFT-neutral in ABBA at 8K (**60.8/60.9 s**) and 30K (**269.0/269.1 s**) and allowed a **7-hour / 229K-context** agent session where the prior build failed at 176K. **P51 Apple rule:** qualify PP with max single-command duration/watchdog health in addition to aggregate tok/s; whole-chunk recurrent work may require an outer command-time bound.
- **RECOVERED CURRENT — Apple7 generic GGUF execution (15abab5b1d2660ef8dc872d5ce57deac14022eaf):** custom simdgroup-MMA GGUF kernels run UD-Q4_K_M Qwen3.8-27B at **31.6 TG** on M1 Max 64 GB with 8K cold TTFT **65.9 s**, close to the fork's Splash Q4 package at ~38 TG / 62.8 s. Treat this as evidence that much of the stock-format gap is kernel/runtime quality rather than an intrinsic GGUF ceiling; no deep-context or AA target credit.
- **NEW exact-window — Strata #31 exact RTX 5070 Ti liveness failure:** Windows / **RTX 5070 Ti 16 GB** / Swift-Qwen3.8-Flash-Next GSQ-RCO IQ3_XXS / Q4 KV / 32K resident KV / spec4 / 5,059 expert slots / ~707 MiB free VRAM hard-wedged **4 times in ~2.5 h**. Generated count froze while GPU stayed 100% at ~69 W and the process remained alive; failures occurred at 13, 130, 218 and 91,058 generated tokens, and cancellation did not recover the single server slot. This is the user's exact GPU class and makes a multi-hour liveness/cancellation matrix a **blocking promotion gate** for the 5070-Ti Strata lane. Raw speed potential is not revised downward; runtime-readiness confidence is.
- **UPDATE — Strata #29:** the same wedge reproduces with Q4_0 after an INT8 run, so do not attribute the failure to INT8 KV. The maintainer stated a cause was known, but no public root-cause/fix had landed by the 18:28:19 cutoff.
- **NEW transfer-mechanism evidence — SGLang HiCache #39726 / e581520c67a921feda4433bc4e4d41f3514a9d06:** page-unified host KV can load back one layer at a time directly from pinned mapping. On B200/PCIe5, quota-16 reaches **39.7–47.8 GB/s** versus a **53.8 GB/s** contiguous-copy ceiling; shipped quota-2 stays ~15–18 GB/s to reduce interference with forward compute. **P51 heterogeneous-state rule:** transfer concurrency is an end-to-end scheduler knob, and imported layers become consumable only after per-layer completion/visibility.
- **SAME-DAY CURRENT — MoEspresso 3 low-memory Flash-Next:** M1 Max 24-core / 32 GB reports **12–15 TG** with BF16 PLE SSD-backed, aggressive IQ2/IQ3 routed experts, K4/V4 old-cache body and a Cache-Prior policy that protects the top two original routes but biases remaining selections toward resident experts. The package retains all experts and demonstrates extreme-capacity streaming, but routing/KV are intentionally behavior-changing and the local 48-question score is below the hosted source row. Keep this as an optional locality/capacity experiment with **zero AA~40 or canonical TG credit**.
- **Target effect:** dual-M1 Flash remains **40 TG @ ~128K / 400 cold PP / ~70% >=40 confidence**; single-M1 dense remains **25 TG / ~110 cold PP**. The Apple7 evidence improves confidence in the existing PP goal; the exact-5070-Ti wedge blocks Strata production promotion until fixed.

### 2026-09-27 23:23 UTC exact-DFlash / TensorFold-0.3.5 / residual-Strata-liveness update

- **NEW exact-verifier convergence — mlx-serve #590 / eca42620018566d4dd0acc3eab9565685b46dd5b:** mlx-serve ports TensorFold's row-exact 4/6/8-bit matvecs, fixed-order multi-row qmm, fixed-split row attention, absolute-position keyed sampling and draft-tree construction. Exact DFlash uses arithmetic whose row result does not depend on sibling-row count; ordinary MTP/serial remain on the faster stock path because forcing exact-row arithmetic costs MTP roughly 30%. **P51 consequence:** P69B13 begins with a cross-diff of TensorFold + mlx-serve + Ishizuki + frozen P69B12 before inventing another shader. No new M1 numeric receipt, so no target credit.
- **NEW TensorFold 0.3.5 architecture:** current-window commits add shared exact verification rounds across concurrent requests, a Flash-Next long-prompt prefill path, message-boundary exact resume and wider quantized lane support. M1-M4 dense Qwen3.8 continues to use row-exact 4-bit/group-64 simd_qmm windows up to 16 rows; M5 lane kernels now cover affine 2/3/4/5/6/8-bit projections. Fresh and resumed prompts share the same tokenizer-derived chunk plan. **P51 rule:** cache identity includes chat-template/tokenizer/chunk-plan identity and fresh/resumed boundaries must match exactly.
- **NEW Strata v0.1.12 root cause + mitigation, but not closure:** the original wedge was traced to a CPU expert-pool sleep/wake race where a late worker could claim next-batch work before publication completed and corrupt completion accounting. v0.1.12 ties jobs to batch epochs and adds a 120-s no-progress watchdog that terminates/restarts the engine. The exact **RTX 5070 Ti 16 GB** reporter nevertheless caught a watchdog event on v0.1.12 after ~45 min, localized to **verify window: the CPU experts of layer 9**; recovery worked automatically. **P51 status:** operationally recoverable, residual liveness failure still present; keep production promotion blocked until a multi-hour zero-watchdog soak passes.
- **NEW LiLiCorr mechanism — SGLang #37462 / 78eee88113510d6b0d70f6978739d0845e2fff0f:** a learned lattice reranker improves joint coherence of DFlash draft slots while leaving target verification untouched. On Qwen3-8B/H100, matched greedy tests report **+9.1% to +14.6% output throughput** vs head-free DFlash and **+7.6% to +21.7% acceptance**. A per-block CPU seq-len mirror costs ~8% and forcing the head outside the captured graph costs ~8.4%, while torch.compile itself is essentially neutral. **P51 implication:** after verifier-cost work, increasing accepted useful tokens per fixed target window is a serious alternative to widening S; host sync and graph placement belong in the acceptance-economics model.
- **UPDATE hybrid speculative metadata cost — vLLM #58638:** Qwen3.6-35B-A3B + DFlash can expand from 4 to 46 cache groups, each rebuilding metadata. Revised grouping 46 -> 17 reports **460 -> 733 TG at c=1 (~+54%)**, +36% at c=32 on B300. No Apple numeric transfer; make **cache-group count / metadata-builder count** an explicit P51 cost term beside verifier forward time.
- **RECOVERED CURRENT draft-vocabulary optimization — vLLM #58578:** on Arc Pro B70, Qwen3.8-27B's MTP drafter repeatedly reads the target's ~2.54-GB / 248,320-row full lm_head. Restricting the **draft-only** head to a 50,521-token list reduces 3-draft step cost **50.7 -> 40.2 ms** and raises **59.5 -> 74.6 TG** at approximately unchanged acceptance; Qwen3.6-35B-A3B reports **147.4 -> 189.8 TG**. The target still verifies/emits over the full vocabulary, so missing draft tokens cost acceptance rather than target expressivity. Add a P51 arm: **reduced-vocab draft head + full protected target head**, independently before combining with draft-head quantization.
- **Boundary discipline:** oMLX #4040 opened before this cutoff but its visible body was edited after **23:23:40 UTC**; defer it to the next scan rather than importing post-cutoff text.
- **Target effect:** none. Keep dual-M1 Flash **40 TG @ genuinely filled ~128K / 400 cold PP / ~70% >=40 confidence** and single-M1 dense **25 TG / ~110 cold PP**.

### 2026-09-28 08:53 UTC Apple7 exact-verifier / Strata-0.1.13 / hybrid-state update

- **NEW direct M1 Max dense27B receipt:** TensorFold issue #48 comment at 00:23:31 UTC reports M1 Max 32-core/64GB, Qwen3.8-27B 4-bit/g64, one stream greedy/thinking-off. Reducing physical simdgroups 16->8 while leaving logical split/reduction order intact lets the exact-row path run. Short generation **16.96 TG serial -> 33.64 TG DFlash2**; 8/8 paired responses have matching token_sha; three Ruby tasks **101.50 -> 68.78 s**; peak footprint 18.57->20.57 GiB, no new swap. The ~6,566-token cold prompt reportedly spent ~61 s in prompt processing, implying about **108 PP**. One paired run and short-context only: strengthens the ~30-TG engineering / ~110-PP single-M1 plan, does not raise the 25-TG canonical ruler or credit dual-M1 Flash.
- **NEW Apple7 physical-vs-logical verifier rule:** TensorFold 0.3.5.1 (beddbb7) and mlx-serve 2496d independently fix M1/M2 failures caused by per-compiled-kernel threadgroup limits (notably ~448 threads for the relevant M1/M2 specialization). Both reduce **physical simdgroups** while preserving the logical arithmetic split and reduction order. P69B13 should explicitly separate these dimensions and fail closed by chip+compiled kernel+shape.
- **NEW oMLX exact Qwen verifier merge:** #4023 / d403e460 makes Qwen3.8 Flash-Next Lightning MTP verify rows reproduce serial one-row arithmetic across quantized projections/lm_head, GDN normalization, dense attention and gathered QSA. Real-model R1..4 checks show max |Δlogit| 0 and MTP-on == MTP-off byte-for-byte. A follow-up found 13/47 2-row windows near the 1,024-key SDPA plan boundary differed before boundary-aware routing (max |Δlogit| 1.29), proving exactness must be certified at runtime kernel-plan transitions.
- **NEW fused exact verify — oMLX #4041 / e15e5b5:** exact MoE/GDN/QSA verify fusion recovers **~+10% MTP decode** on M5 Ultra oQ5e while preserving row equality and rollback state. However a separate oQ6e report shows global per-row exact routing destroys c=4/c=8 throughput (c8 ~199 -> ~105-108); gating exactness to single-stream/small-S restores it. **P51 rule:** dispatch exact verify by chip x quant x shape x S x concurrency, never globally.
- **UPDATE cross-generation exactness:** M3 Ultra exposed a one-ulp GDN beta mismatch (fast bf16 exp vs mx.sigmoid), fixed by 8cc7812. #4050 adds per-device qmv/SDPA/GDN/HC/MoE/QSA/PLE exact diagnostics and finds a sampler-level mismatch: serial greedy picks bf16 log-prob argmax while verify used raw-logit argmax. **P51:** certify emitted-token semantics and near ties on M1 itself; include 1K/4K/8K/16K/64K attention boundaries.
- **UPDATE M1 idle TTFT:** oMLX #4040 on M1 Ultra64GB / 41.8GB model measures first forward **~862–1012 ms after >=2 s idle** vs 20–27 ms repeated. Keep-warm alone does not solve the default-unwired case; bounded wiring + 0.5-s trivial GPU keepalive brings the next forward to ~40–49 ms. Add 0.5/1/2/5+s idle-gap TTFT ruler and separate GPU wake from weight-page residency.
- **NEW Strata 0.1.13 PP:** on RTX5070 12GB + R5 7600 +64GB, 32K PP Q2_0 **572->1290**, IQ3_S **383->1208** through adaptive <=8192 chunks, whole-chunk PLE, llama.cpp MMQ experts and overlapped expert streaming. Some MMQ/chunk changes are not bit-identical (32K teacher-forced same-top1 85.9%, KL0.38 for MMQ vs 89.8%, KL0.33 alternate-chunk yardstick), so this is not AA~40 certification. Two new prompt-path NaN/expert-corruption defects were fixed before the v0.1.13 release creation point.
- **UPDATE Strata exact-5070Ti liveness:** two v0.1.13 stalls at ~46 min and ~21 min show every CPU expert job done and all workers parked while the host waits on the GPU-side layer handshake even though the GPU ring advanced. Free RAM differed ~1.9 vs 8.5GiB, weakening memory pressure as common cause. Watchdog recovery works but one cold restart reportedly took ~15 min. Production gate remains blocked; suspected locus moves from CPU pool toward CUDA/host protocol/synchronization.
- **NEW SGLang real-model hybrid PD parity:** #41378 validates Kimi-Linear PD split across page/DCP/chunk and cached-prefix boundaries with exact tokens + <=1e-3 logprob delta where a valid monolithic oracle exists; heterogeneous-TP exactness is deliberately not asserted. Use the same boundary-oriented, topology-aware oracle design for 5070Ti-prefill -> MLX-import.
- **NEW vLLM recurrent metadata reuse:** #58762 reuses Mamba/GDN batch-level metadata across KV groups and only changes state/block mappings; on B200 Qwen3.6+DFlash 46-group setup, c1 step -40%, output +57%, CUDA API calls 1032->424, acceptance unchanged. P51 scheduler should reuse equivalent recurrent metadata rather than rebuild per logical group.
- **Target effect:** dual-M1 **unchanged** at 40 TG genuinely filled ~128K / 400 cold PP / ~70% >=40. Single-M1 25 TG / ~110 PP canonical stays unchanged, but confidence in the ~30-TG engineering band and ~110 PP ruler materially improves.

### 2026-09-28 10:51 UTC TensorFold-0.3.6 / Strata-0.1.14 / recurrent-cache update

- **NEW TensorFold 0.3.6 capacity lane:** `--ple-on-ssd` leaves Flash-Next PLE on SSD and, on an emulated 128-GB M3-Ultra budget, peaks at **85.6 GiB** while decoding **0.91–1.03x** resident. `--ssd-experts GIB` streams routed experts into a GPU pool; Flash-Next fits an emulated **64-GB** budget at **39.5 GiB peak** with tokens identical to resident, but only **0.31–0.39x resident decode**. Treat as source-identical capacity/fallback evidence, **zero canonical 40-TG credit** until M1 physical results exist.
- **NEW TensorFold M1–M4 PP exactness caveat:** release notes state the 27B prompt-attention path around **8,192 keys** is not bit-identical to one stock MLX call when a chunk splits with a short tail; drafted==serial and resumed==fresh still hold. Adaptive chunk size can also make long-prompt replies differ across machines with different memory budgets. **P51 rule:** freeze/record chunk plan in AA/PP and exported-state lineage; self-consistency is not the same as stock/source-path identity.
- **NEW agent protocol failure:** TensorFold #60 on M3 Ultra / Flash-Next reports complete tool-call markup emitted inside an unclosed think block being swallowed into `reasoning_content`, yielding an empty API turn; **2/128** real agent-trace replays. Add unclosed-think/tool-call recovery and streamed/non-streamed parser cases to AA tool certification.
- **NEW Strata 0.1.14 root cause/fix:** 0.1.13 thread dumps show the residual IQ-model wedge with the host blocked in **cudaMemcpyAsync** on an NVIDIA-driver lock inside `Verifier::fetch_dma`; native IQ packs issued host CUDA DMA/callback calls inside a verify window while the GPU waited on their flags. 0.1.14 makes the GPU copy kernel the default for every pack, avoiding host CUDA calls in-window; IQ3_S measured **45.3 -> 44.8 TG (~1% cost)**. This is a concrete landed fix, but no exact-5070-Ti post-fix clean soak existed by the cutoff. Keep the production gate until the old HumanEval-47/long-degenerate repro passes for hours without watchdogs.
- **RECOVERED CURRENT oMLX #4051:** M3 Ultra Flash-Next rc1 report shows `boundary_snapshot_unavailable ... available_boundaries=0` on multi-turn cache stores and cold reprocessing of repeated 27K prefixes. Whether or not same-session partial-block reuse helps, a durable GDN prefix needs a committed recurrent snapshot at the cache boundary. **P51:** exported/imported state is incomplete without recurrent boundary checkpoint + lineage; fail closed to re-prefill otherwise.
- **NEW SGLang #41165 state-spec design:** predicate-registered linear-attention models can receive Mamba radix-cache extra-buffer leaves from the model spec rather than hard-coded architecture allowlists. P51 state transfer/cache capabilities should likewise be spec-driven.
- **Boundary discipline:** Strata #53 opened at 10:51:11 UTC but its visible body was edited after this pass's 10:51:31 cutoff; defer its sampler-parity claims to the next scan. mlx-serve #605 currently lacks enough isolation/evidence to promote.
- **Target effect:** none. Keep dual-M1 Flash **40 TG @ ~128K / 400 cold PP / ~70% >=40 confidence**, single-M1 dense **25 TG / ~110 PP**.

### 2026-09-28 11:34 UTC 5070-Ti target true-up / Strata sampler / cache-boundary update

- **RECOVERED CURRENT exact RTX 5070 Ti CUDA-v2 receipt — feveromo f2495156 (2026-09-27 20:16 UTC):** exact GB203 16-GB card, Qwen3.8-27B abliterated GSQ-RCO IQ3_S + embedded MTP, Q4_0 target/draft KV, xhigh-capable llama.cpp custom patch. Direct ladder: short **130–131.6 TG**, 15.7K **104.7 TG / 2030 PP** (sampled 111.7 TG), 62.5K **98 TG / 1814 PP** (sampled 96), 92.9K **94.8 TG / 1696 PP**, 128.8K **91.3 TG / 1576 PP**. VRAM peak at 128K ~14.93 GiB server /15.07 GiB whole card. Mechanisms include 2–4-column qmv reuse, reduced-vocab draft head, fused MTP catch-up, distribution-exact Gumbel-coupled sampling, small-query Q4 attention, INT8 prompt QK, glue fusion and faster GDN prompt kernels. **Target effect:** the old 5070-Ti **250 PP** mature target is superseded; TARGETS now uses a context-aware TG/PP ladder. Checkpoint is abliterated IQ3_S and is not AA~40-certified.
- **NEW Strata 0.1.14 measured matrix on weaker RTX5070 12GB:** at 128K, Q2_0 **1208 PP/67.2 TG**, IQ2_XS **1071/59.8**, IQ3_XXS **1015/45.8**, IQ3_S **931/40.5**; 32K PP 1070–1308. Confirms consumer-Blackwell Flash prefill comfortably exceeds the dual-M1 400-PP objective; for 5070Ti-prefill -> M1-decode the bottleneck is state export/transfer, not CUDA prefill compute.
- **RECOVERED CURRENT Strata CUDA eager-module admission — 6609960; NEW 0.1.15 code de19166:** lazy first-use MMQ kernel loading could OOM at 64K/128K after expert cache filled VRAM. Set CUDA_MODULE_LOADING=EAGER before context creation; code costs ~30 MB / ~20–23 expert slots and is accounted before cache sizing. The v0.1.15 release publication itself occurred 9 s after this pass cutoff and is not counted. **Rule:** reserve code/module memory before expert/KV admission.
- **UPDATE Strata sampler semantics #53:** source confirms sampled candidates are penalized before top-k and then `scaled()` applies repetition/frequency/presence penalties a second time after temperature. Greedy applies once. Internal host parity duplicates the same behavior. Add an independently derived canonical sampler oracle; neutral-penalty benchmark rows are unaffected.
- **NEW vLLM #58957 HC fusion:** Qwen4Exp BF16 HC down+SiLU fusion wins on GB300 for M=1–48 (1.1–1.77x micro), loses at M=64, and improves E2E TPOT ~2–4% at c1–16. No Apple/5070 numeric credit; reinforces shape/concurrency-specific fusion dispatch.
- **UPDATE vLLM #52244 hybrid GDN prefix-cache + MTP:** producer snapshots must be written at positions the replay/rewind lookup can actually land on. Prompt-tail-only recurrent snapshots can intersect attention hits down to a previous page or zero. P51 cache/export checkpoint placement must derive from consumer replay semantics, not only producer chunk boundaries.
- **UPDATE vLLM #58815 PLE file gather:** Flash-Next 47.7-GiB PLE access measured ~17.6 rows/step and ~1.6 MiB working set over 800 steps. Dedup + fadvise + preadv staging is ~0.4% of c1 ITL and ~7% at c16 on DGX Spark, with cold 30K TTFT ~2 s over warm. Supports bounded file-backed/staged PLE rather than full residency.
- **Target effect:** 5070-Ti dense lane recalibrated; dual-M1 Flash remains **40 TG@128K / 400 PP / ~70%**, single-M1 dense remains **25 TG / 110 PP**.


### 2026-09-28 13:58 UTC pruned-Coder / agent-protocol / state-mapping update

- **NEW Strata 0.1.16 + DASLab pruned Coder lane:** Qwen3.8-Flash-Next Coder keeps 256/512 experts/layer, still top10 active, retained weights 3.5 bpw, 29.6GB resident transformer shard. DASLab xhigh quality: LiveCodeBench v6 **87.43->86.28 (98.7%)**, SWE-bench Verified **82.8->75.6 (91.3%)**. Therefore specialized code/agent/vision compression, **not source-like AA~40 primary lane**. Strata RTX5070-12GB matrix: 32K **1298 PP/53.3 TG**, 128K **1266/44.0**, 262K **1034/42.8**; a 3090 agent session reached 192K over ~3.5h with zero engine errors. Keep as capability/capacity fallback and pruning research lane only.
- **NEW Strata 0.1.17 closes sampler/protocol defects:** sampler now applies penalties once and uses llama.cpp ordering (penalties -> top_k -> top_p -> min_p -> temperature); greedy unchanged. Anthropic `/v1/messages?beta=true` and late system/developer messages now work, enabling a reported real Claude-Code edit/test flow with KV reuse. Add endpoint/envelope normalization to agent-runtime certification.
- **NEW Strata admission risk #60:** Windows 10, 16GB VRAM +64GB RAM, Swift IQ2_XS/64K: whole-arena cudaHostRegister fails, ~29GiB slices pin, auto sees 9.96GiB free and sizes a 9.28GiB expert cache, then cudaMalloc fails OOM. No diagnosis by cutoff. Add exact-5070Ti Windows admission/fragmentation margin tests; separate from the mid-generation stall fix.
- **UPDATE Strata liveness:** no post-0.1.14/0.1.15 exact-5070Ti clean soak appeared in #31/#29 during this window. Production gate remains.
- **NEW SGLang #41144 recurrent-state mapping bug:** unified-memory short-conv checkpoints used virtual mamba_track_indices as physical slots; cold runs were correct but prefix hits restored stale/foreign state (max |Δlogprob| 0.086/0.120 and greedy-token flips). Translation to physical slots restores bit-exact hits. **P51 rule:** state lineage includes logical->physical slot mapping; never write virtual ids directly to physical recurrent storage.
- **NEW llama.cpp d77dd08 Metal shape-stability lesson:** excluding zero-element tensors from fusion matching made no-output decode graphs pack differently from reserved graphs and triggered allocator re-reserve. Zero-element tensors now preserve structural packing and dispatch zero threadgroups. Add S=0/no-output/partial-accept graph cases to Apple verifier tests. Same commit broadens recurrent rollback/split-replay tests across generated model architectures.
- **UPDATE vLLM #58114 PLE metadata:** builder work -32% to -48% in microbench, but Qwen3.8 Flash E2E c1 is -1.5% while c8 is +5%. Treat metadata optimization primarily as B2-B4/multi-agent work unless B1 wall-clock proves value.
- **NEW EXPERIMENTAL TensorFold #68:** disk-spilled exact conversation checkpoint: 35.6K-turn resume **2.3s vs 26.2s cold**, 35.4K tokens reused, byte-identical output; ~2.2-2.4GiB spill in 0.18-0.19s and 0.24s read on M5 Ultra. Preserve as multi-agent SSD cache-tier experiment, no M1 timing transfer.
- **UPDATE mlx-serve #604/#606:** compact GDN initial-state + accepted-path replay and up-to-16-row DFlash tree substantially improves M5 Max code TG but is checkpoint/workload dependent and not uniformly better than TensorFold. Runtime replay length replaces per-length template specialization. Supports compact replay architecture; no M1 numeric credit.
- **WATCH oMLX #4054:** M5 Ultra oQ5e served MoE is ~2.60ms/step R1 and 5.69ms R4 against byte floors ~1.81/4.17ms, leaving ~0.79/1.52ms theoretical gaps. Profile/roadmap only; measure M1 bytes/bandwidth before transfer.
- **Target effect:** none. Dual-M1 Flash **40 TG@128K /400 PP /~70%**, single-M1 dense **25/110**, RTX5070Ti dense context ladder unchanged.

### 2026-09-28 15:56 UTC exact-5070Ti Strata stability validation + target ladder

- **NEW exact-card post-fix stability receipt:** original RTX5070Ti16GB/Ryzen9800X3D failure box ran Strata 0.1.14 for ~3.5h / three 164-task HE+ sweeps across q4_0 and int8 KV with **zero stalls and zero watchdog trips**; the pre-fix workload had frozen every ~20-45 min. HE+ score reported **153/164 (93.3%)** on both q4_0 and int8. This materially raises liveness confidence.
- **CORROBORATION:** separate RTX5060Ti16GB/64GB host reports a few sustained hours on 0.1.14 with zero stalls/watchdogs. Its PCIe4 x8 H2D (~13.7GB/s) favors lower pcie_frac than x16, reinforcing PCIe-aware expert-streaming policy.
- **UPDATE Strata 0.1.18:** no P51 speed change; update/setup polish plus zero-length penalty-window sampler guard.
- **OPEN admission risk:** issue #60 now has a second similar 16GB/64GB report; no root cause by cutoff. Keep Windows auto expert-cache admission as a separate gate from generation liveness.
- **TARGETS:** added a dedicated Strata/RTX5070Ti Flash-Next section. IQ3_XXS balanced targets: <=8K **100 TG (~75%)**; 32K **95 TG /1300 PP (~75%/~85%)**; 64K **90/1250 (~80%/~80%)**; 128K **78/1150 (~65%/~75%)**. Stretch 128K **90 TG (~35-40%)**. IQ3_S quality lane: <=8K **85 TG (~65%)**; 32K **78/1200 (~65%/~80%)**; 64K **70/1150 (~60%/~75%)**; 128K **60/1050 (~55%/~70%)**.
- **Strata stability targets:** 8h zero stalls/watchdogs **~90% planning confidence**; 24h **~75%**; Windows 16GB/64GB auto admission first-try success **~70%** until #60 resolves.
- **AA planning priors:** IQ3_XXS AA>=38 **~85%**, AA>=40 **~65%**; IQ3_S AA>=40 **~75%**. These are not measured custom-AA scores.
- **Dual-M1 / single-M1 target effect:** none.

### 2026-09-28 17:54 UTC mixed-bit lanes / resident-agent / Strata 0.1.19 update

- **NEW Strata 0.1.19 penalty semantics:** 0.1.17 fixed double-penalty/order, but speculative batches still gave only the first checked token the true history. 0.1.19 gives every checked token serial-equivalent history; non-neutral penalties cost **~1-11% TG** from lower acceptance, neutral requests unchanged. Strata target tables remain neutral/no-penalty rulers; production penalty configs get a temporary 1-11% discount until exact-5070Ti 0.1.19+ data exists.
- **NEW Strata Windows admission root cause:** issue #60 is system **commit/page-file** exhaustion, not the 32-GB shared-GPU-memory figure. 0.1.19 retries a smaller expert cache and warns below 4-GB pagefile; exact host should use System-managed page file before benchmarking. Admission risk downgraded from unknown fragmentation to known host configuration dependency.
- **NEW Strata calibration:** `--calibrate` measures PCIe share, draft depth and CPU threads, retaining only >3% wins; +7.6% on Coder/RTX5070 test PC. Use exact-host calibration, no target credit yet.
- **NEW Strata state-schema correction:** first #57 multi-conversation snapshot omitted indexer per-sequence spare key `idx_dead`. Revised shared core preserves it and passes 30 returns at 2K/40K/120K with exact baseline state/output. At 51,133 cached tokens A->B->A resumes in 1.237s. Canonical P51 state image must include the indexer spare/dead-row state, whole-image fingerprint, pre-write validation and fail-closed transfer failure.
- **NEW TensorFold 0.3.6.2 mixed-bit exact lanes:** dense Qwen MLX affine 2/3/4/5/6/8-bit, groups32/64/128 and per-module mappings now run through exact lane verification; M1-M4 use packed row decoder. M3 Ultra oQ4 mixed 27B: **114-120 code /59-61 chat TG vs mlx_lm34-36**. Strong dynamic-quant mechanism evidence; **no M1 numeric credit** until Apple7 measurement.
- **NEW TensorFold M1-M4 chunk exactness:** split prompts now bit-match one-piece attention at tested lengths; prior two 8192-key short-tail mismatches fixed. Add 8192-key boundaries to P69B13 certification.
- **NEW resident-agent capacity rule from TF #71:** physical M5 Pro64GB + 27B4bit+DFlash2 fits 140,288 one-shot tokens but can retain only ~96-100K conversation checkpoints (~6.1-6.3GiB). Above that, next turns re-prefill for 574-644s. One-shot window != resumable agent window. TARGETS updated so a resident 128K agent counts only when complete continuation state remains resumable.
- **NEW concurrent-prefill starvation from TF #72:** four independent ~16K cold prefills on one M5 Pro serialize and freeze earlier decode streams to ~1.0/1.5/2.8TG; last stream returns ~22.4TG. Strong evidence for 5070Ti cold-prefill -> Apple resident-decode division of labor or mandatory chunk interleaving.
- **UPDATE TensorFold SSD spill ships:** 35K evicted conversation restores in 0.27s vs75s on M5 Max/48GB budget, same reply. Parked-state tier only; active long-context KV residency target unchanged.
- **WATCH oMLX:** HC path is latency-bound with no retained bit-exact win (#4056); prefill transient predictor can overestimate large chunks 10-25x and shed ANE banks (#4057); tiny weight size does not guarantee context capacity (#4058).
- **Target effect:** no dual-M1/Strata numeric speed change. Strata penalty convention + resident-agent definition added to TARGETS.

### 2026-09-28 20:02 UTC Strata 0.1.20 / MoEspresso M1 / handoff frontier update

- **NEW Strata 0.1.20 shared-root checkpoint:** PR #62 pins the deepest common checkpoint and rotates later checkpoints LRU. RTX4070/IQ3_XXS new-chat test with 16,747-token system prefix: **14.898s -> 1.176s (12.7x)**; repeat 1.181s; answers token-identical. It is still one KV arena/one branch, so this is prefix reuse, **not physical simultaneous prefix sharing**. TARGETS now requires actual refcounted shared attention+recurrent+QSA state before common-prefix bytes count once across N resident agents.
- **NEW Strata PCIe-aware default:** PR #44 measures pinned H2D bandwidth and scales `pcie_frac`; RTX5060Ti PCIe4x8 measured **14.1GB/s** and default 0.55->0.30. Keep actual link bandwidth in scheduling provenance; no E2E target credit.
- **NEW Strata hit-rate telemetry:** PR #69 adds per-request decode expert hit rate. Record it with future 5070Ti TG receipts.
- **UPDATE Strata #57 Windows shared-core admission:** 23 MSVC admission tests pass on rebased shared-core helper; impossible allocations denied. Full Windows restore/agent validation still pending.
- **RECOVERED OLDER MoEspresso 3 physical M1 Flash receipt:** 2021 M1 Max 24-core/32GB, Flash-Next 128K, all 512 experts retained in package, 223 resident/layer, mostly IQ2_K routed experts with six IQ3_K groups, higher-precision dense tensors, BF16 PLE selected rows from SSD, KVarN K4/V4 attention state, no MTP sidecar. Physical grid **12.96-15.85 TG**, release cell **15.46 TG**. Cache-Prior 2/2 changes decode routing; small 48-question local score 84.3% vs hosted Qwen 90.7 under different effort/protocol. Strong Apple7 feasibility floor, **zero AA40 or dual-scaling numeric credit**.
- **NEW oMLX #4061:** on M5 Ultra fused Flash attention, rank-one masked QSA remains **3-8% faster with MTP** and **5-6% faster without MTP** at long context than the gathered path selected from 32K by an older M5-Max crossover; masked is also bit-exact. Make QSA plan threshold chip/kernel/context/S-specific. No M1 numeric credit.
- **NEW SGLang #41404 transfer ownership:** any transfer failure that may leave a writer in flight must defer decode KV/page release until all writers drain/ack or timeout. P51 destination import pages stay transaction-owned on failure; failure is not free permission.
- **NEW vLLM #58259 safe continuation frontier:** async resumable turns must resume from **computed - output_placeholders**, not optimistic computed frontier; old in-flight outputs are marked stale and drained. P51 exports/imports only materialized committed state and fences stale old-turn work.
- **NEW SGLang #41235 replay metadata:** replayed committed boundary token keeps original logprob and sampling-mask row; recomputation metadata is not substituted. Include token-decision metadata in continuation lineage where semantics depend on original sampling.
- **RECOVERED CURRENT vLLM #59054:** long-context speculative verify q_len>1 forced onto a low-parallelism 2D attention kernel caused 7-20x per-call slowdown; at 67K, spec serving 16.5TG vs 56.1 non-spec, small-q 3D path 33.7TG. Reinforces context×verify-width attention-plan certification; no Apple target credit.
- **Target effect:** no 40/400 or Strata numeric speed change. TARGETS changed only to distinguish logical prefix reuse from physical multi-agent state sharing.

### 2026-09-28 21:39 UTC CUDA->MLX bridge receipt / acceptance-semantics update

- **NEW TensorFold #77 direct heterogeneous-state receipt:** Qwen3.8-27B CUDA `conv`/fp32 recurrent `rec`/bf16 attention `kv` state maps 1:1 into MLX caches after batch/layout reshaping. ~64KiB/token +150MiB fixed (~1.9GiB @28K). At 28,227 tokens: CUDA FP8 fast prefill **1593 PP /40-of-64 continuation tokens equal**, K/V cosine min .850; CUDA BF16 **469 PP /55-of-64**, K/V .964, recurrent .997; Mac native **400 PP** and different chunk plans agree only 33/64. At 8,925 tokens FP8 import matches all 64 Mac-native tokens. **Bridge layout is feasible; long-prompt fast-prefill numerical drift is the main blocker.** Qualify 32K then96K/128K, within Mac chunk-control envelope, needles+agent replay, committed frontier only. Flash adds QSA/indexer/PLE/MTP state.
- **NEW mlx-serve #614 acceptance semantics:** prompt-lookup/copy drafts under typical acceptance caused agent loops because a point-mass proposal was treated like an MTP distribution. Controlled 12-sample typical-lookup arm had 2 loop-stops and distinct8 .653; exact lookup acceptance removed loop-stops while copy-heavy speed stayed ~240->239TG. P51 rule: acceptance is proposal-distribution-specific; prompt lookup, ngram, MTP, tree etc need valid independent acceptance semantics.
- **NEW vLLM #58784:** padded/unproposed draft rows were verified as token0 after PD resume, giving 71/80 NUL-prefixed sampled responses; explicit rejection fixes to0/80. Every P51 verify row needs validity/proposal mask; padding must be unaccept-able.
- **NEW vLLM #57107:** incidental scalar specialization made acceptance estimator compile 14/3/3 variants; no-specialize collapses each to1. Keep Apple verifier specialization small/frozen and shape-keyed; avoid runtime compile churn.
- **NEW TensorFold #76 M1 agent-loop watch:** no-thinking M1Max/27B+DFlash agent repeated successful repro probes; similar pattern appeared on MTPLX. Thinking-enabled follow-up solved task in13 model turns, 4/4 verifier checks pass. No TensorFold defect proven. Agent AA suite must cover thinking/sampling modes + no-progress guard.
- **NEW Strata #90:** Hermes requests 65,536 output tokens with 70,527-token prompt under131,072 context, correctly gets400 because prompt+reservation exceeds window. Orchestrator must use dynamic remaining-context output caps/compaction; no context-corruption evidence.
- **RECOVERED CURRENT DASLab IQ3_S SWE:** unpruned GSQ-RCO IQ3_S **82.0 SWE Verified vs82.8 BF16 (~99%)**. TARGETS quality prior IQ3_S AA>=40 rises **~75%->~80%**, still not AA certification. IQ3_XXS prior unchanged.
- **Speed target effect:** none. Dual-M1 Flash remains **40TG@128K /400PP /~70%**.


## 2026-10-12 09:07 ET consolidated external research and repo audit

Strict watch advancement: 2026-10-04 22:06:41 UTC -> 2026-10-12 13:07:45 UTC.
Controlling delta: `RESEARCH-WATCH-2026-10-12-0907.md` (also byte-identical `RESEARCH-WATCH-LATEST.md`).
Detailed source audit: `REPO-AUDIT-2026-10-12-PI-VCC-ADAPTIVE-KV.md`.

**Durable methods/results:** (1) RTX5070Ti native IQ3_S 0.1.43 overlap-off 86.4 TG vs default 68.4 on an external 93GB host; A/B `STRATA_ADAPT_OVERLAP=0`, not a 64GB/262K target. (2) External 5070Ti 96GB context receipts: ~99 TG at actual 131K on one system, ~43-53.5 TG at ~258K on another; do not use the old ~90 early-context estimate at full long context or as Swift-1.5 xhigh proof. (3) oMLX merged Splash external-engine integration plus M4 Max TurboQuant/MTP attention improvement; pilot on actual M1 Max, no PP2 TG promotion. (4) Agent sibling cache checkpoint placement may dominate prefill latency; preserve identity-gated committed prefix/recurrent state across branches and restarts. (5) Pi-vcc's no-LLM compaction has semantic-recall risk; manual A/B first. (6) CUDA adaptive KV streaming on 5070Ti dense 27B preserves full pinned-host history and shares phase arenas, but is serial CUDA only and has no proven Metal/Relay bridge. Historical and rebased V2 speed cohorts are distinct.

**Decision:** no source patch, certification, quantified confidence or target change. Canonical `RESEARCH-TARGETS.md` is unchanged. No hardware purchase. Keep Project 51 exact-Q8 verifier P58/P61/P69B3/P69B6/P69B11/P69B12 gates and certified state distinct from the external fleet research.


## 2026-10-12 12:49 ET research and correctness hardening
Boundary: **2026-10-12 13:07:45 UTC -> 2026-10-12 16:49:11 UTC**.
Detailed source/benchmarks: `RESEARCH-WATCH-2026-10-12-1249.md`, also identical to `RESEARCH-WATCH-LATEST.md`.

**New durable rules — no performance target movement:**

1. **Foresight expert identity:** Strata #2134 clean 0.1.43 optional FS mode served 19 wrong expert-byte slots/425,973 verified OK; local invalidation proposal 0 wrong/763,665 OK. Keep `STRATA_FS_SLOTS=0` until qualified; expert cache refill, async RAM copies and adaptive exchanges must carry/verify expert identity and ownership epochs before consumers read any slot.
2. **Agent reasoning budget:** Strata #2141/#2140 identifies Pi llama.cpp provider sending `thinking_budget_tokens` ignored by Strata (reads `reasoning_budget_tokens`). A 109K-token compaction retried 5 times with 26,214 generated thinking tokens each, without a summary. Require explicit adapter field compatibility, observable reasoning-budget enforcement, output/retry caps and full-task time metrics.
3. **Recurrent numerical fidelity:** mlx-serve #815 FP32 GatedDeltaNet state/decay correction merged October 12. Old BF16 rounding made 206/1728 Qwen3.8 Flash heads' decay g=1 and worsened 16K teacher-forced PPL (decode 56.95 BF16 vs 39.76 FP32). Verify P51/oMLX model-specific declared state dtype, decay arithmetic, chunk/decode/verify agreement and typed checkpoint restore. Do not assume another engine shares the bug.
4. **Remote KV epoch/lease safety:** vLLM #61229 controlled failure: producer lease expiry reused KV blocks during pending NIXL consumer READ, 5/5 completions followed a foreign prompt. Never release a state page until writer/reader completion or conclusive cancellation with epoch/fingerprint checks. #61238 and #61248 add fail-fast peer quarantine and fully drained asynchronous writers respectively; treat these as design candidates, not merged Relay implementations.
5. **Full-context quant and benchmark identity:** new Swift1.5 Flash IQ3_S RTX5090/64GB receipt (#2133) is 185.6 short TG and 6639 16K PP with actual agent prompt 14.5K; 131K was only configured. Separate third-party `tomngdev` Swift1.5 IQ3_S GGUF found, with independently modified quant recipe and MTP; fingerprint/quality must precede any promotion. No early-context TG implies 262K TG on the owner's 5070Ti/64GB.
6. **Distributed memory economics:** vLLM #61242 QSA DCP4 increased 8xA100 sparse-KV capacity ~2.18M->7.70M tokens but dropped aggregate TG 915->805 and strict-SLO goodput ~2.0->1.52-1.69 requests/s. Keep PP2 first for TB4 and measure DCP/TP only in exactly matched context and throughput cohorts.
7. **Durable parking and cache economics:** Strata #2119 disk parking validated 14.4K token case with ~435MiB per snapshot; cache writes/restore/idle residency differ strongly from RAM parking. Require versioned, identity-validated atomic snapshots, spill limits, cold-cache and resume correctness; neither snapshot nor micro PLE gathering speed counts as cold PP/TG promotion.

**Verdict:** none of these are direct exact-user 2xM1Max PP2 or RTX5070Ti Swift IQ3_S xhigh 128K-262K physical data. Certified P51 verifier, targets and numerical confidence unchanged. No new hardware recommendation.


## 2026-10-12 16:27 ET research true-up: Strata 0.1.43.1 and oMLX memory-scheduling stack

Strict boundary: **2026-10-12 16:49:11 UTC -> 2026-10-12 20:27:25 UTC**.
Full provenance and URLs: `RESEARCH-WATCH-2026-10-12-1627.md` (identical to `RESEARCH-WATCH-LATEST.md`).

**Operations candidate change, without any numerical target promotion:** Strata **v0.1.43.1** released 17:30:57 UTC. Trial it versus the pinned v0.1.42 baseline, instead of rolling out plain v0.1.43. Overlap is now opt-in across platforms; callback/stream signal affinity, cold-table PLE direct-I/O fallback, Windows long-prompt watchdog, CUDA batch scheduling, short-prompt expert-cache loan, admission/load hooks, and owner RX6800 HIP prefill path received fixes. The release's 5070-class reports are external, often from different GPU/CPU/RAM combinations; run source-like xhigh QA and 8h/24h exact-machine liveness before promotion. Optional Foresight wrong-expert-byte race #2134 remains unqualified (keep `STRATA_FS_SLOTS=0`). Pi `thinking_budget_tokens` compatibility #2140 not established as shipped (explicitly use supported `reasoning_budget_tokens` until verified).

**64GB M1 Max multi-agent lifetime state is an engineering priority:** open dependent oMLX #4478–#4489 stack commits prefill progress to SSD, pauses one decoding or prefilling request without resetting client context, stores exact domain-separated recurrent cache, resumes with sampler/parser/RNG/stop/memory state intact, and distinguishes `context_exceeds_capacity` (never-fits) from memory-wait requests. On M5 Max/128GB, author reports forced 42–44GB tests avoiding previously observed aborts, but these are full-fork results, not independent merged-main 64GB M1 benchmark. **Do not turn on in production until merged and adversarially qualified** against independent M1 Max agent tasks, memory RSS high-water mark, checkpoint roots, model reuse and session epoch tests.

**Flash PLE precision accounting:** oMLX #4476 makes raw 16-bit n-gram table an opt-in quantizer output (disk table ~30 GiB packed versus ~95 GiB 16-bit), and splits resident transformer BPW from SSD n-gram size. No quality benefit yet measured. Preserve separate quant objective for PLE/ngram, transformer sensitive islands, MTP. For M1 64GB require SSD residence and page-cache budget measurement rather than infer physical RAM fit from apparent checkpoint size.

**Speculation-window distinction:** vLLM #61261 Kimi K3 DFlash/DSpark `draft_context_window=32768` restores long-context draft acceptance (128–256K 1.45->2.29) while target sees full context. The feature isn't a Qwen3.8 Flash MTP result. Evaluate draft effective context separately from target context and prove output distribution/correctness. vLLM #61255 reveals speculative scratch-capacity can contaminate logical convolution checkpoint history; Relay state images must record logical length independently.

**Performance provenance only:** RTX4090 64GB Swift1.5 IQ3_S #2156 short decode 88.9 TG, fresh16K 2409 PP, agent14.5K 115.8 TG; no filled 131K/xhigh measurement. Reddit RTX3090 24GB +32GB RAM with original Flash IQ3_XXS self-reports actual ~249K prompt 41.8 TG/1008 cold PP and 121.6K prompt ~59–62 TG/1325 PP, but lacks repeated full agent-quality gates and is different model/hardware. No numerical project benchmark credit. SGLang Q4 roadmap #43885 still notes missing PP decode + DFlash/EAGLE3 interoperability, reinforcing our PP2 experiment rather than proving finished spec decode.

**Unchanged:** dual-M1 Max 128K B1 TG and cold PP engineering targets, Swift 27B single-Mac targets, exact-xhigh custom quant comparison with oQ5e, source-like long context/quality gates, P58/P61/P69B3/P69B6/P69B11/P69B12 verifier and deployment methods. No new hardware purchases.


## 2026-10-13 02:13 EDT research true-up: exact-M1 dense27B, MiniCPM vision, 5070Ti speed class

Exact window: **2026-10-12 20:27:25 UTC -> 2026-10-13 06:13:56 UTC**. Full citations/cohorts in `RESEARCH-WATCH-2026-10-13-0213.md` (= `RESEARCH-WATCH-LATEST.md`).

**One physical-matched M1 Max lane proof added, without target promotion:** oMLX *unmerged* #4496 reports M1 Max 32-core/64GB Qwen3.8-27B greedy DFlash2 + M1-specific verify QMV/skinny QMM/attention kernels at actual 17K/67K/133K **40.4/33.7/24.2 TG** versus upstream **MTP** **31.3/23.8/17.6**. The change is **confounded by draft backend**; at sampled short-code MTP 25.8 exceeds DFlash2 16.4 TG. Source authored on one Mac with a 52GB soft memory ceiling, batch1, tests for kernel parity but full suite not executed. It strengthens prior for independent dense27B per-Mac optimization, not our exact P51 dual-M1 PP2 Swift Flash numeric TG. Require same backend/spec decoding-mode A/B, actual 133K filled context, sampled code quality, cache and TTFT on the owner's Macs before promotion.

**Vision specialist discovered:** OpenBMB released MiniCPM-V 4.7 35B-A3B MoE and 1B. LES lookahead expert prefetch preserves actual router semantics; mixed 4x/16x visual token compression and DSpark are promising for screenshot OCR/video triage. Developer iPhone13+ TG/~3GB *runtime memory* claim is **not** full 35B model residency. Local 5070 Ti, dual M1 Max performance/quality untested. mlx-serve merged #834 image support on October 13, but its Zig runtime does **not support video yet**. Pilot standalone VLM versus current vision pipeline for Playwright image text, OCR, UI grounding and video (only in a backend supporting it). Do not replace xhigh Swift text model or count mobile speeds as fleet targets.

**Strata exactly matching GPU+host class:** #2173 Threadripper7960X + RTX5070Ti16 +64GB, original Flash IQ3_S v0.1.43.1 short **96.3 TG**, fresh16K **3448 PP**, agent14.5K **102.2 TG**; only 65536 configured max and greedy thinking off. Strong hardware-class transfer but no full long xhigh proof on the user's Core Ultra7 265F 64GB Swift. Retain pinned v0.1.42 and compare hotfix 0.1.43.1 end-to-end; #2167 still reports silent tool-output truncation in v0.1.43.1, thus no unconditional upgrade.

**Cache correctness/economics:** Strata #2228 remote screenshot agent with exactly append-only messages can degrade to coarse 32,768-spaced checkpoint restore, repeatedly re-reading 6.8K–47K tokens, 4–17 second TTFT, on v0.1.43.1. Cross-turn state quality must be measured by *exact restored committed frontier and next-turn wall time*, not cache-enabled flag. oMLX #4492 sub-4096 block async-store race caused instant repeat cold-prefill; merged main commits `a789c89a`/`c756df2a` fixed waiting and snapshot. These are distinct runtime defects.

**Spec/agent quality:** optional oMLX #4500 3-bit coarse MTP greedy draft reported +7.8%/9.6% pooled short TG on M4 Max, at ~493MiB extra memory and tie-related output variability; no M1 qualification. Strata #2234 combines QSA+GDN GPU launches per batch on 96GB RTX PRO6000, batch4 268.4->311.7 aggregate TG but not offloaded 5070 or M1. mlx-serve #831 warns approximate `--mtp-typical 0.2 --mtp-greedy-tail` can cause long agent repetition loops and deceptively high TG. Preserve exact acceptance/target-output correctness and exhaustive task/stop/parser checks before claiming speed.

**Precision/fit:** oMLX #4493 M5 Max case reports smaller oQ4e-fp16 model only ~65K workable vs older larger oQ5e ~256K due to prefill transient guard; main fp16 PLE dtype path corrected 2026-10-13, so retest and don't blame nominal quant. **Resident weights < prefill peak, and an advertised context limit is not a runnable long context**.

**Unchanged:** all certified P51 exact-Q8 champions, `CURRENT.md`/ `RESEARCH-TARGETS.md`/ `RUNTIME-STATE.md`, source-like mixed quant frontier/oQ5e comparator, technical requirements for CUDA->Metal state identity, speculative rewind and multiagent isolation. No new hardware purchase.


## 2026-10-13 user chart addendum — MiniCPM full benchmark matrices; Relay PP/TG division

Detailed user-supplied comparison transcription and planning evidence: `RESEARCH-ADDENDUM-2026-10-13-MINICPM-BENCHMARKS-RELAY.md`. **Do not omit the text/agent benchmark table:** MiniCPM-V4.7 35B-A3B scores τ²-Bench **84.65** versus Qwen3.8 27B **66.90** (+17.75 points), but BFCL-v4 **60.06 vs 63.72** and LiveCodeBench-v6 **56.57 vs 63.62** favor Qwen3.8. Vision table likewise includes strong OCR/OmniDoc versus weaker ScreenSpot point grounding (**86.99 MiniCPM 4x vs 93.31 Qwen3.8**). Vendor mixes public reports and own checkpoint evaluations; no exact-user runtime quality certification.

**Architectural correction emphasized by user: RTX5070 Ti CUDA prefill is precisely the intended Relay first stage; the oMLX M1 Max dense27B and sparse35B-A3B decode benchmarks strengthen the separate Metal decoding stage.** The decisive unbuilt piece is compatible GGUF/CUDA->MLX state (KV + recurrent, indexer/conv, version/type/frontier, MTP) handoff on **the same model**; published Strata Flash-Next CUDA PP cannot be relabeled dense 27B or MiniCPM prefill. Measure cross-device export/transport/import TTFT and quality before claiming a speedup. Two independent Macs are independent continuation agents, not doubled one-stream TG.

This user clarification is an addendum, **not a new upstream research scan**. Keep `RESEARCH-WATCH-LATEST.md` cutoff **2026-10-13 06:13:56 UTC** and `RESEARCH-TARGETS.md` unchanged.


## 2026-10-13 07:13 EDT — staged cross-vendor runtime and multi-agent memory controls

**Strict research window:** 2026-10-13 06:13:56 UTC -> 2026-10-13 11:13:33 UTC.
Source provenance, original benchmark regimes, negative results, and links: `RESEARCH-WATCH-2026-10-13-0713.md` (exactly mirrored in `RESEARCH-WATCH-LATEST.md`).

### Remote stage ≠ CUDA prefill -> MLX decode Relay
Strata #2240's open SYCL worker stacked on #1748 demonstrates an experimental RTX5070Ti→Arc Pro B70 network *layer-stage* handoff: two PCs/2.5GbE, OrcaRouter IQ3_XXS, decode 78-108 TG vs 81-104 RTX5070Ti alone, cold 4K PP 1145 vs 2244, teacher-forced KL 0.015 on 1,363 positions. Mixed CUDA/SYCL GDN/QSA numerics require source-like validation; **not** the 5070Ti CUDA prefill → Apple M1 Max MLX state-export/import design. No throughput/target promotion. Preserve shared-logit token-ID KL methodology, exact checkpoint frontiers and ownership proofs. Network RTT cannot serve as a Thunderbolt4 model.

### Apple agent service: batched DFlash and SSD survival, both OPEN
oMLX #4508 moves DFlash from a single-stream side engine into batched engines with paged hot/SSD prefix cache. Author M3 Ultra four-way Qwen3.6 35B-A3B +53% greedy/+100% sampled vs prior DFlash; model families have different ragged/speculation limits, **not** direct M1 27B or dual PP2 evidence. Qualify M1 #4496 kernel compatibility, B1/B2/B4 actual 16K/64K/128K, rollback, sampled tool answer correctness.
oMLX #4509 **replaces** the larger pending #4478–#4489 stack with smaller scheduler SSD requeue and cancellation-progress caching. M3 Ultra 40GB forced ceiling / dense Qwen3.8-27B Lightning MTP 3/3 requests finish vs 0/3 original; cancel/resend 32.5K decode TTFT 80.7→0.5sec, while requeued streams may wait 40–60sec. It excludes DFlash/SpecPrefill/VLM MTP, lone requests and SSD-disabled modes. High-priority per-Mac reliability pilot only after merge and M1 testing, not a shipped/certified M1 feature.

### LES expert predictor ablation matters more than combined headline
oMLX #4507/llama.cpp-omni inspired lookahead expert-pread (predicts next routed experts but leaves actual router authoritative). Offload runtime additionally improves batched expert install and I/O pool. Occamy-1.0 50%-resident warm decode ~14→17.24TG and cold-series ~13.87→16.21TG, but **predictor-only OFF/ON ~15.4 vs 15.6TG**. Do not credit LES for a 23% speedup; dominant win is loading-pipeline I/O batching. Test predictor-only, loader-only, both, steady state, cold state, memory/SSD bytes, actual expert identity separately. No numerical shift for Flash Swift or either owned Mac.

### Saved state compression must not silently sacrifice recurrent fidelity
Strata #2247 opt-in `--session-state-codec bf16`: GDN/conv/PLE/indexer state payload 118,063,152→59,031,600 bytes, but a 63.5K checkpoint file 1205.3→1087.2MB (9.8%) because KV is not compressed. CPU-side BF16 saved state is widened to FP32 for compute; lossy relative-state error up to 0.3891% sampled; 32K needle tests far from coding/long-continuation certification; old readers reject format v2. Keep **FP32 serialized recurrent authority** for certified Project 51; consider a separate approximate/durable tier only after output-logit KL, xhigh tool tasks, 128K–262K resume, multi-checkpoint and rollback controls. Do not confuse disk-save codec with KV streaming/quantization or BF16 runtime recurrence (previous mlx-serve FP32 GDN bug).

### File/heap accounting and agent APIs
Strata #2253 glibc allocator can retain freed 16MiB conversation chunks in RSS despite evictions, leading to needless loss of parked sessions; opt-in `malloc_trim` plus evictable-budget check is a research candidate, not released. #2243 page-cache discard under `--drop-file-cache` reclaims 50–57GiB on a 125GB RAM V100 host only when experts no longer need the model file; **not free VRAM or safe for Flash file-stream modes**. Evaluate system commit, pinning, page cache versus active allocations independently on 64GB Lenovo.
oMLX #4510 documents silently ignored `no_repeat_ngram_size` and `ngram_window` OpenAI Chat fields, proposes processor/fail-explicit behavior. As in Pi→Strata thinking-budget alias, client/provider settings must be asserted **effective**, not merely sent. HTTP Responses/Messages remain unsupported in PR's own coverage.
TencentDB-Agent-Memory commit Oct13 07:37 UTC v2.0.3-beta.1 adds optional decision-gated skill selection and proxy session transcript logging; unmerged MCP #1642 adds read-only authorized skill/L2 scene tools. Treat as optional Pi app-memory layer, retaining GitHub as source of truth and testing stale/conflicting memory, identity boundaries, overhead and credential routing before fleet use.

### New merged correctness inputs
vLLM #60797 fixes Mamba2 speculative checkpoint saved convolution inputs older than logical `conv_kernel_size-1`, leading to 6/24–13/24 wrong answers in different controlled cached tests and zero after. Durable Relay export must distinguish speculative scratch capacity from committed logical history. vLLM #60602 merges Ampere FP8 QSA KV; benefits from retained prefix capacity, not a same-cost decode TG uplift on 5070Ti/M1. llama.cpp #30397 merges Flash-Next MTP image-embedding acceptance, limited smoke validation. oMLX #4472/#4464 merge PLE gather micro-optimizations without full-model TG improvement.

**Unchanged:** frozen certified P51 exact-Q8 verifier, dual-M1 PP2/TB4 ~128K 40TG/400PP planning ladder, single-M1 27B centers, 5070Ti/64GB Swift IQ3_S context ladder, and custom source-like xhigh Flash quant ~3.3-3.6 transformer BPW with oQ5e reference. No new hardware purchase and no exact-machine experiment ran.


## 2026-10-13 11:37 EDT — multi-agent scheduling, cache and correctness hardening
**Strict research window:** 2026-10-13 11:13:33 UTC -> 2026-10-13 15:37:36 UTC.
Full new/recovered-source attribution: `RESEARCH-WATCH-2026-10-13-1137.md`, identical to `RESEARCH-WATCH-LATEST.md`. No certified or target promotion.

**Scheduling, not just decode TG:** Strata #2275 reproducibly measures 2x2080Ti/96K layer-split concurrency: old live request slows ~36.6->3.67 TG during another's full prefill; 4x96K requests have TTFT 51.1/102.9/154.6/206.4 seconds because reads serial, layer-split batch emits only one token per row without MTP. This is a topology-specific finding, not a performance prediction for owned Macs or RTX5070. Keep independent agent lanes preferred until physical full-turn concurrent proof for PP2/Relay.

**Cache parking write amplification:** Strata #2264 logs 1418 parks of one 100–185K agent conversation, copying 2251.9GB host RAM, with 4.7% later reused and 1548s spent copying. Opt-in park growth gate #2265 reported -66.7% bytes on controlled test; neither merged. Add copies-written/read, park version ages, reclaim and agent TTFT to telemetry. Cache efficiency is not only reused prompt tokens.

**Safety / recurrent numerical correctness:** SGLang #44070 host→GPU HiCache load-back pages were published before async H2D complete and transferred to decode: 29/30 checksum mismatches under repro, 0/84 with early send disabled. Unmerged #44081 blocks send for batch with unfinished load-back: 29/30->0/30, at 54ms later sending for affected 100K prefix. SGLang #44076 Qwen3.8-27B GDN 64-token chunk boundaries moving with concurrent batch changed 21/24 outputs; only model-relative absolute aligned chunk ends reliably prevent this. Relay canonical checkpoint must include exact QSA indexer/keys, GDN state, logical frontier, epoch and transfer completion fences. Require same prompt output across cold, cached, SSD resume, divergent prefill chunks, two-agent interference.

**Provider/tool API privilege correctness:** Unmerged Strata #2285 exposes late system/developer messages downgraded to user role; #2284 tools whose declared string parameter looks numeric can be coerced to number when alias processed; #2286 image cache can release ownership before embedding copy. Treat authority role, tool namespace/parameter type, vision buffer ownership and API controls as explicit reject-on-failure Pi/agent probes, not assumed protocol compatibility. #2290 only fixes reporting of cache_created_input_tokens, not actual inference/cache.

**Hardware/runtime methodology:** Strata #2281 official 0.1.43.1 loses ~20.5–22% TG against 0.1.43 on specific 2x3090 layer split, forced overlap cannot restore; independent CUDA single-5070Ti v0.1.43.1 candidate remains unproven but not disproven. llama.cpp #30449 56GiB single pinned allocation fails on Windows, silently falls back pageable; proposed 4GiB chunks increases RTX5090 coding decode 37.76->62.73TG at 16K but engine-specific, not direct Basalt/Strata effect. Check *actual pinned bytes* and pagefile, not requested memlock. llama.cpp #30460 11.5bpw BF16X is experimental near-lossless-sensitive-small-tensor candidate, not replacement for ~3.3–3.6bpw Flash expert quants.

**Basalt newly tracked:** specialized Linux NVIDIA sm120 Flash-Next Strata fork, code-tested conversion includes Swift IQ2_XS layout, community converted Swift1.5 IQ3_XXS. No validated Swift1.5 IQ3_S actual 262K xhigh on owner 16GB/64GB. Basalt #1 (older, fixed by commit 5b7eff1) saw parallel Pi sessions share retained K/V across ownership boundary; begin test with `--parallel 1`, then deliberate two-agent private nonce/tool isolation with conversation cache. `--parallel 4 --max-context 262144` divides capacity to ~65K per slot unless expensive full slot context requested. In this window Basalt main commit 92d9e2f308 only rearranged docs; earlier Oct13 GDN checkpoint async updates preceded research cutoff, not new.

**Unchanged:** M1 Max two-lane independent 27B and experimental PP2/TB4 exact verifier paths, 5070Ti native Swift Flash IQ3_S deep-context pending fit/quality tests, oQ5e baseline quality comparator, 40 TG/400 PP dual-M1 planning target and its confidence, frozen P58/P61/P69B3/P69B6/P69B11/P69B12, canonical `RESEARCH-TARGETS.md`, and no new hardware requirement.


## 2026-10-14 07:19 EDT — Strata official Metal/0.1.44.1, oMLX merged batching/parking, exact context
**Research window 2026-10-13 15:37:36 UTC -> 2026-10-14 11:19:19 UTC.** Details, author cohorts, negative controls, source links: `RESEARCH-WATCH-2026-10-14-0719.md` (byte-identical `RESEARCH-WATCH-LATEST.md`).

**RELEASE baseline:** Strata 0.1.44 Oct13 19:26 UTC and 0.1.44.1 Oct14 00:13 UTC shipped. Next owner Linux RTX5070Ti/64GB A/B candidate **0.1.44.1**, with v0.1.42 and v0.1.43.1 pinned comparison for regression. 0.1.44 supports original Flash/Swift on PC and new optional NVFP4 for RTX50, with source-reported 4,995-position teacher-forced same-top1/KL values (original IQ3_S 87.7%/0.144 vs NVFP4 92.1%/0.070; Q8_0 base), not model-quality/task claims. Windows RTX5070 *non-Ti* async-adapt +4-5% on Q2_0 and pin-on-need prompt +4.4%; not headless Linux Swift proof. Foresight #2134 race claimed fixed in release but FS remains disabled until owner adversarial identity test.

**NEW official Strata Metal candidate:** 0.1.44 Mac engine supports Apple Silicon M1-M5 and GGUF **original DASLABS IQ3_S**; official upstream release only M5 Max 128GB + M4 mini 32GB before M1 community #2366. **Mac Swift and Coder NOT yet supported**, serial request only and initial release's measured context max 32K; do not confuse with separate older Strata-for-Mac fork's M2 Max 96GB IQ3_S at actually filled 256K (21.13TG, 168.1PP, 61.6GB peak). Official Mac docs show IQ3_S 54.8GB resident file-backed experts/~63GB steady estimate, recommends **96GB Mac**; 64GB Mac must stream or have dangerous pressure, with streaming anonymous footprint cap of 60% RAM, no derived 128/262K throughput. New M1 Max 32GB **Q2_0** SSD-stream test #2366 reported 10.6 short TG/223.7 fresh4K PP/228.6 16K PP, no IQ3_S direct result. Sushi-3bpw M1 Max64GB ~32TG/~350PP is a different quant and engine, not a DASLABS or Swift speed receipt. Existing oMLX M1 Max dense27B oQ4e PR #4496 open; ~24.2TG at 133K DFlash2 is a separate architectural lane.

**oMLX UPSTREAM MERGES, not tagged stable release:** #4508 batched DFlash merged Oct14 05:03 UTC, supported Qwen3.8 draft rows share scheduler and hot/SSD cache; #4509 SSD requeue/cancelled-prefix rescue merged Oct14 05:53 UTC but **does not park DFlash/SpecPrefill/VLM-MTP or lone request**. Combined performance benefits cannot be assumed. #4526 merged Oct14 05:40 UTC fixes padded Qwen right-pad/both-bound mask so invalid padded positions no longer update GDN, tiny 3/7-token state-test errors 0.006195/0.005253 -> exact. Critical when testing concurrent mixed-length Qwen3.8 or original Flash. #4518 OPEN per-key cached-KV namespace, excluding some preprocessing caches; full multi-agent tenant isolation still unqualified. #4516 OPEN nonfinite FP32 GDN snapshot validation; #4525 OPEN DSpark anchor/Markov draft correction after #4508.

**RTX 16GB + 64GB updated receipt:** community #2404 Oct14 10:09 UTC, RTX4080 SUPER/7800X3D, original IQ3_S Strata0.1.44.1, configured 192K q4_0 KV, short chat 88.6 TG, agent 98.1 TG, fresh32K 3489PP. The longest separately observed real agent context was only **~90K with 97TG**, NOT filled 192K or 262K. Different GPU/CPU/quant/KV from owner. `--vision-cpu` changed expert VRAM headroom greatly in this one reporter's comparison; admission mode must be controlled.

**Basalt host admission:** Oct13 20:44/21:02 UTC commits now reserve post-start serving buffers before filling expert RAM copy; safer on 64GB Lenovo but possibly less expert residency. No new exact Swift1.5 DASLABS IQ3_S 262K measurement; earlier cross-agent KV retained ownership leak remains a high-priority 2-agent adversarial test even with its prior fix.

**Other architecture checks:** Strata #2351 OPEN quant-safe KV suffix reuse / dense recent checkpoints / state ladder for edited histories; small needle score shift (0.750→0.792 ±0.042) statistically inconclusive and potential stale cache dangers. #2384 OPEN retains slot checkpoints across solo-batch paths, avoiding unnecessary re-prefill. #2399 OPEN elastic VRAM with growing KV. Sushi added media-keyed SSD prefixes, already released v1.2.3 FP32 decay with optional compact state; no DASLABS IQ3_S direct transfer. DS4 default Oct7, pi-vcc Oct12, adaptive-KV fork Oct11 unchanged.

**Research target movement: NONE.** Certified Project51 exact-Q8 verifier and PP2/TB4 hardware gate intact. No user hardware run, no new purchases. Next active work: Lenovo Strata0.1.44.1 versus Basalt source-matched Swift/GSQ IQ3_S with actual 16/64/128/192/262K; M1 two independent oMLX dense27B lanes plus M1 kernels, test merged batched DFlash and memory requeue separately; experimental original DASLABS IQ3_S via Metal with fit/headroom first; Relay exact KV/GDN/QSA/indexer/draft/ownership and agent auth isolation.


## 2026-10-14 11:26 EDT — no-new-upstream checkpoint, recovered PLE and WSL diagnostics

**Window:** 2026-10-14 11:19:19 UTC -> 2026-10-14 15:26:39 UTC.
Evidence details, scope, dated-source labels: `RESEARCH-WATCH-2026-10-14-1126.md` (mirrored `RESEARCH-WATCH-LATEST.md`).

**No new qualifying upstream events during this four-hour window** in searched creation dates of Strata, oMLX, Basalt, Strata-for-Mac, Sushi, llama.cpp, vLLM, SGLang, mlx-serve or TencentDB; checked selected default branch heads unchanged after 11:19 UTC, and Strata latest released v0.1.44.1. Already-merged oMLX #4508 batched DFlash and #4509 SSD requeue remain merged, and #4496 M1 special kernels / #4518 KV namespace remain open. This is a *negative update*, no new benchmark evidence.

**Recovered older #2239 diagnostic:** On Oct13 a 2xRTX2080Ti/157GB rig mistakenly attributed 135–213ms/window to a GPU GDN `hc0 norm` kernel. The real bottleneck was a 28.8GiB PLE/n-gram lookup table on HDD/mergerfs, only ~222 rows/s random 4KiB. Moving PLE entirely into available host RAM changed decode from 9.3–11.6 to 80.6–86.8 TG and 5K PP 640.8->1070.3, same build/hardware. It is **not** an 8x generic optimization. On owner's 64GB machines full PLE RAM residency may not fit; diagnose SSD random lookup latency, hot-row cache, host wait, GPU kernel and PCIe/Metal offload **separately**, and prefer NVMe PLE instead of HDD. The issue was already investigated before prior research cutoff, not newly created.

**Recovered older Oct12 Japanese 64GB WSL example:** RTX5070 12GiB + RTX5060Ti 16GiB, Strata0.1.41, original DASLABS IQ3_S, 40,960 max context, short chat 39.8/44.9/52.2 TG. Initial long request had Windows real free RAM 14.36->1.46GiB, WSL vmmem 41.48->54.05GiB, WSL Cached 5.66->18.41GiB while Linux MemAvailable stayed ~17.8GiB. MemoryHigh=42G/MemorySwapMax=0 cgroup experiment completed one 14K request, Windows min free 10.58GiB, but neither a hard limit nor a 262K model/quality result. This **WSL host accounting trap is not a native-headless-Linux result**; if using WSL, monitor host Windows physical free and vmmem in addition to Linux; native Linux needs pinned allocation/page-cache/SSD fault accounting. Source: https://murasan-net.com/2026/10/12/strata-qwen-flash-next-iq3s/

**No target/provenance movement**: certified verifier stack, RTX5070Ti Swift IQ3_S xhigh long context, original DASLABS IQ3_S experimental fit on M1 Max64GB (Strata Metal recommends ~96GB), two independent dense 27B M1 lanes and two-host PP2/TB4 128K 40TG/400PP planning target unchanged. No new hardware recommendation.


## 2026-10-14 13:52 EDT — merged remote KV safety, compact descriptors and SYCL IQ3 speed

**Strict window:** 2026-10-14 15:26:39 UTC -> 2026-10-14 17:52:46 UTC.
Detailed watch/provenance: `RESEARCH-WATCH-2026-10-14-1352.md` (exactly mirrored in `RESEARCH-WATCH-LATEST.md`).
All significant changes are **merges of older PRs**, not newly created features or performance data from owner's hardware. **No source-like xhigh/target/verified hardware promotion.**

1. **Remote transport cancellation cannot revoke an in-progress write.** vLLM #59790 merged Oct14 15:31 UTC after real NIXL1.4.1 UCX/TCP CPU tests showed old wait-mode cancel acknowledged running 512MiB WRITE in 5/5 trials even though all bytes subsequently arrived. Producer fix holds pinned blocks and postpones AbortAck until all NIXL WRITEs terminal; no forced cancel after deadline, so live hung peers may pin forever. Remaining consumer issue #61532 and no RDMA/GPU verification. Project 51/Relay must prove per-block write/read completion, ownership epochs, exact checkpoint identity, and no transfer/use-after-reclaim even on peer abort/restart/timeouts. Apply transport semantics, not copy vLLM C++/Python path blindly.
2. **Region-oriented KV checkpoint transfer.** vLLM #61032 merged Oct14 16:07 UTC, replaces millions of per-block NIXL descriptors with strided (addr,len,dev,stride,count) region records. Qwen3-8B/GB300 TP2→TP1 startup handshake 2255→118ms and cold first request 2656→425ms; warm request unchanged. Good Relay export/registration design inspiration but not transfer bandwidth or M1/TB4 TG proof. Preserve logical block indices, mixed DRAM/VRAM region typing, and source PP shape compatibility.
3. **GPU-specific IQ3 decode improvements are nonportable.** llama.cpp #29107 merged Oct14 16:41 UTC with persistent reordered IQ3_S/XXS layouts for Intel SYCL Arc Pro B70: dense 27B IQ3_S 9K TG 12.30→21.59, 64K 9.76→14.92, 126K 7.88→10.93; prefill flat. Metal M1 Max and CUDA RTX5070Ti do not gain these results automatically. Explore reorder-aware Metal kernels only under measured win, load-time cost, exactness and additional resident-weights budget controls.
4. **Cache keys must encode execution identity.** SGLang #42818 merged Oct14 16:50 UTC; separates worker-local LoRA KV block IDs from canonical adapter/cache-salt/token lookup keys, with 1531 Rust tests but no serving GPU E2E. Distinct model weights, adapters, quant and agent security domains must not share stored prefix credit by accidental buffer-ID/name reuse; even same public adapter name needs weight-version identity.
5. **Benchmark decomposition tooling:** vLLM #61339 merged ~17:52 UTC implements exact-shape model-forward bench, separate from real serving TTFT and agent latency; use it as method precedent not a hardware speed receipt.

**Negative checks:** no fresh newly created matching PR/issues inside this narrow window for watched repos; no new Strata/oMLX/Basalt/Sushi/Strata-Mac/pi-vcc/adaptive-KV/DS4 default head since prior 11:26 EDT research pass. Strata v0.1.44.1, oMLX merged #4508/#4509 are already documented in earlier Oct14 watches. No verified DASLABS original or Swift IQ3_S actual-filled 262K xhigh on owner 5070Ti or exact M1Max64GB, nor certified cross-M1 PP2.

**Unchanged:** exact-Q8 promoted P58/P61/P69B3/P69B6/P69B11/P69B12 verifier, planning target 128K ~40TG/400PP for future 2xM1 PP2, 27B per-Mac responsive agent lane, Strata v0.1.42 pinned versus v0.1.44.1 candidate and Basalt/Linux, and original DASLABS IQ3_S memory-fit trial on M1 Max versus Sushi 3bpw. No purchases or physical device-side tests.


## 2026-10-14 16:44 EDT — mapped Apple weights, 128K drafter crossover, gfx1030 timeout safety and deep-context validity

**Strict window:** 2026-10-14 17:52:46 UTC -> 2026-10-14 20:44:16 UTC. Full source-specific distinction NEW/UPDATE/KNOWN and methodology: `RESEARCH-WATCH-2026-10-14-1644.md` and `RESEARCH-WATCH-LATEST.md`.

**NEW Apple memory candidate, unmerged:** oMLX #4541 mapped-weight file-backed MLX views reduced M2 Max32GB 22GB MoE process footprint ~23GB -> ~2–2.6GB and load ~13->2s, but first-request prefill 540–1000 -> 143 PP; a model exceeding the wired limit does not gain admission. Exact M1 Max64GB DASLABS IQ3_S/Swift fit and source-like reasoning still unmeasured; never confuse phys_footprint with total physical working set. No automatic checkpoint realignment.

**NEW actual-filled 128K dense-model speculation warning:** mlx-serve #853 on M4 Max128GB / Qwen3.8-27B shows DFlash2 default materially underperforming MTP-only (`--no-drafter`) at actual 128K: 4bit prose/code/recall TG 9.9/18.1/11.6 vs 19.1/26.0/23.5; 8bit 6.8/13.0/10.6 vs 13.2/22.2/16.3. Two sampled runs/arm and other hardware; M1 27B needs own crossover test. New mlx-serve #852 M5 Ultra B2–B5 DFlash-to-plain sticky-yield fix nearly doubles synthetic short request aggregate with zero proved M1/long-agent benefit.

**NEW actual-filled 352K but wrong target cohort:** Strata #2482 RTX5080 16GB+128GB Windows, UD-IQ4_XS, Strata v0.1.44, 352,130-token real conversation, TAIL_SKIP=7 warm decode ~60 vs 56.5 TG; tiny sample, no quant quality proof and changed hit-rate denominator. Not RTX5070Ti/64GB, IQ3_S or Swift. Sushi #44 user M1 Max64GB 25 TG at 11,855-token observed prompt despite `ctx-size 248000` is NOT a filled 248K result.

**UPDATE release stability and RPC transaction:** Clean Strata0.1.44 #2134 Foresight 3,032,938 slot checks/0 BAD vs 0.1.43 19/425,973; optional FS still needs user-specific gate. Older gfx1030 2xRX6900 PR #2226 persistent HC revised Oct14 to fail loudly/reset on barrier timeout instead of silent indefinitely poisoned logits; reported -2.7%/-6.1% 4K/32K verify-window time, not a validated owner's RX6800 gain. Official Metal M2 multi-token GDN corruption was fixed in 0.1.44.1 *before* the latest cutoff; Oct14 19:15 follow-up still sees small-Mac prompt-buffer arena failure. Do not recommend official Metal M1 IQ3_S without real parity+fit.

**NEW/updated state provenance:** llama.cpp #30541 (opened just before cutoff) exposes 1/32-size on-device quantized KV checkpoint copy, PR open, CPU/OpenCL fixes; SGLang #44140 unmerged prefix-overwriting DSA indexer transfers; vLLM #61658 stale shared-secondary-tier negative cache. oMLX #4540 pooled MTP prefix unit/activation-seam fix, #4539 Qwen thinking-budget close-pattern repair; both open, model-qualified. mlx-serve #815 f32 GDN decay fix is recovered Oct12 merged evidence, not new. Basalt two Oct14 commits state self-converted packs slower than official without paired numbers; pi-vcc #53 host-specific agent directory. No novel validated target Swift IQ3_S/Byteshape quant or direct dual-M1 PP2 receipt.

**Planning unchanged:** mature dual-M1 Flash ~128K B1 40 TG / 400 cold PP remain nonphysical engineering targets. Pin exact model/post-train/quant and filled context, report session retention, mixed-token PP+TG and 3–5 Pi solves, test MTP/DFlash selection, mapped weights, corrupted GDN/quantized KV, authority/tool-call replay, and abort/write fences. Certified verifier code/tests, frozen targets and hardware ranking are preserved; no user equipment benchmark ran.

## 2026-10-15 07:16 EDT — exact-GPU Swift receipt, 64GB admission gate, multi-agent checkpoint retention

**Window:** 2026-10-14 20:44:16 UTC -> 2026-10-15 11:16:24 UTC. Full detailed evidentiary watch `RESEARCH-WATCH-2026-10-15-0716.md` (exact mirror `RESEARCH-WATCH-LATEST.md`).

**NEW near-user GPU evidence — Strata #2580 OPEN:** actual RTX5070Ti16/Linux original **Swift-1.5 ukisai GSQ-RCO IQ3_S** 0.1.44.1 on Ryzen5800X3D/80GiB DDR4 (76.5GiB usable, >3GiB swap): actual fresh 127,605-token prompt 2,902PP+66.3TG over only 256 out n3; 1,034,541-token needle in519s ~1,967PP, simple recall 9/9, NO long reasoning/quality/concurrency; separate 262K native context saves **9.29GiB pinned KV vs 1M YaRN** (12.38->3.09GiB) and speeds short decode ~6%, with host expert arena46.84GiB and 325MiB engine VRAM headroom. Owner 64GB fit NOT proved. Community #2617 OPEN shows default ROUTE_TAIL_SKIP=7 off ~22-25% slower short TG but no text-pinned fidelity, spec5 and adaptive MTP regress on this cohort; #2621 original IQ2_XS faster but smaller max context and different source-quality tier.

**Pi agent/Strata:** #2527/#2528 OPEN draft 3xA4000 multiclient slot active-row and cache-affinity policy restores 37K turn cache and ~14->1s after side request; #2569 CLOSED duplicate (prefix-guard #2384 remains OPEN); don't cite #2569 as merged feature. #2529 adaptive-window OPEN RTX5070Ti negative. #2619 gfx906 120K fresh GDN state hashes non-reproducible yet output identical, not proven wrong answer.

**Apple:** Sushi **v1.2.4 shipped Oct15** with faster 2.6bpw expert kernels, no-MTP decode ~5%, 32GB SSD 2bpw actual250K admission and image cache, not M1 IQ3_S; Sushi #50 decode-end SSM checkpoint missing beyond persisted KV, and #52 presence penalty silently disables MTP. mlx-serve #855 M5Max64GB 3.3bpw default fails requests due to 8GiB wired margin but reporter confirmed `--wired-margin-gib 2 --skip-mem-preflight` admits with ~2GiB+ dynamic request headroom; 31K PP1253, decode68.9 but M5 not M1. Official Strata Metal #2338 OPEN M4Max64GB resident IQ3_XXS via split MTLBuffers gets ~73TG short MTP and parity, no >32K M1. #2620 OPEN M2Max cold shader precompile lowers first TTFT 26->16s but no warm speed delta. oMLX **v0.7.1.dev2 Oct15**, #4553/#4554 MERGED improve hybrid-KV estimation, transfer watchdog and post-free long-prompt guard. oMLX #4541 OPEN mapped read-only loader has Oct15 evidence of silent dropped sanitize writes/incorrect outputs; DO NOT use without parity. #4559 truncated tool-call finish_reason bug OPEN.

**Relay/hybrid state:** llama.cpp #30574 OPEN draft-state persistence improves Qwen27B restored MTP acceptance37->49%; llama.cpp #30502 reveals 32 MTP checkpoints ~37GiB vs5GiB at262K on dense27B; SGLang #44462 OPEN QSA/indexer omitted from host budget; SGLang #44369 open abort waits indefinitely on nonterminal NIXL handles. These are design/correctness alerts, no measured TB4 handoff. Glyd custom original Flash-Next mixed quant / closed-core BUSL single-queue (4080S ~117 precise short TG / ~4KPP at26K), relevant optional standalone benchmark, NOT Swift1.5 alternative or 3-5 agent throughput.

**No target updates/no purchases/certified code changes.** Native 262K Swift1.5 64GB admission benchmark on owner highest priority, then two-private-nonce agent isolation and 128K sustained xhigh success, keep 2-M1 physical PP2/TB4 40TG/400PP target unproven. Strata latest released v0.1.44.1, Basalt no default-head commits in window.

## 2026-10-15 12:39 EDT — Apple Pi-turn cache continuity, deep-context tail-skip fidelity, actual M1 slab prefill and Basalt state safety

**Window:** 2026-10-15 11:16:24 UTC -> **2026-10-15 16:39:21 UTC**. Detailed open/merged/status/cohort evidence is dated file RESEARCH-WATCH-2026-10-15-1239.md, byte-identical to RESEARCH-WATCH-LATEST.md. No source code, verifier or target changes.

**Big new agent wall improvements OPEN, not merged:** Strata #2631 Metal M2Max64GB original IQ3_XXS 17,616 prefix-token restoration after side request TTFT 57-59s->0.7s, with #2338/#2503 prerequisites. Strata #2640 native262K RTX5070Ti/76GiB Swift IQ3_S log-grid conversation checkpoints branch at90K read73,720->23,373, prompt23.9->8.2s (cold and basic retry same). Strata #2528 policy changed from old half-life120s to quadratic 30min idle value zero and parking ratio2, still open, do not use old parameter.

**M1 physical kernel receipt:** Strata #2645 OPEN M1Max64GB GSQ-RCO IQ3_S FP16 slab prompt4096 225.9->256.6PP +13.6% but 356 60->55.8PP, no128K TG; Strata #2609 older OPEN M2Max64GB IQ3_XXS wide GEMV +~11% decode not measured on M1; #2655 M3Max GR down tile short spec2+~3%, no M1. M3Max128GB #2649 resident original IQ3_S ~55-59TG at <=65K and fails CUDA-like int8 KV flags; new M1Max24core/32GB Q2_0 #2656 14.7TG/~287PP at16K includes suspicious **Oct16 measurement date in Oct15-created issue**, must validate chronology.

**TAIL_SKIP quality no longer a free speed assumption:** Oct15 new Strata #2482 352K original UD-IQ4_XS teacher forced skip7/0: top1 agreement90.1%, truncated KL0.167; 33 HMMT deep-context thinking-on tasks mathematically 23 vs23 after manual grading; skip faster per token ~11% but 11.7% more generated tokens, both 47.4-47.5min total. No source-like Swift1.5 IQ3_S 128K code/agent success A/B; previous #2617 same-GPU skip-off TG~22-25% lower is a different model/quant/test.

**Host and KV:** Strata #2650 WSL2 3090/96GB full262K GPU reserve collapse causing long-run drift 84->59TG; separate opt-in kv-grow/free-headroom run 83.8->80.0TG thirds, nonpaired/other hardware. #2653 Ryzen5800X3D 5070Ti CPU-share suffix 1537 tokens 1979->1501ms, can't transfer to owner Core Ultra 265F. #2630 LRFU KV evictions had better cache hit yet actual TG loss. #2318 experimental q2k cache saves22% versus Q4, but decoder KL0.1825 versus q4 KL0.0198 (best recent FP16+gain KL0.1203), source-grade quality veto. Sushi #54 six-bit KV only Zig tests and unmerged. #2634 5070Ti+3060 under i9-9900K dual gains decode13-15% but single higher prefill, not proof adding owner's GTX1080 helps.

**Basalt new default-head commits:** 10dd14e3e grouped MoE planning saves0.4-0.6us per micro call (no E2E); 5dc2d0308 guards full elastic KV snapshot backing and cold reread on failed import; 2dbb1fee3 image-keyed idle batch reuse; dee7ac9e Q5_K draft two-bit scale repairs probability parity. No comparable owner-host Strata/Basalt Swift IQ3_S benchmark.

**oMLX:** dev2 #4561 reports 12GB hot-cache reservation overcharge/refused 262K M3Max128GB request; #4567 OPEN actual M1Max64GB DFlash retained tail 40->20MiB, eight-way-row 160->20MiB synthetic; #4568 OPEN MTP calibration early exit left-pad guard, separate double-feed regression not fixed. #4496 older M1Ultra64GPU comment had wrong hard-coded32 cores and postpatch 27K decode-regress22%, local divisor64 fixes, not same model/hardware.

**Relay / candidates:** vLLM #56311 persistent KV same weights but different RoPE factors silently reused 1168 cached tokens; must key positional/YaRN identity. SGLang #44516 new open decode hot-prefix affinity unbenchmarked GPU, #44523 RFC same-process checkpoint NOT cross CUDA->Metal Relay. Glyd docs disclose 1-token MTP draft, lossy CPU-route skip and untested multi-agent tool streams, remains serial/BUSL. NVIDIA Bolt74B-A9B 2bit 24GB officially launched today, model cannot wholly fit 16GB VRAM; Microsoft MAI-Code1.1 Flash older Oct7 vendor press has 53GB weights,75.5GB peak256K, >120GB recommended, not exact 64GB target. No new source-fidelity quant or exact dual-M1 TG/PP transfer receipt, no purchases.

**Decision:** target rankings unchanged, owner exact 64GB native262K admission and xhigh B2 agent wall first; then two independent M1 lanes and relay atomic state tests. Strata latest0.1.44.1, Sushi v1.2.4, oMLX0.7.1.dev2. No code/target changes.

## 2026-10-15 16:25 EDT — RTX Blackwell MMQ correctness gate, 24GB batch-collapse, Apple TB5 RDMA and M1 agent cache

**New verified source window:** 2026-10-15 16:39:21 UTC -> **2026-10-15 20:25:18 UTC**. Detailed audit in RESEARCH-WATCH-2026-10-15-1625.md, identical mirror RESEARCH-WATCH-LATEST.md. Source evidence = GitHub connector PR/issue/comment/release, Apple primary MLX announcement and Reddit; all timings external.

**CRITICAL #2685 OPEN RTX5070 12GB original ISTA-DASLab Flash IQ3_S (not Swift):** Strata vs llama.cpp same prompt token IDs shows tool loops/non-deterministic internal hashes; repeated engine runs differed near first prefill, after controlling MTP, CPU share, tail skip and many flags. Reporter says **STRATA_PREFILL_MMQ=0 makes hashes bit-identical**, 3 short agent trials 41/41 valid tool calls and no hallucinated tools, **but 0/3 actually completed full summary by 8-turn cap**, root cause STILL UNKNOWN. This is NOT exact RTX5070Ti16 + Swift1.5 evidence; add optional ON/OFF same file/source hash, deterministic logits and >8 turn *task completion* acceptance gates, not blanket disabling MMQ.

**NEW Swift1.5 concurrent long prompt caution:** Strata #2670 CLOSED issue (not merged) RTX PRO4000 24GB +220GB host native262K reports FF TTFT123.4s, 71.3TG single; at **configured1M but actual~64K prompt** aggregate four-request rate 6.04 single queue vs3.18 batch4, wall53.1->108.6s, lost expert VRAM slots7260->2682. Raw scripts not published in issue, basic 3/3 needle does not validate KV-source parity. #2675 OPEN RTX3090 24GB +95GB host another 2-large-agent configuration 55.8 TG aggregate parallel vs70.3 sequential, but A/B on older locally patched0.1.43 branch, not PR's0.1.44.1 suite. **Do not transfer batch4 +35% short 32K response burst to owner's 16GB 3-5 Pi tasks.**

**Apple Oct15 official:** https://machinelearning.apple.com/research/mlx-distributed-inference — 2/4 M5 Ultra Macs with **Thunderbolt5 RDMA/JACCL** (two cables/link, macOS26.2+) demonstrate 8192-token chunk pipelined prefill overlap up to1.8x at65K, but pipeline decode same as single; four M5 TP Muse Spark Open816B 8K 36.73TG. *Owner has two M1Max64GB **Thunderbolt4**, no proven Apple JACCL RDMA; absolutely not evidence of 2-M1 PP2 400PP/40TG or one-shot CUDA->Metal state export.* MLX-LM v0.32.0 shipped Oct15 18:30 with Muse Spark Open, Qwen3.5 hadamard2-bit and tool parser fixes (not Swift). Core MLX0.32.4 published Oct14.

**oMLX v0.7.1rc1 shipped Oct15 18:23 (candidate, 0.7.0 stable):** batched DFlash, Splash external engine, TurboQuant improvements; M3Ultra producer reports 27B TQ4/MTP16K TG39.9->68.8 but no M1 validation. #4496 OPEN M1Max32core 27B DFlash optimized long-context 17K/67K/133K TG40.4/33.7/24.2 vs prior MTP31.3/23.8/17.6; Oct15 fixed hard-coded M1Ultra core split, no effect on M1Max32. #4572 Sushi external OPEN, M5Max *configured* 500K no actual filled bench. #4567 DFlash retained buffer fix now MERGED default, #4579 M1Max real allocator 8-row detached-ring residency642->321MiB OPEN. #4578 new Claude Code tool-result <total_tokens> system reminder hoisted to head of Qwen template breaks prefix reuse; one live 23.8K request re-prefilled15.6K; tool recommends experimental/undocumented client removal but test prompt identity before action. #4580 OPEN fixes truncated tool-call stop reason erroneously reporting completed, not in RC1.

**Cross-runtime Relay guard:** SGLang #44570 OPEN NIXL aborted nonterminal PROC handle worker/ACK leak fix, fake-agent before hangs and after exits, not GPU tested. #44564 OPEN QSA index cache token-vs-page slot relocation corrupts unrelated keys, unit GPU3/3; no full hybrid proof. vLLM #61886 canonical TP-independent KV offload tracker explicitly states recurrent/SSM/MLA/SWA/cross-PP gaps; no portable Flash hybrid cross CUDA->Metal checkpoint today.

**NEW quants/platform:** Strata #1724 MXFP4 experts/PLE OPEN corrected previous half-row gate/up calculation but no merged owner target path. #2041 Signal3.8 AP-Q4_K_XL/AP-IQ4_XS OPEN ~90-101GB downloads/57-68GB experts, not 64GB Swift. Basalt Windows x64 #5 OPEN, RTX5090 dev perf irrelevant Linux owner; no new default commits. Reddit RTX5070Ti/64GB original IQ2_XS one-shot DevOps good small-task results but not Swift xhigh long-context. No verified exact new DASLABS source-grade Swift quant.

**Action:** Same source + prompt IDs, owner 5070Ti/64GB native262K admission *and MMQ quality parity* first; tool-call completion and B2 agents; two M1 independent, 27B DFlash trials; TB4 TCP portability only experimental. No new hardware purchase, no certification or research target promotion.

## 2026-10-15 19:14 EDT — Shared KV pool, MMQ compiler safety, M1 agents and speculative correctness

**STRICT WATCH:** 2026-10-15 20:25:18 UTC -> 2026-10-15 23:14:50 UTC. Full audit RESEARCH-WATCH-2026-10-15-1914.md, exact mirror RESEARCH-WATCH-LATEST.md. External author measurements and OPEN branches unless marked shipped. Never convert configured context into filled context.

**New high-priority Strata #1614 shared KV pool (OPEN, updated22:34)**: with --kv-pool-tokens 524288, 2x3080 20GB+90GiB container, dual262K slots pinned72.0-72.2GiB vs75.1GiB, saving3.1GiB at no measured TG cost; new same-branch retest dual near256K needles correct and 133K conversation swap0.11s. Branch originally lost edited-history periodic checkpoints (reuse0), follow-up moved chain and fixed slot affinity, now 118,784 tokens reused vs zero and 24.5/13.3s first token vs142/53s. Still OPEN not official, requires >=4528MiB conversation cache to keep both 256K edited histories; ~0.7GB per slot for six checkpoints. No owner64GB fit guarantee: 72GiB already above physical64GB; expert arena46.84GiB target plus OS/KV is binding.

**New Strata #2685 and known nvcc culprit:** Current Blackwell RTX5070 12GB original IQ3_S reporter sees tool hallucinations, MMQ path random outputs, MMQ-off deterministic 41/41 valid tool calls but **0/3 completed** eight-turn tasks. A new RTX4070Super CUDA13.1 sm89 reply shows MMQ-on fine after CPU_SHARE=0 and 90/90 little coding calls success; CPU share timing alone creates hash drift there. Critically previous verified Strata #968/#892 CUDA13.2.0/13.2.1 nvcc 13.2.51/78 miscompiled IQ3_S on RTX50 incl **RTX5070Ti/CoreUltra7 265K/62GB**, fixed by rebuild nvcc13.0 or13.2.2+; current #2685 specific compiler build unknown; no proven shared root yet. First owner checks actual nvcc and engine CUDA provenance + ggml MUL_MAT/MUL_MAT_ID parity, then repeated MMQ/CPU_SHARE A/B, model same-quant llama.cpp, tool schema/full agent completion. Don't throw away Swift IQ3_S based on broken original IQ3_S environment.

**New Strata remote cross-PC layer split #1748 updated:** NVIDIA RTX3080→2080Ti TCP remote stage, opt-in pipeline windows2 ~+9–12% decode on two PCs and ~+15% in three-PC example but *ongoing layer split* sends per-window data, never CUDA→Metal full-state ownership transfer; NEW #2689/#2690 overlaps routed low-weight CPU experts with next layer GPU resulting lossy KL~0.038/top1 95.9%, short decode+~9%, source-fidelity gate says OFF. Metal #2694 M1Ultra64GB official 0.1.44.1 sometimes stalls from token0 on8.7K prompt, root not known. Strata #2698 OPEN dedicated Qwen3.6-35B-A3B path int8 KV boosts RTX3060 12GB at128K approx33.9->54.8TG by reviving31 GPU experts (FP32 current), not Qwen Flash (already has compressed KV). Strata #2699/#2702 fix mismatched template recovery and nested JSON tool-call marker parsing OPEN; important for agent contract.

**New M1 and Mac findings:** oMLX #4496 M1Ultra64GPU128GB Qwen3.6-35BA3B rerun after core-count fix: actual27K/67K/101K PP ~915->1116/~561->721/~428->540, TG ~88->88/~53->59.9/~40->44.1, NOT M1Max/Swift. oMLX #4583 OPEN actual M1Max64GB async cache write wake reduces synthetic 30.1->0.45ms, real cache completion8.0->1.0ms, request TTFT0.455->0.443s, no TG increase. oMLX #4561 now has second fleet operator *holding off rc1* due to hot-cache memory guard subtraction blocking long Flash-Next turns, no landed fix. oMLX #4582 M5 packed 4-bit row-exact DFlash required for greedy parity, not M1. MLX-LM v0.32.1 Oct15 21:22 Muse template hotfix only; #1978 OPEN rotating sink+recent mask chunk-prefill wrong logits vs step decode until fixed, #1979 SSM decay/mask OPEN.

**Agent quality > throughput:** mlx-serve #831 M5Max128GB Qwen FlashNext mixed4/8, lossy MTP typical0.2+greedy-tail 13 visible loop cuts over10,163 requests, severe invisible long loops; exact MTP over12,297 requests zero substantive cuts. Typical0.1 claimed better but no formal quality assurance, issue closed; enforce exact acceptance for Pi. vLLM #61911 hybrid/Mamba prefix MTP discards unnecessary 2304-token trailing block each turn, can raise TTFT at77K; vLLM #61912 orphan KV blocks after preemption/later load failure could emit stale output, OPEN; SGLang #44592 first-use unified-memory compaction OOM avoidance and whole-page moves. MLX-serve #866 OPEN ANE engine for dense27B 128/128 teacher forced GPU parity, private API, max64K and no owner M1Max real TG. Do not mislabel as viable native 262K Relay.

**Latest status:** Strata v0.1.44.1 latest, Basalt no new main commits, Sushi1.2.4, Glyd v0.1.1 with documentation-only clarification; MLX-LM v0.32.1, oMLX rc1/stable0.7.0. No new source-grade DASLABS Swift1.5 target quant proven, no matching Strata-vs-Basalt hardware quality A/B, no native TB4 split relay performance receipt. Reddit Oct15 Swift/Strata vs27B criticisms include Q1 coder vs27B Q4 benchmark and anecdotes, not Swift IQ3_S controlled evidence.

**NO TARGET/CODE PROMOTION, NO PURCHASE.** Owner exact Linux5070Ti16+64GB native262K admission, fixed CUDA compiler + original/Swift MMQ quality gates, completed 16+turn Pi tasks, 3–5 agent effective solved/hour and M1 independent lanes before TB4 atomic CUDA→Metal Relay. New hard cutoff 2026-10-15 23:14:50 UTC.

## 2026-10-16 03:15 EDT — Splash M1, capy-flash, Strata agent caches, MMQ and M1 scheduler

**Exact watch:** 2026-10-15 23:14:50 UTC -> **2026-10-16 07:15:13 UTC**. Full audit dated RESEARCH-WATCH-2026-10-16-0315.md and mirrored byte-identical RESEARCH-WATCH-LATEST.md. All numbers author-reported, open branches not merged.

**M1 Mac new challenger:** Splash #442 OPEN family7 M1/M2 native dispatch: M1Max32GB Qwen3.6-35B-A3B sparse 4bit MLX **806PP at4K, 56–65TG**; GGUF Q2_K_XL659PP/46–61TG; dense Qwen3.8-27B Q4_K_M just70PP/10TG. 128K **admission, no filled128K**, no exact M1Max64GB Flash IQ3_S. Test alongside oMLX/Sushi. Splash #443 M5Pro MoE prefill+2.5% unrelated M1. Strata Metal #2715 batching two+ streams **exits86**, #2707 --kv fp16 silently actual int8 QSA; not a reliable production multi-agent choice.

**New engine capy-flash v0.5.3 Oct16 07:04Z:** 2xRTX5070Ti16 +96GB DDR5+Ryzen9900X AVX512, Apache2, one request, NVFP4 original Flash. At15K PP **3778** capy versus2703 Strata sameNVFP4 and2906 Strata IQ3_S; replay capy100.8TG vs Strata NVFP478.3 and Strata IQ3_S124.1; both capy/Strata IQ3_S20/20 private coding tasks and ~4.3h each, capy fewer tokens. **Not runnable on current 1x5070Ti64GB** because requires2 GPUs and~70GiB free RAM (64.6GiB pinned expert arena). Agent tasks were on older Oct14 internal build not final v0.5.3 math; test report provenance respected. TP FP16 partial sum instead of BF16 numerical fidelity lesson, no CUDA→Metal design.

**New Strata cache work OPEN:** #2719 milestone cache retention edited 86K branch prefill60.3->4.1s; #2728 direct CUDA state copy next-turn117K 1.75->0.44s, GPU byte parity checked; #2738 dual3090 2-stream batch-MTP agg~42->66.4TG, 3-stream88.8TG with window8 proposal cap; no single16GB/3–5 Pi proof. Prior #1614 pooling saves3.1GiB 2 lanes but total72GiB on different multiGPU host; no physical64GB Swift admission proof. #2384 keeps turn checkpoints across solo/batch transitions. #2714 GPU relinquish to running code job fork restores100K conversation53->13s, not official feature.

**New IQ3_S MMQ evidence:** #2685 RTX3090 sm86 v0.1.43.1 has bit-identical prompt/64 greedy outputs, decode divergence at128+, persists MMQ0/CPU_SHARE0, *no observed agent tool failure*, distinct sm89 CPU share issue and sm120 RTX5070 prefill MMQ mismatch/tool loops. Old nvcc13.2.0/13.2.1 sm120 miscompile confirmed, specific latest report compiler unresolved. Must test actual 5070Ti MMQ+CPU share factorial, compiler provenance, original and Swift variants separately, same GGUF llama.cpp, ≥16-turn solved artifact before trading quality for speed.

**Mac correctness/soak:** oMLX #4587 M5Max after100K concurrent bursts ratchets throttle 2.8K PP509->113/TG33.8->10.7 until restart, open. oMLX #4595 M1Max64GB short cached-turn TTFT2.961->2.190s with fairness (MTP/DFlash OFF), open; #4588 1M synthetic prefix-ID metadata heap68.2->0.96MB, not physical KV/tok/s. oMLX v0.7.1rc1 unresolved hot cache guard #4561. mlx-serve #871-873 OPEN media-aware SSD sessions, idle oldest-first flush, SIGTERM45s final write, mostly Qwen27B E2E, qwen4exp untested. New FP4-Local converter #2727 has102.4GB BF16 PLE and63GB expert arena, not Swift target or owner fit. Basalt/Glyd no new validated competitive build, no certified quant replacement.

**Priority:** exact Linux5070Ti64GB native262K Swift IQ3_S + deterministic xhigh tool correctness, 2+ Pi real solved/hr, Mac oMLX/Sushi/Splash trials, then atomic hybrid-KV/SSM/GDN CUDA→Metal handoff over M1 TB4 (unproven). No source/target/verifier modification, no purchase.

## 2026-10-16 05:39 EDT — oMLX M1 Flash staging MERGED, prefill memory fix, new cache and Strata hazards

**STRICT WINDOW:** 2026-10-16 07:15:13 UTC -> **2026-10-16 09:39:54 UTC**. Full evidence and status in RESEARCH-WATCH-2026-10-16-0539.md, byte-identical mirror RESEARCH-WATCH-LATEST.md. All timings author-reported, no owner hardware testing.

**Main new Apple progress:** oMLX #4603 **MERGED 08:51Z** corrects inflated Metal pooled-buffer prefill transient estimates; M3Ultra Qwen27B after three78K sessions tail estimated30->6MB/token and next3K request no longer shrunk736 chunks, but #4587 decode slowdown persists; #4561 separate aggressive memory-guard hot-prefix subtraction is NOT fixed by this. oMLX #4210 **MERGED 08:55Z** optional shared-buffer staging FlashNext experts physical M1Max64GB oQ4e25%-resident **+7.55% decode1K /+5.24%4K/+5.04%8K**, MTP OFF and small~109MiB pool, build/runtime gated, not stable release and no128/262K. oMLX #4600 OPEN actual M1Max64GB SSD-first hot-promote cached16.5K HTTP TTFT1.154->0.944s, subsequent hot unchanged, CPU cost rises; #4605 OPEN 100K-per-index synthetic SSD-LRU 397ms->0.2ms metadata eviction only. #4121 author says merged but GitHub canonical merged_at=null/CLOSED; not claim landed. MLX-LM0.32.2 shipped02:49Z before this window, no new Flash engine release.

**Strata quality watch:** new #2745 OPEN NVFP4 *dual4070Ti+2080Ti* STRATA_PREFILL_HELP=1 missing tail_off scales causes nonfinite logits and drops checkpoint, disable helper fixes contributor case; NOT 1x5070Ti Swift IQ3_S. Issue at09:09Z has pasted logs stamped16:08Z FUTURE against cutoff; chronology anomaly. New #2743 OPEN fixed prefill65536 CUDA grid.y overrun, 61440 works; not 65K total context ceiling and auto:NN clamps32768. #2443 updated OPEN keeps one holder per unique pinned token/image/steering prefix while evicting redundant holders; HIP RX7900XTX 8 refuses->0, six restores, prefill1778->90 tokens; no Nvidia model test. #2742 Qwen3.6 INT8 KV and #2740 Nemotron-H engine path separate architectures, no new source-grade Swift quant. #2685 sm120 MMQ/parity unverified on owner; CUDA13.2.0/.1 nvcc old miscompile still source-quality gate.

**Relay state:** SGLang #44718 OPEN host-only Mamba checkpoint stops consuming idle GPU slots, no speed data. vLLM #61988 OPEN per-request shared-key KV lookup generation and #61980 OPEN late filesystem I/O cannot release buffers until physical completion; CPU tests only, directly relevant snapshot epoch+quarantine, not CUDA→Metal actual port. No new Basalt/Glyd owner-better release.

**Decision unchanged:** exact RTX5070Ti16 +64GB Lenovo Swift native262K admission and ≥16-turn completed Pi agent source fidelity first; then M1Max64GB Flash oQ4e staging ON/OFF + oMLX SSD and 128K long agent tests; Splash M1 #442 remains OPEN. No claim of two-M1 TB4 PP2 40TG/400PP or one-shot CUDA→Metal state import. No targets, verifier, code or tests changed.
