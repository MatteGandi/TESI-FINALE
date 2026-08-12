1) CELLULAR MANUFACTURING

# 6.3 Cellular Manufacturing (Group Technology)

## 6.3.1 Concept and Motivation
**Cellular manufacturing**, also known as **group technology**, is a production organization strategy based on **grouping products into families** and **machines into cells**.

Product similarity is **not based on geometry**, but on:
- routing similarity,
- sequence of operations,
- processing-time characteristics.

Products belong to the same family if they follow **similar operation sequences**.

---

## 6.3.2 From Functional Layout to Cellular Layout

### Functional (Process) Layout
- Machines are grouped by **type**.
- High flexibility and product variety.
- Chaotic material flow.
- High transport, WIP, and scheduling complexity.

### Cellular Layout
- Machines are grouped into **production cells**.
- Each cell processes a **family of products**.
- Mostly unidirectional and local flows.
- Reduced WIP, transport, and complexity.

---

## 6.3.3 Layout Types Overview

| Production Volume | Product Variety | Layout Type |
|------------------|-----------------|-------------|
| Low | High | Fixed-position / Project |
| Medium | Medium | Cellular manufacturing |
| High | Low | Product / Line layout |

Cellular manufacturing lies **between** job-shop and mass production.

---

## 6.3.4 Advantages of Cellular Manufacturing
Main advantages:
1. **Reduced processing time**
   - operator specialization
   - reduced setups
   - learning effects
2. **Reduced WIP and cycle time**
3. **Simplified scheduling and planning**
4. **Reduced transportation**
5. **Improved visual control and order**

---

## 6.3.5 Disadvantages of Cellular Manufacturing
Main drawbacks:
1. **Loss of economies of scale**
   - machine duplication across cells
2. **Lower flexibility under breakdowns**
   - failure may stop an entire cell
3. **Unbalanced utilization**
   - demand asymmetry across cells

Cellular layout is not universally optimal.

---

## 6.3.6 Comparative Analysis Framework
To evaluate cellular manufacturing, a **fair comparison** is required:

1. Analyze the system with a **traditional functional layout**
2. Analyze the same system with a **cellular layout**
3. Ensure **equal resource availability**
4. Compare:
   - WIP
   - cycle time
   - utilization

---

## 6.3.7 Case Study – System Description

### Products and Machines
- 4 product types
- 5 machine types (workstations)

Products 1–2:
- visit workstations 1, 2, 3

Products 3–4:
- visit workstations 3, 4, 5

Each product requires **4 operations**.

---

### Arrival Rates
External arrivals (jobs/hour):
```
γ₁ = 0.064
γ₂ = 0.096
γ₃ = 0.028
γ₄ = 0.10
```
Total arrival rate:
```
γ_total = 0.34 jobs/hour
```

---

### Processing Times
- Processing times depend on:
  - product type
  - workstation
  - position in the routing sequence
- Processing times follow **Erlang-2** distributions:
```
C_S² = 0.5
```

---

### Machines per Workstation

| WS | Machines |
|----|----------|
| 1 | 2 |
| 2 | 1 |
| 3 | 3 |
| 4 | 1 |
| 5 | 1 |

---

## 6.3.8 Traditional Layout Analysis (Summary)
Using the **general network + multi-product model**:

Results:
```
WIP_total ≈ 25.67 jobs
CT_total ≈ 75.5 hours
```

---

## 6.3.9 Cellular Manufacturing Design

### Product Families
- Cell 1: Products 1–2
- Cell 2: Products 3–4

### Machine Allocation
- Workstation 3 required in both cells
- One additional machine is purchased:
```
WS3: 4 machines (2 per cell)
```

Cells:
- Cell 1: WS1, WS2, WS3
- Cell 2: WS3, WS4, WS5

---

## 6.3.10 Cellular Layout Performance (Initial)
Results:
```
Cell 1: WIP ≈ 10.5   | CT ≈ 65.9 h
Cell 2: WIP ≈ 10.94  | CT ≈ 60.7 h
```

Total:
```
WIP_total ≈ 21.44 jobs
```

At first glance, cellular manufacturing appears superior.

---

## 6.3.11 Fair Comparison Adjustment
To ensure fairness:
- Add the same extra machine to the **traditional layout**
- Recompute performance

Updated traditional layout:
```
WIP_total ≈ 20.5 jobs
```

Conclusion:
> Without processing-time reduction, **traditional layout performs better**.

---

## 6.3.12 True Benefit of Cellular Manufacturing
The real advantage of cellular manufacturing is **processing time reduction**, due to:
- specialization
- reduced setups
- learning effects

Assume:
```
25% reduction in processing times
```

Recomputed cellular layout:
```
WIP_total ≈ 19.9 jobs
```

Now:
> **Cellular manufacturing outperforms the traditional layout.**

---

## 6.3.13 Final Conclusions
- Cellular manufacturing is beneficial **only if it reduces processing times**
- Resource duplication alone is not sufficient
- Fair comparisons are essential
- Best suited for:
  - moderate volume
  - moderate variety
  - stable product families

