# 1,000 agents on 2,000 real GIWAXS frames with Inkling-2-Mini (Dec 4, 2026)

Author: Xiaoya Chong · Date: 2026-12-04 (Pacific) · Code: branch `xchong/fast-upload` (on top of `xchong/merge-tanny`), commit `b2f9253`

This is the first 1,000-agent fleet run: 20 Perlmutter nodes, 80 Inkling-2-Mini servers, 2,000 real GIWAXS frames. A first attempt failed after 23 minutes because of a monitoring size limit. The fixed run (`v2`) completed, with an agent answer for 1,998 of the 2,000 frames.

Related docs:

- [`04-inkling-env-setup.md`](04-inkling-env-setup.md): Inkling environment and warm-up.
- [`05-inkling-vs-gptoss-exp1-100agent.md`](05-inkling-vs-gptoss-exp1-100agent.md): the 100-agent runs.
- [`10-fleet-run-monitoring.md`](10-fleet-run-monitoring.md) §13: the timing and outcome scripts.

Secrets are left out: no keys, tokens or IP addresses.

---

## 1. Setup

| | |
|---|---|
| Dataset | `exp1_2000`: the first 2,000 merged images of exp1 by file name (incident angles 0.05–3.0°, 21 angles), 1679 × 1475 px, 8.4 GB of frames, AgBeh calibration from `exp1_200` |
| Task | Index film peaks & identify lattice (`giwaxs_fit`), Thorough, baseline on, max 3 attempts per frame |
| Model | Inkling-2-Mini (vLLM nightly `0.34.1rc1.dev412`, env on scratch), `max_num_seqs` 8 |
| Profile | `prod-inkling-20node-1000`: 20 nodes × 4 A100 (40 GB), 80 servers, **50 agents per node** (~12.5 per server), 1 CPU and 2 GB per agent, 24 GB per server, premium, 120 min |
| Upload settings | `upload_chunk_mb` 8, `upload_concurrency` 8 |
| Runs | 1st: job 62655111, run `20261205-033019-exp1-2000-1000agent-20node` (**failed**). v2: job 62665587, run `20261205-051300-exp1-2000-1000agent-20node-v2` (**completed**) |

![Mac to NERSC data flow for a 1,000-agent run: gateway in Docker on the Mac, SFAPI, the run folder on $PSCRATCH, one Slurm job on 20 nodes with 80 Inkling vLLM servers and 1,000 agents (numbers from v5).](images/1k-transfer-overview.png)

*Figure: data flow for a 1,000-agent run (numbers from v5, doc 07). Editable source: `images/1k-transfer-overview.svg`.*

![Layout of one 1,000-agent job: 20 nodes, each with 50 agent processes on its CPUs and 4 GPUs running one vLLM server each; agent n calls server n mod 80, so each server serves 12–13 agents, mostly from another node.](images/1k-node-layout.png)

*Figure: where the agents and LLM servers run. Agent n calls server n mod 80 of the job's server list, so a node's agents mostly use GPUs on other nodes. Editable source: `images/1k-node-layout.svg`.*

### Code changes needed for this run (all on `xchong/fast-upload`)

| Change | Why |
|---|---|
| Upload chunk size configurable (`upload_chunk_mb`, up to 16 MiB); up to 16 parallel uploads | Upload time is set by the number of SFAPI requests. With 8 MiB chunks each ~4.5 MB frame is one request instead of two, and 8 run at once. ~4× faster (§3) |
| Pilot agent cap `PILOT_WORKER_CAP` 100 → 1000 | FORGE refused more than 100 agents in a pilot profile |
| `supervision/events.jsonl` sent as new lines only; an oversize monitoring file is skipped instead of raising | The cause of the first run's failure (§2) |

---

## 2. First attempt: failed after 23 minutes (job 62655111)

- **What happened:** the coordinator on node 0 crashed at 20:25 with `ValueError: monitoring document exceeds transfer bound`. Node 0 exited with code 1, and Slurm then stopped the other 19 nodes (exit 143). 1,733 frames had results by then. The UI showed the run as "Finished with gaps".
- **Cause:** `supervision/events.jsonl` grew ~2 MB per minute with 1,000 agents, and was sent **whole** in every monitoring round. Copies of 10.7 → 16.7 MB piled up in `monitoring/documents/`. At 17.0 MB it passed the 16 MiB limit for one monitoring file, and the code raised an error instead of skipping it.
- **Side effect:** downloading a new 10–17 MB copy every round made the Mac's results sync fall far behind (1 record on the Mac while NERSC had 646).
- **Fix (commit `b2f9253`):**
  - the events log is published as ≤1 MB pieces of new lines, like the agent records;
  - the Mac downloads only the new pieces and rebuilds the file;
  - an oversize monitoring file is listed in `skipped_oversize` and skipped.

