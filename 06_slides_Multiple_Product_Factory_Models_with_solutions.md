# Slide 1 — Analysis and Management of Production System

## Lesson 6: Multiple Product Factory Models

Prof. Giulia Bruno

Department of Management and Production Engineering

giulia.bruno@polito.it

# Slide 2 — Introduction

- Most manufacturing facilities are setup to produce more than a single product
  - Even in the case of single product facilities, if the product visits a workstation more than once with different processing times at each visit, then the workstation sees the equivalent of multiple products
- Such revisiting production schemes are called re-entrant flow systems
- Modeling multiple product facilities is not significantly more difficult than modeling single product systems

# Slide 3 — Flow conservation

- Job flow needs to be maintained by product type
  - The number of visits to each workstation by product class is needed
- Different products can have different probabilistic flows through the production facility as well as different processing time characteristics
  - The number of visits to each workstation by product needs to be developed
- This analysis requires the solution of a network flow system of equations by product
- The processing time is assumed to follow the same distribution for each product on each visit to a given workstation

# Slide 4 — Product flow rates

- To compute the workload on the workstation, the number of visits to the workstation by each product is computed first
- It is necessary to distinguish between products visiting the same workstation
  - $\lambda_{i,k}$ = arrival rate of product type $i$ to workstation $k$
  - $\lambda_i$ = vector giving the total arrival rates of product type $i$ into each station
  - $\gamma_{i,k}$ = external arrival rate of product $i$ into workstation $k$
  - $p^{i}_{j,k}$ = probability that an individual item of product $i$ leaving workstation $j$ goes to workstation $k$
  - $P^i$ = matrix of these probabilities for product $i$

# Slide 5 — Product flow rates

- Consider a factory of $n$ workstations where product type $i$ follows the switching rule defined by routing matrix $P^i$ and assume that the sum of at least one row of $P^i$ is strictly less than one (i.e., jobs exit the network from at least one workstation)
- Let $\gamma^{i} = (\gamma_{i,1}, \ldots, \gamma_{i,n})$ denote a vector consisting of the mean arrival rate of type $i$ jobs from an external source to the workstation
- Let $\lambda^{i} = (\lambda_{i,1}, \ldots, \lambda_{i,n})$ be the (unknown) vector denoting mean arrival rate of all type $i$ jobs to the workstations
- The vector $\lambda^{i}$ is given by:

$$
\lambda^{i} = \left(I - (P^{i})^{T}\right)^{-1} \gamma^{i}
$$

where $I$ is an $n \times n$ identity matrix and $(P^{i})^{T}$ is the transpose of $P^{i}$

# Slide 6 — Product flow rates

- The total arrival rate of jobs to workstation $k$ is given by the sum of the different product types:

$$
\lambda_{k} = \sum_{i = 1}^{m} \lambda_{i, k}
$$

where $m$ is the total number of product types within the factory

# Slide 7 — Example

- Consider a four-workstation facility that processes two products, with each product arriving to the first workstation according to individual Poisson arrival streams, each at a rate of 5 per hour
- Product 1 uses only the first three workstations with the routing structure displayed in the first figure
- Product 2 uses all four workstations with the routing structure displayed in the second figure

![Routing structures of the two products: Product 1 (uses Workstations 1–3 only) and Product 2 (uses all four workstations), each with its own probabilistic routing.](images/image07.jpg)

# Slide 8 — Example

- To determine the mean arrival rate to each workstation of Type 1 and Type 2 jobs is simply to repeat the steps of previous examples

$$
\boldsymbol{\lambda}^{1} = (5.690,\ 4.267,\ 5.263,\ 0)
$$

$$
\boldsymbol{\lambda}^{2} = (6.250,\ 6.667,\ 5.833,\ 12.5)
$$

- The total rate into each workstation is the sum of the individual product inflows

$$
\boldsymbol{\lambda} = (11.940,\ 10.934,\ 11.096,\ 12.5)
$$

# Slide 9 — Workstation workload

- Once the workstation arrival rates by product type have been determined, the workload for each workstation can be computed
- The workload is the total amount of work required by a workstation per unit of time
  - Sum of arrival rate for each product type multiplied by its associated mean processing time

$$
W L_{k} = \sum_{i = 1}^{m} \lambda_{i, k}\, \mathrm{E}[T_{s}(i, k)]
$$

where $m$ is the total number of product types within the factory

# Slide 10 — Workstation workload

- Utilization factor given by

$$
u_{k} = W L_{k} / c_{k}
$$

where $c_{k}$ is the number of identical processors available at workstation $k$

# Slide 11 — Example

- Return to the previous example and assume that there is one machine at each workstation and that the processing time data for the two products are:

![Table of processing-time data for the two products across the four workstations: for each workstation k, the mean service time and squared coefficient of variation of Product 1 (E[Ts(1,k)], C²s(1,k)) and of Product 2 (E[Ts(2,k)], C²s(2,k)).](images/image11.jpg)

