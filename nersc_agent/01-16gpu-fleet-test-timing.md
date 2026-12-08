# FORGE fleet test on 16 GPUs (4 nodes): timing and memory

This test ran the FORGE agent fleet across 16 GPUs on Perlmutter, as Tanny requested.
It measures each phase end to end: data transfer, queue, LLM setup, agent work and results transfer.
It also measures GPU memory and capacity, to plan how many agents each GPU can serve.

All times are Pacific, Nov 30 2026. Related: [README.md](README.md) (setup and issues) and [11-external-llm-server.md](11-external-llm-server.md) (long-lived LLM servers).

## 1. Run configuration

| Item | Value |
|---|---|
| Run | `20261130-212059-demo200-agent16-test2` (UI name `demo200_agent16_test2`) |
| Slurm job | 62320780, account `amsc006_g`, QOS `premium` (`gpu_premium`), partition `gpu_ss11` |
| Profile | `fleet-4node-16gpu`: 4 nodes × 4 A100 40 GB, `replicas_per_node` 4, `tensor_parallel` 1, `workers_per_node` 8, `host_memory_gb` 200, `max_num_seqs` 16, `wall_minutes` 60 |
| Model | gpt-oss-20b (vLLM, `tool_parser` openai), one copy per GPU = 16 servers |
| Agents | 16 (the most the UI Launch page allows), 1 agent per LLM server |
| Data | `demo200`: 200 synthetic scattering frames, task "Classify scattering pattern" |

Layout: one Slurm job spans 4 nodes. Each node runs 4 vLLM servers (one per GPU, ports 8000–8003) and 4 agents. One coordinator releases the agents when all 16 servers are ready.

## 2. End-to-end timeline

| # | Phase | Start → End | Duration | Share |
|---|---|---|---|---|
| 1 | Data transfer Mac → NERSC (127.8 MB, 203 chunks over SFAPI) and submit | 13:20:59 → 13:33:42 | **12.7 min** | 12% |
| 2 | Queue wait (premium) | 13:33:42 → 13:47:24 | 13.7 min | 13% |
| 3 | Node startup (FORGE node runner, imports from CFS) | 13:47:24 → 13:50:11 | 2.8 min | 3% |
| 4 | **LLM setup** (16 vLLM servers, 4 in a row per node) | 13:50:11 → 14:17:33 | **27.4 min** | 26% |
| 5 | Coordinator releases the agents (`go.json`) | 14:17:33 → 14:20:00 | 2.5 min | 2% |
| 6 | **Agent work** (200 frames, 315 attempts) | 14:20:00 → 14:33:36 | **13.6 min** | 13% |
| 7 | **Results transfer NERSC → Mac** (one SFAPI request per segment) | first segment arrived 14:24:55; still syncing more than 30 min after the job ended | **≥ 30 min after the job ended** | ≥ 30% |
| | **Total, from clicking Launch to all results in the UI** | 13:20:59 → still syncing | **≥ 105 min** | |

Totals by category:

| Category | Time | Share |
|---|---|---|
| Data transfer (both directions) | ≥ 43 min | ~40% |
| Startup overhead (queue, nodes, LLM setup, release) | ~46 min | ~44% |
| Agent work | 13.6 min | ~13% |

GPU allocation: about 46 min (13:47 → about 14:34) × 16 GPUs ≈ **12.4 GPU-hours** at the premium rate. About 70% of that went to LLM setup and about 30% to agent work.

## 3. LLM setup per replica

FORGE `ModelPool.start()` (`models.py`) starts the replicas on each node **one after another**. Each replica must be ready before the next one launches. Ready time is the vLLM "init engine … took" line.

| Node | model-0 (weights / ready) | model-1 | model-2 | model-3 | All 4 ready |
|---|---|---|---|---|---|
| node-0000 | 172 s / 13:59:05 | 90 s / 14:05:28 | 128 s / 14:12:24 | 123 s / 14:17:33 | 14:17:33 |
| node-0001 | 114 s / 13:58:26 | 68 s / 14:03:25 | 59 s / 14:07:20 | 82 s / 14:11:44 | 14:11:44 |
| node-0002 | 206 s / 13:59:26 | 130 s / 14:06:12 | 88 s / 14:11:19 | 92 s / 14:17:11 | 14:17:11 |
| node-0003 | 139 s / 13:58:36 | 87 s / 14:04:55 | 69 s / 14:10:49 | 79 s / 14:16:43 | 14:16:43 |

Breakdown of one replica (node-0000 model-0, about 9 min from launch to ready):

