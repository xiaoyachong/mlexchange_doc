# Results and verification: what a fleet's outcomes mean

Author: Xiaoya Chong · Date: 2026-12-15 (Pacific) · Status: **reference, for `xchong/retry-tail` (v5 code)**

How FORGE decides that a frame is done, what each outcome label means, and how to read one frame's result in the UI. Numbers are from the 1,000-agent runs on `exp1_2000` (docs 07 and 09).

Related docs:

- [`07-inkling-1000agent-v2-v3-v5-timing.md`](07-inkling-1000agent-v2-v3-v5-timing.md) §6: the retry logic in detail.
- [`09-muse-1000agent-exp1-2000-run.md`](09-muse-1000agent-exp1-2000-run.md) §6: Inkling and Muse outcomes side by side.
- [`14-how-to-run-a-fleet.md`](14-how-to-run-a-fleet.md): running a fleet.

Code: `src/forge/fanout/verify.py`, `records.py`, `src/forge/agents/diligence/levels.py`.

---

## 1. From answer to verdict

Schema validation alone is not enough: on the first fleet run (Nov 2026) agents that followed a 5-step script passed it on every frame while missing most of the strong peaks. So every valid answer goes to a **critic**.

```
agent submits an answer
        │
        ▼
critic: numerical checks against independent detectors + checklist of analysis steps
        │
   done? ── yes ──► accepted (verified)
        │ no
        ▼
critic rounds left? ── yes ──► sent back with what is missing and how to fix it; the agent continues
        │ no
        ▼
kept as low diligence (answered, but not done)

If the turn ends on a refused answer (model stopped, step cap, deadline):
  attempts left?  ── yes ──► retry the frame, with the critic's "how to fix" in the task
                  ── no  ──► last attempt: keep the best refused answer as low diligence;
                             no answer at all: rule-based fallback answer, or "gave up"
At 99.5% of the run answered (tail cutoff): open frames close at once, the same way.
```

The critic is deterministic code (detectors computed once per frame), plus a **model judge** on hard cases at higher levels.

---

## 2. Diligence levels

Chosen at launch (UI: *diligence*). **The 1,000-agent runs used level 4, with 3 attempts per frame.**

| Level | Numerical checks | Checklist steps that must be covered | Critic rounds | Model judge | Attempts × | Steps/time × |
|---|---|---|---|---|---|---|
| 0 | none | none | 0 | never | 1 | 1 |
| 1 | sanity | none | 0 | never | 1 | 1 |
| 2 | sanity + coverage | required | 1 | never | 2 | 1.25 |
| 3 (default) | all (+ consistency) | required + recommended | 2 | hard cases | 3 | 1.5 |
| **4** | **all** | **all** | **3** | **hard cases + every answer about to be kept as low diligence** | **3** | **2** |
| 5 | all | all | 5 | always, and "what else could be done?" | 4 | 3 |

*Attempts ×* scales the configured `max_attempts` relative to level 3, so `max_attempts: 3` means 3 attempts at levels 3–4 and 4 at level 5.

---

## 3. The labels

### Per frame: how well it was checked

| Label | Meaning | Counts as answered? |
|---|---|---|
| **verified** | the critic accepted it under the current policy: every required check group ran, no unresolved step, no errors, evidence recorded | yes |
| **low diligence** | an answer kept although the critic did not call it done (rounds or attempts used up, or closed at the tail cutoff) | yes |
| **verification unavailable** | the critic could not run (for example a detector failed) | yes |
| **unverified** | answered with no current-policy review (old records, level 0) | yes |
| **gave up** | no answer after the last attempt | **no** |

### Per answer: how well the lattice fits (`fit_quality`)

Part of the answer itself. In the rule-based baseline it is set by how many film peaks the chosen cell explains: **good** = substrate found and every peak explained; **fair** = at least 75% explained; **poor** = less. It describes the **fit**, not whether the answer was checked: a *poor* fit can be *verified* (the agent honestly reports that few peaks index).

### Per attempt (KPIs and retry analysis)

