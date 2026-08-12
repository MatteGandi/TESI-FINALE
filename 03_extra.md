1) ERLANG PROCESSING TIME

# 3.5 Erlang Processing Time (M/Eₖ/· Models)

## 3.5.1 Motivation
So far, queueing models assumed **exponentially distributed processing times**.  
This section generalizes the analysis by introducing **Erlang-distributed processing times**, which:
- reduce variability compared to exponential times,
- approximate more deterministic behaviors,
- serve as an intermediate step toward general distributions.

---

# 3.5.2 Erlang Distribution

## Definition
An **Erlang-k distribution** is defined as the sum of **k independent and identical exponential random variables**.

Parameters:
- **k**: number of phases
- **β**: mean processing time

Each phase has:
```
mean = β / k
rate = k / β
```

---

## Key Properties
- Mean:
```
E[TS] = β
```
- Variance:
```
Var(TS) = β² / k
```
- Squared coefficient of variation:
```
C² = 1 / k
```

Special cases:
- k = 1 → exponential distribution
- k → ∞ → deterministic processing time

---

# 3.5.3 Impact on Variability
Increasing **k**:
- reduces variability,
- reduces queueing and waiting times,
- improves system performance for the same utilization.

---

# 3.5.4 Modeling Erlang Processing Times

An Erlang-k process can be represented as:
- **k exponential phases in series**,
- each phase corresponding to a state in the diagram.

This preserves the **Markov property**, allowing:
- state diagrams,
- balance equations,
- analytical solutions.

---

# 3.5.5 Example: M/E₂/1/3 System

## System Description
- Arrival process: exponential (M)
- Processing time: Erlang-2 (E₂)
- One machine
- Maximum WIP = 3 jobs

Notation:
```
M/E₂/1/3
```

---

## State Representation
Each state is denoted by:
```
(n, p)
```
where:
- **n** = number of jobs in the system
- **p** = Erlang phase (1 or 2)

States:
- (0)
- (1,1), (1,2)
- (2,1), (2,2)
- (3,1), (3,2)

Arrivals are blocked when n = 3.

---

## Transition Rates
- Arrivals: λ (if n < 3)
- Phase transitions: 2μ
- Completion of phase 2 → job departure

---

# 3.5.6 Balance Equations (Node Isolation)

Each node is isolated to write balance equations.
Example structure:
```
λ·P0 = 2μ·P(1,2)
λ·P(1,1) + 2μ·P(1,1) = λ·P0 + 2μ·P(2,2)
...
Σ Pi = 1
```

This guarantees:
- no missing states,
- complete probability system.

---

# 3.5.7 Performance Measures

## Effective Throughput
```
TH = λ · (1 − P_full)
```

---

## Work In Process (WIP)
```
WIP = Σ n · P(n,p)
```

---

## Queue WIP
```
WIP_Q = Σ (n − 1) · P(n,p)   for n ≥ 2
```

---

## Cycle Time
Using Little’s Law:
```
CT = WIP / TH
```

---

## Queue Cycle Time
```
CTQ = WIP_Q / TH
```

---

# 3.5.8 Numerical Example (Solved)

### Given
- λ = 3 jobs/hour
- μ = 6 jobs/hour
- Erlang-3 processing time
- Maximum WIP = 2 jobs

### Results
- Average WIP ≈ 0.58 jobs
- Queue WIP ≈ 0.115 jobs
- Throughput ≈ 2.66 jobs/hour
- Cycle Time ≈ 0.40 hours

Low queueing is due to:
- low utilization,
- reduced variability (k = 3).

---

# 3.5.9 Solving Balance Equations via Matrix Form

Balance equations can be written as:
```
A · P = B
```

Where:
- **A**: coefficient matrix
- **P**: vector of state probabilities
- **B**: constant vector

Solution:
```
P = A⁻¹ · B
```

This approach is:
- efficient,
- suitable for Excel or numerical tools,
- preferable for complex state diagrams.

---

# 3.5.10 Exam Notes

In exams:
- you may be asked to **draw the state diagram** and write equations, or
- probabilities may be **given**, and you compute KPIs only.

You will **not** be required to solve large systems manually.

---

# 3.5.11 Interpretation
Erlang distributions model:
- processes composed of multiple sub-operations,
- series of similar exponential tasks,
- reduced variability compared to M/M/1 systems.

---

# 3.5.12 Key Takeaways
- Erlang processing times reduce variability.
- Erlang-k is modeled via k exponential phases.
- State diagrams remain Markovian.
- Performance improves as k increases.
- Matrix methods simplify solution of balance equations.

------------------------------------------------------------------------------------------------------------------

