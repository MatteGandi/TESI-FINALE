---
type: exercises
chapter: additional
topic: Course recap / additional exercises (lines with breakdowns, networks with splits/merges and loops, multi-product networks, full formulary)
priority: 2
description: Esercizi aggiuntivi con soluzioni (ripasso del corso)
---

# Course Recap Exercises

This chapter is a comprehensive review that combines all the methods seen in the course: effective process time under machine breakdowns, line analysis with variability linking between stations, networks with splitting and merging of flows, networks containing loops (feedback), parallel machines when utilization exceeds 1, and multi-product networks. A complete formulary is collected at the end.

The general per-station procedure, reused in every exercise, is: (1) find the station arrival rate from the network flow balance; (2) if the machine fails, replace the natural process time and SCV by the effective ones; (3) compute utilization and add parallel machines if it exceeds 1; (4) get the arrival SCV from the upstream departure SCV (linking); (5) apply the VUT formula for `CTq`, then `CT = CTq + E[Ts]`; (6) get WIP and WIPq with Little's law; (7) compute the station departure SCV for the next station; finally, sum WIP over stations and get the line cycle time from Little's law.

---

## Exercise 1 – Three-Station Line with Breakdowns at WS 1

A line has **3 single-capacity workstations**. Jobs arrive at **2 jobs/hour**, exponentially distributed. WS 1 fails on average every **2 hours** and has a recovery time of **30 min** with a coefficient of variation of **1.4**. The processing data are below. Find CT, WIP and TH (round to two decimals).

| WS | E[Ts(i)] | Cs²(i) |
|----|----------|--------|
| 1  | 0.30     | 2      |
| 2  | 0.45     | 1      |
| 3  | 0.35     | 0.5    |

### Solution

**WS 1 (with breakdowns).** Data: `λ = 2`, `ca² = 1`, `E[R] = 0.5 h`, `c²[R] = 1.4`, `E[F] = 2 h`.

`a = E[F]/(E[F] + E[R]) = 2/2.5 = 0.8`
`E[Te] = E[Ts]/a = 0.30/0.8 = 0.375 ≈ 0.38 h`
`ce² = cs² + (1 + c²[R])·a·(1 − a)·E[R]/E[Ts] = 2 + (1 + 1.4)·0.8·0.2·0.5/0.3 = 2.64`
`u = λ·E[Te] = 2·0.38 = 0.76`

| Measure | Value |
|---------|-------|
| CTq(1)  | 2.19 h |
| CT(1)   | 2.57 h |
| WIPq(1) | 4.38 jobs |
| WIP(1)  | 5.14 jobs |
| cd²(1)  | 1.95 |

(With `cd²(1) = (1 − u²)·ca² + u²·ce² = (1 − 0.76²)·1 + 0.76²·2.64 = 1.95`.)

**WS 2.** `λ = 2`, `ca²(2) = cd²(1) = 1.95`, `cs² = 1`, `u = 2·0.45 = 0.9`.

| Measure | Value |
|---------|-------|
| CTq(2)  | 5.97 h |
| CT(2)   | 6.42 h |
| WIPq(2) | 11.94 jobs |
| WIP(2)  | 12.84 jobs |
| cd²(2)  | 1.18 |

**WS 3.** `λ = 2`, `ca²(3) = cd²(2) = 1.18`, `cs² = 0.5`, `u = 2·0.35 = 0.7`.

| Measure | Value |
|---------|-------|
| CTq(3)  | 0.69 h |
| CT(3)   | 1.04 h |
| WIPq(3) | 1.38 jobs |
| WIP(3)  | 2.08 jobs |

**Line totals.**

`CT = CT(1) + CT(2) + CT(3) = 2.57 + 6.42 + 1.04 = 10.03 h`
`WIP = 5.14 + 12.84 + 2.08 = 20.06 jobs`
`TH = 2 jobs/hour`

WS 2 is the most congested station (u = 0.9), and most of the line's cycle time and WIP accumulate there.

---

## Exercise 2 – Sequential Network with Splits, Merges and Breakdowns

