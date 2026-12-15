# How to run a 1,000-agent fleet on Perlmutter (runbook)

Author: Xiaoya Chong · Date: 2026-12-15 (Pacific) · Status: **current for `xchong/retry-tail` (v5 code), Inkling-2-Mini and Muse Glimmer 30B**

The steps for one run, in order, from "nothing running" to "results on the Mac". This doc says **what to do and what good looks like**; the exact commands are in [`10-fleet-run-monitoring.md`](10-fleet-run-monitoring.md) §14, linked at each step.

Related docs:

- [`04-inkling-env-setup.md`](04-inkling-env-setup.md): one-time model environment install and warm-up.
- [`10-fleet-run-monitoring.md`](10-fleet-run-monitoring.md): all commands (§14 is the quick sheet), troubleshooting (§10).
- [`15-results-and-verification.md`](15-results-and-verification.md): what the outcomes mean once the run is done.

Secrets are left out: no keys, tokens or IP addresses. `<your-admin-key>` and `<account>` are placeholders.

---

## 1. What runs where

| Piece | Where | What it does |
|---|---|---|
| **Gateway** (`fleet-viewer-api`, Docker image `forge-fleet-worker:nersc`) | Mac, `127.0.0.1:8002` | packs and uploads the frames, writes and submits the Slurm script, syncs results back. Talks to NERSC through **SFAPI** |
| **UI** (`npm run dev` in `frontend/`) | Mac, `localhost:5173/fleet` | launch, watch, Continue, results |
| **Run folders** | Mac `~/forge-runs/<run>`, NERSC `$PSCRATCH/forge-runs/<run>` | one folder per run, on both sides |
| **Config** | Mac `~/forge-runs/_config/fleet_hpc.json` (copy without secrets: [`config/fleet_hpc.json`](config/fleet_hpc.json)) | the profiles: nodes, agents, model, QOS, wall time |
| **Shared FORGE code** | NERSC `/global/cfs/cdirs/als/synaps/agentic/forge` | worker, node runner, coordinator, retries |
| **Model environment** | NERSC `$PSCRATCH/envs/vllm-inkling-env` | vLLM 0.34 with the Inkling and Muse parsers (both models use it) |
| **Models** | NERSC CFS, `.../agentic/models/` | Inkling-2-Mini (20 GB), Muse Glimmer 30B (60 GB) |

Inside the Slurm job: frame rebuild → one node runner per node → vLLM servers (ModelPool) → coordinator → agents.

---

## 2. One-time setup

- [ ] Model environment built and warmed up: doc 04 §2–3.
- [ ] Shared code checked out on NERSC, group-readable: doc 10 §14.4.
- [ ] Gateway image built and running: doc 10 §14.3.
- [ ] Profiles in `fleet_hpc.json` (section 4 below).
- [ ] UI: `cd frontend && npm install && npm run dev`.

---

## 3. Before each run (checklist)

| Check | Good result | How |
|---|---|---|
| **SFAPI key less than 2 days old** | `user: <your NERSC user>` | renew: doc 10 §14.1; test: §14.2 |
| **Gateway up** | `healthz` returns `{"ok":true, ... "admin_key_set":true}` | doc 10 §14.2 |
| **Same branch on both sides** | the commit you expect on the Mac and on NERSC | Mac: `git log --oneline -1`; NERSC: doc 10 §14.4 |
| **Gateway rebuilt after gateway-side changes** | image newer than the last `slurm.py` / `remote.py` change | see the table below; doc 10 §14.3 |
| **Perlmutter active** | `StatusValue.active` (FORGE refuses `degraded`) | doc 10 §1 |
| **Nothing of yours running** | `squeue -u $USER` shows no old fleet job | NERSC |
| **Mac stays awake** | `caffeinate -dimsu` running, plugged in, lid open | a spare terminal |

**Which change needs what:**

| Code that changed | Runs in | To use it |
|---|---|---|
| `execution/slurm.py`, `execution/remote.py`, other gateway code | the gateway container | **rebuild the Docker image** and restart (doc 10 §14.3) |
| `worker.py`, `node.py`, `cluster.py`, `attempts.py` | the Slurm job | `git pull` in the NERSC shared folder (doc 10 §14.4) |
| `frontend/` | the browser | refresh the page (`npm run dev` reloads) |
| `fleet_hpc.json` | the gateway | takes effect at the next launch (no restart) |

---

## 4. Pick a profile

