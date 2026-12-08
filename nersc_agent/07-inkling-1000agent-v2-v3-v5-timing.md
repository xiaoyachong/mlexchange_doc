# 1,000-agent runs on exp1_2000: timing of v2, v3 and v5 (Dec 4–5, 2026)

Author: Xiaoya Chong · Date: 2026-12-06 (Pacific)

Three runs of the same job: 1,000 agents, 20 Perlmutter nodes, 80 Inkling-2-Mini servers, 2,000 real GIWAXS frames. Only the retry and timeout code changes between them. v2 is the first full run ([`06-inkling-1000agent-exp1-2000-run.md`](06-inkling-1000agent-exp1-2000-run.md)). v3 and v5 test the retry changes on branch `xchong/retry-tail`.

Related docs:

- [`06-inkling-1000agent-exp1-2000-run.md`](06-inkling-1000agent-exp1-2000-run.md): v2 in detail (setup, memory, CPU, LLM load).
- [`10-fleet-run-monitoring.md`](10-fleet-run-monitoring.md) §13: the timing and outcome scripts.

Secrets are left out: no keys, tokens or IP addresses.

---

## 1. The runs

| | v2 | v3 | v5 |
|---|---|---|---|
| Run | `20261205-051300-exp1-2000-1000agent-20node-v2` | `20261206-010431-exp1-2000-1000agent-20node-v3-retrytail` | `20261206-062401-exp1-2000-1000agent-20node-v5-cutoffseal` |
| Slurm job | 62665587 | 62723819 | 62738035 |
| Code | `xchong/fast-upload` (`b2f9253`) | `xchong/retry-tail` (`c0fd042`) | `xchong/retry-tail` (`3ac3e0e` + cutoff closing records) |
| How retries work | In launcher passes: a retry waits for the whole pass to end. Full 20-min budget per attempt. | Immediately, in the same worker, before its other frames. Retries get 10 min (0.5 of the budget). No new retries after 99.5% answered. | After the worker's untried frames. Retries get 15 min (0.75). No new retries after 99.5% answered, and frames stopped there are closed (§5, §6). |
| Budget enforced? | Only between agent steps; long tool calls overran it | Same as v2 | **Yes**: a hard cut at budget + 60 s, even mid-call |
| Slurm state | COMPLETED | **FAILED**: stopped by the time-limit warning | COMPLETED |
| UI | Finished | Finished with gaps | Finished with gaps |

Same setup for all three: `prod-inkling-20node-1000` (20 nodes × 4 A100 40 GB, 50 agents per node, about 12.5 per server, 1 CPU and 2 GB per agent), Thorough (20-min budget for the first attempt), at most 3 attempts per frame, 120-min wall time, uploads of 8 MiB × 8 parallel.

---

## 2. Timeline (Pacific time; v2 on Dec 4, v3 and v5 on Dec 5)

| Stage | v2 | v3 | v5 |
|---|---|---|---|
| **Data transfer (Mac → NERSC)** | | | |
| Pack 2,000 frames into chunks | 21:13:00 – 21:19:13 · 6.2 min | 17:04:31 – 17:10:48 · 6.3 min | 22:24:01 – 22:30:27 · 6.4 min |
| Upload 2,003 chunks (8.97 GB) | 21:19:13 – 21:41:28 · 22.3 min (6.71 MB/s) | 17:10:48 – 17:32:17 · 21.5 min (7.0 MB/s) | 22:30:27 – 22:52:05 · 21.6 min (6.91 MB/s) |
| **Launch → job submitted** | **29.0 min** (21:41:59) | **28.1 min** (17:32:35) | **28.4 min** (22:52:24) |
| **NERSC job** | | | |
| Queue wait | 21:41:55 – 21:47:51 · 5.9 min | 17:32:35 – 17:32:37 · 0.0 min | 22:52:24 – 22:53:05 · 0.7 min |
| Frame rebuild (Slurm `batch` step) | 21:47:51 – 21:55:55 · 8.1 min | 17:32:37 – 17:42:11 · 9.6 min | 22:53:05 – 22:59:02 · 6.0 min |
| LLM servers load → all 80 ready | 21:55:55 – 22:02:41 · 6.7 min | not recorded | 22:59:02 – 23:04:26 · 5.4 min |
| Ready → first agent frame | 22:02:41 – 22:03:45 · 1.1 min | not recorded | 23:04:26 – 23:08:33 · 4.1 min |
| *Node start → first agent frame (both rows above)* | *7.8 min* | *17:42:11 – 18:17:48 · 35.6 min* | *9.5 min* |
| **Agent work** (first frame → last record) | 22:03:45 – 23:18:27 · **74.7 min** | 18:17:48 – 19:30:29 · **72.7 min**, cut off at the time limit (last answer 19:17:40, at +59.9 min) | 23:08:33 – 23:54:14 · **45.7 min** |
| Shutdown (last record → job end) | 23:18:27 – 23:27:31 · 9.1 min | none: the job was stopped | 23:54:14 – 23:57:43 · 3.5 min |
| **Slurm job total** | 21:47:51 – 23:27:31 · **99.7 min** | 17:32:37 – 19:30:29 · **117.9 min** (FAILED) | 22:53:05 – 23:57:43 · **64.6 min** |
| **Results transfer (NERSC → Mac)** | | | |
| First result on the Mac | 22:14:02 | 18:25:21 | 23:15:11 |
| Last result on the Mac | 23:21:44 | 19:32:27 (+2.0 min after job end) | 23:58:02 (+0.3 min after job end) |
| **Launch → all results on the Mac** | **128.7 min** | **147.9 min** | **94.0 min** |