A sequential network (no loops) receives **6 jobs/hour** with arrival SCV **1.5**. WS 1 fails on average every **4 hours** with a recovery time of **18 min** (SCV 1.4). For each workstation, use the minimum number of parallel machines that keeps utilization below 1. Compute CT, CTq, WIP and WIPq at each station.

**Network structure.** External 6 j/h enters **WS 1**. WS 1 splits **1/3 → WS 2** and **2/3 → WS 3**. WS 2 sends all of its output to **WS 4**. WS 3 splits **1/2 → WS 4** and **1/2 → WS 5**. WS 4 sends all of its output to **WS 5**. WS 5 is the last station and its output exits the line.

**Processing data:**

| WS | E[Ts(i)] | Cs²(i) |
|----|----------|--------|
| 1  | 0.10     | 1      |
| 2  | 0.40     | 2.2    |
| 3  | 0.15     | 1.5    |
| 4  | 0.23     | 1.2    |
| 5  | 0.30     | 2      |

### Solution

Since the network is sequential, each station is evaluated in turn.

**WS 1 (with breakdowns).** `E[Ts] = 0.1`, `cs² = 1`, `E[R] = 0.3 h`, `c²[R] = 1.4`, `E[F] = 4 h`, `λ1 = 6`, `ca² = 1.5`.

`A = 4/4.3 ≈ 0.930233`; `E[Te] = 0.1/0.930233 ≈ 0.1075 h`; `ce² = 1 + (1 + 1.4)·0.930233·(1 − 0.930233)·0.3/0.1 ≈ 1.46728`; `u = 0.1075·6 = 0.645` (single machine sufficient).

| Measure | Value     |
|---------|-----------|
| CTq     | 0.28978 h |
| CT      | 0.39728 h |
| WIPq    | 1.73868 jobs |
| WIP     | 2.38368 jobs |
| cd²(1)  | 1.486388 |

**WS 2.** `p(1,2) = 1/3`, `λ2 = (1/3)·6 = 2`, `E[Ts] = 0.4`, `cs² = 2.2`, `u = 2·0.4 = 0.8` (single machine). Arrival SCV from splitting: `ca²(2) = (λ1/λ2)·p(1,2)·(p(1,2)·cd²(1) + 1 − p(1,2)) = 1.16129`.

| Measure | Value      |
|---------|------------|
| CTq     | 2.689703 h |
| CT      | 3.089703 h |
| WIPq    | 5.379407 jobs |
| WIP     | 6.179407 jobs |
| cd²(2)  | 1.826367 |

**WS 3.** `p(1,3) = 2/3`, `λ3 = (2/3)·6 = 4`, `E[Ts] = 0.15`, `cs² = 1.5`, `u = 4·0.15 = 0.6` (single machine). `ca²(3) = (λ1/λ3)·p(1,3)·(p(1,3)·cd²(1) + 1 − p(1,3)) = 1.324258`.

| Measure | Value      |
|---------|------------|
| CTq     | 0.317729 h |
| CT      | 0.467729 h |
| WIPq    | 1.270916 jobs |
| WIP     | 1.870916 jobs |
| cd²(3)  | 1.387525 |

**WS 4.** `p(2,4) = 1`, `p(3,4) = 0.5`, `λ4 = 1·2 + 0.5·4 = 4`, `E[Ts] = 0.23`, `cs² = 1.2`, `u = 4·0.23 = 0.92` (single machine). The arrival SCV merges the two inbound flows: `ca²(4) = (λ2/λ4)·p(2,4)·(p(2,4)·cd²(2) + 1 − p(2,4)) + (λ3/λ4)·p(3,4)·(p(3,4)·cd²(3) + 1 − p(3,4)) = 1.510065`.

| Measure | Value      |
|---------|------------|
| CTq     | 3.58406 h  |
| CT      | 3.81406 h  |
| WIPq    | 14.33624 jobs |
| WIP     | 15.25624 jobs |
| cd²(4)  | 1.247626 |

