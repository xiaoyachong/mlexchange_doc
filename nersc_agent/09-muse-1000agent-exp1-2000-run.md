# 1,000 agents on 2,000 real GIWAXS frames with Muse Glimmer 30B (Dec 7, 2026)

Author: Xiaoya Chong · Date: 2026-12-07 (Pacific) · Code: branch `xchong/retry-tail`, commit `eb9a1d4` (includes Tanny's Muse support, `194c0f4`)

The same job as the Inkling 1,000-agent runs (1,000 agents, 20 Perlmutter nodes, 2,000 real GIWAXS frames from `exp1_2000`, Thorough, at most 3 attempts per frame), with **Muse Glimmer 30B** in place of Inkling-2-Mini. The first job was stopped after one of the 20 servers hung at start-up; the second, started with **Continue**, **completed with every frame answered**.

Related docs:

- [`07-inkling-1000agent-v2-v3-v5-timing.md`](07-inkling-1000agent-v2-v3-v5-timing.md): the Inkling runs, and how the retry logic works.
- [`08-inkling-1000agent-runs-and-branches.md`](08-inkling-1000agent-runs-and-branches.md): each run's branch and commit.
- Tanny's `docs/hpc/inkling-and-muse.md` (on `tachavez/my-feature`): serving Muse, profiles and her first pilots.

Secrets are left out: no keys, tokens or IP addresses.

---

## 1. Setup

| | |
|---|---|
| Run | `20261207-213925-exp1-2000-1000agent-20node-muse` |
| Slurm jobs | 62830457 (stopped), **62833020** (completed) |
| Model | Muse Glimmer 30B: 30 B parameters, 60 GB, BF16, weights on CFS (`models/Muse-Glimmer-30B`) |
| vLLM env | the same as Inkling: `$PSCRATCH/envs/vllm-inkling-env` (vLLM `0.34.1rc1.dev412`, has the `muse_glimmer` parsers) |
| Profile | `prod-muse-20node-1000` (new; in `~/forge-runs/_config/fleet_hpc.json`) |
| Code changes for Muse | none: Tanny's support is already on the branch; only the profile was added |

**Profile `prod-muse-20node-1000`:**

| Setting | Value | Note |
|---|---|---|
| Nodes, QOS, wall time | 20, premium, 120 min | |
| Muse servers | **1 per node** on all 4 A100-40GB (tensor-parallel 4): **20 in total** | Inkling: 4 per node, 80 in total |
| Agents | 50 per node, **50 per server**, 1 CPU and 2 GB each | Inkling: 12.5 per server |
| Model CPUs / memory | 32 cores / 80 GB | Tanny's pilot profile used 120 GB; lowered to fit 50 agents |
| Context window, request slots | 65,536 tokens, `max_num_seqs` 32 | Tanny's pilot used 8 slots |
| `ready_timeout_s` | 3,600 | |

A smaller profile, `pilot-muse-4gpu` (1 node, 8 agents), was added too, but wasn't needed.

---

## 2. First job: one server hung at start-up (job 62830457)

- **What happened:** 19 of the 20 Muse servers became ready about 20 minutes after the nodes started. On node 18, the worker on GPU 1 crashed at 14:34:44 while compiling its kernels:

  ```
  InductorError: RuntimeError: Failed to run autotuning code block: CUDA driver error: file not found
  Returning 301 (CUDA_ERROR_FILE_NOT_FOUND) from cuModuleLoad
  ```

  The other 3 workers of that server finished compiling, then waited for the dead one indefinitely (`No available shared memory broadcast block found in 60 seconds`, every minute). FORGE saw the server process alive, so it neither restarted it nor started the agents, because they wait for **all** servers.
- **Likely cause:** a race in the shared compile cache. This was Muse's first start in `$PSCRATCH/.cache/forge-vllm`, so all **80 GPU workers on 20 nodes compiled the same kernels at the same time into the same folder**. One loaded a compiled file that another was still writing. This is a reading of the log, not proven.
- **Action:** stopped from the UI at about 45 min (CANCELLED), instead of waiting for the 60-minute readiness limit.
- **Side effect that helped:** the 19 working servers saved their compiled kernels. The cache held all four GPU ranks (`rank_0_0` … `rank_3_0`) for Muse's config, so the second start loaded them instead of compiling.

---

## 3. Timeline (Pacific time, Dec 7)

| Stage | Start | End | Duration |
|---|---|---|---|
| **Data transfer (Mac → NERSC)** | | | |
| Pack 2,000 frames into chunks | 13:39:25 | 13:45:35 | 6.2 min |
| Upload 2,003 chunks (8.97 GB, 5.99 MB/s) | 13:45:35 | 14:10:32 | 25.0 min |
| Submit Slurm job | 14:10:32 | 14:10:52 | 0.3 min |
| **Launch → job submitted** | 13:39:25 | 14:10:52 | **31.5 min** |
| **First job (62830457)** | | | |
| Queue wait | 14:10:52 | 14:13:25 | 2.6 min |
| Frame rebuild, then LLM start-up; 19/20 ready, node 18 hung | 14:13:25 | 14:58:06 | 44.7 min, CANCELLED |
| **Continue (no new upload: all 2,003 chunks were already on NERSC)** | | | |
| Continue pressed → job submitted | 15:18:08 | 15:19:48 | 1.7 min |
| Queue wait | 15:19:48 | 15:19:59 | 0.2 min |
| **Second job (62833020)** | | | |
| Frame rebuild (`batch` step) | 15:19:59 | 15:22:53 | 2.9 min |
| LLM start-up (20/20 ready, warm cache) → first agent frame | 15:22:53 | 15:29:54 | 7.0 min |
| **Agent work** | 15:29:54 | 16:37:58 | **68.1 min** |
| Shutdown | 16:37:58 | 16:40:33 | 2.6 min |
| **Slurm job total** (COMPLETED, exit 0:0) | 15:19:59 | 16:40:33 | **80.6 min** |
| **Results transfer (NERSC → Mac)** | | | |
| First result on the Mac | 15:33:21 | | 3.5 min after the first agent frame |
| Last result on the Mac | | 16:40:55 | 0.4 min after the job ended |
| **Total: launch → all results on the Mac** (the one upload + the completed job) | | | **112.7 min** |

**How the total is counted:** the data was uploaded **once** (31.5 min, before the first job), and the completed job reused it. So the run's total is that upload plus the completed job: 31.5 (launch → submitted) + 0.2 (queue) + 80.6 (job) + 0.4 (last result on the Mac) = **112.7 min**. That's what a clean run without the stopped first job would take, and the figure to compare with the Inkling runs (v5: 94.0 min).

The stopped first job and the wait before Continue are left out of the total. Counted by the clock, the whole afternoon took 181.5 min (13:39:25 → 16:40:55), of which 44.7 min was the stopped job and 20.0 min the gap before Continue was pressed.

Notes:

- **The upload was slower than in the Inkling runs:** 6.0 MB/s against 6.8–7.0, the same data and settings, so most likely the network that day.
- **The frame rebuild took only 2.9 min** on the second job (6.0–9.7 min in the Inkling runs), because the frames were mostly in place from the first job. A clean first run would rebuild in about 6–10 min, so its total would be about 3–7 min longer than 112.7.

---

## 4. Progress and retries

### Frames answered after the agents started (answers without an error)

| | +10 min | +20 min | +30 min | +40 min | +50 min | +60 min | end |
|---|---|---|---|---|---|---|---|
| **Muse** | 933 | 1,818 | 1,940 | 1,966 | 1,982 | 1,987 | 1,988 (+68.1 min) |
| Inkling (v5) | 610 | 1,863 | 1,977 | 1,995 | 1,996 | | done at +45.7 min |

These counts leave out the low-diligence answers kept on final attempts, so Muse ends at 1,988 here; the official count is 2,000 (§6). Muse answers faster at first, then its tail of retries lasts longer.

### Attempts

| Attempt | Runs | Answered | Failed | Median | Max |
|---|---|---|---|---|---|
| 1 | 2,000 | 1,898 (94.9%) | 102 (5.1%) | 4.7 min | 21.1 min |
| 2 | 102 | 63 (62%) | 39 | 8.8 min | 16.0 min |
| 3 (final) | 39 | 39 (100%) | 0 | 11.5 min | 16.1 min |

- **Twice Inkling's first-attempt failures:** 5.1% against 2.4% in v5, so 102 second and 39 third attempts against Inkling's 48 and 2. That's where Muse's extra 22 minutes of agent work go.
- **Every final attempt ended with an answer:** on a frame's last attempt, a refused answer is kept as low diligence.
- **The tail cutoff never applied:** every third attempt had started before the run reached 1,990 answered, so no frame was closed early.
- **The hard deadline held for Muse too:** no attempt passed its cap (21 min for attempt 1, 16 min for retries).

---

## 5. Memory, CPU, GPU and LLM load

| | Muse (20 nodes) | Limit | Inkling (v5) |
|---|---|---|---|
| CPU peak per node | 36–46 cores | 128 | 35 (worst node) |
| Host RAM peak per node | 64–69 GB | 200 GB | 74 GB (worst node) |
| GPU memory per node | 149 GB (about 37 GB per GPU) | 160 GB | about 37 GB per GPU |
| KV cache per server | 2,395,378 tokens (room for about 36 full 65k-token requests) | | |
| KV cache in use (sample during the run) | 0.9–4.6% | 100% | |
| Requests running per server (sample) | 2–8 | 32 slots | |
| Requests waiting | 0 on every node | | 0 |
| LLM calls (per frame) | 31,790 (15.9) | | 28,388 (14.2) |
| Tokens in / out | 390 M / 13.6 M | | 368 M / 10.5 M |
| LLM call time, median / p90 | 2.5 s / 35.8 s | | 2.3 s / 21.2 s |

- **50 agents per Muse server is far from overloading it:** at most 8 requests ran at once, the KV cache stayed below 5%, and nothing queued. Agents spend most of their time in tools.
- **So the same 1,000 agents could probably run on fewer nodes,** perhaps 5–10, by putting more agents on each server. Untested.
- **The model memory reserve of 80 GB was enough:** a whole node peaked at 69 GB.
- **GPU memory near full is expected:** vLLM reserves about 92% of each card at start-up. The KV cache use is the real load measure.

---

## 6. Outcome and comparison with Inkling

| | **Inkling-2-Mini** (v5) | **Muse Glimmer 30B** |
|---|---|---|
| Model | 20 GB, quantized, 1 GPU per server | 30 B, 60 GB, BF16, 4 GPUs per server |
| Servers / agents per server | 80 / 12.5 | 20 / 50 |
| Agent work | **45.7 min** | 68.1 min |
| Slurm job total | **64.6 min** | 80.6 min |
| **Total: launch → all results on the Mac** | **94.0 min** | 112.7 min (one upload + the completed job) |
| First attempts failed | **2.4%** | 5.1% |
| 2nd / 3rd attempts | **48 / 2** | 102 / 39 |
| Accepted by the checker | 1,741 | **1,764** |
| Low diligence | **155** | 218 |
| No check possible (`verification_unavailable`) | 102 | **18** |
| No answer | 2 (gave up) | **0** |
| Verdict | incomplete: 2 frames gave up | **complete (218 low diligence)** |
| Median confidence the agent gave | 0.50 | 0.35 |

### How the answers differ

| Answer field | Inkling (most common) | Muse (most common) | Same answer on the same frame |
|---|---|---|---|
| Texture | mixed 1,164 · highly oriented 330 · fiber 271 · powder 197 | mixed 1,523 · fiber 381 · highly oriented 88 · powder 5 | **52.5%** |
| Fit quality | fair 1,625 · poor 243 · good 130 | fair 1,504 · poor 336 · good 160 | **73.8%** |
| Indexing (kind, lattice) | none 893 · lamellar 582 · simple cubic 316 · orthorhombic 83 | none 1,044 · lamellar 796 · simple cubic 53 · tetragonal 23 | **58.1%** |

Muse is more cautious: lower confidence, more "mixed" textures and lamellar indexing, and far fewer definite lattices (simple cubic on 53 frames against Inkling's 316).

**exp1 has no ground-truth answers, so these numbers show where the models differ, not which one is right.**

---

## 7. Conclusions

- **Muse ran 1,000 agents on 20 nodes and answered every frame,** with no code changes, only a new profile.
- **Inkling is faster:** 16 min less job time, with half Muse's first-attempt failures and far fewer retries.
- **Muse has slightly more accepted answers and no unanswered frames,** but more low-diligence ones.
- **The two models agree on only 52–74% of answers,** so which one to use depends on which is more often right, and that needs ground truth.
- **Muse's servers were barely loaded,** so it could likely do the same work on fewer nodes.

---

## 8. Follow-ups

- [ ] **Score both models on frames with known answers** (for example the 200-frame set), or have a scientist review a sample of the frames where they disagree.
- [ ] **Why do 5% of Muse's first attempts fail?** Break the failures down by error kind (rejected, timeout, step limit, no answer).
- [ ] **Avoid the start-up compile race:** warm the cache with a 1-node run before a first large Muse job, or have FORGE restart a server whose worker has died instead of waiting for it.
- [ ] **Try Muse on fewer nodes** (for example 1,000 agents on 10 nodes, 100 per server, more request slots) and watch the KV cache and `Waiting:`.
- [ ] **Record the exact LLM-ready time:** `execution/generations/*/go.json` on NERSC isn't synced to the Mac, so §3 combines LLM start-up and agent start into one row.

---

## 9. How the numbers were measured

| Number | Source |
|---|---|
| Pack, upload, submit, Continue | File times in the run folder on the Mac: `execution/launches/*.json`, `transfer/`, `execution/submissions/*.json` |
| Job, rebuild, end | `sacct -j <job> --format=JobID,State,Start,End,Elapsed,ExitCode` |
| Agent work, attempts, progress | `records/agent/*.jsonl` (`finished_at`, `seconds`, `attempt`) |
| CPU, RAM, GPU memory | `nodes/node-*/telemetry.json` (peaks per node) |
| KV cache, requests | vLLM logs on NERSC, `nodes/node-*/model-0.log` (`GPU KV cache size`, `Running / Waiting / KV cache usage`) |
| LLM calls, tokens, call time | the records' `n_model_calls`, `input_tokens`, `output_tokens`, `call_trace` |
| Outcome, answers | `coverage.json`, and each frame's latest record with an answer |
