# Academy demo (`forge_academy_multiagents`): what it is and how to run it

Author: Xiaoya Chong · Date: 2026-12-16 (Pacific) · Status: **all four modes tested (Dec 16–17), with the fake and the real LLM**

A walkthrough of Tanny's Academy proof of concept, with the results of our own runs. For what Academy is and where it could fit in FORGE, see [`13-academy-analysis.md`](13-academy-analysis.md). The repo's own README (`als-computing/forge_academy_multiagents`) has every option and troubleshooting entry; this doc is the short path through it.

Secrets are left out: no keys, tokens, endpoint IDs or dashboard IDs. `<nersc-user>`, `<your-user>` and `<…>` are placeholders.

---

## 1. What the demo is

Two copies of the same Academy agent run at the same time, each on its own half of a set of synthetic 1D X-ray scattering patterns. For each pattern, an agent sends a short text summary (about 200 tokens) to an LLM (GLM-5.3-flash on `shelley.als.lbl.gov`), which picks one of two tools, `find_peaks` for crystalline patterns or `analyze_diffuse_signal` for amorphous ones, and the agent then runs that tool itself. The same code runs on a laptop with a local message server, on a laptop through Academy's internet exchange, or on Perlmutter via Globus Compute; only `--backend` changes.

The agents never call the LLM directly: an **LLM relay agent** on the Mac forwards their requests. That is how agents on Perlmutter can use an LLM only the Mac can reach.

**Input and output of one run** (the Perlmutter run with the real LLM; patterns from `seed 0`):

![Four synthetic patterns. Patterns 0 and 2 have sharp peaks and the LLM chose find_peaks (2 and 5 peaks found); patterns 1 and 3 have broad humps and the LLM chose analyze_diffuse_signal (humps at q = 0.66 and 1.04). All four correct, LLM calls 10-18 s.](images/academy-nersc-real-patterns.png)

