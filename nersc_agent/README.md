# FORGE agent fleet on NERSC — setup log and runbook

Author: Xiaoya Chong · Started: 2026-11-29 · Status (updated 2026-12-08): **1,000 agents on 20 Perlmutter nodes work end to end, with Inkling-2-Mini (v5: 64.6-min job, docs 06–08) and Muse Glimmer 30B (80.6-min job, doc 09).** Open items: [`12-open-issues.md`](12-open-issues.md). The setup log below starts from the first runs (Nov 29: gpt-oss-20b calls tools, Granite 3.1 does not, §7.3).

This is a record of getting Tanny's FORGE agent fleet running from my Mac against Perlmutter: what I ran on each machine, what came back, every error we hit and how it was fixed. It complements the shared guide at `/global/cfs/cdirs/als/synaps/agentic/README.md` (referred to below as "the shared README", with its section numbers).

Secrets are deliberately left out of this file: the SFAPI client ID and private key, the Hugging Face token, my IP address and the real admin key are shown as placeholders.

## Docs in this folder

This README is the setup log and runbook. The other docs are numbered in the order the work happened; the last two are references.

| # | Doc | What it covers |
|---|---|---|
| 01 | [`01-16gpu-fleet-test-timing.md`](01-16gpu-fleet-test-timing.md) | First fleet test on 16 GPUs (4 nodes): timing and memory |
| 02 | [`02-100agent-fleet-test-timing.md`](02-100agent-fleet-test-timing.md) | 100 agents on 16 GPUs: timing, monitoring, analysis |
| 03 | [`03-exp1-giwaxs-100agent-run.md`](03-exp1-giwaxs-100agent-run.md) | 100 agents on real GIWAXS data (`exp1_200`), gpt-oss-20b |
| 04 | [`04-inkling-env-setup.md`](04-inkling-env-setup.md) | Inkling-2-Mini: environment install, warm-up, fleet setup |
| 05 | [`05-inkling-vs-gptoss-exp1-100agent.md`](05-inkling-vs-gptoss-exp1-100agent.md) | Inkling-2-Mini vs gpt-oss-20b, 100 agents on `exp1_200` |
| 06 | [`06-inkling-1000agent-exp1-2000-run.md`](06-inkling-1000agent-exp1-2000-run.md) | First 1,000-agent runs on `exp1_2000` (first attempt and v2) |
| 07 | [`07-inkling-1000agent-v2-v3-v5-timing.md`](07-inkling-1000agent-v2-v3-v5-timing.md) | Retry changes: timing of v2, v3 and v5, and how v5 decides retries |
| 08 | [`08-inkling-1000agent-runs-and-branches.md`](08-inkling-1000agent-runs-and-branches.md) | Each 1,000-agent run and its branch and commit |
| 09 | [`09-muse-1000agent-exp1-2000-run.md`](09-muse-1000agent-exp1-2000-run.md) | 1,000 agents with Muse Glimmer 30B, compared with Inkling |
| 10 | [`10-fleet-run-monitoring.md`](10-fleet-run-monitoring.md) | Reference: monitoring and timing commands (§14: quick command sheet for current runs) |
| 11 | [`11-external-llm-server.md`](11-external-llm-server.md) | Reference: design proposal for a long-lived LLM server |
| 12 | [`12-open-issues.md`](12-open-issues.md) | Open issues and next steps, from all the runs |
| 13 | [`13-academy-analysis.md`](13-academy-analysis.md) | Analysis: Academy (Globus Labs' agent middleware), Tanny's proof of concept, and where it could fit in FORGE |
| 14 | [`14-how-to-run-a-fleet.md`](14-how-to-run-a-fleet.md) | **Runbook:** one run from checklist to results, with profiles, expected timing and cost |
| 15 | [`15-results-and-verification.md`](15-results-and-verification.md) | Reference: how a frame is checked, diligence levels, outcome labels, reading one frame in the UI |
| 16 | [`16-academy-demo-how-to-run.md`](16-academy-demo-how-to-run.md) | Academy demo (`forge_academy_multiagents`): the four modes, how to run each, and our results |
| 17 | [`17-academy-integration-plan.md`](17-academy-integration-plan.md) | Proposal: replacing SFAPI with Academy, Globus Compute and CFS, in phases |

Also in this folder:

- [`config/fleet_hpc.json`](config/fleet_hpc.json): a copy of the gateway configuration (`~/forge-runs/_config/fleet_hpc.json`) as of 2026-12-08, with every profile used in these runs (`prod-inkling-20node-1000`, `prod-muse-20node-1000`, …). It holds no secrets: only the *path* to the SFAPI key inside the container. Copy it back to `~/forge-runs/_config/` to restore the profiles; the gateway reads it on every request.
- [`images/`](images/): figures used in the docs, each with an editable `.svg` where there is one.

---

## 1. Context

- **Ask (Tanny, Nov 23):** get familiar with the FORGE agent fleet on NERSC, investigate tool calling and the communication layer (custom vs Academy), check NERSC policy on hosting LLMs with vLLM.
- **Model:** Alex asked to use Meta's Muse instead of GLM (talk to Wahid about hosting). Tanny's pilot used IBM Granite 3.1 8B.
- **Deadline:** proof that it works by **Dec 3, 2026**.
- **Allocation:** `amsc006` (GPU account `amsc006_g`).
- **Known problems at hand-over:** Granite answered in plain text instead of calling tools (agent fell back to the deterministic pipeline); the gateway cannot poll NERSC while a job is alive (shared README §13).

---

## 2. Architecture: what runs where

![FORGE fleet architecture: your Mac (fleet UI, gateway in Docker, ~/forge-runs) talks to NERSC Perlmutter only through SFAPI; the Slurm job on a GPU node runs the coordinator and agents in forge-env (shared forge code on CFS) and the vLLM server in vllm-env (weights from $PSCRATCH); agents call vLLM over HTTP.](images/architecture-mac-nersc.png)

*Figure: what runs where. Teal = FORGE code, purple = model side, gray = storage/machines. Editable source: `images/architecture-mac-nersc.svg`.*

Same picture as text, with the data flow:

```
Your Mac                                        NERSC Perlmutter
────────                                        ────────────────
Browser  http://localhost:5173/fleet
   │
Fleet UI   (npm run dev, :5173, proxies /api → :8002)
   │
Gateway    (Docker, forge.api.fleet_viewer_app, :8002)
   │   holds ~/nersc-keys/sfapi.pem
   └──── SFAPI: upload frames, sbatch, poll ──▶  $PSCRATCH/forge-runs/<run-id>/   (job's working dir)
                                                   │
                                                 Slurm job (one GPU node)
                                                   ├─ node.py runner      ┐
                                                   ├─ cluster coordinator │ forge-env (CPU)
                                                   ├─ worker.py × N agents┘   uses shared forge/ code on CFS
                                                   └─ vLLM server :8000/v1    vllm-env (GPU), weights from $PSCRATCH/models
~/forge-runs/<run-id>/  ◀── results synced back ──┘
```

Key points:

- **On the Mac I only run the gateway and the UI.** I never start vLLM or agents by hand on NERSC: the Slurm job the gateway submits starts them (`execution/slurm.py`, `node.py`, `models.py`).
- **FORGE exists on both sides** because the agents are FORGE code and run on NERSC; the Mac runs only the slim fleet viewer (`frontend/fleet.html` + `fleet_viewer_app`), not the full 35-tab FORGE app, Tiled, Redis or the knowledge graph.
- **Two envs on NERSC, one repo:** `envs/forge-env` has FORGE installed *editable* from the shared `forge/src` (agents, coordinator); `envs/vllm-env` only runs vLLM. They talk over HTTP (`VLLM_BASE_URL=http://<node>:8000/v1`). vLLM is launched with `--enable-auto-tool-choice --tool-call-parser <tool_parser>`.
- **Two `forge-runs` folders:** `~/forge-runs` (Mac: config, datasets, synced results) and `$PSCRATCH/forge-runs` (NERSC: the job's working folder; the live view while the UI polling is broken).
- **The knowledge graph is not used by the fleet:** the job sets `FORGE_FLEET_KG_EXPORT=0` and no KG service runs.

---

## 3. The code: shared NERSC copy vs GitHub

- Shared copy: `/global/cfs/cdirs/als/synaps/agentic/forge` — plain copy, **no `.git`** (`git status` → "not a git repository"). All files dated Nov 22 22:25 (copied in one go), so dates do not show who changed what.
- Upstream: `https://github.com/als-computing/forge_rsoxs_analysis` (branches include `main`, `NERSC`, `Muse`, `fleet/plan2`, `fleet/on-als`, `als`, `fix/parser-linux`, …).
- **Comparison against `main`** (read-only `diff -rq`, clone in `/pscratch/sd/x/xchong/3RSE/832/forge_rsoxs_analysis`): hundreds of differences. Only on NERSC: the whole HPC layer (`src/forge/fanout/execution/`, `docs/hpc/`, `deploy/fleet-worker`, `deploy/fleet-viewer`, `deploy/nersc`, `frontend/fleet.html`, `HpcSection.tsx`, `RemoteExecutionPanel.tsx`, SFAPI tests), the supervisor (`fanout/supervision/`), verification/diligence, GIWAXS fibre physics, evaluation, `kg_export.py`, `cborg_*`. Only on `main`: `data/fleet_gold`. Likely a mix of Alex's unpushed work and Tanny's HPC changes — to confirm with Tanny.
- **Rule I followed:** never write into `/global/cfs/cdirs/als/synaps/agentic/` (group-writable; `forge-env` imports it live, so any edit changes everyone's runs). Note `.ipynb_checkpoints` appeared there from Jupyter — avoid opening files there in Jupyter.

Commands used (NERSC, read-only on the shared folder):

```bash
NERSC=/global/cfs/cdirs/als/synaps/agentic/forge
GH=/pscratch/sd/x/xchong/3RSE/832/forge_rsoxs_analysis
git clone https://github.com/als-computing/forge_rsoxs_analysis.git $GH
git -C $GH fetch -q origin
git -C $GH checkout -q -f -B compare-main origin/main
diff -rq --exclude=.git --exclude=__pycache__ --exclude=node_modules \
  --exclude=.ipynb_checkpoints --exclude="*.egg-info" $GH $NERSC > ~/diff_main.txt
```

Copy to the Mac (first `rsync` failed — see issue I-2 — then succeeded):

```bash
rsync -av --exclude node_modules --exclude __pycache__ --exclude .ipynb_checkpoints \
  xchong@perlmutter.nersc.gov:/global/cfs/cdirs/als/synaps/agentic/forge/ \
  ~/Documents/3agentic_scattering/forge_nersc/
```

Result: `~/Documents/3agentic_scattering/forge_nersc` — 5,517 files, ~80 MB, identical to the NERSC copy. `~/Documents/3agentic_scattering/forge_rsoxs_analysis` is the GitHub `main` clone (it has no `execution/` folder).

---

## 4. NERSC one-time setup

All done on Perlmutter (I happened to be on a JupyterHub GPU node, `nid001997`; a login node is enough for all of this).

### 4.1 Check the environments (shared README §3) — passed

```bash
AGENTIC=/global/cfs/cdirs/als/synaps/agentic
cd ~   # run from a neutral folder, not inside a repo
$AGENTIC/envs/forge-env/bin/python -c "import forge.fanout.worker, forge.fanout.execution.cluster; print('forge OK')"
#   → forge OK            (took a few minutes the first time: cold imports from CFS)
$AGENTIC/envs/forge-env/bin/python -c "import forge.fanout.execution.models as m; print(m.__file__)"
#   → /global/cfs/cdirs/als/synaps/agentic/forge/src/forge/fanout/execution/models.py   (editable install, as expected)
$AGENTIC/envs/vllm-env/bin/python -c "import vllm; print(vllm.__version__)"
#   → 0.15.0
```

Tip: `echo 'export AGENTIC=/global/cfs/cdirs/als/synaps/agentic' >> ~/.bashrc` (see issue I-4).

### 4.2 Private run folder (§4.1) — done

```bash
echo $PSCRATCH                         # → /pscratch/sd/x/xchong
mkdir -p $PSCRATCH/forge-runs && chmod 700 $PSCRATCH/forge-runs
```

### 4.3 tvm-ffi cache warm-up (§4.2, optional) — done

```bash
TVM_FFI_CACHE_DIR=$PSCRATCH/.cache/tvm-ffi $AGENTIC/envs/vllm-env/bin/python -c "import tvm_ffi"
#   → UserWarning: Failed to JIT torch c dlpack extension ...   (harmless, see I-5)
```

### 4.4 Model weights (§4.3) — done

```bash
mkdir -p $PSCRATCH/models
$AGENTIC/envs/vllm-env/bin/hf auth login          # fresh read token (old one had expired, see I-6)
$AGENTIC/envs/vllm-env/bin/hf download ibm-granite/granite-3.1-8b-instruct \
  --local-dir $PSCRATCH/models/granite-3.1-8b-instruct
ls -lh $PSCRATCH/models/granite-3.1-8b-instruct
#   → 4 × model-0000N-of-00004.safetensors (4.7G, 4.7G, 4.7G, 1.4G), config + tokenizer files, total 16G
```

Tanny's own weights location is not recorded in the code; the shared README expects everyone to stage their own copy in `$PSCRATCH/models` (scratch is purged after ~8 weeks idle; the deployment doc recommends a master copy on CFS).

Final NERSC layout:

```
/pscratch/sd/x/xchong/                    ($PSCRATCH)
├── 3RSE/832/forge_rsoxs_analysis/        GitHub clone (comparison only)
├── forge-runs/                           remote_root (chmod 700)
└── models/granite-3.1-8b-instruct/       model_path (16 GB)
```

---

## 5. SFAPI credential (shared README §5)

### 5.1 Creating the client in Iris

- **Security level: Red.** The gateway must *submit jobs* and preflight *runs a command* (`forge_python`); only Red allows both. Orange would fail at launch with `permission_denied`.
- Red = **valid 2 days, max 2 IP ranges** (33 days possible after a security review — worth requesting before the demo).
- **IP range:** use the *IPv4* address of the network the Mac is on, as `/32` (preset "Your IP" filled it in). Do **not** add "Perlmutter Nodes", "DTN Nodes" or "Spin": the allocation never calls out; only the gateway on the Mac uses the key.
- `curl ifconfig.me` returned an IPv6 address; Docker Desktop sends container traffic over IPv4, so register `curl -4 ifconfig.me` instead (I-7).

### 5.2 Building the key file

Iris downloaded five files: `clientid.txt`, `priv_key.pem`, `pub_key.pem`, `priv_key.jwk`, `pub_key.jwk`. FORGE calls `sfapi_client.Client(key=<file>)` with no separate client ID, so the client ID must be the **first line** of the PEM. `priv_key.pem` alone starts with `-----BEGIN RSA PRIVATE KEY-----`, so the shared README's plain `mv` is not enough (I-8).

```bash
mkdir -p ~/nersc-keys && chmod 700 ~/nersc-keys
{ tr -d '[:space:]' < ~/Downloads/clientid.txt; echo; cat ~/Downloads/priv_key.pem; } > ~/nersc-keys/sfapi.pem
chmod 600 ~/nersc-keys/sfapi.pem
head -2 ~/nersc-keys/sfapi.pem      # line 1: <client id>   line 2: -----BEGIN RSA PRIVATE KEY-----
rm -f ~/Downloads/clientid.txt ~/Downloads/priv_key.pem ~/Downloads/priv_key.jwk ~/Downloads/pub_key.pem ~/Downloads/pub_key.jwk
```

### 5.3 Testing it

A local conda test failed twice (I-9, I-10), so the key was tested inside the gateway image instead (after §6.1):

```bash
docker run --rm --platform linux/amd64 -v "$HOME/nersc-keys:/nersc:ro" --user $(id -u):$(id -g) \
  --entrypoint python forge-fleet-worker:nersc -c \
  "from sfapi_client import Client; c=Client(key='/nersc/sfapi.pem'); print('user:', c.user().name)"
#   → user: xchong
```

Renewal (every 2 days with Red): create a new Red client with the same IP, rebuild `~/nersc-keys/sfapi.pem` as above. Nothing else changes (config is re-read per request). Symptom of expiry: `credential_expired` / 401.

---

## 6. Mac gateway (shared README §6–§8)

Mac: Apple Silicon (`uname -m` → `arm64`), Docker Desktop, zsh. Working copy: `~/Documents/3agentic_scattering/forge_nersc`.

### 6.1 Build the image

```bash
cd ~/Documents/3agentic_scattering/forge_nersc
# add the [nersc] extra (sfapi_client) to the install line
sed -i '' 's|pip install --no-cache-dir --prefer-binary -e \.$|pip install --no-cache-dir --prefer-binary -e ".[nersc]"|' deploy/fleet-worker/Dockerfile
grep -n 'nersc\]' deploy/fleet-worker/Dockerfile     # → 57:RUN pip install ... -e ".[nersc]"

# make the source readable inside the image (I-12), then build for x86 (I-11)
chmod -R a+rX src als_knowledge_agent packages pyproject.toml README.md
docker build --platform linux/amd64 -f deploy/fleet-worker/Dockerfile -t forge-fleet-worker:nersc .
```

Turn on Docker Desktop → Settings → General → "Use Rosetta for x86_64/amd64 emulation on Apple Silicon" for speed. Every `docker run` of this image needs `--platform linux/amd64`.

### 6.2 Local folders and HPC config (§6.2, §7)

```bash
mkdir -p ~/forge-runs/_config
cat > ~/forge-runs/_config/fleet_hpc.json <<'JSON'
{
  "enabled": true,
  "default_target": "perlmutter",
  "default_profile": "shared-1gpu-pilot",
  "key_path": "/nersc/sfapi.pem",
  "remote_root": "/pscratch/sd/x/xchong/forge-runs",
  "poll_s": 10,
  "upload_concurrency": 2,
  "profiles": {
    "shared-1gpu-pilot": {
      "id": "shared-1gpu-pilot",
      "account": "amsc006_g",
      "reservation": null,
      "qos": "shared",
      "nodes": 1, "wall_minutes": 60,
      "gpus_per_node": 1, "replicas_per_node": 1, "tensor_parallel": 1,
      "cpus_per_node": 32, "model_cpus": 16, "worker_cpus": 2, "coordinator_cpus": 4,
      "workers_per_node": 2,
      "host_memory_gb": 55, "model_memory_gb": 40, "worker_memory_gb": 4, "coordinator_memory_gb": 4,
      "forge_python": "/global/cfs/cdirs/als/synaps/agentic/envs/forge-env/bin/python",
      "model_python": "/global/cfs/cdirs/als/synaps/agentic/envs/vllm-env/bin/python",
      "model_path": "/pscratch/sd/x/xchong/models/granite-3.1-8b-instruct",
      "served_model": "granite-3.1-8b-instruct",
      "tool_parser": "granite",
      "reasoning_parser": null,
      "max_model_len": 32768, "max_num_seqs": 8,
      "base_port": 8000, "ready_timeout_s": 2700,
      "pilot": true, "pilot_report": null
    }
  }
}
JSON
python3 -m json.tool ~/forge-runs/_config/fleet_hpc.json > /dev/null && echo "JSON OK"   # → JSON OK
```

Notes: `key_path` is the *container* path; `remote_root`, `model_path`, `forge_python`, `model_python` are *Perlmutter* paths. Arithmetic rules check out (GPUs 1×1 ≤ 1; CPUs 16+2×2+4 = 24 ≤ 32; memory 40+2×4+4 = 52 ≤ 55). Max fleet size = nodes × workers_per_node = 2. `ready_timeout_s` was 900 in the first run and failed (I-19); 2700 (max allowed 3600) and `wall_minutes: 60` work. The model block shown is Granite; see §7.5 for the gpt-oss-20b values that worked. Same profile name/account as Tanny's slides. `qos: shared` bills only the one GPU.

### 6.3 Start the gateway (§8, Mac variant)

`--network host` does not work on Docker Desktop for Mac, so publish the port on loopback instead:

```bash
docker run -d --name fleet-viewer-api --platform linux/amd64 -p 127.0.0.1:8002:8002 \
  -e FORGE_FLEET_RUNS_DIR=/work \
  -e FORGE_NERSC_CONFIG=/work/_config/fleet_hpc.json \
  -e FORGE_FLEET_VIEWER_READ_ONLY=0 \
  -e ADMIN_API_KEY=<your-admin-key> \
  -v "$HOME/forge-runs:/work" \
  -v "$HOME/nersc-keys:/nersc:ro" \
  --user $(id -u):$(id -g) \
  --entrypoint uvicorn forge-fleet-worker:nersc \
  forge.api.fleet_viewer_app:app --host 0.0.0.0 --port 8002

until curl -s http://127.0.0.1:8002/healthz; do sleep 10; echo "still starting..."; done; echo
docker logs fleet-viewer-api 2>&1 | tail -5
```

Start-up takes 1–3 minutes under emulation; `docker logs` stays empty until uvicorn prints `Uvicorn running on http://0.0.0.0:8002` (I-13). Never add `ADMIN_AUTH_DEV_BYPASS=1`.

### 6.4 Test dataset (§9.1)

```bash
docker run --rm --platform linux/amd64 -v "$HOME/forge-runs:/work" --user $(id -u):$(id -g) \
  -e FORGE_FLEET_RUNS_DIR=/work forge-fleet-worker:nersc \
  synth /work/demo --n 5 --seed 0 --task classify --register demo
#   → registers dataset id 20261130-005611-demo (5 frames: form_factor, spots, rings, rings, junk)
```

### 6.5 Fleet UI

```bash
cd ~/Documents/3agentic_scattering/forge_nersc/frontend
npm install && npm run dev
# open http://localhost:5173/fleet   (Data / Analyses pages; vite proxies /api → 127.0.0.1:8002)
```

**Admin key in the browser (not documented for the fleet page, I-14).** The fleet page has no admin-key field and no Config page. The code (`frontend/src/lib/adminKey.ts`) reads the key from browser local storage `kg_admin_key_v1` and sends it as `X-API-Key`. Set it once:

- DevTools (Cmd+Option+J) → **Application** → Local storage → `http://localhost:5173` → add key `kg_admin_key_v1`, value `<your-admin-key>`; reload. (Console alternative: type `localStorage.setItem('kg_admin_key_v1', '<your-admin-key>')`; Chrome blocks *pasting* into the console until you type `allow pasting`.)

![Admin key stored in Chrome local storage for http://localhost:5173 (DevTools → Application → Local storage). The red banner is the 10 s UI timeout from I-15; the launch itself was accepted.](images/admin-key-local-storage.png)

*Screenshot: `kg_admin_key_v1` set under Local storage → `http://localhost:5173`, launch form filled in (Classify, 1 agent, `shared-1gpu-pilot`). The key value is redacted in the screenshot; use your own `ADMIN_API_KEY`.*

### 6.6 Preflight (§9.2) — passed

```bash
curl -s -X POST http://127.0.0.1:8002/api/fleet/targets/perlmutter/preflight \
  -H "X-API-Key: <your-admin-key>" -H "Content-Type: application/json" \
  -d '{"resource_profile":"shared-1gpu-pilot","n_agents":1,"model":"granite-3.1-8b-instruct"}' | python3 -m json.tool
```

```json
{ "available": true, "target": "perlmutter", "profile_id": "shared-1gpu-pilot", "account": "amsc006_g",
  "runtime": { "fleet_protocol": 1, "verification_schema": 2, "code_revision": null, "cpu_affinity": true, "taskset": true },
  "n_agents": 1, "nodes": 1, "pilot": true }
```

(`code_revision: null` is expected — the shared copy has no git.)

---

## 7. Runs (2026-11-29)

| Run | Model | Slurm job | Outcome |
| --- | --- | --- | --- |
| `20261130-011729-demo` | Granite 3.1 8B | 62263933 | **FAILED** — vLLM not ready within 900 s (I-19) |
| `20261130-020834-demo2` | Granite 3.1 8B | 62266360 | COMPLETED, 5/5 "answered" — but **all by numerical fallback**, 0 tool calls (§7.3) |
| local Ollama runs (Mac) | Granite 3.1 / Qwen 3.5 / Llama 3.2 | — | Diagnosis only (§7.3) |
| `20261130-040609-demo3` | **gpt-oss-20b** | — | COMPLETED; **agent called tools and submitted its own correct answers** (§7.4) |

### 7.1 Run 1 — Granite, startup timeout

Settings: dataset `demo` (5 frames) · task **Classify the pattern (benchmark)** · numerical baseline on · fleet size **1** · scrutiny Thorough · profile `shared-1gpu-pilot` · Granite 3.1 8B.

| Time (PST) | What happened | Where seen |
| --- | --- | --- |
| 17:17 | 1st Launch click → `401 Unauthorized` "a valid X-API-Key header is required" (key not yet in browser) | UI, `docker logs` |
| 17:17 | 2nd Launch → UI: "FORGE API at /api/fleet/runs did not respond within 10000 ms" **but** gateway logged `POST /api/fleet/runs 202 Accepted` (I-15) | `docker logs` |
| 17:17 | Run `20261130-011729-demo` created; `remote.json` phase `staging`, `job_id: null` | `~/forge-runs/<run>/execution/` |
| 17:18 | Remote run folder created | `$PSCRATCH/forge-runs/` |
| 17:19 | 8 chunks uploaded (5 × ~650 KB frames + 3 small), `execution/profile.json` written | `transfer/chunks/` |
| ~17:20 | Slurm job **62263933** `forge-7a` submitted to `shared_gpu`, state PD (Priority) | `squeue -u xchong` |
| minutes later | Job R on `nid008668`; `logs/slurm-62263933.log` created (empty while `cluster prepare` imports FORGE from CFS); `nodes/node-0000/` not yet present | NERSC |
| ~17:26–17:42 | vLLM still importing from CFS (banner 17:35, `Resolved architecture` 17:40); killed at the 900 s deadline: `TimeoutError: replica 0 did not serve the requested model before its deadline` | `nodes/node-0000/model-0.log`, Slurm log |
| end | `sacct`: FAILED (21:20 elapsed). UI stuck at `queued` (`transport_unavailable`, never polled) — cleared by setting `phase: stopped` in `remote.json` (README §13.2) | `sacct`, Mac `remote.json` |

Expected stage markers in `$PSCRATCH/forge-runs/<run>/`: `launch.json` + `manifest.jsonl` (prepare done) → `nodes/node-0000/model-0.log` (vLLM starting) → `records/agent/` (agent working) → `coverage.json`, `finished.json`.

Monitoring (NERSC):

```bash
RD=$PSCRATCH/forge-runs/20261130-011729-demo
squeue -u xchong ; squeue -j 62263933 --start
cat $RD/logs/slurm-62263933.log
tail -f $RD/nodes/node-0000/model-0.log
srun --jobid=62263933 --overlap ps -u xchong -o pid,etime,cmd | head     # what the job is doing
sacct -j 62263933 --format=JobID,State,Elapsed,ExitCode                 # after it ends
scancel 62263933                                                        # Stop button may not work (§13)
```

Monitoring (Mac):

```bash
cat ~/forge-runs/20261130-011729-demo/execution/remote.json; echo
docker logs fleet-viewer-api 2>&1 | tail -20
```

**Checking results:** `coverage.json` and `records/agent/*.jsonl`. The fields that matter (from `src/forge/fanout/records.py`): `n_tool_calls`, `tool_calls[].name`, `stop_reason` (`text_only_reply` = model answered in plain text), `error_kind`, `provenance` (`fallback_direct` = the numerical baseline's answer was kept, not the agent's).

```bash
python3 - "$RD" <<'EOF'
import json, glob, sys, collections
recs = [json.loads(l) for f in glob.glob(f"{sys.argv[1]}/records/agent/*.jsonl") for l in open(f)]
print("records:", len(recs), " tool calls:", sum(r.get("n_tool_calls") or 0 for r in recs))
print("stop reasons:", collections.Counter(r.get("stop_reason") for r in recs))
print("agent's own answers:", sum(bool(r.get("answer")) and r.get("provenance") != "fallback_direct" for r in recs))
EOF
```

### 7.2 Run 2 — Granite, completed but no tool use

Same settings with `ready_timeout_s: 2700`, `wall_minutes: 60`. Job 62266360 on `nid001148`, ~27 min wall:

- ~18:26 job starts; `cluster prepare` + imports; vLLM `Application startup complete` at **18:43:53** (~17 min); coordinator writes `go.json` 18:47; agent worker starts 18:48 (also importing from CFS).
- Worker log: `classify shard 0/1 (agent): 0 done, 5 to do` → several `POST /v1/chat/completions 200` → restarts with a new pid, three times.
- First record: `stop_reason: "text_only_reply"`, `n_tool_calls: 0`, `n_model_calls: 1`, `output_tokens: 429`, `error_kind: "no_record_submitted"`.
- UI after sync: *Finished · 5 of 5 frames analysed · 5 answered · nothing flagged* — **misleading**: each frame shows *"Agent 0 · 0 tool calls"*, *"critic: fallback_direct — the agent produced no record (no_record_submitted): the rule baseline's answer is kept"*, *"This frame was answered without tool calls — the numerical fallback produced it."*
- So the earlier "Granite 5/5 complete" result in the shared README is not evidence of tool calling. Polling worked this time (UI showed scheduler COMPLETED).

### 7.3 Diagnosis — Granite writes its tool call as text

**Simple one-tool test on the Mac (Ollama, OpenAI-compatible API):**

| Model | `tool_calls` | `content` |
| --- | --- | --- |
| `granite3.1-dense:8b` | `None` | `<tool_call>[{"arguments":{"frame":3},"name":"fit_peak"}]` — the right call, but as plain text |
| `qwen3.5:9b` | `fit_peak`, `{"frame":3}` | empty |
| `llama3.2:latest` (3B) | `fit_peak`, `{"frame":"3"}` (number sent as string) | empty |

**FORGE's real agent on the Mac** (`docker run ... forge-fleet-worker:nersc run --engine agent`, `VLLM_BASE_URL=http://host.docker.internal:11434/v1`):

| Model | Result |
| --- | --- |
| Granite 3.1 | `text_only_reply 10`, 0 tool calls, accuracy 0 — **same failure as on NERSC**, so not a NERSC/setup problem |
| Qwen 3.5 9B | ~4.4 model calls/attempt with tool results, then `length 5` (Ollama default context 4096 — local artefact) |
| Llama 3.2 3B | ~1 tool call/frame then `text_only_reply`; 1 answer (wrong). Too small for FORGE's prompt |

**Conclusion:** the pipeline and FORGE's agent loop are fine. Granite 3.1 intends to call tools but emits them in a format the parser does not turn into real tool calls, so FORGE sees a text reply and falls back. Local-test caveats: Mac x86 emulation crashes (`qemu ... signal 11`) and Ollama's 4096 default context; neither applies on NERSC.

### 7.4 Run 3 — gpt-oss-20b: agent tool calling works ✅

Model `openai/gpt-oss-20b` (US, Apache 2.0, not gated), `tool_parser: "openai"`. vLLM 0.15 log: banner 20:25:58 → `Application startup complete` 20:38:37 (~13 min); `quantization=mxfp4`, `Using Marlin backend` (A100 has no native FP4 — weight-only FP4, fine); `For gpt-oss, we ignore --enable-auto-tool-choice and always enable tool use`; `reasoning_parser='openai_gptoss'` auto-selected. (`Error retrieving safetensors: Repo id must be ...` is harmless — local path.)

Frame `img000002` (rings), "How the fleet got here":

1. `fanout_frame_summary` — contrast p99/median 168
2. `fanout_radial_profile` — I(q)
3. `fanout_index_rings` — **fcc, a = 32.43 nm**, score 0.81, fraction indexed 1.0
4. `fanout_submit_record` — `"status": "recorded"`

*"4 tool calls · gpt-oss-20b · stopped: submitted"*. Known answer: rings, fcc, a = 32.668 nm → class and lattice correct, lattice constant within ~0.7 %. Baseline comparison: no disagreement. Judge: *Unverified*.

![gpt-oss-20b agent trace for img000002: frame_summary, radial_profile, index_rings (fcc, 32.43 nm), submit_record](images/gptoss-tool-calls.png)

![Known answer for img000002: rings, fcc, lattice constant 32.668 nm](images/gptoss-known-answer.png)

**Remaining issue (I-24):** some gpt-oss tool calls arrive with the harmony channel marker glued to the name, e.g. `Unknown tool: fanout_find_rings<|channel|>commentary` and `fanout_submit_record<|channel|>commentary`; FORGE rejects them, refuses the repeats, and those attempts can end empty/fall back. Fix: strip the marker in FORGE's tool resolver (`src/forge/agents/graph.py`, `_resolve_tool`, where `Unknown tool` is raised) — `tool_name = tool_name.split("<|", 1)[0].strip()` — or use a newer vLLM. *Shared code — agree with Tanny before editing.*

### 7.5 Switching models

Only `fleet_hpc.json` changes (no code changes). Values used:

| Model | `model_path` (under `/pscratch/sd/x/xchong/models/`) | `served_model` | `tool_parser` | Status |
| --- | --- | --- | --- | --- |
| Granite 3.1 8B | `granite-3.1-8b-instruct` | `granite-3.1-8b-instruct` | `granite` | Runs; no tool calls |
| gpt-oss-20b | `gpt-oss-20b` | `gpt-oss-20b` | `openai` | **Works** (I-24 aside) |
| Llama 3.2 3B / 3.1 8B | `llama-3.2-3b-instruct` / `llama-3.1-8b-instruct` | same | `llama3_json` | Gated — Meta access pending |
| Qwen2.5-7B-Instruct | `qwen2.5-7b-instruct` | same | `hermes` | Not tried on NERSC (policy question open) |

```bash
cd ~/forge-runs/_config && cp fleet_hpc.json fleet_hpc.bak.json
sed -i '' -e 's|"model_path": "[^"]*"|"model_path": "/pscratch/sd/x/xchong/models/gpt-oss-20b"|' \
          -e 's|"served_model": "[^"]*"|"served_model": "gpt-oss-20b"|' \
          -e 's|"tool_parser": "[^"]*"|"tool_parser": "openai"|' fleet_hpc.json
python3 -m json.tool fleet_hpc.json > /dev/null && echo "JSON OK"
```

Downloads: `hf download openai/gpt-oss-20b --local-dir $PSCRATCH/models/gpt-oss-20b` (~41 GB incl. `original/` and `metal/` copies that vLLM does not need). Meta Llama repos are gated per model (I-22).


### 7.6 Scale-up runs: 100 agents, simulated vs real data (Dec 1–2)

100 agents on 4 nodes × 4 A100 (16 vLLM servers with gpt-oss-20b, 25 agents per node), 200 frames each. Details:

- [`02-100agent-fleet-test-timing.md`](02-100agent-fleet-test-timing.md): simulated data, Dec 1 run and the fast-sync re-run on Dec 2.
- [`03-exp1-giwaxs-100agent-run.md`](03-exp1-giwaxs-100agent-run.md): real data, including a first attempt that timed out and the LLM startup fix.
- [`04-inkling-env-setup.md`](04-inkling-env-setup.md): Inkling-2-Mini environment install on scratch, one-GPU warm-up test, and the fleet config for it (Dec 3–4).
- [`05-inkling-vs-gptoss-exp1-100agent.md`](05-inkling-vs-gptoss-exp1-100agent.md): Inkling-2-Mini vs gpt-oss-20b on the same real data: timing, retries, memory/CPU, LLM load, results transfer (Dec 4).
- [`06-inkling-1000agent-exp1-2000-run.md`](06-inkling-1000agent-exp1-2000-run.md): 1,000 agents on 2,000 real frames with Inkling-2-Mini (20 nodes): faster upload, the monitoring-size failure and its fix, full timeline, retries, memory/CPU and LLM load (Dec 4).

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

Agent attempts per frame on the real data (max 3), and how each frame ended:

| Agent attempts | Agent answer | Baseline fallback | No result (`ValueError`) | Frames |
|---|---|---|---|---|
| 1 | 5 | – | – | 5 |
| 2 | 4 | 114 | – | 118 |
| 3 | 54 | – | 23 | 77 |
| **Total** | **63 (32%)** | **114 (57%)** | **23 (12%)** | **200** |

That's 472 agent attempts for 200 frames. Most rejections are correct: the recipe tries cubic lattices only, and these organic films show lamellar and π-π peaks. The `ValueError`s are gpt-oss tool calls that vLLM's parser can't read.

**LLM startup fix** (branch `xchong/skip-dlpack-jit`): every vLLM server tried to JIT-build an optional torch DLPack addon. The build always fails here (the warning in §4.3 / I-5), and the servers took turns doing it under one shared lock in `$PSCRATCH/.cache/tvm-ffi`. That serialized model loading across all 16 servers: ~8 min on a normal day, ~27 min on a slow-CFS day, which caused a timeout. Setting `TVM_FFI_DISABLE_TORCH_C_DLPACK=1` in `models.py` makes all 16 load in parallel in ~49 s. The §4.3 warm-up never produced a cached build: the folder only ever held a `.lock` file.

---

## 8. Issues and errors encountered

| # | Where | Symptom / error | Cause | Fix |
| --- | --- | --- | --- | --- |
| I-1 | NERSC | `forge-env` import seemed to hang | Cold import of torch/scipy/LangChain/FORGE from CFS on a compute node | Wait 1–5 min; run from `~`, not inside a repo (repo top-level dirs like `tools/`, `data/` can shadow imports) |
| I-2 | Mac | `rsync`: `Connection closed by 128.55.126.1 port 22` / `unexpected end of file` | NERSC login failed (password+OTP) | Test `ssh` first; password immediately followed by a fresh OTP; or use `sshproxy.sh` for a 24 h key (`-e "ssh -i ~/.ssh/nersc"`). macOS `openrsync` usually fine; `brew install rsync` if not |
| I-3 | NERSC | `git status` → `not a git repository` in the shared `forge/` | Copy has no `.git` by design | Don't `git init` there; snapshot into a scratch clone if git tools are needed |
| I-4 | NERSC | `bash: /envs/vllm-env/bin/python: No such file or directory` | `$AGENTIC` unset in a new shell | Re-export it; add to `~/.bashrc` |
| I-5 | NERSC | `UserWarning: Failed to JIT torch c dlpack extension, EnvTensorAllocator will not be enabled` | Optional tvm-ffi speed-up not built | Harmless; do **not** pip-install into the shared `vllm-env` |
| I-6 | NERSC | `hf download` → `401 ... Repository Not Found` + `OAuth token has expired` | Expired saved Hugging Face token sent with the request (Granite itself is public) | `hf auth login` with a new read token (or `HF_HUB_DISABLE_IMPLICIT_TOKEN=1`). I answered **Y** to "add as git credential" → token also in `~/.git-credentials`; remove with `sed -i '/huggingface\.co/d' ~/.git-credentials` |
| I-7 | Mac | `curl ifconfig.me` printed an IPv6 address (`%` at end is just zsh) | Home network prefers IPv6; Docker Desktop egress is IPv4 | Register `curl -4 ifconfig.me` as `/32` |
| I-8 | Mac | Shared README says `mv <client>.pem sfapi.pem`, but Iris gives `clientid.txt` + `priv_key.pem` separately | `sfapi_client` needs the client ID as the PEM's first line when only `key=` is passed | Concatenate client ID + private key (§5.2) |
| I-9 | Mac | `pip install sfapi_client>=0.7` → no matching distribution | `oasys` conda env is Python < 3.10 | Use a Python ≥ 3.10 env — or test inside the Docker image |
| I-10 | Mac | `ImportError ... _rust.abi3.so: symbol not found '_EVP_DigestSqueeze'` then `'_BIO_ADDR_free'` | pip `cryptography` vs conda OpenSSL mismatch | Gave up on conda; removed the env; tested the key inside the gateway image (works) |
| I-11 | Mac | `docker build` → `Failed to build numcodecs` | Apple Silicon builds ARM Linux; no ARM wheel and no compiler in the image | `docker build --platform linux/amd64` (and `--platform` on every `docker run`) |
| I-12 | Mac | Gateway container exits: `PermissionError: [Errno 13] Permission denied: '/app/src/forge/__init__.py'` | Downloaded source files are `-rw-------`; `COPY` keeps the mode, owner becomes root; container runs as my uid | `chmod -R a+rX src als_knowledge_agent packages pyproject.toml README.md`, rebuild |
| I-13 | Mac | `curl /healthz` empty, `docker logs` empty, container `Up` | Still importing under x86 emulation | Wait 1–3 min (`until curl ...` loop); enable Rosetta in Docker Desktop |
| I-14 | Mac | Launch → `a valid X-API-Key header is required for this route`; console `401` on `api/fleet/runs`; no admin-key field on the fleet page | Shared README §8 mentions "its admin-key field", but only the full app's Config → Services has it. (Earlier testing likely used `ADMIN_AUTH_DEV_BYPASS=1`, which hides this.) | Set local storage `kg_admin_key_v1` = admin key (§6.5) |
| I-15 | Mac | UI: `the FORGE API at /api/fleet/runs did not respond within 10000 ms` | Browser 10 s timeout; launch (staging over SFAPI under emulation) takes longer. Gateway still returned `202 Accepted` | Not a failure. Check `docker logs` / `~/forge-runs` before clicking again (one run at a time → `409`) |
| I-16 | Mac | Pasted commands with `# comments` gave a `quote>` prompt | zsh doesn't treat `#` as a comment interactively; an apostrophe in a comment opened a quote | Ctrl-C; `setopt interactive_comments` (add to `~/.zshrc`) |
| I-17 | NERSC | `squeue` showed a running `jupyter` job I didn't launch from FORGE | That was my JupyterHub session on a GPU node (`urgent_gpu`, 4.5 h+) — not FORGE | Close it when not needed (`scancel <id>`); monitor from a login node |
| I-18 | NERSC | Right after `R`, `nodes/node-0000/model-0.log` missing; Slurm log empty | `cluster prepare` and `node.py` are still importing from CFS; `nodes/` is created only when vLLM starts | Wait; watch for `launch.json` → `nodes/` → `records/` |
| I-19 | NERSC | Run 1 FAILED: `TimeoutError: replica 0 did not serve the requested model before its deadline` | vLLM (and FORGE) import from **CFS** on a cold node: ~9.5 min to vLLM banner + ~5 min more; 900 s limit too short | `ready_timeout_s: 2700`, `wall_minutes: 60` (max 3600). Lasting fix: envs in `/global/common/software` or the vLLM container |
| I-20 | Both | UI stuck at `queued`; `remote.json` `transport_unavailable`, `monitoring_at: null`, even **after** the job ended (contradicts shared README §13 hypothesis) | Gateway polling bug (shared README §13) | Watch with `squeue`/`sacct`; clear a stranded run by backing up `remote.json` and setting `"phase": "stopped"`. Run 2 did sync normally |
| I-21 | NERSC | `srun --jobid=... --overlap` → `Invalid job id specified` while the job was running | Terminal is inside another Slurm job (Jupyter session) with its own `SLURM_*` env | `env -u SLURM_JOB_ID -u SLURM_JOBID srun --jobid=...`, or run from a login node |
| I-22 | NERSC | `hf download meta-llama/...` → `GatedRepoError 403 ... not in the authorized list` | Meta Llama repos are gated, per model; request pending (HF account `SheilaCXY`) | Request access on each model page; enable "read gated repos" on the token. Ollama's copy downloads ungated but is GGUF (not for vLLM) |
| I-23 | NERSC | Interactive session ended: `timed out waiting for input: auto-logout` before the `curl` test ran | Idle shell timeout on the `salloc` node | Chain the test right after the readiness loop (`until ...; done; curl ...`) |
| I-24 | NERSC | gpt-oss: `Unknown tool: fanout_find_rings<\|channel\|>commentary`, `Refusing repeated tool call`, `empty final answer` | vLLM 0.15 `openai` parser sometimes leaves the harmony channel marker on tool names | Strip `<\|…` suffix in `_resolve_tool` (§7.4) or newer vLLM |
| I-25 | Mac (local tests) | `worker 0 exited -11`, `qemu: uncaught target signal 11`; Ollama `CONTEXT 4096` → `length`; `PermissionError: '/app/data'` spam; Ctrl-C ignored | x86 container under QEMU; Ollama default context; `FORGE_FLEET_RUNS_DIR` unset; `docker run` without `-it` | Enable Rosetta in Docker Desktop; quit the Ollama app and run `OLLAMA_CONTEXT_LENGTH=32768 ollama serve`; add `-e FORGE_FLEET_RUNS_DIR=/work` and `-it`; stop stray containers with `docker stop <id>` |

Shared README §13 (polling) was hit in run 1 (I-20); run 2 and run 3 synced to the Mac after the job ended. Stop is still not reliable — use `scancel`.

---

## 9. Suggestions for the shared README / code (to discuss with Tanny)

1. §5: Iris now gives `clientid.txt` + `priv_key.pem`; document concatenating them (or pass `client_id` explicitly in `sfapi.py`).
2. §5: say which security level is needed (**Red**: submit job + run command) and that Red keys last 2 days.
3. §6/§8 on macOS (Apple Silicon): `--platform linux/amd64`, `chmod -R a+rX` before building, `-p 127.0.0.1:8002:8002` + `--host 0.0.0.0` instead of `--network host`, and expect slow start-up.
4. §8: explain where the admin key goes for the **fleet** page (local storage `kg_admin_key_v1`), or add a field to `fleet.html`.
5. Frontend: raise the 10 s timeout for `POST /api/fleet/runs` (`frontend/src/features/fleet/fleetApi.ts`) or treat a timeout as "check the run list".
6. Push the NERSC copy (HPC layer, supervisor, etc.) to a branch of the org repo so it has history; record which commit it started from.
7. Raise the default `ready_timeout_s` (900 is too short from CFS) and move `forge-env`/`vllm-env` to `/global/common/software` or a container — startup is ~13–20 min per node today.
8. The UI's "answered" count includes `fallback_direct` frames; make baseline fallbacks visible in the run summary so "5/5 answered" isn't mistaken for agent success.
9. Tool-name normalisation for gpt-oss (I-24); consider tolerating Granite's `<tool_call>[...]` text form, or document supported models.

---

## 10. Open items / next steps

- [x] End-to-end pipeline Mac → SFAPI → Slurm → vLLM → agent → results on the Mac (run `demo2`, `demo3`)
- [x] Root cause of "no tool calls" — Granite 3.1 emits tool calls as text (§7.3)
- [x] Agent tool calling with a US model — gpt-oss-20b, correct answer on `img000002` (§7.4)
- [ ] Count agent vs fallback answers for all 5 frames of `demo3` (record script, §7.1)
- [ ] Agree the one-line tool-name fix (I-24) with Tanny; rerun `demo3` and expect 5/5 agent answers
- [ ] 2-agent run (profile max), then plan scale-up (shared vLLM replicas, `nodes × workers_per_node`)
- [ ] Startup time: envs to `/global/common/software` or vLLM container (I-19); matters for 1,000 agents
- [ ] Long-lived shared LLM servers + FORGE "external model" mode — design and code-change steps in [`11-external-llm-server.md`](11-external-llm-server.md) (proposal, not applied)
- [ ] Model choice for the demo: gpt-oss-20b now; Llama 3.1 8B once Meta approves; Muse Glimmer 30B (needs vLLM ≈0.28 and 2 GPUs) with Wahid; Muse Spark Open is not runnable on A100s
- [ ] NERSC policy on hosting LLMs with vLLM, and on Qwen (Tanny's question) — ask NERSC consult
- [ ] Communication layer: custom vs Academy (`forge_academy_multiagents`)
- [ ] Knowledge graph: disabled in fleet runs (`FORGE_FLEET_KG_EXPORT=0`)
- [ ] SFAPI security review for 33-day keys before Dec 3
- [ ] Optional disk clean-up: `rm -rf $PSCRATCH/models/gpt-oss-20b/{original,metal}` (~28 GB)

---

## 11. Long-lived LLM server options (comparison)

| Option | What it is | How the LLM runs | Verdict | Why |
| --- | --- | --- | --- | --- |
| **`nersc_chatbot_deploy`** ([repo](https://github.com/NERSC/nersc_chatbot_deploy)) | NERSC's CLI/library: `nersc-chat -A <acct> -m <model>` | vLLM in a Shifter container (default `vllm/vllm-openai:v0.15.0`) via `salloc`; endpoint `http://<node>:8000/v1` with an API key; single node, one server per command | **Use this** (adapt to `sbatch`) | Same engine as FORGE today, so the gpt-oss tool calling proven in run `demo3` carries over; NERSC-maintained; container avoids the slow CFS start-up; API-key protected. Drawback: `salloc` needs the launching process alive — run in `tmux`, or copy its Shifter command into an `sbatch` script |
| **SGLang recipe** ([`pi-agent-perlmutter`](https://github.com/madantimalsina/pi-agent-perlmutter/blob/main/sglang/README_SGLANG.md)) | `sbatch sglang/sbatch_run_sglang.sh -m1 <model>` | SGLang in `podman-hpc` via `sbatch`; endpoint `http://<node>:8000/v1`; one server | Backup | Already `sbatch` (survives logout), but a different engine with its own tool-call parsers — gpt-oss tool calling with FORGE would need re-verifying |
| **`amsc-inference-share`** (AmSC templates, shared by Steve; non-public) | vLLM skill notes + IRI-API job templates (`amscrot`) | vLLM started and stopped inside one job (serve + benchmark) | **Use for measuring**, not serving | Good for benchmarking how many requests/agents one server handles; no long-lived shared server. Its Perlmutter notes (Shifter images, scratch cache env vars) are worth following |

All three tie the LLM's lifetime to its own Slurm job: it starts when the job starts and stops at the time limit / `scancel`. "Long-lived" = a model-only job with a long time limit that agent jobs connect to.

Design and FORGE code-change steps: [`11-external-llm-server.md`](11-external-llm-server.md).

---

## 12. Quick reference — daily start-up

**Mac**

```bash
# gateway (if not running)
docker start fleet-viewer-api || <docker run ... from §6.3>
until curl -s http://127.0.0.1:8002/healthz; do sleep 10; done; echo
# UI
cd ~/Documents/3agentic_scattering/forge_nersc/frontend && npm run dev     # http://localhost:5173/fleet
# key expired? rebuild ~/nersc-keys/sfapi.pem (§5.2)
```

**NERSC (watching only — never needed to start anything)**

```bash
squeue -u xchong
ls $PSCRATCH/forge-runs/<run-id>/
tail -f $PSCRATCH/forge-runs/<run-id>/nodes/node-0000/model-0.log
scancel <jobid>
```

**Shutdown (Mac)**

```bash
docker rm -f fleet-viewer-api      # and Ctrl-C in the npm terminal
```
