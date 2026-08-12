---
type: exercises
chapter: 03
topic: Single Workstation Analysis (queueing theory – M/M/1, M/M/c, finite & non-identical servers)
priority: 2
description: Esercizi con soluzioni relativi al capitolo 3
---

# Single Workstation Analysis

This chapter contains six solved exercises on the analysis of a single workstation using queueing theory. The systems analysed are continuous-time Markov chains (birth–death processes): M/M/1 with infinite buffer, M/M/1/k with finite buffer, M/M/c with parallel servers, and a system with two non-identical servers and finite capacity. The recurring performance measures are: utilization `u`, throughput `TH`, work-in-process `WIP`, cycle time `CT`, queue cycle time `CTq`, queue work-in-process `WIPq`, effective arrival rate `λe`, and the steady-state probabilities `pn` of having `n` jobs in the system.

---

## Exercise 1 – Finite-Capacity Single Machine (M/M/1/4)

Consider a facility open 24 hours per day with a single machine that is used to service only one type of job. The company policy is to limit the number of jobs within the facility at any one time to **4**. The mean arrival rate of jobs is **120 jobs per day**, and the mean processing time for a job is **15 minutes**. Both the processing and inter-arrival times are assumed to be **exponentially distributed**. The questions concern the long-run (steady-state) behavior of the facility.

The six questions are:
1. Develop the steady-state diagram connecting the states of the system.
2. What is the average number of jobs that arrive to the facility (but not necessarily get in) per hour?
3. What is the probability that there are no jobs at the facility?
4. What is the average number of jobs lost per day due to the limited capacity of the facility?
5. What is the average throughput rate per hour?
6. What is the average amount of time, in minutes, that a job spends within the facility?

### Solution

**1. Assumptions and steady-state diagram**

The assumptions are: job inter-arrival times are independent of the status of the system; the server is never idle when there is a job in the system that can be served; and, assuming a steady-state exists, the flow into and out of each state must balance. This balance is the key property used to establish the steady-state probability of being in each possible system state.

*Description of the steady-state diagram.* The diagram is a linear birth–death chain with five states, labelled 0, 1, 2, 3 and 4, representing the number of jobs in the facility (0 = empty, 4 = full). Each pair of adjacent states is connected by two arrows. A forward (rightward) arrow from state `n` to state `n+1` represents an arrival and carries the rate **λ**. A backward (leftward) arrow from state `n+1` to state `n` represents a service completion and carries the rate **μ**. Because the facility is limited to 4 jobs, there is no arrow leaving state 4 to the right: arrivals occurring while the system is in state 4 are simply lost. The upward transition rate out of state `n` is `λ · pn` and the downward transition rate is `μ · pn`.

The balance equation associated with the first cut (between state 0 and state 1) is `λ · p0 = μ · p1`, where `λ · p0` is the upward rate from state 0 and `μ · p1` is the downward rate from state 1.

The full system of balance equations, together with the normalization condition, is:

- `λ · p0 = μ · p1`
- `λ · p1 = μ · p2`
- `λ · p2 = μ · p3`
- `λ · p3 = μ · p4`
- `p0 + p1 + p2 + p3 + p4 = 1`

**2. Arrival and service rates**

The following table summarizes the input data and the derived rates. It has three rows for the given data (available time, arrival rate, mean service time) and two rows for the computed arrival and service rates.

| Quantity        | Value          |
|-----------------|----------------|
| Available time  | 24 hours       |
| λ (given)       | 120 jobs/day   |
| E[Ts] (given)   | 15 min = 0.25 hours |
| λ (computed)    | 5 jobs/hour    |
| μ (computed)    | 4 jobs/hour    |

The arrival rate per hour is `λ = 120 / 24 = 5 jobs/hour`. The service rate is `μ = 1 / 0.25 = 4 jobs/hour`. Note that the ratio `λ/μ = 1.25` is greater than 1, which is allowed here because the system has finite capacity.

**3. Probability of no jobs (p0)**

The probability of an empty system is obtained by substituting the expression for `pn` into the normalization equation. The resulting formula is the reciprocal of the sum of the powers of `λ/μ` over all admissible states:

`p0 = 1 / ( 1 + (λ/μ) + (λ/μ)² + ... + (λ/μ)ⁿ + ... )`

Evaluating the sum for states 0 through 4 with `λ/μ = 1.25` gives **p0 = 0.12**.

**4. Average number of jobs lost**

When the system is in state 4 (full) it refuses new arrivals, so the rate of lost jobs equals the arrival rate multiplied by the probability of being full, `λ · p4`. Each state probability is computed as `pn = (λ/μ)ⁿ · p0`. With `p4 = 0.30`, the number of lost jobs is `λ · p4 = 1.49 jobs/hour`.

