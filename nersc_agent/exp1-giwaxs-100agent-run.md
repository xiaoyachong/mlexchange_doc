# 100 agents on real GIWAXS data (exp1_200, Dec 2, 2026)

Author: Xiaoya Chong · Date: 2026-12-02 (Pacific) · Code: `xchong/skip-dlpack-jit` (on top of `xchong/fast-sync`)

The first 100-agent run on **real experimental** data (earlier runs used simulated frames): 200 merged GIWAXS frames from the Australian Synchrotron (SAXS/WAXS beamline, Pilatus 2M, 15 keV, organic PV films). The first attempt timed out during LLM startup. That led to a one-line fix that cuts LLM setup from 17.6 min to 10.6 min. The second attempt completed.

Secrets are left out: no SFAPI client ID or key, no tokens, no IP addresses, no admin key.

---

## Summary

100 agents, 16 GPUs, 200 frames each:

| | Simulated data (demo200, 128 MB) | Real data (exp1_200, 891 MB) |
|---|---|---|
| Task | Classify the pattern (benchmark) | Index film peaks & identify lattice |
| Scrutiny | Thorough, baseline on | Thorough, baseline on |
| Launch → job submitted | 7.2 min | 11.5 min (890 MB upload took 9.7 min) |
| Job start → all 16 LLM servers ready | 17.6 min | ≤10.6 min (startup fix) |
| Agent work | 11.4 min | 50.2 min |
| Slurm job total | 31.6 min | 62.6 min |
| Job end → all results on the Mac | 1.8 min | under 1 min |
| **Launch → all results** | **~41 min** | **~75 min** |

Real data: agent attempts per frame (max 3), and how each frame ended:

| Agent attempts | Agent answer | Baseline fallback | No result (`ValueError`) | Frames |
|---|---|---|---|---|
| 1 | 5 | – | – | 5 |
| 2 | 4 | 114 | – | 118 |
| 3 | 54 | – | 23 | 77 |
| **Total** | **63 (32%)** | **114 (57%)** | **23 (12%)** | **200** |

That's 472 agent attempts in total.

---

## 1. Run configuration

| Item | Value |
|---|---|
| Dataset | `exp1_200`: 200 frames, 1679 × 1475 px, float32 `.npz` (890.6 MB packed, 353 chunks of 4 MB) |
| Task | Index film peaks & identify lattice (`giwaxs_fit`), recipe film candidates sc / bcc / fcc |
| Scrutiny | Thorough (diligence 4), baseline on, max 3 attempts per frame, 600 s per attempt |
| Model | gpt-oss-20b, one vLLM server per A100 |
| Profile | `prod-4node-100`: 4 nodes × 4 GPUs = 16 servers, 25 agents per node, `ready_timeout_s` raised 2700 → 3600 |
| Runs | 1st: job 62459401, run `20261202-235553-exp1-200-100agent` (failed). 2nd: job 62463929, run `20261203-012349-exp1-200-100agent-test2` (completed) |

---

## 2. First attempt: timed out during LLM startup (job 62459401)

| Step | Time (Pacific) | Note |
|---|---|---|
| Job start | 16:07:40 | |
| `srun` (frames rebuilt) | 16:12:28 | 4.8 min |
| vLLM servers launched | 16:18:52–16:19:12 | FORGE node imports took 6.4 min (normally ~2.5) |
| vLLM imports done | 16:28:55 | ~10 min (normally ~2.5) |
| Model loading finished | 16:40:39 … 17:03:54 | **346 s → 1741 s, one server every ~100–120 s** |
| Readiness timeout | ~17:04 | 13 of 16 ready; the last 3 servers were terminated |
| Job end | 17:04:35 | `FAILED`, exit 143 (SIGTERM), 56:55 elapsed |

Two problems stacked up:

1. **Slow CFS.** `import torch` from the CFS environments took 2 min 15 s (CPU time ~10 s). Later in the evening it took 1 min 03 s. Healthy is ~10–20 s. CFS is shared by all users, so this varies from day to day.
2. **A hidden serial queue in model loading.** Each vLLM server tries to JIT-build an optional torch DLPack addon (`tvm_ffi`). The build happens under a file lock in one shared folder, `$PSCRATCH/.cache/tvm-ffi`, set by `models.py`. The build **always fails** on Perlmutter (`UserWarning: Failed to JIT torch c dlpack extension … We recommend installing via pip install torch-c-dlpack-ext`). The folder only ever holds a `.lock` file, never a `.so`. So the 16 servers on all 4 nodes took turns failing the same build, one after another:

| Run | Model loading times (16 servers) | Queue length |
|---|---|---|
| Dec 2, simulated data (fast-sync run) | 106 → 573 s, ~30 s apart | ~8 min (unnoticed) |
| Dec 2, real data, 1st attempt | 346 → 1741 s, ~100 s apart | ~27 min → timeout |
| **Dec 2, real data, 2nd attempt (fixed)** | **49.3 – 49.7 s, all together** | **none** |

