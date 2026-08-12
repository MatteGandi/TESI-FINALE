---
type: exercises
chapter: additional
topic: Additional exam-style questions (multiple choice, open questions, mixed exercises on layout, queueing, networks, VSM)
priority: 2
description: Esercizi aggiuntivi con soluzioni (domande a scelta multipla, domande aperte e problemi misti)
---

# Additional Questions and Solutions

This document collects exam-style questions: multiple-choice questions on process formalisms, Kendall notation, maintenance, decision hierarchy and PLM/PLM concepts, followed by open questions and mixed numerical exercises covering Group Technology, parallel-machine sizing, simulation-dashboard reading, re-entrant networks, multi-product flows, a non-identical two-server Markov chain, and Value Stream Mapping. The correct answer of each multiple-choice item is marked.

---

## Multiple-Choice Questions

**1) Which is the best formalism to represent the pasta production cycle, from wheat grinding to packaging?**
- a) UML activity diagram
- **b) Flow process chart ✓**
- c) BPMN
- d) IDEF0

**2) Which is the right Kendall notation for a workstation where the inter-arrival time follows a normal distribution, the processing time follows an exponential distribution, there are three parallel machines, and the queue is unlimited?**
- M/G/3/∞
- N/E/3/∞
- M/G/∞/3
- G/M/∞/3
- **G/M/3/∞ ✓**

(A normal inter-arrival time is a general distribution → G; an exponential process time → M; three machines → 3; unlimited queue → ∞.)

**3) Which definition best describes maintenance in production systems?**
- a) replacement of a component after a failure
- b) application of predictive algorithms to identify the causes of failures
- **c) set of activities aimed at ensuring that each element of the system can perform its function correctly ✓**
- d) signing of a contract with a company specialized in repairs

**4) At which level of the hierarchy are the data concerning the real-time monitoring of the production machines used to take decisions?**
- a) strategical
- b) tactical
- **c) operational ✓**

**5) A workstation has a processing rate of 6 j/h. The inter-arrival time of jobs is 20 min. What is the utilization?**
- a) 90%
- b) 70%
- **c) 50% ✓**
- d) 30%

(The arrival rate is `λ = 1/20 min = 3 j/h`, so `u = λ/μ = 3/6 = 0.5`.)

**6) Which statement about PLM systems is correct?**
- a) PLM systems are used to manage plant production monitoring
- **b) PLM systems are used to keep track of the different revisions of a product ✓**
- c) PLM systems are used only in the design phase of a new product
- d) PLM systems are used in companies that do not perform product design

---

## Open Questions and Exercises

### 1) Group Technology vs. Functional Layout

Group Technology aims to determine the similarity of products by analysing their processing functions. Following this approach, the machines of the factory are grouped into **cells** of machines needed to produce similar job types. The functional approach instead groups machines according to their function.

The main advantages of Group Technology over the functional layout are:
- reduced processing time, due to reduced setup times between part types and the specialization of operators;
- reduced WIP and reduced variability within each production cell;
- reduced material handling and transport, because items move inside a single cell.

### 2) Sizing Parallel Machines for a Target Utilization

In a system the mean arrival rate is `λ = 6 jobs/hour` (exponential). The mean service time is `E[Ts] = 0.5 hours` with `Cs² = 0.8`. Find the number of parallel machines for `u ≤ 0.9`, then compute CT, WIP and TH.

The utilization condition `u = λ·E[Ts]/c ≤ 0.9` gives `c ≥ λ·E[Ts]/0.9 = 6·0.5/0.9 = 3.33`, so `c = 4`. Then `u = 6·0.5/4 = 0.75`.

Using the parallel-machine VUT formula (with `ca² = 1` for exponential arrivals):

`CT = ((ca² + cs²)/2)·(u^(√(2c+2) − 1)/(c(1 − u)))·E[Ts] + E[Ts]`
`CT = (1.8/2)·(0.75^(√10 − 1)/(4·0.25))·0.5 + 0.5 = 0.742 h`

`TH = 6 j/h`
`WIP = TH·CT = 6·0.742 = 4.45 jobs`

### 3) Reading a Simulation Dashboard

A line has stations A, B (two parallel machines B1 and B2) and C. Times are in seconds unless stated. The simulation dashboard reports:

**Utilization (State chart):** A = 93.33%, B1 = 83.34%, B2 = 83.31%, C = 89.89%.

**Average content (WIP):** QA = 0.00, A = 0.93, QB = 0.00, B1 = 0.83, B2 = 0.83, C = 0.90.

**Staytime (avg / min / max, seconds):** QA = 0.00 / 0.00 / 0.00; A = 28.00 / 28.00 / 28.00; QB = 0.08 / 0.00 / 33.40; B1 = 50.01 / 46.66 / 114.70; B2 = 49.99 / 46.63 / 118.48; QC = 14.47 / 0.00 / 245.60; C = 26.97 / 14.97 / 256.85.

