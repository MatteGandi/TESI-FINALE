Type: slides
Chapter: 03
Topic: single workstation analysis – queuing theory
Priority: 1
Description: slide ufficiali della professoressa con descrizioni immagini integrate. fonte primaria autorevole.

# Analysis and Management of Production Systems
# Lesson 03: Single Workstation Analysis

---

## Slide n.01 → Title: Analysis and Management of Production System

**Content:**
Course: Analysis and Management of Production System
Lesson 3: Single Workstation Analysis
Lecturer: Prof. Giulia Bruno
Department: Department of Management and Production Engineering
Contact: giulia.bruno@polito.it

---

## Slide n.02 → Title: Deterministic vs Stochastic Models

**Content:**
- The simple throughput analysis of a serial factory with deterministic processing times was used to illustrate several system performance measures and their inter-relationships
- The modeling approach was developed specifically for deterministic processing times
  - This approach does not necessarily yield accurate results when processing times are random
  - If the mean processing time for a stochastic system is used in the above deterministic modeling approach, the results can be misleading and the wrong decisions can be drawn
- The next models will include probabilistic behavior for the arrival process and processing times, and the early models will restrict these two probability laws to the exponential distribution

---

## Slide n.03 → Title: Variability

**Content:**
- **Definition:** not uniformity of a class of entities
  - It causes a departure from regularity and predictability of the system behaviour
- Examples of variability sources:
  - Machine failures
  - Material shortages
  - Operator unavailability
  - Different skill levels
  - Material handling
  - Product variety

---

## Slide n.04 → Title: Variability

**Content:**
- Random variable: consequence of events out of our immediate control
- A random variable is characterized by:
  1. Type of distribution: Exponential, Normal, Poisson's, …
  2. Parameters:
     - Mean value μ
     - Variance σ²
     - Skewness
     - Kurtosis
     - …

**Image reference:** `images03/image04.jpg`

**Image description:** Two normal distribution curves side by side, both with μ=10 on the x-axis. The left curve is tall and narrow (low variance, small σ shown by bracket), the right curve is short and wide (high variance, large σ shown by bracket). The curves illustrate the effect of variance on the shape of a probability distribution while keeping the mean constant.

---

## Slide n.05 → Title: Variability

**Content:**
To classify and to quantify the variability of a random variable, dimensionless coefficients are used:

1. Coefficient of Variation (CV):

$$c = \frac{\sigma}{\mu}$$

2. Squared coefficient of variation (SCV):

$$c^2 = \frac{\sigma^2}{\mu^2}$$

**Image reference:** `images03/image05.jpg`

**Image description:** Slide showing the two formulas for CV and SCV clearly typeset: c = σ/μ and c² = σ²/μ².

---

## Slide n.06 → Title: Variability

**Content:**
To allow the comparison, systems are classified according to the level of variability expressed through the coefficient of variation:
- Low variability (LV): c < 0.75
- Moderate variability (MV): 0.75 < c < 1.33
- High variability (HV): c ≥ 1.33

**Image reference:** `images03/image06.jpg`

**Image description:** Horizontal number line starting at 0, with tick marks at 0.75 and 1.33 and an arrow pointing right labeled "c". Three regions are labelled above the line: "Low variability (LV)" from 0 to 0.75, "Moderate variability (MV)" from 0.75 to 1.33, and "High variability (HV)" from 1.33 onwards.

---

## Slide n.07 → Title: Variability

**Content:**
Two practical examples with commuting times to illustrate CV:

- Student 1 (school): Mean Value = 25 min, StDev = 5.65 min, CV = 0.226
  - Weekly data: Mon 26, Tue 18, Wed 19, Thu 30, Fri 32

- Student 2 (college): Mean Value = 73.6 min, StDev = 8.4 min, CV = 0.114
  - Weekly data: Mon 85, Tue 61, Wed 74, Thu 68, Fri 80

**Image reference:** `images03/image07.jpg`

**Image description:** Two rows, each showing a cartoon student walking (one younger going to a school building, one older going to a college building), a dashed path arrow, and a table of daily commuting times (Mon–Fri). Below each pair are the statistics: Mean Value, StDev, and CV. The upper student has higher CV (0.226) despite lower absolute times; the lower student has lower CV (0.114).

---

## Slide n.08 → Title: Effect of variability

**Content:**
**Example**
Constant processing time: t₀ = 10 min
Constant arrival rate:
- A = 1/30 pcs/min
- B = 1/20 pcs/min
- C = 1/10 pcs/min
- D < 1/10 pcs/min

**Image reference:** `images03/image08.jpg`

**Image description:** Left side: text listing the four arrival rate scenarios (A, B, C, D). Right side: a chart with "Items waiting for process" on the y-axis and "Utilization" (0 to 100) on the x-axis. With constant processing time of 10 min and constant arrival rates, the queue only builds up at full utilization (point D). Points A, B, and C are marked on the x-axis at low utilization values (≈33%, 50%, 100%). The waiting queue remains 0 for A, B, C, and jumps only at D (utilization = 100%), shown by a vertical line. The flow chart icons (transport arrow → warehouse triangle → transport arrow → waiting D-shape) are shown at the top.

---

## Slide n.09 → Title: Effect of variability

**Content:**
**Example:** Constant processing time = 10 min, Variable arrival rate

- Waiting time in queue = 3 min
- 6 units processing time = 65 min
- Mean waiting time = 3/65 = **0.046 min**
- Inactivity time = 5 min = 7.7% of 65
- **Utilization = 92.3%**

**Image reference:** `images03/image09.jpg`

**Image description:** Left: a table with columns Item, Arrival Time, Start of process, End of process, Waiting time. Items A–F with data: A(0,0,10,0), B(12,12,22,0), C(20,22,32,2), D(34,34,44,0), E(43,44,54,1), F(55,55,65,0). Right: a Gantt-style timeline from 0 to 60 minutes showing each item's processing block on the machine. "Unused machine 2 min" gaps before items E and F are visible, along with "Waiting time in queue 2 min" for item C and "Waiting time in queue 1 min" for item E. Note at right: "Units which enter in a process with variable arrival times and a constant processing time (10 minutes)".

---

## Slide n.10 → Title: Effect of variability

**Content:**
With variable arrival times and constant processing time (from the previous example):
- Mean waiting time = 3/65 = 0.046 min
- Utilization = 92.3%

The graphs show how mean waiting time and waiting items grow non-linearly with utilization.

**Image reference:** `images03/image10.jpg`

**Image description:** Two charts stacked vertically. Top chart: "Waiting Items" (y-axis) vs "Utilization" 0–100 (x-axis). Points A, B, C are at low utilization with zero queue; point D is at full utilization with a very tall column of waiting items. A blue arrow points downward to the bottom chart. Bottom chart: "Mean waiting time" (y-axis, 0 to 0.09) vs "Utilization" (x-axis, 0 to 100). A smooth exponential-like curve rises steeply near 100% utilization. Point X is highlighted at ~92% utilization, corresponding to mean waiting time 0.046 min (from the previous example). Caption reads "Mean waiting time = 3/65 = 0.046 min, Utilization = 92.3%".

---

## Slide n.11 → Title: Effect of variability

**Content:**
- **X** = accepting long waiting times in order to obtain a high utilization of the machine
- **Y** = accepting a low machine utilization in order to obtain short waiting time
- **Z** = reducing the variability of arrival times and processing times in order to obtain a higher utilization and short waiting times

**Image reference:** `images03/image11.jpg`

**Image description:** Two charts. Top chart shows a family of curves ("Decreasing Variability" label with an arrow) of mean waiting time vs utilization — multiple curves from highest variability (outermost curve, steepest) to lowest (innermost, flattest). Bottom chart shows the same axes with three labelled regions/points: "High utilization but long waiting times" (top-right region, point X); "Short waiting times but low utilization" (bottom-left region, point Y); "Reduction of variability" arrow pointing to point Z on a lower curve, demonstrating that reducing variability moves the operating point to better performance (higher utilization AND short waiting times).

---

## Slide n.12 → Title: Example: limited system

**Content:**
Consider a facility with a single machine that is used to service only one type of job. The company policy is to limit the number of orders accepted at each time to 3. The mean arrival rate of orders, λ, is 5 jobs per day, and the mean processing time for a job is 1/4 day (thus, the processing rate is μ = 4/day). Both the processing and inter-arrival times are assumed to be exponentially distributed.

---

## Slide n.13 → Title: Diagram model

