# Using a long-lived LLM server with FORGE (design proposal)

Author: Xiaoya Chong · 2026-11-29 · Status: **proposal only — no FORGE code has been changed**

This describes how FORGE's agent fleet could use an LLM that is already running in its own Slurm job — started with [`nersc_chatbot_deploy`](https://github.com/NERSC/nersc_chatbot_deploy) (vLLM) or the SGLang recipe in [`pi-agent-perlmutter`](https://github.com/madantimalsina/pi-agent-perlmutter/blob/main/sglang/README_SGLANG.md) — instead of starting vLLM inside every fleet job. File paths and line references are to the shared FORGE copy (`/global/cfs/cdirs/als/synaps/agentic/forge`, local copy `forge_nersc`). See `README.md` in this folder for the setup log this builds on.

---

## 1. Why

| | Today (model inside each fleet job) | Proposed (model in its own long job) |
| --- | --- | --- |
| Start-up per run | ~13–20 min (vLLM from the CFS conda env) | Paid once per model job; agent jobs start in minutes |
| Sharing | One model per fleet job | Many agent jobs share a few servers |
| Scale (~1,000 agents) | Every job needs its own GPU model | ~10–20 servers (estimate, to be measured) serve all agents |
| GPU cost | Only while a run is active | Model GPUs billed while idle |
| Good for | Small/occasional runs, tests | Repeated runs, demos, large fleets |

Neither design makes the LLM outlive Slurm — on Perlmutter a GPU only exists inside a Slurm job. "Long-lived" means a model-only job with a long time limit (hours) that agent jobs connect to while it runs. Keep today's mode too; add the external mode as an option.

```
Model jobs (hours, GPU, Shifter/podman container)          Agent jobs (minutes, CPU or GPU nodes)
  server A  http://nidAAAA:8000/v1  ─┐                       FORGE fleet job 1 ─ agents 0..N
  server B  http://nidBBBB:8000/v1  ─┼── endpoints.txt ◀──── FORGE fleet job 2 ─ agents ...
  ...                                ─┘   (on $PSCRATCH)      (agent i uses server i % n)
```

---

## 2. How FORGE works today (what has to change)

From the code (`src/forge/fanout/execution/`):

1. `slurm.py` `render_job()` writes the batch script: `cluster prepare`, then `srun ... python -m forge.fanout.execution.node` on each node, with GPU directives.
2. `node.py` `NodeRunner.__init__` creates `self.pool = pool_factory(run_dir, profile, rank, generation)` (default `ModelPool`); `run()` calls `self.pool.start()`.
3. `models.py` `ModelPool` launches `model_python -m vllm.entrypoints.openai.api_server ...` per replica, waits for `serves_model()`, and `_publish()` writes `nodes/node-XXXX/models.json` with the endpoint URLs. Its `__init__` **requires GPUs** (`CUDA_VISIBLE_DEVICES`), and `_monitor()` health-checks the local processes.
4. `cluster.py` `ClusterCoordinator.tick()` collects endpoints from every `models.json` into `execution/generations/<gen>/endpoints.txt`, and writes `go.json` once `len(models) == nodes * replicas_per_node`.
5. `node.py` waits for `go.json`, then starts the agents (`launch_local`) with `endpoints_file=.../endpoints.txt`; each agent picks a URL by `shard % n`.
6. `telemetry.py` reads `pool.ready`, `pool.endpoint(i)` and each server's `/metrics`.
7. Preflight (`pilots.py`, gateway) checks the profile's paths exist on Perlmutter, including `model_path`.

**Design rule:** add an `ExternalModelPool` with the same interface (`start`, `close`, `ready`, `endpoint`, `partitions`, `profile`) that *publishes external URLs* instead of launching vLLM. Steps 4–6 then keep working unchanged, apart from the readiness count.

---

## 3. Step 1 — start the model server(s) (outside FORGE)

### Which recipe to use

