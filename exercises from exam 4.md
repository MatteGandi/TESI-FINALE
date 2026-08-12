---
type: exercises
chapter: exam
topic: Exam 19/09/2024 solutions (operations strategy matrix, buy-back contracts, IDEF0 diagram, non-identical two-machine state count, lowest variability workstation, learning curve & contribution margin for a contract bid, network routing matrix and SCV equations, EV battery-pack line with batching and failures, critical parameters rb/T0/W0, M/M/1 workstation questions)
priority: 2
description: Soluzioni del compito d'esame AMPS del 19/09/2024 (A.A. 2023/2024) – domande a scelta multipla ed esercizi aperti
---

# Analysis and Management of Production Systems – A.A. 2023/2024 – 19/09/2024

Multiple-choice answer key (correct answer: 2 points, wrong answer: −0.5):

| 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|
| B | C | D | B | A |

---

## Multiple-Choice Questions

**1) The "operations strategy matrix" is used to represent**
- a) the relationship between the available production capacity and the demand mix
- **b) the choices pertaining to, and the connections between, the performance objectives that define the value proposition of the firm, and the main decision areas of operations strategy ✓**
- c) a simplified profit and loss statement of a production unit
- d) the gradual growth of production capacity in a business plan

b is the only answer that makes sense. The other answers are completely made up.

**2) A sporting goods producer offers its retailers a buy-back contract on unsold goods at the end of the season. The refund value is slightly lower than the wholesale price.**
- a) producers do this to reduce their tax exposure, since the buyback operation represents a cost, which lowers their taxable profit
- b) producers do this to provide well-performing retailers with what is the equivalent of an end-of-season bonus on the sales they make
- **c) producers do this to provide retailers with the incentive to carry more inventory and reduce lost sales. It makes sense to propose a refund value which is slightly lower than the wholesale price ✓**
- d) producers do this to provide retailers with the incentive to carry more inventory and reduce lost sales. However, the refund value should be higher than the wholesale price

a is wrong, since the costs associated to the buyback operation reduce profit in general. b also is wrong, since the buyback contract benefits the retailers who have not had significant sales. c and d both represent the real reason why buyback contracts are enacted. However, d is wrong, because if the refund value is higher than the wholesale price, retailers would have the incentive to order an unreasonably high amount of goods.

**3) Select the correct statement regarding the IDEF0 diagram**
- a) It provides a bottom-up representation of activities
- b) It highlights the value-added time of activities
- c) It is typically used to describe a material flow process
- **d) It reports the inputs, the constraints, and the resources for each activity ✓**

**4) Consider a workstation made of 2 machines with non-identical service time (E[Ts1] = 40 min, E[Ts2] = 80 min) and the limit of 2 jobs in the system. How many states are present in the system?**
- a) 3
- **b) 4 ✓**
- c) 5
- d) We need additional data (i.e., the arrival rate) to answer

**5) Considering the parameters reported in the table, which workstation has the lowest variability?**
- **a) WS1 ✓**
- b) WS3
- c) WS2 and WS3
- d) WS4

| WS | E[Ts] in h | σs in h |
|----|------------|---------|
| 1  | 0.40       | 0.08    |
| 2  | 0.20       | 0.05    |
| 3  | 0.15       | 0.05    |
| 4  | 0.10       | 0.06    |

---

## Open Questions and Exercises

### 6) Learning Curve and Contribution Margin (Contract Bid)

XYZ is about to bid for the supply of a component to a large aircraft manufacturer. The contract does not foresee significant specific investments, since it can be carried out using flexible manufacturing equipment that XYZ already has in operation. An initial batch with 15 parts has been produced at an overall variable cost of 22 k$, and XYZ expects economies of learning characterized by a 4 to 6% reduction at each doubling of production. The customer is proposing a 5-year contract with 180 parts/year and a unit price of 1.5 k$.
- **a.** Should XYZ accept, given that internal policy is to accept contracts in which the percentage contribution margin is >= 25% of revenue?
- **b.** During a meeting, a manager from the legal department argues that the contract is highly risky, and that the customer should be asked to provide a strong warranty both on price and on volume. Would you completely agree with this statement? *[4 points]*

