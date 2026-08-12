---
type: exercises
chapter: exam
topic: Exam 18/07/2024 solutions (KPI selection, stock centralization, critical WIP, M/M/1 vs G/G/1 queueing, network CT via Little's law, learning curve & contract profitability, M/M/1 throughput, non-identical parallel machines Markov chain, open network TH/CT/WIP, multi-product single-machine workstation with failures)
priority: 2
description: Soluzioni del compito d'esame AMPS del 18/07/2024 (A.A. 2023/2024) – domande a scelta multipla ed esercizi aperti
---

# Analysis and Management of Production Systems – A.A. 2023/2024 – 18/07/2024

Multiple-choice answer key (correct answer: 2 points, wrong answer: −0.5):

| 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|
| C | A | A | C | E |

---

## Multiple-Choice Questions

**1) XYZ specializes in the rapid production of electronic board prototypes for automotive manufacturers. Due dates are usually followed quite well, but there have been a few significant exceptions, which might harm the relationships with the customers affected. In order to tackle this issue, managers want to implement a dedicated KPI, and are uncertain among using (i) "annual number of orders with a delayed delivery", (ii) "% of orders with a delivery greater than X", (iii) "average delay in delivery". If you were a consultant to XYZ, which of the following statements would you make with your client?**
- a) all these KPIs are roughly equivalent, since they measure the same phenomenon, and can be used interchangeably. Use the one you feel most confident with.
- b) these KPIs measure the same phenomenon but in different ways, and are not equivalent. The best one is (i), since it goes straight to the point.
- **c) these KPIs measure the same phenomenon but in different ways, and are not equivalent. I would not suggest (i), since it's better to use relative rather than absolute values, and I would suggest (ii), since it matches your strategic problem well. ✓**
- d) these KPIs measure the same phenomenon but in different ways, and are not equivalent. I would not suggest (i), since it's better to use relative rather than absolute values, and I would suggest (iii), since it is the most direct and objective way to measure the phenomenon.

Even if they represent similar phenomena, KPIs are always subtly different from one another. They must be therefore chosen with care, which implies that [a] is wrong. [b] is also wrong, since late orders must obviously be considered as a ratio to the total number of orders, and not in absolute terms. Given that there is a precise statement of the strategic problem to be addressed ("a few significant exceptions which may harm relationships") [c] appears to be more appropriate than [d], since it precisely addresses delays of an exceptional nature.

**2) REPAIRCO manages a network of about 200 auto repair shops across the country. These are served by 4 centralized warehousing hubs, each of which looks after about 50 repair shops. REPAIRCO now needs to choose which spare parts should be held in the decentralized repair shops, and which in the warehousing hubs.**
- **a) REPAIRCO should study the correlation of demand of each spare part across repair shops, and centralize the parts with negative or no correlation, while keeping distributed storage for the ones with positive correlation ✓**
- b) REPAIRCO should study the correlation of demand of each spare part across repair shops, and centralize the parts with positive correlation, while keeping distributed storage for the ones with negative or no correlation
- c) Demand correlation has no role in this decision, and REPAIRCO should simply centralize the parts with greater value
- d) REPAIRCO should not study the correlation of demand across repair shops, but the variance of demand over time, and centralize the parts with higher variance

Choices associated to stock centralization have to do with demand correlation across the different points of demand, which makes [a] and [b] the only relevant answers. Stock centralization creates value only for negatively correlated demand (conversely, if demand is positively correlated, stock centralization only creates stockouts), and [a] is therefore the right answer.

**3) Consider a line of N workstations, each with a single machine. The processing time of each machine is K minutes. Which is the critical WIP (W0) of the line?**
- **a) N ✓**
- b) K
- c) N*K
- d) K/N

`[a: WIP0 = rb·T0 = (1/K)·NK = N]`

**4) Considering an M/M/1 system and a G/G/1 system with the same arrival rate (λ) and processing rate (µ).**
- a) CTq (M/M/1) is always lower than CTq (G/G/1)
- b) CTq (M/M/1) is always higher than CTq (G/G/1)
- **c) CTq (M/M/1) can be lower, higher or equal to CTq (G/G/1) ✓**
- d) None of the previous is correct

`[c, because it depends on the values of Ca and Cs]`

**5) In a general network, composed of 3 single machine workstations, the external arrival rate of items is 3 j/h, the CT of WS1 is 12 min, of WS2 14 min, and of WS3 15 min. The total WIP is 3.3 jobs. Which is the CT of the network?**
- **e) 66 min ✓**
- f) 41 min
- g) 35 min
- h) 15 min

`[a, Little's Law: CT = WIP/TH = 3.3/3 = 1.1 h = 66 min]`

---

## Open Questions and Exercises

### 6) Learning Curve and Contract Profitability

