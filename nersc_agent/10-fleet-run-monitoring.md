# FORGE fleet run: monitoring commands

These are the commands to follow a FORGE fleet run from launch to results. They cover:

- pre-launch checks;
- the frame upload (Mac to NERSC);
- the Slurm job;
- LLM setup;
- the agents;
- vLLM load;
- timing;
- the outcomes;
- the results sync (NERSC to Mac);
- troubleshooting.

They were collected during the 16-GPU test (`20261130-212059-demo200-agent16-test2`) and prepared for the 100-agent test. See [01-16gpu-fleet-test-timing.md](01-16gpu-fleet-test-timing.md) for that run's numbers and [README.md](README.md) for setup.

Conventions:

- **Mac** = your laptop terminal (gateway in Docker, results in `~/forge-runs`).
- **NERSC** = a Perlmutter login node.
- Placeholders in `<...>` are yours to fill in. No keys or IPs belong in this file.

## 0. Shell setup (every new terminal)

Mac (zsh):

```bash
setopt interactive_comments            # lets pasted "# comments" work; avoids "quote>" and "head: #" errors
RUN=$(ls -td ~/forge-runs/2026* | head -1); echo $RUN     # newest run on the Mac
```

NERSC:

```bash
R=$(ls -td $PSCRATCH/forge-runs/2026* | head -1); echo $R   # newest run on NERSC
JOB=<slurm job id>                                          # from squeue (section 3)
```

To pick a specific run instead of the newest, set it explicitly, for example `R=$PSCRATCH/forge-runs/20261130-212059-demo200-agent16-test2`.

## 1. Before launching

| Check | Where | Command | Good result |
|---|---|---|---|
| Gateway is up | Mac | `curl -s localhost:8002/healthz; echo` | `{"ok":true,...,"admin_key_set":true}` (empty for the first ~60 s after a restart) |
| Perlmutter status, as FORGE sees it | Mac | `docker exec fleet-viewer-api python -c "from forge.fanout.execution.sfapi import SfapiAdapter; c=SfapiAdapter(); print(c.compute.status); c.close()"` | `StatusValue.active` (FORGE refuses `degraded`) |
| SFAPI key works from this IP | Mac | `docker exec fleet-viewer-api python -c "from forge.fanout.execution.sfapi import SfapiAdapter; c=SfapiAdapter(); print('user:', c.client.user().name); c.close()"` | `user: <your NERSC user>`. A 403 means the IP isn't registered for this key (`curl -4 -s ifconfig.me`). |
| Gateway has the 100-agent cap | Mac | `docker exec fleet-viewer-api python -c "from forge.fanout.execution.resources import PILOT_WORKER_CAP; print(PILOT_WORKER_CAP)"` | `100` |
| Active profile | Mac | `python3 -c "import json;c=json.load(open('$HOME/forge-runs/_config/fleet_hpc.json'));p=c['profiles'][c['default_profile']];print(c['default_profile'],p['qos'],p['nodes'],'nodes x',p['workers_per_node'],'=',p['nodes']*p['workers_per_node'],'agents')"` | e.g. `prod-4node-100 premium 4 nodes x 25 = 100 agents` |
| Shared FORGE code on the test branch | NERSC | `cd /global/cfs/cdirs/als/synaps/agentic/forge && git --no-pager log --oneline -1 && grep -n "PILOT_WORKER_CAP = \|def _await" src/forge/fanout/execution/resources.py src/forge/fanout/execution/models.py` | branch commit, `PILOT_WORKER_CAP = 100`, `def _await` |
| Slurm accepts the request (submits nothing) | NERSC | `sbatch --test-only -A <account> -q premium -C gpu -N 4 --ntasks-per-node=1 --gpus-per-node=4 --cpus-per-task=128 --mem=200G -t 60 --wrap hostname` | `Job ... to start at ...` (`--mem` above 200G fails on GPU nodes) |
| Nothing of yours already running | NERSC | `squeue -u $USER` | only unrelated jobs |