| Step | Time |
|---|---|
| Log created → first vLLM log line (Python and vLLM imports from CFS) | ~3 min (13:50:11 → 13:53:07) |
| Engine process startup (second round of imports) | ~2.3 min |
| Load the weights (13.72 GiB from `$PSCRATCH`) | 172 s (59–206 s across replicas, about 70–230 MB/s) |
| torch.compile | 15–24 s |
| CUDA graph capture | 6–17 s |
| Engine init (profile, KV cache, warmup) | 27–47 s |

Findings:

- Replicas after the first start faster (5–7 min instead of about 9) because of warm caches, but they still add up: **one node takes about 22–27 min**.
- Starting the replicas in parallel would have had all 16 ready at about **13:59 instead of 14:17, saving about 18 min**.
- Loading the weights from `$PSCRATCH` and importing from CFS are the largest single costs.

## 4. Agent work

| Metric | Value |
|---|---|
| Frames | 200 of 200 have a result |
| Throughput | **14.7 frames/min** (16 agents) |
| Work per agent | 12–13 frames each (shards 0–15, evenly spread) |
| Time per frame | median 10.9 s, p90 36.9 s, max 176 s |
| LLM time per frame | median 9.3 s, p90 22.0 s, max 45 s |
| Tool time per frame | median 0.3 s, p90 14.3 s, max 165 s |
| Calls per frame (median) | 5.5 model calls, 4 tool calls |
| Tokens | 2,378,278 input, 411,512 output |

### Attempts and outcomes (from the NERSC records)

FORGE gives each frame up to 3 attempts. After 3 failures, it records the numerical baseline's answer (`provenance: fallback_direct`).

| Attempt | Frames tried | Failed | Succeeded | Agent answers so far |
|---|---|---|---|---|
| 1 | 200 | 85 (51 `ValueError`, 34 `no_record_submitted`) | 115 (58%) | 115 |
| 2 | 85 | 30 | 55 | 170 |
| 3 | 30 | 12 | 18 | **188** |
| Baseline fallback | | | | **12** |

Across all 315 attempts, 127 failed (40%):

- **77 `ValueError`:** gpt-oss wrote broken "harmony" tool calls. Text such as `<|channel|>commentary` and its own reasoning leaked into the tool-call header, and vLLM rejected the request with HTTP 400 ("unexpected tokens remaining in message header"). This is related to issue I-24 in the README.
- **50 `no_record_submitted`:** the agent never called the submit tool.

Retries raised the success rate from 58% on the first attempt to 94%. The 115 extra attempts lengthened the agent phase, which took 13.6 min although each agent was busy for only about 4–5 min.

Accuracy against the known (generated) labels has not been scored yet. The UI's class counts (rods 7 of 200) suggest that many rods frames were classified as something else.

## 5. Data transfer

| Direction | Data | Time | Effective rate | Why it's slow |
|---|---|---|---|---|
| Mac → NERSC (frames) | 127.8 MB, 203 chunks | 12.5 min (13:20:59 → 13:33:28) | ~170 KB/s, ~3.7 s per chunk | Each chunk is its own SFAPI HTTPS upload, at most 2 at a time (`upload_concurrency`) |
| NERSC → Mac (results) | 0.62 MB at the first check, 174+ segments | median lag 20 min, max 23 min; still syncing more than 30 min after the job ended | ~15 segments/min | Each small segment is its own SFAPI request, fetched one at a time by a gateway running in emulated Docker on the Mac |

Notes:

- Each run gets its own remote folder, so the same frames upload again on every run.
- While the sync was catching up, the UI showed old data: status "running", "79 failed", agents still working. That happened after the Slurm job had already ended.
- The UI's "Answered" count includes frames whose latest synced attempt failed, because those records still carry an answer. The UI does not show baseline fallbacks separately. Use the NERSC records as the authoritative results.

## 6. GPU memory and capacity

From the vLLM logs for gpt-oss-20b on one A100 40 GB (`max_model_len` 32,768):

| Metric | Value |
|---|---|
| Model weights in GPU memory | 13.72 GiB |
| CUDA graphs | 0.60 GiB |
| KV cache capacity | **471,120 tokens** |
| vLLM "maximum concurrency" (every request at the full 32,768 tokens) | **26.95×** |
| Peak KV cache use in this run (any GPU) | **0.8%** (about 3,800 tokens) |
| Requests at once per server | Running ≤ 1, Waiting 0 (1 agent per GPU) |
| Throughput per server, single sequence | ~300 prompt tokens/s, 20–190 generated tokens/s |

How many agents fit in memory per GPU:

| Assumption per agent | Agents per GPU |
|---|---|
| Worst case: full 32k context | ~27 |
| Observed peak: ~3.8k tokens | ~120 |
| Observed peak with a 2× margin (~8k tokens) | ~60 |