| Option | What it is | How the LLM runs | Verdict | Why |
| --- | --- | --- | --- | --- |
| **`nersc_chatbot_deploy`** ([repo](https://github.com/NERSC/nersc_chatbot_deploy)) | NERSC's CLI/library: `nersc-chat -A <acct> -m <model>` | vLLM in a Shifter container (default `vllm/vllm-openai:v0.15.0`) via `salloc`; endpoint `http://<node>:8000/v1` with an API key; single node, one server per command | **Use this** (adapt to `sbatch`) | Same engine as FORGE today, so the gpt-oss tool calling proven in run `demo3` carries over; NERSC-maintained; container avoids the slow CFS start-up; API-key protected. Drawback: `salloc` needs the launching process alive — run in `tmux`, or copy its Shifter command into an `sbatch` script |
| **SGLang recipe** ([`pi-agent-perlmutter`](https://github.com/madantimalsina/pi-agent-perlmutter/blob/main/sglang/README_SGLANG.md)) | `sbatch sglang/sbatch_run_sglang.sh -m1 <model>` | SGLang in `podman-hpc` via `sbatch`; endpoint `http://<node>:8000/v1`; one server | Backup | Already `sbatch` (survives logout), but a different engine with its own tool-call parsers — gpt-oss tool calling with FORGE would need re-verifying |
| **`amsc-inference-share`** (AmSC templates, shared by Steve; non-public) | vLLM skill notes + IRI-API job templates (`amscrot`) | vLLM started and stopped inside one job (serve + benchmark) | **Use for measuring**, not serving | Good for benchmarking how many requests/agents one server handles; no long-lived shared server. Its Perlmutter notes (Shifter images, scratch cache env vars) are worth following |

All three tie the LLM's lifetime to its own Slurm job: it starts when the job starts and stops at the time limit / `scancel`. "Long-lived" = a model-only job with a long time limit that agent jobs connect to.


### Option A: `nersc_chatbot_deploy` (vLLM in Shifter, `salloc`)

```bash
module load python
python -m pip install --user git+https://github.com/NERSC/nersc_chatbot_deploy
export HF_HOME=$SCRATCH/huggingface
export vLLM_IMAGE=vllm/vllm-openai:<tag>      # default v0.15.0; newer tags have newer tool parsers
nersc-chat -A amsc006_g -m openai/gpt-oss-20b -t 08:00:00 -q <qos> \
  --backend-args "--enable-auto-tool-choice --tool-call-parser openai --max-model-len 32768" --json
```

- Prints the node address and an **API key** (clients must send it).
- Uses `salloc`: the `nersc-chat` process must stay alive → run it inside `tmux`/`screen` on a login node.
- One server per command, single node (≤ 4 GPUs). For several servers, run it several times.

### Option B: SGLang recipe (`podman-hpc`, `sbatch`)

```bash
./sglang/setup.sh                                   # pull image once (fully qualified docker.io/... name)
sbatch sglang/sbatch_run_sglang.sh -m1 openai/gpt-oss-20b   # edit YOUR_ACCOUNT first
squeue -u $USER -o "%N %j"                           # node name
curl http://<node>:8000/v1/models
```

- Add SGLang's tool-call parser flag for the model (check SGLang's docs for the gpt-oss parser name) and, ideally, `--api-key`.
- `sbatch`, so it survives logging out; lives until its time limit.

### Record the endpoints (both options)

```bash
mkdir -p $PSCRATCH/llm && chmod 700 $PSCRATCH/llm
echo "http://<node>:8000/v1" >> $PSCRATCH/llm/endpoints.txt      # one line per server
printf '%s' "<api-key>" > $PSCRATCH/llm/api_key && chmod 600 $PSCRATCH/llm/api_key   # if the server uses a key
curl -s -H "Authorization: Bearer $(cat $PSCRATCH/llm/api_key)" http://<node>:8000/v1/models
```

The node name changes every time a model job is resubmitted — rewrite `endpoints.txt` each time (or have the model job write it itself, see §9).

---

## 4. Step 2 — profile in `fleet_hpc.json` (Mac, `~/forge-runs/_config/`)

```json
"external-gptoss": {
  "id": "external-gptoss",
  "account": "amsc006",
  "qos": "regular",
  "nodes": 1,
  "gpus_per_node": 1,
  "replicas_per_node": 1,
  "tensor_parallel": 1,
  "workers_per_node": 32,
  "model_source": "external",
  "external_endpoints_file": "/pscratch/sd/x/xchong/llm/endpoints.txt",
  "external_api_key_file": "/pscratch/sd/x/xchong/llm/api_key",
  "served_model": "openai/gpt-oss-20b",
  "tool_parser": "openai",
  "forge_python": "/global/cfs/cdirs/als/synaps/agentic/envs/forge-env/bin/python",
  "model_python": "/usr/bin/true",
  "model_path": "/pscratch/sd/x/xchong/llm",
  "...": "remaining existing fields as before"
}
```

Notes: `served_model` must equal the id the server reports in `/v1/models` (nersc_chatbot_deploy uses the HF repo id; SGLang lowercases names). `model_python`/`model_path` stay only because the schema currently requires them (see §5.1). `account` without `_g` assumes CPU agent nodes (§5.6).

---

## 5. Step 3 — FORGE code changes (example only; not applied)

Make these on a branch or in your own copy, never directly in the shared CFS copy without agreement — everyone's jobs import it live.

### 5.1 `execution/resources.py` — new profile fields

```python
from typing import Literal

class ResourceProfile(BaseModel):
    ...
    model_source: Literal["local", "external"] = "local"
    external_endpoints_file: str | None = None
    external_api_key_file: str | None = None

    @model_validator(mode="after")
    def external_needs_endpoints(self):
        if self.model_source == "external":
            if not self.external_endpoints_file:
                raise ValueError("model_source 'external' needs external_endpoints_file")
            for p in (self.external_endpoints_file, self.external_api_key_file):
                if p and not PurePosixPath(p).is_absolute():
                    raise ValueError("external paths must be absolute")
        return self
```

Also: in the existing `fits()` validator, skip the GPU/model-CPU/model-memory arithmetic when `model_source == "external"` (no model runs on the node), and consider making `model_python`/`model_path` optional in external mode. `extra="forbid"` means the new keys must be declared here or the config is rejected.

### 5.2 `execution/models.py` — probe with an API key

`serves_model()` calls `/v1/models` without auth; a key-protected server (nersc_chatbot_deploy) would look "down".

```python
def serves_model(url: str, name: str, api_key: str | None = None):
    request = urllib.request.Request(url.rstrip("/") + "/models")
    if api_key:
        request.add_header("Authorization", f"Bearer {api_key}")
    try:
        with urllib.request.urlopen(request, timeout=5) as response:
            return any(m.get("id") == name for m in json.load(response).get("data", []))
    except (OSError, ValueError):
        return False
```

### 5.3 `execution/models.py` — `ExternalModelPool`

A separate class (not a subclass: `ModelPool.__init__` insists on GPUs).

```python
class ExternalModelPool:
    """Publishes already-running LLM servers instead of launching vLLM."""

    def __init__(self, run_dir, profile, rank, generation, *, probe=serves_model, cpu_ids=None):
        self.root = Path(run_dir) / "nodes" / f"node-{rank:04d}"
        self.root.mkdir(parents=True, exist_ok=True)
        self.profile, self.rank, self.generation, self.probe = profile, rank, generation, probe
        self.partitions = profile.partitions(cpu_ids)      # workers + coordinator CPUs
        key_file = profile.external_api_key_file
        self.api_key = Path(key_file).read_text().strip() if key_file else None
        self.urls, self.ready, self.errors, self.restarts = [], set(), {}, {}
        self.stopping, self.thread = threading.Event(), None

    def endpoint(self, replica):
        return self.urls[replica]

    def _refresh(self):
        listed = [u.strip() for u in Path(self.profile.external_endpoints_file).read_text().splitlines() if u.strip()]
        self.urls = listed
        self.ready = {i for i, u in enumerate(listed) if self.probe(u, self.profile.served_model, self.api_key)}
        self.errors = {str(i): "external server not serving" for i in range(len(listed)) if i not in self.ready}

    def _publish(self):
        atomic_json(self.root / "models.json", {
            "generation": self.generation, "rank": self.rank,
            "endpoints": [self.urls[i] for i in sorted(self.ready)],
            "errors": self.errors, "restarts": self.restarts, "updated_at": time.time(),
        })

    def start(self):
        deadline = time.monotonic() + self.profile.ready_timeout_s
        while True:
            self._refresh()
            self._publish()
            if self.ready:
                break
            if time.monotonic() > deadline:
                raise RuntimeError("no external LLM server is serving " + self.profile.served_model)
            time.sleep(10)
        self.thread = threading.Thread(target=self._monitor, daemon=True, name="fleet-external-health")
        self.thread.start()

    def _monitor(self):
        while not self.stopping.wait(5):
            self._refresh()
            self._publish()          # also the node heartbeat the coordinator expects (<= 30 s old)

    def close(self):                 # the servers belong to other jobs: do not stop them
        self.stopping.set()
        if self.thread is not None:
            self.thread.join(timeout=6)
```

### 5.4 `execution/node.py` — choose the pool, pass the key

```python
from forge.fanout.execution.models import ExternalModelPool, ModelPool

class NodeRunner:
    def __init__(self, run_dir, profile, rank, generation, *, pool_factory=None, ...):
        ...
        if pool_factory is None:
            pool_factory = ExternalModelPool if profile.model_source == "external" else ModelPool
        self.pool = pool_factory(run_dir, profile, rank, generation)
```

In `run()`, where the worker `environment` dict is built:

```python
        if getattr(self.pool, "api_key", None):
            environment["OPENAI_API_KEY"] = self.pool.api_key   # read by the OpenAI-compatible client
```

(Confirm in `worker.py` / `forge.core` which variable the agents' client reads for the key; adapt the name if different.)

### 5.5 `execution/cluster.py` — readiness count

`tick()` writes `go.json` only when `len(models) == nodes * replicas_per_node`. External servers are shared, so every node reports the same URLs; count distinct healthy URLs instead:

```python
        if self.profile.model_source == "external":
            expected = 1                     # at least one healthy external server
        else:
            expected = self.profile.nodes * self.profile.replicas_per_node
        go = (self.root / "go.json").exists()
        if not go and len(set(models)) >= expected:
            ...
```

`endpoints.txt` already de-duplicates (`sorted(set(models))`), and agents already pick `shard % n`, so load spreads across servers with no further change.

### 5.6 `execution/slurm.py` — agent-only jobs need no GPU

```python
    if profile.model_source == "external":
        directives = [d for d in directives
                      if "--constraint=gpu" not in d and "--gpus-per-node" not in d]
        directives.append("#SBATCH --constraint=cpu")
        node = [a for a in node if a not in ("--gpus-per-task", str(profile.gpus_per_node))]  # drop the srun GPU flag pair
```

(Write this carefully: in `render_job()` the `srun` list contains `"--gpus-per-task", str(gpus_per_node)` as two items.) CPU nodes use the CPU account (`amsc006`, not `amsc006_g`) — confirm which allocation to charge.

### 5.7 `execution/telemetry.py`

Uses `pool.ready`, `pool.endpoint(i)` and `<endpoint>/metrics`; works with `ExternalModelPool`. Two details: send the API key on `/metrics` if the server requires it, and line ~136 compares the queue count to `replicas_per_node` — use `len(pool.urls)` in external mode.

### 5.8 Preflight / gateway (`pilots.py`, `targets.py`, gateway checks)

Today preflight verifies `forge_python`, `model_python`, `model_path` exist on Perlmutter. In external mode it should instead check `external_endpoints_file` exists and is non-empty, and optionally that one URL answers `/v1/models` (run from Perlmutter, since compute-node hostnames are not reachable from the Mac).

### 5.9 UI (optional)

`HpcSection.tsx` / `TargetSettings.tsx` show the profile; add `model_source` and the endpoints file so the launch summary says "external model at N servers" instead of "the allocation starts its own vLLM".

### 5.10 Tests

`tests/fanout/` already has `test_node_models.py`, `test_cluster_coordinator.py`, `test_hpc_configuration.py`, `test_remote_submission.py`. Add cases for: profile validation in external mode; `ExternalModelPool` publishing only healthy URLs; `go.json` with external endpoints; `render_job()` producing a CPU job without GPU flags.

---

## 6. Step 4 — test plan

1. **Server alone:** start one gpt-oss server (§3); `curl` the one-tool test against it (tool calls should come back in `tool_calls`).
2. **Agents without FORGE changes** (quick proof): on a CPU node, point FORGE's local runner at the server:
   ```bash
   export VLLM_BASE_URL=http://<node>:8000/v1 OPENAI_API_KEY=$(cat $PSCRATCH/llm/api_key)
   $AGENTIC/envs/forge-env/bin/python -m forge.fanout run \
     --manifest <run>/manifest.jsonl --run-dir $PSCRATCH/forge-runs/external-test \
     --task classify --engine agent --model openai/gpt-oss-20b --n-workers 2
   ```
3. **With the code changes:** launch from the UI with profile `external-gptoss`; expect the job to start in minutes and `nodes/node-0000/models.json` to list the external URL.
4. **Throughput:** 1 server with 10 → 25 → 50 → 100 agents; watch time per frame and `/metrics` (`num_requests_waiting`, KV-cache usage). Agents per server N → servers ≈ 1000 / N.

---

## 7. Sizing (estimate, to be replaced by §6.4 measurements)

From run `demo3` (gpt-oss-20b on one 40 GB A100): ~1.2 M tokens of KV cache; agents spend most time in tools between model calls. Rough guess 50–100 agents per server → **~10–20 servers (3–5 GPU nodes at 4 servers/node) for 1,000 agents**. gpt-oss-20b fits one GPU, so 4 servers per node is better than one 4-GPU server.

---

## 8. Things to decide with Tanny / Alex

- External mode as an option (keep today's per-job mode for small runs).
- Who owns and renews the model jobs; how long they stay up; idle GPU cost.
- Which allocation: `amsc006` vs SYNAPS-I.
- Server stack: nersc_chatbot_deploy (vLLM) vs SGLang; container tag (newer vLLM likely fixes the gpt-oss `<|channel|>commentary` tool-name issue and is needed for Muse Glimmer).
- API key handling (key file on scratch, `chmod 600`; never in `fleet_hpc.json` or the repo).
- Shared-code policy: make changes on a branch, review, then deploy to the CFS copy.

---

## 9. Optional improvements

- **Self-registering servers:** wrap the model job so it appends its own `http://$(hostname):8000/v1` to `endpoints.txt` when healthy and removes it on exit — no manual edits after resubmission.
- **Continuous service:** queue the next model job before the current ends: `sbatch --dependency=afterany:<jobid> ...`.
- **Demo day:** ask NERSC for a reservation so model nodes start on time.
- **Faster start-up even in today's mode:** point `model_python` at a wrapper that runs vLLM from a Shifter image instead of the CFS env (untested):
  ```bash
  #!/bin/bash
  exec shifter --module=gpu,nccl-cu13-plugin --image=vllm/vllm-openai:<tag> python3 "$@"
  ```