Wait for Perlmutter to come back (Mac; checks every 10 min and speaks when it's active):

```bash
until docker exec fleet-viewer-api python -c "from forge.fanout.execution.sfapi import SfapiAdapter; c=SfapiAdapter(); import sys; s=str(c.compute.status); c.close(); sys.exit(0 if 'active' in s else 1)"; do date; sleep 600; done; echo "Perlmutter is active"; say "Perlmutter is back"
```

## 2. Frame upload (Mac to NERSC)

After you click Launch, a new run folder appears and the run is in the `staging` phase.

Mac, repeat every minute or so:

```bash
RUN=$(ls -td ~/forge-runs/2026* | head -1); echo $RUN
python3 -c "import json;d=json.load(open('$RUN/execution/remote.json'));t=d.get('transfer') or {};print(d['phase'], d.get('job_id'), (t.get('chunks_done'),t.get('chunks_total')), d.get('error'))"
```

- `staging None (N, 203) None`: uploading; N should rise. demo200 is 203 chunks, ~128 MB, ~12 min.
- `queued <job_id> ... None`: the upload finished and the job was submitted.
- `... {'code': 'transport_unavailable', ...}`: an SFAPI call failed. The gateway retries with backoff; if it doesn't recover, see section 10.

Gateway log (Mac; mostly UI polling, but errors show here):

```bash
docker logs fleet-viewer-api 2>&1 | grep -iE "error|sfapi|submit|transport|traceback|exception" | tail -30
```

Remote folder (NERSC):

```bash
ls -td $PSCRATCH/forge-runs/2026* | head -1
ls $R/transfer/chunks | wc -l                      # chunks received
```

## 3. Slurm job

NERSC:

```bash
squeue -u $USER -o "%i %q %D %T %M %R"            # QOS shows as gpu_premium; REASON (Priority) = waiting its turn
squeue -j $JOB -o "%i %q %P %T %r %S"             # %S = Slurm's estimated start time
sacct -j $JOB -X --format=JobID,Account,QOS,NNodes,Submit,Start,End,Elapsed,State
sacct -j $JOB -X --format=JobID,NNodes,AllocTRES%60    # expect node=4 and gres/gpu=16 for 4 x 4 GPUs
squeue -j $JOB -o "%M %L"                         # elapsed / time left
tail -30 $R/logs/slurm-$JOB.log                   # job script output (startup errors show here)
```

FORGE runs **one** Slurm job that spans all nodes; it doesn't submit one job per GPU or per agent.

## 4. LLM setup (vLLM servers)

Expected: `nodes × replicas_per_node` servers, one per GPU. That's 16 for 4 nodes × 4 GPUs.

NERSC:

```bash
ls $R/nodes/                                                         # node-0000 ... node-0003
ls $R/nodes/node-*/model-*.log | wc -l                               # logs created (parallel start: all at once)
ls -l --time-style=+%T $R/nodes/node-*/model-*.log                   # creation times: within seconds = parallel startup works
grep -l "Application startup complete" $R/nodes/node-*/model-*.log | wc -l   # servers ready (target: 16)
grep -L "Application startup complete" $R/nodes/node-*/model-*.log           # which ones are not ready yet
for d in $R/nodes/node-*; do echo "$(basename $d): $(ls $d/model-*.log | wc -l) logs, $(grep -l 'Application startup complete' $d/model-*.log 2>/dev/null | wc -l) ready"; done
for f in $R/nodes/node-*/model-*.log; do echo "== $f"; tail -n 1 "$f" | cut -c1-160; done   # current stage of each server
```

Stages in a vLLM log, in order:

1. "Using max model len": config read.
2. Loading weights or safetensors.
3. "Model loading took …": weights on the GPU.
4. torch.compile.
5. "Graph capturing finished".
6. "init engine … took": ready.
7. "Application startup complete".

Endpoints and the agents' start signal:

```bash
cat $R/nodes/node-*/models.json | grep -o '"http[^"]*"' | wc -l      # endpoints advertised (target: 16)
cat $R/execution/generations/*/endpoints.txt | wc -l                 # endpoints handed to agents (16)
ls -l --time-style=+%T $R/execution/generations/*/go.json            # exists = agents released
tail -5 $R/logs/cluster-coordinator.log
```

If one server stalls or fails: `tail -20 $R/nodes/node-000X/model-N.log`.

## 5. Agents (workers)

One worker = one agent. Each agent uses endpoint number `shard mod (number of servers)`.

NERSC:

```bash
find $R -name "*agent_worker*" | wc -l                               # agent logs (target: number of agents)
cat $R/records/agent/*.jsonl 2>/dev/null | wc -l                     # records written so far (all attempts)
```

Agent processes per node. Run this from a login node; inside a Jupyter job, prefix `srun` with `env -u SLURM_JOB_ID -u SLURM_JOBID`.

```bash
for n in $(scontrol show hostnames $(squeue -j $JOB -h -o %N)); do
  echo -n "$n: "; srun --jobid=$JOB -w $n --overlap -N1 -n1 pgrep -fc agent_worker 2>/dev/null
done                                                                 # sum = number of agents (25 per node for prod-4node-100)
```

Frames per agent, a check that the work is spread evenly:

```bash
cat $R/records/agent/*.jsonl | python3 -c "import sys,json,collections as c;print(sorted(c.Counter(json.loads(l)['shard'] for l in sys.stdin).items()))"
```

In the UI, the Overview page should show "Agents N of N working" with frames appearing in Activity. The UI lags behind NERSC (section 9).

## 6. vLLM load and capacity

NERSC:

```bash
grep -h "Running:" $R/nodes/node-0000/model-0.log | tail -5 | cut -c1-220          # Running/Waiting requests, throughput
grep -h "Running:" $R/nodes/node-*/model-*.log | grep -oE "GPU KV cache usage: [0-9.]+%" | sort -t: -k2 -n | tail -1   # peak KV use
grep -h "Running:" $R/nodes/node-*/model-*.log | grep -oE "Waiting: [0-9]+ reqs" | sort -t: -k2 -n | tail -1          # worst queueing
grep -hE "KV cache size|Maximum concurrency" $R/nodes/node-0000/model-0.log | cut -c1-200                             # capacity per GPU
python3 -c "import json,glob;[print(f.split('/')[-2], round(json.load(open(f)).get('peak_rss_bytes',0)/2**30,1),'GB') for f in sorted(glob.glob('$R/nodes/node-*/telemetry.json'))]"   # host memory per node
```

Reference numbers from the 16-GPU run (gpt-oss-20b, A100 40 GB):

- KV cache: 471,120 tokens.
- Maximum concurrency: 26.95× at 32k tokens.
- Peak KV use: 0.8%.
- Host memory: ~18 GB per node.
- `Waiting` > 0 for long periods means a server is saturated. Look at `max_num_seqs`, or give it fewer agents.

## 7. Timing report (NERSC, after the run or while it runs)

```bash
R=$(ls -td $PSCRATCH/forge-runs/2026* | head -1); JOB=<slurm job id>
sacct -j $JOB -X --format=Submit,Start,End,Elapsed,State -n
R=$R python3 - <<'PY'
import os, re, glob, json, statistics as st, datetime as dt
from collections import Counter
R = os.environ["R"]; T = lambda t: dt.datetime.fromtimestamp(t).strftime("%H:%M:%S")
year = dt.date.today().year
def logtime(s):
    m = re.search(r"(\d{2})-(\d{2}) (\d{2}):(\d{2}):(\d{2})", s)
    return dt.datetime(year, *map(int, m.groups())).timestamp() if m else None
print("\n== LLM setup per node")
last_ready = 0
for node in sorted(glob.glob(f"{R}/nodes/node-*")):
    row = []
    for i, f in enumerate(sorted(glob.glob(f"{node}/model-*.log"))):
        txt = open(f, errors="ignore").read()
        load = re.search(r"Model loading took [\d.]+ GiB memory and ([\d.]+) seconds", txt)
        init = [l for l in txt.splitlines() if "init engine" in l and "took" in l]
        ready = logtime(init[0]) if init else None
        last_ready = max(last_ready, ready or 0)
        row.append(f"m{i}: weights {float(load.group(1)) if load else 0:.0f}s, ready {T(ready) if ready else '?'}")
    print(os.path.basename(node), "|", " | ".join(row))
if last_ready: print("all servers ready ~", T(last_ready))
g = glob.glob(f"{R}/execution/generations/*/go.json"); go = os.path.getmtime(g[0]) if g else None
print("go.json (agents released):", T(go) if go else "missing")
recs = {}
for f in glob.glob(f"{R}/records/agent/*.jsonl"):
    for line in open(f):
        try: r = json.loads(line)
        except Exception: continue
        k = r["image_id"]
        if k not in recs or r.get("attempt", 1) >= recs[k].get("attempt", 1): recs[k] = r
rs = list(recs.values())
print(f"\n== Agent work: {len(rs)} frames")
if rs:
    fin = sorted(r["finished_at"] for r in rs if r.get("finished_at"))
    print("first frame done:", T(fin[0]), " last frame done:", T(fin[-1]))
    if go: print(f"agent phase: {(fin[-1]-go)/60:.1f} min, throughput {len(fin)/((fin[-1]-go)/60):.1f} frames/min")
    sec = [r["seconds"] for r in rs]; tool = [r.get("tool_seconds", 0) for r in rs]
    llm = [sum(c[3] for c in (r.get("call_trace") or []) if len(c) > 3 and c[3])/1000 for r in rs]
    q = lambda v: f"median {st.median(v):.1f}s, p90 {sorted(v)[max(0,int(.9*len(v))-1)]:.1f}s, max {max(v):.1f}s"
    print("per-frame total:", q(sec)); print("  LLM time    :", q(llm)); print("  tool time   :", q(tool))
    print("model calls/frame median", st.median(r.get("n_model_calls", 0) for r in rs),
          "| tool calls/frame median", st.median(r.get("n_tool_calls", 0) for r in rs))
    print(f"tokens: in {sum(r.get('input_tokens',0) for r in rs):,}  out {sum(r.get('output_tokens',0) for r in rs):,}")
    print("stop_reason:", dict(Counter(r.get("stop_reason") for r in rs)))
    print("provenance:", dict(Counter(r.get("provenance") or "agent" for r in rs)))
    print("final errors:", dict(Counter(r.get("error_kind") for r in rs if r.get("error_kind"))))
    print("frames per agent:", dict(sorted(Counter(r["shard"] for r in rs).items())))
PY
```

Read it as a timeline:

1. Job start.
2. Servers ready.
3. `go.json`.
4. First and last frame.
5. Job end.

Setup overhead is job start → `go.json`. Agent work is `go.json` → last frame.

## 8. Outcomes and retries (NERSC)

```bash
cat $R/records/agent/*.jsonl | python3 -c "
import sys,json,collections as c
rs=[json.loads(l) for l in sys.stdin]
print('records (all attempts):',len(rs))
print('by attempt:',c.Counter(r.get('attempt',1) for r in rs))
print('attempt-1 errors:',c.Counter(r.get('error_kind') for r in rs if r.get('attempt',1)==1 and r.get('error_kind')))
print('retry errors:',c.Counter(r.get('error_kind') for r in rs if r.get('attempt',1)>1 and r.get('error_kind')))"
```

```bash
cat $R/records/agent/*.jsonl | python3 -c "import sys,json;[print(r['image_id'],r.get('attempt'),(r.get('error') or '')[:200]) for r in map(json.loads,sys.stdin) if r.get('error_kind')=='ValueError']"   # what the ValueErrors are
grep -l '"fallback_direct"' $R/records/agent/*.jsonl | wc -l    # files holding baseline fallbacks
```

- `provenance: fallback_direct` means the agent failed every attempt and the frame got the numerical baseline's answer.
- The UI counts these as "Answered", so use the NERSC records for the real split between agent answers and fallbacks.

## 9. Results sync (NERSC to Mac)

The gateway copies small result segments over SFAPI, one request each. That's ~15 segments/min, and the sync can run 20–30+ min after the job ends. The UI shows only what has arrived.

Mac:

```bash
RUN=$(ls -td ~/forge-runs/2026* | head -1)
python3 -c "import json;d=json.load(open('$RUN/execution/remote.json'));print(d['phase'], d.get('job_id'), d.get('error'))"   # 'finished' = final sync done
ls $RUN/records/agent/*.jsonl | wc -l; sleep 120; ls $RUN/records/agent/*.jsonl | wc -l                                         # rising = still syncing
cat $RUN/records/agent/*.jsonl | wc -l                                                                                         # records on the Mac
```

NERSC, total to expect:

```bash
python3 -c "import json;d=json.load(open('$R/monitoring/index.json'));print('segments on NERSC:',len(d['segments']))"
cat $R/records/agent/*.jsonl | wc -l                       # records on NERSC
```

Upload and download timing (Mac):

```bash
RUN=$(ls -td ~/forge-runs/2026* | head -1)
RUN="$RUN" python3 - <<'PY'
import os, glob, json, datetime as dt
R = os.environ["RUN"]; T = lambda t: dt.datetime.fromtimestamp(t).strftime("%H:%M:%S")
launch = dt.datetime.strptime(os.path.basename(R)[:15], "%Y%m%d-%H%M%S").replace(tzinfo=dt.timezone.utc).timestamp()
up = glob.glob(f"{R}/transfer/uploads/*.json"); st = json.load(open(up[0])) if up else {}
up_done = os.path.getmtime(up[0]) if up else None
size = sum(os.path.getsize(c) for c in glob.glob(f"{R}/transfer/chunks/*"))
print("== Mac -> NERSC"); print("launch           ", T(launch))
if up_done:
    print("last chunk acked ", T(up_done), f"({st.get('chunks_done')}/{st.get('chunks_total')} chunks, {size/1e6:.1f} MB)")
    print(f"upload time       {(up_done-launch)/60:.1f} min (~{size/1e6/max(up_done-launch,1)*60:.1f} MB/min)")
print("\n== NERSC -> Mac")
segs = sorted(glob.glob(f"{R}/records/agent/*.jsonl"), key=os.path.getmtime)
lags, rows = [], 0
for f in segs:
    arrived = os.path.getmtime(f)
    for line in open(f):
        r = json.loads(line); rows += 1
        if r.get("finished_at"): lags.append(arrived - r["finished_at"])
if segs:
    print(f"{rows} records in {len(segs)} segments, {sum(map(os.path.getsize, segs))/1e6:.2f} MB")
    print("first segment arrived", T(os.path.getmtime(segs[0])), "| last", T(os.path.getmtime(segs[-1])))
    lags.sort(); print(f"lag written on NERSC -> on Mac: median {lags[len(lags)//2]/60:.1f} min, max {lags[-1]/60:.1f} min")
PY
```

The last segment's arrival time is the "results fully on Mac" moment for the end-to-end timeline. The Slurm `Submit` time (section 3) marks the end of the upload phase.

## 10. Troubleshooting

### `transport_unavailable` that doesn't clear

FORGE turns every SFAPI failure into this one code. To see the real error and what step fails, run this on the Mac. It repeats preflight and the `bundle.json` upload, and doesn't submit anything.

```bash
RUN=$(ls -td ~/forge-runs/2026* | head -1); RID=$(basename "$RUN")
ls "$RUN/execution/submissions/" 2>/dev/null          # a file here = sbatch was already attempted
docker exec -i -e RID="$RID" fleet-viewer-api python - <<'PY'
import os, time
import forge.fanout.execution.sfapi as s
orig = s.translated_error
def loud(exc):
    r = getattr(exc, "response", None)
    print("REAL ERROR:", type(exc).__name__, repr(exc)[:300], "| HTTP", getattr(r, "status_code", None), (getattr(r, "text", "") or "")[:300])
    return orig(exc)
s.translated_error = loud
from pathlib import Path
from forge.fanout.supervision.store import read_json
run = Path("/work") / os.environ["RID"]
intent = read_json(run / "execution/current.json"); spec = read_json(run / "launch.json"); prof = intent["profile"]
c = s.SfapiAdapter()
def step(name, fn):
    t = time.time()
    try: fn(); print(f"OK   {name}  {time.time()-t:.0f}s")
    except Exception as e: print(f"FAIL {name}  {time.time()-t:.0f}s  {e!r}"[:300])
step("status", lambda: print("  perlmutter:", c.compute.status))
step("preflight", lambda: c.preflight(prof["id"], spec["n_agents"], spec["model"]))
step("upload bundle.json", lambda: c.upload(intent["remote_dir"] + "/transfer/bundle.json", (run / "transfer/bundle.json").read_bytes()))
c.close()
PY
```

If `submissions/` has a file but no job exists, sbatch was refused. FORGE won't resubmit, to avoid duplicates. Render the exact job script and test it (Mac; submits nothing):

```bash
docker exec -i -e RID="$RID" fleet-viewer-api python - <<'PY'
import os
import forge.fanout.execution.sfapi as s
from pathlib import Path
from forge.fanout.supervision.store import read_json
from forge.fanout.execution.resources import ResourceProfile
from forge.fanout.execution.slurm import render_job
run = Path("/work") / os.environ["RID"]; intent = read_json(run / "execution/current.json")
script = render_job(intent["remote_dir"], ResourceProfile.model_validate(intent["profile"]), intent["generation"], intent["token"])
print("\n".join(l for l in script.splitlines() if l.startswith("#SBATCH")))
c = s.SfapiAdapter(); p = intent["remote_dir"] + "/execution/debug-job.sh"; c.upload(p, script.encode()); print("uploaded", p); c.close()
PY
```

Then on NERSC, read Slurm's actual message:

```bash
sbatch --test-only $R/execution/debug-job.sh
```

Seen so far: `Memory required by task is not available` means `host_memory_gb` must be 200 or less on GPU nodes.

### Stuck run: stop it and launch again

Mac:

```bash
RUN=<path of the stuck run>
cp "$RUN/execution/remote.json" "$RUN/execution/remote.json.bak"
python3 -c "import json;p='$RUN/execution/remote.json';d=json.load(open(p));d['phase']='stopped';json.dump(d,open(p,'w'),indent=2)"
docker restart fleet-viewer-api
```

Then launch a new run from the UI. If a Slurm job exists for the stuck run, also `scancel <job>` on NERSC.

### UI or sync frozen (README §13), or after the Mac slept

```bash
docker restart fleet-viewer-api
sleep 45; curl -s localhost:8002/healthz; echo
```

Then reopen the run page. As a last resort, results are safe on NERSC; copy them by hand:

```bash
rsync -av <user>@perlmutter.nersc.gov:/pscratch/sd/<x>/<user>/forge-runs/<run>/records/ ~/forge-runs/<run>/records/
```

### SFAPI key refused (403)

The IP changed. Check `curl -4 -s ifconfig.me`. Create an SFAPI client in Iris for that IP. From the downloaded `clientid.txt` and `priv_key.pem`:

```bash
{ tr -d '\r\n' < ~/Downloads/clientid.txt; echo; cat ~/Downloads/priv_key.pem; } > ~/nersc-keys/sfapi.pem && chmod 600 ~/nersc-keys/sfapi.pem && docker restart fleet-viewer-api
rm ~/Downloads/priv_key.pem ~/Downloads/priv_key.jwk ~/Downloads/pub_key.pem ~/Downloads/pub_key.jwk ~/Downloads/clientid.txt
```

## 11. After the run

- **Shared FORGE folder back to `main`** (NERSC), unless the team agreed to keep the branch:

  ```bash
  cd /global/cfs/cdirs/als/synaps/agentic/forge && git switch main
  ```

- **Default profile back** (Mac), if wanted: set `default_profile` in `~/forge-runs/_config/fleet_hpc.json`, then `docker restart fleet-viewer-api`.
- **Record the numbers:**
  - the timeline (section 7);
  - outcomes (section 8);
  - transfer (section 9);
  - capacity (section 6).

  Add them to the timing doc for the run.

## 12. More commands used during the 16-GPU test

These were used yesterday but aren't covered above.

### Recent jobs and allocation (NERSC)

```bash
sacct -u $USER -S now-30minutes --format=JobID,JobName%25,QOS,State,NNodes     # did any job get submitted recently?
iris balance -p <project> 2>/dev/null || sshare -A <account>                    # allocation balance / usage
```

### Per-replica startup detail (NERSC)

Log created, then first vLLM line (the gap is the Python and vLLM imports from CFS), then ready:

```bash
for f in $R/nodes/node-*/model-*.log; do
  c=$(stat -c %W "$f"); [ "$c" = 0 -o "$c" = - ] && c=""
  first=$(grep -m1 -oE 'INFO [0-9]{2}-[0-9]{2} [0-9:]{8}' "$f" | awk '{print $3}')
  ready=$(grep -m1 "init engine" "$f" | grep -oE '[0-9]{2}-[0-9]{2} [0-9:]{8}' | awk '{print $2}')
  printf "%s/%s  created %s  first-log %s  ready %s\n" "$(basename $(dirname $f))" "$(basename $f)" "${c:+$(date -d @$c +%T)}" "$first" "$ready"
done
```

vLLM's own breakdown for one node (weights, torch.compile, CUDA graphs, engine init):

```bash
grep -hE "Model loading took|torch.compile takes|Graph capturing finished|init engine .* took" $R/nodes/node-0000/model-*.log | cut -c1-170
```

### Is Perlmutter degraded or in maintenance? (NERSC)

```bash
scontrol show res 2>/dev/null | grep -iE "ReservationName|StartTime|Flags=MAINT" | head
sinfo -p gpu_ss11 -o "%a %D %t" | head
motd | head -30
```

The public status page is `https://www.nersc.gov/live-status/motd/`. Click a "Degraded" item to see its notes.

### Final status per frame on the Mac (after the sync)

This takes the highest attempt per frame, so it matches the NERSC split once the sync is complete:

```bash
RUN=$(ls -td ~/forge-runs/2026* | head -1)
cat $(find $RUN/records -name "*.jsonl") | python3 -c "
import sys,json,collections as c
best={}
for l in sys.stdin:
    r=json.loads(l); k=r['image_id']
    if k not in best or r.get('attempt',1)>=best[k].get('attempt',1): best[k]=r
v=best.values()
print('frames',len(best),'| attempts',c.Counter(r.get('attempt',1) for r in v))
print('provenance',c.Counter(r.get('provenance') or 'agent' for r in v))
print('final error_kind',c.Counter(r.get('error_kind') for r in v if r.get('error_kind')))"
```

If this shows no attempt-3 records or no fallbacks while NERSC has them, the sync hasn't finished (section 9).

### Keep the Mac awake while watching (Mac)

```bash
caffeinate -i      # Ctrl+C to stop; closing the lid still sleeps the Mac
```

Sleep pauses the gateway (no sync, no Stop), but the NERSC job carries on. The sync resumes on wake. Run `docker restart fleet-viewer-api` if it doesn't.

### Gateway image and container (Mac)

After code changes that the gateway uses (for example `resources.py`), rebuild, because the image contains a copy of the code:

```bash
cd <path to forge_nersc>
docker build --platform linux/amd64 -f deploy/fleet-worker/Dockerfile -t forge-fleet-worker:nersc .
docker rm -f fleet-viewer-api
docker run -d --name fleet-viewer-api --platform linux/amd64 -p 127.0.0.1:8002:8002 \
  -e FORGE_FLEET_RUNS_DIR=/work -e FORGE_NERSC_CONFIG=/work/_config/fleet_hpc.json \
  -e FORGE_FLEET_VIEWER_READ_ONLY=0 -e ADMIN_API_KEY=<your-admin-key> \
  -v "$HOME/forge-runs:/work" -v "$HOME/nersc-keys:/nersc:ro" --user $(id -u):$(id -g) \
  --entrypoint uvicorn forge-fleet-worker:nersc forge.api.fleet_viewer_app:app --host 0.0.0.0 --port 8002
sleep 45; curl -s localhost:8002/healthz; echo
```

The admin key must match `kg_admin_key_v1` in the browser's Local Storage. To see which key a running container uses:

```bash
docker inspect fleet-viewer-api --format '{{range .Config.Env}}{{println .}}{{end}}' | grep ADMIN_API_KEY
```

### Not done yet

The 200 answers haven't been scored against the known labels. The run page's Review tab, or `POST /api/fleet/runs/<run>/score`, is the route to try.

## 13. After-run report: timing, attempts, tool calls, server load

These are the scripts used for the real-data runs (gpt-oss-20b on Dec 2, Inkling-2-Mini on Dec 4). They extend §7–9:

- LLM setup is split into stages;
- each frame's attempts and outcome are counted;
- tool-call success and server load are reported.

Run the NERSC scripts after the job has left `squeue`. Run the Mac script after `phase` shows `finished`.

### NERSC (login node)

The login node's default `python3` is 3.6, so load a newer one first:

```bash
module load python
R=$PSCRATCH/forge-runs/<run-id>; JOB=<job id>
```

**1. Timing per stage**

```bash
R=$R JOB=$JOB python3 - <<'PY'
import os, re, glob, json, subprocess, datetime as dt
R, JOB = os.environ["R"], os.environ["JOB"]
T = lambda t: dt.datetime.fromtimestamp(t).strftime("%H:%M:%S") if t else "?"
ts = lambda s: dt.datetime.strptime(s, "%Y-%m-%dT%H:%M:%S").timestamp() if s and s[0].isdigit() else None
sa = {}
for line in subprocess.run(["sacct", "-j", JOB, "-n", "-P", "--format=JobID,Submit,Start,End"],
                           stdout=subprocess.PIPE, universal_newlines=True).stdout.split():
    p = line.split("|"); sa[p[0]] = [ts(x) for x in p[1:]]
sub, start, end = sa[JOB]; step0 = sa.get(JOB + ".0", [None, None, None])[1]
year = dt.date.today().year
def stamps(pat):
    out = []
    for f in glob.glob(f"{R}/nodes/node-*/model-*.log"):
        for l in open(f, errors="ignore"):
            if pat in l:
                m = re.search(r"(\d{2})-(\d{2}) (\d{2}):(\d{2}):(\d{2})", l)
                if m: out.append(dt.datetime(year, *map(int, m.groups())).timestamp())
                break
    return sorted(out)
imp, load, cap = stamps("Asynchronous scheduling"), stamps("Starting to load model"), stamps("Graph capturing finished")
g = glob.glob(f"{R}/execution/generations/*/go.json"); go = os.path.getmtime(g[0]) if g else None
fin, att, frames = [], 0, set()
for f in glob.glob(f"{R}/records/agent/*.jsonl"):
    for l in open(f):
        try: r = json.loads(l)
        except Exception: continue
        att += 1; frames.add(r.get("image_id"))
        if r.get("finished_at"): fin.append(r["finished_at"])
fin.sort(); last = fin[-1] if fin else None
M = lambda a, b: f"{(b-a)/60:.1f} min" if a and b else "?"
def row(n, a, b): print(f"{n:48} {T(a):>9} {T(b):>9}  {M(a, b)}")
print(f"{'Stage':48} {'Start':>9} {'End':>9}  Duration")
row("Queue wait", sub, start)
row("Frame rebuild (cluster prepare)", start, step0)
row("srun -> vLLM imports done (last server)", step0, imp[-1] if imp else None)
row("Engine start -> weights loading (last server)", imp[-1] if imp else None, load[-1] if load else None)
row("Weights + compile -> graph captured (last)", load[-1] if load else None, cap[-1] if cap else None)
row("Node startup + LLM setup total", start, cap[-1] if cap else None)
row("Servers ready -> agents released (go.json)", cap[-1] if cap else None, go)
row(f"Agent work ({len(frames)} frames, {att} records)", go, last)
row("Shutdown", last, end)
row("Slurm job total", start, end)
PY
```

`Graph capturing finished` is timestamped and comes a few seconds before a server is ready. vLLM's `Application startup complete` line has no timestamp. If a model prints no graph-capture line, the stage shows `?`. In that case, use a live `grep -l "Application startup complete" … | wc -l` check instead.

**2. Attempts and outcome per frame**

```bash
cat $R/records/agent/*.jsonl | python3 -c "
import sys, json, collections as c
recs = {}
for l in sys.stdin:
    try: r = json.loads(l)
    except Exception: continue
    recs.setdefault(r['image_id'], []).append(r)
tries, final, by = c.Counter(), c.Counter(), c.Counter()
for k, rs in recs.items():
    agent = [r for r in rs if r.get('provenance') != 'fallback_direct']
    n = max((r.get('attempt', 1) for r in agent), default=0); tries[n] += 1
    ok = [r for r in agent if not r.get('error_kind')]
    if ok: out = 'agent answer'
    elif any(r.get('provenance') == 'fallback_direct' for r in rs): out = 'baseline fallback'
    else: out = 'failed (' + (agent[-1].get('error_kind') or '?') + ')'
    final[out] += 1; by[(n, out)] += 1
print('frames:', len(recs), '| agent attempts:', sum(len([r for r in rs if r.get('provenance') != 'fallback_direct']) for rs in recs.values()))
print('frames by number of agent attempts:', dict(sorted(tries.items())))
print('final outcome:', dict(final))
for (n, o), v in sorted(by.items()): print(f'  {n} attempt(s)  {o:28} {v}')
"
```

- **agent answer:** the agent's answer passed the checks.
- **baseline fallback:** after failed attempts, FORGE used the numerical baseline instead (`provenance: fallback_direct`).
- **failed (…):** no result, with the last error kind.

**3. Tool calls and LLM time per call**

```bash
cat $R/records/agent/*.jsonl | python3 -c "
import sys, json, statistics as st, collections as c
ok, bad, ms = c.Counter(), c.Counter(), []
for l in sys.stdin:
    r = json.loads(l)
    for t in r.get('tool_calls') or []: (ok if t.get('ok') else bad)[t['name']] += 1
    ms += [x[3] for x in (r.get('call_trace') or []) if len(x) > 3 and x[3]]
tot = sum(ok.values()) + sum(bad.values())
print(f'tool calls {tot}: ok {sum(ok.values())} ({100*sum(ok.values())/max(tot,1):.0f}%)')
for n in sorted(set(ok) | set(bad), key=lambda n: -(ok[n] + bad[n])): print(f'  {n:32} ok {ok[n]:>4}  fail {bad[n]:>4}')
print(f'LLM calls {len(ms)}: median {st.median(ms)/1000:.1f}s, p90 {sorted(ms)[int(.9*len(ms))]/1000:.1f}s')
"
```

A "failed" `giwaxs_submit_record` is an answer the checks rejected, not a crash. Tool-call formatting errors (`ValueError`) never reach `tool_calls`; count them with `grep -c "unexpected tokens remaining in message header" $R/records/agent/*.jsonl`.

Answer quality while the run is going (live, any time after `go.json`):

```bash
cat $R/records/agent/*.jsonl | python3 -c "
import sys, json, statistics as st, collections as c
rs = [json.loads(l) for l in sys.stdin]
print('seconds per frame: median', round(st.median(r.get('seconds', 0) for r in rs)), 'max', round(max(r.get('seconds', 0) for r in rs)))
print('tool calls per frame: median', st.median(r.get('n_tool_calls', 0) for r in rs), '| model calls median', st.median(r.get('n_model_calls', 0) for r in rs))
print('stop_reason:', dict(c.Counter(r.get('stop_reason') for r in rs)))
print('preflight used:', sum(bool(r.get('preflight')) for r in rs), '| forced submit:', sum(bool(r.get('forced_submit')) for r in rs))
print('verification:', dict(c.Counter((r.get('verification') or {}).get('verdict', (r.get('verification') or {}).get('status')) for r in rs)))
print('tools used:', dict(c.Counter(t['name'] for r in rs for t in (r.get('tool_calls') or [])).most_common(8)))
"
```

**4. Server load (too few or too many agents per server?)**

```bash
R=$R python3 - <<'PY'
import glob, os, re, statistics as st
R = os.environ["R"]; pat = re.compile(r"Running: (\d+) reqs, Waiting: (\d+) reqs, GPU KV cache usage: ([\d.]+)%")
run, wait, kv, pre = [], [], [], 0
for f in glob.glob(f"{R}/nodes/node-*/model-*.log"):
    txt = open(f, errors="ignore").read(); pre += txt.lower().count("preempt")
    for a, b, k in pat.findall(txt):
        if int(a) > 0: run.append(int(a)); wait.append(int(b)); kv.append(float(k))
print(f"running median {st.median(run):.0f} max {max(run)} | waiting>0 in {sum(w>0 for w in wait)} of {len(wait)} | KV max {max(kv):.1f}% | preemptions {pre}")
PY
```

| Signal | Too few agents | About right | Too many |
|---|---|---|---|
| `Running` | well below agents per server | close to it | at `max_num_seqs` |
| `Waiting` > 0 | never | rarely | often |
| KV cache | a few % | below ~80% | near 100%, preemptions |

### Mac (after `phase` shows `finished`)

```bash
RUN=~/forge-runs/<run-id>
python3 -c "import json;print(json.load(open('$RUN/execution/remote.json'))['phase'])"
RUN=$RUN python3 - <<'PY'
import os, glob, json, datetime as dt
R = os.environ["RUN"]; T = lambda t: dt.datetime.fromtimestamp(t).strftime("%H:%M:%S") if t else "?"
M = lambda a, b: f"{(b-a)/60:.1f} min" if a and b else "?"
launch = dt.datetime.strptime(os.path.basename(R)[:15], "%Y%m%d-%H%M%S").replace(tzinfo=dt.timezone.utc).timestamp()
pack = os.path.getmtime(f"{R}/transfer/bundle.json")
up = glob.glob(f"{R}/transfer/uploads/*.json"); upd = os.path.getmtime(up[0]) if up else None
st = json.load(open(up[0])) if up else {}
subf = glob.glob(f"{R}/execution/submissions/*.json"); sub = os.path.getmtime(subf[0]) if subf else None
size = sum(os.path.getsize(c) for c in glob.glob(f"{R}/transfer/chunks/*"))
print("== Data transfer (Mac -> NERSC)")
print(f"Preflight + packing        {T(launch)} {T(pack)}  {M(launch, pack)}")
print(f"Upload {st.get('chunks_done', '?')} chunks ({size/1e6:.1f} MB)  {T(pack)} {T(upd)}  {M(pack, upd)}")
print(f"Job submitted              {T(sub)}  {M(launch, sub)} after launch")
print("== Results transfer (NERSC -> Mac)")
recs = sorted(glob.glob(f"{R}/records/agent/*.jsonl"), key=os.path.getmtime)
ev = [f for f in glob.glob(f"{R}/evidence/**/*", recursive=True) if os.path.isfile(f)]
lags = []
for f in recs:
    for l in open(f):
        try: r = json.loads(l)
        except Exception: continue
        if r.get("finished_at"): lags.append(os.path.getmtime(f) - r["finished_at"])
if recs:
    print("First record on the Mac    ", T(os.path.getmtime(recs[0])))
    print("Last record / evidence     ", T(os.path.getmtime(recs[-1])), "/", T(max(map(os.path.getmtime, ev)) if ev else None))
    lags.sort(); print(f"Lag per record median / max  {lags[len(lags)//2]/60:.1f} / {lags[-1]/60:.1f} min")
PY
```

"Launch → all results in the UI" runs from the Mac's launch time to the last record / evidence time.
