---
type: exercises
chapter: exam
topic: Exam 01/07/2025 solutions (commodity hedging with futures, breakeven with learning effect, availability & MTBF, workstation sequencing by variability, M/M/1 utilization meaning, learning curve & contribution margin, M/E2/2/2 non-identical servers, batch-service workstation, open network with feedback loop and parallel machines)
priority: 2
description: Soluzioni del compito d'esame AMPS del 01/07/2025 (prima chiamata) – domande a scelta multipla ed esercizi aperti
---

# Analysis and Management of Production Systems – 01/07/2025 – Solutions

---

## Multiple-Choice Questions

**1) Which of the following is a correct comment for the following statement "A firm whose operations need significant amounts of a commodity X can try to protect itself against price increases by buying X and keeping it in inventory, or by buying futures for X on a commodity exchange"?**
- a) The statement is partially correct, since it is producers of the commodity who should buy futures. A firm that buys a commodity should sell futures instead.
- b) The statement is correct, but one should add that buying futures is always the best choice, since keeping goods in inventory is obviously more expensive, due to financing costs and physical storage cost.
- c) The statement is not correct, since the proper alternative is to enter a forward contract with a supplier at a fixed price. Commodities futures are traded by financial entities and speculators, and not by producers.
- **d) All the above comments have significant mistakes. ✓**

[a] is wrong, since buyers of a commodity hedge against adverse price changes by buying futures, while producers sell them. [b] is wrong, since it is true that keeping goods in inventory implies financing costs and physical storage cost, but this difference is taken into account when pricing futures. Moreover, there are cases in which there might be a shortage of goods, which would make futures contracts useless. [c] is also wrong, since commodities futures are traded by both industrial actors (buyers and producers) and speculators. Therefore, [d] is the right answer.

**2) A firm must choose between two production technologies with different fixed and variable costs, and a quick calculation gives you a breakeven volume between the two equal to X. You are now told that one of the two technologies might be subject to a significant learning effect. The real breakeven volume between the two…**
- **a) will become higher than X ✓**
- b) will become lower than X
- c) will not change, since only one of the two technologies is subject to the learning effect
- d) will not change, since the learning effect does not have an impact on this choice

Total cost as a function of volume is usually represented by straight lines. If learning effects take place, the line bends and becomes a concave curve. Therefore, the intersection between two lines moves to the right (i.e., the real breakeven volume becomes higher).

**3) If the availability of a machine is 0.9 and the mean repair time is 10 minutes, which is the mean time between two failures?**
- a) 50 minutes
- **b) 90 minutes ✓**
- c) 100 minutes
- d) 110 minutes

`A = E[F]/(E[F]+E[R]) → A·(E[F]+E[R]) − E[F] = 0 → (0.9−1)·E[F] = −0.9·E[R] → E[F] = 0.9·10/0.1 = 90 min`

**4) Consider the following two workstations: WS1 with E[Ts] = 20 min exponentially distributed, WS2 with E[Ts] = 20 min, σs = 25 min. The products need to be processed by both WS1 and WS2. Having the possibility to choose the sequence, which is the best order of workstation in terms of line performance?**
- **a) Firstly WS1, then WS2 ✓**
- b) Firstly WS2, then WS1
- c) The order of the workstations doesn't affect the performance of the line
- d) We don't have enough data to answer (i.e., arrival rate)

Firstly WS1 because it is the WS with the lower variability (see Ex. 3 in the slides "05_Multiple-Stage Factory Models").

**5) What is the meaning of the utilization in an M/M/1 system?**
- a) The probability that there are no jobs in the system
- b) The average number of jobs in the queue
- c) The average time spent by a job in the system
- **d) The average fraction of time that the server is busy ✓**

The utilization is the percentage of time that the WS is processing items (i.e., it is busy).

---

## Open Questions and Exercises

### 6) Learning Curve and Contribution Margin

In the last year, company XYZ has started producing a component for a large customer firm. XYZ has produced 180,000 units with an average variable production cost of 124 $, and has experienced a 4% reduction in production cost at each doubling of production. Up to now, the customer has accepted paying a price equal to 160 $/unit. The customer is now telling XYZ that the demand for the next year may reach 300,000 units, but is asking for a 10% price reduction. XYZ is willing to say yes, as long as the contribution margin as a percentage of price will not become lower than 20%. Is this the case? *[4 points]*

**Reminder.** `C(kn)/C(n) = k^(−b)`, and this holds for average costs as well, since `C̄(kn)/C̄(n) = C(kn)/C(n)` (same integral relations as in the other exams).

