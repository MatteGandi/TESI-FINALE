---
type: exercises
chapter: exam
topic: Exam 01/07/2024 solutions (Data Envelopment Analysis efficiency frontier, breakeven with learning effect, meaning of lambda*P0, departure SCV at high utilization, minimum number of machines, learning curve with sunk-cost negotiation, antenna line TH/CT/CTq/WIP/WIPq with failures and VSM, M/E3/1/3 performance from probability vector, two batch-service workstations with re-entrant routing)
priority: 2
description: Soluzioni del compito d'esame AMPS del 01/07/2024 (A.A. 2023/2024) – domande a scelta multipla ed esercizi aperti
---

# Analysis and Management of Production Systems – A.A. 2023/2024 – 01/07/2024

Multiple-choice answer key (correct answer: 2 points, wrong answer: −0.5):

| 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|
| C | B | C | A | B |

---

## Multiple-Choice Questions

**1) Firm XYZ operates 12 plants, where it produces two products, Output 1 and Output 2. XYZ has evaluated the performance of these plants by working on an efficiency indicator, given by the ratio between the two Outputs and the main input (i.e. hours worked). Should XYZ decide to use Data Envelopment Analysis on this data, you would expect…**
- a) nothing, since DEA is used to work on product quality and not on efficiency
- b) DEA would suggest A, L, B, E are the most efficient plants, whereas I is the least efficient one
- **c) DEA would suggest A, F, I, G, E are the most efficient plants, whereas B is the least efficient one ✓**
- d) DEA would suggest I is the most efficient plant, since it produces the most in aggregate

Plant data (ratios):

| Plant | volume of P1 / hours worked | volume of P2 / hours worked | total (P1+P2) / hours worked |
|-------|------|------|-----|
| A | 1.2 | 7.2 | 8.4 |
| B | 2.8 | 3.5 | 6.3 |
| C | 4   | 4   | 8   |
| D | 2.5 | 5.7 | 8.2 |
| E | 6   | 1   | 7   |
| F | 3   | 6   | 9   |
| G | 5.5 | 2.2 | 7.7 |
| H | 2.4 | 6   | 8.4 |
| I | 4.5 | 4.5 | 9   |
| J | 3.5 | 3.5 | 7   |
| K | 3.2 | 4.5 | 7.7 |
| L | 1.5 | 6.4 | 7.9 |

**Figure (scatter plot).** The 12 plants are plotted on the axes "volume of P1 / hours worked" (x, range 0–8) and "volume of P2 / hours worked" (y, range 0–8). Reading the cloud of points: A (1.2, 7.2) is highest on the left, followed downward-right by L (1.5, 6.4), H (2.4, 6) and F (3, 6), with D (2.5, 5.7) just below; a central cluster holds K (3.2, 4.5), C (4, 4), I (4.5, 4.5) and the lower pair B (2.8, 3.5), J (3.5, 3.5); G (5.5, 2.2) and E (6, 1) sit low on the right. The DEA efficiency frontier is the outer (north-east) envelope of the cloud, joining A → F → I → G → E; every other plant lies inside this frontier, and B is the most interior (dominated) point, hence the least efficient.

DEA looks at efficiency of production units (so, answer a is wrong) by accepting that each unit might have a different production mix. This leads to defining an efficiency frontier containing a number of "efficient" production units (so, answer d is wrong). The efficiency frontier looks at the units who produce the most (so, answer c is right and answer b is wrong).

**2) Firm ABC is evaluating two alternative technologies, X and Y, with X more capital intensive than Y. ABC has made a simple calculation, by dividing the differences between fixed and variable costs of the two technologies, and determined the breakeven volume BV, beyond which X should be preferred. In making a final choice, ABC would like to consider the possibility that learning effects may also have an impact. Which of the following statements is true?**
- a) There is a mistake in the text, since BV defines the volume beyond which Y, and not X, should be preferred
- **b) With learning effects, the real breakeven volume becomes greater than the value BV calculated as defined above ✓**
- c) Learning effects have no impact on the breakeven volume
- d) With learning effects, the real breakeven volume becomes smaller than the value BV calculated as defined above

Learning effects progressively reduce variable costs, so that the total cost curves are not straight lines anymore, but concave curves. This influences the breakeven volume between alternative technologies (so, answer c is wrong) by pushing the BV to the right (so, b is right and d is wrong). Answer a is also wrong, since a capital intensive technology is more attractive at volumes greater than BV, and not the opposite.