Notes:

- **The data transfer is the same in all three runs**, about 28–29 min. The retry changes don't touch it.
- **The start-up varies from run to run, independent of the code:** the frame rebuild took 6.0–9.6 min, and node start to first agent frame took 7.8–35.6 min. v3's 35.6 min wasn't investigated: its LLM logs weren't kept, but no server errors were seen.
- **v5's job is 35 min shorter than v2's.** About 29 min of that is agent work (the tail of slow frames), and 5.6 min is shutdown.
- **Results arrive almost as soon as the job ends:** in v3 and v5 the results synced while the job ran, so only a handful of files were left at the end.

---

## 3. v5 timing in detail

Run `20261206-062401-exp1-2000-1000agent-20node-v5-cutoffseal`, Slurm job 62738035, Dec 5, Pacific time.

| Stage | Start | End | Duration |
|---|---|---|---|
| **Data transfer (Mac → NERSC)** | | | |
| Pack 2,000 frames into chunks | 22:24:01 | 22:30:27 | 6.4 min |
| Upload 2,003 chunks (8.97 GB, 6.91 MB/s) | 22:30:27 | 22:52:05 | 21.6 min |
| Submit Slurm job | 22:52:05 | 22:52:24 | 0.3 min |
| **Launch → job submitted** | 22:24:01 | 22:52:24 | **28.4 min** |
| **NERSC job** | | | |
| Queue wait | 22:52:24 | 22:53:05 | 0.7 min |
| Frame rebuild | 22:53:05 | 22:59:02 | 6.0 min |
| LLM servers load → all 80 ready | 22:59:02 | 23:04:26 | 5.4 min |
| Ready → first agent frame | 23:04:26 | 23:08:33 | 4.1 min |
| Agent work (first frame → last record) | 23:08:33 | 23:54:14 | 45.7 min |
| Shutdown (last record → job end) | 23:54:14 | 23:57:43 | 3.5 min |
| **Slurm job total** (COMPLETED, exit 0:0) | 22:53:05 | 23:57:43 | **64.6 min** |
| **Results transfer (NERSC → Mac)** | | | |
| First result on the Mac | 23:15:11 | | 6.6 min after the first agent frame |
| Last result on the Mac (2,050 evidence bundles) | | 23:58:02 | 0.3 min after the job ended |
| **Launch → all results on the Mac** | 22:24:01 | 23:58:02 | **94.0 min** |

### Agent work

| Frames answered | Time (after first agent frame) |
|---|---|
| 610 | 23:18:33 (+10 min) |
| 1,863 | 23:28:33 (+20 min) |
| 1,977 | 23:38:33 (+30 min) |
| about 1,990 (tail cutoff reached) | about 23:40 |
| 1,995 | 23:48:33 (+40 min) |
| 1,998 (final) | by 23:54:14 (+45.7 min) |

| Attempts | Count | Median | Max |
|---|---|---|---|
| Attempt 1 | 2,000 | 6.1 min | 21.0 min |
| Attempt 2 | 48 | 10.5 min | 16.1 min |
| Attempt 3 | 2 | 12.8 min | 12.8 min |
| Closed at the tail cutoff | 3 | 0 min (no attempt run) | |

The counts at +10/+20/+30/+40 min include only answers without an error; the final 1,998 also includes low-diligence answers.

**Outcome:** 1,998 answered (including low diligence), 2 gave up. The verdict is `incomplete: 2 frames gave up`; the UI shows *Finished with gaps*.

---

## 4. Progress and attempts

### Frames answered, counted from the first agent frame

