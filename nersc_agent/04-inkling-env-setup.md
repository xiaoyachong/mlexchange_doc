# Inkling-2-Mini on Perlmutter: environment install, warm-up and fleet setup

Author: Xiaoya Chong · Date: 2026-12-03/04 · Code: branch `xchong/merge-tanny` (Tanny's `tachavez/my-feature` + `xchong/skip-dlpack-jit`)

This doc covers how Inkling-2-Mini was made ready for the FORGE fleet:

- a private vLLM environment on scratch;
- a one-GPU hand test that also warms the kernel caches;
- the code and config changes on NERSC and on the Mac.

The first 100-agent Inkling run used this setup (Dec 4).

Secrets are left out: no SFAPI client ID or key, no tokens, no IP addresses. The admin key is shown as `<your-admin-key>`.

---

## 1. What runs where

| Piece | Path | Notes |
|---|---|---|
| FORGE code | `/global/cfs/cdirs/als/synaps/agentic/forge`, branch `xchong/merge-tanny` | shared, group `synaps` |
| FORGE Python (`forge_python`) | `/global/cfs/cdirs/als/synaps/agentic/envs/forge-env/bin/python` | unchanged |
| vLLM Python (`model_python`) | `$PSCRATCH/envs/vllm-inkling-env/bin/python` | **private, built on scratch (§2)** |
| Weights (`model_path`) | `/global/cfs/cdirs/als/synaps/agentic/models/Inkling-2-Mini` | stay on CFS |
| Runtime caches | `$PSCRATCH/.cache/forge-vllm/…` and `$PSCRATCH/.cache/tvm-ffi` | set by `models.py` (`scratch_cache_env`) |

Why the env is on scratch and the weights on CFS:

- **Tanny's measurements:** importing torch and vLLM takes 189 s cold from CFS and 30 s from a scratch copy. Weights read at 1.3 GB/s from CFS.
- **The reason (my explanation):** the env is ~9 GB of small files, and CFS is slow per file. The weights are a few large files, and CFS is fast per byte.

---

## 2. Build the environment (login node)

Tanny's doc (`docs/hpc/inkling-and-muse.md` §5) suggests copying the shared env with `tar -cf - vllm-inkling-env | tar -xf -`. On a busy CFS that stalled at 4.0 of 9.1 GB after ~1.5 h, so the env was **rebuilt** with Tanny's recipe instead, pinned to his exact vLLM build. Install time was ~1 min.

The versions in the shared env (from its `dist-info` folder names, which is fast even on CFS):

```bash
ls /global/cfs/cdirs/als/synaps/agentic/envs/vllm-inkling-env/lib/python3.12/site-packages \
  | grep -iE "^(vllm|torch|flashinfer)[-_].*dist-info"
```

| Package | Version |
|---|---|
| vLLM | `0.34.1rc1.dev412+g9fe4317d5` (nightly, commit `9fe4317d5…`) |
| torch | `2.14.0+cu132` (CUDA 13.2) |
| flashinfer-python | `0.7.6` |
| torch-c-dlpack-ext | `0.1.5` |

Get the full commit hash, then build. **Run this on a login node**: on a compute node, `conda create` hung after "Solving environment: done" (see §5).

```bash
SHA=$(curl -s https://api.github.com/repos/vllm-project/vllm/commits/9fe4317d5 | python3 -c "import sys,json; print(json.load(sys.stdin)['sha'])")
echo $SHA        # 9fe4317d5d3392f0d3a0bb214e571a28aa5a1bcd

module load conda
E=$PSCRATCH/envs/vllm-inkling-env
export UV_CACHE_DIR=$PSCRATCH/.cache/uv CONDA_PKGS_DIRS=$PSCRATCH/.cache/conda-pkgs
conda create -y -p $E python=3.12
$E/bin/pip install uv
$E/bin/uv pip install --python $E/bin/python vllm \
  --torch-backend=cu132 --extra-index-url https://wheels.vllm.ai/$SHA
$E/bin/python -c "import vllm, torch; print('vllm', vllm.__version__, '| torch', torch.__version__, '| cuda', torch.version.cuda)"
# → vllm 0.34.1rc1.dev412+g9fe4317d5 | torch 2.14.0+cu132 | cuda 13.2
```

- **`wheels.vllm.ai/<commit>`** serves the wheels of one exact vLLM commit. The plain `…/nightly` index only has the newest build. If the commit index ever disappears, use `-U vllm --extra-index-url https://wheels.vllm.ai/nightly` (Tanny's original command) and record the version you get.
- **`--torch-backend=cu132`** pins torch to CUDA 13.2, the same as Tanny's env, without relying on GPU detection.
- **Scratch is purged.** If the env disappears, rerun this section.

---

## 3. Hand test on one GPU (also warms the caches)

This starts Inkling exactly as the fleet does (same cache folders and switches), asks it a question, and stops. The kernels it builds are cached in `$PSCRATCH/.cache/forge-vllm`, so the fleet's servers skip those builds.

**1. Reserve one 40 GB A100** (from a login node):

```bash
salloc -A amsc006_g -C "gpu&hbm40g" -q interactive -N 1 -G 1 -c 32 -t 00:45:00
```

**2. Start the server** (on the node `salloc` gives you):

```bash
E=$PSCRATCH/envs/vllm-inkling-env; C=$PSCRATCH/.cache/forge-vllm
export XDG_CACHE_HOME=$C/xdg VLLM_CACHE_ROOT=$C/vllm VLLM_CONFIG_ROOT=$C/vllm-config \
  HUMMING_CACHE_DIR=$C/humming/cache HUMMING_TMP_DIR=$C/humming/tmp FLASHINFER_WORKSPACE_BASE=$C/flashinfer \
  TRITON_CACHE_DIR=$C/triton TORCHINDUCTOR_CACHE_DIR=$C/inductor NUMBA_CACHE_DIR=$C/numba \
  CUDA_CACHE_PATH=$C/nv HF_HOME=$C/hf TVM_FFI_CACHE_DIR=$PSCRATCH/.cache/tvm-ffi \
  TVM_FFI_DISABLE_TORCH_C_DLPACK=1 VLLM_NO_USAGE_STATS=1 PATH=$E/bin:$PATH
unset PYTHONPATH
LOG=$PSCRATCH/inkling-test.log
$E/bin/python -m vllm.entrypoints.cli.main serve /global/cfs/cdirs/als/synaps/agentic/models/Inkling-2-Mini \
  --served-model-name inkling-2-mini --host 127.0.0.1 --port 8000 --tensor-parallel-size 1 \
  --max-model-len 32768 --max-num-seqs 8 --enable-auto-tool-choice \
  --tool-call-parser inkling --reasoning-parser inkling > $LOG 2>&1 &
PID=$!
```

**3. Wait until it's ready.** This prints the latest log line every 20 s and stops if the server dies:

```bash
until curl -s 127.0.0.1:8000/v1/models > /dev/null; do
  kill -0 $PID 2>/dev/null || { echo "server died:"; tail -20 $LOG; break; }
  sleep 20; echo "$(date +%T)  $(tail -n 1 $LOG | cut -c1-110)"
done
```

To watch from another terminal, use any login node (`tail -f $PSCRATCH/inkling-test.log`). To get a shell on the same node, use `srun --jobid=<job id> --overlap --pty bash`.

**4. Ask it something:**

```bash
curl -s 127.0.0.1:8000/v1/models | python3 -m json.tool | grep '"id"'
curl -s 127.0.0.1:8000/v1/chat/completions -H "Content-Type: application/json" \
  -d '{"model":"inkling-2-mini","messages":[{"role":"user","content":"In one sentence, what is GIWAXS?"}],"max_tokens":300}' \
  | python3 -c "import sys,json; m=json.load(sys.stdin)['choices'][0]['message']; print('ANSWER:', m.get('content'))"
```

**5. Check the startup stages and that the caches were written:**

```bash
grep -E "Model loading took|Graph capturing|Application startup" $LOG | cut -c1-140
grep -iE "flashinfer|compil|sampling" $LOG | cut -c1-140 | head
du -sh $PSCRATCH/.cache/forge-vllm/* 2>/dev/null
```

**6. Stop and free the GPU:**

```bash
kill $PID; exit
```

### Results (Dec 4, job 62641916, nid001148)

| Stage | Time |
|---|---|
| Server started | 16:51:33 |
| Weights loaded from CFS | 16:52:57: 18.24 GiB in **42.6 s** |
| FlashInfer `sampling` kernel built (first use) | from 16:53:58, several minutes |
| Graph capture | 16:57:11 (2 s) |
| **Ready** | **16:57:25, ~6 min after start** |
| Answer | *"GIWAXS is grazing-incidence wide-angle X-ray scattering, a technique for probing nanoscale crystallographic order, orientation, and strain in surfaces and thin films."* |

Caches written to `$PSCRATCH/.cache/forge-vllm`:

| Cache | Size |
|---|---|
| `flashinfer` | 6.2 MB |
| `humming` | 23 MB |
| `triton` | 57 MB (two kernels were built on the first request) |

Log lines that are normal:

- `JIT kernel warmup finished in 0.00s`;
- `Triton kernel JIT compilation during inference` (first request only);
- an **encoder cache for image embeddings**: Inkling-2-Mini also accepts images.

In the fleet run that followed, 16 servers loaded the same weights from CFS at once in 52–58 s each.

---

## 4. Code and config changes

### NERSC: shared code on the merged branch

```bash
cd /global/cfs/cdirs/als/synaps/agentic/forge
git fetch && git switch xchong/merge-tanny
git --no-pager log --oneline -1                                          # c423abb Merge …
grep -n "TVM_FFI_DISABLE_TORCH_C_DLPACK" src/forge/fanout/execution/models.py   # line 227
# new files must be readable by the group
find . -user $USER ! -group synaps -exec chgrp synaps {} +
find . -user $USER -type d -exec chmod g+rxs {} +
find . -user $USER -type f -exec chmod g+r {} +
```

Use `git --no-pager` (or `q` to leave the pager). Pressing Ctrl-Z in the pager leaves a stopped job.

### Mac: rebuild the gateway

The new profile field `constraint` (Slurm `--constraint=gpu&hbm40g`) has to be known to the gateway. Otherwise it rejects the whole `fleet_hpc.json`.

```bash
cd ~/Documents/3agentic_scattering/forge_nersc          # on xchong/merge-tanny
chmod -R a+rX src als_knowledge_agent packages pyproject.toml README.md
docker build --platform linux/amd64 -f deploy/fleet-worker/Dockerfile -t forge-fleet-worker:nersc .
docker rm -f fleet-viewer-api
docker run -d --name fleet-viewer-api --platform linux/amd64 -p 127.0.0.1:8002:8002 \
  -e FORGE_FLEET_RUNS_DIR=/work -e FORGE_NERSC_CONFIG=/work/_config/fleet_hpc.json \
  -e FORGE_FLEET_VIEWER_READ_ONLY=0 -e ADMIN_API_KEY=<your-admin-key> \
  -v "$HOME/forge-runs:/work" -v "$HOME/nersc-keys:/nersc:ro" \
  --user $(id -u):$(id -g) --entrypoint uvicorn forge-fleet-worker:nersc \
  forge.api.fleet_viewer_app:app --host 0.0.0.0 --port 8002
until curl -s http://127.0.0.1:8002/healthz; do sleep 10; done; echo
```

To reuse the admin key of a running container without typing it:

```bash
KEY=$(docker inspect fleet-viewer-api --format '{{range .Config.Env}}{{println .}}{{end}}' | sed -n 's/^ADMIN_API_KEY=//p')
```

Run this before `docker rm`, then pass `-e ADMIN_API_KEY="$KEY"`.

After a Mac restart:

```bash
open -a Docker
until docker info >/dev/null 2>&1; do sleep 5; done
docker start fleet-viewer-api
```

Then start the UI: `cd frontend && npm run dev`.

### Mac: Inkling profiles in `~/forge-runs/_config/fleet_hpc.json`

There are two profiles, both with `served_model` `inkling-2-mini`, `tool_parser` / `reasoning_parser` `inkling`, `max_model_len` 32768, `max_num_seqs` 8 and `constraint` `gpu&hbm40g`:

| | `pilot-inkling-1gpu` (Tanny's template) | `prod-inkling-4node-100` |
|---|---|---|
| Nodes × GPUs | 1 × 1 | 4 × 4 (16 servers) |
| Agents | 4 | 25 per node = 100 |
| QOS, wall time | shared, 60 min | premium, 180 min |
| CPUs per node | 32 | 128 |
| Host memory | 55 GB (32 for the server) | 200 GB (**24 GB per server**) |
| `ready_timeout_s` | 1800 | 3600 |

The 4-node profile is the gpt-oss `prod-4node-100` with the Inkling fields swapped in. 32 GB per server does not fit next to 25 agents × 4 GB in 200 GB, so it uses 24 GB. The Dec 4 run started all 16 servers with it and showed no out-of-memory errors; check its final logs before relying on it.

Backups: `fleet_hpc.json.before-inkling`, `fleet_hpc.json.before-inkling100`.

### Preflight (Mac)

```bash
curl -s -m 180 -X POST http://127.0.0.1:8002/api/fleet/targets/perlmutter/preflight \
  -H "X-API-Key: $KEY" -H "Content-Type: application/json" \
  -d '{"resource_profile":"prod-inkling-4node-100","n_agents":100,"model":"inkling-2-mini"}' | python3 -m json.tool
```

`"available": true` with `code_revision` `c423abb…` means:

- the key and account are accepted;
- all three paths exist;
- NERSC runs the merged code.

Then launch from the fleet UI: **LLM** inkling-2-mini, **Resources** prod-inkling-4node-100.

---

## 5. Problems hit, and fixes

| Problem | Cause | Fix |
|---|---|---|
| `tar` copy of the env stalled at 4.0 of 9.1 GB | ~13k small files read one at a time from a busy CFS | Build the env on scratch instead (§2) |
| `tar: …/__pycache__: Cannot open: Permission denied` | some `__pycache__` folders in the shared env aren't group-readable | Harmless: Python rebuilds `.pyc` on first import. Ask the owner to `chmod -R g+rX` |
| `pkill tar` didn't stop the copy | process waiting on a CFS read | `kill -9 <pid>`. A `<defunct>` (Z) leftover is harmless |
| `conda create` hung after "Solving environment: done" on a compute node | most likely conda's file locks: home/CFS on compute nodes don't support `flock` | Run `conda create` on a **login node** |
| Second `conda create` also hung | the first one was paused with **Ctrl-Z** and still held conda's lock | `kill -9 %1 %2`, then clean up. Stop with Ctrl-C, never Ctrl-Z |
| `cmd \| tail -n 30` looked stuck | `tail -n` prints nothing until the command ends | Run without the pipe to see live output |
| Pasting terminal output back into the shell | bash read each `user@node>` prompt as a `>` redirect | Harmless here ("Text file busy" protected the running python). Paste commands only |
| Gateway rejects the whole config | old Docker image doesn't know `constraint` | Rebuild the image (§4) |
| New files in the shared repo in group `xchong` | git creates files with your default group | `chgrp synaps` + `chmod g+rxs` on folders (§4) |