**3) Given λ as arrival rate of jobs at a WS, and P0 the probability of being in state 0, what is the meaning of the quantity λ*P0?**
- a) The probability that the WS is idle
- b) The probability that the system is full
- **c) The rate of jobs arriving to the WS when there are no items in the system ✓**
- d) The inter-arrival time of jobs when the system is in state 0

a) is wrong because the probability that the WS is idle is P0, b) is wrong because the probability that the system is full is Pn, d) is wrong because the quantity λ*P0 cannot be a time.

**4) In a WS with high utilization, why the squared coefficient of variation of departure time is similar to the squared coefficient of variation of the processing time?**
- **a) Because many items accumulate in the queue and the variability of arrivals becomes irrelevant ✓**
- b) Because the TH is equal to the arrival rate in an unlimited system
- c) Because Cd2 depends only on the processing rate and does not consider the arrival rate
- d) Because when the utilization is high the performance of the WS get worse

See slides 6 and 7 of Lesson 5: Multiple stage factory models. Statements reported in answers b) and d) are correct but they are not related to the Cd2 concept. Answer c) is wrong because Cd2 depends on the utilization, that depends on both the processing time and arrival rate.

**5) The arrival rate of jobs to a workstation is 5 j/h. Which is the minimum number of machines with processing time of 30 minutes needed to satisfy the arrival rate at the workstation?**
- a) 2
- **b) 3 ✓**
- c) 5
- d) 10

`μ = 1/0.5 = 2 j/h` and `u = λ/(c·μ)`; if u = 1 then `c = λ/μ = 5/2 = 2.5`, so the minimum number of machines is 3.

---

## Open Questions and Exercises

### 6) Learning Curve and Sunk-Cost Negotiation

MM is a supplier to the aerospace industry, and is supplying a large customer with a component. The original contract required MM to invest 450 000 USD up front to develop the part and granted a unit price of 200 USD and a minimum volume equal to 8 000 parts. Up to now, the contract appeared to be quite profitable, also due to learning economies, which follow a learning rate b = 0.032. Specifically, the cumulated production up to now amounted to 3200 parts and the average variable cost was 112.6 USD.
- **a)** Without discounting cash flows, and considering the initial investment, estimate the profitability that MM is expecting from this contract.
- **b)** The customer is now asking for a price reduction of 10% and reducing its commitment to 5000 parts. Estimate the new profitability.
- **c)** The Managing Director of MM is about to enter a tough negotiation meeting with the customer. What position should she keep? *[4 points]*

| Item                              | a) original    | b) new          |
|-----------------------------------|----------------|-----------------|
| initial production (parts)        | 3200           | 3200            |
| average initial cost USD          | 112.6          | 112.6           |
| b                                 | 0.032          | 0.032           |
| C(1) USD                          | 141.1167       | 141.1167        |
| expected / new volume             | 8000           | 5000            |
| average cost throughout USD       | 109.3464       | 111.0034        |
| unit price USD                    | 200            | 180 (−10%)      |
| average contribution margin USD   | 90.65365       | 68.99663        |
| overall contribution margin k€    | 725.2292       | 344.9832        |
| investment k€                     | 450            | 450             |
| profit                            | 275.2292       | −105.017        |

**c)** The MD of MM can try asking for a higher volume and/or price to keep overall profitability of the contract positive, explaining how the combined reduction in volume and price is a big problem to her. However, given that the 450 kUSD spent in component-specific R&D are now a sunk cost, and the customer knows it, she does not have any bargaining power, and will have to accept whatever comes out of the meeting.

### 7) Antenna Line with Failures and Value Stream Mapping

The company Ant-Communications produces antennas for 10 hours a day, 5 days a week. The company receives orders on a weekly basis: on average, 4500 antennas are requested every week, with a squared coefficient of variation of 1.2. The first operation is cutting the copper wire: the cutting machine takes 30 seconds, with a squared coefficient of variation of 0.36; the single machine is old and tends to overheat, so every 3 hours of work the process must be stopped to cool down (an operator restarts it, taking on average 20 minutes with a standard deviation of 10 minutes). The second operation is the coating to protect the wires, on a workstation of 2 parallel machines, taking 60 seconds with a variance of 2500 s². The third workstation installs the connector on a single machine, taking 35 seconds, exponentially distributed. Compute the performance (TH, CT, CTq, WIP and WIPq) of each workstation and of the entire line, and represent the process with the Value Stream Mapping formalism, knowing that: the production controller manages the line through weekly programming; the customer provides a 60-day purchase forecast and a precise order schedule every two weeks; the order to the supplier is done weekly; the supplier delivers once per week with the material for 4500 antennas; shipments to the customer are made once per day as a batch of 900 antennas. *[8 points]*

