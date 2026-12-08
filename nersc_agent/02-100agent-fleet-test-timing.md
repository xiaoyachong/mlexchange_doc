# FORGE fleet test with 100 agents on 16 GPUs: timing, monitoring and analysis

This page records the 100-agent run of the FORGE agent fleet on Perlmutter on Dec 1, 2026. It covers:

- the data transfer, the NERSC job and the results transfer;
- what the monitoring showed at each stage;
- how many agents one LLM server can take;
- the commands used to get the timing information.

It is compared with the 16-agent run in [01-16gpu-fleet-test-timing.md](01-16gpu-fleet-test-timing.md). The full set of monitoring commands is in [10-fleet-run-monitoring.md](10-fleet-run-monitoring.md).

All times are Pacific.

## 1. Run configuration

| Item | Value |
|---|---|
| Run | `20261202-033819-demo200-100agent-test` (UI name `demo200_100agent_test`) |
| Slurm job | 62392437, QOS premium (`gpu_premium`), 4 nodes, COMPLETED |
| Profile | `prod-4node-100`: 4 nodes × 4 A100 40 GB, `replicas_per_node` 4, `workers_per_node` 25, `model_memory_gb` 16, `host_memory_gb` 200, `max_num_seqs` 16, `wall_minutes` 60, `pilot` true |
| Model | gpt-oss-20b, one vLLM server per GPU = 16 servers |
| Agents | 100 = 25 per node. Agent *n* runs on node *n* mod 4 and calls server *n* mod 16, giving 6–7 agents per server. |
| Data | demo200: 200 synthetic frames, task "Classify scattering pattern", Standard scrutiny |
| FORGE code | Branch `xchong/fleet-scale`: parallel model startup, pilot cap raised from 50 to 100. The shared NERSC folder was switched to it for the test. |
| Final results | 200 frames: **179 agent answers, 21 baseline fallbacks**; 328 attempts |

## 2. End-to-end timeline

| Stage | Start | End | Duration |
|---|---|---|---|
| **Data transfer (Mac → NERSC)** | | | |
| Preflight + packing frames | 19:38:19 | 19:50:08 | 11.8 min (one preflight call hung, then the retry passed) |
| Upload 203 chunks (127.8 MB, one image per chunk, 2 at a time) | 19:50:08 | 20:10:42 | 20.6 min (~103 KB/s) |
| Job submitted | 20:11:28 | | 33.2 min after launch |
| **NERSC run** | | | |
| Queue wait (premium) | 20:11:27 | 20:21:16 | 9.8 min |
| Node startup | 20:21:16 | 20:24:01 | 2.8 min |
| LLM setup (16 servers in parallel) | 20:24:01 | 20:36:58 | **12.9 min** |
| Agents released (`go.json`) | 20:36:58 | 20:37:06 | 8 s |
| Agent work (200 frames, 328 attempts) | 20:37:06 | 20:47:10 | **10.1 min** |
| Shutdown | 20:47:10 | 20:48:45 | 1.6 min |
| **Results transfer (NERSC → Mac)** | | | |
| First evidence file on the Mac | 20:40:45 | | |
| First result record on the Mac | 21:01:47 | | |
| Last record on the Mac, run `finished` | | 21:52:21 | **63.6 min after the job ended** |
| **Total, Launch click → all results in the UI** | 19:38:19 | 21:52:21 | **~2 h 14 min** |

| Category | Time | Share |
|---|---|---|
| Data transfer, both directions | ~97 min (33 up + 64 down) | ~72% |
| Queue + node startup + LLM setup | ~25.5 min | ~19% |
| Agent work | 10.1 min | ~8% |
| Shutdown | 1.6 min | ~1% |

Slurm job length: **27.5 min** on 4 nodes, about **7.3 GPU-hours** at the premium rate (against 12.4 for the 16-agent run).

## 3. Data transfer, Mac → NERSC