Conclusions:

- **Memory doesn't limit agents per GPU.** The GPUs were almost idle with 1 agent each.
- The practical limits are `max_num_seqs` (16 requests at once per server, a profile setting) and compute: per-call latency rises as the batch grows. Only a sweep can measure that.
- For 100 agents, the options are:
  - 4 nodes (about 6 agents per GPU): safe;
  - 2 nodes (about 12 per GPU): fits within `max_num_seqs` 16;
  - 1 node (25 per GPU): needs a higher `max_num_seqs` and is probably compute-bound.

Host (CPU) memory actually used: peak RSS per node from FORGE telemetry (`nodes/node-*/telemetry.json`), covering 4 vLLM servers, 4 agents and the coordinator:

| Node | Peak RSS |
|---|---|
| node-0000 | 18.8 GB |
| node-0001 | 17.7 GB |
| node-0002 | 17.6 GB |
| node-0003 | 17.7 GB |

That is under 10% of the 200 GB budget. The profile's `model_memory_gb: 40` per replica (160 GB per node) is far more than needed, so it can be lowered (for example to 16) to make room for more workers per node.

Limits on host (CPU) memory and CPUs, from `resources.py`. Each node needs:

- **Memory:** replicas × `model_memory_gb` + workers × `worker_memory_gb` + `coordinator_memory_gb` ≤ `host_memory_gb`.
- **CPUs:** replicas × `model_cpus` + workers × `worker_cpus` + `coordinator_cpus` ≤ `cpus_per_node`.
- **Slurm:** Perlmutter GPU nodes reject `--mem=230G` ("Memory required by task is not available") and accept 200G. Keep `host_memory_gb` at 200 or less.
- **Agent count:** a profile with `pilot: true` is limited to 50 agents. More than 50 needs an approved pilot report (`pilots.py approve_pilots`): a single-node pilot, a multi-node pilot with at least 45 workers, queue telemetry, lifecycle exercises and a named reviewer.

## 7. Issues found in this test

| Issue | Effect | Suggested fix (not applied) |
|---|---|---|
| `host_memory_gb` 230 is above the Perlmutter GPU-node limit | Slurm rejected the job; FORGE showed only `transport_unavailable`; the run was stuck for good (`submission_unknown` logic) | Keep 200 or less; check profiles with `sbatch --test-only` |
| SFAPI drops sbatch's error message | The real cause was hidden; we had to reproduce it with `sbatch --test-only` | Return the command's error text to `RemoteError.detail` |
| Replicas start one after another | +18 min startup on 4 GPUs per node, with idle GPUs billed | Start all replicas, then wait for all of them with one deadline |
| Envs on CFS, weights on `$PSCRATCH` | ~5 min of imports and 1–3 min of weight loading per replica | Container (Shifter or podman), weights on node-local storage, or long-lived servers |
| Results sync is slow (one SFAPI request per small segment) | UI lags 20+ min; final sync takes longer than the agent work | Fetch segments in parallel, use fewer and larger segments, or a native or NERSC-side gateway |
| gpt-oss writes malformed harmony tool calls | 40% of attempts failed; 115 extra attempts; 12 baseline fallbacks | Try Inkling-2-Mini (newer vLLM, `inkling` parser); handle the 400 in the agent |
| UI counts fallbacks and failed attempts as answered | Hides agent failures | Add a separate "baseline fallback" count to the outcome bar |
| UI Launch page allows at most 16 agents (`max={16}` in `LaunchPage.tsx`) | Can't launch 48 or 100 agents from the page | Raise it to the profile's `max_agents`; for now, launch through `POST /api/fleet/runs` |

## 8. Next steps

1. Run 48 agents on 2 nodes (about 6 per GPU). It stays under the 50-agent pilot limit and counts toward the multi-node pilot. It tests whether batching gives more frames/min than this run. Per node: 24 workers, `model_memory_gb` 16 (memory 4×16 + 24×4 + 4 = 164 GB ≤ 200; CPUs 4×16 + 24×2 + 4 = 116 ≤ 128). Measured peak RSS of about 19 GB per node shows this is safe.
2. Sweep agents per GPU on one node (8, 16, 32, 48 agents) and record frames/min, LLM seconds per call, and vLLM Running and Waiting.
3. Test Inkling-2-Mini in a newer vLLM container to reduce the tool-call failures.
4. Run 100 agents after pilot approval. At about 6 agents per GPU that is 4 nodes; 2 nodes may be enough if the sweep shows little slowdown.
5. Score the 200 answers against the known labels for accuracy.