ABC is engaged in a contract with a large customer, which involves the production of 400 000 parts over 4 years, with a demand profile that is substantially stable. The contract was won by making a price offer amounting to 75 €/part. This was based on the observation of the average cost recorded in an initial pilot production run of 100 parts, which amounted to 84.5 €/part, and relying on a learning rate b = 0.04, which historically had been quite reliable.

- **a)** 18 months in the project, ABC is now experiencing a production cost equal to 65 €/part (note: this is **not** the average cost, but the unit cost at this time). Would you say that the initial estimates have been reliable?
- **b)** Assume that the deviation from what was expected was due to a mistaken estimation of the learning rate b. Recalculate b, based on the latest data, and compare the projected profitability of the contract as of now, with the one foreseen at the beginning.
- **c)** Still 18 months in the project, a consultant has approached ABC and suggested a new managerial approach for engaging factory line workers. This approach has led to increasing the learning rate by 10% in other firms, would cost 1 500 k€ to implement, and could lead to this quite interesting outcome in 6 months' time. Should ABC pursue this project? Note: for this last point c), you are required to make a graphical description of the problem, by plotting the evolution of unit cost as a function of cumulated volume on a log-log scale, and explain the solution strategy to ABC's managers. Perform the calculations only if you have the time for it. *[4 points]*

**Reminder.** `C(n) = C(1)·n^(−b)` → `ln C(n) = ln C(1) − b·ln(n)`, and this holds for average costs as well:

`C̄(n) = (1/n)·∫₀ⁿ C(n')dn' = (1/n)·∫₀ⁿ C(1)·n'^(−b) dn' = (C(1)/n)·(n^(1−b)/(1−b)) = (C(1)/(1−b))·n^(−b) = C(n)/(1−b)`

`C̄(n₁,n₂) = (1/(n₂−n₁))·∫_{n₁}^{n₂} C(1)·n^(−b) dn = (C(1)/(n₂−n₁))·((n₂^(1−b) − n₁^(1−b))/(1−b))`

**Initial data:**

| Item                                          | Value  |
|-----------------------------------------------|--------|
| Initial production run size (units)           | 100    |
| Average cost in initial production run (€/unit)| 84.50  |
| presumed b                                    | 0.04   |
| unit price (€/unit)                           | 75.00  |
| total expected production (units)             | 300000 |
| duration of contract (months)                 | 48     |

**Question a):**

| Item                                   | Value   |
|----------------------------------------|---------|
| actual cost of production (€/unit)     | 65.00   |
| time now (months)                      | 18      |
| presumed C(1) (€)                      | 97.53   |
| monthly production (units/month)       | 6250    |
| cumulated production up to now (units) | 112500  |
| expected cost of production (€/unit)   | 61.25   |
| error                                  | 6.13%   |

The error is not huge, but still quite significant if one thinks of the potential impact on profitability.

**Question b):**

| Item                                           | Value     |
|------------------------------------------------|-----------|
| expected average cost overall (€/unit)         | 61.34     |
| expected unit margin (€/unit)                  | 13.66     |
| expected profitability (margin/price)          | 18.21%    |
| expected profitability as markup (margin/cost) | 22.26%    |
| expected profit overall (k€)                   | 4096.810  |
| recalculated b                                 | 0.0349    |
| expected average cost overall (€/unit)         | 65.08     |
| expected unit margin (€/unit)                  | 9.92      |
| expected profitability (margin/price)          | 13.22%    |
| expected profitability as markup (margin/cost) | 15.24%    |
| expected profit overall (k€)                   | 2974.793  |

The impact on profitability is quite significant.

**Question c):**

| Item                                                                                                | Value     |
|-----------------------------------------------------------------------------------------------------|-----------|
| duration of improvement project (months)                                                            | 6         |
| cumulated production up to end of improvement project                                               | 150000    |
| production cost at end of improvement project (used as cost of first part for the second part)      | 64.35     |
| average production cost in first part of project lifecycle (€/unit)                                 | 66.68     |
| unit margin in first part of project (€/unit)                                                       | 8.32      |
| total margin in first part of project (k€)                                                          | 1248.448  |
| expected improvement in learning rate                                                               | 10%       |
| new expected learning rate in second part of project lifecycle                                      | 0.0384    |
| average production cost in second part of project lifecycle                                         | 42.36     |
| unit margin in second part of project (€/unit)                                                      | 32.64     |
| total margin in second part of project (€)                                                          | 4896.551  |
| overall margins k€                                                                                  | 6144.999  |
| cost of improvement project k€                                                                      | 1500.000  |
| margins net of improvement project k€                                                               | 4644.999  |

Margins net of improvement project are definitely higher than the expected profit resulting from b).

