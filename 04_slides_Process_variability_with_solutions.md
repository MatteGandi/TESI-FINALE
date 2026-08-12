Type: slides
Chapter: 04
Topic: variability of processing time – machine breakdown – effective processing time
Priority: 1
Description: slide ufficiali della professoressa con descrizioni immagini integrate. fonte primaria autorevole.

# Analysis and Management of Production Systems
# Lesson 04: Variability of Processing Time

---

## Slide n.01 → Title: Analysis and Management of Production System

**Content:**
Course: Analysis and Management of Production System
Lesson 4: Variability of processing time
Lecturer: Prof. Giulia Bruno
Department: Department of Management and Production Engineering
Contact: giulia.bruno@polito.it

---

## Slide n.02 → Title: Introduction

**Content:**
- Approximation of the cycle time in a queue system consists of four parameters:
  - coefficient of variation of the inter-arrival time process ($C_a^2$)
  - squared coefficient of variation of the service time process ($C_s^2$)
  - machine utilization ($u$)
  - mean service time ($E[T_s]$)

$$CT_q(G/G/1) = \frac{(C_a^2 + C_s^2)}{2} \left(\frac{u}{1-u}\right) E[T_s]$$

---

## Slide n.03 → Title: Introduction

**Content:**
- Reducing one of the variability components, $C_a^2$ or $C_s^2$, will reduce the cycle time in the queue
- Example: consider a single machine system with the following values $C_a^2 = 1$, $C_s^2 = 1$, $u = 0.8$, $E[T_s] = 2$ hr
- Thus the cycle time in the queue $CT_q$ is:

$$CT_q = \frac{(1+1)}{2}\left(\frac{0.8}{1-0.8}\right)2 \text{ hr} = 8 \text{ hr}$$

---

## Slide n.04 → Title: Introduction

**Content:**
- If $C_s^2$ is reduced by 10% to 0.9, the resulting cycle time is 7.6 hours (a reduction of 5%)
- If C is not changed, to accomplish the same reduction in cycle time would take a reduction in machine utilization from 0.8 to 0.7917:

$$\frac{(1+1)}{2}\left(\frac{u}{1-u}\right)2 = 7.6, \quad 4.6u = 3.6, \quad u = 0.7917$$

- A 50% reduction in the service time variability would reduce the cycle time measure to 6 hours
- The equivalent machine utilization factor for 6 hours given the original system parameters is 0.75
- Either of these changes would result in a cycle time in the queue of 6 hours which is a 25% reduction from the original 8 hours

---

## Slide n.05 → Title: Introduction

**Content:**
- Reducing variability equivalent to reducing the machine utilization
  - a reduction of utilization with a constant arrival rate implies a reduction of mean processing time (i.e., an increase in the mean processing rate)
- Very important to concentrate on reducing variability for the inter-arrival and service time processes since these reductions are like finding "free" machine capacity

---

## Slide n.06 → Title: Main contributors to processing time variability

**Content:**
- **Natural processing time variability** – the variability evident in the time it takes to actually process a specific job type
- **Random breakdowns and repairs during processing** – the variability of the time between breakdowns and the variability of the time to repair a broken machine
- **Operator unavailability** – can induce random delays in the time a job spends "in control of" a machine (machine and job are available, but the operator is busy serving another machine/job)
- **Job class setup and take-down times** – the time caused by a job-type change on a machine (change-over time generally occurs at the end of processing of one job type and the starting of a different job class)

---

## Slide n.07 → Title: Natural process time variability

**Content:**
- Consider a job with processing time random variable, T, with known mean and variance parameters $E[T]$ and $V[T]$, respectively
- If the processing time is made up of several separate tasks, it is possible to reduce the total processing time variability by reducing the variability of the individual tasks
  - sub-tasks that can be studied separately or possibly assigned to different workers for manual task operations

---

## Slide n.08 → Title: Natural process time variability – Example

**Content:**
Consider that the natural processing time random variable T is made up of three separate (independent) sub-tasks:

$$E[T] = E[T_1] + E[T_2] + E[T_3]$$
$$V[T] = V[T_1] + V[T_2] + V[T_3]$$
$$C^2[T] = \frac{V[T]}{E[T]^2}$$

Additionally consider that these three sub-processes times are independent and identically distributed random variables so that:

$$E[T] = 3E[T_1]$$
$$V[T] = 3V[T_1]$$

---

## Slide n.09 → Title: Natural process time variability

**Content:**
The individual processing time random variables $T_i$, for $i = 1, 2, 3$, have distributional parameters:

$$E[T_i] = \frac{E[T]}{3} \qquad V[T_i] = \frac{V[T]}{3}$$

The squared coefficient of variation of the individual tasks are:

$$C^2[T_i] = \frac{V[T_i]}{E[T_i]^2} = \frac{V[T]/3}{E[T]^2/3^2} = 3C^2[T], \quad \text{for } i = 1,2,3$$

If the total processing time is made up of three identical sub-tasks, then the squared coefficient of variation of the individual tasks is actually **three times** that of the total time squared coefficient of variation.

---

## Slide n.10 → Title: Example

**Content:**
- Consider a natural processing time that is exponentially distributed with a mean time of 3 hours
  - the squared coefficient of variation $C^2[T]$ is equal to 1
- Assume that this job consists of three distinct but identically distributed sub-tasks
  - these sub-tasks have processing times random variables $T_i$ that have distributional parameters $E[T_i] = 1$ and $V[T_i] = 3$, for each i
- After further study of the three sub-tasks, it is found that the variability of each task can be reduced and the resulting times are i.i.d. exponentially distributed times each with a mean of one hour (it is assumed that these variabilities can be reduced while the mean processing times remain unchanged)
  - $C^2[T_i] = 1$, for each sub-task i:

$$E[T_i] = 1 \qquad C^2[T_i] = 1 \qquad V[T_i] = 1$$

---

## Slide n.11 → Title: Example

**Content:**
- The total processing time random variable now has parameters:

$$E[T] = \sum_{i=1}^{3} E[T_i] = 3$$

$$V[T] = \sum_{i=1}^{3} V[T_i] = 3$$

$$C^2[T] = \frac{3}{3^2} = 1/3$$

- Total processing time variability reduced to 1/3 of its original value
- This reduction will in turn reduce the associated workstation cycle time in the queue by 1/6
  - extra processing capability has been found
  - this new system is equivalent in cycle time response to a system with a faster processing time

---

## Slide n.12 → Title: Exercise

**Content:**
- Consider a processing time, T, with measured parameters $E[T] = 6$ and $C^2[T] = 2$, that has 4 i.i.d. sub-tasks
  - Determine $E[T_i]$ and $C^2[T_i]$ for the sub-tasks
- Assume that the variability of each sub-task can be reduced (identically) so that $C^2[T_i] = 2$
  - Determine the squared coefficient of variation of the total processing time and the percentage improvement over the "old" processing time variability

---

## Slide n.13 → Title: Solution (Exercise slide 12)

**Content:**
Handwritten solution:

$E[T] = 6$, $C^2[T] = 2$, 4 sub-tasks:
- $E[T_i] = 6/4 = 1.5$
- $V[T] = C^2[T] \cdot E^2[T] = 72$ → $V[T_i] = 72/4 = 18$
- $C^2[T_i] = V[T_i] / E^2[T_i] = 8$

If $C^2[T_i] = 2$ → $V[T_i] = C^2[T_i] \cdot E^2[T_i] = 4.5$
→ $V[T] = 4 \cdot 4.5 = 18$

$$C^2[T] = \frac{V[T]}{E^2[T]} = \frac{18}{36} = 0.5$$

**Image reference:** `images04/image13.jpg`

**Image description:** Soluzione scritta a mano su carta: calcolo passo-passo di E[Ti], V[T], C²[Ti] per i sotto-task, poi calcolo di V[Ti] ridotto con C²[Ti]=2 e infine il nuovo C²[T]=18/36=0.5.

---

## Slide n.14 → Title: Machine breakdown

**Content:**
- Major source of processing time variability is due to the breakdown of an operating machine and the subsequent delay while the machine is being repaired
  - job might not be recoverable (i.e., lost)
  - job might require additional processing before resumption of "normal" processing
  - job might not be effected by the breakdown and normal processing can resume immediately after the repair is complete (as if the breakdown never occurred)
- Only the latter case is considered
  - although for the second case, the additional processing time needed to resume service can be included in the machine repair time so that the second and third situations become equivalent

---

## Slide n.15 → Title: Effective processing time

**Content:**
- The *effective processing time*, $T_e$, refers to the time that a job has control of the processor until the time at which the job releases the processor so that it is available to begin work on another job
- The job can complete processing without a breakdown interruption, the machine could breakdown once during service, the machine could breakdown twice during service, etc.
- So the effective processing time is also a random variable given by:

$$T_e = T + \sum_{i=1}^{N} R_i$$

where T is the normal (uninterrupted) processing time random variable, the $R_i$'s are the (i.i.d.) repair time random variables, and N is the random number of failures during the service time T.

---