| After | v2 | v3 | v5 |
|---|---|---|---|
| +10 min | 601 | 552 | 610 |
| +20 min | 1,826 | 1,796 | 1,863 |
| +30 min | 1,967 | 1,916 | 1,977 |
| +40 min | about 1,985 | 1,942 | 1,995 |
| +60 min | 1,997 | 1,966 | 1,996 (finished at +45.7) |

The first 20 minutes are about the same in all three runs; the difference is the tail. v3 and v5 count only answers without an error. v2 counts each frame's final result, so its later numbers are slightly higher.

### Attempts (all records; v5's 3 cutoff closing records excluded)

| Attempt | v2 | v3 | v5 |
|---|---|---|---|
| 1 | 2,000 (1,968 frames needed only this one) | 1,999 · median 6.9 min · **max 25.4** | 2,000 · median 6.1 min · **max 21.0** |
| 2 | 32 | 74 · median 9.7 · max 16.1 | 48 · median 10.5 · **max 16.1** |
| 3 | 3 · 8–21 min | 39 · median 10.1 · **max 32.9** | 2 · 12.8 min |
| Total attempts run | 2,035 | 2,112 | 2,050 |

- **The hard cut works in v5:** no attempt went past its budget + 1 min (21 min for attempt 1, 16 min for retries). In v3 attempts ran 5–13 min past their budget, because the budget was only checked between agent steps.
- **v3's retry budget of 10 min was too short:** about half of its second attempts timed out again (74 second attempts, 39 third). With 15 min, v5 needed 48 second attempts and only 2 third.

---

## 5. Outcomes

| | v2 | v3 | v5 |
|---|---|---|---|
| Answered (FORGE count) | **2,000** (158 low diligence) | 1,998 | **1,998** |
| Not answered | 0 | 1 failed, 1 never recorded | 2 gave up |
| FORGE verdict | `complete (158 low diligence)` | none written (the job was stopped) | `incomplete: 2 frames gave up` |

How the hardest frames ended:

- **v2:** they used all 3 attempts. On the last attempt FORGE keeps the best refused answer as *low diligence*, so every frame ended with an answer. The cost was a 20+ min tail per frame.
- **v3:** one worker spent 38 min on two attempts at its first frame, then started its second frame (`WJL_2_19_0p2_1908`), which ran past its budget until the time-limit warning stopped the job. FAILED, with no verdict.
- **v5:** once 99.5% of frames were answered, 3 frames were closed without a third attempt, as their final attempt would have closed them:
  - `Y6_2_0p19_2192` (rejected twice): its refused answer was kept as **low diligence**;
  - `IDIC_1_0p18_2107` and `L8BO_1_0p2_2025` (timed out twice, no answer submitted): **gave up**.

  The run reads *Finished with gaps*, and **Continue** can still retry the 2 frames that gave up.

The same few frames are hard in every run (incident angles of 0.18–0.2°: Y6, IDIC, L8BO, MALOY samples).

---

## 6. How v5 decides whether a frame gets a 2nd or 3rd attempt

![Retry logic of v2 (retries in launcher passes, each pass waits for the whole previous one, no hard cut) and v5 (retries inside each worker after its untried frames, hard cut at budget + 60 s, tail cutoff at 99.5% closes frames as low diligence or gave up).](images/retry-logic-v2-vs-v5.png)

*Figure: retry logic of v2 and v5. Editable source: `images/retry-logic-v2-vs-v5.svg`.*

**A frame gets another attempt only if this one failed, it still has attempts left, and the run isn't nearly done.** The same check runs after every attempt (`_retry_decision` in `src/forge/fanout/worker.py`):

```
attempt 1 (20 min) ──► accepted answer? ── yes ──► done
                              │ no
                              ▼
          attempts left? (3 at Thorough) ── no ──► done (final-attempt rules)
                              │ yes
                              ▼
               run ≥ 99.5% answered? ── yes ──► closed: low diligence or gave up
                              │ no
                              ▼
attempt 2 (15 min, with feedback) ──► same checks ──► attempt 3 (15 min, final)
```

```python
if accepted_answer(rec, ...) is not None or is_connection_failure(rec):
    return "done"      # 1. answered, or the model server was down (the launcher handles outages)
if record.attempt + 1 > budgets[record.image_id]:
    return "done"      # 2. no attempts left (3 at Thorough)
if tail_reached(run_dir):
    return CUTOFF      # 3. the run is ≥ 99.5% answered: close the frame now
return "retry"         # 4. queue another attempt, after the worker's untried frames
```

**1. Did the attempt succeed?** Only if the agent submitted an answer in the task's format **and** the checker didn't refuse it. Anything else is a failure and can lead to another attempt:

