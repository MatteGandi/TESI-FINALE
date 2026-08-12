1) EXERCISE

# 4.3 Exercises – Machine Breakdowns and Queueing Performance

This section collects and **solves step by step** the exercises related to **machine breakdowns**, **effective processing time**, and **queueing performance**.

The exercises must be addressed **in order**:
1. Exercise 1  
2. Exercise 3  
3. Exercise 2 (most complex – limited system)

---

## Exercise 1 – Effective Processing Time Parameters

### Given
- Natural processing time:
```
E[TS] = 3 hours
C_S² = 2
```
- Time between failures:
```
E[F] = 7 hours
C_F² = 1
```
- Repair time:
```
E[R] = 1 hour
C_R² = 1
```

All distributions are exponential unless otherwise specified.

---

### Step 1 – Availability
```
A = E[F] / (E[F] + E[R]) = 7 / (7 + 1) = 0.875
```

---

### Step 2 – Effective Processing Time
```
E[TE] = E[TS] / A = 3 / 0.875 ≈ 3.43 hours
```

---

### Step 3 – Effective Variability
```
C_E² = C_S² + (1 + C_R²) · A · (1 − A) · (E[R] / E[TS])
```
```
C_E² = 2 + (1 + 1) · 0.875 · 0.125 · (1 / 3) ≈ 2.073
```

---

### Step 4 – Variance of Effective Processing Time
```
Var(TE) = C_E² · E[TE]² ≈ 24.39 hours²
```

---

## Exercise 3 – M/M/1 with Breakdowns (Unlimited System)

### Given
- Arrival rate:
```
λ = 5 jobs/hour
```
- Service rate:
```
μ = 7 jobs/hour
```
- Breakdown rate:
```
α = 1 / hour
```
- Mean repair time:
```
E[R] = 15 minutes = 0.25 hours
```
- All distributions exponential:
```
C_A² = C_S² = C_R² = 1
```

---

### Step 1 – Availability
```
A = 1 / (1 + 0.25) = 0.8
```

---

### Step 2 – Effective Processing Time
```
E[TS] = 1 / μ = 0.143 hours
E[TE] = E[TS] / A ≈ 0.18 hours
```

---

### Step 3 – Effective Variability
```
C_E² = 1 + (1 + 1) · 0.8 · 0.2 · (0.25 / 0.143) ≈ 1.56
```

---

### Step 4 – Utilization
```
U = λ · E[TE] = 5 · 0.18 ≈ 0.9
```

---

### Step 5 – Queue Cycle Time (VUT)
```
CTQ ≈ (C_A² + C_E²)/2 · U/(1 − U) · E[TE]
CTQ ≈ 2.07 hours
```

---

### Step 6 – Total Cycle Time
```
CT = CTQ + E[TE] ≈ 2.25 hours
```

---

### Step 7 – Throughput and WIP
```
TH = λ = 5 jobs/hour
WIP = TH · CT ≈ 11.25 jobs
```

---

## Exercise 2 – M/M/1/3 System with Breakdowns (Limited System)

### Given
- Arrival rate:
```
λ = 5 jobs/hour
```
- Service rate:
```
μ = 6 jobs/hour
```
- Breakdown rate:
```
α = 1 / hour
```
- Repair rate:
```
β = 4 / hour
```
- Maximum WIP:
```
K = 3
```

---

## State Description
Each state is defined by:
- number of jobs in the system
- machine condition: Processing (P) or Breakdown (B)

States:
```
0
1P, 1B
2P, 2B
3P, 3B
```

Arrivals are blocked in states **3P** and **3B**.

---

## Balance Equations (Structure)
```
λP0 = μP1P
(μ + λ + α)P1P = λP0 + μP2P + βP1B
(β + λ)P1B = αP1P
...
Σ Pi = 1
```

The system is solved numerically.

---

## Steady-State Probabilities (Results)
```
P0  = 0.138
P1P = 0.061
P1B = 0.056
P2P = 0.236
P2B = 0.028
P3P = 0.330
P3B = 0.079
```

---

## Machine States
- Idle:
```
P_idle = P0 = 0.138
```
- Processing:
```
P_proc = P1P + P2P + P3P = 0.739
```
- Breakdown:
```
P_down = P1B + P2B + P3B = 0.121
```

---

## Performance Measures

### Work In Process
```
WIP = 1(P1P + P1B) + 2(P2P + P2B) + 3(P3P + P3B)
WIP ≈ 1.94 jobs
```

---

### Queue WIP
```
WIP_Q = 1(P2P + P2B) + 2(P3P + P3B)
WIP_Q ≈ 1.08 jobs
```

---

### Throughput
```
TH = λ · (1 − P3P − P3B) ≈ 2.96 jobs/hour
```

---