**WS 5 (needs parallel machines).** `p(3,5) = 0.5`, `p(4,5) = 1`, `λ5 = 0.5·4 + 1·4 = 6`, `E[Ts] = 0.30`, `cs² = 2`. With one machine `u = 6·0.30 = 1.8 > 1`, so **2 parallel machines** are required, giving `u = 6·0.30/2 = 0.9`. The merged arrival SCV is `ca²(5) = (λ3/λ5)·p(3,5)·(p(3,5)·cd²(3) + 1 − p(3,5)) + (λ4/λ5)·p(4,5)·(p(4,5)·cd²(4) + 1 − p(4,5)) = 1.229672`. The queue cycle time uses the parallel-machine VUT formula `CTq(G/G/c) = ((cs² + ca²)/2)·(u^(√(2c+2) − 1)/(c(1 − u)))·E[Ts]`.

| Measure | Value      |
|---------|------------|
| CTq     | 2.097192 h |
| CT      | 2.397192 h |
| WIPq    | 12.47515 jobs |
| WIP     | 14.27515 jobs |

**Line totals.** The line WIP is the sum of the station WIPs, and the cycle time follows from Little's law with the throughput of the last station (`TH = 6 jobs/h`):

`WIP = 2.38368 + 6.179407 + 1.870916 + 15.25624 + 14.27515 = 39.9654 jobs`
`CT = WIP/TH = 39.9654/6 = 6.660899 h`

WS 4 and WS 5 dominate the line, because their utilizations are highest (0.92 and 0.90) — the latter even after doubling the machines.

---

## Exercise 3 – Network with a Loop: Utilizations and Arrival SCVs

Consider a single-server network with a feedback loop. For each workstation, compute the utilization and the arrival SCV.

**Network structure.** External **5 j/h** enters **WS 1**. WS 1 splits **1/3 → WS 2** and **2/3 → WS 3**. WS 2 sends all of its output to **WS 4**. WS 3 splits **1/2 → WS 4** and **1/2 → back to WS 1** (the loop). WS 4 is the last station.

**Processing data:**

| WS | E[Ts(i)] | Cs²(i) |
|----|----------|--------|
| 1  | 0.09     | 1.2    |
| 2  | 0.35     | 1.4    |
| 3  | 0.15     | 2      |
| 4  | 0.18     | 1.8    |

### Solution

**Flow rates.** The balance equations are `λ1 = 5 + 0.5·λ3`, `λ2 = (1/3)·λ1`, `λ3 = (2/3)·λ1`, `λ4 = λ2 + (1/2)·λ3`. In matrix form `A·λ = b` with

```
[ 1     0   -0.5   0 ] [λ1]   [5]
[ -1/3  1    0     0 ] [λ2] = [0]
[ -2/3  0    1     0 ] [λ3]   [0]
[ 0    -1   -0.5   1 ] [λ4]   [0]
```

the solution is `λ = A⁻¹·b`. Solving (e.g. by substitution: `λ3 = 5` from `−(2/3)(5 + 0.5λ3) + λ3 = 0`):

| Flow | Value |
|------|-------|
| λ1   | 7.5   |
| λ2   | 2.5   |
| λ3   | 5     |
| λ4   | 5     |

**Utilizations** (`u_i = λ_i·E[Ts(i)]`):

| WS | u     |
|----|-------|
| 1  | 0.675 |
| 2  | 0.875 |
| 3  | 0.75  |
| 4  | 0.9   |

**Arrival SCVs.** The general equation `Ca²(i) = (γi/λi)·Ca²(0,i) + Σ_k (λk/λi)·p(k,i)·(p(k,i)·Cd²(k) + 1 − p(k,i))` with `Cd²(k) = (1 − u²)·Ca² + u²·Cs²` cannot be applied directly because of the loop between WS 1 and WS 3. Instead, the `Cd²` expressions are substituted into the `Ca²` formulas, producing a small linear system. Reducing it to the two coupled unknowns:

`Ca²(1) = 1.0208 + 0.07292·Ca²(3)`
`Ca²(3) = 0.6978 + 0.3629·Ca²(1)`

Solving gives `Ca²(1) = 1.1008` and `Ca²(3) = 1.0973`. The remaining SCVs then follow:

| WS | Ca²(i)   |
|----|----------|
| 1  | 1.1008   |
| 2  | 1.048675 |
| 3  | 1.0973   |
| 4  | 1.310102 |

