---
type: exercises
chapter: exam
topic: Exam 18/07/2025 solutions amended (Kendall notation, VSM elements, network CT via Little's law, partial forward integration, 4Vs framework, learning curve & contribution margin, composite routing matrix, batch cycle time, network TH/CT/WIP)
priority: 2
description: Soluzioni emendate del compito d'esame AMPS del 18/07/2025 (seconda chiamata) – domande a scelta multipla ed esercizi aperti
---

# Analysis and Management of Production Systems – A.A. 2024/2025 – 18/07/2025 – Solutions

This document collects the exam-style questions of the 18/07/2025 call with their solutions (amended version): multiple-choice questions on Kendall notation, Value Stream Maps, network cycle time, vertical integration and the "4 Vs" framework, followed by open exercises on learning curves and contribution margins, composite routing matrices, batch cycle time, and the performance evaluation (TH, CT, WIP) of an open network.

---

## Multiple-Choice Questions

**1) Which is the right Kendall notation to indicate a workstation in which the inter-arrival time follows a normal distribution, the processing time follows an exponential distribution, there are three machines in parallel and the queue is unlimited?**
- a) N/E/3/∞
- b) M/G/∞/3
- c) G/M/∞/3
- **d) G/M/3/∞ ✓**

(A normal inter-arrival time is a general distribution → G; an exponential process time → M; three machines → 3; unlimited queue → ∞.)

**2) Which of the following elements is not typically included in a Value Stream Map?**
- a) Process steps
- b) Inventory levels
- c) Information flow
- **d) Raw material cost ✓**

(A Value Stream Map shows process steps, inventory levels and the information flow, but it does not report the raw material cost.)

**3) A network is composed by 4 single machine workstations. The external arrival rate of items is 3 j/h, the CT of WS1 is 12 min, of WS2 14 min, of WS3 15 min, and of WS4 8 minutes. The WIP of the network is 5.8 jobs. Which is the CT of the network?**
- **a) 116 min ✓** (Little's law: `CT = WIP/TH = 5.8/3·60 = 116 min`)
- b) 49 min
- c) 31 min
- d) 15 min

**4) XYZ is a firm whose core business is to produce microprocessors. XYZ decides to produce smartphones as well, effectively becoming a competitor to its customers, who buy microprocessors from XYZ to assemble within their own smartphones.**
- **a) This is called "partial forward integration", a strategy that XYZ can use to push its customers towards a behavior that is closer to optimal (with respect to pricing, quality, assortment, etc.), from the perspective of the entire value chain. ✓**
- b) This is called a "franchise agreement", since the smartphones produced by XYZ are the only ones that are allowed to carry the logo of the company making the microprocessors.
- c) This is called "vertical integration" and corresponds to the fact that this strategy is always superior to vertical disintegration.
- d) This is an odd move, since competing against your customers can never make any strategic sense at all.

Answer [a] is right by the very definition of "partial forward integration". Answer [b] is wrong, since franchises occur among different parties and have nothing to do with a case in which integration is occurring. Answer [c] is wrong, since the integration here is partial and not total, and since it is not true that vertical integration is always the best strategy to pursue. Answer [d] is also wrong, since competing against your customers is done exactly for the reasons outlined in answer [a].

**5) With respect to the "4 Vs" (Volume, Variety, Variability, Visibility) framework, which of the following sentences is wrong?**
- a) the "4 Vs" are a useful strategic tool for analyzing operations in a given industry
- b) the "4 Vs" allow to carry out the analysis of the strategic positioning of operations, and to consider the many combinations that might emerge in a given industry
- **c) the "4 Vs" allow to study and analyze the typical operation in a given industry, knowing that any industry will see the emergence of a single prevailing operational model ✓**
- d) the "4 Vs" allow to develop a high-level understanding of the technical and economic drivers of an operation

Answers [a], [b] and [d] state aspects of 4V analysis that are all correct. Answer [c] is clearly wrong, since 4V analysis is based on the idea that operations in an industry might differ indeed, and the analysis allows to understand such differences and their implications a bit better.

---

## Open Questions and Exercises

### 6) Learning Curve and Contribution Margin

Company XYZ has produced a part for a very large customer since the last 12 months. The initial business case foresaw a demand amounting to 25000 parts, a variable production cost that would start from `C(1) = 128 €` and decrease thanks to a 0.028 learning rate, and a unit price amounting to 150 €.

In reality, the demand has been equal to 30000 parts (constant throughout the year), and the average variable cost has been 103,5 € in the first semester and 99,5 in the second.

- **a)** Is the actual unit contribution margin (as a percentage of price) higher or lower than the expected one, and how much? What about the overall margin achieved over the year?
- **b)** Suppose that the customer is now indicating a demand for the next year amounting to 45000 parts, in exchange for a unit price amounting to 137.5 €. At this price, would the % and overall contribution margins be improved or degraded, with respect to the actual ones seen in the first year? *[4 points]*

**Reminder.** `C(kn)/C(n) = k^(−b)`, and this holds for average costs as well, since `C̄(kn)/C̄(n) = C(kn)/C(n)`:

`C̄(n) = (1/n)·∫₀ⁿ C(n')dn' = (1/n)·∫₀ⁿ C(1)·n'^(−b) dn' = (C(1)/n)·(n^(1−b)/(1−b)) = (C(1)/(1−b))·n^(−b) = C(n)/(1−b)`

`C̄(n₁,n₂) = (1/(n₂−n₁))·∫_{n₁}^{n₂} C(n) dn = (1/(n₂−n₁))·∫_{n₁}^{n₂} C(1)·n^(−b) dn = (C(1)/(n₂−n₁))·((n₂^(1−b) − n₁^(1−b))/(1−b))`

**Business case:**

| Item                        | Value    |
|-----------------------------|----------|
| volume                      | 25000    |
| C(1)                        | 128      |
| learning rate               | 0,028    |
| unit price                  | 150,00   |
| average production cost     | 99,17    |
| contribution margin         | 33,9%    |
| overall margin expected k€  | 1270,630 |

**Actual:**

| Item                        | volume | cost     |
|-----------------------------|--------|----------|
| 1H                          | 15000  | 103,5    |
| 2H                          | 15000  | 99,5     |
| average FY                  | 30000  | 101,500  |
| contribution margin         |        | 32,3%    |
| overall margin experienced  |        | 1455,000 |

**Future:**

| Item                        | Value    |
|-----------------------------|----------|
| volume FY                   | 45000    |
| price €                     | 137,5    |
| C/C                         | 0,9807   |
| k                           | 2        |
| b                           | 0,0282   |
| C(1)                        | 131,86   |
| average cost FY             | 97,19    |
| contribution margin         | 29,31%   |
| overall margin experienced  | 1813,850 |

### 7) Composite Routing Matrix

A network produces three types of products (A, B and C). The routing of each product type is reported in the figure. Find the composite routing matrix of the network. *[5 points]*

**Figure (per-product routing through four workstations 1–4).** The three product routes drawn in the figure, consistent with the external rates and the routing matrix below, are: **Type A** (5 j/h) enters at WS1 and follows 1 → 2 → 4; **Type B** (3 j/h) enters at WS3 and follows 3 → 1 → 2 → exit; **Type C** (4 j/h) enters at WS2 and follows 2 → 3 → 4. WS4 has no outgoing arc (it is a pure sink/exit). Superposing the three streams gives the per-station flows below (λ1 = 8, λ2 = 12, λ3 = 7, λ4 = 9).

**External arrival rates** (Type A = 5 j/h, Type B = 3 j/h, Type C = 4 j/h). The per-workstation arrival rates are:

`λ1 = 5 + 3 = 8`
`λ2 = 5 + 3 + 4 = 12`
`λ3 = 3 + 4 = 7`
`λ4 = 5 + 4 = 9`

**Composite routing probability formula:**

`p_jk = (Σ_{i=1}^m λ_ij·p^i_jk) / λ_j`

**Symbolic routing matrix:**

| from \ to | 1                      | 2                                       | 3                          | 4                          |
|-----------|------------------------|-----------------------------------------|----------------------------|----------------------------|
| 1         | 0                      | (λ12·p12A + λ12·p12B)/λ1                 | 0                          | 0                          |
| 2         | 0                      | 0                                       | (λ23·p23C)/λ2              | (λ24·p24A)/λ2              |
| 3         | (λ31·p31B)/λ3          | 0                                       | 0                          | (λ34·p34C)/λ3              |
| 4         | 0                      | 0                                       | 0                          | 0                          |

**Routing matrix (fractions):**

| from \ to | 1   | 2 | 3    | 4    |
|-----------|-----|---|------|------|
| 1         | 0   | 1 | 0    | 0    |
| 2         | 0   | 0 | 4/12 | 5/12 |
| 3         | 3/7 | 0 | 0    | 4/7  |
| 4         | 0   | 0 | 0    | 0    |

**Composite Routing Matrix (decimals):**

| from \ to | 1    | 2 | 3     | 4     |
|-----------|------|---|-------|-------|
| 1         | 0    | 1 | 0     | 0     |
| 2         | 0    | 0 | 0.333 | 0.417 |
| 3         | 0.43 | 0 | 0     | 0.571 |
| 4         | 0    | 0 | 0     | 0     |

### 8) Batch Cycle Time of a Workstation with Failures

A workstation has an average processing time of 10 minutes (individual processing), with squared coefficient of variation of 0.8. The workstation has a failure on average every 10 hours, and the repairing time is 30 minutes, exponentially distributed. The items arrive from a previous workstation in batches of 10 items. The average inter-arrival time of batches is 2 hours, following exponential distribution. After the processing, the items are transferred to another workstation in batches of 20 items. Find the cycle time of the workstation, including the final batch forming time. *[6 points]*

Use the minutes as time unit.

