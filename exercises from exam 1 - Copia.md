---
type: exercises
chapter: exam
topic: Exam 19/09/2025 solutions (utilization, group technology advantages, Flow Process Chart symbols, product vs mix flexibility, stock-sharing incentives, Crawford-Boeing learning effect on log-log scale, batch forming for setup reduction, M/E3/1/3 performance from probability vector, multi-product facility with rework and failures)
priority: 2
description: Soluzioni del compito d'esame AMPS del 19/09/2025 (terza chiamata) – domande a scelta multipla ed esercizi aperti
---

# Analysis and Management of Production Systems – A.A. 2024/2025 – 19/09/2025 – Solutions

---

## Multiple-Choice Questions

**1) A workstation has a processing rate of 12 j/h. The inter arrival time of jobs to the workstation is 20 min. Which is the utilization of the workstation?**
- **a) 25% ✓**
- b) 50%
- c) 70%
- d) 90%

(The arrival rate is `λ = 1/20 min = 3 j/h`, so `u = λ/μ = 3/12 = 0.25`.)

**2) Which of the following statement is an advantage of the group technology?**
- a) It increases the material handling and transport because items move inside the cells
- b) It reduces the inter-arrival time of items
- c) It increases the WIP and the variability of production cell
- **d) It reduces the processing time due to the reduced setup times between part types ✓**

**3) Which is the meaning of the square symbol in the Flow Process Chart formalism?**
- a) Processing activity
- **b) Quality check ✓**
- c) Transport
- d) Warehouse

**4) You are in a meeting, discussing the features of the production line in one of your company's factories, and a consultant is repeatedly using the terms "product flexibility" and "mix flexibility". During the coffee break, the CEO of the company asks you "just for clarity, do these two terms mean the same thing"? Your answer is…**
- **a) not really, since they have different meanings. Product flexibility looks at the variety of products you are able to produce in principle, whereas mix flexibility looks at the variety of products you are able produce now ✓**
- b) not really, since they have different meanings. Product flexibility looks at the variety of products you are able to produce now, whereas mix flexibility looks at the variety of products you are able produce in principle.
- c) not really, since they have different meanings. Product flexibility looks at the variety of products you are able to produce, whereas mix flexibility looks at the different process plans with which you can produce a given product
- d) yes, they are synonymous with one another

This is simply a matter of definitions, and the right one is [a].

**5) You are hired as a consultant by an apparel company that wishes to implement a stock sharing system between its different stores. Initially, you suggest adopting an IT system allowing every store to have visibility over other stores' inventory. Then, you suggest introducing a combination of penalties for store managers who experience a stockout and prizes for those who step in to fulfill these missing items. When asked why, your core answer should be:**
- a) this policy is a form of "gamification", and is necessary to make managers alert and interested in using the system
- b) this policy provides the right incentives to store managers to carry stock and not to free ride on their colleagues', which would result in some stores with a huge inventory and other stores with none
- **c) this policy provides the right incentives to store managers to carry stock and not to free ride on their colleagues', which would result in all stores having less inventory than optimal ✓**
- d) this policy is necessary to make store managers focused on ordering the "ideal" assortment for their local customers, and discourage them from using a system that must be considered just as a backup

[a] is not wrong, but it's clearly not the core reason. As in any supply chain, the issue has to do with creating the right set of incentives so that all actors take decisions that converge to the global optimum. [d] is wrong, because not using the stock sharing system is not an objective and – if it were – you should only introduce penalties for using it. The main point is indeed the attempt to avoid that managers might free ride on their colleagues' assortments, but this would lead to everyone having less inventory (as in [c]) and not to have an uneven distribution of assortment.

---

## Open Questions and Exercises

### 6) Crawford-Boeing Learning Effect (Graphical, log-log)

You are an analyst with the International Energy Agency, studying the evolution of the prices of electrolyzers over the last few years. Given the data below, you are asked whether (i) there has been a Crawford-Boeing learning effect; (ii) whether the learning rate has been constant or not; (iii) in the case of the latter, in which year the discontinuity has occurred; (iv) quick estimates of the learning rate(s) that were present in this timeframe. Solve graphically, on a log-log scale. Model: `C(n) = C(1)·n^(−b)`.

