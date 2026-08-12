---
type: exercises
chapter: 04
topic: Single Workstation Analysis – Erlang service, M/G/1, M/G/c, M/M/c, variability effects
priority: 2
description: Esercizi con soluzioni relativi al capitolo 4
---

# Single Workstation Analysis – Variability and General Service Distributions

This chapter extends the single-workstation analysis beyond purely Markovian (exponential) systems to consider the effect of service-time variability. The systems studied are: an M/E3/1/3 model (Erlang-3 service with finite capacity), M/G/1 and M/G/c models (general service distribution), and M/M/c models (exponential service with parallel servers). The central theme is that variability in service time, measured by the squared coefficient of variation, increases congestion: higher variability produces longer cycle times and more work-in-process. The recurring measures are utilization `u`, throughput `TH`, work-in-process `WIP`, queue work-in-process `WIPq`, cycle time `CT`, queue cycle time `CTq`, mean service time `E[Ts]`, and effective arrival rate `λe`.

---

## Exercises 1 & 2 – Erlang-3 Service, Finite Capacity (M/E3/1/3)

Consider an **M/E3/1/3** model with an arrival rate of **3 jobs per hour** and a service rate of **4 jobs per hour**. The service follows an Erlang distribution with 3 phases (E3). Develop the state diagram and write the steady-state probability equations. Then, knowing the steady-state probabilities, compute the system performance measures: utilization, CT, WIP, and throughput. The system capacity is **3 jobs**.

The given steady-state probabilities are:
`p0 = 0.335, p11 = 0.131, p12 = 0.105, p13 = 0.084, p21 = 0.072, p22 = 0.079, p23 = 0.080, p31 = 0.018, p32 = 0.038, p33 = 0.058`.

### Solution

**State labelling and the Erlang service mechanism.** Each state is labelled with two digits. The first digit is the number of jobs in the system; the second digit is the current Erlang phase of the job in service. For example, state "11" means one job in the system, currently in the first phase of service. Because service is Erlang-3, every job must pass through three sequential phases before it is finished, and a new job can begin service only when the previous job has completed all three phases. Each phase has a processing rate of `3μ`.

**Phase-rate calculations.** The following table gives the conversion from the overall service rate to the per-phase rate.

| Quantity         | Value             |
|------------------|-------------------|
| μ                | 4 jobs/hour       |
| E[Ts]            | 0.25 hour         |
| E[Ts] per phase  | 0.08333 hour      |
| μ per phase (3μ) | 12 jobs/hour      |

Because the three phases must be traversed in series and each must have mean duration `E[Ts]/3 = 0.08333 hour`, each phase runs at rate `3μ = 12 jobs/hour`.

**Description of the state diagram.** The diagram is a two-dimensional Markov chain. On the far left is the empty state **0**. To its right are three columns of states corresponding to 1, 2 and 3 jobs in the system. Within each column there are three states stacked by Erlang phase: for one job the states are 11, 12, 13; for two jobs they are 21, 22, 23; for three jobs they are 31, 32, 33.

Two kinds of transition appear:

- **Arrivals (rate λ), moving one column to the right** — a new job arriving increases the number of jobs in the system while the job currently in service stays in its phase. These horizontal arrows are: 0→11, 11→21, 21→31 (top row); 12→22, 22→32 (middle row); 13→23, 23→33 (bottom row). There is no arrival arrow leaving the three-job column (31, 32, 33), because the system is full at capacity 3 and further arrivals are lost.
- **Phase progression / service completion (rate 3μ)** — completing a phase moves the job to the next phase (downward within the same column: 11→12→13, 21→22→23, 31→32→33). When the third phase completes, the job leaves the system: the state drops one column to the left and resets to phase 1. These completion arrows are: 13→0 (the single job finishes, system empties), 23→11 (one of two jobs finishes, leaving one job in phase 1), and 33→21 (one of three jobs finishes, leaving two jobs in phase 1).

**Balance (steady-state) equations.** Each node is isolated and its inflow is set equal to its outflow. Ten equations are needed in total: nine balance equations (one per node, choosing any nine of the ten nodes) plus the normalization equation. They are:

- `λ·p0 = 3μ·p13`
- `λ·p11 + 3μ·p11 = λ·p0 + 3μ·p23`
- `λ·p12 + 3μ·p12 = 3μ·p11`
- `λ·p21 + 3μ·p21 = λ·p11 + 3μ·p33`
- `λ·p22 + 3μ·p22 = λ·p12 + 3μ·p21`
- `λ·p13 + 3μ·p22 = 3μ·p23 + λ·p23`  (balance for node 23)
- `3μ·p31 = λ·p21`
- `3μ·p32 = λ·p22 + 3μ·p31`
- `3μ·p32 + λ·p23 = 3μ·p33`
- `p0 + p11 + p12 + p13 + p21 + p22 + p23 + p31 + p32 + p33 = 1`  (normalization)

