# Inkling-2-Mini vs gpt-oss-20b: 100 agents on real GIWAXS data (exp1_200)

Author: Xiaoya Chong · Runs: 2026-12-02 (gpt-oss-20b) and 2026-12-04 (Inkling-2-Mini), Pacific time · Code: `xchong/skip-dlpack-jit` (gpt-oss), `xchong/merge-tanny` (Inkling)

Both runs analysed the same 200 real GIWAXS frames with the same task and settings. Only the LLM (and the vLLM build that serves it) changed. This doc compares the two on:

- timing;
- outcomes and retries;
- tool use;
- memory and CPU;
- LLM load;
- the results transfer.

How the Inkling environment was built and tested: [`04-inkling-env-setup.md`](04-inkling-env-setup.md). The gpt-oss run in detail: [`03-exp1-giwaxs-100agent-run.md`](03-exp1-giwaxs-100agent-run.md). Commands: [`10-fleet-run-monitoring.md`](10-fleet-run-monitoring.md) §13.

Secrets are left out: no keys, tokens or IP addresses.

---

## Summary

| | gpt-oss-20b (Dec 2) | **Inkling-2-Mini (Dec 4)** |
|---|---|---|
| Frames with an agent answer | 63 of 200 (32%) | **200 of 200 (100%)** |
| Agent attempts for 200 frames | 472 | **201** |
| Frames that needed a retry | 174 | **1** |
| Agent work | 50.2 min | **22.5 min** |
| Slurm job total | 62.6 min | **29.1 min** |
| **Launch → all results on the Mac** | **~75 min** | **47.0 min** |

Inkling followed the full analysis workflow on every frame, and its answers passed the Thorough checks almost always on the first attempt. gpt-oss often skipped indexing or produced tool calls the server couldn't parse, which caused most of its retries and fallbacks.

---

## 1. Run configuration

| | gpt-oss-20b | Inkling-2-Mini |
|---|---|---|
| Run | `20261203-012349-exp1-200-100agent-test2` | `20261205-010537-exp1-200-100agent-inkling` |
| Slurm job | 62463929 | 62642889 |
| Dataset | exp1_200: 200 frames, 1679 × 1475 px, 890.6 MB in 353 chunks | same |
| Task | Index film peaks & identify lattice (`giwaxs_fit`) | same |
| Scrutiny | Thorough, baseline on, max 3 attempts, 600 s per attempt | same |
| Agents / nodes | 100 agents on 4 nodes × 4 A100, 25 agents per node, ~6 per server | same |
| Profile | `prod-4node-100` | `prod-inkling-4node-100` |
| vLLM | `vllm-env` on CFS | nightly `0.34.1rc1.dev412`, private env on scratch |
| Weights | `$PSCRATCH/models/gpt-oss-20b` | `agentic/models/Inkling-2-Mini` (CFS) |
| Parsers | `openai` | `inkling` (tool and reasoning) |
| `max_num_seqs` / `max_model_len` | 16 / 32768 | 8 / 32768 |
| GPU constraint | any A100 | 40 GB A100 (`gpu&hbm40g`) |
| Host memory per server | 16 GB | 24 GB |

---

## 2. Timing

| Stage | gpt-oss-20b | **Inkling-2-Mini** |
|---|---|---|
| Preflight + packing | 1.5 min | 1.4 min |
| Upload 353 chunks (890.6 MB) | 9.7 min | 8.9 min (~1.67 MB/s) |
| Launch → job submitted | 11.5 min | 10.5 min |
| Queue wait (premium) | 0.6 min | 7.0 min |
| Frame rebuild (`cluster prepare`) | 3.5 min | 2.0 min |
| Job start → all 16 servers ready | ≤10.6 min | **~5.0 min** (last graph capture 17:28:06) |
| Servers ready → agents released (`go.json`) | ~0.7 min | 0.6 min |
| Agent work | 50.2 min | **22.5 min** |
| Shutdown | 1.1 min | 1.0 min |
| **Slurm job total** | 62.6 min | **29.1 min** |
| Job end → last result on the Mac | <1 min | ~0.4 min |
| **Launch → all results** | **~75 min** | **47.0 min** |

Inkling timeline (Pacific, Dec 4):