---

## 6.3.14 Key Takeaways
- Cellular manufacturing groups machines by product families
- Reduces flow complexity and variability
- Loses economies of scale
- Outperforms traditional layouts **only with time reductions**
- Strategic, not universal, solution

---------------------------------------------------------------------------------------------------------------------

2) EXERCISES

# 6.2 Exercises – Multiple-Product Systems

This section contains **fully worked exercises** on **multiple-product factory models**, applying the methodology introduced in Section 6.1.

The exercises show how the multi-product concept applies to:
- serial lines,
- single workstations,
- networks with feedback.

---

## Exercise 1 – Two Products on a Serial Line

### System Description
- Three workstations in series (WS1 → WS2 → WS3)
- Two product types (Type 1 and Type 2)
- All inter-arrival and processing times are **exponentially distributed**
```
C_A² = C_S² = 1
```

External arrivals:
```
γ₁ = 3 jobs/hour
γ₂ = 1 job/hour
```

---

### Processing Times

| WS | E[TS₁] (h) | E[TS₂] (h) |
|----|------------|------------|
| 1  | 0.20 | 0.20 |
| 2  | 0.15 | 0.15 |
| 3  | 0.14 | 0.25 |

---

## Step 1 – Arrival Rates
Since the system is a serial line:
```
λ₁ = λ₂ = λ₃ = γ₁ + γ₂ = 4 jobs/hour
```

---

## Step 2 – Workload and Utilization

### WS1
```
U₁ = 4 · 0.20 = 0.80
```

### WS2
```
U₂ = 4 · 0.15 = 0.60
```

### WS3
```
U₃ = 3·0.14 + 1·0.25 = 0.67
```

---

## Step 3 – Processing Parameters (Mixture)

### Average Processing Time at WS3
```
E[TS₃] = 0.67 / 4 = 0.1675 hours
```

### Processing Time Variability at WS3
```
C_S3² =
[ (3/4)·0.14²·(1+1) + (1/4)·0.25²·(1+1) ] / 0.1675² − 1
≈ 1.16
```

For WS1 and WS2:
```
C_S1² = C_S2² = 1
```

---

## Step 4 – Arrival Variability
No splitting or merging occurs:
```
C_A1² = C_A2² = C_A3² = 1
```

---

## Step 5 – Performance of Each Workstation

### WS1 (M/M/1)
```
CT₁ = (1+1)/2 · 0.8/(1−0.8) · 0.20 + 0.20 = 1.0 h
WIP₁ = 4 · 1.0 = 4 jobs
```

### WS2 (M/M/1)
```
CT₂ = (1+1)/2 · 0.6/(1−0.6) · 0.15 + 0.15 = 0.375 h
WIP₂ = 4 · 0.375 = 1.5 jobs
```

### WS3 (G/G/1)
```
CT₃ ≈ (1+1.16)/2 · 0.67/(1−0.67) · 0.1675 + 0.1675 ≈ 0.76 h
WIP₃ = 4 · 0.76 ≈ 3.04 jobs
```

---

## System Performance
```
WIP_total = 4 + 1.5 + 3.04 ≈ 8.54 jobs
CT_total = WIP_total / 4 ≈ 2.14 hours
```

---

## Cycle Time by Product Type

For product *i*:
```
CT_i = Σ_k CT_{ik}
```

Average total cycle time:
```
CT = (3/4)·CT₁ + (1/4)·CT₂
```

---

## Exercise 2 – Network with Rework

### Description
- Three workstations
- Two product types
- Product 1 is reworked at WS3 with probability 0.1

External arrivals:
```
γ₁ = 2 jobs/hour
γ₂ = 1 job/hour
```

Processing times (exponential):

| WS | E[TS₁] | E[TS₂] |
|----|--------|--------|
| 1  | 0.30 | – |
| 2  | – | 0.40 |
| 3  | 0.10 | 0.20 |

---

## Step 1 – Arrival Rates

Rework flow:
```
0.1 · γ₁ = 0.2 jobs/hour
```

Arrival rates:
```
λ₁ = 2
λ₂ = 1
λ₃ = 2 + 1 + 0.2 = 3.2 jobs/hour
```

---

## Step 2 – Utilization

### WS1
```
U₁ = 2 · 0.30 = 0.60
```

### WS2
```
U₂ = 1 · 0.40 = 0.40
```

### WS3
```
U₃ = 2·0.10 + 1·0.20 + 0.2·0.10 = 0.42
```

---

## Step 3 – Processing Parameters at WS3

Average processing time:
```
E[TS₃] = 0.42 / 3.2 ≈ 0.13 h
```

Processing time variability:
```
C_S3² ≈ 1.23
```

---

## Step 4 – Arrival Variability at WS3

Using merging + feedback:
```
C_A3² ≈ 1.00
```

---

## Step 5 – Performance

### WS1
```
CT₁ = 0.75 h
WIP₁ = 1.5
```

### WS2
```
CT₂ = 0.67 h
WIP₂ = 0.67
```