The probabilities are found by the inverse-matrix method: the equations are written as `A·p = b`, and the solution is `p = A⁻¹·b`. In Excel this uses the functions `=MINVERSE(matrix)` to invert `A` and `=MMULT(matrix, vector)` to multiply. Solving yields the probability values listed in the problem statement.

**Performance measures.** Once the probabilities are known, the measures are computed. The expected number in system is `WIP = E[N] = Σ n·pn`, where `n` is the number of jobs in the state (the phase index is ignored for counting jobs). The effective arrival rate is `λe = λ·(1 − p_nmax)`, where `p_nmax = p31 + p32 + p33` is the total probability of the full (3-job) states. The results are:

| Measure | Value          |
|---------|----------------|
| WIP     | 1.12 jobs      |
| λe      | 2.66 jobs/hour |
| CT      | 0.42 hour      |
| WIPq    | 0.46 jobs      |
| CTq     | 0.17 hour      |
| E[Ts]   | 0.25 hour      |

The utilization is the probability that the server is busy, `u = 1 − p0 = 1 − 0.335 = 0.665` (equivalently `u = λe·E[Ts]`). The throughput equals the effective arrival rate, `TH = λe = 2.66 jobs/hour`. The cycle time follows from Little's Law, `CT = WIP/λe = 0.42 hour`. The queue measures use the same logic: `WIPq = Σ (n−1)·pn` (counting only jobs waiting, not the one in service), giving 0.46 jobs, and `CTq = WIPq/λe = 0.17 hour`. Note that `WIPq` uses the same summation form as `WIP` but with `n` equal to the number of jobs in the queue in each state rather than the number in the system.

---

## Exercise 3 – Effect of Service Variability in M/G/1

Compute the cycle time in an **M/G/1** system for three systems with the same arrival rate **λ = 4** and the same mean service time **E[Ts] = 0.2**, but different squared coefficients of variation of the service time **C²[Ts] (cs²) ∈ {1/2, 1, 2}**.

### Solution

The arrival process is exponential, so the arrival squared coefficient of variation is `ca² = 1`. The utilization is `u = λ·E[Ts] = 4 × 0.2 = 0.8`. The queue cycle time uses the Kingman (VUT) approximation for a G/G/1 system:

`CTq(G/G/1) ≈ ( (ca² + cs²) / 2 ) · ( u / (1 − u) ) · E[Ts]`

The following table shows the inputs and the resulting queue cycle time and total cycle time for each of the three variability levels. The cycle time is `CT = CTq + E[Ts]`.

| cs² | u   | CTq [hour] | CT [hour] |
|-----|-----|------------|-----------|
| 0.5 | 0.8 | 0.6        | 0.8       |
| 1   | 0.8 | 0.8        | 1.0       |
| 2   | 0.8 | 1.2        | 1.4       |

With higher processing variability `cs²`, the performance measures deteriorate (for example, the cycle time grows). When both the processing time and the arrival time are exponential (`ca² = cs² = 1`), the formula `CTq(G/G/1)` reduces exactly to `CTq(M/M/1)`.

---

## Exercise 4 – Service Variability with Parallel Machines (M/G/2)

Compute the CT, WIP, TH and utilization for two systems with the same mean arrival rate **λ = 4** and the same mean service time **E[Ts] = 0.4**, but different squared coefficients of variation **C²[Ts] (cs²) ∈ {1/2, 2}**. A single machine is inadequate because it would give utilization greater than 1, so assume **two identical machines** are available: an **M/G/2** system.

### Solution

With a single machine the utilization would be `u(M/G/1) = λ·E[Ts] = 4 × 0.4 = 1.6 > 1`. Such a system would "explode" (unbounded queue), because the processing time is longer than the inter-arrival time. Adding a parallel machine increases the capacity of the line. With `c = 2` machines the utilization becomes `u(M/G/2) = λ·E[Ts]/c = 1.6 / 2 = 0.8`, which is stable.

The queue cycle time uses the multi-server VUT approximation:

`CTq(G/G/c) ≈ ( (ca² + cs²) / 2 ) · ( u^(√(2(c+1)) − 1) / ( c · (1 − u) ) ) · E[Ts]`

The following table shows, for each variability level, the resulting queue cycle time, total cycle time, queue WIP and total WIP. Here `ca² = 1`, `u = 0.8`, `c = 2`. The total cycle time is `CT = CTq + E[Ts]`; the WIP measures follow from Little's Law, `WIPq = λ·CTq` and `WIP = λ·CT`.

| cs² | CTq [hour] | CT [hour] | WIPq [jobs] | WIP [jobs] |
|-----|------------|-----------|-------------|------------|
| 0.5 | 0.54       | 0.94      | 2.17        | 3.77       |
| 2   | 1.09       | 1.49      | 4.34        | 5.94       |

The throughput is `TH = λ = 4 jobs/hour` and the utilization is `u = 0.8` in both cases. As in Exercise 3, the higher-variability system (cs² = 2) has roughly double the queueing delay and inventory of the lower-variability system (cs² = 0.5).

---

## Exercise 5 – Exponential Case for Comparison (M/M/1 and M/M/2)

