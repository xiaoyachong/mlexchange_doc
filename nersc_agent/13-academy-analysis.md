# Academy and FORGE: what Academy is, and where it could fit (analysis)

Author: Xiaoya Chong · Date: 2026-12-09 (Pacific) · Status: **analysis only, nothing implemented**

Notes on [Academy](https://academy-agents.org/) (Globus Labs' agent middleware), Tanny's proof of concept that uses it (`forge_academy_multiagents`), and which parts of FORGE's agent fleet it could replace. Written after the 1,000-agent runs (docs 06–09).

Related docs:

- [`11-external-llm-server.md`](11-external-llm-server.md): a long-lived LLM server without Academy.
- [`12-open-issues.md`](12-open-issues.md): open items, including the SFAPI key and the upload.

Secrets are left out: no keys, tokens or IP addresses.

---

## 1. What Academy is

Open-source middleware (MIT) from **Globus Labs** (University of Chicago and Argonne) for **stateful, autonomous agents** that run across HPC centres, instruments, data stores and the cloud. Agents *can* use an LLM, but don't have to.

| Concept | What it is |
|---|---|
| **Agent** | a Python class that keeps state, exposes `@action` methods others can call, and runs its own `@loop` control loops |
| **Handle** | a reference to another agent: call its actions without knowing where it runs |
| **Exchange** | delivers messages through a mailbox per agent, and holds messages for agents not running yet (for example still in a batch queue) |
| **Manager** | launches agents and connects them to an exchange and an executor |
| **Executor** | where an agent runs: threads or processes locally, or **Parsl or Globus Compute** on HPC |

Deployment goes from a laptop (threads, local exchange), to several nodes (processes, Redis), to across institutions (a Globus-backed cloud exchange).

**Typical scale in its published uses:** a few smart agents each steering a lot of HPC work, for example protein binder design at Argonne (50 agents on about 2,000 nodes), battery electrolyte design (32 agents on 2 nodes), and plant phenotyping across AWS and ORNL's Frontier.

Links: [site](https://academy-agents.org/) · [docs](https://docs.academy-agents.org/stable/) · [GitHub](https://github.com/academy-agents/academy) · [paper, arXiv 2505.05428](https://arxiv.org/abs/2505.05428)

The site lists version 0.5.0, while Tanny's repo uses `academy-py` 1.0.0; check the docs for the current release.

---

## 2. Tanny's proof of concept: `forge_academy_multiagents`

GitHub `als-computing/forge_academy_multiagents` (branch `main`).

- **Two copies of one agent** (`AnalysisAgent`) each analyse half of a synthetic set of **1D X-ray scattering patterns**.
- **For each pattern the LLM picks one of two tools** from a short text summary (about 200 tokens): `find_peaks` (sharp, crystalline) or `analyze_diffuse_signal` (broad, amorphous). The agent then runs the tool itself.
- **The LLM is GLM-5.3-flash on `shelley.als.lbl.gov`**, reached through an SSH tunnel from the laptop. The agents never call it directly: an `LLMRelayAgent` forwards their requests, so agents on Perlmutter can use an LLM only the laptop can reach.
- **The driver** (`run.py`) splits the data, launches the agents, collects the results, and scores how often the LLM picked the right tool.
- **Optional dashboard** (dashboard.academy-agents.org): agents on a map, live logs, CPU and memory.

| Step | `--backend` | Exchange | Where the 2 agents run | Status (per its README) |
|---|---|---|---|---|
| 0 | `local` | Redis (Docker Compose) | 2 processes on the laptop | **verified** (20/20 correct with shelley's LLM) |
| 1 | `hosted` | Academy's hosted exchange (Globus login) | laptop | not verified |
| 2 | `nersc` | hosted exchange | 2 workers in a Perlmutter Slurm job via **Globus Compute** | not verified |

**Comparison with the FORGE fleet:**

| | FORGE fleet (docs 06–09) | `forge_academy_multiagents` |
|---|---|---|
| Orchestration | FORGE's launcher, coordinator and workers | Academy |
| Reaching NERSC | SFAPI from the gateway in Docker | Globus Compute endpoint |
| LLM | vLLM on the compute nodes (Inkling, Muse) | external server (shelley, GLM), relayed through the laptop |
| Data and task | real 2D GIWAXS frames, full indexing | synthetic 1D patterns, choose 1 of 2 tools |
| Scale | 1,000 agents on 20 nodes | 2 agents |

---

## 3. Benefits and costs for us

**Where Academy helps:**

| Benefit | What it means here |
|---|---|
| **Same code on a laptop, a server or HPC** | only the backend changes |
| **Long-lived, stateful agents** | an agent can stay up for hours, keep memory, and react to messages |
| **Agents calling each other**, across machines | a coordinator asking analysis agents, a beamline agent asking an HPC agent |
| **No inbound connections needed** | agents only connect out to the exchange, so a compute node can use an LLM only the laptop or ALS can reach (relay pattern) |
| **Globus sign-in instead of SFAPI keys** | no Red SFAPI key to renew every 2 days |
| **Multi-site** | ALS beamline computers, NERSC, ALCF and cloud in one system |
| **A dashboard included** | locations, live logs, CPU and memory |

**Where it adds little, or costs something:**

| Cost | Why it matters for us |
|---|---|
| **Duplicates FORGE** | FORGE already has a launcher, coordinator, retries, hard deadlines, results sync and UI, proven at 1,000 agents |
| **Message latency** | each message through the hosted exchange goes over the internet: fine for coordination, not for about 30,000 LLM calls per run |
| **More moving parts** | a Globus Compute endpoint has to keep running (login node or `scrontab`), plus Globus sign-in and Python 3.13 |
| **Unproven at NERSC** | Tanny's Steps 1 and 2 haven't been run |
| **Not for bulk data** | messages carry small objects; the 9 GB of frames would still need SFAPI, Globus Transfer, or reading from CFS |

---

## 4. Do the agents have to keep running?

**No.** With Academy you decide how long agents live. Tanny's driver uses it in batch mode: it opens a `Manager` (`async with …`), launches the agents, collects their results, and the agents stop when the block ends, just like FORGE workers.

What has to stay up **while you use it:**

| Piece | Runs | Why |
|---|---|---|
| Agents | only during a run | started and stopped by the driver |
| Globus Compute endpoint (Perlmutter login node) | while you submit runs | receives agents and submits the Slurm jobs; `globus-compute-endpoint stop` ends it |
| Exchange (Redis or Academy's hosted one) | during a run | carries the messages |
| LLM | during a run | in Tanny's repo an external server (shelley) |

**And in our case, the 1,000 agents don't need to keep running either.** They're batch workers: each analyses its 2 frames, retries if needed, and exits. Long-running agents would only matter for a different workflow:

| Part | Batch analysis (what we do now) | Live analysis during beamtime (possible future) |
|---|---|---|
| Agents | start, finish their frames, exit | a pool waits for new frames from the detector |
| LLM servers | start per run (5–25 min) | long-lived, shared by many runs |
| Coordinator | one per job | one long-lived service handing out new frames |
| Good fit | **FORGE fleet, as it is** | FORGE with a streaming mode, or Academy |

The one part that would help to keep running for **our** runs is the **LLM servers** (saving the start-up and the start-up-hang risk). That doesn't need Academy: doc 11's model-only Slurm job is enough. Academy could take over only the "start it and keep it alive" part.

---

## 5. Which parts of FORGE Academy could replace

Academy could replace the **plumbing** (how work is launched and how the pieces talk), not the **science**.

| FORGE part | How it works today | Academy replacement | Worth it? |
|---|---|---|---|
| **Job submission** (gateway → NERSC) | SFAPI with a Red key renewed every 2 days; the gateway writes and submits the batch script | **Globus Compute executor**: an endpoint on a login node submits the Slurm jobs, with Globus sign-in | **Maybe**: ends the key renewal, but needs a long-running endpoint and a rewrite of the gateway's submit path |
| **Status and monitoring** (NERSC → Mac) | the gateway polls files over SFAPI (status, summary, events log in pieces) | the coordinator or agents **send status messages**; the UI asks them | **Maybe**: live updates instead of polling; results still need syncing |
| **Coordinator ↔ node runners ↔ workers** | files on scratch (`go.json`, `stop.json`, heartbeats, `summary.json`) | messages between agents | **Low**: the files work at 1,000 agents |
| **Workers** (the frame loop) | worker processes; retries and deadlines in `worker.py` | each worker an Academy agent with an `analyze(frame)` action, FORGE's retry and deadline code inside | **Low**: same behaviour, more machinery |
| **Supervision / oversight** | FORGE's supervisor service, writing files | a supervisor agent that watches and steers | **Medium**: a natural fit if oversight grows |
| **Reaching an LLM outside NERSC** | not supported (vLLM on the nodes) | a relay agent, as in Tanny's repo | only if a model must live outside NERSC (shelley, CBORG, cloud) |
| **Agent reasoning, tools, checker** | LangGraph agent, GIWAXS tools, critic | **not replaceable** | — |
| **Serving the LLM** (vLLM on GPUs) | `ModelPool` on the nodes | **not replaceable**: Academy can only start and keep a server alive | — |
| **Data upload (9 GB)** | SFAPI in 8 MiB chunks | **not suited**: use Globus Transfer or read from CFS | — |
| **Results** (records, evidence) | files synced to the Mac | could be announced by message; the files still have to move | — |
| **UI** | FORGE fleet UI | Academy's dashboard alongside | optional |

**Two ways Academy could serve a long-lived LLM to FORGE:**

| | A. Academy only starts and keeps the server | B. FORGE talks to the LLM through Academy messages |
|---|---|---|
| How | an Academy agent on a GPU node (via Globus Compute) launches vLLM, keeps it alive, publishes its address | each model call goes to a relay agent over the exchange |
| FORGE → LLM | plain HTTP, directly (the workers are on NERSC) | through the exchange |
| FORGE changes | doc 11's "existing server" mode (`ExternalModelPool`, endpoints in the profile) | a new model provider, or an HTTP-to-Academy proxy |
| Speed | unchanged (2–3 s per call) | an extra exchange round trip on every call |
| Verdict | workable | not worth it inside NERSC |

---

## 6. Recommendation

- **For large batch analysis** like the 1,000-agent GIWAXS runs, keep FORGE's fleet. Academy would mostly add overhead.
- **The bigger speed-ups are elsewhere:** reading the data from CFS instead of uploading it (about 30 min per run), and long-lived LLM servers (5–25 min per run, doc 11).
- **If Academy is tried in FORGE, start where it adds something FORGE lacks:**
  1. **Globus Compute instead of SFAPI for submission:** ends the 2-day key renewal.
  2. **Messages instead of file polling for live status** in the UI.
- **Academy becomes worth it when the goal changes** to long-running agents that coordinate across sites, for example:
  - a **beamline agent** at ALS that decides what to measure;
  - an **analysis agent** that sends frames to NERSC;
  - a **planning agent** that uses an LLM;

  all talking over the exchange during an experiment.

## 7. Next steps

- [ ] **Finish Tanny's Step 2** (2 agents on Perlmutter via Globus Compute): does the NERSC path work, can compute nodes reach the hosted exchange over HTTPS, and is `qos: debug` with `constraint: cpu` accepted?
- [ ] **If it works, prototype job submission through Globus Compute** for one small FORGE run, and compare with SFAPI (setup effort, reliability, the key question).
- [ ] **Decide on the long-lived LLM** (doc 11) independently of Academy.