### WS3
```
CT₃ = 0.24 h
WIP₃ = 0.76
```

---

## System Results
```
WIP_total ≈ 2.93 jobs
TH = γ₁ + γ₂ = 3 jobs/hour
CT_total = 2.93 / 3 ≈ 0.98 hours
```

---

## Key Takeaways
- Multi-product systems require workload aggregation.
- Processing times are mixtures of distributions.
- Rework introduces feedback and variability.
- The general network approximation model applies.

-------------------------------------------------------------------------------------------------------------------

3) MULTIPLE PRODUCT

# 6.1 Multiple-Product Factory Models

## 6.1.1 Motivation
Until now, the analysis focused on:
- single workstations,
- serial lines,
- general networks,
assuming **a single product type**.

In reality, most manufacturing systems process **multiple product types**, each characterized by:
- different arrival rates,
- different processing times,
- different routing structures.

This chapter introduces **multiple-product factory models** and shows how to extend previous methods.

---

## 6.1.2 Key Modeling Idea
The presence of multiple product types does **not change the logic** of the analysis.
Instead, it requires:
- additional indices,
- aggregation of parameters across product types,
- careful use of flow conservation by product type.

The system is still analyzed **workstation by workstation**.

---

## 6.1.3 Notation for Multiple Products

### Indices
- *i* = product type (i = 1, …, m)
- *k* = workstation (k = 1, …, n)

---

### Arrival Rates
- Arrival rate of product *i* at workstation *k*:
```
λ_{ik}
```

- External arrival rate of product *i* to workstation *k*:
```
γ_{ik}
```

- Total external arrival rate of product *i*:
```
γ_i = Σ_{k=1}^n γ_{ik}
```

- Total arrival rate at workstation *k*:
```
λ_k = Σ_{i=1}^m λ_{ik}
```

---

## 6.1.4 Workload and Utilization

### Workload at Workstation *k*
```
WL_k = Σ_{i=1}^m λ_{ik} · E[TS_{ik}]
```

- If workstation *k* has **one machine**:
```
U_k = WL_k
```

- If workstation *k* has **c_k parallel machines**:
```
U_k = WL_k / c_k
```

---

## 6.1.5 Average Processing Time (Mixture Distribution)

The processing time at a workstation is a **mixture of random variables**, depending on the product type.

### Average Processing Time
```
E[TS_k] = WL_k / λ_k
```

This is a **weighted average** of processing times across product types.

---

## 6.1.6 Variability of Processing Time

Let:
- `C_{S,ik}²` = squared coefficient of variation of processing time of product *i* at workstation *k*

The effective processing-time variability at workstation *k* is:

```
C_{S,k}² =
[ Σ_{i=1}^m (λ_{ik}/λ_k) · E[TS_{ik}]² · (1 + C_{S,ik}²) ]
/ E[TS_k]² − 1
```

This formula is derived using **properties of mixture distributions**.

---

## 6.1.7 Composite Routing Matrix

Each product type has its own routing matrix.
A **composite routing matrix** is required.

### Composite Routing Probability
```
p_{jk} =
[ Σ_{i=1}^m λ_{ij} · p_{jk}^{(i)} ] / λ_j
```

Where:
- `p_{jk}^{(i)}` = routing probability for product *i*
- `λ_j` = total arrival rate at workstation *j*

This matrix is used for:
- arrival-rate computation,
- arrival-variability computation.

---

## 6.1.8 Arrival Variability
Arrival variability is computed using the **general network approximation model**:

1. Composite routing matrix  
2. Departure variability:
```
C_{D,k}² ≈ (1 − U_k²)·C_{A,k}² + U_k²·C_{S,k}²
```
3. Arrival variability equations:
```
C_{A,k}² = merging of external and internal flows
```

This yields a system of equations in `C_{A,k}²`.

---

## 6.1.9 Performance of Each Workstation

Queue cycle time (VUT):
```
CTQ_k ≈ (C_{A,k}² + C_{S,k}²)/2 · U_k/(1 − U_k) · E[TS_k]
```

Total cycle time:
```
CT_k = CTQ_k + E[TS_k]
```

Work in process:
```
WIP_k = λ_k · CT_k
```

---

## 6.1.10 Network Performance

- Total WIP:
```
WIP_total = Σ_{k=1}^n WIP_k
```

- Throughput:
```
TH = Σ_i γ_i
```

- Total cycle time:
```
CT_total = WIP_total / TH
```

---

## 6.1.11 Cycle Time by Product Type

Average cycle time of product *i*:
```
CT_i = WIP_i / γ_i
```

Where:
```
WIP_i = Σ_{k=1}^n λ_{ik} · CT_{ik}
CT_{ik} = CTQ_k + E[TS_{ik}]
```

---

## 6.1.12 Key Takeaways
- Multiple-product systems extend network models.
- Workload aggregates arrival rates and processing times.
- Processing times are **mixtures of distributions**.
- Composite routing matrices are essential.
- Performance can be computed:
  - per workstation,
  - per product type,
  - for the entire system.

