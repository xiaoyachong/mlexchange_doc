# 1,000-agent runs on exp1_2000: each run and its code (Dec 4–5, 2026)

Author: Xiaoya Chong · Date: 2026-12-07 (Pacific)

Five runs of the same job: 1,000 agents, 20 Perlmutter nodes, 80 Inkling-2-Mini servers, 2,000 real GIWAXS frames (`exp1_2000`), Thorough, at most 3 attempts per frame, 120-min wall time. This doc lists which branch and commit each run used, what that code changed, and how the run ended.

Related docs:

- [`06-inkling-1000agent-exp1-2000-run.md`](06-inkling-1000agent-exp1-2000-run.md): the first attempt and v2 in detail.
- [`07-inkling-1000agent-v2-v3-v5-timing.md`](07-inkling-1000agent-v2-v3-v5-timing.md): timing of v2, v3 and v5, and how v5 decides retries.

Secrets are left out: no keys, tokens or IP addresses.

---

## 1. Summary

| Run | Date (Pacific) | Branch | Commit | Slurm job | Slurm state | UI | Answered | Job time |
|---|---|---|---|---|---|---|---|---|
| v1 (first attempt) | Dec 4 | `xchong/fast-upload` | `5b5a9cb` | 62655111 | FAILED (crash) | Finished with gaps* | 1,677 of 2,000 | about 23 min, crashed |
| **v2** | Dec 4 | `xchong/fast-upload` | `b2f9253` | 62665587 | COMPLETED | Finished | 2,000 (158 low diligence) | 99.7 min |
| v3 | Dec 5 | `xchong/retry-tail` | `c0fd042` | 62723819 | FAILED (stopped at the time limit) | Finished with gaps* | 1,998 | 117.9 min |
| v4 | Dec 5 | `xchong/retry-tail` | `3ac3e0e` | 62732286 | COMPLETED | Failed | 1,994 (6 failed) | 70.6 min |
| **v5** | Dec 5 | `xchong/retry-tail` | `eb9a1d4` | 62738035 | COMPLETED | Finished with gaps | 1,998 (2 gave up) | **64.6 min** |

\* The job was cut off before the run wrote a verdict, so the label is the gateway's default for a finished job, not a real verdict (§4).

Run folders (under `~/forge-runs/` on the Mac and `$PSCRATCH/forge-runs/` on NERSC):

| Run | Folder |
|---|---|
| v1 | `20261205-033019-exp1-2000-1000agent-20node` |
| v2 | `20261205-051300-exp1-2000-1000agent-20node-v2` |
| v3 | `20261206-010431-exp1-2000-1000agent-20node-v3-retrytail` |
| v4 | `20261206-035850-exp1-2000-1000agent-20node-v4-harddeadli` (the name is cut off at this length) |
| v5 | `20261206-062401-exp1-2000-1000agent-20node-v5-cutoffseal` |

---

## 2. Branches

```
tachavez/my-feature (Tanny: Inkling and Muse support)
 └─ xchong/merge-tanny              c423abb  merge of the above
     └─ xchong/fast-upload
         ├─ 839db70  upload: configurable chunk size, up to 16 parallel uploads
         ├─ 5b5a9cb  pilot agent cap 100 → 1000                         ← v1
         ├─ b2f9253  events log sent as new lines; oversize files skipped  ← v2
         ├─ 00ef79f  UI: 60 s for results pages
         └─ 840b1cf  UI: 60 s for a frame's tool trail
             └─ xchong/retry-tail
                 ├─ c0fd042  immediate retries, shorter retry budget, tail cutoff      ← v3
                 ├─ 3ac3e0e  hard frame deadline, new frames first, clean time-limit stop ← v4
                 └─ eb9a1d4  close frames at the cutoff as low diligence or gave up      ← v5
```

Each branch contains everything above it. So v3–v5 have all of v2's upload and monitoring fixes, and v5 has all of the retry changes.

---

## 3. Each run

### v1: first attempt (`xchong/fast-upload` at `5b5a9cb`)

- **Code:** the faster upload (8 MiB chunks × 8 parallel) and the agent cap raised to 1,000. Original retry logic.
- **What happened:** after 23 minutes the coordinator crashed with `ValueError: monitoring document exceeds transfer bound`. The supervision events log had grown to 17 MB and was sent whole in every monitoring round.
- **Result:** 1,691 of 2,000 frames analysed, 1,677 answered. No verdict.
- **Led to:** `b2f9253`, which sends the events log as new lines only and skips oversize files instead of crashing.

