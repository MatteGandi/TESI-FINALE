---
type: exercises
chapter: 08
topic: Models of various forms of batching (serial/process batching, setup batching, batch servers, move/transfer batching, multi-step lines)
priority: 2
description: Esercizi con soluzioni relativi al capitolo 8
---

# Models of Various Forms of Batching

This chapter studies how grouping jobs into batches affects cycle time, work-in-process and variability. Several distinct batching situations are covered: artificial (serial/process) batching where jobs are held and released in groups for no physical reason; setup/cleaning batching where a fixed operation (machine cleaning) must precede every batch; true batch servers that process `k` jobs at once and process only full batches; and move/transfer batching where parts are palletized only for transportation. The general lesson is that batching adds a batch-forming delay (waiting for the group to fill) and a within-batch waiting delay, so artificial batching only hurts, while batching that reduces a per-job overhead (setup, cleaning, transport) has an optimal batch size that trades off these competing effects.

**Notation:** `(I)` denotes an individual job, `(B)` denotes a batch, `k` is the batch size, `E[Ta]` the inter-arrival time, `E[Ts]` the process time, `E[R]` a setup/cleaning time, `ca²`/`cs²`/`cd²` the squared coefficients of variation of arrivals/service/departures, and `u` the utilization.

**Key formulas used throughout:**

- **Artificial / move batching cycle time** (process one at a time but held in groups): `CT = (k−1)/2·E[Ta] + ((ca² + cs²)/2)·(u/(1 − u))·E[Ts] + (k−1)/2·E[Ts] + E[Ts]`. The first term is the batch-forming wait; the third is the within-batch processing wait.
- **Batch with setup/cleaning per batch:** `E[Ts(B)] = E[R] + k·E[Ts(I)]`; `u = λ(I)·E[Ts(B)]/k`; `cs²(B) = (c²[R]·E[R]² + k·cs²(I)·E[Ts(I)]²)/E[Ts(B)]²`.
- **Batch server (process k at once, full batches only):** batch rate `λ(B) = λ(I)/k`; batch arrival SCV `ca²(B) = ca²(I)/k`; batch-forming delay `E[D] = (k−1)/2·E[Ta(I)]`; `u = λ(B)·E[Ts(B)]`.
- **Departure linking after a batch server:** batch `cd²(B) = (1 − u²)·ca²(B) + u²·cs²(B)`; un-batched individual `cd²(I) = k·cd²(B) + k − 1`, with mean individual inter-departure `E[Td(I)] = E[Td(B)]/k`.

---

## Exercise 1 – Artificial (Serial) Batching

A single workstation processes jobs one at a time. Jobs arrive at **1 per hour** with inter-arrival SCV **1.5**. The service-time mean is **0.75 hours** with SCV **2**. Company policy holds orders until there are `k` jobs, then releases the group. Since there is no physical reason for batching, what is the impact on cycle time for `k = 2, 3, 4, 5`?

### Solution

The cycle time uses the artificial-batching formula:

`CT = (k−1)/2·E[Ta(I)] + ((ca²(I) + cs²(I))/2)·(u/(1 − u))·E[Ts(I)] + (k−1)/2·E[Ts(I)] + E[Ts(I)]`

with `λ(I) = 1 job/h`, `E[Ta(I)] = 1 h`, `ca²(I) = 1.5`, `E[Ts(I)] = 0.75 h`, `cs²(I) = 2`, and `u = λ·E[Ts] = 0.75`. Only the batch-forming and within-batch terms depend on `k`; the queueing term is constant at `((1.5+2)/2)·(0.75/0.25)·0.75 = 3.9375 h`.

| Batch size k | CT [hours] |
|--------------|------------|
| 1            | 4.6875     |
| 2            | 5.5625     |
| 3            | 6.4375     |
| 4            | 7.3125     |
| 5            | 8.1875     |

Cycle time grows linearly with `k` (by 0.875 h per added unit). Because the batching is artificial, it produces only pure delay with no compensating benefit, so the best policy is `k = 1` (no batching).

---

## Exercise 2 – Batching with Machine Cleaning (Setup) per Batch

A factory processes a single job type serially. One single-machine workstation requires periodic cleaning, and no more than **9 jobs** can be processed between cleanings. Jobs are batched and the operator cleans the machine before processing each batch. Jobs arrive at **4 per hour** with inter-arrival SCV **1.5**. The individual service time is **0.15 hours** with SCV **0.75**. The cleaning takes **0.25 hours** with SCV **1.5**. Find the cycle time and the departure SCV for feasible batch sizes between 1 and 9.