`E[Ta(B)] = 2 h, ca²(B) = 1`
`E[Ta(I)] = (2/10)·60 = 12 min, ca²(I) = 1·10 = 10`
`λ(I) = 1/12 = 0.0833 j/min`
`A = (10·60)/(10·60 + 30) = 0.952`
`E[Te] = 10/0.952 = 10.5 min`
`ce² = 0.8 + ((1+1)·0.952·(1−0.952)·30)/10 = 1.074`
`u = λ(I)·E[Te(I)] = (1/12)·10.5 = 0.875`

`CT = CTq(B) + Processing delay + Processing time + Forming batch time =`
`= (ca²(I) + ce²(I))/2 · u/(1−u) · E[Te] + (k1−1)/2 · E[Te] + E[Te] + (k2−1)/2 · E[Ta(I)]`

**Vers. A with k2 = 20:**

`(10+1.074)/2 · 0.875/(1−0.875) · 10.5 + (9/2)·10.5 + 10.5 + (19/2)·12 = 406.97 + 47.25 + 10.5 + 114 = 578.72 min`

**Vers. B with k2 = 30:**

`(10+1.074)/2 · 0.875/(1−0.875) · 10.5 + (9/2)·10.5 + 10.5 + (29/2)·12 = 406.97 + 47.25 + 10.5 + 174 = 638.72 min`

### 9) Open Network of Three Single-Server Workstations

A network is composed by three single-server workstations, as reported in the figure. The processing parameters of the workstations are reported in the table. The external flow entering the first workstation follows an exponential distribution, while the flow entering the second workstation has a squared coefficient of variation of 1.3. Find the TH, CT and WIP of the network. *[7 points]*

Use the minutes as time unit.

| WS         | WS1 | WS2 | WS3 |
|------------|-----|-----|-----|
| E[Ts] [min]| 9   | 8   | 8   |
| cs²        | 1   | 0.8 | 1.2 |

**Figure (network topology).** Three single-server nodes "1", "2", "3". An external stream of **5 j/h** (exponential, ca² = 1) enters **WS1**; a second external stream of **3 j/h** (ca² = 1.3) enters **WS2**. From **WS1** the flow splits **0.2 → WS2** and **0.8 → WS3**. From **WS2**, half the flow (**0.5**) exits the system and half (**0.5**) goes to **WS3**. **WS3** is the network sink (everything exits after it). Hence λ1 = 5, λ2 = 3 + 0.2·5 = 4, λ3 = 0.8·5 + 0.5·4 = 6 j/h, with overall TH = 8 j/h.

**WS1:**

`λ1 = 5 j/h`
`u1 = λ(1)·E[Ts(1)] = (5/60)·9 = 0.75`
`ca²(1) = 1`
`CT(1) = (ca²(1)+cs²(1))/2 · u1/(1−u1) · E[Ts(1)] + E[Ts(1)] = (1+1)/2 · 0.75/(1−0.75) · 9 + 9 = 36 min`
`WIP(1) = CT(1)·λ(1) = (36/60)·5 = 3 jobs`
`cd²(1) = 1`

**WS2:**

`λ2 = 3 + 0.2·5 = 4 j/h`
`u2 = λ(2)·E[Ts(2)] = (4/60)·8 = 0.533`
`ca²(2) = (3/4)·1.3 + ((0.2·5)/4)·cd²(1→2) = 0.975 + (1/4)·(0.2·cd²(1) + 1 − 0.2) = 1.225`
`CT(2) = (ca²(2)+cs²(2))/2 · u2/(1−u2) · E[Ts(2)] + E[Ts(2)] = (1.225+0.8)/2 · 0.533/(1−0.533) · 8 + 8 = 17.25 min`
`WIP(2) = CT(2)·λ(2) = (17.25/60)·4 = 1.15 jobs`
`cd²(2) = [(1−u2²)·ca²(2) + u2²·cs²(2)] = [(1−0.533²)·1.225 + 0.533²·0.8] = 1.10`

**WS3:**

`λ3 = 0.8·5 + 0.5·4 = 6 j/h`
`u3 = λ(3)·E[Ts(3)] = (6/60)·8 = 0.8`
`ca²(3) = ((0.8·5)/6)·cd²(1→3) + ((0.5·4)/6)·cd²(2→3) = 0.67·(0.8·cd²(1) + 1 − 0.8) + 0.33·(0.5·cd²(2) + 1 − 0.5) = 1.017`
`CT(3) = (ca²(3)+cs²(3))/2 · u3/(1−u3) · E[Ts(3)] + E[Ts(3)] = (1.017+1.2)/2 · 0.8/(1−0.8) · 8 + 8 = 43.47 min` (48.27 min vers. B)
`WIP(3) = CT(3)·λ(3) = (43.47/60)·6 = 4.35 jobs` (4.83 vers. B)

**Network:**

`TH = 8 jobs/hour`
`WIP = WIP(1) + WIP(2) + WIP(3) = 8.5 jobs` (8.95 vers. B)
`CT = WIP/TH = 8.5/8 = 1.06 h = 63.73 min` (67.3 vers. B)

---

*End of document – Exam 18/07/2025 solutions, amended (multiple choice and open exercises).*
