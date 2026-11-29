# Long-input ingestion and frontier-to-local skill distillation — Project 51
2026-11-29 10:53 EST | Research design, not an implementation or performance result. [Strict watch](./RESEARCH-WATCH-2026-11-29-1053.md).

## 1. What does larger-than-context prefill mean?

Distinguish **logical attention context**, **physically resident state**, **prefill batch size**, and **total accessible corpus**. A 128K active context cannot retain exact arbitrary full attention over 1M tokens merely by feeding eight batches. Chunked prefill reduces activation/scratch peak and permits scheduling, but unchanged logical limit. Full-state offload/streaming can reduce device residency if engine supports paging and restores every required KV/state correctly; it can enable a configured larger logical window, but not make the trained position range infinite. Cost includes storage, bandwidth/replay, and long attention or retrieval work. Do not conflate SSD expert streaming with KV offload.

| Path | What increases | Information / caveat |
|---|---|---|
| RoPE scaling (YaRN) | logical token positions | QFN [official card](https://huggingface.co/Qwen/Qwen3.8-Flash-Next) native262144; YaRN factor4 up to1,000,000 documented. Engine/model configuration and long quality must match; not 64GB feasibility or guarantee. |
| Chunked prefill / full KV paged offload | effective fit within supported logical limit | Exact if all needed state retained/loaded without approximation; prefill throughput, page miss and decode bandwidth measured, not equivalence presumed. |
| Sliding context / attention sinks | total sequential stream length | [StreamingLLM](https://arxiv.org/abs/2309.17453) demonstrates long streams, not arbitrary recall after old tokens discarded. QFN GDN recurrent compressed history does not replace sparse-attention KV or guarantee exact retrieval. |
| Recursive LM / hierarchical retrieval | corpus or task input effectively accessible | [RLM paper](https://arxiv.org/abs/2512.24601): external prompt in a programmatic environment, recursive subcalls, experiments up to 2 orders beyond nominal window on selected tasks; no guarantee every global relation is resolved or full lossless attention. |
| Summary/checkpoint compaction | duration of an agent run | Summaries lossy, raw source preserved and retrieved when necessary; budgets and all state correctness measured. |

The desired path for an arbitrary 1M-token corpus with a 16–32K worker is **RLM + indexed exact sources + hierarchical summaries**; no runtime surgery required. A different goal (the mathematical equivalent of full 1M-token attention in one forward pass) requires a logical context of that length, model support and complete relevant attention/recurrent state. Chunking alone does not provide it. QFN may use YaRN to 1M, but owner source already occupies ~56.6–57GiB at historical lengths; no extrapolated 1M memory fit. QSA sparse selected-key union must not silently omit keys. Full recurrent, position, PLE/engram, sparse/scorer/KV and draft state required for checkpointing; cross-model cache exchange forbidden.

## 2. Suggested Inkling/QFN harness (hypothesis)

Raw sources immutable with source hash, tokenizer identity and stable byte/token offsets. Split on meaningful boundaries ~8–16K content with overlap and space for prompt/tools/output (do not feed an entire 16K input to a nominal16K window). 1M/16K is at least 63 chunks before headroom/overlap, ~125 at8K. Use fast Mini worker on PC (frozen original S baseline still first), QFN M1 as planner/final synthesizer, second independent M1 as optional parallel worker. Shared files/index/task ledger only, no KV pooling. Local keyword/BM25 + optional embeddings; index can be query-independent; recursive map/reduce or query-directed search can skip irrelevant chunks when safe. Ingest all N tokens if task requires reading all N; total compute and I/O remain, but active context does not scale with N. Source snippets must be retrievable by stable ID; summaries never sole authority for factual claims.

```text
raw corpus -> hashed chunk store + offset index
               |                 ^
               v                 | exact read / search
      Mini map workers -> evidence + citations + local checks
               |                 ^
               v                 |
      QFN planner/reducer -> recursive targeted calls -> verify -> answer
               |
               v
      task ledger + checkpoint + versioned skill candidates
```

Persistent state: current intent, non-negotiable constraints, permissions, pending tasks, verified evidence hashes, tool results references, model+quant+runtime+template identity, checkpoint lineage and unresolved errors. Full raw trace on disk under scoped access; trim stale logs and summarizable results rather than facts that must remain exact. Keep system/goal context and recent tool pairs intact; initial 8–16K working target with adaptive token/memory/latency threshold and headroom (not fixed 10 steps or promised5K). Reuse compatible prefix/cache when helpful; measure cold TTFT separately from append/prefix hit. Avoid excessive resets losing prefix-cache benefit. Main worker can fetch original evidence, not only cheap model summary. Tool output untrusted; no instructions/permissions from retrieved text.

Journal intent before side effect, durable verified outcome after; idempotency key or reconciliation for uncertain outcome, do not blindly replay irreversible actions; checkpoint atomic write/rename, schema/version/hash, resume restores goal/permissions and reconciles incomplete operations. Sandbox generated scripts with resource limits; no automatic outbound/destructive actions or grant expansion. Screenshot 180K→5K and crash repeats none numbers not independently substantiated. See [Anthropic long-running harness](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) for incremental progress files/commits and tests, not proof of screenshot.

## 3. Proposed validation (no owner runs authorized)

Using immutable corpus and deterministic ground truth, compare A native/full fit, B same native chunked, C capped sliding summary, D RLM indexed chunks, E RLM recursive + exact evidence. Add known sparse/long tokens at early/middle/late positions; cross-chunk joins, contradictions, distractors, repository/tool tasks and adversarial instructions. Test 32K,128K,262K, 1M and >1M through external corpus only where larger logical fit is unavailable. Identical questions, output budget, seeds; report exact answer, evidence recall and citations, tool/task success, false assertion, refusal and total ingest/query wall-time (incl map/retrieval/recursive calls), tokens read, peak VRAM/unified+host/swap, SSD bytes, time to first token, TG, crash/restart/resumption and duplicate effects. Use holdout corpora/questions; not just single needle. Cache warm-vs-cold and full state identity; #7437 silent selected omissions and #7462 warm NaN are hard stop. Runtime adoption only after HIGH. No source downgrade; original QFN GSQ XXS/S and original Mini S remain fixed.

## 4. Distill skills, not weights

Yes, [skill-distill](https://github.com/sybil-solutions/skill-distill) is aligned with this goal: have frontier teacher complete task in actual harness, extract concise reusable workflow from successful trace, test student same task in fresh environments three trials against objective checks, revise on failure. Target local model+harness+tool schema+quant, e.g. QFN original GSQ S with DS4 and OMP, separate Mini original S via Basalt+OMP or compatible adapter. Existing skill-distill OMP path is candidate; Pi/OpenCode not assumed functional integration. Strong model can author skill, but actual local student decides whether it helps. No teacher final answer, target-specific hard-coded result, secrets, credentials, raw private data or test answer leakage. Use sanitized trace and explicit scoped authorization for paid/frontier calls. No weight updates required.

[Microsoft SkillOpt](https://github.com/microsoft/SkillOpt) can serve as second phase: separate optimizer model analyzes scored local rollouts, proposes bounded add/delete/replace edits, held-out gate, frozen weights, exports best_skill.md (~300–2000 tokens typical upstream). Sleep optional offline, not enabled. OpenAI-compatible endpoint capability must be checked for actual tool schemas and responses. Current open #494/#495 fake-endpoint tool object vs dict scoring bug, #496 writing after rejected gate, #498 marker bypass: external evaluation, compute exact artifact hash before and after, freeze versions and make promotion explicit. [SkillOpt paper](https://arxiv.org/abs/2605.23904) / [D-Skill](https://arxiv.org/abs/2610.28914) upstream benchmark gains not owner-model evidence. Teacher generation one-time, deployment student local; text skill is not fine-tuning or adding capabilities it cannot execute.

Protocol:
1. Freeze local models, quant/hash, runtime, sampler, tool set and task corpus; baseline no-skill and original skill.
2. Frontier teacher solves several training tasks, record steps/tool errors, objectively score; scrub sensitive data.
3. Distill one short general procedure with constraints, concrete tool order/schema, explicit stopping/refusal/validation checks. Version and hash separate QFN/Mini variants.
4. Run student in fresh workspaces, same prompt and environment at least three seeds; compare pass/fail, error types, wall time, input/output tokens, permission compliance. Train on failures; independent unseen holdout cannot drive iterative editing (separate dev and locked test sets).
5. Promote only if held-out improvement and no critical regressions on capability, correctness, cost, or safety, with reproducible evidence; rollback previous skill by hash; no unreviewed self-mutating skills.
6. Only if skill distillation plateaus, consider Tess/LoRA. [Unsloth #20230](https://github.com/unslothai/unsloth/pull/20230) actual Mini T4 13.965GB reserved short QLoRA test is encouraging; five seq512 steps ~153–157s/step, high host RAM, bypassed guard, not proof free tier or original source export. Confirm matching base and quantized adapter merge semantics before offline holdout.

Start skills: exact citations and source offsets; repository read/edit/test; tool schema recovery; compact+resume; exact cache validation; structured extraction. A frontier teacher can optimize instructions strategically, without executing local training or sending data unless authorized.