**Output / Hour (throughput):** Source = 120, QA = 120, A = 120, QB = 120, B1 = 60, B2 = 60, QC = 120, C = 120.

Answers:
- **a) Do all workstations have a deterministic process time?** No — only A is deterministic (its average, minimum and maximum staytimes are all 28 s).
- **b) Which workstation is the bottleneck?** A, because it has the highest utilization (93.33%).
- **c) Inter-arrival time of items (seconds)?** With `TH = 120 j/h`, the inter-arrival time is `(1/120)·3600 = 30 s`.
- **d) To what value can the inter-arrival time be reduced while keeping the line stable?** Down to **28 s**, the processing time of the bottleneck (A).
- **e) Average WIP in the queue of the third workstation (QC)?** By Little's law, `WIP = TH·CT = (120/3600)·14.47 = 0.48`.

### 4) Re-Entrant Network with Two Machines at WS 1 and WS 2

A factory has the process flow below. WS 1 and WS 2 have two machines each; WS 3 and WS 4 have one machine. Jobs arrive at WS 1 at **5 j/h** (exponential). Compute the CT and WIP of each workstation and of the system.

**Process flow (a job visits the stations in this sequence — note WS 1 and WS 2 are visited twice, so the flow is re-entrant):**

| Step # | 1     | 2      | 3      | 4      | 5     | 6       |
|--------|-------|--------|--------|--------|-------|---------|
| WS #   | 1     | 2      | 3      | 1      | 2     | 4       |
| E[Ts]  | 10 min| 7.5 min| 7.5 min| 8.6 min| 10 min| 10.9 min|
| V[Ts]  | 79.2  | 68.4   | 82.8   | 72     | 126   | 90      |

The per-step process SCVs (`cs² = V/E²`) are: 0.79, 1.22, 1.47, 0.97, 1.26, 0.76.

**Network structure.** External 5 j/h enters WS 1. Because each job passes WS 1 and WS 2 twice, the arrival rates are `λ1 = λ2 = 10 j/h` and `λ3 = λ4 = 5 j/h`. The routing creates a loop: WS 1 → WS 2 (all); WS 2 → WS 3 (half, the step-2 visits) and WS 4 (half, the step-5 visits); WS 3 → back to WS 1 (re-entrance for step 4); WS 4 → exit.

**Workloads and utilizations** (two machines at WS 1 and WS 2):

`WL1 = 5·(10/60) + 5·(8.6/60) = 1.55`, `u1 = 1.55/2 = 0.775`
`WL2 = 5·(7.5/60) + 5·(10/60) = 1.46`, `u2 = 1.46/2 = 0.73`
`u3 = 5·(7.5/60) = 0.63`
`u4 = 5·(10.9/60) = 0.91`

**Aggregated process times** (the two visits to WS 1 and WS 2 are treated as two job types):

`E[Ts(1)] = WL1/λ1 = 0.155 h = 9.3 min`
`E[Ts(2)] = WL2/λ2 = 0.146 h = 8.76 min`
`E[Ts(3)] = 7.5 min`, `E[Ts(4)] = 10.9 min`

**Aggregated process SCVs** (multi-product formula):

`Cs²(1) = [5/10·(10/60)²·(1+0.79) + 5/10·(8.6/60)²·(1+0.97)]/0.155² − 1 = 0.877`
`Cs²(2) = [5/10·(7.5/60)²·(1+1.22) + 5/10·(10/60)²·(1+1.26)]/0.146² − 1 = 1.286`
`Cs²(3) = 1.47`, `Cs²(4) = 0.76`

**Arrival SCVs.** Because of the loop (WS 3 returns flow to WS 1), the arrival SCVs form a coupled linear system, with `cd²` substituted into `ca²`. Note that WS 2, having two machines, uses the parallel-machine departure form `cd² = (1 − u²)·ca² + u²·(cs² + √c − 1)/√c`. Solving the system gives:

| WS | ca²    |
|----|--------|
| 1  | 1.284  |
| 2  | 1.09   |
| 3  | 1.068  |
| 4  | 1.068  |

**Per-station performance** (`CT = CTq + E[Ts]`, `WIP = λ·CT`; WS 1 and WS 2 use the c = 2 VUT formula, WS 3 and WS 4 the single-machine one):

| WS | CT [h] | WIP [jobs] |
|----|--------|------------|
| 1  | 0.412  | 4.12       |
| 2  | 0.35   | 3.5        |
| 3  | 0.32   | 1.6        |
| 4  | 1.85   | 9.25       |

**System totals.** `WIP_network = 4.12 + 3.5 + 1.6 + 9.25 = 18.47 jobs`; `CT_network = WIP/TH = 18.47/5 = 3.694 h` (with `TH = 5 j/h`, the external arrival rate).

WS 4 dominates the system because its utilization is the highest (0.91).

### 5) Multi-Product Two-Station Line: Arrival to WS 2

A line has 2 single-capacity workstations. Job A arrives at **4 j/h** and job B at **5 j/h**, both exponential. After WS 1, all jobs move to WS 2. Find the arrival rate and the arrival SCV at WS 2.

