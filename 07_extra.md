1) BATCH LINE EXERCISE

# 7.4 Batch Line Exercise – Complete Worked Example

This section provides a **full worked example** of a **production line with batching**, combining:
- parallel machines,
- machine breakdowns,
- transport batching,
- downstream variability propagation.

The exercise integrates concepts from Chapters **3, 4, 5, and 7**.

---

## System Overview

The production system consists of **four workstations in series**:

1. **WS1** – Three parallel machines  
2. **WS2** – Single machine with breakdowns  
3. **WS3** – Transport batching (batch size k = 40)  
4. **WS4** – Single downstream workstation  

External arrivals:
```
λ = 5 jobs/hour
```

---

## Workstation 1 – Parallel Machines (G/G/3)

### Processing Time
- Mean:
```
E[TS₁] = 0.5 hours
```
- Standard deviation:
```
σ₁ = 15 minutes = 0.25 hours
```
- Variability:
```
C_S1² = (0.25 / 0.5)² = 0.25
```

### Utilization
```
U₁ = λ · E[TS₁] / 3 = 5 · 0.5 / 3 ≈ 0.83
```

### Cycle Time
Using the approximation for **G/G/c** systems:
```
CT₁ ≈ 1.63 hours
```

### Departure Variability
```
C_D1² ≈ 0.70
```

---

## Workstation 2 – Machine with Breakdowns

### Natural Processing Time
```
E[TS₂] = 8 minutes = 0.133 hours
C_S2² = 1
```

### Breakdown Data
- Mean time between failures:
```
E[F] = 60 minutes = 1 hour
```
- Mean repair time:
```
E[R] = 8 minutes = 0.133 hours
```
- Repair time variability:
```
C_R² = 1
```

### Availability
```
A = E[F] / (E[F] + E[R]) = 1 / (1 + 0.133) ≈ 0.88
```

### Effective Processing Time
```
E[TE₂] = E[TS₂] / A ≈ 0.15 hours
```

### Effective Variability
```
C_E2² ≈ 1.13
```

### Utilization
```
U₂ = λ · E[TE₂] = 5 · 0.15 = 0.75
```

### Cycle Time
```
CT₂ ≈ 0.57 hours
```

### Departure Variability
```
C_D2² ≈ 0.94
```

---

## Transport Batching After WS2

### Batch Size
```
k = 40
```

### Batch Forming Time
```
CT_form = (k − 1)/2 · (1 / λ) = 39/2 · 0.2 ≈ 3.9 hours
```

---

## Workstation 3 – Processing After Transport Batching

### Processing Time
```
E[TS₃] = 8 minutes = 0.133 hours
C_S3² = 1
```

### Utilization
```
U₃ = λ · E[TS₃] = 5 · 0.133 ≈ 0.67
```

### Cycle Time (Batching for Transport)
```
CT₃ ≈ 6.89 hours
```

### Departure Variability
```
C_D3² ≈ 5.30
```

---

## Workstation 4 – Downstream Single Machine

### Processing Time
```
E[TS₄] = 10 minutes = 0.167 hours
C_S4² = 1
```

### Utilization
```
U₄ = λ · E[TS₄] = 5 · 0.167 ≈ 0.83
```

### Arrival Variability
```
C_A4² = C_D3² ≈ 5.30
```

### Cycle Time
```
CT₄ ≈ 2.79 hours
```

---

## Total System Performance

### Total Cycle Time
Since the system is a **serial line**:
```
CT_total = CT₁ + CT₂ + CT₃ + CT₄
```

```
CT_total ≈ 11.2 hours
```

Transport time is **not included**.  
If transport time is known, it can be added directly.

---

## Key Takeaways

- Batch forming time can dominate total cycle time.
- Batching does **not** change utilization but greatly increases CT.
- Variability explodes downstream after batching.
- All effects must be modeled explicitly.
- This exercise integrates **parallel machines, breakdowns, batching, and flow variability**.

--------------------------------------------------------------------------------------------------------------------

2) BATCH SERVICE

# 7.3 Batch Service (Batch Machines)

## 7.3.1 Introduction

After:
- batching for transport
- batching for setup reduction

we now consider the third case:

> **Batch service**, where the entire batch is processed simultaneously.

Typical example:
- ovens
- furnaces
- heat-treatment chambers
- washing machines

Items arrive individually, batches are formed, and the **whole batch is processed at once**.

