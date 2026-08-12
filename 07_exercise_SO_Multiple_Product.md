---
type: exercises
chapter: 07
topic: Multiple-product factory models (combined workload, aggregated process time and variability, per-product cycle time, multi-product lines)
priority: 2
description: Esercizi con soluzioni relativi al capitolo 7
---

# Multiple Product Factory Models

This chapter analyses workstations and lines that process more than one type of product (job) at the same machine. The core idea is to aggregate the different products into a single equivalent stream at each workstation: combine their arrival rates, compute a workload-weighted mean process time, and combine their variabilities into an equivalent squared coefficient of variation. Once the aggregated parameters are known, the standard single-product queueing formulas (VUT) give the station performance, and the per-product cycle times are recovered with a dedicated formula. The chapter also extends to multi-station lines, where the aggregated departure variability of one station feeds the next.

**Key formulas used throughout** (index `i` = product type, `k` = workstation, `c` = number of parallel machines):

- **Workload of a workstation:** `WLk = Σ_i λ(i,k)·E[Ts(i,k)]`. With one machine the utilization is `u = WL`; with `c` machines `u = WL/c`.
- **Total arrival rate at a workstation:** `λk = Σ_i λ(i,k)`.
- **Aggregated mean process time:** `E[Ts(k)] = Σ_i (λ(i,k)/λk)·E[Ts(i,k)] = WLk/λk`.
- **Aggregated process SCV:** `Cs²(k) = ( Σ_i (λ(i,k)/λk)·E[Ts(i,k)]²·(1 + Cs²(i,k)) ) / ( Σ_i (λ(i,k)/λk)·E[Ts(i,k)] )² − 1`.
- **Aggregated arrival SCV (weighted average):** `Ca² = Σ_i (λi/λa)·Ci²`.
- **Queue cycle time (VUT):** single machine `CTq(G/G/1) = ((Ca² + Cs²)/2)·(u/(1 − u))·E[Ts]`; parallel machines `CTq(G/G/c) = ((Ca² + Cs²)/2)·(u^(√(2(c+1)) − 1)/(c(1 − u)))·E[Ts]`.
- **Station measures:** `CT = CTq + E[Ts]`; `TH = λk`; `WIP = λ·CT` (Little's law).
- **Per-product cycle time:** `CT^i = ( Σ_k λ(i,k)·(CTq(k) + E[Ts(i,k)]) ) / ( Σ_j γ(i,j) )`, where `γ(i,j)` is the external arrival of product `i`.
- **Departure SCV (for linking stations):** `Cd²(G/G/1) ≈ (1 − u²)·Ca² + u²·Cs²`.

---

## Exercise 1 – Two Products at One Machine (M/M/1)

Consider an M/M/1/∞ system with a mean arrival rate of **job A** of **λ = 5 jobs/hour** and a service rate of **10 jobs/hour**, and a mean arrival rate of **job B** of **λ = 2 jobs/hour**.
- What service rate must job B have so that the workload is **0.9**?
- Compute the system performance measures (WIP, CT, TH, u).

### Solution

**Required service time for job B.** Using the workload definition `WLk = Σ_i λ(i,k)·E[Ts(i,k)]`, the only unknown is `E[Ts(B)]`. Since job A contributes `λA·E[Ts(A)] = 5·(1/10) = 0.5`, job B must contribute `0.9 − 0.5 = 0.4`, so:

`E[Ts(B)] = 0.4 / 2 = 0.2 h` (i.e. a service rate of 5 jobs/hour for job B).

**Performance measures** (following the nine-step procedure: total arrival rate, total workload, aggregated process time, aggregated process SCV, aggregated arrival SCV, VUT cycle time, throughput, WIP, and per-product cycle times). Both products are exponential, so `Cs²(i) = 1` and `Ca²(i) = 1`.

| Measure                 | Symbol | Value     |
|-------------------------|--------|-----------|
| Aggregated process time | E[Ts]  | 0.129 h   |
| Aggregated process SCV  | Cs²    | 1.246914  |
| Aggregated arrival SCV  | Ca²    | 1         |
| Cycle time in queue     | CTq    | 1.300 h   |
| Total cycle time        | CT     | 1.429 h   |
| Throughput              | TH     | 7.000 jobs/h |
| Work in process         | WIP    | 10.000 jobs |

The total arrival rate is `λk = 5 + 2 = 7 jobs/h` (which is the throughput), the workload is `WL = 0.9` (which equals the utilization with one machine), and `WIP = λ·CT = 10` by Little's law.

**Per-product cycle times** (using `CT^i = CTq + E[Ts(i)]` for a single station):

| Product | CT      |
|---------|---------|
| Job A   | 1.400 h |
| Job B   | 1.500 h |
| Weighted total | 1.428571 h |

The weighted total, `(λA·CT_A + λB·CT_B)/(λA + λB) = (5·1.4 + 2·1.5)/7 = 1.4286 h`, matches the aggregated CT computed above.

---

## Exercise 2 – Two Products Requiring a Parallel Machine (M/M/2)

A production line consists of a single machine. **Jobs 1 (A)** arrive on average every **21 minutes** (exponential), with an effective production rate of **3 jobs/hour** (exponential processing). **Jobs B** arrive on average every **15 minutes** (exponential), with an effective production rate of **5 jobs/hour** (exponential processing). First check the capacity of the line; if it is not enough, add **1 identical parallel machine**. Then calculate WIP, TH, CT, CTq and WIPq.

### Solution

The arrival rates are `λA = 60/21 = 2.857 jobs/h` and `λB = 60/15 = 4 jobs/h`; the process times are `E[Ts(A)] = 1/3 = 0.333 h` and `E[Ts(B)] = 1/5 = 0.2 h`. The workload is `WL = 2.857·0.333 + 4·0.2 = 1.752`.

Because `WL > 1`, a single machine is overloaded, so a second identical parallel machine is added (`c = 2`). With two machines the utilization `u = WL/c = 0.876 < 1`, so the system is feasible. The procedure of Exercise 1 is followed, except that Step 6 uses the multi-server VUT formula `CTq(G/G/c)`.

| Measure                 | Symbol | Value          |
|-------------------------|--------|----------------|
| Total arrival rate (λA+λB) | λ   | 6.857 jobs/h   |
| Workload                | WL     | 1.752          |
| Utilization (WL/c)      | u      | 0.876          |
| Aggregated process time | E[Ts]  | 0.256 h        |
| Aggregated process SCV  | Cs²    | 1.132          |
| Aggregated arrival SCV  | Ca²    | 1.000          |
| Cycle time in queue     | CTq    | 0.908 h        |
| Total cycle time        | CT     | 1.164 h        |
| Throughput              | TH     | 6.857 jobs/h   |
| Work in process         | WIP    | 7.982 jobs     |

**Per-product cycle times:**

| Product | CT      |
|---------|---------|
| Job A   | 1.242 h |
| Job B   | 1.108 h |
| Weighted total | 1.164 h |

---

## Exercise 3 – Multi-Product Line of Three Workstations

Find the performance measures CT, WIP and throughput for a line of **three single-capacity workstations**. **Job A** arrives at **4 jobs/hour** and **job B** at **5 jobs/hour**, both with exponentially distributed inter-arrival times. The processing-time data for the two products at each workstation are:

| WS | E[Ts] Job A | Cs² Job A | E[Ts] Job B | Cs² Job B |
|----|-------------|-----------|-------------|-----------|
| 1  | 0.09        | 4         | 0.10        | 2         |
| 2  | 0.15        | 3         | 0.07        | 1         |
| 3  | 0.02        | 2         | 0.10        | 4         |

### Solution

The Exercise 1 procedure is repeated at each workstation. In addition, after computing each station's performance, its aggregated departure SCV `Cd²` is computed and used as the arrival SCV `Ca²` of the next station, via `Cd²(G/G/1) ≈ (1 − u²)·Ca² + u²·Cs²`. The total arrival rate at every station is `λ = 4 + 5 = 9 jobs/h`.

**Workstation 1 (M/G/1).** Arrival SCV is 1 (external, both products exponential).

| Measure | Value     |
|---------|-----------|
| λ       | 9.00      |
| WL = u  | 0.860     |
| E[Ts]   | 0.096 h   |
| Cs²     | 2.79665   |
| Ca²     | 1         |
| CTq     | 1.114 h   |
| CT      | 1.210 h   |
| TH      | 9.000     |
| WIP     | 10.889 jobs |
| Cd² (exiting) | 2.3288 |

**Workstation 2 (M/G/1).** Arrival SCV equals WS 1's departure SCV: `Ca² = 2.3288`.

| Measure | Value     |
|---------|-----------|
| λ       | 9.00      |
| WL = u  | 0.950     |
| E[Ts]   | 0.106 h   |
| Cs²     | 3.07867   |
| Ca²     | 2.3288    |
| CTq     | 5.422 h   |
| CT      | 5.528 h   |
| TH      | 9.000     |
| WIP     | 49.752 jobs |
| Cd² (exiting) | 3.00556 |

**Workstation 3 (M/G/1).** Arrival SCV equals WS 2's departure SCV: `Ca² = 3.00556`.

| Measure | Value     |
|---------|-----------|
| λ       | 9.00      |
| WL = u  | 0.580     |
| E[Ts]   | 0.064 h   |
| Cs²     | 5.81688   |
| Ca²     | 3.00556   |
| CTq     | 0.393 h   |
| CT      | 0.457 h   |
| TH      | 9.000     |
| WIP     | 4.113 jobs |
| Cd² (exiting) | 3.95129 |

**Total line.** Using Little's law on the whole line (`CT = total WIP / TH`, because not all products follow identical paths and times):

| Measure | Value      |
|---------|------------|
| WIP     | 64.754 jobs |
| TH      | 9.000 jobs/h |
| CT      | 7.195 h    |

Workstation 2 dominates the line: its very high utilization (0.95) combined with high inbound variability produces a 49.75-job WIP and a 5.53-hour cycle time, far larger than the other two stations.

---

## Exercise 4 – Furniture Workshop (Chairs and Tables)

A small furniture workshop produces chairs and tables through three phases:
1. **Wood preparation and cutting** — single-machine workstation. Natural process time **10 min (cs² = 0.8)** for chairs and **15 min (cs² = 1.1)** for tables.
2. **Staining and finishing** — single-machine workstation. **7 min (cs² = 1.4)** for chairs and **20 min (cs² = 1.2)** for tables.
3. **Assembly** — double-machine workstation (`c = 2`). Processing time follows a Poisson distribution (so service is exponential, cs² = 1), with a mean of **15 min** for chairs and **25 min** for tables.

The arrival rate is **4 chairs/hour (ca² = 1.2)** and **1 table/hour (ca² = 0.5)**. Compute the line's TH, WIP and CT.

### Solution

The method is the multi-product, multi-station procedure of Exercises 1–3: at each of the three workstations, aggregate the two products (chairs and tables) into one equivalent stream — combine the arrival rates, compute the workload-weighted mean process time and the aggregated process SCV, take the weighted-average arrival SCV — then apply the VUT formula (using the parallel-machine version at the assembly station, where `c = 2`), and link the aggregated departure SCV of each station to the arrival SCV of the next. The line totals come from summing WIP across stations and applying Little's law.

**Final results:**

| Measure | Value     |
|---------|-----------|
| TH      | 5 jobs/h  |
| WIP     | 20.0 jobs |
| CT      | 4.0 h     |

The throughput of **5 jobs/h** equals the total arrival rate (4 chairs + 1 table per hour), and the cycle time is consistent with Little's law (`CT = WIP/TH = 20/5 = 4 h`). The assembly phase needs two machines because, with mean service times of 15 and 25 minutes, a single machine could not keep utilization below 1 at this product mix.

---

*End of document – Multiple Product Factory Models exercises (combined workload, aggregated process time and variability, per-product cycle time, multi-product lines).*