| Event | Time |
|---|---|
| Launch | 17:05:37 |
| Upload done | 17:15:50 |
| Submitted | 17:16:09 |
| Job start | 17:23:05 |
| Frames rebuilt | 17:25:06 |
| Servers ready | ~17:28:06 |
| Agents released | 17:28:44 |
| Last frame | 17:51:11 |
| Job end | 17:52:11 |
| Last result on the Mac | 17:52:35 |

Why the LLM setup was faster with Inkling:

- **Python imports:** the vLLM environment was on scratch instead of CFS.
- **Kernel builds:** FlashInfer, Humming and Triton were warmed by the one-GPU hand test, so the fleet reused the cache.
- **Weights:** the DLPack fix is in both runs, so the 16 servers loaded weights in parallel: **52–58 s** each for Inkling (18 GB from CFS), 49 s each for gpt-oss (from scratch).

The 7-minute queue wait was Perlmutter's load at the time, not FORGE. Asking for 40 GB A100s specifically (`gpu&hbm40g`) narrows the pool slightly.

The timing script could not find the "Asynchronous scheduling" and "Starting to load model" lines in Inkling's logs, because this vLLM nightly prints them differently. The setup total uses the timestamped "Graph capturing finished" line instead.

---

## 3. Outcomes and retries

| Final outcome | gpt-oss-20b | **Inkling-2-Mini** |
|---|---|---|
| Agent answer (passed the checks) | 63 (32%) | **200 (100%)** |
| Baseline fallback | 114 (57%) | 0 |
| No result (`ValueError`, tool-call format) | 23 (12%) | 0 |

Agent attempts per frame:

| Attempts | gpt-oss-20b | **Inkling-2-Mini** |
|---|---|---|
| 1 | 5 | **199** |
| 2 | 118 (4 answered, 114 fell back to the baseline) | 1 (answered) |
| 3 | 77 (54 answered, 23 no result) | 0 |
| **Total agent attempts** | 472 | **201** |
| Retry passes in the Slurm log | 3 | 2 (one frame, `PM6_RE_37_0p1_1173`, shard 10) |

The long tail of the gpt-oss run (pass 3 starting ~25 min into the agent phase) did not happen with Inkling. 198 of 200 frames had a record by 17:46, and the last one finished at 17:51.

---

## 4. How the agents worked

Inkling, from a snapshot of 115 records at 17:36, partway through the run:

| | Value |
|---|---|
| Time per frame | median 202 s, max 446 s |
| Tool calls per frame | median 14 |
| Model calls per frame | median 13 |
| How attempts ended | 115 of 115 `submitted` (no text-only replies, no format errors) |
| FORGE preflight / forced submit | 0 / 0 (the model drove every step) |
| Verification | 112 accepted, 3 `low_diligence` |
| Tool calls by name | `submit_record` 199, `fit_rings` 182, `find_rings` 164, `ring_texture` 164, `find_spots` 148, `index_film` 137, `index_spots_2d` 131, `check_geometry` 118 |

There were 199 submit calls for 115 records: Inkling often submitted, got feedback from the checks, fixed the answer and resubmitted within the same attempt.

gpt-oss-20b, from a snapshot of 193 attempts and 817 tool calls:

| | Value |
|---|---|
| Analysis tools | ~99.6% successful (3 failures out of 670) |
| `giwaxs_submit_record` | 5 accepted, 142 rejected |
| Typical rejection | "0 of the 5 strongest film rings are accounted for". In the example checked, the agent submitted without calling `giwaxs_index_film` |
| Formatting errors | `ValueError: unexpected tokens remaining in message header` (gpt-oss tool call that vLLM's parser can't read) |
| Model calls per attempt | ~7 |

Both models had working tools. The difference is in how the model used them: Inkling indexed and checked before submitting, and its tool calls always parsed.

To do: a final, whole-run tool-call count for Inkling (§13 script 3), and LLM time per call for Inkling. gpt-oss: 4915 calls, median 1.7 s, p90 13.5 s.

---

## 5. Memory, CPU and LLM load

### Node telemetry (Inkling run, each node at its peak: 4 vLLM servers + 25 agents)

| Node | CPU peak | RAM peak | Server queue (max waiting) |
|---|---|---|---|
| node-0000 | 24 cores | 46.3 GB | 0 |
| node-0001 | 23 cores | 46.2 GB | 0 |
| node-0002 | 26 cores | 46.5 GB | 0 |
| node-0003 | 22 cores | 45.3 GB | 0 |
| **Reserved by the profile** | **128 cores** | **200 GB** | |
| **Share used** | **~18–20%** | **~23%** | **never queued** |