**5. Average throughput rate (effective arrival rate λe)**

Because the system is finite, it may be full and arriving jobs may be lost; hence the actual rate of jobs that enter the system, `λe`, may differ from the nominal arrival rate `λ`. The effective arrival rate is `λe = λ · (1 − p_nmax) = λ · (1 − p4)`, which gives **λe = 3.51 jobs/hour**. This is also the throughput of the system.

**6. Average time spent in the facility (WIP and CT)**

The expected number of jobs in the system is the weighted sum of the state probabilities, `WIP = E[N] = Σ n · pn`, where `pn = (λ/μ)ⁿ · p0`.

The following table lists the steady-state probability of each of the five states.

| State | Probability |
|-------|-------------|
| p0    | 0.12        |
| p1    | 0.15        |
| p2    | 0.19        |
| p3    | 0.24        |
| p4    | 0.30        |

From these values, `WIP = 2.44 jobs`. The cycle time follows from Little's Law applied with the effective arrival rate: `CT = WIP / λe = 0.69 hour = 41.63 min`.

---

## Exercise 2 – M/M/1/∞ Performance vs. Service Rate

Consider an **M/M/1/∞** system (single server, infinite buffer) with a mean arrival rate of **λ = 5 jobs per hour**. Compute the system performance measures (WIP, CT, throughput, utilization) for several different service rates **μ ∈ {5.5, 6, 7, 8, 9, 10}**, and graph WIP and CT as a function of the utilization factor `u`.

### Solution

The relevant relationships are: utilization `u = λ/μ`; work-in-process `WIP = u/(1 − u)` (valid only when `u < 1`); throughput `TH = λ` (there is no rework in the system); and cycle time obtained from Little's Law, `CT = WIP/TH` since `WIP = CT · TH`.

The following table gives, for each service rate, the resulting utilization, WIP and cycle time. As the service rate decreases toward the arrival rate, utilization rises toward 1 and both WIP and CT grow rapidly.

| μ [jobs/hour] | u    | WIP [jobs] | CT [hours] |
|---------------|------|------------|------------|
| 5.5           | 0.9  | 10.00      | 2.00       |
| 6             | 0.8  | 5.00       | 1.00       |
| 7             | 0.7  | 2.50       | 0.50       |
| 8             | 0.6  | 1.67       | 0.33       |
| 9             | 0.6  | 1.25       | 0.25       |
| 10            | 0.5  | 1.00       | 0.20       |

*Description of the two graphs.*

The first graph plots **WIP (vertical axis, from 0 to about 12) against utilization (horizontal axis, from 0 to 1)**. The curve is convex and increasing: WIP grows slowly while utilization is low and then increases sharply, tending toward infinity as utilization approaches 1. At `u = 0.5` WIP is about 1, at `u = 0.8` it is about 5, and at `u = 0.9` it reaches about 10. The key message is that work-in-process explodes when the workstation operates close to full capacity.

The second graph plots **cycle time (vertical axis, from 0 to about 2.5 hours) against utilization (horizontal axis, from 0 to 1)**. It has the same convex, sharply rising shape as the WIP curve. Cycle time is about 0.2 hours at `u = 0.5` and about 2 hours at `u = 0.9`. The interpretation is identical: cycle time grows without bound as the system becomes saturated.

Both curves illustrate the fundamental queueing-theory result that delay and inventory are highly nonlinear in utilization, deteriorating dramatically near 100% utilization.

---

## Exercise 3 – Single Machine (M/M/1) and Parallel Machines (M/M/3)

A production line consists of a single machine. Jobs arrive at the line, on average, every **21 minutes**, with exponentially distributed arrival times. The effective production rate is **3 jobs/hour**, and processing times are also exponentially distributed.

- First part: calculate WIP, TH, CT, CTq and WIPq for the single-machine line.
- Second part: with an arrival rate of **207 jobs in one day (24 hours)** and a workstation of **3 identical parallel machines**, calculate WIP, TH, CT, CTq and WIPq.

### Solution

Since `u < 1`, the geometric series is used to simplify the equations. The geometric series is `Σ rⁿ = 1/(1 − r)` for `|r| < 1`. Taking the derivative of both sides yields another useful result, `Σ n · rⁿ⁻¹ = 1/(1 − r)²` for `|r| < 1`.

**Part 1 – M/M/1/∞**

The following table lists each measure, its symbol, the formula used, and its computed value for the single-machine system.