- **Input:** synthetic 1D patterns I(q), 512 points, q = 0.05–3 Å⁻¹, labelled `peaks` or `diffuse` (the label is used only for scoring). The data is not saved: it is regenerated from `n`, `seed` and `noise`, which each results file records.
- **What the LLM sees:** about 200 tokens of text per pattern (overall statistics and 32 q-bins of mean and max intensity), a system prompt, and the two tool definitions. It must call exactly one tool and give a one-sentence reason (`temperature 0`).
- **Output, per pattern:** the tool chosen, the LLM's reason, the tool's result (peak positions and widths, or the hump's position, width and correlation length) and timings. The agent runs the tool on the full 512 points, so its numbers are more precise than the q values the LLM quotes.

---

## 2. The four ways to run it

![The four modes: A. Step 0 local (blue), B. Step 1a hosted exchange (green), C. Step 1b dashboard (purple), D. Step 2 Perlmutter (orange). Coloured parts are used in that mode, grey parts are not.](images/academy-four-modes.png)

| Mode | `--backend` | Agents run on | Messages go through | Globus | NERSC | Our result (Dec 16) |
|---|---|---|---|---|---|---|
| **A. Step 0: local** | `local` | the Mac (Docker) | Redis on the Mac | no | no | ✅ fake LLM: 50% (expected); real LLM: **20/20 correct** |
| **B. Step 1a: hosted exchange** | `hosted` | the Mac (Docker) | Academy's server | login | no | ✅ fake LLM: ratio 1.82, overlap 94%; real LLM (with 1b): **4/4 correct** |
| **C. Step 1b: dashboard** | `hosted --dashboard` | the Mac (Docker) | Academy's server | login | no | ✅ dashboard agent reachable; logs and stats shown, fake and real LLM |
| **D. Step 2: Perlmutter** | `nersc` | a Perlmutter CPU node (Slurm) | Academy's server | login + Globus Compute | yes | ✅ fake LLM: agents on `nid005154`, ratio 1.83; real LLM: **4/4 correct**, agents on `nid004235` |

Steps A–C never contact NERSC: no Slurm job, no files, no allocation used.

---

## 3. Setup (once, on the Mac)

Needs only Docker. In the repo folder:

```bash
cp .env.example .env
docker compose build
docker compose run --rm app pytest -q        # 8 passed
```

`.env` holds every setting; each step below says what it needs.

---

## 4. Step 0: local (mode A)

**Without an LLM** (the fake relay always answers `find_peaks`):

```bash
docker compose run --rm app python run.py --backend local --llm fake
```

**With the real LLM.** Open the tunnel in a separate terminal and leave it running (no output means it is up):

```bash
ssh -N -L 18000:localhost:8000 <your-user>@shelley.als.lbl.gov
curl http://localhost:18000/v1/models        # another terminal: lists glm-5.3-flash
docker compose run --rm app python run.py --backend local --log-level INFO
```

**Our results:**

| | Fake LLM | Real LLM |
|---|---|---|
| Agents | 2 PIDs, 1 host | 2 PIDs, 1 host |
| Concurrency (ratio / overlap) | 2.00 / 100% | 1.92 / 92% |
| Relay calls / errors | 20 / 0 | 20 / 0 |
| Accuracy | 50% (by design) | **100% (20/20)** |
| Wall time | 3.2 s | 629 s (**about 60 s per LLM call**, 470 output tokens each) |

The real-LLM calls were much slower than the 5–9 s the repo's README expects: either shelley was busy or the model "thinks" at length. To test, add `LLM_EXTRA_BODY={"chat_template_kwargs": {"enable_thinking": false}}` to `.env` and rerun with `--n 4`.

---

## 5. Step 1a: hosted exchange (mode B)

```bash
docker compose run --rm app python run.py --backend hosted --llm fake
```

The first run prints a Globus link. Open it, choose Lawrence Berkeley National Laboratory, sign in, allow the Academy app, and paste the code back at `Enter the auth code:` (run without `-T`, so the prompt can read it). The code works once; tokens are then kept in the Docker volume `academy-test_globus-tokens` and renewed automatically.

**Why Globus:** Academy's exchange is a public internet service, so it needs to know who owns which mailboxes. The login asks only for the Academy exchange and your identity (`openid`), **no file access**; it changes nothing on NERSC. Revoke it any time at app.globus.org → Settings → Consents.

**Result:** same as the local fake run (ratio 1.82, overlap 94%, accuracy 50%), 5.8 s instead of 3.2 s because every message crosses the internet.

---

## 6. Step 1b: dashboard (mode C, optional)

1. Open https://dashboard.academy-agents.org/ and click **Federated Login** (going straight to `/home` shows `{"detail":"Not authenticated"}` until you log in). Use the same LBL identity.
2. Click **+ New Agent** and copy its UUID into `.env` as `USER_AGENT_ID=<uuid>`.
3. Run, then click **View** on the dashboard agent:

   ```bash
   docker compose run --rm app python run.py --backend hosted --llm fake --dashboard --hold 120
   ```

**Result:** `dashboard agent … is reachable`; for the 120 s hold, both agents show on the map with live log lines and CPU/memory (about 157 MB each, no GPU, *Terminated* once the run ends).

**With the real LLM** (tunnel open), as one short run:

```bash
docker compose run --rm app python run.py --backend hosted --dashboard --n 4 --hold 60
```

Our result: 4/4 correct, relay 4 calls and 0 errors, ratio 1.80. Each LLM call took about 70 s and the hosted exchange held through those silences, which is the path Step 2 uses.

Each agent looks up its location for the map through ipinfo.io, which sends your public IP to that service.

What the dashboard shows (Dec 16, Mac run with the fake LLM): the two agents with their memory and CPU (*Terminated* once the run ended), and one log line per pattern streamed over the exchange, the two agents interleaved because they run at the same time.

![Dashboard tab: agent-0 and agent-1, terminated, CPU 0%, about 157 MB memory each, no GPU.](images/academy-dashboard-agents.png)

![Logs tab: 20 lines, one per pattern, agent-0 and agent-1 alternating, each find_peaks with an LLM time of about 0.5 s (fake relay plus the exchange round trip).](images/academy-dashboard-logs.png)

---

## 7. Step 2: Perlmutter (mode D)

![Step 2 in detail: (1) launch through Globus Compute to the endpoint and a Slurm job, (2) messages through the Academy exchange, (3) each LLM call back through the relay on the Mac and the SSH tunnel to shelley.](images/academy-step2-architecture.png)

**One-time setup.** On Perlmutter: `mkdir -p $PSCRATCH/SYNAPS`. From the Mac, in the repo folder:

```bash
rsync -a --exclude .env --exclude results --exclude .venv --exclude __pycache__ \
  ./ <nersc-user>@perlmutter.nersc.gov:/pscratch/sd/<u>/<nersc-user>/SYNAPS/forge_academy_multiagents/
```

(add `-e "ssh -i ~/.ssh/nersc"` if you use `sshproxy`). Then on a login node:

```bash
cd $PSCRATCH/SYNAPS/forge_academy_multiagents
module load conda
./nersc/setup_perlmutter.sh                          # conda env + endpoint config; asks for a Globus login once
conda activate $PWD/conda_env
globus-compute-endpoint start academy-test --detach
cat ~/.globus_compute/academy-test/endpoint.json     # the endpoint ID
```

Fill in `.env` on the Mac: `GLOBUS_COMPUTE_ENDPOINT_ID`, `NERSC_ACCOUNT` (the **CPU** allocation, without `_g`) and `NERSC_ENV_ACTIVATE` (the script prints the exact line).

**Run:**

```bash
docker compose run --rm app python run.py --backend nersc --llm fake      # plumbing first
docker compose run --rm app python run.py --backend nersc                 # real LLM, tunnel open
```

**Good result:** Placement shows one `nid…` host, one Slurm job ID and two PIDs; ratio about 2; `squeue -u $USER` shows one job while it runs.

**What it changes on Perlmutter:** only `$PSCRATCH/SYNAPS/forge_academy_multiagents/` (the code and `conda_env/`), `~/.globus_compute/academy-test/` (endpoint config and logs, an existing template is kept as `.orig`), and a little CPU allocation (debug QOS, 1 node, 30 min per run). Nothing else in `SYNAPS/` is touched and nothing is deleted. The endpoint runs as your NERSC user: stop it when you are done, and keep the Globus token volumes private.

**Our first run (Dec 17, fake LLM):** agents ready after 34.9 s (including the Slurm queue), both on `nid005154` in one job, 0 errors, ratio 1.83, overlap 92%, accuracy 50% as expected. That settles four open items in the repo's README: compute nodes reach the hosted exchange over HTTPS, Globus Compute works with Python 3.13 on Perlmutter, `debug` QOS with `constraint: cpu` is accepted (account `als`), and the arrays move cleanly between the arm64 Mac and x86_64 Perlmutter.

**With the real LLM (Dec 17):** `--backend nersc --n 4 --dashboard --hold 60` with the tunnel open: agents ready after 49.1 s, both on `nid004235` (job 63375591), relay 4 calls and 0 errors, **4/4 correct**, ratio 1.79. Each LLM call went Perlmutter → exchange → relay on the Mac → tunnel → shelley and back, and took about 13 s (shelley was much faster than on Dec 16, when calls took 60–70 s).

**Start the endpoint on a login node, not inside a job.** Started on a compute node inside an interactive allocation, its `sbatch` inherits that job's Slurm settings and fails with `Job request does not match any supported policy` (it also dies when the job ends). Check `hostname` shows `login…` and `echo $SLURM_JOB_ID` is empty first; the endpoint then lives on that login node (stop it there).

---

## 8. Reading the output

| Section | Good result |
|---|---|
| **Placement** | 2 distinct PIDs (Step 2: one `nid…` host and one Slurm job) |
| **Agent state** | every pattern processed, 0 errors; relay calls = number of patterns |
| **Concurrency** | ratio about 2 and overlap near 100% (with `--sequential`: about 1 and 0%) |
| **Tool choice** | fake LLM: exactly 50%; real LLM: well above 50% |

Every record is saved on the Mac in `results/run-<time>-<backend>-<llm>.json`. Copies of our runs are in [`academy-results/`](academy-results/) (no IDs, keys or user names in them):

| File | Mode | LLM | Correct | Agents ran on |
|---|---|---|---|---|
| [`run-20261216-204404-local-fake.json`](academy-results/run-20261216-204404-local-fake.json) | Step 0 | fake | 10/20 (by design) | Mac (Docker) |
| [`run-20261216-205857-local-real.json`](academy-results/run-20261216-205857-local-real.json) | Step 0 | real | **20/20** | Mac (Docker) |
| [`run-20261216-210724-hosted-fake.json`](academy-results/run-20261216-210724-hosted-fake.json) | Step 1a | fake | 10/20 (by design) | Mac (Docker) |
| [`run-20261216-212607-hosted-fake.json`](academy-results/run-20261216-212607-hosted-fake.json) | Step 1b | fake | 10/20 (by design) | Mac (Docker) |
| [`run-20261216-215318-hosted-real.json`](academy-results/run-20261216-215318-hosted-real.json) | Steps 1a + 1b | real | **4/4** | Mac (Docker) |
| [`run-20261217-185633-nersc-fake.json`](academy-results/run-20261217-185633-nersc-fake.json) | Step 2 | fake | 10/20 (by design) | Perlmutter `nid005154` |
| [`run-20261217-190221-nersc-real.json`](academy-results/run-20261217-190221-nersc-real.json) | Step 2 | real | **4/4** | Perlmutter `nid004235` |

Each file holds `config` (backend, LLM, `n`, `seed`, `noise`), `where` (host, PID, Slurm job per agent), `agent_states`, `relay_stats` (calls, seconds, tokens), `score`, `concurrency`, and one entry in `records` per pattern (label, agent, tool, reason, result, timings). The Mac run with the real LLM and 4 patterns is plotted in [`images/academy-hosted-real-patterns.png`](images/academy-hosted-real-patterns.png).

---

## 9. Problems we hit

| Symptom | Fix |
|---|---|
| Real-LLM run seems stuck after `processing (concurrent)` | not stuck: each call took about 60 s; 10 patterns per agent ≈ 10 min |
| `--dashboard needs USER_AGENT_ID in .env` | create a dashboard agent on the site (section 6) and set `USER_AGENT_ID` |
| `{"detail":"Not authenticated"}` on the dashboard site | open the start page and use **Federated Login**, not `/home` |
| `rsync … mkdir failed` (Step 2) | `mkdir -p $PSCRATCH/SYNAPS` on Perlmutter first |
| `sbatch: error: Job request does not match any supported policy` (Step 2) | the endpoint (or your test) ran inside a Slurm job: stop it, `exit` to a login node, start it there |
| `globus-compute-endpoint list` crashes with `'Texttable' object has no attribute '_width'` | display bug only; the endpoint is running. Read the ID from `~/.globus_compute/academy-test/endpoint.json` |

---

## 10. Shut down

```bash
# Perlmutter (after Step 2)
conda activate $PSCRATCH/SYNAPS/forge_academy_multiagents/conda_env
globus-compute-endpoint stop academy-test
squeue -u $USER                                  # scancel <job-id> if anything is left

# Mac
docker compose down                              # stops Redis
# Ctrl-C the SSH tunnel; optionally Stop the dashboard agent on the site
```

To remove everything: delete the project folder on `$PSCRATCH` and `~/.globus_compute/academy-test`, and on the Mac `docker volume rm academy-test_globus-tokens academy-test_globus-compute`.