`1 week = 50 h` (10 h × 5 days); `λ = 4500/50 = 90 j/h = 1.5 j/min`; `ca² = 1.2`

**WS1 (cutting):**

`E[Ts] = 30 s = 0.5 min`, `cs² = 0.36`, `E[F] = 3 h = 180 min`, `E[R] = 20 min`, `σ[R] = 10 min → C²[R] = (10/20)² = 0.25`
`a = E[F]/(E[F]+E[R]) = 180/200 = 0.9`
`E[Te] = E[Ts]/a = 0.5/0.9 = 0.556 min`
`ce² = cs² + (1+C²[R])·a·(1−a)·E[R]/E[Ts] = 0.36 + (1+0.25)·0.9·(1−0.9)·20/0.5 = 4.86`
`u = λ·E[Te] = 1.5·0.556 = 0.83`
`cd² = (1−u²)·ca² + u²·ce² = 3.74`
`CT = (ca²+ce²)/2 · u/(1−u) · E[Te] + E[Te] = 8.97 min`
`WIP = λ·CT = 13.46 j`

**WS2 (coating, 2 parallel machines):**

`E[Ts] = 60 s = 1 min`, `V[Ts] = 2500 s² → cs² = 0.694`, `c = 2`, `ca²(2) = cd²(1) = 3.74`
`u = λ·E[Ts]/c = 1.5·1/2 = 0.75`
`cd² = (1−u²)·ca² + u²·(cs²+√c−1)/√c = 2.078`
`CT = (ca²+cs²)/2 · (u^(√(2c+2)−1)/(c(1−u))) · E[Ts] + E[Ts] = 3.82 min`
`WIP = λ·CT = 5.88 j`

**WS3 (connector, single machine):**

`E[Ts] = 35 s = 0.583 min`, exponential → `cs² = 1`, `ca²(3) = cd²(2) = 2.078`
`u = λ·E[Ts] = 1.5·0.583 = 0.875`
`CT = 6.867 min`
`WIP = λ·CT = 10.3 j`

**LINE:**

`TH = 1.5 j/min`
`WIP_line = 29.65 j`
`CT_line = 18.76 min`

**Figure (Value Stream Map).** Top row, left to right: the **Supplier** factory icon (with a data box "Raw mat."), the **Production Control** box in the centre, and the **Customer** factory icon on the right ("4500 pcs/week"). *Information flows* (thin arrows): the customer pushes a "60-day forecast" and "2-weeks orders" into Production Control; Production Control sends a "Weekly ord." up to the supplier and a "daily sched. ship." down to Shipping; a "WEEKLY PLANNING" banner spans the control level. *Material flows* (wide arrows): the supplier delivers "1× week" into an inbound inventory triangle, then material passes through the three process boxes in series — **CUTTING** (C/T = 0.56 min, Uptime 90%) → **COATING** (C/T = 1 min, Uptime 100%) → **CONN. INST.** (C/T = 0.58 min, Uptime 100%) — each preceded by an inventory triangle, and finally to **Shipping** ("1× day", batch of 900) and the customer. *Timeline* (saw-tooth at the bottom): it alternates lead-time segments (upper steps) and value-adding process times (lower steps): 2.5 d, then 0.56 min, 2.93 min, 1 min, 6.27 min, 0.58 min, and finally 3 d + 17.65 min, 2.14 min.

### 8) M/E3/1/3 Performance Measures

Consider an M/E3/1/3 model with an arrival rate of 8 j/h and a service rate of 4 j/h. Compute the system performance measures of TH, WIP, WIPq, and CT, given the steady-state probability vector
`p = [p0, p1,1, p1,2, p1,3, p2,1, p2,2, p2,3, p3,1, p3,2, p3,3]ᵀ = [0.0305, 0.0565, 0.0339, 0.0204, 0.1600, 0.1096, 0.0739, 0.1066, 0.1797, 0.2289]ᵀ`
where p_{m,n} is the state probability, m the number of jobs in the facility and n the Erlang phase. *[4 points]*