`C(n) = C(1)·n^(−b)` → `ln C(n) = ln C(1) − b·ln(n)`. Calculations can be made for both values of 4% and 6% of the learning effect.

| Item                          | 4%     | 6%     |
|-------------------------------|--------|--------|
| Cost of first batch k$        | 22     |        |
| Units in first batch          | 15     |        |
| Average cost in first batch k$| 1,467  |        |
| Cost reduction at doubling    | 4%     | 6%     |
| Learning rate                 | 0,0589 | 0,0893 |
| Cost of first part k$         | 1,619  | 1,701  |
| Annual sales                  | 180    | 180    |
| Years of contract             | 5      | 5      |
| Overall volume                | 900    | 900    |
| Average cost overall k€/unit  | 1,152  | 1,018  |
| Unit price k€                 | 1,500  | 1,500  |
| Unit contribution margin k€   | 0,348  | 0,482  |
| % contribution margin         | 23,2%  | 32,2%  |

The contribution margin is just slightly below the threshold only for the lower learning rate. So, it would be reasonable for the firm to accept the contract.

The contract does not foresee any specific investment and uses general purpose and flexible machines. Therefore, the comment made by the legal department is not so pertinent to this specific case. Should the customer unilaterally reduce volume, unit profitability would not be affected at all, and production capacity would be freed for other customers. Should the customer unilaterally reduce price, this would be an issue for unit profitability, but XYZ could simply walk out of the contract. Of course, it's always better to negotiate warranties than not doing so, but their importance in this specific case is not so strong. Among the two aspects, price appears to be more important than volume.

### 7) Network Routing Matrix and Arrival SCV Equations

A network of single-machine workstations has the routing matrix reported in the table.

| from \ to | 1 | 2    | 3   | 4    |
|-----------|---|------|-----|------|
| 1         | 0 | 0,2  | 0,8 | 0    |
| 2         | 0 | 0    | 0   | 0    |
| 3         | 0 | 0,1  | 0   | 0,9  |
| 4         | 0 | 0,95 | 0   | 0,05 |

- **a)** Draw the graph diagram of the network.
- **b)** Write the system of equations to compute the arrival rates at each workstation, knowing that the external arrival rate of items at WS1 is 5 j/h.
- **c)** Write the system of equations to compute the squared coefficient of variation of arrivals at each workstation. *[3 points]*

**a) Graph.** Four nodes drawn as small squares: **1, 2, 3, 4**. WS1 sits on the left and receives the external 5 j/h. From **WS1**: arc **0.2 → WS2** (drawn upper-left) and arc **0.8 → WS3**. From **WS3**: arc **0.1 → WS2** and arc **0.9 → WS4**. From **WS4**: arc **0.95 → WS2** and a **self-loop 0.05** on WS4. **WS2** is the common sink (it collects the 0.2 from WS1, the 0.1 from WS3 and the 0.95 from WS4) and has no outgoing arc, so it is the network exit. Compactly: WS1 → WS2 (0.2), WS1 → WS3 (0.8); WS3 → WS2 (0.1), WS3 → WS4 (0.9); WS4 → WS2 (0.95), WS4 → WS4 (self-loop 0.05).

**b) Arrival-rate equations:**

`λ1 = 5`
`λ2 = 0.2·λ1 + 0.1·λ3 + 0.95·λ4`
`λ3 = 0.8·λ1`
`λ4 = 0.9·λ3 + 0.05·λ4`

**c) Arrival-SCV equations:**

`ca²(1) = 1`
`ca²(2) = [(λ1·0.2)/λ2]·(0.2·cd²(1) + 1 − 0.2) + [(λ3·0.1)/λ2]·(0.1·cd²(3) + 1 − 0.1) + [(λ4·0.95)/λ2]·(0.95·cd²(4) + 1 − 0.95)`
`ca²(3) = 0.8·cd²(1) + 1 − 0.2`
`ca²(4) = [(λ3·0.9)/λ4]·(0.9·cd²(3) + 1 − 0.1) + [(λ4·0.05)/λ4]·(0.05·cd²(4) + 1 − 0.05)`