| Workstation $k$ | $E[T_s(1,k)]$ | $C_s^2(1,k)$ | $E[T_s(2,k)]$ | $C_s^2(2,k)$ |
|:---:|:---:|:---:|:---:|:---:|
| 1 | 1/14 hr | 0.8 | 1/15 hr | 1.33 |
| 2 | 1/10 hr | 1.2 | 1/18 hr | 2.00 |
| 3 | 1/15 hr | 1.5 | 1/12 hr | 1.50 |
| 4 | – | – | 0.06 hr | 0.75 |

# Slide 12 — Example

- Since there is one machine per workstation, the workload and utilization factors are the same at each workstation so that

$$
u = (0.8231,\ 0.7971,\ 0.8369,\ 0.75)
$$

- With utilization factors all less than 1.0, the factory can achieve steady-state and further analysis is possible

# Slide 13 — Service time characteristics

- For workstation $k$ the service time will be the random variable $T_{s}(i,k)$, whenever Product $i$ is being processed
- The service time for an arbitrary job is the random variable $T_{s}(k)$
- In the long-run, the probability that a given machine at Workstation $k$ will be processing a Type $i$ job is $\lambda_{i,k}/\lambda_{k}$
- $T_{s}(k)$ is a mixture of random variables

$$
T_{s}(k) = \left\{ \begin{array}{l l} T_{s}(1, k) & \text{with probability } \dfrac{\lambda_{1,k}}{\lambda_{k}} \\ \quad\vdots \\ T_{s}(m, k) & \text{with probability } \dfrac{\lambda_{m,k}}{\lambda_{k}} \end{array} \right.
$$

where $m$ is the number of products within the factory

# Slide 14 — Service time characteristics

- For the property of the mixture of random variables
  - Mean for the service time at workstation $k$:

$$
E[T_{s}(k)] = \sum_{i = 1}^{m} \frac{\lambda_{i,k}}{\lambda_{k}} E[T_{s}(i, k)] = W L_{k} / \lambda_{k}
$$

  - Second moment:

$$
E[T_{s}(k)^{2}] = \sum_{i = 1}^{m} \frac{\lambda_{i,k}}{\lambda_{k}} E[T_{s}(i, k)]^{2} \left(1 + C_{s}^{2}(i, k)\right)
$$

# Slide 15 — Service time characteristics

- Since $E[X^{2}] = E[X]^{2}(1 + C^{2}[X])$, then

$$
C^{2}[X] = E[X^{2}] / E[X]^{2} - 1
$$

- Coefficient of variation for the service time at workstation $k$:

$$
C_{s}^{2}(k) = \frac{\sum_{i = 1}^{m} \left(\frac{\lambda_{i,k}}{\lambda_{k}}\right) E[T_{s}(i, k)]^{2} \left(1 + C_{s}^{2}(i, k)\right)}{\left(\sum_{i = 1}^{m} \left(\frac{\lambda_{i,k}}{\lambda_{k}}\right) E[T_{s}(i, k)]\right)^{2}} - 1
$$

# Slide 16 — Example

- Using the arrival rate and the service time data, the service time for the first workstation is:

$$
E[T_{s}(1)] = \left(\frac{5.690}{11.94}\right) \frac{1}{14} + \left(\frac{6.250}{11.94}\right) \frac{1}{15} = 0.0689\ \mathrm{hr}
$$

- The squared coefficient of variation is:

$$
C_{s}^{2}(1) = \frac{\left(\frac{5.690}{11.94}\right) \left(\frac{1}{14}\right)^{2} (1 + 0.8) + \left(\frac{6.250}{11.94}\right) \left(\frac{1}{15}\right)^{2} (1 + 1.33)}{(0.0689)^{2}} - 1 = 1.0616
$$

# Slide 17 — Example

- Service time parameters for all the workstations:

![Summary table of the composite service-time parameters for all four workstations: composite mean service time E[Ts(k)] and composite squared coefficient of variation C²s(k).](images/image17.jpg)

# Slide 18 — Workstation performance measures

- The multiple product facility problem is now reduced to a problem similar to the single product analysis, since the workstation composite service time data are now known
- Consider a factory of $n$ workstations with $m$ different job types
- Assume that the total arrival rate of job type $i$ to workstation $k$ is given by $\lambda_{i,k}$, and the probability that a job of type $i$ leaving workstation $j$ will be routed to workstation $k$ is given by $p^{i}_{j,k}$
- The composite routing matrix, $P = (p_{jk})$, gives the switching probabilities of an arbitrary job and is determined by:

$$
p_{jk} = \frac{\sum_{i = 1}^{m} \lambda_{ij}\, p_{jk}^{i}}{\lambda_{j}} \quad \mathrm{for}\ j, k = 1, \ldots, n
$$

# Slide 19 — Example

- We now complete the analysis of the factory
- The matrix of probabilities is obtained
  - For example, the probability of going from Workstation 2 to Workstation 1 is determined as:

$$
p_{21} = \frac{\lambda_{12}\, p_{21}^{1} + \lambda_{22}\, p_{21}^{2}}{\lambda_{2}} = \frac{4.267 (0.1) + 6.667 (0)}{10.934} = 0.039
$$

  - Continuing with the other workstations

$$
P = \left[ \begin{array}{c c c c} 0 & 0.706 & 0.294 & 0 \\ 0.039 & 0 & 0.351 & 0.610 \\ 0.024 & 0 & 0 & 0.526 \\ 0.100 & 0.200 & 0.300 & 0 \end{array} \right]
$$

# Slide 20 — Example

- The analysis required to obtain the mean waiting times in the workstations is the same procedure as for individual product systems, once the composite product data and transition probability matrix $P$ have been developed
- The squared coefficient of variation for the arrival streams into each workstation is again obtained by solving the $C_a^2$ system of equations

$$
C_{a}^{2}(1) = 0.00051\, C_{a}^{2}(2) + 0.00016\, C_{a}^{2}(3) + 0.00458\, C_{a}^{2}(4) + 0.9943
$$

$$
C_{a}^{2}(2) = 0.17554\, C_{a}^{2}(1) + 0.02001\, C_{a}^{2}(4) + 0.8205
$$

$$
C_{a}^{2}(3) = 0.03\, C_{a}^{2}(1) + 0.04427\, C_{a}^{2}(2) + 0.04436\, C_{a}^{2}(4) + 0.9235
$$

$$
C_{a}^{2}(4) = 0.11868\, C_{a}^{2}(2) + 0.07358\, C_{a}^{2}(3) + 1.0396
$$

- The solution to this system is

$$
\mathbf{c}_{a}^{2} = (1.0007,\ 1.0209,\ 1.0537,\ 1.2383)
$$

# Slide 21 — Workstation performance measures

- As long as there is no priority being given to specific job types, all jobs experience the same queue; therefore, the mean cycle time within workstation $k$ by job type $i$ is given as:

$$
C T_{s}(i, k) = C T_{q}(k) + E[T_{s}(i, k)]
$$

# Slide 22 — Example

- The cycle time by workstation is given as the composite time for all products visiting that workstation

![Table of the composite cycle-time performance measures per workstation (mean queue waiting time CTq(k), mean cycle time and WIP).](images/image22.jpg)

- The total facility performance measures are for the total work in the facility and are not distinguishable by product type
  - The total system work-in-process is the sum of the workstation WIP's and equals 19.238
  - The total inflow and, hence, throughput for the system is 10/hr
  - Thus, the average cycle time in the system for all items by Little's Law is 19.238/10 = 1.9238 hours

# Slide 23 — Mean time spent within the factory

- Consider a factory of $n$ workstations with $m$ different job types
- Assume that the external arrival rate of jobs of type $i$ to workstation $k$ is given by $\gamma_{i,k}$, and the total arrival rate of Job Type $i$ to workstation $k$ is given by $\lambda_{i,k}$
- Furthermore assume that the mean time spent waiting for processing in workstation $k$ by an arbitrary job (namely, $C T_{q}(k)$) has been determined
- The mean time spent within the factory by a type $i$ job is given by:

$$
C T_{s}^{i} = \frac{\sum_{k = 1}^{n} \lambda_{ik} \left(C T_{q}(k) + E[T_{s}(i, k)]\right)}{\sum_{j = 1}^{n} \gamma_{ij}} \quad \mathrm{for}\ i = 1, \ldots, m
$$

# Slide 24 — Example

- System mean cycle times by individual product type
- For this example these computations are

$$
\begin{array}{l} C T^{1} = [\, 5.690 (0.3307 + 0.0714) + 4.2674 (0.3870 + 0.1) \\ \qquad + 5.2632 (0.5015 + 0.0667) \,] / 5 = 1.4714\ \mathrm{hr} \end{array}
$$

$$
\begin{array}{l} C T^{2} = [\, 6.25 (0.3307 + 0.0667) + 6.6667 (0.3870 + 0.0556) \\ \qquad + 5.8333 (0.5015 + 0.0833) + 12.5 (0.1828 + 0.06) \,] / 5 = 2.3763\ \mathrm{hr} \end{array}
$$

- These two products are produced in equal quantities, so the average cycle time for the factory is the average of these two individual product cycle times, or 1.9238 hours

# Slide 25 — Example

- To demonstrate that this modeling approach is adequate for most decision making situations, these analytical results are compared with simulation results
- All the critical parameters are close enough for the analytical model to be a usable tool for decision purposes

![Comparison table between the analytical model and the simulation (utilization factors, WIP, cycle times), showing values close enough to validate the analytical approach.](images/image25.jpg)

# Slide 26 — Exercise 1

- A factory is composed by three workstations in series, and produces two types of products
- The first two workstations have the same processing time for both types of product, both exponentially distributed

$$
E[T_s(1,1)] = E[T_s(2,1)] = 0.20\ \mathrm{h}
$$

$$
E[T_s(1,2)] = E[T_s(2,2)] = 0.15\ \mathrm{h}
$$

- The third workstation has two different processing times, $E[T_s(1,3)] = 0.14$ h and $E[T_s(2,3)] = 0.25$ h, both exponentially distributed
- The inter-arrival times of both product types are exponentially distributed: type 1 with average rate of 3, and type 2 with average rate of 1
- Find the system work in process and cycle time

# Slide 27 — Solution

![Three-workstation series diagram with the arrival rates (type 1 = 3 j/h, type 2 = 1 j/h) and the per-station service-time data: WS1 E[Ts]=0.20 h, WS2 E[Ts]=0.15 h, WS3 E[Ts(1,3)]=0.14 h / E[Ts(2,3)]=0.25 h, all with c²s=1.](images/image27.jpg)

Arrival rates per workstation:

$$
\lambda_{1,1} = 3\ \mathrm{j/h}, \quad \lambda_{2,1} = 1\ \mathrm{j/h}
$$

$$
\lambda_{1,2} = 3\ \mathrm{j/h}, \quad \lambda_{2,2} = 1\ \mathrm{j/h}
$$

$$
\lambda_{1,3} = 3\ \mathrm{j/h}, \quad \lambda_{2,3} = 1\ \mathrm{j/h}
$$

$$
\lambda_{1} = 4\ \mathrm{j/h}, \quad \lambda_{2} = 4\ \mathrm{j/h}, \quad \lambda_{3} = 4\ \mathrm{j/h}
$$

Since there is one machine per workstation, the workload equals the utilization factor:

$$
W L_1 = u_1 = \lambda \cdot E[T_s(1)] = 4 \cdot 0.20 = 0.8
$$

$$
W L_2 = u_2 = \lambda \cdot E[T_s(2)] = 4 \cdot 0.15 = 0.6
$$

$$
W L_3 = u_3 = \lambda_{1,3}\, E[T_s(1,3)] + \lambda_{2,3}\, E[T_s(2,3)] = 3 \cdot 0.14 + 1 \cdot 0.25 = 0.67
$$

Composite service time and SCV at WS3:

$$
E[T_s(3)] = \tfrac{3}{4} \cdot 0.14 + \tfrac{1}{4} \cdot 0.25 = 0.1675\ \mathrm{h}
$$

$$
C_s^2(3) = \frac{\tfrac{3}{4} \cdot 0.14^{2} (1+1) + \tfrac{1}{4} \cdot 0.25^{2} (1+1)}{0.1675^{2}} - 1 = 1.16
$$

$$
C_a^2(1) = C_a^2(2) = C_a^2(3) = \tfrac{3}{4} \cdot 1 + \tfrac{1}{4} \cdot 1 = 1
$$

# Slide 28 — Solution

![Series diagram labelled with the queue model of each station: WS1 → M/M/1, WS2 → M/M/1, WS3 → M/G/1 (two mixed service-time distributions).](images/image28.jpg)

$$
C T(1) = \frac{u_1}{1-u_1} E[T_s(1)] + E[T_s(1)] = \frac{0.8}{0.2} \cdot 0.2 + 0.2 = 1\ \mathrm{h}
$$

$$
W I P(1) = T H \cdot C T(1) = 4 \cdot 1 = 4\ \mathrm{j}
$$

$$
C T(2) = \frac{u_2}{1-u_2} E[T_s(2)] + E[T_s(2)] = \frac{0.6}{0.4} \cdot 0.15 + 0.15 = 0.375\ \mathrm{h}
$$

$$
W I P(2) = T H \cdot C T(2) = 4 \cdot 0.375 = 1.5\ \mathrm{j}
$$

$$
C T(3) = \frac{C_a^2(3) + C_s^2(3)}{2} \cdot \frac{u_3}{1-u_3} E[T_s(3)] + E[T_s(3)] = \frac{1 + 1.16}{2} \cdot \frac{0.67}{0.33} \cdot 0.1675 + 0.1675 = 0.535\ \mathrm{h}
$$

$$
W I P(3) = T H \cdot C T(3) = 4 \cdot 0.535 = 2.14\ \mathrm{j}
$$

$$
C T = 1 + 0.375 + 0.535 = 1.91\ \mathrm{h}
$$

$$
W I P = 4 + 1.5 + 2.14 = 7.64\ \mathrm{j}
$$

# Slide 29 — Solution

![Series diagram used to compute the cycle time by individual product type, combining the queue waiting time at each station with the product-specific processing times.](images/image29.jpg)

Cycle time by product type (using $C T_q(1)=0.8$, $C T_q(2)=0.225$, $C T_q(3)=0.3675$):

$$
C T^{1} = (0.8 + 0.2) + (0.225 + 0.15) + (0.3675 + 0.14) = 1.88\ \mathrm{h}
$$

$$
C T^{2} = (0.8 + 0.2) + (0.225 + 0.15) + (0.3675 + 0.25) = 1.99\ \mathrm{h}
$$

$$
C T = \tfrac{3}{4}\, C T^{1} + \tfrac{1}{4}\, C T^{2} = 1.91\ \mathrm{h}
$$

# Slide 30 — Solution

Comparison with the simulation

![Simulation dashboard (FlexSim-style): model with two sources feeding three processors in series and statistics panel. Processor utilization 80.12% / 60.17% / 66.91%; average content (WIP) Queue1 3.21, Processor1 0.80, Queue2 0.90, Processor2 0.60, Queue3 1.46, Processor3 0.67; average staytime Queue1 0.80, Processor1 0.20, Queue2 0.22, Processor2 0.15, Queue3 0.36, Processor3 0.17; composite average staytime 1.91; staytime by type: Type 1 = 1.88, Type 2 = 1.99. The simulation closely matches the analytical results.](images/image30.jpg)

# Slide 31 — Exercise 2

- A facility is composed by 3 workstations and produces 2 types of products.
- The first product type is processed by WS1 and WS3. Processing times are exponentially distributed, and the average values are 0.3 h and 0.1 h, respectively. In 10% of the cases, the product needs to be reworked by WS3.
- The second product type is processed by WS2 and WS3. Processing times are exponentially distributed, and the average values are 0.4 h and 0.2 h, respectively.
- The inter-arrival times of product types are exponentially distributed: type 1 with average rate of 2 j/h, and type 2 with average rate of 1 j/h.
- Find the system performance measures.

# Slide 32 — System diagram

![Network topology of the facility: Type 1 (2 j/h) enters WS1 (E[Ts]=0.3 h, c²s=1) then WS3; Type 2 (1 j/h) enters WS2 (E[Ts]=0.4 h, c²s=1) then WS3; WS3 has two service times (0.1 h and 0.2 h, c²s=1) and a rework loop of probability 0.1 on Type 1.](images/image32.jpg)

# Slide 33 — WS1 analysis

![Sub-diagram of Workstation 1: Type 1 stream entering at 2 j/h with E[Ts]=0.3 h, c²s=1, modelled as an M/M/1 station.](images/image33.jpg)

$$
u = \lambda \cdot E[T s] = 2 \cdot 0.3 = 0.6
$$

$$
C T = \left(\frac{c_{a}^{2} + c_{s}^{2}}{2}\right) \left(\frac{u}{1 - u}\right) \cdot E[T s] + E[T s] = \left(\frac{1 + 1}{2}\right) \left(\frac{0.6}{1 - 0.6}\right) \cdot 0.3 + 0.3 = 0.75\ \mathrm{h}
$$

$$
W I P = C T \cdot \lambda = 0.75 \cdot 2 = 1.5\ \mathrm{jobs}
$$

$$
c_{d}^{2} = 1
$$

# Slide 34 — WS2 analysis

![Sub-diagram of Workstation 2 (Type 2 at 1 j/h, E[Ts]=0.4 h, c²s=1, M/M/1) and its departure stream feeding Workstation 3.](images/image34.jpg)

$$
u = \lambda \cdot E[T s] = 1 \cdot 0.4 = 0.4
$$

$$
C T = \left(\frac{c_{a}^{2} + c_{s}^{2}}{2}\right) \left(\frac{u}{1 - u}\right) \cdot E[T s] + E[T s] = \left(\frac{1 + 1}{2}\right) \left(\frac{0.4}{1 - 0.4}\right) \cdot 0.4 + 0.4 = 0.67\ \mathrm{h}
$$

$$
W I P = C T \cdot \lambda = 0.67 \cdot 1 = 0.67\ \mathrm{jobs}
$$

$$
c_{d}^{2} = 1
$$

# Slide 35 — WS3 analysis

![Sub-diagram of Workstation 3 (receives the WS1 and WS2 departures plus the rework loop of probability 0.1; processes Type 1 at 0.1 h and Type 2 at 0.2 h, M/G/1) together with the routing matrix P of the facility.](images/image35.jpg)

$$
\lambda_{3} = \lambda_{1} + \lambda_{2} + 0.1 \lambda_{1} = 3.2\ \frac{\mathrm{jobs}}{\mathrm{h}}
$$

Routing matrix $P$:

$$
W L = \lambda_{1} E[T s 1] + \lambda_{2} E[T s 2] + 0.1 \lambda_{1} E[T s 1] = 2 \cdot 0.1 + 1 \cdot 0.2 + 0.2 \cdot 0.1 = 0.42
$$

$$
u = \frac{W L}{c} = \frac{0.42}{1} = 0.42
$$

$$
E[T s] = \frac{W L}{\lambda} = \frac{0.42}{3.2} = 0.13\ \mathrm{h}
$$

$$
c_{s}^{2} = \frac{\sum \frac{\lambda_{i}}{\lambda} \cdot E[T s_{i}]^{2} \cdot (1 + c_{s i}^{2})}{\left(\sum \frac{\lambda_{i}}{\lambda} \cdot E[T s_{i}]\right)^{2}} - 1 = \frac{\frac{2.2}{3.2} \cdot 0.1^{2} \cdot (1 + 1) + \frac{1}{3.2} \cdot 0.2^{2} \cdot (1 + 1)}{\left(\frac{2.2}{3.2} \cdot 0.1 + \frac{1}{3.2} \cdot 0.2\right)^{2}} - 1 = 1.25
$$

# Slide 36 — WS3 analysis

$$
\begin{array}{l} c_{a 3}^{2} = \dfrac{\lambda_{1}}{\lambda_{3}} \cdot c_{d 1}^{2} + \dfrac{\lambda_{2}}{\lambda_{3}} \cdot c_{d 2}^{2} + \dfrac{0.1 \lambda_{1}}{\lambda_{3}} \cdot \left(p_{33} \cdot c_{d 3}^{2} + 1 - p_{33}\right) = \\[2mm] = \dfrac{\lambda_{1}}{\lambda_{3}} \cdot 1 + \dfrac{\lambda_{2}}{\lambda_{3}} \cdot 1 + \dfrac{0.1 \lambda_{1}}{\lambda_{3}} \cdot \left(\dfrac{0.1 \lambda_{1}}{\lambda_{3}} \left(\left(1 - u_{3}^{2}\right) \cdot c_{a 3}^{2} + u_{3}^{2} \cdot c_{s 3}^{2}\right) + 1 - \dfrac{0.1 \lambda_{1}}{\lambda_{3}}\right) = \\[2mm] = \dfrac{2}{3.2} \cdot 1 + \dfrac{1}{3.2} \cdot 1 + 0.0625 \cdot \left(0.0625 \cdot \left(\left(1 - 0.42^{2}\right) \cdot c_{a 3}^{2} + 0.42^{2} \cdot 1.25\right) + 1 - 0.0625\right) = \\[2mm] = 0.625 + 0.3125 + 0.0032 \cdot c_{a 3}^{2} + 0.0009 + 0.0625 - 0.0039 = 0.997 + 0.0032 \cdot c_{a 3}^{2} \end{array}
$$

$$
c_{a 3}^{2} = 1.0002
$$

# Slide 37 — WS3 analysis

$$
C T = \left(\frac{c_{a}^{2} + c_{s}^{2}}{2}\right) \left(\frac{u}{1 - u}\right) \cdot E[T s] + E[T s] = \left(\frac{1 + 1.25}{2}\right) \left(\frac{0.42}{1 - 0.42}\right) \cdot 0.13 + 0.13 = 0.24\ \mathrm{h}
$$

$$
W I P = C T \cdot \lambda = 0.24 \cdot 3.2 = 0.76\ \mathrm{jobs}
$$

# Slide 38 — System performance measures

$$
W I P = \sum W I P_{i} = 1.5 + 0.67 + 0.76 = 2.93\ \mathrm{jobs}
$$

$$
C T = \frac{W I P}{\lambda} = \frac{2.93}{3} = 0.977\ \mathrm{h}
$$

# Slide 39 — Cellular manufacturing

- Group technology is the analysis of processing operations with the goal of determining the similarity of the processing functions and, hence, the grouping of the associated parts for production purposes
  - Establish sub-factories dedicated to the production of a subset of the total number of part types produced by the factory, where the part types have been grouped by common characteristics
- Thus, the machines of the factory are grouped into cells of machines needed to produce the job type family assigned to that sub-factory
- The concept of organizing the factory into sub-factories with the capability to produce a technology group is called cellular manufacturing

# Slide 40 — Types of layout

- Best layout for combinations of product quantity and variety
- Initial step in identifying the possible facility layout configurations
- Many other parameters are considered, such as the relationships between the workstations, problems in their proximity, etc.

![Product quantity vs. product variety chart (Hayes–Wheelwright product–process matrix) indicating the most suitable layout for each volume/variety combination: fixed-position, process/functional, cellular/group and product/line layout.](images/image40.jpg)

# Slide 41 — Types of layout

- Fixed position layout

![Illustrations of the fixed position layout (the product stays still and resources are brought to it) and of the process/functional layout (machines grouped by function into departments).](images/image41.jpg)

- Process/Functional layout

# Slide 42 — Types of layout

- Cellular/Group layout

![Illustrations of the cellular/group layout (machines grouped into cells dedicated to part families) and of the product/line layout (machines in sequence along a line).](images/image42.jpg)

- Product/Line layout

# Slide 43 — Functional layout vs Cellular layout

- Functional layout: traditional plant organized according to the function of the machines
  - Chaotic movement of the pieces in the plant

![Functional layout (machines of the same type grouped together, with crossing/tangled material flows) versus cellular layout (machines grouped into dedicated cells, with short and orderly flows).](images/image43.jpg)

- Cellular layout: plant organized by processing cells
  - Pieces divided into families
  - Simplification of planning and scheduling

# Slide 44 — Cellular manufacturing

## Advantages

- More efficient processing by specializing in a smaller set of parts with as similar as possible processing operations (reduced setup times between part types due to their production similarities and from the learning-curve effects of part specialization)
- Reduced WIP in each sub-factory, since parts only encounter other parts from the same technology group, as well as due to a reduction in the service time squared coefficient of variation ($C_s^2$)
- Reduced material handling requirements, since the distances the jobs must travel between machines within a cell are usually much smaller than the length of the routes needed within a traditional setting
- Material handling and facility layout issues are not addressed

# Slide 45 — Cellular manufacturing

## Disadvantages

- No economy of scale with respect to the total number of machines needed to produce all technology groups
- When a machine goes down there is a greater disruptive effect, because there are fewer machines available with which to continue processing
- Utilization of machines is not balanced (some groups might have too high a utilization factor and others too low)
- The standard production organization is to have one large production facility with similar machines/operations located together in workstations
  - Modeling paradigm followed up to this point

# Slide 46 — Example: traditional vs. cellular factory

- Consider a manufacturing facility with 4 products and 5 machine types
- Machine usage by job type

![Machine-usage-by-job-type matrix (5 machine types × 4 products) and the table of mean arrival rate, visiting sequence (4 steps) and mean processing time at each step for each job type.](images/image46.jpg)

- Each job type requires 4 processing steps
- Mean arrival rate for each job type, sequence in which the workstations must be visited, and mean processing time at each step

# Slide 47 — Example: traditional vs. cellular factory

- Arrival processes exponentially distributed ($C_a^2 = 1$)
  - Total average rate of 0.34 j/h
- Processing times follow Erlang-2 distributions ($C_s^2 = 1/2$)
- The number of machines at each workstation are 2, 1, 3, 1, and 1, respectively
- Compare the performances of the traditional model and the cellular model

# Slide 48 — Traditional factory model

![Network diagram of the traditional 5-workstation model (with the external arrivals γ1=0.064, γ2=0.096, γ3=0.08, γ4=0.1 and the routing of the four job types) and the handwritten routing matrix P.](images/image48.jpg)

Handwritten working for Workstation 1:

$$
\lambda_{1} = \gamma_{1} + \gamma_{1} + \gamma_{2} + \gamma_{2} = 0.32
$$

$$
W L_{1} = 0.064 \cdot 6 + 0.064 \cdot 6 + 0.096 \cdot 5 + 0.096 \cdot 4 = 1.632
$$

$$
u_{1} = \frac{W L_{1}}{2} = 0.816
$$

$$
E[T_{s}(1)] = \frac{W L_{1}}{\lambda_{1}} = \frac{1.632}{0.32} = 5.1\ \mathrm{h}
$$

$$
C_{s}^{2}(1) = \frac{\sum_{i} \frac{\lambda_{i,1}}{\lambda_{i}} \left(C[T_{s}(i,1)]^{2} \cdot (1 + C_{s}^{2}(i,1))\right)}{E[T_{s}(1)]^{2}} - 1 = 0.54
$$

# Slide 49 — Traditional factory model

- Workload computation for each workstation
- Workstation 1 is visited twice by Job Type 1 (6 hours processing on visit 1 and 6 hours processing on visit 2) and twice by Job Type 2 (5 hours processing on visit 1 and 4 hours processing on visit 2)
- The arrival rate is 0.064 jobs/hour for Type 1 and 0.096 jobs/hour for Type 2
- Hence the workload of Workstation 1 is

$$
\mathrm{W L}_{1} = (6 \cdot 0.064 + 6 \cdot 0.064) + (5 \cdot 0.096 + 4 \cdot 0.096) = 1.632
$$

- The utilization factor for Workstation 1, $u_1$, is the workload divided by the number of machines at the workstation

$$
\mathrm{u}_{1} = 1.632 / 2 = 0.816
$$

# Slide 50 — Traditional factory model

- A similar analysis for the other four workstations yields these results

![Results table for the five workstations of the traditional model: workload WL and utilization factor u for each station.](images/image50.jpg)

# Slide 51 — Traditional factory model

- The expected processing time for Workstation 1 is a function of the three distinct processing times and the relative frequencies of these visits
  - Job Type 1 uses the machine twice but has the same processing time for each visit
- For Workstation 1, the total arrival rate of jobs is 0.32 per hour (two inflows of Job Type 1 at a rate of 0.064 per hour and two inflows of Job Type 2 at a rate of 0.096 per hour)
- Thus, the mean processing time and SCV are computed as

$$
\begin{array}{l} E\left[S_{1}\right] = \left(\frac{0.064}{0.32}\right) 6 + \left(\frac{0.064}{0.32}\right) 6 + \left(\frac{0.096}{0.32}\right) 5 + \left(\frac{0.096}{0.32}\right) 4 = 5.100\ \mathrm{hr} \\[2mm] E\left[S_{1}^{2}\right] = 2 \left(\frac{0.064}{0.32}\right) 6^{2} (1 + 1/2) + \left(\frac{0.096}{0.32}\right) 5^{2} (1 + 1/2) + \left(\frac{0.096}{0.32}\right) 4^{2} (1 + 1/2) = 40.05\ \mathrm{hr}^{2} \\[2mm] C_{s}^{2}(1) = \frac{E\left[S_{1}^{2}\right] - E\left[S_{1}\right]^{2}}{E\left[S_{1}\right]^{2}} = \frac{40.05 - 26.01}{26.01} = 0.540 \end{array}
$$

# Slide 52 — Traditional factory model

- A similar analysis for the other four workstations yields these results

![Results table for the five workstations: composite mean processing time E[S] and squared coefficient of variation C²s for each station.](images/image52.jpg)

# Slide 53 — Traditional factory model

- Definition of the routing matrix to compute the SCV of arrivals in each workstation

$$
P = \left[ \begin{array}{c c c c c} 0 & \frac{0.064 + 0.096}{0.32} & 0 & 0 & 0 \\ \frac{0.064}{0.16} & 0 & \frac{0.096}{0.16} & 0 & 0 \\ \frac{0.064 + 0.096}{0.44} & 0 & 0 & \frac{0.1}{0.44} & \frac{0.08}{0.44} \\ 0 & 0 & \frac{0.08}{0.26} & 0 & \frac{0.1}{0.26} \\ 0 & 0 & \frac{0.1}{0.18} & \frac{0.08}{0.18} & 0 \end{array} \right] = \left[ \begin{array}{c c c c c} 0 & 0.5 & 0 & 0 & 0 \\ 0.4 & 0 & 0.6 & 0 & 0 \\ 0.3636 & 0 & 0 & 0.2273 & 0.1818 \\ 0 & 0 & 0.3077 & 0 & 0.3846 \\ 0 & 0 & 0.5556 & 0.4444 & 0 \end{array} \right]
$$

# Slide 54 — Traditional factory model

- Computation of SCV of arrivals in each workstation

$$
C_{a}^{2}(1) = 0.0203\, C_{a}^{2}(2) + 0.0346\, C_{a}^{2}(3) + 0.8856
$$

$$
C_{a}^{2}(2) = 0.1671\, C_{a}^{2}(1) + 0.7246
$$

$$
C_{a}^{2}(3) = 0.0332\, C_{a}^{2}(2) + 0.0219\, C_{a}^{2}(4) + 0.0372\, C_{a}^{2}(5) + 0.8581
$$

$$
C_{a}^{2}(4) = 0.0166\, C_{a}^{2}(3) + 0.0403\, C_{a}^{2}(5) + 0.9388
$$

$$
C_{a}^{2}(5) = 0.0154\, C_{a}^{2}(3) + 0.0837\, C_{a}^{2}(4) + 0.8354
$$

- System solution

$$
\mathbf{c}_{a}^{2} = (0.9361,\ 0.8810,\ 0.9437,\ 0.9921,\ 0.9329)
$$

# Slide 55 — Traditional factory model

- Performance for Workstation 1

$$
\begin{array}{l} C T(1) = \left(\frac{C_{a}^{2}(1) + C_{s}^{2}(1)}{2}\right) \left(\frac{u_{1}^{\sqrt{2(c+1)} - 1}}{2 \left(1 - u_{1}\right)}\right) E\left[T_{s}(1)\right] + E\left[T_{s}(1)\right] \\[2mm] = \left(\frac{0.936 + 0.540}{2}\right) \left(\frac{0.816^{1.449}}{0.368}\right) 5.100 + 5.100 = 12.72\ \mathrm{hr} \end{array}
$$

- By using Little's law, the WIP is $0.32 \cdot 12.714 = 4.068$ jobs

# Slide 56 — Traditional factory model

- Same analysis for the other workstations

![Results table for all workstations of the traditional model: cycle time CT and WIP per station.](images/image56.jpg)

- The total WIP is 25.67 jobs
- The total CT is 25.67/0.34 = 75.5 hours

# Slide 57 — Cellular factory model

![Machine-usage matrix re-arranged into two technology groups: Job Types 1 and 2 (Group 1, Cell 1) and Job Types 3 and 4 (Group 2, Cell 2); both groups require Machine 3.](images/image57.jpg)

- From the first table, it is easy to see that a two-group partitioning of the products is possible
  - Job Types 1 and 2 in Group 1, produced by Cell 1
  - Job Types 3 and 4 in Group 2, produced in Cell 2
- Both groups have Machine 3 requirements, with workloads by group of 1.280 and 1.420, respectively, for Groups 1 and 2
  - Since both of these cells require at least two machines of Type 3, an additional machine must be purchased to implement the disjoint cellular manufacturing approach

# Slide 58 — Cellular factory model

- Obtained performance measures by repeating the computations of the traditional factory model

![Performance table for the cellular factory: cycle time CT and WIP per workstation for the two cells, plus the total system WIP.](images/image58.jpg)

- These results seem better, but the comparison is not fair since an extra machine had to be purchased to establish the cellular organization
- To appropriately compare the two factory organizational schemes, the performance measures of the traditional factory layout are recalculated using an additional machine for Workstation 3
- The recalculation yields a total system WIP of 20.578 for the traditional factory, as compared to the total system WIP of 21.486 for the cellular factory

# Slide 59 — Cellular factory model

- One of the keys for cellular manufacturing is the reduction in processing times due to the similarities of jobs being processed on a machine
- For this example, we assume a 25% decrease in the processing time for Machine 3 for both technology groups
- The resulting performance measures for the cellular factory are

![Performance table for the cellular factory after the 25% processing-time reduction on Machine 3: updated cycle times and WIP per workstation, with the lower total system WIP.](images/image59.jpg)

- Total WIP = 19.633

# Slide 60 — Conclusion

- This example illustrates that a group technology / cellular manufacturing organization of the factory can yield a cycle time reduction when implemented in a logical fashion, only if there are resulting reductions in the setup and/or processing times
- The partitioning of the factory into several non-overlapping production cells is not the actual phenomenon from which the improvements in the performance measures are gained
  - The gains are mainly due to the improvements in production that can be associated with specialization: setup reductions, learning curve effects (reduced processing times), processing simplifications, and improved quality due to specialization
- In addition, the material handling / part transportation aspects of the factory may also be more specialized, and certainly less travel distance will be realized in a cellular organization