| Class | Meaning |
|---|---|
| `accepted` | the critic kept it as done |
| `low_diligence` | kept although not done |
| `fallback` | the rule baseline's answer, used when the agent produced none on the last attempt |
| `rejected` | a valid answer the critic refused; the frame is retried |
| `no_record` | the turn ended with no submission |
| `timeout` | the frame budget ran out (hard deadline: budget + 60 s) |
| `connection` | the model server was unreachable |
| `other_failure` | anything else (step cap, an exception) |

### Per run

| Verdict (coordinator) | UI | Meaning |
|---|---|---|
| `complete` / `complete (N low diligence)` | *Finished* | every frame answered |
| `incomplete: N frames gave up` | *Finished with gaps* | some frames have no answer |
| any frame **failed** | *Failed* | a frame ended without a valid record |

If the coordinator never wrote a final phase (for example the job was stopped), the gateway shows *Finished with gaps*.

---

## 4. Reading one frame in the UI

Frames → click a frame. Top to bottom:

**The q-space heatmap** (q_xy vs q_z, colour = log10(1+I), plasma):

| Overlay | Means |
|---|---|
| dashed slate circles | substrate rings |
| **cyan** solid circles | film rings (peaks with no orientation) |
| **cyan** markers | film peaks with a (q_xy, q_z) position (spots, arcs) |
| grey open ✕ / grey dotted circles | features the critic's detectors found that the answer **left out** |

(Cyan since commit `887626f`; before that the film overlays were plasma orange and disappeared into the data.)

**Headline:** the fitted lattice, e.g. `lamellar, d = 0.6331 nm, p_chance 0.025`. `p_chance` is the probability that a lattice this good would match random peaks: smaller is stronger.

**Peak lists:** substrate rings, then film peaks as `q · χ · texture` (arc, ring, spot).

**I(q):** the azimuthally integrated profile, log scale. Vertical lines mark the substrate rings (slate) and the film peaks in the answer (orange-red). Every strong peak should have a line; a strong peak without one is a likely miss.

**Agent line and note:** which agent, how many tool calls, seconds, and the agent's own summary.

**Numerical checks:**

| Field | Read it as |
|---|---|
| Steps: 7/7 completed · 1 not applicable · 0 unresolved | the checklist of analysis steps; *unresolved* must be 0 for verified |
| Numerical groups: 5/5 required groups executed | each required check group ran |
| Checks | the checks that ran (substrate, units, evidence, statistics, coverage of top/strong/2D peaks, fit quality) |
| Validators | the code that ran them, with its policy version |
| Evidence: `tool_calls:N` | which tool calls back each claim |
| Policy, Input context | the policy version and a hash of the frame's input, so the result can be traced |
| Critic (level N): accepted / accepted after K refusals | the critic's final decision |

---

## 5. Measured on `exp1_2000` (2,000 frames, 1,000 agents, level 4)

| | Inkling-2-Mini (v5) | Muse Glimmer 30B |
|---|---|---|
| **Verified** | 1,741 (87%) | **1,764 (88%)** |
| Low diligence | 155 | 218 |
| Verification unavailable | 102 | 18 |
| Gave up | 2 | 0 |
| Fit quality: good / fair / poor | 130 / 1,625 / 243 | 160 / 1,504 / 336 |
| First attempts failed | 2.4% | 5.1% |
| Verdict | incomplete: 2 frames gave up | complete (218 low diligence) |

The two models gave the same texture on 52.5% of frames, the same fit quality on 73.8%, and the same indexing on 58.1% (doc 09 §6).

---

## 6. What "verified" does and does not mean

- **It means** the answer passed the checks that ran: the strong peaks the independent detectors found are accounted for, the units and substrate are right, the statistics hold, and each claim points to a tool call.
- **It does not mean the answer is correct.** `exp1` has no ground truth. The checks catch omissions and inconsistencies, not a wrong but self-consistent interpretation.
- **To measure correctness**, label a set of frames by hand (the gold-label routes in `fleet_gold_routes.py`) and score runs against them. That is the next step before quoting accuracy.