| Measure                     | Symbol | Formula      | Value |
|-----------------------------|--------|--------------|-------|
| Inter-arrival time (hours)  | E[Ta]  | E[Ta]        | 0.35 (= 21 min) |
| Arrival rate (jobs/hour)    | λ      | 1/E[Ta]      | 2.86  |
| Process rate (jobs/hour)    | μ      | μ            | 3.00  |
| Process time (hours)        | E[Ts]  | 1/μ          | 0.33  |
| Number of parallel machines | m      | m            | 1.00  |
| Utilization                 | u      | λ·E[Ts]/m    | 0.95  |
| WIP (jobs)                  | WIP    | u/(1−u)      | 20.00 |
| Cycle Time (hours)          | CT     | WIP/TH       | 7.00  |
| Cycle Time in queue (hours) | CTq    | CT − E[Ts]   | 6.67  |
| WIP in queue (jobs)         | WIPq   | CTq·TH       | 19.05 |

The single machine runs at 95% utilization, which produces a large WIP (20 jobs) and a long cycle time (7 hours), most of which is queue waiting (6.67 hours).

**Part 2 – M/M/3/∞**

The following table lists each measure, its symbol, the formula used, and its computed value for the three-parallel-machine system. The arrival rate is `λ = 207/24 = 8.625 jobs/hour`. The squared coefficients of variation of arrivals (ca²) and service (cs²) are both 1, consistent with exponential (Markovian) distributions.

| Measure                     | Symbol | Formula                            | Value  |
|-----------------------------|--------|------------------------------------|--------|
| Inter-arrival time (hours)  | E[Ta]  | 1/λ                                | 0.116  |
| Arrival rate (jobs/hour)    | λ      | 207/24                             | 8.625  |
| Arrival SCV                 | ca²    | ca²                                | 1.000  |
| Process rate (jobs/hour)    | μ      | μ                                  | 3.000  |
| Process time (hours)        | E[Ts]  | 1/μ                                | 0.333  |
| Natural process SCV         | cs²    | cs²                                | 1.000  |
| Number of parallel machines | c      | c                                  | 3.000  |
| Utilization                 | u      | λ·E[Ts]/c                          | 0.958  |
| Queue time                  | CTq    | (u^(√(2(c+1))−1) / (c(1−u))) · E[Ts] | 2.467 |
| WIP in queue (parts)        | WIPq   | λ·CTq                              | 21.278 |
| Cycle time                  | CT     | E[Ts] + CTq                        | 2.800  |
| WIP (parts)                 | WIP    | λ·CT                               | 24.153 |

To calculate the queue cycle time when there is more than one server (`c > 1`), the approximate formula used is:

`CTq(M/M/c) = ( u^(√(2(c+1)) − 1) / ( c · (1 − u) ) ) · E[Ts]`

When `c = 1`, this formula reduces to the exact M/M/1 result:

`CTq(M/M/1) = ( u / (1 − u) ) · E[Ts]`

---

## Exercise 4 – Two Non-Identical Servers, Finite Capacity

Determine the impact of an arrival rate of **5 per day** on a production line with **2 machines providing non-identical service** (rates μ = 3 and γ = 2) and a limit of **4 jobs** in the system. The tasks are to write the system of steady-state equations and obtain the performance measures CTs, CTq, WIPs, WIPq, utilization `u`, mean service time E[Ts], and throughput `λe`.

### Solution

*Description of the steady-state diagram.* Because the two servers are not identical, the single-job state must be split into two distinct states depending on which machine is busy: state **1f** (the "fast"/μ machine is in use) and state **1s** (the "slow"/γ machine is in use). The complete set of states is therefore: 0 (empty), 1f, 1s, 2, 3, and 4 (full). From the empty state 0, an arrival (rate λ) can lead to either 1f or 1s. From the single-job states, a service completion returns the system toward 0 at rate μ (from 1f) or γ (from 1s), while a further arrival (rate λ) moves the system to state 2. States 2, 3 and 4 form a linear chain: arrivals move the system to the right at rate λ, and service completions move it to the left at the combined rate of both machines working together, `γ + μ`. No arrival leaves state 4 because the system is full at that point.

The system of balance equations, with the normalization condition, is:

- `λ · p0  = μ · p1f + γ · p1s`
- `λ · p1f = γ · p2 + γ · p1s`
- `λ · p1f + λ · p1s = (γ + μ) · p2`
- `λ · p2  = (γ + μ) · p3`
- `λ · p3  = (γ + μ) · p4`
- `p0 + p1f + p1s + p2 + p3 + p4 = 1`

The input data are `λ = 5 jobs/day`, `μ = 3 jobs/day`, `γ = 2 jobs/day`.