2) LIMITED SYSTEM, DIAGRAM MODEL

# 3.2 Limited System – Diagram Model

## 3.2.1 Objective
This section introduces the **limited queueing system** and shows how to:
- model the system using a **state diagram**,
- compute **state probabilities**,
- derive key performance indicators:
  - WIP,
  - throughput,
  - cycle time,
  - queue length and waiting time.

The limited system is used as a **didactic example** because it can be solved exactly using balance equations.

---

# 3.2.2 System Description

- Single machine
- Single job type
- Maximum number of jobs allowed in the system: **3**
  - 1 job in service
  - up to 2 jobs in the queue
- If the system is full, arriving jobs are **rejected**

---

# 3.2.3 Input Parameters fileciteturn10file0

- Arrival rate:  
```
λ = 5 jobs/day
```
- Processing time:  
```
E[TS] = 1/4 day
```
- Processing rate:  
```
μ = 4 jobs/day
```

Both arrival and processing times are assumed **exponentially distributed**.

---

# 3.2.4 State Diagram

Each state represents the **number of jobs in the system**.

## States
- State 0: 0 jobs
- State 1: 1 job
- State 2: 2 jobs
- State 3: 3 jobs (system full)

No additional states are allowed.

---

## Transitions
- Arrival (λ):
  - 0 → 1
  - 1 → 2
  - 2 → 3
- Service completion (μ):
  - 1 → 0
  - 2 → 1
  - 3 → 2

From state 3, arrivals are **blocked**.

---

# 3.2.5 Balance Equations

In steady state:

```
P0 · λ = P1 · μ
P1 · λ = P2 · μ
P2 · λ = P3 · μ
```

Normalization condition:

```
P0 + P1 + P2 + P3 = 1
```

---

# 3.2.6 State Probabilities

Expressing probabilities as a function of P0:

```
P1 = (λ / μ) · P0
P2 = (λ / μ)² · P0
P3 = (λ / μ)³ · P0
```

Substituting numerical values:

```
P0 = 1 / (1 + 5/4 + (5/4)² + (5/4)³) ≈ 0.173
P1 ≈ 0.217
P2 ≈ 0.271
P3 ≈ 0.339
```

---

# 3.2.7 Interpretation of Probabilities

- P0: probability that the system is empty  
  → machine idle
- P3: probability that the system is full  
  → arriving jobs are rejected

---

# 3.2.8 Work In Process (WIP)

Average number of jobs in the system:

```
WIP = Σ (n · Pn),  n = 0…3
```

Numerical result:

```
WIP = 1·P1 + 2·P2 + 3·P3 ≈ 1.776 jobs
```

---

# 3.2.9 Throughput

In a limited system:

```
TH ≠ λ
```

Effective arrival rate:

```
TH = λ · (1 − P3)
```

Numerical result:

```
TH = 5 · (1 − 0.339) ≈ 3.305 jobs/day
```

---

# 3.2.10 Cycle Time

Using Little’s Law:

```
CT = WIP / TH
```

Numerical result:

```
CT ≈ 0.537 days
```

---

# 3.2.11 Queue Performance

## Average Queue Length
Maximum queue length = 2 jobs

```
WIP_Q = 1·P2 + 2·P3 ≈ 0.95 jobs
```

---

## Queue Cycle Time

Method 1:
```
CTQ = CT − E[TS]
```
```
CTQ ≈ 0.537 − 0.25 = 0.287 days
```

Method 2:
```
CTQ = WIP_Q / TH ≈ 0.287 days
```

---

# 3.2.12 Summary of Results

| Metric | Value |
|------|------|
| WIP (system) | 1.776 jobs |
| WIP (queue) | 0.95 jobs |
| Throughput | 3.305 jobs/day |
| Cycle Time | 0.537 days |
| Queue Cycle Time | 0.287 days |

---

# 3.2.13 Key Takeaways

- Limited systems allow **exact analytical solutions**.
- State probabilities are central to performance evaluation.
- Throughput is reduced due to **job rejection**.
- Little’s Law still applies using **effective throughput**.
- This example is the foundation for **unlimited system models**.

------------------------------------------------------------------------------------------------------------------

3) MG1, GG1, GGc

# 3.6 M/G/1, G/G/1 and G/G/c Systems

This chapter generalizes queueing models by **relaxing the exponential assumption** on arrival and/or processing times.
Instead of exact state-diagram solutions, we rely on **approximations** based on variability.

---

## 3.6.1 From Exponential to General Distributions

Up to now, we analyzed systems with:
- exponential inter-arrival times,
- exponential processing times.