**Proof from the v2 run:**

| Check | Value |
|---|---|
| `events.jsonl` at the end | 55.9 MB, 3.3× the size that crashed the first run |
| Pieces in `monitoring/streams` | 213 |
| `ValueError` in the coordinator log | 0 |
| Job state | COMPLETED |

---

## 3. Timeline (v2 run, Pacific time, Dec 4)

| Stage | Start | End | Duration |
|---|---|---|---|
| **Data transfer (Mac → NERSC)** | | | |
| Preflight + packing 2,000 frames | 21:13:00 | 21:19:13 | 6.2 min |
| Upload 2,003 chunks (8.97 GB, 8 MiB × 8 parallel) | 21:19:13 | 21:41:28 | 22.3 min (6.71 MB/s, 90 chunks/min) |
| **Launch → job submitted** | 21:13:00 | 21:41:59 | **29.0 min** |
| **NERSC run** | | | |
| Queue wait | 21:41:55 | 21:47:51 | 5.9 min |
| Frame rebuild (2,000 frames) | 21:47:51 | 21:55:55 | 8.1 min |
| Servers start → weights loaded (all 80) | 21:55:55 | 22:02:33 | 6.6 min |
| Graph capture → ready | 22:02:33 | 22:02:41 | 0.1 min |
| **Node startup + LLM setup** | 21:47:51 | 22:02:41 | **14.8 min** |
| Agents released (`go.json`) | 22:02:41 | 22:03:45 | 1.1 min |
| Agent work: main pass (1,967 frames, 98.4%) | 22:03:45 | 22:33:45 | 30.0 min |
| Agent work: retries (+30 frames → 1,997, 99.85%) | 22:33:45 | 22:58:01 | 24.3 min |
| Agent work: last 3 frames (3rd attempts; 1 answered, 2 timed out) | 22:58:01 | 23:18:27 | 20.4 min |
| **Agent work total** (2,000 frames) | 22:03:45 | 23:18:27 | **74.7 min** |
| Shutdown | 23:18:27 | 23:27:31 | 9.1 min |
| **Slurm job total** | 21:47:51 | 23:27:31 | **99.7 min** |
| **Results transfer (NERSC → Mac)** | | | |
| First result on the Mac | 22:14:02 | | ~10 min after agents started |
| Lag per result (finished on NERSC → on Mac) | | | median 20.0 min, p90 26.6, max 27.7 |
| Last record / last evidence on the Mac (2,035 + 2,035 files, 76 MB; `events.jsonl` 55.9 MB rebuilt) | | 23:21:24 / 23:21:44 | ~3 min after the last frame |
| **Launch → all results on the Mac** | 21:13:00 | 23:21:44 | **128.7 min** |

Notes:

- **Weight loading:** 45–77 s per server, with 80 servers reading the same 18 GB from CFS at once.
- **Frame rebuild:** 8.1 min for 2,000 frames, against 2.0 min for 200.
- **Upload speed, by settings:**

  | | Upload | Launch → submitted |
  |---|---|---|
  | 200 frames, 4 MiB chunks × 4 parallel | 353 chunks in 8.9 min (1.67 MB/s) | 10.5 min |
  | 2,000 frames, first run, 8 MiB × 8 | 2,003 chunks in 23.9 min (6.26 MB/s) | 29.9 min |
  | 2,000 frames, v2, 8 MiB × 8 | 2,003 chunks in 22.3 min (6.71 MB/s) | 29.0 min |

  The old settings would have needed ~3,500 chunks and ~88 min.

---

## 4. Outcomes and retries

| Final outcome | Frames |
|---|---|
| Agent answer | **1,998 (99.9%)** |
| No answer after 3 attempts (both `frame_timeout` on the 3rd) | 2 |

| Attempts used | Frames |
|---|---|
| 1 | 1,968 (98.4%) |
| 2 | 29 |
| 3 | 3 |
| **Total attempts** | **2,035** (~1.02 per frame) |

Frames are tried **at most** 3 times: a frame gets another attempt only after a failed one (rejected by the checks, no record submitted, or timed out).

### Frames done over time (final result, counted from the agents' release at 22:03:45)

| After release | Frames done | Still open |
|---|---|---|
| +10 min | 601 | 1,399 |
| +20 min | 1,826 | 174 |
| +30 min | 1,967 | 33 |
| +45 min | 1,990 | 10 |
| +60 min | 1,997 | 3 |
| +74.7 min | 2,000 | 0 |

### The last 3 frames (start times reconstructed from end time and duration)