**Graphical strategy (log-log plot of ln(C(n)) vs ln(n)).** Vertical axis ln(C(n)), horizontal axis ln(n). The historical learning curve appears as a straight downward-sloping line (a straight line on log-log scale confirms the Crawford-Boeing model). A hand-drawn note explains the construction for the improvement project: if the learning rate changes at cumulated volume n', the cost at the discontinuity C(n') is treated as a new "cost of the first part" for a fresh (steeper) learning line, obtained by offsetting the future cumulated production by n'. Three reference abscissae are marked on the volume axis: 18 months of production (time of review), 24 months of production (end of the improvement project), and 48 months of production (end of project). From the breakpoint onward the improved (steeper) line lies below the original one, so the future unit cost drops faster.

### 7) M/M/1 Throughput

Consider a M/M/1 system with processing rate equal to 4 j/h. *[3 points]*
- **a)** Fill the table by computing the throughput (TH) depending on different arrival rate values.
- **b)** Complete the graph of the throughput (TH) in function of the arrival rate.
- **c)** Derive the formula of the throughput (TH) in function of a general arrival rate (λ) and processing rate (µ).

| λ (j/h) | TH (j/h) |
|---------|----------|
| 1       | 1        |
| 2       | 2        |
| 3       | 3        |
| 4       | 4        |
| 5       | 4        |
| 6       | 4        |
| 7       | 4        |
| 8       | 4        |

**Figure (TH vs λ).** Vertical axis TH, horizontal axis λ. The plot rises along the 45° line (TH = λ) while λ < μ, then bends exactly at the abscissa λ = μ and continues as a horizontal line at height TH = μ; a dashed vertical line marks the breakpoint λ = μ (= 4 j/h here).

`TH = λ if λ < μ`
`TH = μ otherwise`

### 8) Three Non-Identical Parallel Machines with Job Migration

Consider a workstation with three machines in parallel (named A, B and C) with non-identical service rate. Machine A is the fastest and machine C is the slowest. The mean service rates are μA, μB and μC, respectively (processing times are exponentially distributed). The inter-arrival times are exponentially distributed with a mean arrival rate of λ. There is a limit of 4 jobs in the system. If more than one machine is free at the same time, the priority is to assign the job to the fastest available machine. When there is not a queue of waiting jobs and a faster machine completes processing first, the job on the slowest machine is immediately moved to the fastest machine to complete processing. Develop the state diagram of the system, and the system of equations describing the steady-state probabilities of being in each state. *[4 points]*

**Figure (state-transition diagram).** Five states drawn left to right as circles: **0 → 1A → 2AB → 3 → 4**. Each forward (rightward) arc carries the arrival rate λ. Each backward (leftward) arc carries the cumulative service rate of the machines currently busy: 1A → 0 at μA (only the fastest machine working); 2AB → 1A at μA + μB; 3 → 2AB at μA + μB + μC; 4 → 3 at μA + μB + μC. The labels 1A and 2AB encode the migration rule (a single job always sits on the fastest machine A, two jobs on A and B, and so on). The states are 0, 1A, 2AB, 3, 4 (number of jobs in the system). Arrivals move one state to the right at rate λ. The down-transition rates are: 1A → 0 at μA; 2AB → 1A at μA + μB; 3 → 2AB at μA + μB + μC; 4 → 3 at μA + μB + μC.

**Balance equations:**

`λ·p0 = μA·p1`
`λ·p1 = (μA + μB)·p2`
`λ·p2 = (μA + μB + μC)·p3`
`λ·p3 = (μA + μB + μC)·p4`
`p0 + p1 + p2 + p3 + p4 = 1`

### 9) Open Network of Three Single-Machine Workstations

A network is composed by three single-machine workstations. Analyse the network and find the TH, WIP and CT. Use the hours as time units. *[6 points]*

**Figure (network topology).** Three nodes drawn as small boxes "1", "2", "3". The external stream γ1 = 4 j/h (ca²(0,1) = 1) enters **WS1** from the left (WS1 parameters u1 = 0.8, cs²(1) = 1.5). A second external stream γ2 = 2 j/h (ca²(0,2) = 1) enters **WS2**, drawn above (u2 = 0.78, cs²(2) = 1). From WS1 the flow splits: a fraction **0.8** goes up to WS2 and a fraction **0.2** goes right to **WS3** (u3 = 0.6, cs²(3) = 2). WS2 then feeds WS3, and WS3 is the network exit. So WS3 receives the WS2 output plus the 0.2 split from WS1.

**WS1:**

`E[Ts] = u/λ = 0.8/4 = 0.2 h`
`CT = (ca²+cs²)/2 · u/(1−u) · E[Ts] + E[Ts] = 1.2 h`
`WIP = TH·CT = 4·1.2 = 4.8 j`
`cd² = (1−u²)·ca² + u²·cs² = 1.32`

**WS2:**