| How the attempt ended | Recorded as |
|---|---|
| The checker refused the answer | `rejected` |
| Time ran out (hard cut at budget + 1 min) | `frame_timeout` |
| No answer submitted | `no_record_submitted` |
| Too many agent steps | `recursion_limit` |
| A tool or agent error | e.g. `RuntimeError` |

The one exception is an unreachable model server (`connection`). The worker doesn't retry it at once; the launcher waits for the server and tries later.

**2. Attempts left?** 3 per frame at Thorough. Continue on a finished run can grant more.

**3. Is the run nearly done (the tail cutoff)?** The coordinator updates `summary.json` every few seconds, and the worker reads `answered / total` from it. At **≥ 0.995** (`FORGE_FLEET_TAIL_CUTOFF`; 1,990 of 2,000), no new attempt starts. The same check runs again when a queued retry is about to start. A frame stopped there is closed at once, as its final attempt would close it: a refused answer is kept as **low diligence**; with no answer, the frame **gave up**. The closing record has `stop_reason: tail_cutoff` and no model usage of its own.

**What changes from one attempt to the next:**

| | Attempt 1 | Attempt 2 | Attempt 3 (final) |
|---|---|---|---|
| Time budget | 20 min | 15 min (0.75, `FORGE_FLEET_RETRY_TIMEOUT_FRACTION`) | 15 min |
| Input | the task | the task + **the checker's feedback** on the failed attempt | the task + feedback from attempt 2 |
| When it runs | in order | after the worker's untried frames | after the worker's untried frames |
| If it fails | another attempt | another attempt | **not left empty**: a refused answer is kept as low diligence; with no answer at all, the rule-based answer is used |

**In v5:** 48 frames needed a second attempt and 2 a third. The run crossed 1,990 answered at about 23:40 (1,977 at +30 min, 1,995 at +40 min). Three frames failed their second attempt after that and were closed instead of retried:

| Frame | Attempt 1 | Attempt 2 | Closed at | Result |
|---|---|---|---|---|
| `L8BO_1_0p2_2025` | 20.9 min, timed out | 16.0 min, timed out | 23:48:22 | gave up (no answer to keep) |
| `Y6_2_0p19_2192` | 15.7 min, rejected | 15.3 min, rejected | 23:49:08 | low diligence (refused answer kept) |
| `IDIC_1_0p18_2107` | 21.0 min, timed out | 16.1 min, timed out | 23:51:27 | gave up (no answer to keep) |

The 2 frames that did get a third attempt had failed their second one before the run reached 1,990.

To keep every frame's attempts, as v2 did, switch the cutoff off with `FORGE_FLEET_TAIL_CUTOFF=1`; for v2's full retry budget, set `FORGE_FLEET_RETRY_TIMEOUT_FRACTION=1`. The hard cut and the new-frames-first order stay on either way.

---

## 7. What's left

- [ ] **The ~28-min upload** is now the largest fixed cost. A NERSC-side copy of the dataset (the TIFFs are already on CFS) would remove it and the 6–10-min frame rebuild.
- [ ] **The clean stop at the time limit** (the job asks the nodes to stop 2 min before the limit, so it ends COMPLETED with a verdict) is in v5's batch script, and tested with unit tests and a real `bash` run, but no real job has reached the limit yet.
- [ ] **Start-up time** varies by run (7.8–35.6 min from node start to first agent frame); log the LLM load per run to see why.
- [ ] **Low diligence and gave-up frames**: the UI's review queue lists them; decide whether the 2–3 hard frames per run need a person or a stronger model.

---

## 8. How the numbers were measured

| Number | Source |
|---|---|
| Pack, upload, submit | File times in the run folder on the Mac: `execution/launches/*.json` (`created_at`), `transfer/chunks/*`, `transfer/bundle.json`, `transfer/uploads/*.json`, `execution/submissions/*.json` |
| Queue, rebuild, job total | `sacct -j <job> --format=JobID,State,Start,End,Elapsed`: job start, start of step `.0`, job end |
| LLMs ready | Time of `execution/generations/*/go.json` on NERSC |
| Agent work, attempts, progress | `records/agent/*.jsonl`: each record's `finished_at` and `seconds` (start = finished_at − seconds) |
| Results on the Mac | File times of `records/agent/*` and `evidence/*/*` on the Mac |
| Answered, verdict | `summary.json`, `coverage.json` |

The scripts are in [`10-fleet-run-monitoring.md`](10-fleet-run-monitoring.md) §13. On a NERSC login node without `module load python`, use Python-3.6-compatible scripts: no `capture_output`, no `fromisoformat`.
