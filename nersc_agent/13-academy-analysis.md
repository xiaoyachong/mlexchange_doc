# Academy and FORGE: what Academy is, and where it could fit (analysis)

Author: Xiaoya Chong · Date: 2026-12-09, updated 2026-12-14 (Pacific) · Status: **analysis only, nothing implemented**

Notes on [Academy](https://academy-agents.org/) (Globus Labs' agent middleware), Tanny's proof of concept that uses it (`forge_academy_multiagents`), and which parts of FORGE's agent fleet it could replace. Written after the 1,000-agent runs (docs 06–09).

Related docs:

- [`11-external-llm-server.md`](11-external-llm-server.md): a long-lived LLM server without Academy.
- [`12-open-issues.md`](12-open-issues.md): open items, including the SFAPI key and the upload.
- [`16-academy-demo-how-to-run.md`](16-academy-demo-how-to-run.md): how to run Tanny's demo in its four modes, with our results.
- [`17-academy-integration-plan.md`](17-academy-integration-plan.md): a phased plan for using Academy in FORGE.

Secrets are left out: no keys, tokens or IP addresses.

## Summary

- **Academy** is a Python framework for long-lived agents that call each other across a laptop, HPC centres and the cloud, with messages going through an *exchange*.
- **Tanny's `forge_academy_multiagents`** runs 2 Academy agents on synthetic 1D patterns; only the laptop mode is verified so far.
- **For our 1,000-agent batch runs, keep the FORGE fleet.** Academy would mostly duplicate what FORGE already does.
- **Where Academy could help FORGE:** job submission through Globus Compute (no 2-day SFAPI key), live status by message, and future cross-site workflows (beamline ↔ NERSC).

Contents: [1. What Academy is](#1-what-academy-is) · [2. Tanny's proof of concept](#2-tannys-proof-of-concept-forge_academy_multiagents) · [3. Benefits and costs](#3-benefits-and-costs-for-us) · [4. Do agents have to keep running?](#4-do-the-agents-have-to-keep-running) · [5. What it could replace](#5-which-parts-of-forge-academy-could-replace) · [6. Recommendation](#6-recommendation) · [7. Next steps](#7-next-steps)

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

Tanny's repo pins `academy-py` 1.0.0 and Python 3.13 (the dashboard client needs 3.13). The examples below use that version; check the docs if you use a newer one.

### 1.1 How a call travels

```
driver (laptop)                     exchange                       agent (laptop or Perlmutter node)
---------------                     --------                       ---------------------------------
handle.add(2)  ──── request ────▶  mailbox of agent  ──────────▶  @action add(2) runs
       ◀───────────── reply ─────  mailbox of caller ◀──────────  returns 2
```

Agents and the driver only make **outgoing** connections to the exchange. That is why an agent on a compute node can reach a service that only the laptop can reach (the relay pattern in section 2).

### 1.2 Minimal example (laptop, no Redis or Globus)

```python
import asyncio
from concurrent.futures import ThreadPoolExecutor

from academy.agent import Agent, action
from academy.exchange import LocalExchangeFactory
from academy.manager import Manager


class Counter(Agent):
    """Keeps state between calls; other code calls its @action methods."""

    def __init__(self) -> None:
        super().__init__()
        self.count = 0

    @action
    async def add(self, n: int) -> int:
        self.count += n
        return self.count


async def main() -> None:
    async with await Manager.from_exchange_factory(
        factory=LocalExchangeFactory(),
        executors=ThreadPoolExecutor(),
    ) as manager:
        counter = await manager.launch(Counter)   # returns a Handle
        print(await counter.add(2))                # 2
        print(await counter.add(3))                # 5


asyncio.run(main())
```

Install with `pip install academy-py`. When the `async with` block ends, the manager stops the agents.

### 1.3 Same agents, different backend

Only the exchange and the executor change; the agent classes stay the same (from Tanny's `run.py`):

```python
# Laptop: Redis in Docker + local processes
factory = RedisExchangeFactory("localhost", 6379, socket_timeout=None)
executor = ProcessPoolExecutor(max_workers=2, mp_context=multiprocessing.get_context("spawn"))

# NERSC: Academy's hosted exchange (Globus sign-in) + Globus Compute on Perlmutter
factory = HttpExchangeFactory()
executor = GlobusComputeExecutor(
    endpoint_id=os.environ["GLOBUS_COMPUTE_ENDPOINT_ID"],
    user_endpoint_config={"account": os.environ["NERSC_ACCOUNT"],
                          "qos": "debug", "walltime": "00:30:00", "workers": 2},
)

async with await Manager.from_exchange_factory(
    factory=factory, executors={"workers": executor}, default_executor="workers",
) as manager:
    ...
```

Academy also has `@loop` for an agent's own background loop (for example polling an instrument). Tanny's repo does not use it, so it is not tested here.

---

## 2. Tanny's proof of concept: `forge_academy_multiagents`

GitHub `als-computing/forge_academy_multiagents` (branch `main`).

- **Two copies of one agent** (`AnalysisAgent`) each analyse half of a synthetic set of **1D X-ray scattering patterns**.
- **For each pattern the LLM picks one of two tools** from a short text summary (about 200 tokens): `find_peaks` (sharp, crystalline) or `analyze_diffuse_signal` (broad, amorphous). The agent then runs the tool itself.
- **The LLM is GLM-5.3-flash on `shelley.als.lbl.gov`**, reached through an SSH tunnel from the laptop. The agents never call it directly: an `LLMRelayAgent` forwards their requests, so agents on Perlmutter can use an LLM only the laptop can reach.
- **The driver** (`run.py`) splits the data, launches the agents, collects the results, and scores how often the LLM picked the right tool.
- **Optional dashboard** (dashboard.academy-agents.org): agents on a map, live logs, CPU and memory.

**Files:**

| File | What it does |
|---|---|
| `run.py` | the driver: builds the dataset, picks the backend, launches the agents, collects and scores the results |
| `src/scatter_agents/agents.py` | `AnalysisAgent`, `LLMRelayAgent`, and `FakeRelayAgent` (canned answers, for testing without an LLM) |
| `src/scatter_agents/tools.py` | `summarize`, `find_peaks`, `analyze_diffuse_signal` |
| `src/scatter_agents/data.py` | synthetic crystalline and amorphous patterns, with labels |
| `src/scatter_agents/experiment.py` | splitting the work, scoring, concurrency stats |
| `nersc/` | Globus Compute endpoint setup for Perlmutter (`setup_perlmutter.sh`, config template) |

**One run, step by step:**

1. `run.py` makes the dataset and splits it between the 2 agents.
2. It launches the relay in the driver's own event loop, then the 2 analysis agents on the chosen executor, and waits until they are up (on NERSC this includes the Slurm queue).
3. It sends each agent its patterns in batches (`process_batch`).
4. Each agent, per pattern: summarizes it (about 200 tokens), asks the relay `chat(...)`, parses the tool choice, runs the tool, records times.
5. The driver collects the records and each agent's counters (`get_state`), then scores tool choice and concurrency.

**The agent-calls-agent pattern, simplified from `agents.py`:**

```python
class LLMRelay(Agent):
    """Runs where the LLM is reachable (here: the laptop)."""

    def __init__(self, base_url: str, model: str) -> None:
        super().__init__()
        self.base_url, self.model = base_url, model

    async def agent_on_startup(self) -> None:          # runs once, on the agent's host
        from openai import AsyncOpenAI
        self.client = AsyncOpenAI(base_url=self.base_url, api_key="EMPTY")

    @action
    async def chat(self, messages: list[dict]) -> str:
        r = await self.client.chat.completions.create(model=self.model, messages=messages)
        return r.choices[0].message.content


class Analyst(Agent):
    """Runs anywhere: laptop processes or a Perlmutter node."""

    def __init__(self, llm: Handle[LLMRelay]) -> None:
        super().__init__()
        self.llm = llm                                  # a handle, passed in at launch

    @action
    async def classify(self, summary: str) -> str:
        return await self.llm.chat([{"role": "user", "content": summary}])


# driver:
#   relay   = await manager.launch(LLMRelay, kwargs={...}, executor="event_loop")
#   analyst = await manager.launch(Analyst, kwargs={"llm": relay})
```

**Lessons already in her code (worth keeping if FORGE uses Academy):**

| Issue | Fix in the repo |
|---|---|
| redis-py's default 5 s socket timeout stops the mailbox listener after about a minute of quiet, and the run hangs | `RedisExchangeFactory(..., socket_timeout=None)` |
| The caller cannot rebuild OpenAI's exception types, which hides the real error | the relay re-raises as a plain `RuntimeError` with the original message |
| On NERSC agents start only when the Slurm job starts | `wait_until_ready` waits (with a timeout) before sending work |
| One bad pattern should not stop a batch | errors are recorded per pattern and the batch carries on |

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
