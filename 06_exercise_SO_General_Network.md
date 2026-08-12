---
type: exercises
chapter: 06
topic: General networks (merging and splitting flows, network flow-rate balance, variability propagation, throughput vs arrival rate)
priority: 2
description: Esercizi con soluzioni relativi al capitolo 6
---

# General Network Analysis

This chapter analyses networks of workstations where material flows merge and split, possibly with feedback (rework) and external inputs at several points. The goals are to compute the mean flow rate (arrival rate) reaching each workstation, to propagate the variability (squared coefficient of variation) through merges and splits, and to obtain the network performance measures throughput, cycle time and work-in-process. A central conceptual point is the distinction between the throughput of the line and the arrival rate.

**Key formulas used throughout:**

- **Merging** several incoming flows into one: total rate `λa = Σ λi = Σ 1/E[Ti]`; combined variability `Ca² = Σ (λi/λa)·Ci²`.
- **Splitting** one flow into branches with routing probability `p`: branch rate `λa = p·λd` (equivalently `E[Ta] = E[Td]/p`); branch variability `Ca² = p·Cd² + 1 − p`. Here `λd` and `Cd²` are the departure rate and departure SCV of the upstream station.
- **General network arrival SCV at station j**: `Ca²(j) = (γj/λj)·Ca²(0,j) + Σ_k (λk·p(k,j)/λj)·( p(k,j)·Cd²(k) + 1 − p(k,j) )`, where `γj` is the external arrival to `j`, `λj` is the total arrival to `j`, `k` indexes the upstream stations feeding `j`, and `p(k,j)` is the routing probability from `k` to `j`.
- **Departure SCV** of a single station: `Cd²(G/G/1) ≈ (1 − u²)·Ca² + u²·Cs²`.
- **Queue cycle time (VUT)**: `CTq(G/G/1) = ((Ca² + Cs²)/2)·(u/(1 − u))·E[Ts]`; then `CT = CTq + E[Ts]` and `WIP = λ·CT`.
- **Breakdown correction**: effective process time `E[Te] = E[Ts]/a`; effective SCV `Ce² = Cs² + (1 + C²[R1])·a·(1 − a)·(E[R1]/E[Ts])`, where `a` is availability.

---

## Exercise 1 – Merging and Splitting Branches

Solve the merging-branch problem and the splitting-branch problem.

**Merging data (three branches to combine):**

| Branch | λ [job/hour] | C² |
|--------|--------------|-----|
| 1      | 0.5          | 1.20 |
| 2      | 2            | 1.95 |
| 3      | 1            | 2.01 |

**Splitting data:** A workstation (WS 5) has a departure rate `λ = 10` and departure SCV `Cd² = 2`. Its output is split to three downstream stations: WS 6 with routing probability `p = 0.7`, WS 7 with `p = 0.1`, and WS 8 with `p = 0.2`.

### Solution

**Merging.** Using `λa = Σ λi` and `Ca² = Σ (λi/λa)·Ci²`:

`λa = 0.5 + 2 + 1 = 3.5 job/hour`
`Ca² = (0.5/3.5)·1.20 + (2/3.5)·1.95 + (1/3.5)·2.01 = 1.86`

So the merged flow has rate **3.5 job/hour** and SCV **1.86**.

**Splitting.** Here `λd = 10` and `Cd² = 2` are the exiting rate and SCV of WS 5. Applying `λa = p·λd` and `Ca² = p·Cd² + 1 − p` to each branch:

| Branch | p   | λa = p·λd | Ca² = p·Cd² + 1 − p |
|--------|-----|-----------|---------------------|
| 5 → 6  | 0.7 | 7         | 1.7                 |
| 5 → 7  | 0.1 | 1         | 1.1                 |
| 5 → 8  | 0.2 | 2         | 1.2                 |

The branch rates sum back to the original 10 (7 + 1 + 2), and each branch is less variable than the parent only in proportion to its routing probability.

---

## Exercise 2 – Network Flow Rates with Feedback

Obtain the mean flow rates for the network (Fig. 5.10), and find the final throughput of the line.

### Solution

**Description of the network (Fig. 5.10).** Three workstations (1, 2, 3) are connected with feedback loops, and external jobs enter at two points:
- An external flow of **10** enters **WS 1**. WS 1 routes **3/4** of its output to WS 2 and **1/4** to WS 3.
- An external flow of **2** enters **WS 2**. WS 2 routes **1/3** of its output back to WS 1 and **2/3** to WS 3.
- WS 3 routes **4/5** of its output out of the system (exit) and **1/5** back to WS 1.

**Flow-balance equations.** For each station, the total arrival rate equals the sum of all entering flows (external plus internal):

- `λa1 = 10 + (1/5)·λa3 + (1/3)·λa2`
- `λa2 = 2 + (3/4)·λa1`
- `λa3 = (1/4)·λa1 + (2/3)·λa2`