## Slide n.16 → Title: Availability

**Content:**
- The availability, a, of a processor that is subject to failures is the long-run average fraction of time that the processor is available for processing jobs:

$$\boxed{a = \frac{E[F_1]}{E[F_1] + E[R_1]}}$$

where $F_1, F_2, \ldots$ and $R_1, R_2, \ldots$ are random variables representing successive failure times and successive repair times, respectively, for the processor.

---

## Slide n.17 → Title: Mean and variance of effective time

**Content:**
Hopp and Spearman developed an expression for the mean and variance of the effective service time for processors that are less than 100% reliable under the assumption that failures are exponentially distributed:

$$E[T_e] = \frac{E[T_s]}{a}$$

$$C_e^2 = C^2[T_e] = C_s^2 + \frac{(1 + C^2[R_1])a(1-a)E[R_1]}{E[T_s]}$$

---

## Slide n.18 → Title: Example

**Content:**
Consider a single workstation with jobs arriving according to a Poisson process (i.e., exponential inter-arrival times) with an average time between arrivals of 75 minutes. Initially we ignore the fact that the machine at the workstation is not 100% reliable and observe that the normal processing time is described by an Erlang type-3 distribution with mean of 58 minutes.

Thus:
- $E[T_a] = 75$ min and $C_a = 1$
- $E[T_s] = 58$ min and $C_s = 1/3$
- $u = 58/75 = 0.7733$
- $CT_q = 132$ min

---

## Slide n.19 → Title: Example

**Content:**
Now let's consider that the time between machine breakdowns is exponentially distributed with a mean time of 3 hours, and the repair time is distributed according to a lognormal distribution with a mean time of 30 min and a standard deviation of 15 min.

$$a = \frac{E[F_1]}{E[F_1] + E[R_1]} = \frac{3}{3 + 1/2} = 0.85714$$

$$E[T_e] = \frac{E[T]}{a} = 67.67 \text{ min}$$

$$C^2[T_e] = \frac{1}{3} + \frac{(1 + 0.25)(0.85714)(1 - 0.85714)(30)}{58} = 0.4125$$

$$u = 67.67/75 = 0.9023$$

$$CT_q = \frac{(1 + 0.4125)}{2}\left(\frac{0.9023}{1-0.9023}\right)67.67 \text{ min} = 441 \text{ min}$$

---

## Slide n.20 → Title: Considerations

**Content:**
- It can be noticed that the inclusion of machine failure in the model results in over a threefold increase in the mean waiting time
  - ignoring failures can create significant errors in performance measures
- This increase is due to two factors:
  1. machine failures cause an increase in the effective utilization factor
  2. machine failures cause an increase in the service variability
- As the utilization factor approaches one, small changes in the factor will have major changes in waiting times, and in this case, the majority of the increase in waiting times is due to the utilization factor increase
  - only about 5%–6% of the increase is due to the increase in service variability

---

## Slide n.21 → Title: Example 2

**Content:**
Let's consider a line consisting of 2 machines (M1, M2) with mean process time $E[T_s] = 15$ min and natural standard deviation equal to $\sigma_s = 3.35$ min. Both machines undergoes failures which limit their availability (but in different ways according to the following table). Which machine is to be preferred?

| Machine | Failure type | E[F] | E[R] | C[R] |
|---------|-------------|------|------|------|
| M1 | Long and infrequent | 744 min | 248 min | 1 |
| M2 | Short and frequent | 114 min | 38 min | 1 |

---

## Slide n.22 → Title: Example 2

**Content:**
- Both the machines have the same availability, and thus the same effective processing time:
  - $a = 0.75$ → $E[T_e] = E[T_s]/a = 15/0.75 = 20$ min
- Effective capacity of the machines: $\mu_e = 1/E[T_e] = 3$ item/hr
- The two machines seem to be equivalent by using the mean values of effective processing time, but we also need to consider the variability:
  - M1: $c_e^2 = 0.05 + (1+1) \cdot 0.75 \cdot (1-0.75) \cdot 248/15 = 6.25$ → **HV**
  - M2: $c_e^2 = 0.05 + (1+1) \cdot 0.75 \cdot (1-0.75) \cdot 38/15 = 1.0$ → **MV**

---

## Slide n.23 → Title: Exercise 1

**Content:**
- Consider a job with processing time distribution parameters $E[T_s] = 3$ hours and $C_s^2 = 2$
- The machine breakdown and repair time characteristic parameters are:
  - $E[F] = 7$ hr and $C^2[F] = 1$
  - $E[R] = 1$ hr and $C^2[R] = 1$