| Item                       | Value     |
|----------------------------|-----------|
| k                          | 2         |
| Saving                     | 4%        |
| b                          | 0,058894  |
| Y1 volume                  | 180000    |
| Y1 average cost $/unit     | 124       |
| Y1 price $/unit            | 160       |
| C(1) $                     | 237,9922  |
| Year 1 margin k$           | 6480      |
| Year 1 % margin            | 22,5%     |
| Year 2 volume              | 300000    |
| Year 2 average cost $/unit | 112,8642  |
| Year 2 price reduction     | 10%       |
| Year 2 price $/unit        | 144       |
| Year 2 margin k€           | 9340,735  |
| Year 2 % margin            | 21,6%     |

The deal is acceptable.

### 7) M/E2/2/2 with Non-Identical Service Rates

Consider a M/E2/2/2 system with non-identical service rate. Denoting λ the mean arrival rate, µ the mean processing rate of the faster machine and γ the mean processing rate of the slower machine. If both machines are available, the new job is assigned to the faster machine.
- **a)** Complete the state diagram of the system. Each state is denoted by three digits: first digit represents the number of items in the system, second digit represents the current phase of the Erlang of the first machine, third digit represents the current phase of the Erlang of the second machine (e.g., state 102 means 1 item in the system, first machine empty, second machine processing the item in the second phase of the Erlang).
- **b)** Write the balance equation cutting the graph in three points at your choice. *[5 points]*

**a) State diagram.** Nine states, each labelled with a three-digit code (number of items in system, current Erlang phase of machine 1 = faster, current Erlang phase of machine 2 = slower): **0, 110, 120, 101, 102, 211, 212, 221, 222**. From the empty state 0, an arrival (rate λ) opens either machine: it goes to 110 (job in phase 1 of the fast machine) — or, when only the slow machine is used, to 101/102. Erlang-phase completions advance/clear a machine at rate **2µ** (fast machine, two-phase Erlang) and **2γ** (slow machine). Adding a second job moves the system to the two-item states 211/212/221/222 (both machines busy, with the two digits giving each machine's phase). Arrivals raise the job count (capped at 2 in system), service completions lower it; cutting the resulting lattice at three places gives the balance equations below.

**b) Three balance equations cutting the graph:**

`λ·p0 = 2µ·p120 + 2γ·p102`
`λ·p110 + λ·p102 = 2µ·p211 + 2γ·p211`
`2γ·p221 + 2µ·p212 = 2µ·p222 + 2γ·p222`

### 8-vers.1) Batch-Service Workstation, Two Products

A batch service workstation processes two types of products, type A with E[Ts(A)] = 10 minutes, cs²(A) = 0.8, and type B with E[Ts(B)] = 15 minutes, cs²(B) = 1.2. Items arrive one at a time at the workstation, with λA = 20 j/h and λB = 15 j/h. The batch size k is 10 items, for both product types. Compute TH, CT and WIP of the workstation. Use the minutes as time units. *[6 points]*

`λ(I) = 0.583 j/min` (35 j/h); `k = 10`
`λA(B) = 2 B/h = 0.033 B/min`, `λB(B) = 1.5 B/h = 0.025 B/min`, `λ(B) = 0.058 B/min`
`ca²(B) = ca²(I)/k = 1/10 = 0.1`
`WL(1) = 0.033·10 + 0.025·15 = 0.705 = u`
`E[Ts(B)] = WL(1)/λ(B) = 0.705/0.058 = 12.15 min`
`cs²(B) = [0.033/0.058·10²·(1+0.8) + 0.025/0.058·15²·(1+1.2)]/12.15² − 1 = 2.14`
`CT = ((k−1)/2)·E[Ta(I)] + E[Ts(B)] + ((ca²(B)+cs²(B))/2)·(u(B)/(1−u(B)))·E[Ts(B)] = 37.909 min`
`TH = 0.058 B/min`
`WIP = CT·TH = 37.909·0.058 = 2.198 B`

### 8-vers.2) Batch-Service Workstation, Two Products

Same workstation as vers.1, but with λA = 30 j/h and λB = 12 j/h (E[Ts(A)] = 10 min, cs²(A) = 0.8; E[Ts(B)] = 15 min, cs²(B) = 1.2; k = 10). Compute TH, CT and WIP. Use the minutes as time units. *[6 points]*