- **GPU memory:** the peak was ~148 GB over 4 GPUs (~37 GB per 40 GB GPU). That's vLLM pre-allocating most of each GPU at startup, so it doesn't measure load.
- **Host memory:** 24 GB per Inkling server was enough. No out-of-memory errors.

### LLM load

| | gpt-oss-20b | Inkling-2-Mini |
|---|---|---|
| Share of an agent's time spent in LLM calls | n/a | **~50%** (median over records) |
| Requests running per server | median 2, max 7 (from vLLM logs) | ~3 of 8 on average (≈ 6.25 agents × 50%) |
| Requests waiting | > 0 in 1 of 1139 samples | 0 in every node-queue sample |
| KV cache usage | max 4% | n/a: this vLLM nightly prints load statistics in another format; the §13 load script found none |
| Preemptions | 0 | n/a |

### How many agents per node would fit (estimate, not measured)

| Limit | Headroom at 25 agents/node | Agents per node it would allow |
|---|---|---|
| LLM request slots (8 per server × 4 servers, agents ~50% in calls) | ~2.5× | **~50–64** (the first limit) |
| CPU (peak ~24 of 128 cores) | ~5× | well over 64 |
| RAM (peak ~46 of 200 GB) | ~4× | well over 64 |

What that would mean, to confirm with a test:

| Agents | Today's layout | Denser layout (~12–16 agents per server) |
|---|---|---|
| 100 | 4 nodes | **2 nodes** |
| 1,000 | 40 nodes | **~16–20 nodes** |

A denser layout needs smaller per-agent reservations in the profile:

| Setting | Now | Denser test |
|---|---|---|
| `workers_per_node` | 25 | 50 |
| `worker_cpus` | 2 | 1 |
| `worker_memory_gb` | 4 | 2 |
| `model_cpus` | 16 | 16 (4 × 16 + 50 + 4 coordinator = 118 of 128 cores) |

Suggested test: exp1_200, 100 agents on 2 nodes. Compare LLM time per call and the agent phase (22.5 min) with this run.

---

## 6. Results transfer (NERSC → Mac)

| | gpt-oss-20b | **Inkling-2-Mini** |
|---|---|---|
| First result on the Mac | | 17:33:32 |
| Last record / last evidence | 18:38:56 / 18:38:59 | 17:52:32 / 17:52:35 |
| Job end → last result | <1 min | ~0.4 min |
| Records / evidence synced | | 7.28 MB / 1.43 MB (201 + 201 files) |
| All files written after submit (incl. monitoring) | | 578 files, 59.8 MB |
| Lag per record (finished on NERSC → on Mac), median / max | 3.0 / 6.2 min | **8.1 / 11.5 min** |

- **The tail is fast in both runs:** the fast-sync fix delivers the last results within a minute of the job ending.
- **During the run, Inkling's results reached the Mac later.** Most of its frames finished in a burst between ~17:32 and 17:47, so each sync round had more to fetch. This explanation isn't confirmed from the gateway logs. It delays the UI's live view, not the total.

---

## 7. Notes and corrections

- An earlier live estimate put "all 16 servers ready" at ≤17:36 (≤13 min). The logs show ~17:28:06 (~5 min after job start). A `tail -n 1` had shown a stale progress-bar line.
- gpt-oss's 12% `ValueError`s, and many of its rejections, come from the model and the parser, not from FORGE or NERSC. On the same data and checks, Inkling had none.
- One run per model. Repeat runs would show how much timing and outcomes vary.

---

## 8. Follow-ups

- [ ] Final tool-call counts and LLM time per call for Inkling (§13 script 3).
- [ ] Adapt the server-load script to this vLLM nightly's log format (or read its `/metrics`).
- [ ] Denser-layout test: 100 agents on 2 nodes (`workers_per_node` 50, `worker_cpus` 1, `worker_memory_gb` 2).
- [ ] Review the 3 `low_diligence` answers and the retried frame (`PM6_RE_37_0p1_1173`) in the UI.
- [ ] Before 1,000 agents: the 100-agent pilot cap (`PILOT_WORKER_CAP`), and a NERSC-side dataset to avoid ~1.5 h of upload for 2,000 frames.