---

## 7.3.2 System Structure

1. Items arrive one at a time
2. A batch of size **k** is formed
3. Batches wait in queue
4. The workstation processes the **entire batch simultaneously**

Key difference from setup batching:
- processing time refers to the **whole batch**, not per item.

---

## 7.3.3 Input Parameters

### Individual Arrival Parameters
- Arrival rate:
```
λ_i
```
- Squared coefficient of variation:
```
C_A,i²
```

### Batch Parameters
- Batch size:
```
k
```
- Mean batch processing time:
```
E[T_S,batch]
```
- Processing variability:
```
C_S,batch²
```

---

## 7.3.4 Cycle Time Derivation

Three components contribute to cycle time of an individual item:

### 1. Batch Forming Time
If items arrive individually:
```
CT_form = (k − 1)/2 · E[T_A,i]
```

If batches arrive already formed:
```
CT_form = 0
```

---

### 2. Waiting Time in Queue (Batch Level)

Arrival variability of batches:
```
C_A,batch² = C_A,i² / k
```

Queue cycle time (VUT applied to batches):
```
CTQ_batch ≈ (C_A,batch² + C_S,batch²)/2 · U/(1 − U) · E[T_S,batch]
```

---

### 3. Processing Time

Since the entire batch is processed simultaneously:

Each item experiences the same processing time:
```
E[T_S,batch]
```

---

## 7.3.5 Total Cycle Time (Individual Item)

If items arrive individually:

```
CT =
(k − 1)/2 · E[T_A,i]
+ (C_A,i²/k + C_S,batch²)/2 · U/(1 − U) · E[T_S,batch]
+ E[T_S,batch]
```

If batches arrive already formed:

```
CT =
(C_A,batch² + C_S,batch²)/2 · U/(1 − U) · E[T_S,batch]
+ E[T_S,batch]
```

---

## 7.3.6 Departure Variability

### Departure Variability of Batches

Use standard departure formula:

```
C_D,batch² ≈ (1 − U²)·C_A,batch² + U²·C_S,batch²
```

---

### Departure Variability of Individual Items

If after processing items leave individually:

```
C_D,item² = k · C_D,batch² + (k − 1)
```

If batches move downstream:

```
C_D,next = C_D,batch²
```

This distinction is essential for network analysis.

---

## 7.3.7 Worked Example

### Given
- Batch size:
```
k = 5
```
- Arrival rate of batches:
```
λ_batch = 3 batches/hour
```
- Arrival variability:
```
C_A,batch² = 0.75
```
- Processing variability:
```
C_S,batch² = 0.75
```
- Utilization:
```
U = 0.84
```

---

### Step 1 – Processing Time of Batch

From utilization:

```
U = λ_batch · E[T_S,batch]
```

```
E[T_S,batch] = U / λ_batch = 0.84 / 3 = 0.28 hours
```

```
= 16.8 minutes
```

---

### Step 2 – Cycle Time

No forming time (batches already formed):

```
CT =
(0.75 + 0.75)/2 · 0.84/(1 − 0.84) · 0.28
+ 0.28
```

```
CT ≈ 1.95 hours
```

---

### Step 3 – Departure Variability (Batch)

Using departure formula:

```
C_D,batch² = 0.75
```

---

### Step 4 – Departure Variability (Individual Items)

```
C_D,item² = 5 · 0.75 + 4 = 7.75
```

This value must be used if items move individually downstream.

---

## 7.3.8 Key Takeaways

- Batch service processes entire batches simultaneously.
- Cycle time includes:
  - forming time (if applicable)
  - queueing time (batch level)
  - batch processing time
- Departure variability depends on:
  - whether flow remains in batches
  - or splits into individual items
- Batch machines can dramatically increase variability downstream.

3) BATCHING FOR SETUP REDUCTION

# 7.2 Batching for Setup Reduction

## 7.2.1 Motivation
The second form of batching is **batching for setup reduction**.

Unlike transport batching:
- items are still processed **individually**,
- but a **setup time** is incurred **once per batch**, not per item.

Batching is therefore used to **amortize setup times** over multiple items.

---

## 7.2.2 System Structure

The system operates as follows:

1. Individual items arrive
2. Items are grouped into batches of size **k**
3. Batches wait in queue at the workstation
4. A **setup** is performed once per batch
5. Items in the batch are processed one by one