| Time | `remote.json` (Mac) | Meaning |
|---|---|---|
| 19:38–19:50 | `staging None (None, None)` | Preflight. The gateway driver was alive (found through `/proc`, since `ps` isn't in the image). One SFAPI call inside preflight hung for ~11 min, `transport_unavailable` was recorded, and the retry passed. |
| 19:50 | 203 chunks packed locally | Preflight passed |
| ~20:00 / ~20:10 | `staging (31, 203)` / `(176, 203)` | Uploading |
| 20:11 | `queued 62392437 (203, 203)` | Submitted. The old `transport_unavailable` message stayed in the file but was harmless. |

While waiting, a side check showed SFAPI `status` (instant), `user` (instant) and `run echo ok` (6 s) all worked. So the hang was inside FORGE's preflight command, not a general SFAPI outage.

The upload was slower than in the 16-agent run (12.5 min). This was right after the Perlmutter outage that day.

## 4. Slurm job

| Time | `squeue` / `sacct` (NERSC) |
|---|---|
| 20:12 | `PD (Priority)`, QOS `gpu_premium`, estimated start 20:33 |
| 20:21:16 | `RUNNING` on nid[008220,008269,008460,008465] |
| 20:48:45 | `COMPLETING`, then `COMPLETED`, elapsed 00:27:29 |

FORGE marks the run `finished` in `status.json` before Slurm ends the job. The gap is the model servers shutting down.

## 5. LLM setup (parallel startup)

| Time | Observation from the model logs |
|---|---|
| 20:24:01–20:24:10 | **All 16 `model-*.log` files created within 9 s**: the parallel startup works (in the sequential run they were spread over ~22 min) |
| 20:26:28 | All 16 at "Using max model len 32768": imports done |
| 20:28:14–16 | All 16 at "Starting to load model": weights loading at the same time |
| 20:30:46 | First server ready |
| ~20:33 | 8 of 16 answering `GET /v1/models 200` |
| ~20:35 | 11 of 16 ready. The last few were still loading weights. |
| 20:36:58 | 16 of 16 ready |

Weight loading time and ready time per server:

| Node | model-0 | model-1 | model-2 | model-3 |
|---|---|---|---|---|
| node-0000 | 249 s / 20:32:56 | 278 s / 20:33:22 | 168 s / 20:31:32 | 128 s / 20:30:53 |
| node-0001 | 162 s / 20:31:26 | 469 s / 20:36:34 | 222 s / 20:32:25 | 438 s / 20:36:03 |
| node-0002 | 355 s / 20:34:39 | 106 s / 20:30:46 | 194 s / 20:31:55 | 303 s / 20:33:46 |
| node-0003 | 383 s / 20:35:05 | 495 s / 20:36:58 | 352 s / 20:34:35 | 409 s / 20:35:31 |

Findings:

- **Setup went from 27.4 min (sequential) to 12.9 min.**
- **Weight loading is now the bottleneck.** With 16 servers reading 13.7 GB each from `$PSCRATCH` at once, loading took **106–495 s** per server, against 59–206 s one at a time. The slowest server sets the agents' start time.
- The coordinator released the agents **8 s** after the last server was ready (2.5 min in the 16-agent run).
- Next improvement: node-local copies of the weights, a container image, or `/global/common/software`.

## 6. Agent work

Progress on NERSC, counting unique frames by their latest attempt:

| Time (approx.) | Frames tried | Agent answers | Fallbacks | Waiting for a retry | Attempts so far |
|---|---|---|---|---|---|
| 20:37:06 | `go.json` written; 100 `agent_worker` logs | | | | |
| ~20:39 | 189/200 | 105 | 0 | 84 | 1st only |
| ~20:41 | 199/200 | 141 | 0 | 58 | 1st: 145, 2nd: 54 |
| ~20:43 | 200/200 | 147 | 0 | 53 | 1st: 135, 2nd: 65 |
| ~20:45 | 200/200 | 168 | 12 | 20 | 1st: 114, 2nd: 64, 3rd: 22 |
| ~20:47 | 200/200 | **179** | **21** | **0** | 1st: 112, 2nd: 48, 3rd: 40 |

| Metric | 100 agents | 16 agents |
|---|---|---|
| Frames per agent | 2 | 12–13 |
| Agent phase | **10.1 min** | 13.6 min |
| Throughput | **19.8 frames/min** | 14.7 frames/min |
| Time per frame, median / p90 / max | 15.8 / 41.2 / 202.0 s | 10.9 / 36.9 / 176.2 s |
| LLM time per frame, median / p90 / max | 13.4 / 28.1 / 64.0 s | 9.3 / 22.0 / 45.0 s |
| Tool time per frame, median / p90 / max | 0.3 / 15.1 / 189.9 s | 0.3 / 14.3 / 165.1 s |
| Tokens in / out | 2,509,989 / 474,111 | 2,378,278 / 411,512 |
| Attempts | 328 | 315 |
| Failed attempts | 149 (45%): 86 `ValueError`, 63 `no_record_submitted` | 127 (40%): 77 `ValueError`, 50 `no_record_submitted` |
| Final: agent answer / baseline fallback | **179 / 21** | 188 / 12 |

Findings:

- **The agent phase is limited by retries and slow frames, not capacity.** Each agent had only 2 frames, and most finished their first pass within 1–2 minutes. The UI showed "13 of 100 working" at ~20:39, and the rest of the phase was retry passes plus a few slow frames: up to 202 s per frame, with tool calls up to 190 s.
- **Failure types and rates match the 16-agent run.** ~40–45% of attempts failed because gpt-oss wrote malformed harmony tool calls (`ValueError`, HTTP 400) or never submitted. Running 100 agents didn't change this: it's a model-quality issue.
- To measure throughput rather than startup and retries, use ~10+ frames per agent (1,000+ frames for 100 agents).

## 7. Agents per LLM server

How 100 agents map onto 16 servers:

- **Where an agent runs:** agent *n* runs on node *n* mod 4, so each node hosts 25 agent processes on its CPUs.
- **Which server an agent calls:** server *n* mod 16, in `endpoints.txt` order (sorted by hostname and port). That gives **7 agents** on each of the 4 servers of the node whose hostname sorts first, and **6** on the other 12. Many agents call a GPU on another node, which is fine on Perlmutter's network.
- **Every GPU runs one vLLM copy.** A second copy on the same GPU would duplicate the 13.7 GB of weights and halve the KV cache with no gain. One server batches all its agents' requests (continuous batching).

Measured load, from the vLLM logs of this run:

| Metric | Value | Meaning |
|---|---|---|
| Peak requests running on a server | 7 | Each server served all its agents at once |
| Peak requests waiting | 0 | Nothing ever queued (`max_num_seqs` 16) |
| Peak KV cache use | 0.9% (of 471,120 tokens) | Memory barely used |
| Preemptions | 0 | No memory pressure |
| LLM time per frame (median) | 13.4 s, against 9.3 s at 1 agent per GPU | **+44% per call** from sharing |
| Throughput | 19.8 frames/min, against 14.7 | **+35% overall** |

How to judge the number of agents per server:

| Signal | Too few | About right | Too many |
|---|---|---|---|
| vLLM `Running:` | 0–2 | a few, steady | at `max_num_seqs` |
| vLLM `Waiting:` | 0 | 0 or brief spikes | > 0 for long stretches |
| KV cache use | < 5% | moderate | near 100%, preemptions |
| LLM time per call vs 1 agent | about the same | moderately higher | 2–3×+ or timeouts |
| Frames/min when adding agents | rises in proportion | still rises | flat or falls |

Conclusion and recommendation:

- **6–7 agents per server is on the small side** for gpt-oss-20b on an A100 40 GB.
- **Suggested default: about 10–12 agents per server,** with `max_num_seqs` kept above the number of agents (16, or 32 for more). For 100 agents, that means 8–10 GPUs (2–3 nodes) instead of 16.
- Confirm with a sweep on 1 node (4 GPUs) with ≥ 10 frames per agent, for example 8 / 24 / 48 / 64 agents, recording frames/min and median LLM time per call. Choose the highest number before throughput stops rising or latency more than doubles.
- **Inkling-2-Mini would take fewer:** about 4–6 per server, since its KV cache on 40 GB is ~117k tokens, it reasons at length, and its test server used `max_num_seqs` 8.

## 8. Results transfer, NERSC → Mac

| Time | Evidence files | Records | Phase | Notes |
|---|---|---|---|---|
| 20:43 | 22 | 0 | running | Evidence downloads first |
| 20:46 | 36 | 0 | running | |
| 20:53 | 108 | 0 | running | |
| ~21:00 | 177 | 35 → 66 | running | First round's records arriving |
| ~21:10 | 177 | 182 | running | First round done (results up to ~20:39). The UI updated to that snapshot. |
| ~21:20 | 185 → 205 | 182 | running | Final round: evidence first |
| ~21:45 | 297 | 300 | running | |
| 21:52 | 297 | **328** | **finished** | Everything on the Mac, including the 21 fallbacks |

| Item | Value |
|---|---|
| Files moved | 328 records (in 316 segment files) + 297 evidence files |
| Data moved | under 1 MB in total (evidence 0.5–2 KB each, records ~3 KB per segment) |
| Lag from "written on NERSC" to "on the Mac", per record | median 40.2 min, max 66.5 min |
| Final results on the Mac | 179 agent answers + 21 fallbacks (same as NERSC) |

Notes:

- There is **one record and one evidence file per attempt**, not per image. 200 images took 328 attempts.
- There are 297 evidence files because baseline fallbacks have no evidence file.
- A few segments hold 2 records, from attempts finished between two publish passes on NERSC.
- The UI updates only when a sync round finishes. It stayed at "182 of 200, Running 91%" until ~21:10, and showed the final state at ~21:52.

Why it's slow (from `execution/sync.py` and `staging.py`):

| Direction | Cause | Effect this run |
|---|---|---|
| Upload | One SFAPI upload per chunk (one image each), 2 at a time (`upload_concurrency` 2, max 4). Every run re-uploads the dataset. | 20.6 min for 128 MB |
| Download | One SFAPI download per file (`adapter.download`), one at a time in a plain loop. Evidence before records. Progress saved only at the end of a round. Gateway runs under amd64 emulation. | ~64 min after the job ended, for < 1 MB |

Each request costs ~8–12 s however small the file, so the cost is per request, not per byte.

Suggested fixes (not applied):

- `upload_concurrency` 4;
- reuse datasets already staged on NERSC;
- download in parallel, with records first;
- bundle small files;
- fetch evidence on demand;
- run the gateway natively or on NERSC Spin.

## 9. Comparison with the 16-agent run (Nov 30)

| | 16 agents | 100 agents |
|---|---|---|
| Launch → submitted | 12.7 min | 33.2 min (preflight retry, slower upload after the outage) |
| Queue | 13.7 min | 9.8 min |
| LLM setup | 27.4 min (sequential) | **12.9 min** (parallel) |
| Agents released after the last server was ready | 2.5 min | 8 s |
| Agent work | 13.6 min | 10.1 min |
| Throughput | 14.7 frames/min | 19.8 frames/min |
| Agents per server | 1 | 6–7 |
| Slurm job | ~46 min | 27.5 min |
| GPU-hours | 12.4 | 7.3 |
| Results on the Mac after the job ended | ≥ 30 min | 63.6 min |
| Agent answers / fallbacks | 188 / 12 | 179 / 21 |
| Failed attempts | 40% | 45% |

The infrastructure scales to 100 agents on 16 GPUs. What remains:

- **Startup:** weight loading under contention.
- **Data movement:** upload and results sync.
- **Model reliability:** gpt-oss tool-call failures.

## 10. Key commands for the timing information

Set these first:

- Mac: `setopt interactive_comments null_glob` and `RUN=$HOME/forge-runs/<run>`
- NERSC: `R=$PSCRATCH/forge-runs/<run>` and `JOB=<slurm job id>`

**Upload and submit timing (Mac):**

```bash
RUN="$RUN" python3 - <<'PY'
import os, glob, json, datetime as dt
R=os.environ["RUN"]; T=lambda t: dt.datetime.fromtimestamp(t).strftime("%H:%M:%S")
launch=dt.datetime.strptime(os.path.basename(R)[:15],"%Y%m%d-%H%M%S").replace(tzinfo=dt.timezone.utc).timestamp()
ch=glob.glob(f"{R}/transfer/chunks/*"); size=sum(map(os.path.getsize,ch)); packed=max(map(os.path.getmtime,ch))
acked=os.path.getmtime(glob.glob(f"{R}/transfer/uploads/*.json")[0])
f=glob.glob(f"{R}/execution/submissions/*.json")[0]; s=json.load(open(f)); at=os.path.getmtime(f)
print("launch           ", T(launch))
print("chunks packed    ", T(packed), f"(+{(packed-launch)/60:.1f} min)")
print("upload done      ", T(acked), f"({(acked-packed)/60:.1f} min, {size/1e6:.1f} MB)")
print("sbatch submitted ", T(at), f"(+{(at-launch)/60:.1f} min) job {s.get('job_id')}")
PY
```

**Slurm queue and job times (NERSC):**

```bash
sacct -j $JOB -X --format=Submit,Start,End,Elapsed,State -n
```

**LLM setup, release, agent work and outcomes (NERSC):**

```bash
R=$R python3 - <<'PY'
import os, re, glob, json, statistics as st, datetime as dt
from collections import Counter
R=os.environ["R"]; T=lambda t: dt.datetime.fromtimestamp(t).strftime("%H:%M:%S"); year=dt.date.today().year
def logtime(s):
    m=re.search(r"(\d{2})-(\d{2}) (\d{2}):(\d{2}):(\d{2})", s); return dt.datetime(year,*map(int,m.groups())).timestamp() if m else None
last=0
for node in sorted(glob.glob(f"{R}/nodes/node-*")):
    row=[]
    for i,f in enumerate(sorted(glob.glob(f"{node}/model-*.log"))):
        txt=open(f,errors="ignore").read(); load=re.search(r"Model loading took [\d.]+ GiB memory and ([\d.]+) seconds",txt)
        init=[l for l in txt.splitlines() if "init engine" in l and "took" in l]; rd=logtime(init[0]) if init else None; last=max(last,rd or 0)
        row.append(f"m{i}: weights {float(load.group(1)) if load else 0:.0f}s ready {T(rd) if rd else '?'}")
    print(os.path.basename(node),"|"," | ".join(row))
print("all servers ready ~",T(last)); go=os.path.getmtime(glob.glob(f"{R}/execution/generations/*/go.json")[0]); print("go.json",T(go))
allr=[json.loads(l) for f in glob.glob(f"{R}/records/agent/*.jsonl") for l in open(f)]; best={}
for r in allr:
    k=r["image_id"]
    if k not in best or r.get("attempt",1)>=best[k].get("attempt",1): best[k]=r
rs=list(best.values()); fin=sorted(r["finished_at"] for r in rs if r.get("finished_at"))
print(f"agent work: first {T(fin[0])} last {T(fin[-1])} | {(fin[-1]-go)/60:.1f} min | {len(fin)/((fin[-1]-go)/60):.1f} frames/min")
q=lambda v: f"median {st.median(v):.1f}s p90 {sorted(v)[int(.9*len(v))-1]:.1f}s max {max(v):.1f}s"
llm=[sum(c[3] for c in (r.get("call_trace") or []) if len(c)>3 and c[3])/1000 for r in rs]
print("per frame:",q([r["seconds"] for r in rs]),"| LLM:",q(llm),"| tool:",q([r.get("tool_seconds",0) for r in rs]))
print(f"tokens in {sum(r.get('input_tokens',0) for r in rs):,} out {sum(r.get('output_tokens',0) for r in rs):,}")
print("final:",dict(Counter(r.get("provenance") or "agent" for r in rs)),"| attempts:",len(allr),"| errors:",dict(Counter(r.get("error_kind") for r in allr if r.get("error_kind"))))
PY
```

**Server load, for the agents-per-server analysis (NERSC):**

```bash
grep -h "Running:" $R/nodes/node-*/model-*.log | grep -oE "Running: [0-9]+" | sort -t' ' -k2 -n | tail -1
grep -h "Running:" $R/nodes/node-*/model-*.log | grep -oE "Waiting: [0-9]+" | sort -t' ' -k2 -n | tail -1
grep -h "Running:" $R/nodes/node-*/model-*.log | grep -oE "KV cache usage: [0-9.]+%" | sort -t: -k2 -n | tail -1
grep -hc "preempt" $R/nodes/node-*/model-*.log | paste -sd+ | bc
grep -hE "KV cache size|Maximum concurrency" $R/nodes/node-0000/model-0.log | cut -c1-200
```

**Progress while it runs.** NERSC, frames done:

```bash
cat $R/records/agent/*.jsonl | python3 -c "
import sys,json,collections as c
best={}
for l in sys.stdin:
    r=json.loads(l); k=r['image_id']
    if k not in best or r.get('attempt',1)>=best[k].get('attempt',1): best[k]=r
v=list(best.values()); fb=sum(r.get('provenance')=='fallback_direct' for r in v)
fail=sum(bool(r.get('error_kind')) and r.get('provenance')!='fallback_direct' for r in v)
print(f'{len(v)}/200 tried | agent {len(v)-fb-fail} | fallback {fb} | retry pending {fail} | attempts', dict(c.Counter(r.get('attempt',1) for r in v)))"
```

Mac, sync progress:

```bash
echo "evidence files: $(find $RUN/evidence -type f | wc -l) | record files: $(find $RUN/records -name '*.jsonl' 2>/dev/null | wc -l) | records: $(find $RUN/records -name '*.jsonl' -exec cat {} + 2>/dev/null | wc -l)"
python3 -c "import json;print(json.load(open('$RUN/execution/remote.json'))['phase'])"
```

**Results transfer timing (Mac, after `finished`):**

```bash
RUN="$RUN" python3 - <<'PY'
import os, glob, json, datetime as dt
R=os.environ["RUN"]; T=lambda t: dt.datetime.fromtimestamp(t).strftime("%H:%M:%S")
segs=sorted(glob.glob(f"{R}/records/agent/*.jsonl"),key=os.path.getmtime); ev=sorted(glob.glob(f"{R}/evidence/*/*"),key=os.path.getmtime)
lags=sorted(os.path.getmtime(f)-json.loads(l)["finished_at"] for f in segs for l in open(f) if json.loads(l).get("finished_at"))
print("first evidence",T(os.path.getmtime(ev[0])),"| last evidence",T(os.path.getmtime(ev[-1])))
print("first record",T(os.path.getmtime(segs[0])),"| last record",T(os.path.getmtime(segs[-1])))
print(f"lag NERSC->Mac: median {lags[len(lags)//2]/60:.1f} min, max {lags[-1]/60:.1f} min")
PY
```

## 11. Re-run with the fast-sync fix (Dec 2)

This is the same test as above (`prod-4node-100`, 100 agents, demo200, gpt-oss-20b) on branch `xchong/fast-sync`, which adds three changes to `xchong/fleet-scale`:

- the gateway downloads records **before** evidence;
- it downloads **8 files in parallel**, reusing one SFAPI client per thread;
- each upload thread reuses one client, and `upload_concurrency` is raised from 2 to 4 (`fleet_hpc.json`).

| Item | Value |
|---|---|
| Run | `20261202-214817-demo200-100agent-fastsync` |
| Slurm job | 62445390, premium, 4 nodes, COMPLETED |
| Final results | 200 frames: **189 agent answers, 11 baseline fallbacks**; 320 attempts (83 `ValueError`, 48 `no_record_submitted`) |

### Timeline (Pacific, Dec 2)

| Stage | Start | End | Duration |
|---|---|---|---|
| Preflight + packing frames | 13:48:17 | 13:49:34 | 1.3 min |
| Upload 203 chunks (127.8 MB) | 13:49:34 | 13:55:09 | **5.6 min** (~36 chunks/min) |
| Job submitted | 13:55:28 | | **7.2 min after launch** |
| Queue wait | 13:55:24 | 13:55:39 | 15 s |
| Node startup + LLM setup (16 servers, parallel) | 13:55:39 | 14:13:14 | 17.6 min (weights 106–573 s per server) |
| Agents released (`go.json`) | 14:13:14 | 14:14:51 | 1.6 min |
| Agent work | 14:14:51 | 14:26:17 | 11.4 min (17.5 frames/min) |
| Shutdown | 14:26:17 | 14:27:18 | 1.0 min |
| Results on the Mac | first record 14:17:48 | last record 14:29:00, last evidence 14:29:04 | **1.8 min after the job ended** |
| **Total, Launch click → all results in the UI** | 13:48:17 | ~14:29 | **~41 min** |

Results lag per record, from written on NERSC to on the Mac: **median 2.3 min, max 4.6 min** (before: 40 and 66 min). Records arrived during the run, ~2 min after the first frames finished on NERSC, and before the matching evidence.

### Before and after

| | Dec 1 (before fix) | Dec 2 (fast-sync) |
|---|---|---|
| Preflight + packing | 11.8 min (1 retry) | 1.3 min |
| Upload | 20.6 min | **5.6 min** |
| Launch → submitted | 33.2 min | **7.2 min** |
| Queue | 9.8 min | 0.3 min |
| Node startup + LLM setup | 15.7 min | 17.6 min |
| Agents released after the last server was ready | 8 s | 1.6 min |
| Agent work | 10.1 min | 11.4 min |
| All results on the Mac after the job ended | 63.6 min | **1.8 min** |
| Lag per record (median / max) | 40.2 / 66.5 min | **2.3 / 4.6 min** |
| **Launch → all results in the UI** | **~2 h 14 min** | **~41 min** |
| Agent answers / fallbacks | 179 / 21 | 189 / 11 |

Where the time goes now:

| Category | Time | Share |
|---|---|---|
| Data transfer, both directions | ~9 min (7.2 up + 1.8 down) | ~22% |
| Queue + node startup + LLM setup + release | ~19.5 min | ~48% |
| Agent work | 11.4 min | ~28% |
| Shutdown | 1 min | ~2% |

Findings:

- **The transfer problem is solved for this data size.** The upload is ~4× faster, and the results sync went from an hour to under 2 minutes after the job ended.
- **LLM startup is now the largest cost.** Weight loading from `$PSCRATCH` with 16 servers at once took up to 9.5 min for one server this time, so the slowest server set the start at 17.6 min after the job began. Node-local weights or a container image would be the next improvement, or long-lived LLM servers to remove it altogether.
- Outcomes vary from run to run (189/11 here, 179/21 the day before). Same model, same failure types.
- Uploading real experimental data (GB scale) still needs larger chunks or staged datasets (section 8). The per-request cost is now amortised, but not removed.

## 12. Follow-ups

- Switch the shared NERSC FORGE folder back to `main` (`git switch main`).
- Score the answers against the known labels (accuracy).
- Sweep agents per server with a larger dataset (≥ 10 frames per agent).
- Faster weight loading (node-local copy or container).
- ~~Upload and sync fixes~~: done on `xchong/fast-sync` (section 11). Next: larger upload chunks or staged datasets for real data.
- Inkling-2-Mini.