All 16 model logs of the earlier simulated-data run contain the same warning, so the bug was in every run. Slow CFS made each failed build ~3× longer and pushed the run past the timeout.

### The fix

`src/forge/fanout/execution/models.py`, `_launch()`: the addon's own switch disables the attempt for the vLLM servers.

```python
environment.setdefault("TVM_FFI_DISABLE_TORCH_C_DLPACK", "1")
```

The addon never worked, so nothing is lost. Test: `tests/fanout/test_node_models.py::test_replicas_skip_the_torch_dlpack_jit`. Branch `xchong/skip-dlpack-jit`; the shared NERSC folder `/global/cfs/cdirs/als/synaps/agentic/forge` was switched to it.

---

## 3. Second attempt: end-to-end timeline (job 62463929)

| Stage | Start | End | Duration |
|---|---|---|---|
| **Data transfer (Mac → NERSC)** | | | |
| Preflight + packing frames | 17:23:49 | 17:25:21 | 1.5 min |
| Upload 353 chunks (890.6 MB) | 17:25:21 | 17:35:01 | 9.7 min (~36 chunks/min, ~1.5 MB/s) |
| Job submitted | 17:35:15 | | **11.5 min after launch** |
| **NERSC run** | | | |
| Queue wait (premium) | 17:35:15 | 17:35:49 | 0.6 min |
| Frame rebuild from chunks (`cluster prepare`) | 17:35:49 | 17:39:16 | 3.5 min |
| `srun` → vLLM imports done (last server) | 17:39:16 | 17:42:59 | 3.7 min |
| Engine start → weight loading (last server) | 17:42:59 | 17:44:23 | 1.4 min |
| Weights (49 s) + compile → all 16 servers ready | 17:44:23 | ≤17:46:22 | ≤2.0 min |
| **Node startup + LLM setup total** | 17:35:49 | ≤17:46:22 | **≤10.6 min** |
| Agents released (`go.json`) | | 17:47:02 | |
| Agent work (200 frames, 472 agent attempts, 3 passes) | 17:47:02 | 18:37:16 | **50.2 min** |
| Shutdown | 18:37:16 | 18:38:23 | 1.1 min |
| **Slurm job total** | 17:35:49 | 18:38:23 | **62.6 min** |
| **Results transfer (NERSC → Mac)** | | | |
| First record on the Mac | 17:53:06 | | ~3 min after the first frames finished |
| Last record / last evidence on the Mac | | 18:38:56 / 18:38:59 | **<1 min after the job ended** |
| Lag per record (median / max) | | | 3.0 / 6.2 min |
| **Total, launch click → all results in the UI** | 17:23:49 | 18:38:59 | **~75 min** |

"All 16 ready" comes from a live check at 17:46:22 (16 of 16 with `Application startup complete`). That vLLM log line has no timestamp, so the script cannot read it.

### Simulated vs real data (both Dec 2, both with fast-sync)

| Stage | Simulated data (demo200, 128 MB) | Real data (exp1_200, 891 MB) | Why |
|---|---|---|---|
| Task | Classify the pattern (benchmark) | Index film peaks & identify lattice | |
| Scrutiny | Thorough (diligence 4), baseline on | Thorough (diligence 4), baseline on | same |
| Launch → job submitted | 7.2 min | 11.5 min | 7× more data. Upload cost is per request: ~36 chunks/min in both runs |
| Job start → all LLM servers ready | 17.6 min | **10.6 min** | DLPack fix: model loading in parallel (49 s) instead of queued |
| Agent work | 11.4 min | 50.2 min | Harder task on real frames: multi-step indexing, most answers rejected by the checks → 87% of frames retried, 3 passes |
| Slurm job total | 31.6 min | 62.6 min | Agent phase |
| Job end → all results on the Mac | 1.8 min | <1 min | fast-sync |
| **Launch → all results** | **~41 min** | **~75 min** | Agent phase and upload |

---

## 4. Outcomes

| Final outcome | Frames | Share |
|---|---|---|
| Agent answer (passed the checks) | 63 | 32% |
| Baseline fallback (numerical baseline used) | 114 | 57% |
| No result (all 3 attempts ended in `ValueError`) | 23 | 12% |

| Agent attempts | Agent answer | Baseline fallback | No result (`ValueError`) | Frames |
|---|---|---|---|---|
| 1 | 5 | – | – | 5 |
| 2 | 4 | 114 | – | 118 |
| 3 | 54 | – | 23 | 77 |
| **Total** | **63 (32%)** | **114 (57%)** | **23 (12%)** | **200** |

472 agent attempts for 200 frames (2.4 per frame); 586 records including the 114 fallbacks.