| Frame | Attempt 1 | Attempt 2 | Attempt 3 | Result |
|---|---|---|---|---|
| `LY_P_L_B_TPPM_D10_1_0p2_0208` | ~22:07–22:30, 22 min, rejected | ~22:35–22:56, 21 min, rejected | ~23:04–23:12, 8 min | answered at 23:12:08 |
| `Y6_2_0p19_2192` | ~22:16–22:33, 17 min, rejected | ~22:34–22:51, 17 min, rejected | ~22:57–23:17, 20 min | `frame_timeout`, no answer, 23:17:30 |
| `Y6_3_0p18_2198` | ~22:14–22:32, 18 min, rejected | ~22:33–22:51, 18 min, rejected | ~22:57–23:18, 21 min | `frame_timeout`, no answer, 23:18:27 |

Why the tail was long:

1. **Slow attempts:** on hard frames, attempts ran 15–28 min. The checks kept rejecting, and the agent kept reworking and resubmitting within the attempt.
2. **The 10-minute per-attempt limit didn't stop them:** `frame_timeout_s` is 600 s, yet attempts ran ~20 min, and only two ended as `frame_timeout`, at ~20 min. To check in the code.
3. **Retries wait for their pass to end:** attempt 3 started ~6 min after attempt 2 ended.

Most slow frames were at incident angles of 0.17–0.2° (Y6, IDIC, MALOY, SNO2, L8BO, PM6 samples).

---

## 5. Memory, CPU and LLM load (agents per LLM server)

Same model and task; the 1,000-agent run puts twice as many agents on each server.

| | 100 agents, 4 nodes (~6 per server) | **1,000 agents, 20 nodes (~12.5 per server)** |
|---|---|---|
| LLM call time, median | 2.2 s | **2.3 s** |
| LLM call time, p90 | 26.8 s | **21.0 s** |
| LLM calls | 3,111 | 28,374 |
| Telemetry samples with requests waiting at a server | 0% | **0%** (brief live peaks of 1–4 seen during the run) |
| CPU peak (worst node) | 26 of 128 cores | **41 of 128** |
| RAM peak (worst node) | 46 of 200 GB | **74 of 200 GB** |
| Frame time, median | 216 s | 236 s (+9%) |
| Frame time, p90 | 482 s | 693 s (+44%) |
| Share of a frame spent in LLM calls (median) | 50% | 40% |
| CPU / memory reserved per agent | 2 cores / 4 GB | 1 core / 2 GB |

What this shows:

- **~12.5 agents per server is fine:** LLM calls were no slower, requests rarely waited, and CPU and memory stayed far below the node limits.
- **The longer frame times come from outside the LLM** (tools and checks), since the LLM share fell from 50% to 40%. Likely the harder, mixed-angle data, and possibly 1 CPU per agent instead of 2.
- **Rough capacity:** with ~40% of time in LLM calls, a server with 8 request slots could serve ~8 ÷ 0.4 ≈ **20 agents** before queueing. 1,000 agents might then fit on ~13 nodes. That's untested.

Node telemetry during the first minutes of the failed run (same profile) agreed: 14–30 cores, 64–71 GB, queue max 1–4, queue now 0–1.

---

## 6. Follow-ups

*Updated 2026-12-08:*

- [x] **Shorten the tail:** done on `xchong/retry-tail` (hard per-attempt deadline, retries inside each worker, tail cutoff at 99.5%). v5's agent work took 45.7 min instead of 74.7, and the job 64.6 min instead of 99.7 ([`07-inkling-1000agent-v2-v3-v5-timing.md`](07-inkling-1000agent-v2-v3-v5-timing.md)).
- [x] **Results-sync lag:** in v4, v5 and the Muse run the last result reached the Mac 0.3–1 min after the job ended (results sync while the run is going, and the shorter tail leaves little behind). The per-record lag wasn't measured again; `SYNC_WORKERS` was not changed.
- [x] **Shutdown:** 3.5 min in v4 and v5, 2.6 min in the Muse run (v2: 9.1 min). The 9.1 min came with v2's long tail; the cause wasn't investigated further.
- [x] **UI timeouts at this scale:** results and the frame tool trail now allow 60 s (`00ef79f`, `840b1cf`). The run page itself can still time out at 10 s.
- [ ] **Denser layout test** (~16–20 agents per server), to see how few nodes 1,000 agents need. The Muse run (50 agents per server, at most 8 requests at once, KV cache below 5%) suggests there's plenty of room ([`09-muse-1000agent-exp1-2000-run.md`](09-muse-1000agent-exp1-2000-run.md)).
- [ ] **Data upload:** a NERSC-side dataset (the TIFFs are already on CFS) would remove the 29-min upload and the 8-min frame rebuild.
- [ ] **Tanny:** review the raised pilot cap (100 → 1000), and agree on an approved production profile for runs this large.