Repeat and compare the result of Exercise 3 (here using the parameters of the two-machine system) assuming that both the processing time and the arrival time are exponentially distributed.

### Solution

This is the all-exponential counterpart of Exercise 4: `ca² = cs² = 1`.

**M/M/1/∞ check.** The following table lists the basic data for the single-machine version. With one machine the utilization is 1.6, confirming that a single server is overloaded.

| Measure                     | Symbol | Formula     | Value |
|-----------------------------|--------|-------------|-------|
| Inter-arrival time (hours)  | E[Ta]  | E[Ta]       | 0.25  |
| Arrival rate (jobs/hour)    | λ      | λ           | 4.00  |
| Process rate (jobs/hour)    | μ      | μ           | 2.50  |
| Process time (hours)        | E[Ts]  | E[Ts]       | 0.40  |
| Number of parallel machines | m      | m           | 1.00  |
| Utilization                 | u      | λ·E[Ts]/m   | 1.60  |

**M/M/2 solution.** With two machines the system is stable. The following table lists each measure, its symbol, the formula, and its value. The arrival and service squared coefficients of variation are both 1 (exponential).

| Measure                     | Symbol | Formula                            | Value |
|-----------------------------|--------|------------------------------------|-------|
| Inter-arrival time (hours)  | E[Ta]  | E[Ta]                              | 0.250 |
| Arrival rate (jobs/hour)    | λ      | λ                                  | 4.000 |
| Arrival SCV                 | ca²    | ca²                                | 1.000 |
| Process rate (jobs/hour)    | μ      | μ                                  | 2.500 |
| Process time (hours)        | E[Ts]  | E[Ts]                              | 0.400 |
| Natural process SCV         | cs²    | cs²                                | 1.000 |
| Number of parallel machines | c      | c                                  | 2.000 |
| Utilization                 | u      | λ·E[Ts]/m                          | 0.800 |
| Queue Time                  | CTq    | (u^(√(2(c+1))−1)/(c(1−u)))·E[Ts]   | 0.724 |
| WIP in Queue (parts)        | WIPq   | λ·CTq                              | 2.895 |
| Cycle Time                  | CT     | E[Ts] + CTq                        | 1.124 |
| WIP (parts)                 | WIP    | λ·CT                               | 4.495 |

The multi-server queue cycle time can be written relative to the single-server result:

`CTq(M/M/c) = ( u^(√(2(c+1)) − 2) / c ) · CTq(M/M/1)`

and the underlying single-server formula is:

`CTq(M/M/1) = ( u / (1 − u) ) · E[Ts]`

The formula `CTq(M/M/c)` reduces to `CTq(M/M/1)` when `c = 1`. Comparing with Exercise 4, the exponential case (cs² = 1) gives values that sit between the low-variability (cs² = 0.5) and high-variability (cs² = 2) cases, confirming that variability monotonically worsens congestion.

---

## Exercise 6 – Automatic Car Wash (M/G/1 with Uniform Service)

An automatic car wash with a single lane and a single washing program receives on average **one car every 5 minutes**. The inter-arrival time is exponentially distributed. The service time has a **uniform distribution between 2 and 6 minutes**. Compute the average number of cars in the queue, the average waiting time in the queue, the average number of cars in the system, the average time spent in the system, and the portion of time the car wash is idle.

### Solution

This is an M/G/1 system because the service time is uniform (general), not exponential.

**Service-time statistics (uniform on [2, 6] minutes).** The mean service time is `E[Ts] = (2 + 6)/2 = 4 minutes`. The variance of a uniform distribution on `[a, b]` is `(b − a)²/12 = (6 − 2)²/12 = 1.333 min²`, so the squared coefficient of variation is `cs² = Var/E[Ts]² = 1.333/16 = 0.0833`. The arrival process is exponential, so `ca² = 1`.

**Utilization and idle time.** The arrival rate is `λ = 1 car per 5 minutes`, so `u = λ·E[Ts] = (1/5)·4 = 0.8`. The portion of time the car wash is idle is `p0 = 1 − u = 0.2`.

**Queue and system measures.** Using the M/G/1 (VUT) approximation `CTq = ((ca² + cs²)/2)·(u/(1 − u))·E[Ts]`:

- Average waiting time in the queue: `CTq = ((1 + 0.0833)/2)·(0.8/0.2)·4 ≈ 8.67 minutes`.
- Average number of cars in the queue: `WIPq = λ·CTq = (1/5)·8.67 ≈ 1.73 cars`.
- Average time spent in the system: `CT = CTq + E[Ts] = 8.67 + 4 = 12.67 minutes`.
- Average number of cars in the system: `WIP = λ·CT = (1/5)·12.67 ≈ 2.53 cars`.

**Summary of results:** `[WIPq, CTq, WIP, CT, idle fraction] = [1.73 cars, 8.67 min, 2.53 cars, 12.67 min, 0.2]`.

---

*End of document – Single Workstation Analysis exercises: Erlang service, M/G/1, M/G/c, M/M/c, variability effects.*