`λ(I) = 30 + 12 = 42 j/h`; `λ(B) = 42/10 = 4.2 B/h`; `E[Ta(I)] = 1/42 h = 1.43 min`
`λA(B) = 30 j/h = 3 B/h`, `λB(B) = 12 j/h = 1.2 B/h`
`WL = 3·(1/6) + 1.2·(1/4) = 0.8 = u`
`E[Ts(B)] = WL/λ = 0.8/4.2 = 0.19 h = 11.4 min`
`cs²(B) = [3/4.2·(1/6)²·(1+0.8) + 1.2/4.2·(1/4)²·(1+1.2)]/0.19² − 1 = 1.078`
`ca²(B) = ca²(I)/k = 1/10`
`CT = ((k−1)/2)·E[Ta(I)] + E[Ts(B)] + ((ca²(B)+cs²(B))/2)·(u/(1−u))·E[Ts(B)] = (9/2)·(1/42) + 0.19 + ((1/10+1.078)/2)·(0.8/(1−0.8))·0.19 = 0.745 h = 44.7 min`
`TH = 4.2 B/h = 42 j/h = 0.07 B/min = 0.7 j/min`
`WIP(I) = 31.28 j`, `WIP(B) = 3.128 batch`

### 9-vers.1) Network with WS1 = Two Parallel Machines

A network is composed by three workstations (WS1, WS2 and WS3). WS1 contains two parallel machines. The inter-arrival time of items follows an exponential distribution. Compute the CT, WIP and TH of the network. Use the minutes as time units. *[7 points]*

| WS  | WS1    | WS2   | WS3    |
|-----|--------|-------|--------|
| E[Ts]| 15 min| 8 min | 24 min |
| cs² | 1      | 0.8   | 1.2    |

Topology: external 5 j/h → WS1 → WS2; from WS2 a fraction 0.2 goes to WS3, the rest exits; WS3 feeds back to WS2.

**Figure (network topology).** Three nodes "1", "2", "3" in a row. The external stream of **5 j/h** enters **WS1** (a node containing **two parallel machines**) on the left; WS1 → WS2. At **WS2** the flow forks: a fraction **0.2** is routed forward to **WS3** while the remainder leaves the line (a downward exit arrow). **WS3 loops back to WS2** (the return arc drawn over the top of the two nodes), so WS2 and WS3 form a feedback loop fed by WS1.

**WS1:**

`λ1 = 5 j/h`
`ca²(1) = 1`
`u1 = λ(1)·E[Ts(1)]/2 = (5/60)·(15/2) = 0.625`
`CT(1) = 25.12 min`
`WIP(1) = CT(1)·λ(1) = (25.12/60)·5 = 2.09 jobs`
`cd²(1) = 1`

**WS2 and WS3:**

`λ2 = 5 j/h + λ3`, `λ3 = 0.2·λ2` → `λ2 = 6.25 j/h`, `λ3 = 1.25 j/h`
`u2 = λ(2)·E[Ts(2)] = (6.25/60)·8 = 0.833`
`u3 = λ(3)·E[Ts(3)] = (1.25/60)·24 = 0.5`
`ca²(2) = (5/6.25)·cd²(1) + (1.25/6.25)·cd²(3)`
`ca²(3) = 0.2·cd²(2) + 1 − 0.2`
`ca²(2) = (5/6.25)·1 + (1.25/6.25)·{(1−0.5²)·ca²(3) + 0.5²·1.2} = 0.8 + 0.2·{0.75·ca²(3) + 0.3}`
`ca²(3) = 0.2·{(1−0.833²)·ca²(2) + 0.833²·0.8} + 1 − 0.2 = 0.2·{0.30557·ca²(2) + 0.555} + 0.8`
`ca²(2) = 0.86 + 0.15·ca²(3)`
`ca²(3) = 0.9111 + 0.0611·ca²(2)`
Thus `ca²(2) = 1.006`, and `ca²(3) = 0.973`.

`CT(2) = (1.006+0.8)/2 · 0.833/(1−0.833) · 8 + 8 = 44.11 min`
`WIP(2) = CT(2)·λ(2) = (44.11/60)·6.25 = 4.60 jobs`
`CT(3) = (0.9726+1.2)/2 · 0.5/(1−0.5) · 24 + 24 = 50.08 min`
`WIP(3) = CT(3)·λ(3) = (50.08/60)·1.25 = 1.04 jobs`

**Network:**

`TH = 5 jobs/hour`
`WIP = WIP(1) + WIP(2) + WIP(3) = 7.73 jobs`
`CT = WIP/TH = 7.73/5 = 1.545 h = 92.7 min`

### 9-vers.2) Network with WS1 = Three Parallel Machines