Compute cumulated volume and work on a log-log scale:

| Year             | 2013  | 2014  | 2015  | 2016  | 2017  | 2018   | 2019   | 2020   | 2021   | 2022   | 2023   | 2024   |
|------------------|-------|-------|-------|-------|-------|--------|--------|--------|--------|--------|--------|--------|
| Volume           | 1200  | 1450  | 1550  | 1850  | 2100  | 2400   | 2800   | 3500   | 4000   | 5000   | 6500   | 8200   |
| Cumulated volume n| 1200 | 2650  | 4200  | 6050  | 8150  | 10550  | 13350  | 16850  | 20850  | 25850  | 32350  | 40550  |
| Cost             | 1017  | 987   | 965   | 953   | 940   | 935    | 922    | 875    | 815    | 775    | 743    | 705    |
| log(n)           | 3,079 | 3,423 | 3,623 | 3,782 | 3,911 | 4,023  | 4,125  | 4,227  | 4,319  | 4,412  | 4,510  | 4,608  |
| log(cost)        | 3,007 | 2,994 | 2,985 | 2,979 | 2,973 | 2,971  | 2,965  | 2,942  | 2,911  | 2,889  | 2,871  | 2,848  |

**Figure (log-log scatter with two fitted segments).** Horizontal axis log(n) (cumulated volume, ticks from ~3.0 to ~4.8), vertical axis log(C(n)) (ticks from ~2.84 to ~3.02). The twelve plotted points descend along a shallow, nearly straight line from 2013 (log n ≈ 3.08, log C ≈ 3.007) to 2019 (log n ≈ 4.13, log C ≈ 2.965); at the 2020 point (log n ≈ 4.23, log C ≈ 2.942) the slope changes visibly and the points fall along a much steeper straight line down to 2024 (log n ≈ 4.61, log C ≈ 2.848). The clear "knee" at 2020 is the discontinuity; the two slopes give the two learning rates computed below (b = 0.04 then b = 0.241).

Answers:
- **(i)** Yes, the log-log graph shows a decrease in cost that follows straight lines, which implies that the Crawford-Boeing learning effect is there.
- **(ii)** I see two straight lines with a knee in the middle, which tells that a discontinuity has occurred.
- **(iii)** The discontinuity occurs with the 7th year (i.e., from 2020).
- **(iv)** By computing the pitch (slope) of the two segments: first segment `b = (3.007−2.965)/(4.125−3.079) = 0.04`; second segment `b = (2.965−2.848)/(4.608−4.125) = 0.241`.

### 7-vers.1) Batch Forming for Setup Reduction

A workstation receives items individually, then batches of 10 items are formed for setup reduction. The average setup time is 5 minutes, exponentially distributed, and the average individual processing time is 2 minutes, exponentially distributed. Items arrive at the workstation at an average rate of 10 jobs/h, with squared coefficient of variation of 1.2. After the individual processing, items are grouped in batch of 50 items for transport to the next workstation. Compute the average CT of items, from the arrival to the workstation to the movement to the next workstation. *[6 points]*

`k = 10`, `E[R] = 5 min`, `c²[R] = 1`, `E[Ts(I)] = 2 min`, `cs²(I) = 1`, `λ(I) = 10 j/h = 0.1666 j/min`, `ca² = 1.2`, `k2 = 50`
`E[Ts(B)] = E[R] + k·E[Ts(I)] = 5 + 10·2 = 25 min`
`cs²(B) = (1·5² + 10·2²)/25² = 0.104`
`u = 0.1666·(E[R]/k + E[Ts(I)]) = 0.1666·(5/10 + 2) = 0.4165`