### 8) EV Battery-Pack Line with Batching and Failures

An electric vehicle battery pack is assembled from energy cells (the elementary components). Production is schematized in three phases: 1) Preparation of cells, 2) Assembly of the battery pack, 3) Testing and finishing. The energy cells are produced by the same company and arrive individually through a conveyor belt: on average 50 cells per minute reach the preparation phase with a squared coefficient of variation of 20. In the preparation phase, the cells are grouped into blocks of 100 pieces to form the pack; the workstation consists of 5 machines in parallel handling the process automatically, with a natural processing time exponentially distributed with an average of 8 minutes. In the second station a machine inserts the group of cells into a plastic container and seals it; the operation nominally requires 24 s with a squared coefficient of variation of 0.8; the machine is old and tends to overheat, so every 3 hours of work the process must be stopped for 20 minutes (squared coefficient of variation of 1) to cool down. The last station performs conformity tests and labels the battery packs, on a single machine, requiring 90 s with a squared coefficient of variation of 0.8.
- **a)** Represent the process using the Flow process chart formalism. *[3 points]*
- **b)** Evaluate the performance of the line in terms of battery packs produced (throughput in batteries/minute), work in progress (WIP), and cycle time (in minutes). *[6 points]* Suggestion: perform the calculations with times expressed in minutes.

**a) Flow process chart.** A vertical chart using the standard ASME symbols (○ operation, → transport, □ inspection, ▽ storage), read top to bottom: cells move on the **conveyor belt** (transport) → **cell warehouse** (storage, optional) → **WS1: Cell preparation** (operation 1) → **transfer to assembly** (transport) → **WS2: Battery assembly** (operation 2) → **transfer to inspection** (transport) → **WS3: Conformity test** (inspection / operation 3) → **transfer to warehouse** (transport) → **battery warehouse** (storage). The chart numbers each symbol in its own class (operations 1–2–3, transports 1–2–3, storages, inspection), tallying how many of each type appear in the process. Sequence: Conveyor belt → Cell warehouse (optional) → WS1: Cell preparation → Transfer to assembly → WS2: Battery assembly → Transfer to inspection → WS3: Conformity test → Transfer to warehouse → Battery warehouse.

**b) Performance.**

Inputs: `λ(I) = 50 cells/min`, `ca²(I) = 20`, `k = 100 cells/pack`, `λ(B) = 0.5 batteries/min`, `ca²(B) = 0.2`.

Batch CT formula used: `CTs = ((k−1)/2)·E[Ta(I)] + E[Ts(B)] + ((C²[Ta(B)]+C²[Ts(B)])/2)·(u(B)/(1−u(B)))·E[Ts(B)]`, with `E[Ta(I)] = 1/50` and `E[D] = [(100−1)/2]·(1/50)`.

**WS1:**

| Item       | Value             |
|------------|-------------------|
| c          | 5 machines        |
| E[Ts(B)]   | 8 min             |
| cs2(B)     | 1                 |
| u          | 0,8 (= 8·0.5/5)   |
| E[D]       | 0,990 min         |
| CTq        | 2,770 min         |
| CT         | 11,760 min        |
| cd2(B)     | 0,712             |
| TH         | 0,5 batteries/min |
| WIP        | 5,880 batteries   |

**WS2:**

| Item       | Value                |
|------------|----------------------|
| λ(B)       | 0.5 batteries/min    |
| ca2        | 0.712 (= cd2(B))     |
| E[Ts]      | 24 s = 0.4 min       |
| sigma2     | 0.128 min²           |
| cs2        | 0.8                  |
| E[F]       | 180 min              |
| E[R]       | 20 min               |
| C2[R]      | 1                    |
| a          | 0.9 (= 180/200)      |
| E[Te]      | 0.444 min            |
| ce2        | 9.800                |
| u          | 0.222 (= 0.444·0.5)  |
| cd2        | 1.161                |
| CTq        | 0.667 min            |
| CT         | 1.112 min            |
| TH         | 0.500 batteries/min  |
| WIP        | 0.556 batteries      |