The loop forces WS 1 and WS 3 to be solved simultaneously, exactly as the flow rates were.

---

## Exercise 4 – Multi-Product Network (Products A and B)

A single-server network has 3 workstations and 2 products. On average each hour there are **5 A jobs** (arrival SCV 0.6) and **4 B jobs** (arrival SCV 1.7). After WS 1, **100% of A and 30% of B go to WS 2**; **70% of B from WS 1 and 100% of the output of WS 2 go to WS 3**. Compute the line TH, CT and WIP.

**Processing data (minutes):**

| WS | E[Ts] A | E[Ts] B | Cs² A | Cs² B |
|----|---------|---------|-------|-------|
| 1  | 2       | 7       | 0.9   | 1.1   |
| 2  | 7       | 15      | 1.2   | 0.8   |
| 3  | 10      | 1       | 1     | 1     |

### Solution

This exercise combines the multi-product aggregation (Chapter 7) with network splitting and merging (Chapter 6). The flow of the two products is:
- **WS 1:** all A (5/h) and all B (4/h) → 9 jobs/h.
- **WS 2:** all A (5/h) plus 30% of B (1.2/h) → 6.2 jobs/h.
- **WS 3:** 70% of B from WS 1 (2.8/h) plus all of WS 2's output (6.2/h) → 9 jobs/h.

At each workstation the two products are aggregated into one equivalent stream (combined arrival rate, workload-weighted mean process time, aggregated process SCV, weighted-average arrival SCV), the VUT formula gives the station performance, the variability is linked to the next station, and the line is closed with Little's law.

**Final results:**

| Measure | Value      |
|---------|------------|
| TH      | 9 jobs/h   |
| CT      | 4.13 h     |
| WIP     | 37.16 jobs |

The throughput of **9 jobs/h** equals the total external input (5 A + 4 B), and the WIP is consistent with Little's law (`WIP = TH·CT = 9 × 4.13 ≈ 37.16 jobs`).

---

## Formulary

The course formulary collects the key relationships used across all chapters.

**Queue cycle time, parallel machines (VUT):**
`CTq(G/G/c) ≈ ((Ca² + Cs²)/2)·(u^(√(2c+2) − 1)/(c(1 − u)))·E[Ts]`

**Departure SCV, parallel machines:**
`Cd²(G/G/c) ≈ (1 − u²)·Ca² + u²·(Cs² + √c − 1)/√c` (for `c = 1` this reduces to `(1 − u²)·Ca² + u²·Cs²`)

**Merging flows:**
`λa = Σ λi = Σ 1/E[Ti]` and `Ca² = Σ (λi/λa)·Ci²`

**Splitting a flow (probability p):**
`E[Ta] = E[Td]/p` and `Ca² = p·Cd² + 1 − p`

**Network arrival SCV at station j:**
`Ca²(j) = (γj/λj)·Ca²(0,j) + Σ_k (λk·p(k,j)/λj)·(p(k,j)·Cd²(k) + 1 − p(k,j))`

**Effective process time and SCV under breakdowns (availability a):**
`Ce² = C²[Te] = Cs² + (1 + C²[R1])·a·(1 − a)·E[R1]/E[Ts]`, with `E[Te] = E[Ts]/a`

**Multi-product aggregated process time:**
`E[Ts(k)] = Σ_i (λ(i,k)/λk)·E[Ts(i,k)] = WLk/λk`

**Multi-product aggregated process SCV:**
`Cs²(k) = ( Σ_i (λ(i,k)/λk)·E[Ts(i,k)]²·(1 + Cs²(i,k)) ) / ( Σ_i (λ(i,k)/λk)·E[Ts(i,k)] )² − 1`

**Batch-server cycle time (batch forming + service + queue):**
`CTs = (k − 1)/2·E[Ta(I)] + E[Ts(B)] + ((C²[Ta(B)] + C²[Ts(B)])/2)·(u(B)/(1 − u(B)))·E[Ts(B)]`

---

*End of document – Course recap exercises (lines with breakdowns, networks with splits/merges and loops, multi-product networks, full formulary).*