`CT = ((k−1)/2)·E[Ta(I)] + ((ca²(I)/k + cs²(B))/2)·(u/(1−u))·E[Ts(B)] + ((k+1)/2)·E[Ts(I)] + E[R] + ((k2−1)/2)·E[Ta(I)]`
`= (10−1)/2·6 + ((1.2/10 + 0.104)/2)·(0.4165/(1−0.4165))·25 + (11/2)·2 + 5 + (50−1)/2·6`
`= 27 + 2 + 11 + 5 + 147 = 192 min`

(The five terms correspond to: batch forming k=10; queue; batch disforming + processing; setup time; batch forming k=50.)

**Figure (process flow sketch).** Left to right: individual items arrive at rate λ(I) → **batch-forming** box that groups them into batches of **k = 10** (for setup reduction) → **setup** E[R] applied to the batch → the batch is broken up and items are **processed individually at WS1** → processed items are **re-batched into groups of k₂ = 50** for transport to the next workstation. The CT therefore accumulates: forming the k=10 batch, queueing, disforming + individual processing, the setup, and finally forming the k=50 transport batch.

### 7-vers.2) Batch Forming for Setup Reduction

Same procedure with batches of 8 items, transport batch of 60 items, and arrival squared coefficient of variation of 1.4. *[6 points]*

| Item            | Value         |
|-----------------|---------------|
| lambda(I)       | 10 j/h        |
| lambda(I)       | 0,167 j/min   |
| ca2             | 1,4           |
| E[Ts(I)]        | 2 min         |
| cs2 (I)         | 1             |
| V[Ts(I)]        | 4 min²        |
| k               | 8             |
| E[R]            | 5 min         |
| cr2             | 1             |
| V[R]            | 25 min²       |
| E[Ts(B)]        | 21 min (0,350 h) |
| V[Ts(B)]        | 57 min²       |
| c(Ts(B))²       | 0,129252      |
| u               | 0,438         |
| CT(I)           | 37,48472 min (0,624745 h) |
| k2              | 60            |
| WTBT            | 177,000 min (2,950 h) |
| CT(totale)      | 214,485 min (3,575 h) |

### 8-vers.1) M/E3/1/3 Performance Measures

Consider an M/E3/1/3 model with an arrival rate of 6 j/h and a service rate of 5 j/h. Compute the system performance measures of TH, WIP, WIPq, and CT, given the steady-state probability vector
`p = [p0, p1,1, p1,2, p1,3, p2,1, p2,2, p2,3, p3,1, p3,2, p3,3]ᵀ = [0.1386, 0.1087, 0.0776, 0.0555, 0.1274, 0.1132, 0.0967, 0.0510, 0.0963, 0.1350]ᵀ`
where p_{m,n} is the state probability, m the number of jobs in the facility and n the Erlang phase. *[4 points]*

- **a) TH:** `λe = λ(1 − p_nmax) = 6(1 − 0.2822) = 4.3068 jobs/hour`
- **b) WIP:** `WIP = (p1,1 + p1,2 + p1,3) + 2(p2,1 + p2,2 + p2,3) + 3(p3,1 + p3,2 + p3,3) = 1.7631 jobs`
- **c) WIPq:** `WIPq = (p2,1 + p2,2 + p2,3) + 2(p3,1 + p3,2 + p3,3) = 0.9018 jobs`
- **d) CT:** `CT = WIP/λe = 0.4094 hours`

### 8-vers.2) M/E3/1/3 Performance Measures

Consider an M/E3/1/3 model with an arrival rate of 4 j/h and a service rate of 3 j/h, given the steady-state probability vector
`p = [0.1064, 0.0986, 0.0683, 0.0473, 0.1379, 0.1165, 0.0952, 0.0613, 0.1131, 0.1554]ᵀ`. *[4 points]*

- **e) TH:** `λe = λ(1 − p_nmax) = 4(1 − 0.3298) = 2.6809 jobs/hour`
- **f) WIP:** `WIP = (p1,1 + p1,2 + p1,3) + 2(p2,1 + p2,2 + p2,3) + 3(p3,1 + p3,2 + p3,3) = 1.9028 jobs`
- **g) WIPq:** `WIPq = (p2,1 + p2,2 + p2,3) + 2(p3,1 + p3,2 + p3,3) = 1.0092 jobs`
- **h) CT:** `CT = WIP/λe = 0.7098 hours`