- Find the parameters of the effective processing time: $E[T_e]$, $V[T_e]$, and $C^2[T_e]$

---

## Slide n.24 → Title: Solution (Exercise 1)

**Content:**
Handwritten solution:

$E[T] = 3$ h, $C^2[T] = 2$; $E[F] = 7$ h, $C^2[F] = 4$; $E[R] = 1$ h, $C^2[R] = 4$

$$a = \frac{E[F]}{E[F] + E[R]} = \frac{7}{7+1} = 0.875 \qquad E[T_e] = \frac{E[T]}{a} = 3.43 \text{ h}$$

$$C_e^2 = C_s^2 + \frac{(1 + C^2[R]) \cdot a \cdot (1-a) \cdot E[R]}{E[T]} = 2.073$$

$$V(T_e) = C_e^2 \cdot E^2[T_e] = 24.39$$

**Image reference:** `images04/image24.jpg`

**Image description:** Soluzione scritta a mano: calcolo di a=7/(7+1)=0.875, E[Te]=E[T]/a=3.43h, Ce²=Cs²+(1+C²[R])·a·(1-a)·E[R]/E[T]=2.073, V(Te)=Ce²·E²[Te]=24.39.

---

## Slide n.25 → Title: Exercise 2

**Content:**
- Consider an *M/M/*1/3 system with a server that has exponential time between breakdowns (α rate) and exponential repair times (β rate)
  - Develop the state diagram of the system
- Consider an arrival rate of 5 jobs per hour, a service rate of 4 jobs per hour, a breakdown rate of once per hour, and a mean repair time of 10 minutes
  - Determine the steady-state probabilities for the system states
  - Compute the system performance measures of $WIP_s$, $CT_s$, and $th_s$
  - Compute the proportion of the time that the machine is idle, down (i.e., under repair), and processing

---

## Slide n.26 → Title: Solution (Exercise 2)

**Content:**
State diagram: states are pairs (n, mode) where n = number of jobs (0, 1, 2, 3) and mode = P (processing) or B (broken down).

Steady-state probabilities:
- P0 = 0.14, P1P = 0.17, P1B = 0.02
- P2P = 0.23, P2B = 0.03, P3P = 0.33, P3B = 0.08

Performance measures:
- $Th_s = 5 \times (1 - (0.33 + 0.08)) = 2.95$ j/h
- $WIP_s = (0.17 + 0.02) + 2 \times (0.23 + 0.03) + 3 \times (0.33 + 0.08) = 1.94$
- $CT_s = WIP/Th = 0.66$ h
- Idle: P0 = 0.14
- Processing: P1P + P2P + P3P = 0.17 + 0.23 + 0.33 = 0.73
- Down: P1B + P2B + P3B = 0.02 + 0.03 + 0.08 = 0.13

**Image reference:** `images04/image26.jpg`

**Image description:** Diagramma di stato M/M/1/3 con breakdowns: stati nP (n jobs, macchina in processing) e nB (n jobs, macchina in riparazione). Stati: 0, 1P, 1B, 2P, 2B, 3P, 3B. Frecce: λ da nP a (n+1)P (arrivi); μ da nP a (n-1)P (servizi completati); α da nP a nB (breakdown); β da nB a nP (riparazioni). A sinistra, tabella con i valori delle probabilità stazionarie.

---

## Slide n.27 → Title: Exercise 3

**Content:**
- Consider *M/M/*1/∞ system with a server that has exponential time between breakdowns and exponential repair times
- Given an arrival rate of 5 jobs per hour, a service rate of 7 jobs per hour, a breakdown rate of once per hour and a mean repair time of 15 minutes, compute the system performance measures of $WIP_s$, $CT_s$, and $th_s$

---

## Slide n.28 → Title: Solution (Exercise 3)

**Content:**
$$a = \frac{E[F_1]}{E[F_1] + E[R_1]} = 1/(1 + 0.25) = 0.8$$

$$E[T_e] = \frac{E[T]}{a} = 0.143/0.8 = 0.18 \text{ h}$$

$$C^2[T_e] = 1 + \frac{(1+1) \cdot 0.8 \cdot (1-0.8) \cdot 0.25}{0.143} = 1.56$$

$$u = 5 \times 0.18 = 0.9$$

$$CT_q = \frac{(1+1.56)}{2} \cdot \frac{0.9}{(1-0.9)} \cdot 0.18 = 2.07 \text{ h}$$

$$CT = CT_q + E[T_e] = 2.07 + 0.18 = 2.25 \text{ h}$$

$$WIP = TH \times CT = 5 \times 2.25 = 11.25$$