### v2: first full run (`xchong/fast-upload` at `b2f9253`)

- **Code:** v1 plus the events-log fix. Original retry logic: retries in launcher passes, so a retry waits for the whole pass to end; 20-minute budget per attempt; the budget is only checked between agent steps.
- **Result:** COMPLETED in 99.7 min. Verdict `complete (158 low diligence)`. The 3 hardest frames used all 3 attempts; two of their final attempts timed out, and FORGE kept their best refused answer as low diligence.
- **Problem:** a 20+ minute tail per hard frame. The last 3 frames held 80 GPUs for about 30 minutes.

### v3: immediate retries (`xchong/retry-tail` at `c0fd042`)

- **Code changes:**
  - **Immediate retries:** a failed frame is retried by the same worker at once, instead of at the next launcher pass.
  - **Shorter retry budget:** 0.5 of the frame budget, so 10 minutes.
  - **Tail cutoff:** no new retries once 99.5% of frames are answered.
- **What happened:** one worker spent 38 minutes retrying its first frame before starting its second. That second frame then ran far past its budget: a long tool call isn't checked, and the timeout could be caught by tool error handling. It held the job until Slurm's time-limit warning, and the batch script killed the job step.
- **Result:** FAILED after 117.9 min. 1,998 answered, 1 failed, 1 never recorded. No verdict written. Half of the 10-minute retries timed out again.
- **Led to:** `3ac3e0e`.

### v4: hard deadline (`xchong/retry-tail` at `3ac3e0e`)

- **Code changes:**
  - **Hard deadline:** a timer cuts each attempt at its budget + 60 s, even mid-call, and the timeout can no longer be caught by tool error handling.
  - **New frames first:** retries go after the worker's untried frames.
  - **Retry budget:** 0.75 of the frame budget, so 15 minutes.
  - **Clean time-limit stop:** the batch script asks the nodes to stop instead of killing them. Not active in v4: the Mac gateway, which writes the batch script, hadn't been rebuilt.
- **Result:** COMPLETED in 70.6 min. No attempt passed its cap (max 20.7 and 16.1 min). But the verdict was `failed: 6 frames failed`: the cutoff skipped those frames' final attempts, so they were never closed the way a final attempt closes a frame.
- **Led to:** `eb9a1d4`.

### v5: frames closed at the cutoff (`xchong/retry-tail` at `eb9a1d4`)

- **Code change:** when the cutoff stops a frame's retries, the worker closes it at once, as its final attempt would. A refused answer is kept as **low diligence**; a frame with no answer is marked **gave up**. The closing record has `stop_reason: tail_cutoff`. The Mac gateway was rebuilt, so the job also had the clean time-limit stop. It wasn't needed: the job ended long before the limit.
- **Result:** COMPLETED in 64.6 min. Launch to all results on the Mac: 94.0 min. Verdict `incomplete: 2 frames gave up`, UI *Finished with gaps*. 3 frames closed at the cutoff: 1 low diligence, 2 gave up.

---

## 4. Where the code runs

| Part | Runs on | Gets new code by |
|---|---|---|
| Agent workers, retries, deadlines, cutoff (`worker.py`, `attempts.py`) | NERSC compute nodes | `git pull` in `/global/cfs/cdirs/als/synaps/agentic/forge` |
| Node runners and coordinator (`node.py`, `cluster.py`, `launch.py`) | NERSC compute nodes | `git pull` on NERSC |
| Gateway: upload, batch script (`slurm.py`), job submission, results sync | Docker on the Mac (`forge-fleet-worker:nersc`) | **Docker rebuild** |
| UI | Mac (`npm run dev`) | the local repo |

The batch script comes from the gateway, so a change to `slurm.py` only reaches new jobs after a Docker rebuild. That's why v4 ran the old batch script.

---

## 5. Known issues found in these runs (not yet fixed)

- **The UI counts gave-up frames twice:** v5 shows "2 failed, 2 gave up" and "4 frames need your attention", but there are only 2 such frames. The fix is in `OverviewSection.tsx`.
- **The gateway labels a run that was cut off as "Finished with gaps":** when the coordinator never writes a final phase, as in v1 and v3. A run that crashed should read Failed. The fix is in `remote.py` and needs a Docker rebuild.
- **The clean time-limit stop is untested in a real job:** only unit tests and a real `bash` run of the script cover it.
- **`xchong/retry-tail` isn't merged:** it needs one more run at a different scale and a review by Tanny.