Transport time is neglected, but:
- batch forming time,
- batch queueing time,
- setup time,
- processing time  
all contribute to cycle time.

---

## 7.2.3 Input Parameters

### Individual Item Parameters
- Average processing time:
```
E[TS_i]
```
- Processing-time variability:
```
C_S,i²
```

### Setup Parameters
- Average setup time:
```
E[R]
```
- Setup-time variability:
```
C_R²
```

### Arrival Parameters
- Arrival rate of individuals:
```
λ_i
```
- Arrival variability:
```
C_A,i²
```

### Batch Size
```
k
```

---

## 7.2.4 Processing Time of a Batch

The processing time of a batch is:
```
TS_batch = R + Σ_{j=1}^k TS_i,j
```

### Mean Processing Time
```
E[TS_batch] = E[R] + k · E[TS_i]
```

---

### Variability of Batch Processing Time
The variance is:
```
Var(TS_batch) = Var(R) + k · Var(TS_i)
```

Using squared coefficients of variation:
```
C_S,batch² =
[ C_R² · E[R]² + k · C_S,i² · E[TS_i]² ]
/ (E[R] + k·E[TS_i])²
```

---

## 7.2.5 Utilization

Utilization is computed **per individual item**, not per batch.

Average processing time per item:
```
E[TS_eff] = E[R]/k + E[TS_i]
```

Utilization:
```
U = λ_i · (E[R]/k + E[TS_i])
```

The utilization depends on **k**.

---

## 7.2.6 Stability Condition
To avoid infinite queues:
```
U < 1
```

This condition determines the **minimum admissible batch size**.

---

## 7.2.7 Batch Forming Time
As in transport batching, items wait to form a batch.

Average batch forming time:
```
CT_form = (k − 1)/2 · E[T_A,i]
```

---

## 7.2.8 Queueing Time of Batches

Batches queue at the workstation.

Arrival variability of batches:
```
C_A,batch² = C_A,i² / k
```

Queue cycle time (VUT on batches):
```
CTQ_batch ≈ (C_A,batch² + C_S,batch²)/2 · U/(1 − U) · E[TS_batch]
```

---

## 7.2.9 Setup and Processing Delay

All items in the batch wait for:
- the setup time
- the processing of previous items

Average internal delay:
```
CT_delay = E[R] + (k − 1)/2 · E[TS_i]
```

---

## 7.2.10 Total Cycle Time (Individual Item)

The average cycle time of an item is:

```
CT =
(k − 1)/2 · E[T_A,i]
+ (C_A,i²/k + C_S,batch²)/2 · U/(1 − U) · (E[R] + k·E[TS_i])
+ E[R]
+ (k − 1)/2 · E[TS_i]
+ E[TS_i]
```

This is the **reference formula** for batching for setup reduction.

---

## 7.2.11 Worked Example – Optimal Batch Size

### Given
- Individual processing time:
```
E[TS_i] = 0.1 h
C_S,i² = 1.5
```
- Setup time:
```
E[R] = 0.2 h
C_R² = 1
```
- Arrival process:
```
λ_i = 5.66 items/h
E[T_A,i] = 0.1765 h
C_A,i² = 3
```

---

## Step 1 – Utilization Constraint

Utilization:
```
U = 5.66 · (0.2/k + 0.1)
```

Stability condition:
```
U < 1  →  k ≥ 3
```

Admissible batch sizes:
```
k = 3, 4, 5, ...
```

---

## Step 2 – Cycle Time Evaluation

Cycle time is computed for increasing values of **k** using the formula above.

Results:

| Batch size k | Cycle time (h) |
|--------------|----------------|
| 3 | 6.24 |
| 4 | 2.40 |
| 5 | 2.02 |
| 6 | 1.86 |
| 7 | ↑ |
| 8 | ↑ |

---

## Step 3 – Optimal Batch Size

The cycle time:
- decreases initially as setup time is amortized,
- increases for large k due to batch waiting and internal delays.

**Optimal batch size**:
```
k* = 6
```

---

## 7.2.12 Key Takeaways
- Batching for setup reduction amortizes setup times.
- Utilization depends on batch size.
- Small k → setup dominates.
- Large k → waiting dominates.
- An optimal batch size minimizing cycle time exists.

-----------------------------------------------------------------------------------------------------------------------

4) BATCHING FOR TRANSPORT

# 7.1 Batching for Transport