**Content:**
- Straightforward method for developing the balance equations for any system in steady-state whose inter-arrival and service times are exponentially distributed
- The approach is to start by listing all of the states as nodes in a network
- The node listing is:

**Image reference:** `images03/image13.jpg`

**Image description:** Four circles in a horizontal row, labelled 0, 1, 2, 3, representing the possible states of the system (number of jobs present). The nodes are equally spaced with no connecting arrows yet — this is the first step of building the state transition diagram.

---

## Slide n.14 → Title: Diagram model

**Content:**
- Directional arcs are added to the network to represent possible flows between nodes.
  - Node 0 is connected to node 1 to represent the flow from state 0 to 1 when an arrival occurs and the system is in state 0
  - Node 1 is connected to node 0 to represent the flow when a service occurs with the system in state 1 (a service results in an empty system or state 0)
- Note that an arrival into the system cannot occur when the system is in state 3 (i.e., when the system is full)

**Image reference:** `images03/image14.jpg`

**Image description:** Four circles labelled 0, 1, 2, 3. Upper arrows point right from 0→1, 1→2, 2→3 representing arrivals. Lower arrows point left from 1→0, 2→1, 3→2 representing service completions. No arrow points right from node 3, representing the blocking condition (system full, no new arrivals accepted).

---

## Slide n.15 → Title: Diagram model

**Content:**
- Upward movements among the states all occur at a rate λ times the probability of being in that state, pₙ
  - The conditional arrival rate given that the system is in state n is λ and the net upward rate from state n is λpₙ
- Downward movements all occur when a service has been completed and these have rates that are μ times the probability of being in the particular state, pₙ
  - The conditional service rate given that there is a job in the system to be serviced is μ and the resulting downward rates from state n is μpₙ

**Image reference:** `images03/image15.jpg`

**Image description:** State transition diagram with four nodes (0, 1, 2, 3). Each upward (rightward) arc is labelled λ above, and each downward (leftward) arc is labelled μ below. The diagram shows: λ over the arc 0→1, λ over 1→2, λ over 2→3; μ under 1→0, μ under 2→1, μ under 3→2.

---

## Slide n.16 → Title: Diagram model

**Content:**
- The completed directed network can now be used to derive the steady-state balance equations
- Partition the nodes into two subsets of nodes, then establish values for the appropriate steady-state probabilities to balance the flow between the two subsets
- Partitions are redrawn at n−1 different locations to obtain n−1 equations; these equations are combined with the norming equation
- First equation: λp₀ = μp₁

**Image reference:** `images03/image16.jpg`

**Image description:** State diagram (nodes 0,1,2,3 with λ arcs right and μ arcs left). A dashed vertical cut line separates node 0 from nodes 1,2,3. The label "cut" appears below the cut line. To the right of the diagram the first balance equation is shown: λp₀ = μp₁.

---

## Slide n.17 → Title: Diagram model

**Content:**
- Second equation: λp₁ = μp₂

- Third equation: λp₂ = μp₃

- Norming equation: $\sum_{n=0}^{3} p_n = 1$

**Image reference:** `images03/image17.jpg`

**Image description:** Two instances of the state diagram, each with a different cut position. Top diagram: cut between nodes 1 and 2, yielding equation λp₁ = μp₂. Middle diagram: cut between nodes 2 and 3, yielding equation λp₂ = μp₃. Below both diagrams, the norming equation is shown: Σ(n=0 to 3) pₙ = 1.

---

## Slide n.18 → Title: Solution

**Content:**
Solving the balance equations by substitution:

$$p_1 = \left(\frac{\lambda}{\mu}\right)p_0, \quad p_2 = \left(\frac{\lambda}{\mu}\right)^2 p_0, \quad p_3 = \left(\frac{\lambda}{\mu}\right)^3 p_0$$

$$p_0 = \left[1 + \frac{\lambda}{\mu} + \left(\frac{\lambda}{\mu}\right)^2 + \left(\frac{\lambda}{\mu}\right)^3\right]^{-1}$$

For λ = 5, μ = 4, λ/μ = 5/4 = 1.25:

$$(p_0, p_1, p_2, p_3) = (0.173, 0.217, 0.271, 0.339)$$

**Image reference:** `images03/image18.jpg`

**Image description:** Slide showing the three substitution formulas for p₁, p₂, p₃ as functions of p₀ and λ/μ, then the formula for p₀ as the inverse of the geometric sum, and finally the numerical results (0.173, 0.217, 0.271, 0.339).

---

## Slide n.19 → Title: Comments

**Content:**
The server is idle when the system is empty, so the percentage of server idle time is 17.3%.
- The probability of having 1 item in the system is p₁: 21.7%
- The probability of having 2 items in the system is p₂: 21.7%
- The probability of having 3 items in the system is p₃: 33.9%

$$WIP = E[N] = \sum np_n = 1 \times 0.217 + 2 \times 0.271 + 3 \times 0.339 = 1.776 \text{ jobs}$$

---

## Slide n.20 → Title: Comments

**Content:**
The number of lost jobs per hour (i.e., those arriving to a full system) is given by λ×p₃ = 5×0.339 = 1.695.

Throughput is equal to the number of jobs that enter the system per unit time (those jobs that actually get into the system, called the effective arrival rate). Thus, throughput rate equals the arrival rate minus the loss rate; namely, 5 - 1.695 = 3.305 jobs/day.

$$CT = WIP/th = WIP/(\lambda(1 - p_3)) = 1.776/3.305 = 0.537 \text{ days}$$

---

## Slide n.21 → Title: Effective arrival rate

**Content:**
Whenever the system is finite, there is the possibility that the system will be full and arriving jobs will be lost; hence, the actual rate of jobs that enter the system, λₑ, may not be the same as the arrival rate, λ.

The effective arrival rate for a system is the rate at which jobs enter the system. For a workstation with constant arrival rate, λ, and with a maximum number of jobs at the workstation limited to n_max, the effective arrival rate is given by:

$$\lambda_e = \lambda(1 - p_{n_{\max}})$$

where p_nmax is the probability that the workstation is full.

A system at steady-state will have its system throughput rate equal to the effective arrival rate; that is, th = λₑ, and the use of Little's Law must always use λₑ and not λ for the throughput.

---

## Slide n.22 → Title: Queuing Systems

**Content:**
- **Queues Theory:** development of models to study the waiting phenomena which appears in presence of a service demand
- Applications:
  - Customers waiting at the bank or at the post office
  - Patients waiting for the doctor
  - People waiting for a taxi
  - Parts waiting to be processed by a machine
- Defined in 1917 by Erlang and applied in telephonic sector

---

## Slide n.23 → Title: Queuing Systems

**Content:**
A queuing system includes:

1. An arrival process
   - Single jobs or batches
   - Deterministic or stochastic arrival times
2. A production/service process
   - Single or parallel machines
   - Deterministic or stochastic process times
3. A queue
   - FCFS (First Come First Served), LCFS (Last Come First Served), SIRIO (Service In Random Order), …
   - Limited or unlimited length

**Image reference:** `images03/image23.jpg`

**Image description:** Schematic diagram of a queuing system. From left to right: "Arrival" arrow entering a "Queue" (represented as a rectangular buffer with vertical lines inside), followed by a "Service" circle (representing the server/machine), followed by an "Output" arrow. Above the diagram, a "Population" arrow points downward into the system. The diagram shows the standard M/M/1 queuing model components.

---

## Slide n.24 → Title: Kendall Notation

**Content:**
List of characters separated by a "/":
- First element: inter-arrival time distribution
- Second element: service time distribution
- Third element: number of servers
- Fourth element: maximum number of jobs allowed in the system at one time
- Optional fifth element: queueing discipline

$$\left(\frac{\text{arrival}}{\text{process}} \bigg/ \frac{\text{service}}{\text{process}} \bigg/ \frac{\text{number}}{\text{of servers}} \bigg/ \frac{\text{maximum possible}}{\text{in system}} \bigg/ \frac{\text{queue}}{\text{discipline}}\right)$$

Example: **M/M/1/3**

---

## Slide n.25 → Title: Kendall Notation

**Content:**
Commonly used abbreviations:

| Symbols | Explanation |
|---------|-------------|
| M | Exponential (Markov) inter-arrival or service time |
| D | Deterministic inter-arrival or service time |
| Eₖ | Erlang type k inter-arrival or service time |
| G | General inter-arrival or service time |
| 1, 2, …, ∞ | Number of parallel servers or capacity |
| FIFO | First in, first out queue discipline |
| LIFO | Last in, first out queue discipline |
| SIRO | Service in random order |
| PRI | Priority queue discipline |
| GD | General queue discipline |