### Solution

Problem data: `E[R] = 0.25 h`, `c²[R] = 1.5`, `E[Ts(I)] = 0.15 h`, `cs²(I) = 0.75`, `λ(I) = 4 jobs/h`, `ca²(I) = 1.5`, `E[Ta(I)] = 0.25 h`.

For each `k`, compute the batch service time `E[Ts(B)] = E[R] + k·E[Ts(I)]` and the utilization `u = λ(I)·E[Ts(B)]/k`. If `u < 1`, compute the batch service SCV `cs²(B) = (c²[R]·E[R]² + k·cs²(I)·E[Ts(I)]²)/E[Ts(B)]²`, then the cycle time:

`CT(I) = (k−1)/2·E[Ta(I)] + ((ca²(I)/k + cs²(B))/2)·(u/(1 − u))·E[Ts(B)] + (k+1)/2·E[Ts(I)] + E[R]`

and the individual departure SCV (with `k·ca²(B) = ca²(I)`):

`cd²(I) = k·ca²(B)·(1 − u²) + k·(1 − u)² − 1 + 2k(1 − u)(E[R] + E[Ts(I)])/E[Ta(B)] + k·(E[R]²(c²[R] + 1) + k·E[Ts(I)]²(cs²(I) + 1) + 2·E[R]·E[Ts(I)])/E[Ta(B)]²`

The results for all batch sizes 1–9 are:

| k | E[Ts(B)] [h] | u        | cs²(B)    | CT(I) [h] | cd²(I)   | Note            |
|---|--------------|----------|-----------|-----------|----------|-----------------|
| 1 | 0.40         | 1.600    | 0.6914063 | —         | —        | Utilization > 1 |
| 2 | 0.55         | 1.100    | 0.4214876 | —         | —        | Utilization > 1 |
| 3 | 0.70         | 0.933333 | 0.2946429 | 4.69375   | 1.283333 |                 |
| 4 | 0.85         | 0.850    | 0.2231834 | 2.440625  | 1.54125  |                 |
| 5 | 1.00         | 0.800    | 0.178125  | 2.15625   | 1.75     |                 |
| 6 | 1.15         | 0.766667 | 0.147448  | 2.150893  | 1.938333 | Minimum CT      |
| 7 | 1.30         | 0.742857 | 0.1253698 | 2.237798  | 2.116531 |                 |
| 8 | 1.45         | 0.725    | 0.108799  | 2.366335  | 2.289063 |                 |
| 9 | 1.60         | 0.711111 | 0.0959473 | 2.517147  | 2.458148 |                 |

Batch sizes 1 and 2 are infeasible because the utilization exceeds 1 (the cleaning overhead is spread over too few jobs). Among the feasible sizes, the cycle time first falls (more jobs amortize the cleaning) and then rises again (the batch-forming and within-batch waits grow), reaching its **minimum at k = 6** with CT ≈ 2.15 h. The departure SCV increases monotonically with the batch size.

---

## Exercise 3 – Batch Server of Capacity 4

A workstation has a batch server of capacity **4**. Jobs arrive individually at **6 jobs/hour** with inter-arrival SCV **ca²(I) = 3**. Only full batches are processed. The batch mean service time is **0.6 hours** with SCV **cs²(B) = 0.8**.

### Solution

Given: `k = 4`, `λ(I) = 6 jobs/h`, `ca²(I) = 3`, `E[Ts(B)] = 0.6 h`, `cs²(B) = 0.8`.

Derived quantities: batch forming rate `λ(B) = λ(I)/k = 1.5 batch/h`; batch arrival SCV `ca²(B) = ca²(I)/k = 0.75`; individual inter-arrival `E[Ta(I)] = 1/6 h`; batch-forming delay `E[D] = (k−1)/2·E[Ta(I)] = 0.25 h`; utilization `u = λ(B)·E[Ts(B)] = 0.9`.

**a) Cycle time including batch-forming time.** The queue cycle time is `CTq(B) = ((ca²(B) + cs²(B))/2)·(u/(1 − u))·E[Ts(B)] = ((0.75 + 0.8)/2)·(0.9/0.1)·0.6 = 4.185 h`. The total cycle time is:

`CT(B) = E[D] + CTq(B) + E[Ts(B)] = 0.25 + 4.185 + 0.6 = 5.035 h`

**b) Expected number of batches waiting.** `WIPq(B) = CTq(B)·λ(B) = 4.185 × 1.5 = 6.2775 batches`.

