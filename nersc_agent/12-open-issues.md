# Open issues and next steps (as of 2026-12-08)

Author: Xiaoya Chong · Date: 2026-12-08 (Pacific)

Everything still open after the 1,000-agent runs (Inkling v2–v5 and Muse), in one list. Details are in the linked docs.

Secrets are left out: no keys, tokens or IP addresses.

---

## 1. Code: `xchong/retry-tail`

| Issue | Status | Where it's described |
|---|---|---|
| **Merge `xchong/retry-tail`** (hard deadline, retries inside workers, tail cutoff, closing frames at the cutoff, clean time-limit stop) | tested in v4, v5 and the Muse run; needs a review by Tanny and one run at another scale (e.g. 100 agents on `exp1_200`) | [07](07-inkling-1000agent-v2-v3-v5-timing.md), [08](08-inkling-1000agent-runs-and-branches.md) |
| **Clean stop at the time limit** (the job asks the nodes to stop 2 min before the limit and ends COMPLETED with a verdict) | in the batch script since v5; covered by unit tests and a real `bash` run; **no real job has reached the limit yet** | [07](07-inkling-1000agent-v2-v3-v5-timing.md) §7, [08](08-inkling-1000agent-runs-and-branches.md) §3 |
| **The tail cutoff threshold** (99.5%) and the retry budget (0.75 of the frame budget) | chosen from these runs, not tuned; both are environment variables | [07](07-inkling-1000agent-v2-v3-v5-timing.md) §6 |

## 2. UI and gateway

| Issue | Effect | Fix |
|---|---|---|
| **Gave-up frames counted twice** on the run overview | v5 shows "2 failed, 2 gave up" and "4 frames need your attention"; there are only 2 such frames | one line in `frontend/.../OverviewSection.tsx`: count failed as `n_failed − n_gave_up` |
| **A run cut off before its verdict reads "Finished with gaps"** | the first 1,000-agent attempt and v3 (both FAILED in Slurm) look like finished runs | in `execution/remote.py`, show Failed when the coordinator never wrote a final phase and Slurm reports FAILED or TIMEOUT; needs a Docker rebuild |
| **A run with failed frames reads "Failed"** even when the job completed | v4 ("failed: 6 frames failed", job COMPLETED) | partly solved by closing frames at the cutoff (v5 reads "Finished with gaps"); the label rule itself is unchanged |
| **The run page can time out at 10 s** on large runs | the page shows an error, the run is fine | raise `DEFAULT_TIMEOUT_MS` in `httpClient.ts`, or enable Rosetta in Docker Desktop |

## 3. Running the fleet

| Issue | Effect | Next step |
|---|---|---|
| **The 28–32 min upload** from the Mac | the largest fixed cost of a run (about a third of v5's total) | read the TIFFs already on CFS instead of uploading them; that also removes the 3–10 min frame rebuild |
| **An LLM server can hang at start-up** | Muse's first start: 1 of 20 servers hung (a GPU worker crashed compiling kernels, likely 80 workers writing the same compile cache at once); the agents wait for all servers, so the job sat idle until stopped | warm the cache with a 1-node run before a first large run; or have FORGE restart a server whose worker died, or start with 19 of 20 after a while |
| **Start-up time varies a lot** | node start to first agent frame took 7.0–35.6 min across runs | log the LLM-ready time per run (`go.json` isn't synced to the Mac) |
| **The same hard frames fail in every run** | 2–7 frames per run end low diligence or gave up, mostly at 0.18–0.2° incidence (Y6, IDIC, L8BO, MALOY samples) | look at those frames: a task or tool limit is more likely than bad luck |
| **Denser layouts are untested** | Muse used at most 8 of 32 request slots per server with 50 agents, and its KV cache stayed below 5% | try 1,000 agents on fewer nodes (e.g. 10) |
| **Tanny: the pilot agent cap** was raised 100 → 1,000 | large runs use "pilot" profiles | agree on approved production profiles |

## 4. Science and model choice

| Issue | What we know | Next step |
|---|---|---|
| **Which model is right more often** | Inkling and Muse agree on texture for 52.5% of frames, fit quality 73.8%, indexing 58.1%; exp1 has no ground truth | score both on frames with known answers (e.g. the 200-frame set), or have a scientist review a sample where they disagree |
| **Why Muse fails twice as many first attempts** (5.1% vs 2.4%) | it makes Muse's run 16 min longer | break Muse's failed attempts down by error kind (§14.11 of [10](10-fleet-run-monitoring.md) prints it) |
| **Low-diligence answers** (155 Inkling, 218 Muse) | answers the checker didn't accept, kept so the frame has a result | decide whether they need review, or a stronger checker or model |

---

## 5. Done since the first 1,000-agent run (for reference)

- **Monitoring crash** at 17 MB events log: fixed (`b2f9253`), [06](06-inkling-1000agent-exp1-2000-run.md) §2.
- **Long retry tail:** v2 74.7 min of agent work → v5 45.7 min, [07](07-inkling-1000agent-v2-v3-v5-timing.md).
- **Attempts overrunning their budget** (up to 34 min past it in v3): hard cut at budget + 60 s, [07](07-inkling-1000agent-v2-v3-v5-timing.md) §6.
- **Runs ending "Failed" because of skipped final attempts** (v4): frames closed at the cutoff, [08](08-inkling-1000agent-runs-and-branches.md).
- **Shutdown** 9.1 min → 2.6–3.5 min; **results sync** now finishes within 1 min of the job's end.
- **UI timeouts** for results and the tool trail: 60 s.
- **Muse at 1,000 agents:** works with no code change, only a profile, [09](09-muse-1000agent-exp1-2000-run.md).