## 7.1.1 Motivation
So far, items were assumed to **move one by one** between workstations.
In real manufacturing systems, this is often unrealistic.

Items are frequently **grouped into batches** for three main reasons:
1. **Transport batching**
2. **Setup batching**
3. **Multiple service capacity (batch machines)**

This section focuses on **batching for transport**.

---

## 7.1.2 Why Batching for Transport Is Used
Transport batching is adopted when:
- workstations are physically distant,
- material handling devices cannot move single items efficiently,
- items must be grouped before being transferred.

In this case:
- processing is still **individual**,
- transport happens **in batches**.

Transport time itself is neglected, but **waiting for batch formation is not**.

---

## 7.1.3 Effect of Batching on Performance
Batching:
- increases **cycle time**,
- increases **WIP**,
- introduces additional waiting components.

Therefore, new cycle-time formulas are required.

---

## 7.1.4 System Representation

Structure:
1. Upstream workstation processes items individually
2. Items wait to **form a batch of size k**
3. Batch is transported
4. Downstream workstation receives **batches**
5. Items are processed individually again

Three components contribute to the cycle time:
1. Batch forming time
2. Batch waiting time in queue
3. Processing-time delay within the batch

---

## 7.1.5 Arrival Parameters of Batches

Let:
- individual departure rate:
```
λ_i
```
- average inter-departure time:
```
E[T_D]
```
- squared coefficient of variation:
```
C_D²
```

### Batch Inter-arrival Time
A batch of size *k* is formed by *k* individual items:
```
T_A^B = T_{D,1} + T_{D,2} + ... + T_{D,k}
```

Mean:
```
E[T_A^B] = k · E[T_D]
```

Arrival rate:
```
λ_B = λ_i / k
```

---

### Variability of Batch Arrivals
Variance:
```
Var(T_A^B) = k · Var(T_D)
```

Squared coefficient of variation:
```
C_A,B² = C_D² / k
```

---

## 7.1.6 Batch Forming Time

Each item waits until the batch is complete.

Average batch forming time:
```
CT_form = (k − 1)/2 · E[T_D]
```

This is the **first contribution** to cycle time.

---

## 7.1.7 Batch Waiting Time in Queue

Batches wait in queue at the downstream workstation.

Queue cycle time (VUT applied to batches):
```
CTQ_B ≈ (C_A,B² + C_S,B²)/2 · U/(1 − U) · E[T_S,B]
```

Where:
- utilization **U** is the same as for individual items
- batch processing time:
```
E[T_S,B] = k · E[T_S]
```
- batch processing variability:
```
C_S,B² = C_S² / k
```

---

## 7.1.8 Processing-Time Delay within the Batch

Items inside a batch are processed one by one.

Average delay:
```
CT_delay = (k − 1)/2 · E[T_S]
```

---

## 7.1.9 Total Cycle Time with Transport Batching

Total average cycle time of an individual item:
```
CT =
(k − 1)/2 · E[T_D]
+ (C_D²/k + C_S²)/2 · U/(1 − U) · E[T_S]
+ (k − 1)/2 · E[T_S]
+ E[T_S]
```

---

## 7.1.10 Case: Items Arriving Directly in Batches
If items arrive already batched:
- no batch forming time
- arrival variability differs

Cycle time simplifies to:
```
CT =
(C_A,B² + C_S²)/2 · U/(1 − U) · E[T_S]
+ (k + 1)/2 · E[T_S]
```

---

## 7.1.11 Departure Variability with Batching

Batching affects departure variability.

Departure variability from downstream workstation:
```
C_D,j² =
k · C_A,B² · (1 − U_j²)
+ (k − 1) · (1 − U_j²)
+ U_j² · C_S,j²
```

This variability propagates downstream.

---

## 7.1.12 Worked Example (Summary)

Given:
- λ = 3 jobs/hour
- E[T_S,1] = 0.5 h,  C_S1² = 2
- E[T_S,2] = 0.25 h, C_S2² = 1.5
- Batch size:
```
k = 4
```

Utilization at WS2:
```
U = 3 · 0.25 = 0.75
```

Cycle time at WS2:
```
CT ≈ 2.44 hours
```

Departure variability:
```
C_D² ≈ 1.91
```

---

## 7.1.13 Key Takeaways
- Transport batching increases cycle time and WIP
- Batch size *k* has a strong impact on performance
- Utilization is unchanged, but variability increases
- Batching must be explicitly modeled