**Tool calls** (snapshot at ~18:00, 193 attempts, 817 calls):

- **Analysis tools:** `giwaxs_check_geometry`, `find_rings`, `fit_rings`, `index_film`, `match_known_materials`, `find_spots`, `ring_texture` and `index_spots_2d` succeeded **~99.6%** of the time (3 failures out of 670 calls).
- **`giwaxs_submit_record`:** 5 accepted, 142 rejected. That's the checks rejecting the final answer, not a tool failure.

What the outcomes say:

- **Most rejections are correct.** The usual reason: "0 of the 5 strongest film rings (≥ 10 σ) are accounted for". The recipe asks for a cubic lattice (sc / bcc / fcc), but organic PV films (PM6, D18, Y6, …) show lamellar and π-π stacking peaks. In the example frame checked (C_RE_12), the agent found and fitted 38 rings but submitted without calling `giwaxs_index_film`.
- **`ValueError`: `unexpected tokens remaining in message header: Some("to=functions…`.** gpt-oss-20b sometimes puts a tool call in a place vLLM's harmony parser can't read. That's a model and parser issue, not FORGE or NERSC.
- **Retries pay off:** 54 of the 63 agent answers came on the 3rd attempt.

---

## 5. Other observations

- **Long tail.** Retries run in passes (Slurm log: `pass 2 left failed frames in shards […]; retrying them (pass 3)`). The pass-3 frames all started together at ~18:24, and the job waited for the slowest of them. Each agent owns its frames, so the 70–90 idle agents cannot help (no work stealing).
- **Gateway status errors.** After submission, the gateway's status calls returned `transport_unavailable` for ~30 min, while uploads, submit and result downloads worked. FORGE maps any SFAPI failure other than 401/403/404 to this code and does not log the underlying exception. It recovered by itself.
- **The UI's frame panel timed out** (10 s): the gateway rebuilds the q-space image from the full-resolution frame under amd64 emulation. On the same branch, the frame-detail request in the frontend now allows 60 s.
- **A failed run stays "queued" in the UI** if the job dies while the gateway cannot reach NERSC. Marked failed by hand: `phase="failed"` in the run's `execution/remote.json`, with the gateway stopped first.

---

## 6. Key commands

NERSC (login node; run `module load python` first, because the default `python3` is 3.6):

```bash
R=$PSCRATCH/forge-runs/<run-id>; JOB=<job id>
grep -l "Application startup complete" $R/nodes/node-*/model-*.log | wc -l          # servers ready (of 16)
grep -h "Model loading took" $R/nodes/node-*/model-*.log | grep -oE "and [0-9.]+ seconds" | sort -t' ' -k2 -n
grep -l "Failed to JIT" $R/nodes/node-*/model-*.log | wc -l                         # must be 0 with the fix
time /global/cfs/cdirs/als/synaps/agentic/envs/vllm-env/bin/python -c "import torch"  # CFS health: ~10-20 s healthy
find $R -name go.json                                                                # agents released
```

Agents still working (live):

```bash
R=$R python3 - <<'PY'
import glob, json, os, time
R = os.environ["R"]; w = []
for f in glob.glob(f"{R}/heartbeats/shard_*.json"):
    try: h = json.load(open(f))
    except Exception: continue
    if h.get("state") == "working": w.append((h.get("image_id"), h.get("step"), round((time.time() - h.get("frame_started_at", time.time())) / 60, 1)))
print(len(w), "agents still working"); [print(*x) for x in sorted(w, key=lambda x: -x[2])]
PY
```

Tool-call success, attempts and outcomes per frame, and the timing tables: see the scripts in [`fleet-run-monitoring.md`](fleet-run-monitoring.md) §7–9. This run used extended versions that split LLM setup into its stages (imports, weight loading, ready).

---

## 7. Follow-ups

- [ ] Task fit for organic films: a recipe without the cubic-only candidates (lamellar / π-π), Normal scrutiny, or a ring-fit-only task.
- [ ] gpt-oss `to=functions` parse errors (12% of frames): try a newer vLLM / harmony parser, or another model (Inkling-2-Mini profile prepared).
- [ ] Work stealing so idle agents take retries from busy ones (would shorten the ~20 min tail).
- [ ] Log the underlying SFAPI exception behind `transport_unavailable`.
- [ ] Move the vLLM and FORGE environments off CFS (container or `/global/common/software`): ~4 min of imports on a good day, ~16 min on a bad one.
- [ ] Optional: install `torch-c-dlpack-ext` into `vllm-env` (with Tanny's OK), then drop the switch.
- [ ] Frame thumbnails and details: cache a small preview per frame instead of rebuilding from the full-resolution frame.
- [ ] Larger upload chunks, or a NERSC-side dataset (the raw TIFFs are already on CFS), to cut the 9.7 min upload.
