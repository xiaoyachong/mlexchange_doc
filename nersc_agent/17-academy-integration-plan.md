# Integrating Academy into FORGE: what it would replace, and a plan

Author: Xiaoya Chong · Date: 2026-12-16 (Pacific) · Status: **proposal, nothing implemented**

How Academy could take over FORGE's communication with NERSC: which SFAPI jobs it can replace, which it cannot, and a step-by-step plan that keeps every run working along the way.

Related docs:

- [`13-academy-analysis.md`](13-academy-analysis.md): what Academy is, benefits and costs, and the recommendation.
- [`16-academy-demo-how-to-run.md`](16-academy-demo-how-to-run.md): Tanny's demo in its four modes, with our results.
- [`11-external-llm-server.md`](11-external-llm-server.md): long-lived LLM servers (independent of Academy).
- [`12-open-issues.md`](12-open-issues.md): the upload cost and the SFAPI key renewal.

Secrets are left out: no keys, tokens, endpoint IDs or IP addresses.

---

## 1. Why FORGE needs a meeting point at all

Perlmutter compute nodes cannot accept connections from outside NERSC, and the Mac is behind its router, so neither side can connect to the other. Both need a place they can each reach **outward**:

| | Meeting point | Mac → NERSC | NERSC → Mac |
|---|---|---|---|
| **FORGE today** | files on Perlmutter (`$PSCRATCH/forge-runs/<run>`) | the gateway writes files through SFAPI | the gateway polls and downloads files through SFAPI |
| **With Academy** | mailboxes on Academy's exchange | the gateway sends a message | the coordinator replies with a message |

---

## 2. What SFAPI does today, and what can replace it

| What SFAPI does in FORGE today | Code today | Can the Academy exchange replace it? | Replacement |
|---|---|---|---|
| **Submit the Slurm job** | `execution/remote.py`, `slurm.py`, `sfapi.py` | no: the exchange only carries messages | **Globus Compute** (as in demo Step 2) |
| **Upload the frames** (9 GB in 8 MiB chunks, 28–32 min) | `execution/staging.py` | **no**: messages are limited to 512 kB and are not for bulk data | **read the frames from CFS** (the data is already at NERSC), or **Globus Transfer** |
| **Control**: `go.json`, `stop.json`, Continue | `execution/controls.py`, `cluster.py` | **yes** | a message to the coordinator agent |
| **Live status**: summary, events, progress | `execution/sync.py` (polling) | **yes**, and better: pushed, not polled | the coordinator sends status messages; the UI shows them live |
| **Results**: per-frame records | `execution/sync.py` | **mostly yes**: each record is small | sent as messages, **and still written to files on NERSC** |
| **Evidence bundles and large artifacts** | `execution/sync.py`, `evidence_store.py` | partly: some exceed 512 kB | Globus Transfer, or fetch on demand |

**Files on NERSC stay the record of truth.** The exchange keeps a message only until it is read, so it is not a permanent store. If the Mac sleeps or the gateway restarts, FORGE recovers from the files on NERSC, as it does today. Messages make the UI live; files make the run recoverable.

**What does not change:** the agents' reasoning, the GIWAXS tools, the critic, the retry and deadline logic in `worker.py`, and vLLM on the compute nodes (agents keep calling it over plain HTTP inside NERSC; routing ~30,000 LLM calls per run through the exchange would only add latency).

---

## 3. Today and after

![Today: every link to NERSC goes through SFAPI (upload, submit, go/stop files, polling, evidence download). Proposal: Globus Compute submits the job (P5), the coordinator talks to the gateway through the Academy exchange (P2–P4), frames are read in place from CFS (P0), large evidence goes by Globus Transfer (P4); the run folder on $PSCRATCH stays the record of truth.](images/academy-integration-overview.png)

```
TODAY
  Mac gateway ──SFAPI──▶ upload 9 GB, write sbatch, submit, write go/stop
  Mac gateway ◀─SFAPI── poll summary/events, download records and evidence   (every few s to min)
  In the job:  coordinator ⇄ node runners ⇄ workers through files on $PSCRATCH;  workers → vLLM (HTTP)

AFTER (all phases)
  Mac gateway ──Globus Compute──▶ submit the job                        (no SFAPI key)
  Frames      ── already on CFS ──▶ read in place                        (no upload)
  Mac gateway ⇄──Academy exchange──⇄ coordinator agent: go/stop, live status, records
  Mac gateway ◀──Globus Transfer / on demand── large evidence files
  In the job:  unchanged (files on $PSCRATCH remain the record of truth);  workers → vLLM (HTTP)
```