**WS3:**

| Item        | Value                  |
|-------------|------------------------|
| Arrival rate| 0,5 battery/min        |
| Ca3 = cd2   | 1.161                  |
| te          | 90 s                   |
| Ce3         | 0,800                  |
| u           | 0,750 (= (90/60)·0.5)  |
| TH          | 0,500 battery/min      |
| CTq         | 4.412 min              |
| CT          | 5.912 min              |
| WIP         | 2.956 batteries        |

**LINE:**

`TH = 0,5 battery/min`
`WIP = 9.39 batteries`
`CT = 18.78 min`

### 9) Critical Parameters (rb, T0, W0)

Compute the critical parameters (rb, T0, W0) of the line reported in the figure. Use the minutes as time units. *[3 points]*

**Figure (serial line).** Four workstations in series, each drawn as a box labelled with its number of parallel machines c and mean service time, flow entering from the left and exiting on the right: **WS1** (c = 4, E[Ts] = 0.4 h) → **WS2** (c = 3, E[Ts] = 0.2 h) → **WS3** (c = 1, E[Ts] = 120 s) → **WS4** (c = 2, E[Ts] = 16 min). The bottleneck (lowest workstation capacity Cws) is WS4, which sets rb.

Line stations: c=4 with E[Ts]=0.4 h; c=3 with E[Ts]=0.2 h; c=1 with E[Ts]=120 s; c=2 with E[Ts]=16 min.

| WS | E[Ts] (min) | Cm (p/min) | Cws (p/min) |
|----|-------------|------------|-------------|
| 1  | 24          | 0.0417     | 0.1667      |
| 2  | 12          | 0.0833     | 0.2500      |
| 3  | 2           | 0.5000     | 0.5000      |
| 4  | 16          | 0.0625     | 0.1250 (rb) |

`T0 = 54.0000 min`
`WIP0 = 6.75`

### 10) M/M/1 Workstation (Unlimited)

Consider a workstation having an average arrival rate of 2 jobs/hour and an average service time of 20 min, both exponentially distributed (unlimited system). *[3 points]*

- **a) Utilization factor:** `u = λ·E[Ts] = 2·20/60 = 0.667`
- **b) Probability that there are no jobs (WS idle):** `1 − u = 0.333`
- **c) Average number of jobs lost per hour:** `0`
- **d) Average throughput rate per hour:** `2 j/h`
- **e) Average CTq:** `u/(1−u)·E[Ts] = 0.667/0.333·20 = 40 min`
- **f) Average CT:** `CTq + E[Ts] = 60 min`

---

## Formula sheet

`CTq(G/G/c) ≈ ((Ca²+Cs²)/2)·(u^(√(2c+2)−1)/(c(1−u)))·E[Ts]`
`Cd²(G/G/c) ≈ (1−u²)·Ca² + u²·(Cs²+√c−1)/√c`
`λa = Σᵢ λi = Σᵢ 1/E[Ti]`
`Ca² = Σᵢ (λi/λa)·Ci²`
`E[Ta] = E[Td]/p`
`Ca² = p·Cd² + 1 − p`
`Ca²(j) = (γj/λj)·Ca²(0,j) + Σ_k (λk·pk,j/λj)·(pk,j·Cd²(k) + 1 − pk,j)`
`Ce² = C²[Te] = Cs² + (1+C²[R1])·a·(1−a)·E[R1]/E[Ts]`
`E[Ts(k)] = Σᵢ (λi,k/λk)·E[Ts(i,k)] = WLk/λk`
`Cs²(k) = [Σᵢ (λi,k/λk)·E[Ts(i,k)]²·(1+Cs²(i,k))]/(Σᵢ (λi,k/λk)·E[Ts(i,k)])² − 1`
`CTs = ((k−1)/2)·E[Ta(I)] + E[Ts(B)] + ((C²[Ta(B)]+C²[Ts(B)])/2)·(u(B)/(1−u(B)))·E[Ts(B)]`

---

*End of document – Exam 19/09/2024 solutions (multiple choice and open exercises).*