`λ2 = γ2 + 0.8·λ1 = 2 + 0.8·4 = 5.2 j/h`
`ca²(1→2) = 0.8·cd²(1) + 1 − 0.8 = 1.256` (SPLITTING)
`ca²(2) = (0.8·λ1/λ2)·ca²(1→2) + (2/λ2)·ca²(0,2) = 1.16` (MERGING)
`E[Ts] = u/λ = 0.78/5.2 = 0.15 h`
`CT = 0.72 h`
`WIP = 5.2·0.72 = 3.76 j`
`cd²(2) = 1.06`

**WS3:**

`λ3 = λ2 + 0.2·λ1 = 5.2 + 0.2·4 = 6 j/h`
`ca²(1→3) = 0.2·cd²(1) + 1 − 0.2 = 1.064` (SPLITTING)
`ca²(3) = (0.2·λ1/λ3)·ca²(1→3) + (λ2/λ3)·cd²(2) = 1.062` (MERGING)
`E[Ts] = u/λ = 0.6/6 = 0.1 h`
`CT = 0.33 h`
`WIP = 6·0.33 = 1.98 j`

**Network:**

`WIP_network = 4.8 + 3.76 + 1.98 = 10.54 j`
`TH = 6 j/h`
`CT_network = WIP/TH = 10.54/6 = 1.76 h`

### 10) Multi-Product Single-Machine Workstation with Failures

Consider a single-machine workstation, which receives 2 different products: product A with a mean arrival rate of 2 jobs/hour and a processing rate of 25 jobs/hour, and product B with a mean arrival rate of 3 jobs/hour and a processing rate of 5 jobs/hour. All the times are exponentially distributed. Knowing that the machine is prone to exponentially distributed failures, with a mean time between failures of 16 hours and mean time to repair of 240 minutes, compute the CT, TH and WIP of the workstation. Use the hours as time unit. *[5 points]*

`λA = 2 j/h, ca²(A) = 1`
`λB = 3 j/h, ca²(B) = 1`
`E[Ts(A)] = 1/25 = 0.04 h, cs²(A) = 1`
`E[Ts(B)] = 1/5 = 0.2 h, cs²(B) = 1`
`E[F] = 16 h, E[R] = 240 min = 4 h, c²[R] = 1`

`WL = λA·E[Ts(A)] + λB·E[Ts(B)] = 2·0.04 + 3·0.2 = 0.68`
`E[Ts] = WL/λ = 0.68/(2+3) = 0.136 h`
`cs² = [λA/λ·E[Ts(A)]²·(1+cs²(A)) + λB/λ·E[Ts(B)]²·(1+cs²(B))]/E[Ts]² − 1 = [2/5·0.04²·(1+1) + 3/5·0.2²·(1+1)]/0.136² − 1 = 1.66`
`A = 16/(16+4) = 0.8`
`E[Te] = E[Ts]/A = 0.136/0.8 = 0.17 h`
`ce² = cs² + (1+c²[R])·a·(1−a)·E[R]/E[Ts] = 1.66 + (1+1)·0.8·(1−0.8)·4/0.136 = 11.07`
`ca² = 1`
`u = λ·E[Te] = 5·0.17 = 0.85`
`CT = (ca²+ce²)/2 · u/(1−u) · E[Te] + E[Te] = (1+11.07)/2 · 0.85/(1−0.85) · 0.17 + 0.17 = 5.98 h`
`TH = 5 j/h`
`WIP = TH·CT = 5·5.98 = 29.95`

---

## Formula sheet

`CTq(G/G/c) ≈ ((Ca²+Cs²)/2)·(u^(√(2c+2)−1)/(c(1−u)))·E[Ts]`
`Cd²(G/G/c) ≈ (1−u²)·Ca² + u²·(Cs²+√c−1)/√c`
`Ce² = Cs² + (1+C²[R])·a·(1−a)·E[R]/E[Ts]`
`λa = Σᵢ λi = Σᵢ 1/E[Ti]`
`Ca² = Σᵢ (λi/λa)·Ci²`
`E[Ta] = E[Td]/p`
`Ca² = p·Cd² + 1 − p`
`Ca²(j) = (γj/λj)·Ca²(0,j) + Σ_k (λk·pk,j/λj)·(pk,j·Cd²(k) + 1 − pk,j)`
`E[Ts(k)] = Σᵢ (λi,k/λk)·E[Ts(i,k)] = WLk/λk`
`Cs²(k) = [Σᵢ (λi,k/λk)·E[Ts(i,k)]²·(1+Cs²(i,k))]/(Σᵢ (λi,k/λk)·E[Ts(i,k)])² − 1`
`CTs = ((k−1)/2)·E[Ta(I)] + E[Ts(B)] + ((C²[Ta(B)]+C²[Ts(B)])/2)·(u(B)/(1−u(B)))·E[Ts(B)]`

---

*End of document – Exam 18/07/2024 solutions (multiple choice and open exercises).*