- **a) TH:** `λe = λ(1 − p_nmax) = 8(1 − 0.5152) = 3.8784 jobs/hour`
- **b) WIP:** `WIP = (p1,1 + p1,2 + p1,3) + 2(p2,1 + p2,2 + p2,3) + 3(p3,1 + p3,2 + p3,3) = 2.3434 jobs`
- **c) WIPq:** `WIPq = (p2,1 + p2,2 + p2,3) + 2(p3,1 + p3,2 + p3,3) = 1.3739 jobs`
- **d) CT:** `CT = WIP/λe = 0.6042 hours`

### 9) Two Batch-Service Workstations with Re-Entrant Routing

A system is composed by two single-machine workstations (WS1 and WS2). Both the workstations have a batch service processing, able to process 10 items simultaneously. The items arrive individually at WS1 with a rate of 25 j/h and ca²=2. The items are batched with k=10, and they are processed firstly by WS1, then by WS2, and then again by WS1. Then, the batches leave the system. The batch processing time of the first operation is 12 minutes with cs²=1, of the second operation 15 minutes with cs²=1.5, and of the third operation 9 minutes with cs²=1.5. Compute the CT, WIP and TH of the system. Use the hours as time units. *[6 points]*

**Figure (re-entrant routing).** Items enter from the left at rate λ(I) and are grouped into batches (k = 10) at the entry of **WS1** (drawn as a single-machine batch box with the small "oven/batch" symbol). The batch flow then goes WS1 → **WS2** (rate λ2), and WS2 → WS1 again (the re-entrant loop drawn back to the left, where the third operation is performed); after the second visit to WS1 the batches leave the system. So WS1 is visited twice (op1 then op3) and WS2 once (op2).

`λ(I) = 25 j/h`, `ca²(I) = 2`, `k = 10`
`λ(B) = λ(I)/k = 2.5 B/h`, `ca²(B) = ca²(I)/k = 0.2`
`E[Ts(1,1)] = 12 min = 0.2 h`, `cs²(1,1) = 1` (op1 at WS1)
`E[Ts(2,1)] = 15 min = 0.25 h`, `cs²(2,1) = 1.5` (op2 at WS2)
`E[Ts(3,1)] = 9 min = 0.15 h`, `cs²(3,1) = 1.5` (op3 again at WS1)

**Arrival rates:**

`λ1 = 2.5 + λ2`, `λ2 = 0.5·λ1` → `λ1 = 5 B/h`, `λ2 = 2.5 B/h`

**Workload and processing parameters:**

`WL1 = 2.5·0.2 + 2.5·0.15 = 0.875 → u1`
`u2 = λ2·E[Ts(2)] = 2.5·0.25 = 0.625`
`E[Ts(1)] = WL1/λ1 = 0.875/5 = 0.175 h`
`cs²(1) = [2.5/5·0.2²·(1+1) + 2.5/5·0.15²·(1+1.5)]/0.175² − 1 = 1.22`

**Variability of arrivals:**

`cd²(1) = (1−u1²)·ca²(1) + u1²·cs²(1) = 0.23·ca²(1) + 0.93`
`cd²(2) = (1−u2²)·ca²(2) + u2²·cs²(2) = 0.61·ca²(2) + 0.59`
`ca²(1) = (2.5/5)·ca²(B) + (2.5/5)·cd²(2)` (MERGING of external batches and the WS2 return)
`ca²(2) = 0.5·cd²(1) + 1 − 0.5` (SPLITTING toward WS2)
Solving the system → `ca²(1) = 0.73`, and `ca²(2) = 1.05`.

**WS performance** (CT = batch-forming time + waiting in queue + processing time):

`CT(1) = ((k−1)/2)·E[Ta(I)] + ((ca²(1)+cs²(1))/2)·(u1/(1−u1))·E[Ts(1)] + E[Ts(1)] = 1.55 h`
`WIP(1) = λ1·CT(1) = 5·1.55 = 7.75 batches = 77.5 j`
`CT(2) = ((ca²(2)+cs²(2))/2)·(u2/(1−u2))·E[Ts(2)] + E[Ts(2)] = 0.78 h`
`WIP(2) = λ2·CT(2) = 2.5·0.78 = 1.95 batch = 19.5 j`

**System:**

`WIP_tot = 77.5 + 19.5 = 97 j`
`TH = 25 j/h`
`CT = WIP_tot/TH = 97/25 = 3.88 h`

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

*End of document – Exam 01/07/2024 solutions (multiple choice and open exercises).*