We now consider:
- **M/G/1**: exponential arrivals, general service times
- **G/G/1**: general arrivals, general service times
- **G/G/c**: general arrivals, general service times, *c* parallel machines

For general distributions, the **mean alone is not sufficient**:
- we also need the **variance** or the **coefficient of variation**.

---

## 3.6.2 Notation and Variability

### Arrival Process
- Arrival rate:
```
λ
```
- Mean inter-arrival time:
```
E[T_A] = 1 / λ
```
- Squared coefficient of variation:
```
C_A² = Var(T_A) / E[T_A]²
```

---

### Processing Time
- Processing rate:
```
μ
```
- Mean processing time:
```
E[T_S] = 1 / μ
```
- Standard deviation:
```
σ_S
```
- Squared coefficient of variation:
```
C_S² = σ_S² / E[T_S]²
```

For exponential distributions:
```
C_A² = C_S² = 1
```

---

## 3.6.3 Utilization

### Single Machine
```
U = λ / μ = λ · E[T_S]
```

### c Parallel Machines
```
U = λ / (c · μ)
```

Utilization refers to the **whole workstation**, not to a single machine.

---

## 3.6.4 M/G/1 System – Pollaczek–Khinchine Formula

For an **M/G/1** system (unlimited queue, one machine):

### Total WIP
```
WIP =
λ/μ
+ λ² · σ_S² / (2 · (1 − λ/μ))
```

This formula is **given**, not derived.

---

### Queue WIP
Since:
```
WIP = WIP_Q + U
```

We obtain:
```
WIP_Q =
λ² · E[T_S]² · (1 + C_S²)
--------------------------------
2 · (1 − U)
```

---

### Cycle Time in Queue
Using Little’s Law:
```
CTQ = WIP_Q / λ
```

After simplification:
```
CTQ =
(1 + C_S²)/2 · U/(1 − U) · E[T_S]
```

---

## 3.6.5 Interpretation of the M/G/1 Formula

- The structure is identical to **M/M/1**
- The difference is the **variability factor**:
```
(1 + C_S²)/2
```

Cases:
- `C_S² = 1` → M/M/1
- `C_S² < 1` → less variability → lower waiting
- `C_S² > 1` → more variability → higher waiting

---

## 3.6.6 G/G/1 System – Kingman (VUT) Approximation

If arrivals are also **general**:

### Cycle Time in Queue
```
CTQ ≈
(C_A² + C_S²)/2 · U/(1 − U) · E[T_S]
```

This is known as:
- **Kingman approximation**
- **VUT equation**:
  - **V**ariability
  - **U**tilization
  - **T**ime

---

### Total Cycle Time
```
CT = CTQ + E[T_S]
```

⚠️ These formulas are **approximations**, not exact values.

---

## 3.6.7 Example – G/G/1 System

### Given
- Mean inter-arrival time:
```
E[T_A] = 15 min
σ_A = 30 min
```
- Mean processing time:
```
E[T_S] = 12 min
```
- Erlang-4 processing time:
```
C_S² = 1 / 4 = 0.25
```

---

### Variability
```
C_A² = (30 / 15)² = 4
```

---

### Utilization
```
U = E[T_S] / E[T_A] = 12 / 15 = 0.8
```

---

### Cycle Time in Queue
```
CTQ =
(4 + 0.25)/2 · 0.8/0.2 · 0.2
≈ 1.7 hours
```

---

## 3.6.8 Performance Measures

Once `CTQ` is known:

- Total cycle time:
```
CT = CTQ + E[T_S]
```

- Throughput:
```
TH = λ
```

- WIP:
```
WIP = λ · CT
```

- Queue WIP:
```
WIP_Q = λ · CTQ
```

---

## 3.6.9 High Variability Example

Given:
- `U ≈ 0.95`
- `C_S² = 2.5`

Results:
- Very large `CTQ`
- Very large `WIP`

Interpretation:
> **High utilization + high variability ⇒ explosion of waiting and WIP**

---

## 3.6.10 Extension to G/G/c Systems

For **parallel machines**, the Kingman approximation is extended.

### Cycle Time in Queue
```
CTQ ≈
(C_A² + C_S²)/2
· [ U^(√(2c+2) − 1) / (c · (1 − U)) ]
· E[T_S]
```

This generalizes:
- M/M/1
- M/M/c
- G/G/1
- G/G/c

---

## 3.6.11 Key Takeaways

- Exact solutions require exponential assumptions
- General distributions require approximations
- Variability strongly affects performance
- The **VUT equation** is the core tool
- One general formula covers all special cases

------------------------------------------------------------------------------------------------------------------

4) MMc, NON IDENTICAL SERVICE RATE