A network is composed by three workstations (WS1, WS2 and WS3). WS1 contains three parallel machines. The inter-arrival time of items follows an exponential distribution. Compute the CT, WIP and TH of the network. Use the minutes as time units. *[7 points]*

| WS  | WS1    | WS2   | WS3    |
|-----|--------|-------|--------|
| E[Ts]| 26 min| 5 min | 20 min |
| cs² | 1      | 0.8   | 1.2    |

Topology: external 5 j/h → WS1 → WS2; from WS2 a fraction 0.3 goes to WS3, the rest exits; WS3 feeds back to WS2.

**Figure (network topology).** Same layout as vers.1 — external **5 j/h** → **WS1** → **WS2**, with WS2 forking and the rest exiting downward, and **WS3 looping back to WS2** over the top — but here **WS1 contains three parallel machines** and the WS2 → WS3 routing fraction is **0.3**.

**WS1:**

`λ1 = 5 j/h = 0.0833 j/min`
`ca²(1) = 1`
`u1 = λ(1)·E[Ts(1)]/3 = (5/60)·(26/3) = 0.719`
`CT(1) = 42.87 min`
`WIP(1) = CT(1)·λ(1) = (42.87/60)·5 = 3.56 jobs`
`cd²(1) = 1`

**WS2 and WS3:**

`λ2 = 5 j/h + λ3`, `λ3 = 0.3·λ2` → `λ2 = 7.14 j/h = 0.12 j/min`, `λ3 = 0.036 j/min`
`u2 = λ(2)·E[Ts(2)] = 0.12·5 = 0.6`
`u3 = λ(3)·E[Ts(3)] = 0.036·20 = 0.72`
`ca²(2) = (0.083/0.12)·cd²(1) + (0.036/0.12)·cd²(3)`
`ca²(3) = 0.3·cd²(2) + 1 − 0.3`
`ca²(2) = (0.083/0.12)·1 + (0.036/0.12)·{(1−0.72²)·ca²(3) + 0.72²·1.2} = 0.69 + 0.3·{0.48·ca²(3) + 0.62}`
`ca²(3) = 0.3·{(1−0.6²)·ca²(2) + 0.6²·0.8} + 1 − 0.3 = 0.3·{0.64·ca²(2) + 0.288} + 0.7`
`ca²(2) = 0.876 + 0.144·ca²(3)`
`ca²(3) = 0.786 + 0.192·ca²(2)`
Thus `ca²(2) = 1.018`, and `ca²(3) = 0.981`.

`CT(2) = (1.018+0.8)/2 · 0.6/(1−0.6) · 5 + 5 = 11.82 min`
`WIP(2) = CT(2)·λ(2) = 11.82·0.12 = 1.42 jobs`
`CT(3) = (0.981+1.2)/2 · 0.72/(1−0.72) · 20 + 20 = 76.08 min`
`WIP(3) = CT(3)·λ(3) = 76.08·0.036 = 2.74 jobs`

**Network:**

`TH = 0.083 jobs/min`
`WIP = WIP(1) + WIP(2) + WIP(3) = 7.72 jobs`
`CT = WIP/TH = 7.73/0.083 = 93.01 min`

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
`pjk = (Σᵢ λij·p^i_jk)/λj`
`E[Ts(k)] = Σᵢ (λi,k/λk)·E[Ts(i,k)] = WLk/λk`
`Cs²(k) = [Σᵢ (λi,k/λk)·E[Ts(i,k)]²·(1+Cs²(i,k))]/(Σᵢ (λi,k/λk)·E[Ts(i,k)])² − 1`

Batch-service formulas:

`CT(I) = ((k−1)/2)·E[Ta(I)] + ((Ca²(I)+Cs²(I))/2)·(u/(1−u))·E[Ts(I)] + ((k−1)/2)·E[Ts(I)] + E[Ts(I)]`
`Cd²(I) = Ca²(I)·(1−u²) + (k−1)·(1−u)² + u²·Cs²(I)`
`CT(I) = ((k−1)/2)·E[Ta(I)] + ((Ca²(I)/k + Cs²(B))/2)·(u/(1−u))·E[Ts(B)] + ((k+1)/2)·E[Ts(I)] + E[R]`
`CT(I) = ((k−1)/2)·E[Ta(I)] + E[Ts(B)] + ((Ca²(B)+Cs²(B))/2)·(u(B)/(1−u(B)))·E[Ts(B)]`
`Cd²(I) = k·Cd²(B) + k − 1`

---

*End of document – Exam 01/07/2025 solutions (multiple choice and open exercises).*