If the system has no effective limit on the number of jobs allowed, then the fourth parameter would be infinity. Most often the fourth parameter is omitted when it is not finite, so that such a model would often be written as *M/M/*1 instead of *M/M/*1/∞.

---

## Slide n.26 → Title: Infinite Capacity Model (M/M/1)

**Content:**
- Exponential distribution of arrival times
- Exponential distribution of processing times
- One machine in the server
- Queue of unlimited dimension (it can be omitted)

**Image reference:** `images03/image26.jpg`

**Image description:** State transition diagram for the M/M/1 model with infinite states: nodes 0, 1, 2, 3, and "..." indicating infinite states. Upper arcs (λ) point right for arrivals; lower arcs (μ) point left for service completions. All arrival rates are λ and all service rates are μ, since there is always one server.

---

## Slide n.27 → Title: Infinite Capacity Model (M/M/1)

**Content:**
An infinite system of equations exists:

$$\lambda p_0 = \mu p_1$$
$$\lambda p_1 = \mu p_2$$
$$\lambda p_2 = \mu p_3$$
$$\vdots$$
$$\lambda p_n = \mu p_{n+1}$$
$$\vdots$$
$$\sum_{n=0}^{\infty} p_n = 1$$

Using substitution, each pₙ term can be written as a function of p₀:

$$p_1 = \frac{\lambda}{\mu}p_0, \quad p_2 = \frac{\lambda}{\mu}p_1, \quad p_3 = \frac{\lambda}{\mu}p_2, \quad \cdots \quad p_n = \frac{\lambda}{\mu}p_{n-1}$$

**Image reference:** `images03/image27.jpg`

**Image description:** Slide showing the left column with the balance equations (λp₀=μp₁, λp₁=μp₂, …, λpₙ=μpₙ₊₁, norming equation), a blue arrow pointing right, and the right column with the substituted forms (p₁=(λ/μ)p₀, p₂=(λ/μ)p₁, p₃=(λ/μ)p₂, …, pₙ=(λ/μ)pₙ₋₁).

---

## Slide n.28 → Title: Infinite Capacity Model (M/M/1)

**Content:**
Using a successive substitution procedure, each pₙ term can be written as a function of p₀:

$$p_n = \left(\frac{\lambda}{\mu}\right)^n p_0 \quad \text{for } n = 0, 1, \cdots$$

By substituting in the norming equation:

$$p_0 + \left(\frac{\lambda}{\mu}\right)p_0 + \left(\frac{\lambda}{\mu}\right)^2 p_0 + \cdots + \left(\frac{\lambda}{\mu}\right)^n p_0 + \cdots = 1$$

$$\Rightarrow \quad p_0 = \frac{1}{\left(1 + \frac{\lambda}{\mu} + \left(\frac{\lambda}{\mu}\right)^2 + \cdots + \left(\frac{\lambda}{\mu}\right)^n + \cdots\right)}$$

---

## Slide n.29 → Title: Infinite Capacity Model (M/M/1)

**Content:**
Remembering the property of a geometric series:

$$\sum_{n=0}^{\infty} r^n = \frac{1}{1-r} \quad \text{for } |r| < 1$$

The denominator is a geometric series that has a finite value if λ/μ < 1, thus:

$$p_0 = 1 - \frac{\lambda}{\mu}$$

The general solution to the steady-state probabilities is:

$$p_n = \left(1 - \frac{\lambda}{\mu}\right)\left(\frac{\lambda}{\mu}\right)^n \quad \text{for } n = 0, 1, \cdots$$

---

## Slide n.30 → Title: Infinite Capacity Model (M/M/1)

**Content:**
Computation of the expected number of jobs in the system (WIP):

$$WIP_s = E[N] = \sum_{n=0}^{\infty} np_n = \sum_{n=0}^{\infty} n\left(1-\frac{\lambda}{\mu}\right)\left(\frac{\lambda}{\mu}\right)^n$$

$$= \left(1-\frac{\lambda}{\mu}\right)\left(\frac{\lambda}{\mu}\right)\sum_{n=1}^{\infty} n\left(\frac{\lambda}{\mu}\right)^{n-1} \quad \leftarrow \textbf{Utilization factor (u)}$$

$$= \left(1-\frac{\lambda}{\mu}\right)\left(\frac{\lambda}{\mu}\right)\left(\frac{1}{1-\frac{\lambda}{\mu}}\right)^2$$

$$= \frac{\left(1-\frac{\lambda}{\mu}\right)\left(\frac{\lambda}{\mu}\right)}{\left(1-\frac{\lambda}{\mu}\right)^2} = \frac{\frac{\lambda}{\mu}}{\left(1-\frac{\lambda}{\mu}\right)} = \frac{u}{1-u}$$

$$\boxed{\sum_{n=1}^{\infty} nr^{n-1} = 1/(1-r)^2 \text{ for } |r| < 1}$$

**Image reference:** `images03/image30.jpg`

**Image description:** Slide showing the full derivation of WIP for M/M/1 from the definition as a weighted sum, through algebraic simplification using the geometric series derivative property, arriving at u/(1-u). The utilization factor u = λ/μ is highlighted with a bracket.

---

## Slide n.31 → Title: Infinite Capacity Model (M/M/1)

**Content:**
Using Little's Law, the expected time in system (the cycle time) CTs is given by:

$$CT_s = \frac{WIP_s}{\lambda} = \frac{1}{\lambda}\frac{\frac{\lambda}{\mu}}{\left(1-\frac{\lambda}{\mu}\right)} = \frac{1}{\mu - \lambda}$$

---

## Slide n.32 → Title: Example

**Content:**
Consider a single server system with exponentially-distributed inter-arrival times and exponentially-distributed service times. 4 jobs per hour arrive for service and the mean service time is 1/5 hour. Compute the WS performance measures.

**Data:**
- λ = 4 jobs/hr (= TH)
- μ = 5 jobs/hr → E[Ts] = 1/5 hr = 0.2 hr

---

## Slide n.33 → Title: Solution

**Content:**
- u = λ/μ = 4/5 = 0.8
- WIPs = u/(1−u) = 0.8/(1−0.8) = **4 jobs**
- CTs = WIPs/TH = 4/4 = **1 hr**
- CTq = CTs − E[Ts] = 1 − 0.2 = **0.8 hr**

---

## Slide n.34 → Title: Solution

**Content:**
- Probability that the server is idle: p₀ = 1−u = 0.2
- Probability of having 1 item in the system: p₁ = u×(1−u) = 0.8×0.2 = 0.16
- Probability of having 2 items in the system: p₂ = u²×(1−u) = 0.8²×0.2 = 0.128
- Probability of having 3 items in the system: p₃ = u³×(1−u) = 0.8³×0.2 = 0.1024
- …
- Probability of having n items in the system: pₙ = uⁿ×(1−u) = 0.8ⁿ×0.2
- …

---

## Slide n.35 → Title: Exercise

**Content:**
Consider a M/M/1 system with the following parameters:
- λ = 2.875 jobs/hr
- μ = 3 jobs/hr → E[Ts] = 1/3 = 0.333 hr

Questions:
- What is the utilization factor of the WS?
- What is the probability that there are no jobs at the WS?
- What is the average number of jobs lost per hour?
- What is the average throughput rate per hour?
- What is the average WIP?
- What is the average CT in hours?
- What are the average CTq (in hours) and WIPq?

---

## Slide n.36 → Title: Solution

**Content:**
- u = λ/μ = 2.875/3 = **0.958**
- Probability that there are no jobs in the WS: p₀ = 1−u = 1−0.958 = **0.042**
- Number of jobs lost = 0, because the queue is unlimited
- TH = λ = **2.875 jobs/hr**
- WIP = u/(1−u) = **22.81 jobs**
- CT = WIP/TH = 23/2.875 = **7.934 hrs**
- CTq = CT − E[Ts] = 7.934 − 0.333 = **7.6 hrs**
- WIPq = TH · CTq = **21.85 jobs**

---

## Slide n.37 → Title: M/M/1 – Summary of Performance Measures

**Content:**
- **Work In Process:** $WIP_s = \dfrac{u}{1-u}$
- **Cycle Time:** $CT_s = \dfrac{WIP_s}{\lambda} = \dfrac{1}{\lambda}\dfrac{\frac{\lambda}{\mu}}{\left(1-\frac{\lambda}{\mu}\right)} = \dfrac{1}{\mu-\lambda}$
- **Queue Cycle Time:** $CT_q = \dfrac{u}{1-u}E[T_s]$
- **Queue Work In Process:** $WIP_q = \dfrac{u^2}{1-u}$

Performance measures increase as u and E[Ts] increase, and tend to infinity as u → 1.

Moreover:
- TH = λ
- u = λ/μ < 1

**Image reference:** `images03/image37.jpg`

**Image description:** Slide showing the four performance measure formulas for M/M/1 clearly typeset. On the right, two bullet points note that TH = λ and u = λ/μ < 1 as necessary conditions for stable operation.

---

## Slide n.38 → Title: Infinite Capacity Model (M/M/c)

**Content:**
In most models, it is usually assumed that all the machines are identical and jobs are not split, but processed completely on one machine. If one machine operates at a rate of μ, then c machines operate at a rate of cμ, and the state diagram must be adjusted accordingly. For example, suppose a workstation has three machines, then the service rate when two machines are busy is 2μ and whenever all machines are busy the service rate is 3μ; thus, the rate diagram is as below.

**Image reference:** `images03/image38.jpg`

**Image description:** State transition diagram for M/M/3 (or M/M/c with c=3). Nodes 0, 1, 2, 3, ... The upper arcs all carry rate λ (arrivals). The lower arcs carry: μ from node 1→0, 2μ from node 2→1, 3μ from node 3→2, and 3μ from node 4→3 (since all 3 servers are busy for n≥3). This illustrates the step-wise increase in service rate up to cμ.

---

## Slide n.39 → Title: Infinite Capacity Model (M/M/c)

**Content:**
The queue cycle time formula for M/M/c:

$$CT_q(M/M/c) = \left(\frac{u^{\sqrt{2c+2}-2}}{c}\right)CT_q(M/M/1)$$

Alternative formulation:

$$CT_q(M/M/c) = \frac{u^{\sqrt{2(c+1)}-1}}{c(1-u)}E[T_s]$$

When c=1, the formula is equal to the M/M/1 case.

**Image reference:** `images03/image39.jpg`

**Image description:** Slide showing both formulations of the CTq formula for M/M/c, clearly typeset with the exponents and fractions. The note at the bottom confirms that when c=1, the formula reduces to the M/M/1 result.

---

## Slide n.40 → Title: Non-identical service rates

**Content:**
- Workstation with two machines with non-identical service rate
- If a job arrives to the system and finds that only one machine is busy, the job is assigned to the idle machine regardless of the speed of the machine
- Once a job is assigned to a machine for processing, it remains on that machine until its processing is complete
- Inter-arrival times exponentially distributed with a mean arrival rate of λ
- Mean service rates of μ and γ for the two distinct machines
  - γ < μ, the μ machine is faster
- Limit of four jobs in the system at one time

---

## Slide n.41 → Title: Example M/M/2/4

**Content:**
Nmax = 4

Possible number of states are nmax + 2 → {0, 1f, 1s, 2, 3, 4}

- n=1f: one job in the system in the faster machine
- n=1s: one job in the system in the slower machine

**Image reference:** `images03/image41.jpg`

**Image description:** State transition diagram for M/M/2/4 with non-identical service rates. The states are: 0 (empty), 1f (one job on faster machine, rate μ), 1s (one job on slower machine, rate γ), 2 (both busy, rate μ+γ), 3 (two jobs + one in queue, rate μ+γ), 4 (system full, rate μ+γ). Arrival arcs (rate λ) go: 0→1f and 0→1s (splitting), 1f→2, 1s→2, 2→3, 3→4. Service arcs: 1f→0 (rate μ), 1s→0 (rate γ), 2→1f (rate γ via slower finishing), 2→1s (rate μ via faster finishing), 3→2 (rate μ+γ), 4→3 (rate μ+γ).

---

## Slide n.42 → Title: Example M/M/2/4 – Cutting the graph

**Content:**
First cut (isolating node 0):

$$\boxed{\lambda p_0 = \mu p_{1f} + \gamma p_{1s}}$$
$$\lambda p_{1f} = \gamma p_2 + \gamma p_{1s}$$
$$\lambda p_{1f} + \lambda p_{1s} = (\gamma + \mu)p_2$$
$$\lambda p_2 = (\gamma + \mu)p_3$$
$$\lambda p_3 = (\gamma + \mu)p_4$$
$$p_0 + p_{1f} + p_{1s} + p_2 + p_3 + p_4 = 1$$

**Image reference:** `images03/image42.jpg`

**Image description:** The M/M/2/4 state diagram with a dashed ellipse drawn around all nodes except node 0 (first cut). The first balance equation λp₀ = μp₁f + γp₁s is highlighted in a box on the right. All six balance equations and the norming equation are listed.

---

## Slide n.43 → Title: Example M/M/2/4 – Cutting the graph

**Content:**
Second cut (isolating nodes 0 and 1f):

$$\lambda p_0 = \mu p_{1f} + \gamma p_{1s}$$
$$\boxed{\lambda p_{1f} = \gamma p_2 + \gamma p_{1s}}$$
$$\lambda p_{1f} + \lambda p_{1s} = (\gamma + \mu)p_2$$
$$\lambda p_2 = (\gamma + \mu)p_3$$
$$\lambda p_3 = (\gamma + \mu)p_4$$
$$p_0 + p_{1f} + p_{1s} + p_2 + p_3 + p_4 = 1$$

**Image reference:** `images03/image43.jpg`

**Image description:** Same M/M/2/4 diagram with a different dashed cut encircling nodes {0, 1s} (isolating them). The second equation λp₁f = γp₂ + γp₁s is now highlighted.

---

## Slide n.44 → Title: Example M/M/2/4 – Cutting the graph

**Content:**
Third cut (isolating nodes {0, 1f, 1s}):

$$\lambda p_0 = \mu p_{1f} + \gamma p_{1s}$$
$$\lambda p_{1f} = \gamma p_2 + \gamma p_{1s}$$
$$\boxed{\lambda p_{1f} + \lambda p_{1s} = (\gamma + \mu)p_2}$$
$$\lambda p_2 = (\gamma + \mu)p_3$$
$$\lambda p_3 = (\gamma + \mu)p_4$$
$$p_0 + p_{1f} + p_{1s} + p_2 + p_3 + p_4 = 1$$

**Image reference:** `images03/image44.jpg`

**Image description:** M/M/2/4 diagram with a dashed cut encircling nodes {0, 1f, 1s}. The third equation λp₁f + λp₁s = (γ+μ)p₂ is highlighted.

---

## Slide n.45 → Title: Example M/M/2/4 – Cutting the graph

**Content:**
Fourth cut (isolating nodes {0, 1f, 1s, 2}):

$$\lambda p_0 = \mu p_{1f} + \gamma p_{1s}$$
$$\lambda p_{1f} = \gamma p_2 + \gamma p_{1s}$$
$$\lambda p_{1f} + \lambda p_{1s} = (\gamma + \mu)p_2$$
$$\boxed{\lambda p_2 = (\gamma + \mu)p_3}$$
$$\lambda p_3 = (\gamma + \mu)p_4$$
$$p_0 + p_{1f} + p_{1s} + p_2 + p_3 + p_4 = 1$$

**Image reference:** `images03/image45.jpg`

**Image description:** M/M/2/4 diagram with a dashed cut encircling nodes {0, 1f, 1s, 2}. The fourth equation λp₂ = (γ+μ)p₃ is highlighted.

---

## Slide n.46 → Title: Example M/M/2/4 – Cutting the graph

**Content:**
Fifth cut (isolating nodes {0, 1f, 1s, 2, 3}):

$$\lambda p_0 = \mu p_{1f} + \gamma p_{1s}$$
$$\lambda p_{1f} = \gamma p_2 + \gamma p_{1s}$$
$$\lambda p_{1f} + \lambda p_{1s} = (\gamma + \mu)p_2$$
$$\lambda p_2 = (\gamma + \mu)p_3$$
$$\boxed{\lambda p_3 = (\gamma + \mu)p_4}$$
$$p_0 + p_{1f} + p_{1s} + p_2 + p_3 + p_4 = 1$$

**Image reference:** `images03/image46.jpg`

**Image description:** M/M/2/4 diagram with a dashed cut encircling nodes {0, 1f, 1s, 2, 3}. The fifth equation λp₃ = (γ+μ)p₄ is highlighted.

---

## Slide n.47 → Title: Example M/M/2/4 – Norming equation

**Content:**
All five balance equations plus the norming equation:

$$\lambda p_0 = \mu p_{1f} + \gamma p_{1s}$$
$$\lambda p_{1f} = \gamma p_2 + \gamma p_{1s}$$
$$\lambda p_{1f} + \lambda p_{1s} = (\gamma + \mu)p_2$$
$$\lambda p_2 = (\gamma + \mu)p_3$$
$$\lambda p_3 = (\gamma + \mu)p_4$$
$$\boxed{p_0 + p_{1f} + p_{1s} + p_2 + p_3 + p_4 = 1}$$

**Image reference:** `images03/image47.jpg`

**Image description:** M/M/2/4 state diagram without any cut. All six equations are listed on the right, with the norming equation highlighted in a box.

---

## Slide n.48 → Title: Numerical example

**Content:**
An overhaul facility for helicopters is open 24 hours a day, seven days a week and helicopters arrive to the facility at an average rate of 3 per day according to a Poisson process (i.e., exponential inter-arrival times). One of the areas within the facility is for degreasing one of the major components. There is only room in the facility for 4 jobs at any one time and there are two machines that do the degreasing. The newer of the two degreasing machines takes an average of 8 hours to complete the degreasing and the older machine takes 12 hours for the degreasing operation. Because of the large variability in helicopter conditions, all times are exponentially distributed.

Thus, we have λ = 3 per day, μ = 3 per day, and γ = 2 per day.

---

## Slide n.49 → Title: Solution

**Content:**
Substituting λ = 3, μ = 3, γ = 2 into the balance equations:

$$3p_0 - 3p_{1f} - 2p_{1s} = 0$$
$$3p_{1f} - 2p_2 - 2p_{1s} = 0$$
$$3p_{1f} + 3p_{1s} - 5p_2 = 0$$
$$3p_2 - 5p_3 = 0$$
$$3p_3 - 5p_4 = 0$$
$$p_0 + p_{1f} + p_{1s} + p_2 + p_3 + p_4 = 1$$

**The solution of this system equation is:**

$$p_0 = 0.288,\ p_{1f} = 0.209,\ p_{1s} = 0.118,\ p_2 = 0.196,\ p_3 = 0.118,\ p_4 = 0.071$$

---

## Slide n.50 → Title: Solution

**Content:**
- Average number of jobs in the system:
  WIPs = p₁f + p₁s + 2p₂ + 3p₃ + 4p₄ = **1.356**
- Average number of jobs in the queue:
  WIPq = p₃ + 2p₄ = **0.259**
- The average cycle times are:

$$CT_s = \frac{WIPs}{\lambda_e} = \frac{1.356}{3 \times (1-0.071)} = 0.486 \text{ day}$$

$$CT_q = \frac{WIPq}{\lambda_e} = \frac{0.259}{3 \times (1-0.071)} = 0.093 \text{ day}$$

NOTE: Remember the effective arrival rate: $\lambda_e = \lambda(1 - p_{n_{\max}})$

---

## Slide n.51 → Title: Solution

**Content:**
- Because of the preference given to using the faster machine, we would expect the average time of processing of the workstation to be closer to 8 hours than to 12 hours
- To get an exact value, we take advantage of the fact that the time in the system equals the time in the queue plus service time:

$$E[T] = CT_s - CT_q = 0.486 - 0.093 = 0.393 \text{ days} = 9.4 \text{ hr}$$

---

## Slide n.52 → Title: Solution

**Content:**
Other measures that are sometimes desired by the management:

- **Expected number of busy servers E[BS]:**

$$E[BS] = 1p_{1f} + 1p_{1s} + 2p_2 + 2P_3 + 2p_4 = 1.097$$

- **System utilization factor (u):** the expected number of busy servers divided by the number of machines available:

$$u = \frac{E[BS]}{2} = 0.5485 = 54.85\%$$

---

## Slide n.53 → Title: Exercise

**Content:**
By analyzing the reported simulation model (two servers with non-identical service rate and max WIP of 4), find the following parameters:
- Arrival rate (λ), processing rate of faster (μ) and slower (γ) machine
- Probability that a job is rejected
- Utilization of the workstation

**Image reference:** `images03/image53.jpg`

**Image description:** Screenshot of a simulation software interface (Arena or similar) showing a two-machine workstation model. On the left: a 3D model view with two machines (FASTER and SLOWER), a source, queue, and two sinks. On the right: a dashboard table showing State (Processing/Idle), Cycle Time in days (Queue1: 0.030, FASTER: 0.250, SLOWER: 0.500), Work in Process (Queue1: 0.059, FASTER: 0.365, SLOWER: 0.259), and Cumulative Throughput (Source1: 1522955, Queue1: 1505065, FASTER: 1111178, SLOWER: 393886, Sink2: 17890). Utilization circles show FASTER at 36.48% and SLOWER at 25.85%. Run Time: 761602.03.

---

## Slide n.54 → Title: Solution

**Content:**
- CT of faster machine = 0.25 days → μ = 1/0.25 = **4 j/d**
- CT of slower machine = 0.5 days → γ = 1/0.5 = **2 j/d**
- Cumulative TH of Source = 1522955, Run time = 761602 → λ = 1522955/761602 = **2 j/d**
- Cumulative TH of Sink = 17890, Cumulative TH of Source = 1522955 → % lost items = 17890/1522955 = 0.0117 = **1.17%**
- Utilization of faster machine = 36.48, Utilization of slower machine = 28.85 → Utilization of the workstation = (36.48 + 28.85)/2 = **32.67%**

---

## Slide n.55 → Title: Combination of exponentials

**Content:**
- To model more general systems, one approach is to approximate the general times by combinations of exponentials
- The Erlang-k distribution is the sum of k independent and identical exponential distributions
- Since the Erlang-k has a squared coefficient of variation given by C² = 1/k, it also allows modeling of processes that have less variation than the exponential distribution

---

## Slide n.56 → Title: Erlang distribution

**Content:**
- If times are not exponentially distributed → approximation of times by combinations of exponentials
- Erlang random variable with parameters k and β is the sum of k (independent) exponential random variables each with mean β/k

The probability density function:

$$f(s) = \frac{k(ks)^{k-1}e^{-(k/\beta)s}}{\beta^k(k-1)!} \quad \text{for } s \geq 0$$

Statistical properties:
$$E[X] = \beta; \quad V[X] = \frac{\beta^2}{k}; \quad C^2[X] = \frac{1}{k}$$

**Image reference:** `images03/image56.jpg`

**Image description:** Right side of the slide shows a graph of two Erlang probability density functions with mean 1: solid line for k=2 (lower peak, broader shape) and dashed line for k=10 (higher, narrower peak, more concentrated around mean 1). The x-axis goes from 0 to 2, y-axis from 0 to about 1.2. The caption reads "Two Erlang probability density functions with mean 1 and shape parameters k=2 (solid line) and k=10 (dashed line)".

---

## Slide n.57 → Title: M/E₂/1/3 – Erlang processing time

**Content:**
- Maximum number of jobs allowed in the system equal to 3
- Inter-arrival times exponentially distributed with a mean arrival rate of λ
- Processing time described by an Erlang-2 with mean rate μ
- Erlang-2 is modeled using two exponential nodes
  - Each node has a mean rate of 2μ
  - The mean time spent in each node is 1/(2μ) → the total time spent in the two nodes is 1/μ

---

## Slide n.58 → Title: M/E₂/1/3 – Erlang processing time

**Content:**
- When a job begins its processing, it enters the node representing phase 1 and stays in phase 1 for an exponential length of time
- When the job has completed its phase 1 service, the job moves to the node representing phase 2
- As long as the job is in either phase, it is considered to be continuing its processing and a new job is not allowed into service
- Pair (n, i):
  - n: number of jobs in the system
  - i: service phase occupied by the job being processed

**Image reference:** `images03/image58.jpg`

**Image description:** State transition diagram for M/E₂/1/3. States are pairs (n,i): 0 (empty), 11 (1 job in phase 1), 12 (1 job in phase 2), 21 (2 jobs, being processed in phase 1), 22 (2 jobs, being processed in phase 2), 31 (3 jobs, processing in phase 1), 32 (3 jobs, processing in phase 2). Arrows: from 0→11 (rate λ); from 11→21 (rate λ); from 11→12 (rate 2μ, phase transition); from 12→0 (rate 2μ, service completion); from 12→22 (rate λ); from 21→31 (rate λ); from 21→22 (rate 2μ); from 22→12 (rate 2μ); from 31→32 (rate 2μ); from 32→22 (rate 2μ).

---

## Slide n.59 → Title: M/E₂/1/3 – Node partitioning and corresponding equations (1)

**Content:**
First cut, isolating node 0:

$$\boxed{\lambda p_0 - 2\mu p_{12} = 0}$$
$$\lambda p_0 + \lambda p_{12} - 2\mu p_{11} = 0$$
$$(\lambda + 2\mu)p_{11} - 2\mu p_{12} - 2\mu p_{22} = 0$$
$$\lambda p_{11} + \lambda p_{12} - 2\mu p_{22} = 0$$
$$\lambda p_{21} + \lambda p_{22} - 2\mu p_{32} = 0$$
$$\lambda p_{22} + 2\mu p_{31} - 2\mu p_{32} = 0$$
$$p_0 + p_{11} + p_{12} + p_{21} + p_{22} + p_{31} + p_{32} = 1$$

**Image reference:** `images03/image59.jpg`

**Image description:** M/E₂/1/3 state diagram with a dashed cut encircling all nodes except node 0. The first balance equation λp₀ − 2μp₁₂ = 0 is highlighted in a box. All seven equations are listed on the right.

---

## Slide n.60 → Title: M/E₂/1/3 – Node partitioning and corresponding equations (2)

**Content:**
Second cut, isolating nodes {0, 11}:

$$\lambda p_0 - 2\mu p_{12} = 0$$
$$\boxed{\lambda p_0 + \lambda p_{12} - 2\mu p_{11} = 0}$$
$$(\lambda + 2\mu)p_{11} - 2\mu p_{12} - 2\mu p_{22} = 0$$
$$\lambda p_{11} + \lambda p_{12} - 2\mu p_{22} = 0$$
$$\lambda p_{21} + \lambda p_{22} - 2\mu p_{32} = 0$$
$$\lambda p_{22} + 2\mu p_{31} - 2\mu p_{32} = 0$$
$$p_0 + p_{11} + p_{12} + p_{21} + p_{22} + p_{31} + p_{32} = 1$$

**Image reference:** `images03/image60.jpg`

**Image description:** M/E₂/1/3 state diagram with a dashed cut encircling nodes {0, 11}. The second equation λp₀ + λp₁₂ − 2μp₁₁ = 0 is highlighted.

---

## Slide n.61 → Title: M/E₂/1/3 – Node partitioning and corresponding equations (3)

**Content:**
Third cut, isolating nodes {0, 11, 12}:

$$\lambda p_0 - 2\mu p_{12} = 0$$
$$\lambda p_0 + \lambda p_{12} - 2\mu p_{11} = 0$$
$$\boxed{(\lambda + 2\mu)p_{11} - 2\mu p_{12} - 2\mu p_{22} = 0}$$
$$\lambda p_{11} + \lambda p_{12} - 2\mu p_{22} = 0$$
$$\lambda p_{21} + \lambda p_{22} - 2\mu p_{32} = 0$$
$$\lambda p_{22} + 2\mu p_{31} - 2\mu p_{32} = 0$$
$$p_0 + p_{11} + p_{12} + p_{21} + p_{22} + p_{31} + p_{32} = 1$$

**Image reference:** `images03/image61.jpg`

**Image description:** M/E₂/1/3 state diagram with a dashed cut encircling nodes {0, 11, 12}. The third equation (λ+2μ)p₁₁ − 2μp₁₂ − 2μp₂₂ = 0 is highlighted.

---

## Slide n.62 → Title: M/E₂/1/3 – Node partitioning and corresponding equations (4)

**Content:**
Fourth cut, isolating nodes {0, 11, 12, 21}:

$$\lambda p_0 - 2\mu p_{12} = 0$$
$$\lambda p_0 + \lambda p_{12} - 2\mu p_{11} = 0$$
$$(\lambda + 2\mu)p_{11} - 2\mu p_{12} - 2\mu p_{22} = 0$$
$$\boxed{\lambda p_{11} + \lambda p_{12} - 2\mu p_{22} = 0}$$
$$\lambda p_{21} + \lambda p_{22} - 2\mu p_{32} = 0$$
$$\lambda p_{22} + 2\mu p_{31} - 2\mu p_{32} = 0$$
$$p_0 + p_{11} + p_{12} + p_{21} + p_{22} + p_{31} + p_{32} = 1$$

**Image reference:** `images03/image62.jpg`

**Image description:** M/E₂/1/3 state diagram with a dashed cut encircling nodes {0, 11, 12, 21}. The fourth equation λp₁₁ + λp₁₂ − 2μp₂₂ = 0 is highlighted.

---

## Slide n.63 → Title: M/E₂/1/3 – Node partitioning and corresponding equations (5)

**Content:**
Fifth cut, isolating nodes {0, 11, 12, 21, 22}:

$$\lambda p_0 - 2\mu p_{12} = 0$$
$$\lambda p_0 + \lambda p_{12} - 2\mu p_{11} = 0$$
$$(\lambda + 2\mu)p_{11} - 2\mu p_{12} - 2\mu p_{22} = 0$$
$$\lambda p_{11} + \lambda p_{12} - 2\mu p_{22} = 0$$
$$\boxed{\lambda p_{21} + \lambda p_{22} - 2\mu p_{32} = 0}$$
$$\lambda p_{22} + 2\mu p_{31} - 2\mu p_{32} = 0$$
$$p_0 + p_{11} + p_{12} + p_{21} + p_{22} + p_{31} + p_{32} = 1$$

**Image reference:** `images03/image63.jpg`

**Image description:** M/E₂/1/3 state diagram with a dashed cut encircling nodes {0, 11, 12, 21, 22}. The fifth equation λp₂₁ + λp₂₂ − 2μp₃₂ = 0 is highlighted.

---

## Slide n.64 → Title: M/E₂/1/3 – Node partitioning and corresponding equations (6)

**Content:**
Sixth cut, isolating nodes {0, 11, 12, 21, 22, 31}:

$$\lambda p_0 - 2\mu p_{12} = 0$$
$$\lambda p_0 + \lambda p_{12} - 2\mu p_{11} = 0$$
$$(\lambda + 2\mu)p_{11} - 2\mu p_{12} - 2\mu p_{22} = 0$$
$$\lambda p_{11} + \lambda p_{12} - 2\mu p_{22} = 0$$
$$\lambda p_{21} + \lambda p_{22} - 2\mu p_{32} = 0$$
$$\boxed{\lambda p_{22} + 2\mu p_{31} - 2\mu p_{32} = 0}$$
$$p_0 + p_{11} + p_{12} + p_{21} + p_{22} + p_{31} + p_{32} = 1$$

**Image reference:** `images03/image64.jpg`

**Image description:** M/E₂/1/3 state diagram with a dashed cut encircling nodes {0, 11, 12, 21, 22, 31}. The sixth equation λp₂₂ + 2μp₃₁ − 2μp₃₂ = 0 is highlighted.

---

## Slide n.65 → Title: M/E₂/1/3 – Norming equation

**Content:**
All equations complete with the norming equation:

$$\lambda p_0 - 2\mu p_{12} = 0$$
$$\lambda p_0 + \lambda p_{12} - 2\mu p_{11} = 0$$
$$(\lambda + 2\mu)p_{11} - 2\mu p_{12} - 2\mu p_{22} = 0$$
$$\lambda p_{11} + \lambda p_{12} - 2\mu p_{22} = 0$$
$$\lambda p_{21} + \lambda p_{22} - 2\mu p_{32} = 0$$
$$\lambda p_{22} + 2\mu p_{31} - 2\mu p_{32} = 0$$
$$\boxed{p_0 + p_{11} + p_{12} + p_{21} + p_{22} + p_{31} + p_{32} = 1}$$

**Image reference:** `images03/image65.jpg`

**Image description:** M/E₂/1/3 state diagram (no cut). All seven equations listed on the right with the norming equation highlighted in a box.

---

## Slide n.66 → Title: M/E₂/1/3 – Alternative solution with node isolation

**Content:**
Alternative method using node isolation (flow balance at each single node):

$$\lambda p_0 = 2\mu p_{12}$$
$$\lambda p_{11} + 2\mu p_{11} = \lambda p_0 + 2\mu p_{22}$$
$$\lambda p_{12} + 2\mu p_{12} = 2\mu p_{11}$$
$$\lambda p_{21} + 2\mu p_{21} = \lambda p_{11} + 2\mu p_{32}$$
$$2\mu p_{31} = \lambda p_{21}$$
$$2\mu p_{32} = \lambda p_{22} + 2\mu p_{31}$$

$$p_0 + p_{11} + p_{12} + p_{21} + p_{22} + p_{31} + p_{32} = 1$$

**Image reference:** `images03/image66.jpg`

**Image description:** M/E₂/1/3 state diagram on the left with all nodes and arcs visible (no cuts). On the right, the seven node isolation balance equations are listed, each obtained by setting total flow into a node equal to total flow out of that node.

---

## Slide n.67 → Title: M/E₂/1/3 – Performance measures

**Content:**
Performance measures for M/E₂/1/3:

$$WIP_s = \sum_{n=1}^{4} n(p_{n1} + p_{n2})$$

$$th = \lambda_e = \lambda(1 - p_{31} - p_{32})$$

$$CT_s = WIP_s / \lambda_e$$

---

## Slide n.68 → Title: Exercise

**Content:**
**Input data:**
- Maximum number of jobs allowed in the system equal to 2
- Inter-arrival times exponentially distributed with a mean arrival rate of λ = 3 j/h
- Processing time described by an Erlang-3 with mean rate μ = 6 j/h

**Questions:**
- Draw the state diagram
- Derive the balance equations
- Compute the performances of the system (WIP, WIPq, TH, CT, CTq)

---

## Slide n.69 → Title: Solution – State diagram

**Content:**
State diagram for M/E₃/1/2:

States: 0, 11, 12, 13 (1 job in phases 1, 2, 3), 21, 22, 23 (2 jobs, processing in phases 1, 2, 3)

**Image reference:** `images03/image69.jpg`

**Image description:** State transition diagram for M/E₃/1/2. States arranged in a grid: 0 at left; row 1: states 11, 12, 13 (one job in phases 1, 2, 3 respectively); row 2: states 21, 22, 23 (two jobs, service in phases 1, 2, 3). Arrows: λ from 0→11; λ from 11→21, 12→22, 13→23; 3μ from 11→12, 12→13, 13→0; 3μ from 21→22, 22→23, 23→12. The 3μ arcs indicate Erlang-3 phase transitions (rate = 3μ each).

---

## Slide n.70 → Title: Solution – Equations with node isolation

**Content:**
Balance equations using node isolation:

$$\lambda p_0 = 3\mu p_{13}$$
$$\lambda p_{11} + 3\mu p_{11} = \lambda p_0 + 3\mu p_{23}$$
$$3\mu p_{13} + \lambda p_{13} = 3\mu p_{12}$$
$$3\mu p_{21} = \lambda p_{11}$$
$$3\mu p_{22} = \lambda p_{12} + 3\mu p_{21}$$
$$3\mu p_{23} = \lambda p_{13} + 3\mu p_{22}$$

$$p_0 + p_{11} + p_{12} + p_{13} + p_{21} + p_{22} + p_{23} = 1$$

**Solution:** p₀ = 0.557, p₁₁ = 0.127, p₁₂ = 0.108, p₁₃ = 0.093, p₂₁ = 0.021, p₂₂ = 0.039, p₂₃ = 0.055

**Image reference:** `images03/image70.jpg`

**Image description:** M/E₃/1/2 state diagram with dashed cuts around individual nodes shown on the left. On the right, the seven node isolation equations are listed along with the norming equation. At the bottom, the numerical solution is given: p₀ = 0.557, p₁₁ = 0.127, p₁₂ = 0.108, p₁₃ = 0.093, p₂₁ = 0.021, p₂₂ = 0.039, p₂₃ = 0.055.

---

## Slide n.71 → Title: Solution – Excel to solve linear systems

**Content:**
Excel to solve linear systems of N equations:
- Linear systems can be written in matrix form: Ax = b
- If the matrix A has an inverse, the solution is: x = A⁻¹b
- Select a column of N cells and type the function:
  `=MMULT(MINVERSE(FirstCellOfA:LastCellOfA),FirstCellOfb:LastCellOfb)`
- When finished typing, hold down `<ctrl>` and `<shift>` keys and while holding these two keys down, hit `<enter>`

**Image reference:** `images03/image71.jpg`

**Image description:** Excel spreadsheet table with columns: Equation, p0, p11, p12, p13, p21, p22, p23, b, result. Seven rows (one per equation) with numerical coefficients filled in. Row 7 is the norming equation (all 1s, b=1). Results column shows: p0=0.5574, p11=0.1265, p12=0.1084, p13=0.0929, p21=0.0211, p22=0.0391, p23=0.0546.

---

## Slide n.72 → Title: Solution – Performance measures

**Content:**
- Average number of jobs in the system:
  WIPs = p₁₁ + p₁₂ + p₁₃ + 2p₂₁ + 2p₂₂ + 2p₂₃ = **0.558 jobs**
- Average number of jobs in the queue:
  WIPq = p₂₁ + p₂₂ + p₂₃ = **0.115 jobs**
- Throughput:
  TH = λ(1 − (p₂₁ + p₂₂ + p₂₃)) = **2.655 j/h**
- Average cycle times:

$$CT_s = \frac{WIPs}{TH} = \frac{0.558}{2.016} = 0.21 \text{ hours}$$

$$CT_q = \frac{WIPq}{TH} = \frac{0.115}{2.016} = 0.043 \text{ hours}$$

---

## Slide n.73 → Title: General service distribution M/G/1

**Content:**
- Consider a single-server system with exponential inter-arrival times, with mean rate λ, and a general service time distribution having mean time 1/μ and variance σₛ²
- The state-diagram approach can no longer be used to develop equations that define the steady-state probabilities
- The derivation of these probabilities is beyond the scope of this course

---

## Slide n.74 → Title: General service distribution M/G/1

**Content:**
The Pollaczek and Khintchine, or "P-K", formula for WIP in an M/G/1 queueing system is given by:

$$WIP_s = E[N] = \frac{\lambda}{\mu} + \frac{\left(\frac{\lambda}{\mu}\right)^2 + \lambda^2\sigma_s^2}{2\left(1 - \frac{\lambda}{\mu}\right)}$$

where N is the number of jobs in the system, λ is the mean arrival rate, and the service distribution has mean and variance given by 1/μ and σₛ², respectively.

**Image reference:** `images03/image74.jpg`

**Image description:** Slide showing the P-K formula for WIP in an M/G/1 system, clearly typeset in a highlighted box. The formula is followed by a text explanation of the variables.

---

## Slide n.75 → Title: General service distribution M/G/1

**Content:**
The relationship between the average number in the system and the average number in the queue is given by WIPs − WIPq = λₑ/μ. Since λₑ = λ for M/G/1 systems, the expected number of jobs waiting for the processing, E[Nq], is:

$$WIP_q = E[N_q] = \frac{\left(\frac{\lambda}{\mu}\right)^2 + \lambda^2\sigma_s^2}{2\left(1 - \frac{\lambda}{\mu}\right)}$$

---

## Slide n.76 → Title: General service distribution M/G/1

**Content:**
The P-K formula for the queue cycle time in an M/G/1 system is given by:

$$CT_q = E[T_q] = \frac{WIP_q}{\lambda} = \frac{\left(\frac{\lambda}{\mu}\right)^2 + \lambda^2\sigma_s^2}{2\lambda\left(1 - \frac{\lambda}{\mu}\right)}$$

**Image reference:** `images03/image76.jpg`

**Image description:** Slide showing the P-K formula for CTq in an M/G/1 system, displayed in a highlighted box.

---

## Slide n.77 → Title: General service distribution M/G/1

**Content:**
The goal is now to rearrange this formula into a form that will be utilized a great deal in the development of more realistic factory models. First recall that the squared coefficient of variation is defined by:

$$C^2[T] = \frac{V[T]}{E[T]^2}$$

Recall the M/M/1 formulas:

$$WIP_s(M/M/1) = \frac{u}{1-u} \qquad WIP_q(M/M/1) = \frac{u^2}{1-u}$$

$$CT_s(M/M/1) = \frac{1}{\mu-\lambda} \qquad CT_q(M/M/1) = \frac{u}{1-u}E[T_s]$$

---

## Slide n.78 → Title: General service distribution M/G/1

**Content:**
The P-K formula can be rewritten as:

$$CT_q = \frac{\left(\frac{\lambda}{\mu}\right)^2 + \lambda^2\sigma_s^2}{2\lambda\left(1-\frac{\lambda}{\mu}\right)} = \frac{\left(\frac{\lambda}{\mu}\right)^2 + \lambda^2\frac{C_s^2}{\mu^2}}{2\lambda\left(1-\frac{\lambda}{\mu}\right)} = \left(\frac{1+C_s^2}{2}\right)\left(\frac{u}{1-u}\right)E[T_s]$$

**Image reference:** `images03/image78.jpg`

**Image description:** Slide showing the three-step algebraic derivation of the P-K formula rewritten in terms of Cₛ² and u: starting from the original P-K form, substituting σₛ² = Cₛ²/μ², and simplifying to the compact VUT form (1+Cₛ²)/2 × u/(1-u) × E[Ts].

---

## Slide n.79 → Title: General service distribution M/G/1 – Relationship between M/M/1 and M/G/1

**Content:**
$$CT_q(M/G/1) = \left(\frac{1+C_s^2}{2}\right)CT_q(M/M/1)$$

---

## Slide n.80 → Title: Approximation for G/G/1 systems

**Content:**
The Kingman diffusion approximation for the G/G/1 queueing system is:

$$CT_q(G/G/1) \approx \left(\frac{C_a^2 + C_s^2}{2}\right)CT_q(M/M/1)$$

where Cₐ² and Cₛ² are the squared coefficients of variation for the inter-arrival distribution and the service time distribution, respectively.

**Image reference:** `images03/image80.jpg`

**Image description:** Slide showing the Kingman formula for G/G/1 in a highlighted box, followed by the explanation that Cₐ² is the SCV of inter-arrival times and Cₛ² is the SCV of service times.

---

## Slide n.81 → Title: Approximation for G/G/1 systems

**Content:**
Kingman equation also called the VUT equation:

$$CT_q(G/G/1) \approx \left(\frac{C_a^2 + C_s^2}{2}\right)\left(\frac{u}{1-u}\right)E[T_s]$$

The three terms are labelled:
- **V** (variability): (Cₐ² + Cₛ²)/2
- **U** (utilization): u/(1−u)
- **T** (mean process time): E[Ts]

**Image reference:** `images03/image81.jpg`

**Image description:** Slide showing the full VUT form of the Kingman equation with brackets and labels below: "V, variability" pointing to (Cₐ²+Cₛ²)/2, "U, utilization" pointing to u/(1−u), and "T, mean process time" pointing to E[Ts].

---

## Slide n.82 → Title: Approximation for G/G/1 systems

**Content:**
Since the time in the system equals the time in the queue plus the processing time, we also have a good approximation for the system mean cycle time as:

$$CT_s(G/G/1) \approx \left(\frac{C_a^2 + C_s^2}{2}\right)\left(\frac{u}{1-u}\right)E[T_s] + E[T_s]$$

---

## Slide n.83 → Title: Example

**Content:**
Consider a system with λ = 4/hr and μ = 5/hr yielding a utilization factor u = 0.8. Since this was an exponential system, we had Cₐ² = Cₛ² = 1 and E[Ts] = 0.2 hr.

Thus, the G/G/1 approximation is:

$$CT_q(G/G/1) = \left(\frac{C_a^2+C_s^2}{2}\right)\left(\frac{u}{1-u}\right)E[T_s] = \left(\frac{1+1}{2}\right)\left(\frac{0.8}{0.2}\right)0.2 = 0.8 \text{ hr}$$

Whenever the Kingman approximation is applied to an M/M/1 or M/G/1 system, it is exact and not an approximation.

---

## Slide n.84 → Title: Example

**Content:**
Consider a G/G/1 system with inter-arrival times distributed according to a gamma distribution with mean 15 minutes and standard deviation 30 minutes, and with service times distributed according to an Erlang-4 distribution with mean 12 minutes.

Since the distribution of service times is Erlang, the initial temptation may be to use the Erlang methodology; however, because the arrival times are not exponential, the G/G/1 formula has to be used.

The given data yields the following parameters: λ = 4/hr, μ = 5/hr, Cₐ² = 4, and Cₛ² = 0.25.

Compute the performances of the system.

---

## Slide n.85 → Title: Solution

**Content:**
Utilization u = 0.8

Arrival process has more variability and the processing times are less variable with respect to the exponentially distributed system.

$$CT_q(G/G/1) \approx \left(\frac{C_a^2+C_s^2}{2}\right)\left(\frac{u}{1-u}\right)E[T_s] = \left(\frac{4+0.25}{2}\right)\left(\frac{0.8}{0.2}\right)0.2 = 1.7 \text{ hr}$$

This cycle time is over twice as large as the exponentially distributed system result; thus, the variability associated with non-exponential distributions can have a significant impact on the expected cycle time.

---

## Slide n.86 → Title: Solution

**Content:**
Other performance measures:

- WIPq = λ · CTq = **6.8 jobs**
- CTs = CTq + E[Ts] = **1.9 hrs**
- WIPs = CTs · TH = **7.6 jobs**

---

## Slide n.87 → Title: Exercise

**Content:**
Consider a WS with the following parameters:
- λ = 2.875 jobs/hr = 0.0479 jobs/min
- Cₐ = 1 (exponential arrival times distribution)
- E[Ts] = 20 min = 0.33 h
- Cₛ = 2.5 (not exponential process times distribution)
- u = 0.9583

Compute the WS performance measures.

---

## Slide n.88 → Title: Solution

**Content:**
$$CT_q(G/G/1) = \left(\frac{1+6.25}{2}\right)\left(\frac{0.9583}{1-0.9583}\right) \cdot 20 = 27.77 \text{ hrs}$$

- WIPq = λ · CTq = **80 jobs**
- CTs = CTq + E[Ts] = **28.1 hrs**
- WIPs = CTs · TH = **81 jobs**

---

## Slide n.89 → Title: Approximation for G/G/c systems

**Content:**
There are many generalizations of the G/G/1 approximations to account for multiple server systems in the literature.

Allen and Cunneen have one of the first commonly used approximation based on the Kingman diffusion approximation. Their approximation was later adjusted by Hall to be a simple extension of M/M/c:

$$CT_q(G/G/c) \approx \left(\frac{C_a^2+C_s^2}{2}\right)CT_q(M/M/c)$$

---

## Slide n.90 → Title: Approximation for G/G/c systems

**Content:**
Recall the M/M/c formula:

$$CT_q(M/M/c) = \left(\frac{u^{\sqrt{2c+2}-2}}{c}\right)CT_q(M/M/1)$$

Thus, the Kingman diffusion approximation extended for a multiserver system is:

$$\boxed{CT_q(G/G/c) \approx \left(\frac{C_a^2+C_s^2}{2}\right)\left(\frac{u^{\sqrt{2(c+1)}-1}}{c(1-u)}\right)E[T_s]}$$

**Image reference:** `images03/image90.jpg`

**Image description:** Slide showing the M/M/c formula for CTq (recalled from earlier) and below it the complete Kingman approximation for G/G/c in a highlighted box, combining the variability term (Cₐ²+Cₛ²)/2 with the multiserver utilization term u^(√(2c+2)−1) / [c(1−u)] and E[Ts].

---

## Slide n.91 → Title: Example

**Content:**
Consider again the system (λ = 4/hr, Cₐ² = 4, Cₛ² = 0.25, E[Ts] = 0.2 hr) except for a two-server system and with a mean service time of 24 minutes.

Thus, server utilization stays the same (namely, u = 0.8) and the squared coefficients of variation are still given as Cₐ² = 4 and Cₛ² = 0.25.

Then the expected system cycle time using the approximation is:

$$CT_q(G/G/2) \approx \left(\frac{4+0.25}{2}\right)\left(\frac{(0.8)^{\sqrt{6}-1}}{2(1-0.8)}\right)0.4 = 1.54 \text{ hr}$$

**Image reference:** `images03/image91.jpg`

**Image description:** Slide showing the G/G/2 approximation applied numerically: (4+0.25)/2 = 2.125 for the variability term, (0.8)^(√6−1) / [2×0.2] for the utilization-multiserver term, times 0.4 (=E[Ts] in hours for 24 min service), giving CTq ≈ 1.54 hr.