**Processing data:**

| WS | E[Ts(A)] | Cs²(A) | E[Ts(B)] | Cs²(B) |
|----|----------|--------|----------|--------|
| 1  | 0.10     | 1      | 0.05     | 2      |
| 2  | 0.12     | 1.5    | 0.09     | 2.5    |

**WS 1 aggregation.** The total arrival rate is `λa = 4 + 5 = 9 j/h`, which is also the arrival rate to WS 2. The aggregated arrival SCV is `ca² = (4/9)·1 + (5/9)·1 = 1`. The aggregated process time is `E[Ts(1)] = (4/9)·0.1 + (5/9)·0.05 = 0.0722 h`. The aggregated process SCV is `cs²(1) = [(4/9)·0.1²·(1+1) + (5/9)·0.05²·(1+2)]/0.0722² − 1 = 1.52`. The utilization is `u = 4·0.1 + 5·0.05 = 0.65`.

The departure SCV (which equals the arrival SCV at WS 2) is:

`cd²(1) = (1 − 0.65²)·1 + 0.65²·1.52 = 1.22`

**Answer:** the jobs arrive at WS 2 with a rate of **9 j/h** and an arrival SCV of **1.22**.

### 6) Two Non-Identical Servers with Job Migration (Steady-State Diagram)

Consider a two-server system with non-identical machines, exponential inter-arrival and service times, and a limit on the number of jobs. The mean arrival rate is `λ`; the mean service rates are `γ < μ`. Jobs cannot be split across machines. When there is no queue and the faster machine finishes first, the job on the slower machine is immediately moved to the faster machine to complete processing.

**(a) Steady-state diagram.** Because a single job always ends up on (or is moved to) the **faster** machine, there is no need to distinguish which machine serves a lone job — unlike the case without migration, no "1-fast / 1-slow" split is required. The states are simply the number of jobs in the system: 0, 1, 2, 3. Arrivals move the system one state to the right at rate `λ`. From state 1, only the faster machine is working, so the return rate to state 0 is `μ`. From states 2 and 3, both machines are working, so the down-transition rate is `μ + γ`.

**(b) Steady-state balance equations.** Balancing each cut:

`λ·p0 = μ·p1`
`λ·p1 = (μ + γ)·p2`
`λ·p2 = (μ + γ)·p3`
`p0 + p1 + p2 + p3 = 1`

The job-migration rule is what simplifies this chain compared with the non-migrating non-identical-server model: the single-job state needs no fast/slow split, and its service rate is just `μ`.

### 7) Value Stream Mapping: Timeline and Line Averages

Complete the lower part of the VSM with the timeline and compute the average WIP, TH and CT, assuming a customer demand of **5000 items/day** and **8 working hours/day**.

**VSM structure.** Eight stages in series — Invention, Oven, Washer, Circuit Boarding, Testing, Final Assembly, Final Test, Shipping — each preceded by an inventory triangle. The process-box data and the inventory levels (WIP, in items) are:

| Stage           | C/T   | C/O   | Uptime | Inventory before |
|-----------------|-------|-------|--------|------------------|
| Invention       | 60 s  | 10 m  | 95%    | 1860             |
| Oven            | 120 s | 0 m   | 95%    | 120              |
| Washer          | 60 s  | 0 m   | 100%   | 120              |
| Circuit Boarding| 60 s  | 0 m   | 100%   | 240              |
| Testing         | 60 s  | 10 m  | 95%    | 240              |
| Final Assembly  | 60 s  | 5 m   | 95%    | 120              |
| Final Test      | 60 s  | 20 m  | 95%    | 180              |
| Shipping        | —     | —     | —      | 180              |

**Throughput.** `TH = 5000 items/day = 5000/8 = 625 items/h = 625/60 = 10.42 items/min`.

**Queue times for each inventory** (`CTq = WIP/TH`):

| Inventory | WIP  | CTq [min] |
|-----------|------|-----------|
| 1         | 1860 | 178.56    |
| 2         | 120  | 11.52     |
| 3         | 120  | 11.52     |
| 4         | 240  | 23.04     |
| 5         | 240  | 23.04     |
| 6         | 120  | 11.52     |
| 7         | 180  | 17.25     |
| 8         | 180  | 17.25     |

**Line totals.** The sum of the queue times is 293.7 min, and the sum of the process (value-added) times is `60 + 120 + 60 + 60 + 60 + 60 + 60 = 480 s = 8 min`. Therefore:

`Production Lead Time = Σ CTq + Σ C/T = 293.7 + 8 = 301.7 min`
`Value Added Time = 8 min`
`WIP = CT·TH = 301.7 min · 10.42 items/min = 3143.7 items`

The contrast between the 301.7-minute lead time and the 8-minute value-added time shows that almost all of the time an item spends in the line is non-value-adding waiting in inventory, most of it in front of the first stage (1860 items).

---

*End of document – Additional questions and solutions (multiple choice, open questions, mixed exercises).*