# 3.4 M/M/c Systems with Non‑Identical Service Rates

## 3.4.1 Scope of the Lesson
This section extends queueing analysis from **M/M/1** to **M/M/c** systems and then addresses the realistic case of **non‑identical parallel machines**.

Assumptions:
- exponential inter‑arrival times,
- exponential processing times,
- parallel servers at the same workstation.

The focus is on:
- state diagram construction,
- balance equations,
- computation of WIP, throughput, cycle time, and utilization,
- comparison with simulation results.

---

# 3.4.2 Review: M/M/c with Identical Machines

## System Description
- Arrival rate: λ  
- c identical machines  
- Service rate of each machine: μ  

Total service capacity:
```
μ_total = c · μ
```

---

## State Diagram Logic
- State *n*: number of jobs in the system.
- Forward transitions (arrivals): rate λ.
- Backward transitions (service completions):
  - for n < c → n · μ
  - for n ≥ c → c · μ

---

## Queue Cycle Time Formula (Identical Machines)
For M/M/1:
```
CTQ = U / (1 − U) · E[TS]
```

For M/M/c:
```
CTQ = (U^(√(2c+2) − 1) / c) · CTQ(M/M/1)
```

---

# 3.4.3 Non‑Identical Parallel Machines

## Assignment Rules
- First arriving job goes to the **fastest machine**.
- If only one machine is idle, the job goes to the idle one.
- Jobs do not switch machines once assigned.

Parameters:
- λ (arrival rate)
- μ (fast machine)
- γ (slow machine), γ < μ

---

# 3.4.4 Limited System with Two Machines

## States
- 0, 1F, 1S, 2, 3, 4

Arrivals blocked in state 4.

---

## Balance Equations (Structure)
```
P0·λ = P1F·μ + P1S·γ
P1F·λ = P2·γ
P1S·λ = P2·μ
Σ Pi = 1
```

---

# 3.4.5 Numerical Example

Given:
- λ = 3 jobs/day
- μ = 3 jobs/day
- γ = 2 jobs/day
- WIPmax = 4

Results:
- WIP ≈ 1.36 jobs
- TH ≈ 2.79 jobs/day
- CT ≈ 0.49 days
- Utilization ≈ 55%

---

# 3.4.6 Key Takeaways
- Identical vs non‑identical servers require different models.
- State diagrams are mandatory for non‑identical machines.
- Limited systems reduce throughput via rejection.
- Simulation validates analytical models.

------------------------------------------------------------------------------------------------------------------

5) QUEUING SYSTEM, KENDALL NOTION, MM1 FORMULA

# 3.3 Queuing Systems – Kendall Notation and M/M/1 Formula

## 3.3.1 Introduction to Queueing Theory
Queueing theory was first developed by **A. K. Erlang (1917)** to analyze waiting times in telephone systems.
Today it is applied to many contexts:
- banks and post offices,
- hospitals and healthcare systems,
- transportation systems,
- production systems and workstations.

In this course, queueing theory is applied to **production systems**, where jobs arrive at workstations, wait in queues, and are processed by machines.

---

# 3.3.2 Elements of a Queueing System

A queueing system consists of three main components:

## Arrival Process
- Describes how jobs arrive at the system.
- Characterized by:
  - arrival rate (λ),
  - inter-arrival time distribution.
- Jobs may arrive individually or in batches.

## Service Process
- Describes how jobs are processed.
- Characterized by:
  - processing rate (μ),
  - processing time distribution.
- One or more **parallel machines** may exist.

## Queue
- Place where jobs wait if machines are busy.
- Can be:
  - unlimited,
  - limited (maximum number of jobs allowed).
- Service order (FIFO, LIFO, etc.) is not relevant for this course.

---

# 3.3.3 Limited vs Unlimited Systems fileciteturn11file0

- **Unlimited system**: no limit on queue length.
- **Limited system**: a maximum number of jobs is allowed in the system.
  - If the system is full, arriving jobs are rejected.

Each **workstation** is modeled as:
- one queue,
- one or more parallel machines.

---

# 3.3.4 Kendall Notation

A queueing system is summarized using **Kendall notation**:

```
A / S / m / K / discipline
```

Where:
- **A**: arrival process distribution
- **S**: service process distribution
- **m**: number of parallel machines
- **K**: maximum number of jobs in the system
- **discipline**: queue rule (usually omitted)

---

## Distribution Symbols
- **M**: Markovian (exponential distribution)
- **G**: General distribution
- **D**: Deterministic
- **Eₖ**: Erlang distribution

Examples:
- `M/M/1` → unlimited system
- `M/M/1/3` → limited system with max 3 jobs