Only the **coordinator** becomes an Academy agent. The 1,000 workers stay ordinary processes that report to it through files, as now: 1,000 agents each holding an exchange connection would add load for no gain.

---

## 4. Plan, in phases

Each phase is useful alone and keeps the current path working behind a switch.

### Phase 0: read frames from CFS (no Academy)

- Point the run at the TIFFs already on CFS instead of packing and uploading them.
- **Saves** about 30 min per run (the upload) and the 3–10 min frame rebuild.
- **Code:** dataset location in the launch spec; skip `staging.py`'s upload when the data is on NERSC.
- Do this first: it is the largest win and independent of Academy.

### Phase 1: prove the demo's Step 2

- Run `forge_academy_multiagents` with `--backend nersc` (doc 16 §7).
- **Answers:** can compute nodes reach the hosted exchange over HTTPS; does Globus Compute work for our account and QOS; does the endpoint stay up.
- **Exit:** a NERSC run with the fake LLM and one with the real LLM.

### Phase 2: live status over the exchange (read-only, alongside SFAPI)

- Wrap the coordinator (`execution/cluster.py`) in an Academy agent with actions `status()` and `summary()`, and have it push a status message every few seconds.
- The gateway subscribes and feeds the UI; **SFAPI polling stays on** as the fallback and the record.
- **Exit:** for one 100-agent run, the live status matches `summary.json` and arrives within seconds.

### Phase 3: control over the exchange

- Add actions `go()`, `stop(reason)` and `continue()`, applied through the same idempotent commands as `controls.py` (so a duplicate or late message is harmless).
- Keep writing the control files as well, so a coordinator restarted without the exchange still sees them.
- **Exit:** stop and Continue work by message on a 100-agent run, with SFAPI unused for control.

### Phase 4: results by message

- The coordinator sends each finished record (small JSON) to the gateway, in batches; it still writes the record files.
- Evidence bundles under 512 kB can travel the same way; larger ones go by Globus Transfer or on demand when the UI opens a frame.
- **Exit:** a 1,000-agent run where all records reach the Mac by message, checked against the files at the end.

### Phase 5: submit through Globus Compute

- Replace the SFAPI submit path (`remote.py`, `sfapi.py`) with a Globus Compute executor for the same batch script.
- A long-lived endpoint on a login node, ideally under `scrontab` with the workflow QOS (NERSC's preferred way).
- **Exit:** a full run with **no SFAPI calls**; the 2-day key renewal is gone.

---

## 5. Risks and how to handle them

| Risk | Handling |
|---|---|
| Compute nodes cannot reach the hosted exchange | Phase 1 tests it; fallback: a self-hosted exchange (Redis on NERSC Spin) |
| Exchange outage mid-run | the run continues on files; the gateway falls back to SFAPI polling (until Phase 5) or catches up from the files |
| Message limits (512 kB) and rate | batch records; send evidence by Globus Transfer; only the coordinator talks to the exchange |
| Long silences drop connections (seen with Redis) | the hosted exchange held through 70 s silences in our test; keep a heartbeat message anyway |
| Endpoint on a login node stops | run it under `scrontab`; the gateway checks it before launch, as it checks Perlmutter's status today |
| Two logins to manage (Globus Auth, Globus Compute) | tokens renew automatically; document the reset (doc 16 §10) |
| Third-party dependency | keep the file path as the record and the SFAPI path behind a switch until Phase 5 is proven over several runs |

---

## 6. Is it worth it?

| Phase | Gain | Effort |
|---|---|---|
| 0. Frames from CFS | about 30–40 min per run | small–medium; no new service |
| 2. Live status | seconds instead of polling delay; simpler sync | medium |
| 3. Control by message | faster stop/Continue | small once Phase 2 exists |
| 4. Results by message | live results; less sync code | medium |
| 5. Globus Compute submit | no SFAPI key renewal every 2 days | medium–large; a long-lived endpoint to run |

Phases 0 and 5 remove the two pains in doc 12 (the upload and the key). Phases 2–4 mostly improve how live the UI feels; they matter more if FORGE moves toward live analysis during beamtime, where agents at ALS and NERSC need to talk while an experiment runs (doc 13 §6).

---

## 7. Open questions

- Does NERSC allow a long-lived Globus Compute endpoint for this project, and under which QOS (`workflow` via `scrontab`)?
- Hosted exchange or a self-hosted one (Redis on Spin) for production runs?
- Which FORGE runs need evidence on the Mac during the run, and which can fetch it on demand?
- Who maintains the Academy pieces: ALS Computing alone, or with Globus Labs?