### Cycle Time
```
CT = WIP / TH ≈ 0.66 hours
```

---

## Key Takeaways
- Effective parameters must be computed **before** queueing formulas.
- Breakdowns strongly affect performance at high utilization.
- Limited systems require **state-based analysis**.
- Throughput is reduced by blocking.

------------------------------------------------------------------------------------------------------------------

2) INTRODUCTION, NATURAL PROCESSING TIME

# 4.1 Introduction to Variability of Processing Time
## Natural Processing Time Variability

## 4.1.1 Connection with the VUT (Kingman) Equation
We recall the queue cycle time approximation for a **G/G/1** system:

```
CTQ ≈ (C_A² + C_S²)/2 · U/(1 − U) · E[TS]
```

Where:
- C_A² = squared coefficient of variation of inter-arrival times
- C_S² = squared coefficient of variation of processing times
- U = utilization
- E[TS] = average processing time

The objective is to **minimize CTQ**, i.e. the average waiting time in queue.

---

## 4.1.2 Levers for Reducing Queue Cycle Time
From the VUT equation, CTQ can be reduced by:
1. Reducing utilization U
2. Reducing variability (C_A² or C_S²)

Reducing variability has an effect equivalent to reducing utilization, but **without reducing throughput**.

---

## 4.1.3 Numerical Example: Variability vs Utilization

Given:
- C_A² = 1
- C_S² = 1
- U = 0.8
- E[TS] = 2 hours

Queue cycle time:
```
CTQ = (1 + 1)/2 · 0.8/(1 − 0.8) · 2 = 8 hours
```

### Reducing Processing Time Variability
If:
- C_S² = 0.9
- other parameters unchanged

Then:
```
CTQ = 7.6 hours
```

### Equivalent Effect via Utilization Reduction
Keeping:
- C_S² = 1

To obtain:
```
CTQ = 7.6 hours
```

Required utilization:
```
U ≈ 0.792
```

**Conclusion:**  
Reducing variability is equivalent to reducing utilization, but superior because capacity is preserved.

---

## 4.1.4 Graphical Interpretation
- As utilization increases, CTQ increases sharply.
- Reducing variability shifts the CTQ–U curve downward.
- This allows high utilization with lower waiting times.

---

## 4.1.5 Sources of Processing Time Variability
Main contributors:
1. Natural (intrinsic) variability
2. Breakdowns and repairs
3. Operator-related variability
4. Setups (batch-related)

This section focuses on **natural processing time variability**.

---

## 4.1.6 Definition of Natural Processing Time Variability
Natural variability is the intrinsic randomness of processing times:
- processing times differ across jobs,
- even under stable operating conditions.

This variability is captured by **C_S²**.

---

## 4.1.7 Decomposition of Processing Time

Let the total processing time be:
```
T = T₁ + T₂ + ... + Tₖ
```

Assume subprocesses are **independent and identically distributed (i.i.d.)**.

### Mean
```
E[T] = k · E[Tᵢ]
```

### Variance
```
Var(T) = k · Var(Tᵢ)
```

### Coefficient of Variation
```
C_T² = Var(T) / E[T]² = (1/k) · C_Tᵢ²
```

**Key result:**  
Increasing the number of subprocesses reduces total variability.

---

## 4.1.8 Numerical Example: Three Subtasks

Initial process:
- E[T] = 3 hours
- C_T² = 1 (exponential)

Three identical subtasks:
- E[Tᵢ] = 1 hour
- Var(Tᵢ) = 3
- C_Tᵢ² = 3

### Variability Reduction at Subtask Level
If subtask variability is reduced to:
```
C_Tᵢ² = 1
```

Then:
```
Var(Tᵢ) = 1
Var(T) = 3
C_T² = 3 / 9 = 1/3
```

Total variability is reduced by a factor of three.

---

## 4.1.9 Effect on System Performance
Reducing variability of subprocesses:
- does not change average processing time,
- significantly reduces total variability,
- reduces CTQ through the VUT equation.

This is the **only way to reduce natural variability**.

---

## 4.1.10 Practice Exercise

Given:
- E[T] = 6 hours
- C_T² = 2
- Process composed of 4 identical subtasks

Tasks:
1. Compute E[Tᵢ] and C_Tᵢ²
2. Assume C_Tᵢ² is reduced to 2
3. Compute the new C_T²
4. Evaluate percentage improvement

---

## 4.1.11 Key Takeaways
- Natural variability is intrinsic to processes.
- It cannot be eliminated directly.
- Decomposition into subprocesses reduces variability.
- Lower variability leads to lower waiting times.
- Variability reduction is equivalent to utilization reduction, but more effective.

------------------------------------------------------------------------------------------------------------------------------------------------------------

3) MACHINE BREAKDOWNS AND EXAMPLES