**Solving the system.** Writing the equations in matrix form `A·λ = b`, the coefficient matrix and right-hand side are:

```
[ 1       -0.33333  -0.2 ] [λa1]   [10]
[ -0.75    1         0   ] [λa2] = [ 2]
[ -0.25   -0.66667   1   ] [λa3]   [ 0]
```

Inverting `A` and multiplying by `b` gives the solution:

| Flow | Value |
|------|-------|
| λa1  | 18.22 |
| λa2  | 15.67 |
| λa3  | 15.00 |

**Final throughput.** The final throughput of the system is **12**, the sum of the total external flow entering the line (10 + 2). The much larger internal flow rates (18.22, 15.67, 15.00) are caused by the feedback loops, which make jobs recirculate through the stations several times before they finally exit.

### Note – When is throughput different from λ?

Usually the throughput (TH) of the line equals the arrival rate `λ`, but there are exceptions:

- **Overloaded line (u > 1).** When the processing rate `μ` is lower than the arrival rate so that utilization exceeds 1, the capacity of the line is insufficient and the system "explodes". The remedy is to accept fewer jobs, so the effective arrival rate `λe` becomes smaller than `λ` and the throughput equals `λe`. Alternatively, adding a parallel machine at the bottleneck workstation raises the line capacity and lowers utilization.
- **Rework.** When there is rework, the output of an individual workstation is larger than the arrival rate, because some jobs pass through that workstation more than once. Even so, the final throughput of the line still equals the arrival rate `λ`, because the reprocessed portion of the workstation's output does not leave the line.

*Description of the simulation screenshot.* The page shows a discrete-event simulation model (Source1 → Queue1 → Processor1 → Sink1) with an "Output / Hour" table. The processor reports a throughput of about **799.26** per hour, while the source and the sink each report about **719.54** per hour. The processor's higher figure illustrates the rework point above: the machine processes more units than enter or leave the line, because some units are reprocessed, but the system input (source) and output (sink) remain equal.

---

## Exercise 3 – Performance of a Network (with and without Breakdowns)

Using the service-time data for each single-server workstation, and assuming that the squared coefficient of variation of the inter-arrival times of jobs from the external source is **1.5**:
- (a) Compute throughput, cycle time and work-in-process for the network.
- (b) Recompute them given that the machines have breakdowns, using the availability and repair-time data.

**Network (Fig. 5.8).** An external flow of **10** enters **WS 1**. WS 1 routes **3/4** to WS 2 and **1/4** to WS 3. WS 2 sends all of its output to WS 3. WS 3 is the last station and its output exits the line. This is a feed-forward network (no feedback).

**Service-time data:**

| Workstation i | E[Ts(i)] | Cs²(i)  |
|---------------|----------|---------|
| 1             | 0.086    | 1.3521  |
| 2             | 0.110    | 0.8264  |
| 3             | 0.080    | 1.5625  |

**Breakdown data (for part b):**

| Workstation # | Availability | E[R] | C²[R] |
|---------------|--------------|------|-------|
| 1             | 0.95         | 0.2  | 1     |
| 2             | 0.93         | 0.3  | 1     |
| 3             | 0.87         | 0.4  | 1     |

### Solution A (no breakdowns)

**Step 1 – Arrival rate of each WS** (same flow logic as Exercises 1 and 2):

| Flow | Value |
|------|-------|
| λa1  | 10    |
| λa2  | 7.5   |
| λa3  | 10    |

(WS 3 receives 1/4·10 = 2.5 from WS 1 plus all 7.5 from WS 2, giving 10.)

**Step 2 – Utilization of each WS** (`u = λ·E[Ts]`):

| WS | u     |
|----|-------|
| 1  | 0.86  |
| 2  | 0.825 |
| 3  | 0.8   |

**Step 3 – Arrival SCV of each WS**, using `Ca²(j) = (γj/λj)·Ca²(0,j) + Σ_k (λk·p(k,j)/λj)·( p(k,j)·Cd²(k) + 1 − p(k,j) )`, with `j` the selected WS and `k` the WS the flow arrives from. The departure SCV is `Cd²(G/G/1) ≈ (1 − u²)·Ca² + u²·Cs²`.

| Quantity | Value     |
|----------|-----------|
| Ca²(1)   | 1.5       |
| Ca²(2)   | 1.29296   |
| Ca²(3)   | 1.005969  |
| Cd²(1)   | 1.390613  |
| Cd²(2)   | 0.975408  |

**Step 4 – Cycle time of each WS**, `CT = CTq + E[Ts]` with `CTq(G/G/1) = ((Ca² + Cs²)/2)·(u/(1 − u))·E[Ts]`:

| WS | CT       |
|----|----------|
| 1  | 0.839362 |
| 2  | 0.659520 |
| 3  | 0.490955 |

**Step 5 – WIP of each WS** (Little's law `WIP = λ·CT`):

| WS      | WIP      |
|---------|----------|
| 1       | 8.393618 |
| 2       | 4.946398 |
| 3       | 4.90955  |
| **Total** | **18.24957** |

**Step 6 – Total cycle time.** The total CT must be obtained from Little's law as `total WIP / TH`, not by summing the station cycle times, because not all jobs follow the same path through the network. With `TH = λ = 10`:

`CT total = 18.24957 / 10 = 1.824957 hours`

So the network throughput is **10 jobs/time**, the total WIP is about **18.25 jobs**, and the overall cycle time is about **1.825 hours**.

### Solution B (with breakdowns)

The procedure is identical to Solution A, except that before Step 1 the effective process time and effective SCV are computed for each station using the breakdown formulas, and these values then replace `E[Ts]` and `Cs²` in every subsequent step:

`E[Te] = E[Ts]/a`
`Ce² = Cs² + (1 + C²[R1])·a·(1 − a)·(E[R1]/E[Ts])`

| WS | E[Te]    | Ce²      |
|----|----------|----------|
| 1  | 0.090526 | 1.57303  |
| 2  | 0.11828  | 1.181491 |
| 3  | 0.091954 | 2.6935   |

With these effective parameters substituted for `E[Ts]` and `Cs²`, Steps 1–6 are repeated to obtain the throughput, cycle time and WIP of the network under breakdowns. The breakdowns raise both the effective process times and the effective variability (most strongly at WS 3, where `Ce²` jumps to 2.69), which increases utilization and congestion throughout the line.

---

## Exercise 4 – Bicycle Assembly Line with Custom Paint

You are the production manager for a bicycle company. Bicycles pass through a series of workstations on the assembly line, with an optional custom paint job for some bicycles. The company produces bikes **8 hours a day, 5 days a week**.

- **Raw parts** are delivered to prepare **80 bikes daily**, with a squared coefficient of variation of **1.4**.
- **Frame preparation:** a single operator takes on average **18 minutes**, exponentially distributed. The **minimum number of operators** is employed to guarantee the assembly of all raw parts.
- **Custom paint:** about **70%** of orders require it. Paint is performed by a single operator and takes **0.07 hours** with a squared coefficient of variation of **0.3**. The painting equipment is old and prone to failure: every **3.5 hours** the machine requires **6 minutes** of set-up, with a variance of **57.6 min²**.
- **Finishing and inspection:** the operation takes **3 minutes** with a squared coefficient of variation of **1.5**.
- **Supplier of pre-treated frames:** a supplier provides pre-treated frames for custom paint requests that enter directly at the painting stage, bypassing frame preparation. The supplier provides **240 frames per week**, with a variance of **120 min²**.

Compute the average number of bicycles in the facility, the time each bike spends until the end of production, and the number of bicycles produced per hour.

### Solution

This is a general network combining external inputs, a parallel-server station, a split, a merge, and a station with breakdowns. The solution method follows the chapter framework:

1. **Convert all rates to a common unit.** Raw parts arrive at 80 bikes/day ÷ 8 h = 10 bikes/h. The supplier provides 240 frames/week ÷ (5 days × 8 h) = 6 frames/h.
2. **Frame preparation** has a mean process time of 18 min = 0.3 h. With a single operator the utilization would exceed 1 (10 × 0.3 = 3), so the minimum number of parallel operators needed to keep utilization below 1 is employed (a multi-server station), as required to assemble all raw parts.
3. **Split at the paint decision.** 70% of the frame-prep output goes to painting; 30% bypasses it. The pre-treated frames from the supplier merge into the painting input.
4. **Painting** is corrected for breakdowns/set-ups using the effective-process-time formulas (`E[Te] = E[Ts]/a` and the effective SCV), with the set-up every 3.5 hours treated as the failure/repair event.
5. **Finishing/inspection** receives the merged flow of all bikes.
6. Variability is propagated through each split and merge with the merging/splitting/departure formulas, the per-station performance is computed with the VUT formula, and the total WIP and CT are obtained with Little's law.

**Final results:**

| Measure | Value      |
|---------|------------|
| WIP     | 20.69 bikes |
| TH      | 16 bikes/h |
| CT      | 1.29 hours |

The throughput of **16 bikes/h** equals the total external input rate (10 raw bikes/h + 6 supplier frames/h), confirming that throughput is set by the inflow once the line has adequate capacity. The cycle time is consistent with Little's law (`CT = WIP/TH = 20.69/16 ≈ 1.29 h`).

---

*End of document – General network analysis exercises (merging and splitting flows, flow-rate balance, variability propagation, throughput vs arrival rate).*