### 9) Multi-Product Facility with Rework and Failures

A facility is composed by 3 workstations and produces 2 types of products (A and B).
- Product A is processed by WS1 and WS3. Processing times are exponentially distributed, with average values of 0.25 h and 0.15 h, respectively. In the 20% of the cases, the product needs to be reworked by WS3.
- Product B is processed by WS2 and WS3. Processing times are exponentially distributed, with average values of 0.4 h and 0.2 h, respectively.

WS2 is subjected to breakdowns. A failure occurs on average every 50 h and the average repair time is 5 h, exponentially distributed. The inter-arrival times of product types are exponentially distributed: type 1 with average rate of 3 j/h, and type 2 with average rate of 1 j/h. Find the system performance measures. Use the hours as time units. *[8 points]*

**WS1 (only type A):**

`u = λ·E[T] = 3·0.25 = 0.75`
`CT = (ca²+cs²)/2 · u/(1−u) · E[T] + E[T] = (1+1)/2 · 0.75/(1−0.75) · 0.25 + 0.25 = 1 h`
`WIP = CT·λ = 1·3 = 3 jobs`
`cd² = 1`

**WS2 (only type B + Failure):**

`A = E[F]/(E[F]+E[R]) = 50/55 = 0.91`
`E[Te] = 0.4/0.91 = 0.44`
`ce² = C²[Te] = cs² + (1+C²[R1])·a·(1−a)·E[R1]/E[Ts] = 3.07`
`u = λ·E[Te] = 1·0.44 = 0.44`
`CT = (ca²+ce²)/2 · u/(1−u) · E[Te] + E[Te] = (1+3.07)/2 · 0.44/(1−0.44) · 0.44 + 0.44 = 1.14 h`
`WIP = CT·λ = 1.14 jobs`
`cd² = 1.4`

**WS3 (type A + type B + reworking):**

`λ3,A = λ1 + 0.2·λ3,A → λ3,A = 3.75 jobs/h`
`λ3,B = λ2 = 1 jobs/h`
`λ3 = λ3,A + λ3,B = 4.75 jobs/h`
`WL = λ3,A·E[Ts1] + λ3,B·E[Ts2] = 3.75·0.15 + 1·0.2 = 0.7625`
`u = WL/c = 0.7625`
`E[T] = WL/λ = 0.7625/4.75 = 0.16 h`
`cs² = [Σ(λi/λ)·E[Ti]²·(1+cs²)]/(Σ(λi/λ)·E[Ti])² − 1 = [3.75/4.75·0.15²·(1+1) + 1/4.75·0.2²·(1+1)]/0.16² − 1 = 1.046`
`ca²(3) = (λ1/λ3)·cd1² + (λ2/λ3)·cd2² + p33·(p33·cd3² + 1 − p33)`
`= (λ1/λ3)·1 + (λ2/λ3)·1.4 + p33·{p33·[(1−u3²)·ca3² + u3²·cs3²] + 1 − p33}`
`= (3/4.75)·1 + (1/4.75)·1.4 + 0.158·{0.158·[(1−0.7625²)·ca3² + 0.7625²·1.046] + 1 − 0.158}`
`= 1.0741 + 0.01·ca3²`
`ca3² = 1.085`
`CT = (ca²+cs²)/2 · u/(1−u) · E[T] + E[T] = (1.085+1.046)/2 · 0.7625/(1−0.7625) · 0.16 + 0.16 = 0.707 h`
`WIP = CT·T = 0.707·4 = 2.828 jobs`

**Network:**

`WIP = ΣWIPi = 3 + 1.14 + 2.828 = 6.968 jobs`
`CT = WIP/T = 6.968/4 = 1.742 h`

---

*End of document – Exam 19/09/2025 solutions (multiple choice and open exercises).*