---

# 3.3.5 The M/M/1 System

The simplest and most important model:
- exponential inter-arrival times,
- exponential service times,
- one machine,
- unlimited queue.

Assumption:
```
λ < μ
```
(otherwise the system is unstable).

---

# 3.3.6 State Probabilities

Probability of having *n* jobs in the system:

```
Pₙ = (1 − ρ) · ρⁿ
```

Where:
```
ρ = λ / μ
```
is the **utilization factor**.

---

# 3.3.7 Performance Measures for M/M/1

## Utilization
```
U = ρ = λ / μ
```

## Throughput
```
TH = λ
```

---

## Work In Process (WIP)
```
WIP = ρ / (1 − ρ)
```

---

## Cycle Time
Using Little’s Law:
```
CT = WIP / TH = 1 / (μ − λ)
```

Equivalent form:
```
CT = E[TS] / (1 − U)
```

---

## Queue Cycle Time
```
CTQ = CT − E[TS]
```

---

## Queue WIP
```
WIP_Q = U² / (1 − U)
```

---

# 3.3.8 Interpretation

- As utilization approaches 1:
  - waiting times grow rapidly,
  - WIP explodes.
- High utilization without variability reduction leads to congestion.
- These formulas are **valid only for M/M/1 systems**.

---

# 3.3.9 Example (Solved)

Given:
```
λ = 4 jobs/hour
μ = 5 jobs/hour
```

Utilization:
```
U = 0.8
```

Results:
- WIP = 4 jobs
- CT = 1 hour
- CTQ = 0.8 hours
- Probability server idle = 1 − U = 0.2

---

# 3.3.10 Key Takeaways
- Kendall notation compactly describes queueing systems.
- M/M/1 is the reference model for queueing theory.
- Performance depends strongly on utilization.
- These formulas form the basis for more complex models.

------------------------------------------------------------------------------------------------------------------

6) VARIABILITY, MODEL SIMULATION

# 3.1 Variability and Model Simulation

## 3.1.1 From Deterministic to Stochastic Models
In earlier lessons, production systems were analyzed using deterministic times to introduce KPIs and their relationships.  
However, deterministic models are not sufficient to describe real systems.

From this lesson onward, **variability** is explicitly introduced by modeling:
- arrival times,
- processing times,
as random variables.

---

# 3.1.2 Variability in Production Systems

## Definition
Variability is the departure from regular and predictable behavior of a process.

It mainly affects:
- inter-arrival times,
- processing times.

---

## Sources of Variability
Common sources include:
- machine failures,
- material shortages,
- operator availability and skill differences,
- material handling,
- product variety.

---

# 3.1.3 Random Variables
Arrival and processing times are modeled as random variables characterized by:
- distribution type,
- mean value (μ),
- variance (σ²),
- standard deviation (σ).

---

# 3.1.4 Coefficient of Variation

The coefficient of variation is defined as:
```
C = σ / μ
```
and measures variability relative to the mean.

### Classification
- Low variability: C < 0.75
- Moderate variability: 0.75 ≤ C ≤ 1.33
- High variability: C > 1.33

---

# 3.1.5 Example: Travel Times
Comparing two commuting processes shows that standard deviation alone is misleading.  
The coefficient of variation correctly captures relative variability.

---

# 3.1.6 Variability and Queues
Without variability:
- queues are either always empty or diverge to infinity.

With variability:
- average waiting times and WIP are finite,
- queueing theory becomes applicable.

---

# 3.1.7 Single Workstation Behavior

Assume:
- processing time = 10 minutes (constant).

If:
- inter-arrival time > processing time → no queue,
- inter-arrival time = processing time → utilization = 1, no queue,
- inter-arrival time < processing time → infinite queue.

---

# 3.1.8 Effect of Variability
Introducing variability in arrivals causes:
- idle times and congestion,
- formation of queues,
- finite average waiting times.

---

# 3.1.9 Utilization

Utilization is defined as:
```
U = E[TS] / E[TA]
```

With variability, higher utilization increases the probability of congestion.

---

# 3.1.10 Trade-off
High utilization leads to high waiting times.  
The only way to achieve both high utilization and low waiting times is to **reduce variability**.

---

# 3.1.11 Simulation Model
A basic simulation includes:
- source,
- queue,
- processor.

Simulation confirms analytical results.

---

# 3.1.12 Limited Systems
When queue capacity is limited:
- blocking occurs,
- WIP is bounded,
- simulation matches analytical formulas.

---

# 3.1.13 Key Takeaways
- Variability causes queues.
- Coefficient of variation measures variability correctly.
- Reducing variability improves performance.