The system is solved in matrix form. Writing the balance equations as `A · p = b`, the solution is obtained by inverting the coefficient matrix: multiplying both sides by `A⁻¹` gives `p = b · A⁻¹` (since `A⁻¹ · A = I`). In the worksheet, a 6×6 coefficient matrix `A` is built from the equations, the unknown vector `p` collects the six probabilities, and the right-hand side vector `b` is all zeros except for a 1 in the row corresponding to the normalization equation. Inverting `A` and multiplying by `b` yields the probability vector.

The resulting steady-state probabilities are listed below.

| State | Probability |
|-------|-------------|
| p0    | 0.11        |
| p1f   | 0.13        |
| p1s   | 0.09        |
| p2    | 0.22        |
| p3    | 0.22        |
| p4    | 0.22        |

The performance measures are computed from these probabilities. The expected number in system is `WIP = E[N] = Σ n · pn`, and the throughput (effective arrival rate) is `λe = λ · (1 − p_nmax)`. The results are summarized below.

| Measure | Value         |
|---------|---------------|
| WIP     | 2.22 jobs     |
| WIPq    | 0.66 jobs     |
| λe      | 3.89 jobs/day |
| CT      | 0.57 day      |
| CTq     | 0.17 day      |
| E[Ts]   | 0.40 day      |
| E[BS]   | 1.55          |
| u       | 0.78          |

The expected number of busy servers is the weighted sum of the number of occupied machines in each state: `E[BS] = 1·p1f + 1·p1s + 2·p2 + 2·p3 + 2·p4` (one busy machine in the single-job states, two busy machines in states 2, 3 and 4). The utilization is then `u = E[BS] / m`, where `m` is the number of machines. The effective utilization can equivalently be calculated as `λe / (μ + γ)`.

---

## Exercise 5 – Copy Shop (M/M/1/∞)

A copy shop has a single high-speed printer. Customers arrive following an exponential process with an average arrival rate of **8 customers per hour**. The printing time per document is exponentially distributed with an average service time of **5 minutes**. The buffer is infinite. This is an M/M/1/∞ system.

**System throughput.** Because no jobs are lost in an infinite-buffer system, the throughput equals the arrival rate: `TH = λ = 8 customers/h`.

**Probability of no customers.** The service rate is `μ = 60/5 = 12 customers/h`, so utilization `u = λ/μ = 2/3 < 1`. The probability of an empty system is `p0 = 1 − λ/μ = 1/3`.

**Expected long-run number of customers.** With `u < 1`, work-in-process is `WIP = u/(1 − u) = 2 customers`.

**Expected waiting time for the printer.** The expected time a customer waits in queue is `CTq = CTs − E[Ts] = E[Ts]/(1 − u) − E[Ts] = 1/6 h` (i.e. 10 minutes).

---

## Exercise 6 – Photo Printing Kiosk (M/M/1/3)

A photo printing kiosk has a single printer. Customers arrive following an exponential process with an average arrival rate of **6 customers per hour**. The printing time per photo order is exponentially distributed with an average service time of **12 minutes**. The buffer holds a maximum of **2 additional orders in the queue**, not counting the one being printed; orders arriving when the queue is full are lost. The system therefore allows at most 3 jobs in total (1 in service + 2 waiting): it is an M/M/1/3 system.

The tasks are:
1. Compute the steady-state probabilities of having `n` jobs in the system (including the one being served).
2. Calculate the number of lost jobs per hour due to a full queue.
3. Compute the steady-state performance measures WIP, CT, CTq and WIPq.

### Solution

**1. Steady-state probabilities.** For the four admissible states (0, 1, 2, 3) the probabilities are `[p0, p1, p2, p3] = [0.186, 0.223, 0.268, 0.321]`. These are computed in the same way as in Exercise 1, as `pn = (λ/μ)ⁿ · p0` with `p0` fixed by normalization; here `λ/μ = 6/5 = 1.2`.

**2. Number of lost jobs.** Jobs are lost only when the system is full (state 3), so the loss rate is `λ · p_nmax = λ · p3 = 1.926 jobs/hour`.

**3. Performance measures.** The computed values are `[WIP, CT, CTq, WIPq] = [1.722, 0.423, 0.223, 0.909]`, where WIP is in jobs, CT and CTq are in hours, and WIPq is in jobs. WIP is the weighted sum `Σ n · pn`; the cycle time is obtained from Little's Law using the effective arrival rate `λe = λ(1 − p3)`; CTq subtracts the mean service time from CT; and WIPq is `λe · CTq`.

---

*End of document – Single Workstation Analysis exercises (queueing theory).*