| Profile | Model | Nodes × agents | Servers | QOS / wall time | Use it for |
|---|---|---|---|---|---|
| `pilot-inkling-1gpu` | Inkling | 1 × 4 | 1 (1 GPU) | shared / 60 min | a quick check that everything works |
| `prod-inkling-4node-100` | Inkling | 4 × 25 = 100 | 16 | premium / 180 min | `exp1_200`-size runs |
| `prod-inkling-20node-1000` | Inkling | 20 × 50 = 1,000 | 80 (1 GPU each) | premium / 120 min | **the 1,000-agent run** |
| `pilot-muse-4gpu` | Muse | 1 × 8 | 1 (4 GPUs, TP 4) | premium / 60 min | a quick Muse check |
| `prod-muse-20node-1000` | Muse | 20 × 50 = 1,000 | 20 (4 GPUs each, TP 4) | premium / 120 min | **the 1,000-agent Muse run** |

Fields you might change: `nodes`, `workers_per_node`, `wall_minutes`, `qos`. Leave the model fields (`tensor_parallel`, `max_num_seqs`, `model_memory_gb`, parsers) as they are unless you are testing the model setup.

**Start with a pilot** after any code or environment change: it costs a few GPU-minutes and catches most problems before a 20-node job.

---

## 5. Launch

In the UI (doc 10 §14.5): **Data → dataset → new analysis →** LLM, Resources (the profile), agents, diligence, name.

- **Keep the name short** (about 40 characters): the run folder name is cut off after that.
- **Diligence 4** is what the 1,000-agent runs used (see doc 15 for what the levels mean).

**What to expect (2,000 frames, measured Dec 2026):**

| Stage | Inkling (v5) | Muse | Watch it with |
|---|---|---|---|
| Pack frames into chunks | ~6 min | 6.2 min | doc 10 §14.6 (`chunks built`) |
| Upload 8.97 GB | ~22 min | 25.0 min | §14.6 (`upload`) |
| Queue (premium) | a few min | 0.2–2.6 min | `squeue -u $USER` |
| Frame rebuild on NERSC | 6–10 min | 2.9 min (reused) | §14.8 |
| LLM start-up | a few min | 7.0 min (warm cache) | §14.9 |
| Agent work | 45.7 min | 68.1 min | §14.9, §14.11 |
| **Slurm job total** | **64.6 min** | **80.6 min** | |
| **Launch → all results on the Mac** | **94.0 min** | **112.7 min** | |

---

## 6. Watch

Run the 10-minute loop on NERSC (doc 10 §14.9). Good signs, by phase:

| Phase | Looks healthy when |
|---|---|
| Upload | `upload` rises steadily at about 6–7 MB/s; `job:` shows an ID when it finishes |
| LLM start-up | all servers ready (80/80 Inkling, 20/20 Muse) within about 10 min on a warm cache |
| Agents | about 1,000 agents active within a couple of minutes of the release; answers and records climb |
| Retries | 2nd attempts a few percent of frames; 3rd attempts rare (§14.11) |
| Tail | at 99.5% answered the remaining frames close as *low diligence* or *gave up* (no long tail) |
| End | the coordinator writes a verdict; the job ends `COMPLETED` |

**If a server is not ready after about 15 min** (the Muse node-18 case: a cold vLLM compile cache), cancel the job and use **Continue** (doc 10 §14.5). Nothing is uploaded again; with the cache warm, start-up takes minutes.

Other problems and fixes: doc 10 §10 (`transport_unavailable`, a stuck run, a frozen UI after the Mac slept, SFAPI 403).

---

## 7. After the run

- [ ] **Outcome:** doc 10 §14.12. The verdict is `complete`, `complete (N low diligence)`, or `incomplete: N frames gave up`.
- [ ] **Timing report:** doc 10 §14.13 (Python 3.6-safe on the login node).
- [ ] **Last results on the Mac:** the UI's run page shows *Finished* (or *Finished with gaps*).
- [ ] **Write it up:** a new numbered doc in this folder (copy the structure of doc 09: setup, timeline, outcomes, load, conclusions), and add the run to doc 08's table with its branch and commit.
- [ ] **Free the scratch space** when the results are safe on the Mac (run folders on `$PSCRATCH` are purged after a while anyway).

---

## 8. Cost of one run (for planning)

| | Inkling (v5) | Muse |
|---|---|---|
| Nodes × job time | 20 × 64.6 min = **21.5 node-hours** | 20 × 80.6 min = **26.9 node-hours** |
| GPU-hours (4 per node) | 86 | 107 |
| Frames per node-hour | 93 | 74 |

A stopped job (like Muse's first, 44.7 min) costs its node-hours too: run a pilot first after any change.