**c) Mean and SCV of batch inter-departure times.** `E[Td(B)] = 1/λ(B) = 2/3 h`; `cd²(B) = (1 − u²)·ca²(B) + u²·cs²(B) = (1 − 0.81)·0.75 + 0.81·0.8 = 0.7905`.

**d) Mean and SCV of individual inter-departure times** (batch broken into individual jobs on completion). `E[Td(I)] = E[Td(B)]/k = 1/6 h`; `cd²(I) = k·cd²(B) + k − 1 = 4·0.7905 + 3 = 6.162`.

Breaking the batch back into individual jobs sharply increases the departure variability (from 0.79 for batches to 6.16 for individual units), because the units leave in tight clusters.

---

## Exercise 4 – Move (Transfer) Batching for Transportation

A single workstation processes parts individually, but heavy parts are palletized into groups of `k` for ease of transportation. Each pallet of `k` items is released, processed at the machine, placed back on the pallet, and transported to shipping once full.

### Solution

**a) Cycle-time equation and the extra time due to batching.** Neglecting transportation time, the individual-part cycle time with move batching is:

`CT_batch = (k−1)/2·E[Ta] + ((ca² + cs²)/2)·(u/(1 − u))·E[Ts] + (k−1)/2·E[Ts] + E[Ts]`

Without batching:

`CT_no_batch = ((ca² + cs²)/2)·(u/(1 − u))·E[Ts] + E[Ts]`

The extra time an average item incurs from batching is the difference:

`CT_batch − CT_no_batch = (k−1)/2·E[Ta] + (k−1)/2·E[Ts] = (k − 1)·(E[Ta] + E[Ts])/2`

**b) Adding transportation time.** With an average time `t1` to move a pallet from the unloading dock to the workstation and `t2` from the machine to the next workstation (assuming no wait for a forklift):

`CT_batch = (k−1)/2·E[Ta] + t1 + ((ca² + cs²)/2)·(u/(1 − u))·E[Ts] + (k−1)/2·E[Ts] + E[Ts] + t2`
`CT_no_batch = t1 + ((ca² + cs²)/2)·(u/(1 − u))·E[Ts] + E[Ts] + t2`

The transport terms `t1` and `t2` appear in both expressions, so they cancel and the extra time is unchanged:

`CT_batch − CT_no_batch = (k−1)/2·E[Ta] + (k−1)/2·E[Ts] = (k − 1)·(E[Ta] + E[Ts])/2`

So the penalty of move batching is driven entirely by the batch size `k` and the inter-arrival and process times, independent of the transportation times.

---

## Exercise 5 – Two-Step Memory Module Line (Batch Break + Batch Server)

A small electronics company makes custom memory modules in two steps.
- **Soldering:** a manual station solders components onto the PCB, averaging **2 minutes** per module with SCV **0.9**. Jobs arrive in **batches of 25** at **1 batch per hour** (`ca²(B) = 0.3`), but only **one module can be processed at a time** (the arriving batch is broken into individual jobs).
- **Testing:** an automated station tests **6 modules simultaneously** (a batch server of size 6), averaging **3 minutes** with `cs²(B) = 0.5`.

Compute the line performance in terms of TH, CT, and WIP.

### Solution

This line combines two batching mechanisms: at soldering, the arriving batch of 25 is **broken** into individual jobs (the individual arrival rate and variability are recovered from the batch values), while at testing, individual modules are **re-grouped** into batches of 6 (a batch server with a batch-forming delay). The method follows the chapter formulas: convert the arriving batches into an individual job stream for soldering, compute that station's performance and its individual departure variability, then form batches of 6 for testing (batch rate, batch arrival SCV, batch-forming delay, batch utilization and VUT cycle time), and finally combine the stations with Little's law.

The individual arrival rate is `25 modules/batch × 1 batch/h = 25 modules/h`, which sets the throughput.

**Final results:**

| Measure | Value     |
|---------|-----------|
| TH      | 25 jobs/h |
| CT      | 1.3 h     |
| WIP     | 32.3 jobs |

The throughput of **25 jobs/h** equals the inflow rate, and the WIP is consistent with Little's law (`WIP = TH·CT = 25 × 1.3 ≈ 32.3 jobs`). Most of the cycle time comes from the batch-forming delay at the testing station, where modules must wait for a group of 6 to accumulate.

---

*End of document – Models of various forms of batching exercises (serial/process batching, setup batching, batch servers, move/transfer batching, multi-step lines).*