# 4.2 Machine Breakdown and Processing Time Variability

## 4.2.1 Role of Machine Breakdowns
Machine breakdowns are a **second major source of processing time variability**, in addition to natural variability.

When a breakdown occurs:
- the machine stops,
- a **repair time** is required,
- the completion of the current job is delayed.

In this chapter, we assume:
- the job under processing is **not damaged**,
- after repair, processing resumes normally,
- no scrapping or rework is explicitly modeled.

Thus, breakdowns affect **time only**, not quality.

---

## 4.2.2 Natural vs Effective Processing Time

We distinguish between:
- **Natural processing time (TS)**: processing time without failures
- **Effective processing time (TE)**: processing time including breakdowns and repairs

Breakdowns introduce **additional time** due to repairs, increasing both:
- average processing time,
- processing time variability.

---

## 4.2.3 Machine Availability

Machine availability is defined as:
```
A = E[F] / (E[F] + E[R])
```

Where:
- E[F] = average time between failures
- E[R] = average repair time

Properties:
- 0 < A ≤ 1
- A = 1 → perfectly reliable machine

---

## 4.2.4 Average Effective Processing Time

The expected effective processing time is:
```
E[TE] = E[TS] / A
```

Since A ≤ 1:
```
E[TE] ≥ E[TS]
```

Breakdowns **always increase** the average processing time.

---

## 4.2.5 Effective Variability of Processing Time

Breakdowns also increase variability.
The **effective squared coefficient of variation** is:

```
C_E² = C_S² + (1 + C_R²) · A · (1 − A) · (E[R] / E[TS])
```

Where:
- C_S² = natural processing time variability
- C_R² = repair time variability
- A = availability

This formula is **given** (not derived) and will be provided in the exam.

---

## 4.2.6 How to Use Breakdown Data in Queueing Models

When breakdowns are present:
1. Compute availability A
2. Compute E[TE]
3. Compute C_E²
4. Use **E[TE]** and **C_E²** in the VUT / Kingman formula

The general queue cycle time formula becomes:
```
CTQ ≈ (C_A² + C_E²)/2 · U/(1 − U) · E[TE]
```

If no breakdowns occur:
```
C_E² = C_S²
E[TE] = E[TS]
```

---

## 4.2.7 Example 1 – Single Workstation with Breakdown

### Input Data
- Average inter-arrival time: E[TA] = 75 min
- Natural processing time: E[TS] = 58 min
- Arrival process: exponential → C_A² = 1
- Processing time: Erlang-3 → C_S² = 1/3

### Performance Without Breakdowns
Utilization:
```
U = E[TS] / E[TA] = 0.773
```

Queue cycle time (VUT):
```
CTQ ≈ 132 min
```

---

### Breakdown Data
- Mean time between failures: E[F] = 3 h
- Mean repair time: E[R] = 30 min
- Repair time std dev: σ_R = 15 min

Repair time variability:
```
C_R² = (15²) / (30²) = 0.25
```

Availability:
```
A = 3 / (3 + 0.5) ≈ 0.857
```

---

### Effective Parameters
Effective processing time:
```
E[TE] = 58 / 0.857 ≈ 67.7 min
```

New utilization:
```
U = 67.7 / 75 ≈ 0.902
```

Effective variability:
```
C_E² ≈ 0.413
```

---

### Performance With Breakdowns
Queue cycle time:
```
CTQ ≈ 441 min
```

**Conclusion:** breakdowns dramatically worsen performance, especially at high utilization.

---

## 4.2.8 Key Insight on Utilization
The closer utilization is to 1:
- the stronger the impact of breakdowns,
- the larger the increase in waiting time and WIP.

Ignoring breakdowns leads to **severely underestimated** performance measures.

---

## 4.2.9 Example 2 – Choosing Between Two Machines

Two machines have identical natural processing times:
- E[TS] = 15 min
- σ_TS = 3.35 min

Both have the **same availability** A = 0.75, but different breakdown patterns.

### Machine M1
- E[F] = 744 min
- E[R] = 248 min
- Rare but long failures

### Machine M2
- E[F] = 140 min
- E[R] = 38 min
- Frequent but short failures

---

### Comparison
- Availability: identical
- E[TE]: identical
- Utilization: identical

Difference lies in **variability**:

- M1 → high C_E² (high variability)
- M2 → moderate C_E²

---

## 4.2.10 Decision Rule
When choosing between machines:
- **lower effective variability is preferable**,
- frequent short failures are better than rare long failures,
- variability dominates average values in queueing performance.

---

## 4.2.11 Key Takeaways
- Breakdowns increase both average processing time and variability.
- Availability affects utilization and performance.
- Effective parameters must be computed **before** applying queueing formulas.
- Variability, not just availability, determines system performance.

