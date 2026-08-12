Type: slides
Chapter: 05
Topic: multiple-stage factory models – flow variability – serial systems – nonserial network models
Priority: 1
Description: slide ufficiali della professoressa, trascrizione fedele e completa (testo, formule, tabelle, calcoli) con descrizioni delle immagini integrate. Fonte primaria autorevole.

# Analysis and Management of Production Systems
# Lesson 05: Multiple-Stage Factory Models

---

## Slide n.01 → Title: Analysis and Management of Production System

**Content:**
Analysis and Management of Production System
Lesson 5: Multiple-stage factory models

Prof. Giulia Bruno

Department of Management and Production Engineering

giulia.bruno@polito.it

---

## Slide n.02 → Title: Flow Variability

**Content:**
- Till now, our attention was on the analysis of a **single** workstation
  - The workstation impact on the output flow of jobs from the workstations was not considered as this information was not needed to study the performance of a single workstation
- But actually, the variability of a station has effects on the behaviour of the next station on the line and, when the output from a WS becomes the input to the next one, this aspect can be no more neglected: this generates the so called **flow variability**
- **Flow**: transfer of a job or a part from one machine to the other

---

## Slide n.03 → Title: Flow Variability

**Content:**
**Arrivals:**
- $E[T_a]$ → mean time between two arrivals
- $c^2_a$ → squared coefficient of variation of the mean time between two arrivals

**Process:**
- $E[T_e]$ → effective process time
- $c^2_e$ → squared coefficient of variation of the effective process time
- $E[T_e] < E[T_a]$ → otherwise, the station would be overloaded

**Departures:**
- $E[T_d]$ → mean time between two departures/releases
- $c^2_d$ → squared coefficient of variation of the mean time between two departures

---

## Slide n.04 → Title: Conservation of flow

**Content:**
- In the long run, the same number of units must depart the workstation as enter the workstation
- Otherwise, there would be a buildup of jobs in the workstation and the queue would grow infinitely as time extends to infinity
- Applying this conservation of flow concept, the mean arrival rate of jobs to a workstation operating under steady-state conditions equals the mean departure rate of jobs:

$$E[T_a] = E[T_d]$$

---

## Slide n.05 → Title: Variability of departures

**Content:**
- From previous equations, we see that in case of exponential systems (M/M/m model), the output process is probabilistically identical to the input process:
  - $c_d^2 = c_a^2 = c_e^2 = 1$
- For non-exponential systems, instead, it is a bit more involving to obtain the $c_d^2$ value:
  - If the WS is extremely busy, the distribution of time between departures is expected to be very close to the process time distribution, so that $c_d^2$ should be similar to $c_e^2$
  - If the WS is lightly loaded, instead, the inter-departure time distribution should be similar to the inter-arrival time distribution, so that $c_d^2$ should be similar to $c_a^2$

---

## Slide n.06 → Title: Variability of departures – High-usage station

**Content:**
- **High-usage station**
  - The flow variability out of a high-usage station is mainly determined by the process variability of the station itself

**Image reference:** `images05/image06.jpg`

**Image description:** Quattro righe di diagrammi di flusso, ciascuna mostra: una freccia di input etichettata (LV = low variability o HV = high variability) → una coda di punti accumulati davanti alla stazione → un box rettangolare (la stazione, etichettata HV o LV) → una freccia di output etichettata. Riga 1: input LV → stazione HV → output HV. Riga 2: input HV → stazione HV → output HV. Riga 3: input LV → stazione LV → output LV. Riga 4: input HV → stazione LV → output LV. Il pattern mostra che, per una stazione ad alto utilizzo, l'output assume la variabilità della stazione (HV o LV), indipendentemente dalla variabilità dell'input.

---

## Slide n.07 → Title: Variability of departures – Low-usage station

**Content:**
- **Low-usage station**
  - The flow variability out of a low-usage station is mainly determined by the arrival variability

**Image reference:** `images05/image07.jpg`

**Image description:** Quattro righe di diagrammi di flusso analoghi alla slide 06, con box etichettati HV o LV (stazione a basso utilizzo). Riga 1: input LV → stazione HV → output LV. Riga 2: input HV → stazione HV → output HV. Riga 3: input LV → stazione LV → output LV. Riga 4: input HV → stazione LV → output HV. Il pattern mostra che, per una stazione a basso utilizzo, l'output rispecchia la variabilità dell'arrivo (input), non quella della stazione.

---

## Slide n.08 → Title: Variability of departures – Whitt equation

**Content:**
- Whitt equation:

$$C_d^2(G/G/1) \approx (1-u^2)\,C_a^2 + u^2\, C_s^2$$

$$C_d^2(G/G/c) \approx (1-u^2)\,C_a^2 + u^2\,\frac{C_s^2 + \sqrt{c} - 1}{\sqrt{c}}$$

- $u \sim 1$: the station is almost always busy, thus $c_d^2 \sim c_s^2$
- $u \sim 0$: the station is almost never busy, thus $c_d^2 \sim c_a^2$

**Image reference:** `images05/image08.jpg`

**Image description:** Slide con le due formule di Whitt in box grigi evidenziati: la prima per il sistema G/G/1 e la seconda per il sistema G/G/c. Sotto le formule, i due casi limite ($u\sim1$ e $u\sim0$) con le rispettive conseguenze sul valore di $c_d^2$.

---

## Slide n.09 → Title: Example – Whitt equation

**Content:**
- For a single server workstation, the inter-arrival distribution parameters are $E[T_a] = 20$ min and $C^2_a = 1/2$. The service time distribution parameters are $E[T_s] = 15$ min and $C^2_s = 1/3$
- Then $\lambda = 3$/hr and $\mu = 4$/hr, and the system utilization factor $u = \lambda/\mu = 3/4$
- The squared coefficient of variation of the inter-departure times is given by:

$$C_d^2 = \left(1 - \left(\frac{3}{4}\right)^2\right)\frac{1}{2} + \left(\frac{3}{4}\right)^2\frac{1}{3} = \frac{13}{32} = 0.40625$$

---

## Slide n.10 → Title: Exercises

**Content:**
1) A workstation has a workload that uses 85% of its single machine capacity. Arrivals to the workstation are exponentially distributed and the service time SCV is 1.5. What is the estimated SCV of the departure stream?

2) A two-machine workstation has a utilization factor of 80%. The arrival SCV is 2.0 and the service time follows an Erlang-2 distribution. What is the estimated SCV of the departure stream?

---

## Slide n.11 → Title: Solution (1)

**Content:**
A workstation has a workload that uses 85% of its single machine capacity. Arrivals to the workstation are exponentially distributed and the service time SCV is 1.5. What is the estimated SCV of the departure stream?

G/G/1
- $u = 0.85$
- $c_s^2 = 1.5$
- $c_a^2 = 1$

$$c_d^2 = (1-u^2)\cdot c_a^2 + u^2 \cdot c_s^2 = (1-0.85^2)\cdot 1 + 0.85^2 \cdot 1.5 = \mathbf{1.36}$$

---

## Slide n.12 → Title: Solution (2)

**Content:**
A two-machine workstation has a utilization factor of 80%. The arrival SCV is 2.0 and the service time follows an Erlang-2 distribution. What is the estimated SCV of the departure stream?

G/G/2
- $u = 0.80$
- $c_s^2 = 0.5$ (Erlang-2)
- $c_a^2 = 2$
- $c = 2$

$$c_d^2 = (1-u^2)\cdot c_a^2 + u^2 \cdot \frac{c_s^2 + \sqrt{c} - 1}{\sqrt{c}} = (1-0.8^2)\cdot 2 + 0.8^2 \cdot \frac{0.5+\sqrt{2}-1}{\sqrt{2}} = \mathbf{1.134}$$

---

## Slide n.13 → Title: Serial system

**Content:**
- In a serial line having a constant flow with no losses or reworks, anything that comes out of a station enters the following one
- This system is treated as a series of G/G/c queues with specified service parameters ($E[T_s(i)]$, $C^2_s(i)$, $c_i$) for each workstation $i$
- Because of the serial nature of the system, the arrival stream for workstation $i$ is the departure stream from workstation $i-1$:
  - $C^2_a(i) = C^2_d(i-1)$ for $i = 2, \ldots, n$
- In addition, the initial workstation inter-arrival time distribution parameters $E[T_a(1)]$, $C^2_a(1)$ are assumed known

**Image reference:** `images05/image13.jpg`

**Image description:** Schema di una linea seriale: freccia di ingresso → box "1" → freccia → box "2" → freccia → box "3" → freccia di uscita. Rappresenta il sistema a tre workstation in serie.

---

## Slide n.14 → Title: Serial system

**Content:**
- If we were limited to exponential processes, the system as a whole could be modeled using the state-diagram approach
  - but the diagram approach becomes intractable even for small networks because of dimensionality problems of the state space
- The approach to modeling the network composed of M/M/c systems is to model each individual node as if it were independent of all other nodes using as input to each node the same arrival process as to the first node

---

## Slide n.15 → Title: Example – Emergency Room

**Content:**
- Patients arrive to the emergency room according to Poisson process (i.e., with exponential inter-arrival times) with a mean rate of 4 per hour
- When they arrive, there is a single clerk who takes their information; this process takes an exponentially distributed length of time with an average of 4 minutes per patient
- There is a triage nurse who next sees the patient; the nurse takes an exponentially distributed length of time averaging 10 minutes per patient
- Finally, one of two doctors sees the patient and each doctor takes an exponentially distributed amount of time with each patient averaging 24 minutes with the doctor
- We would like to know the average number of patients within the facility at any one time and the average time that a patient spends in the emergency room

---

## Slide n.16 → Title: Example – Emergency Room analysis

**Content:**
- The emergency room system is composed of an M/M/1 system feeding a •/M/1 system feeding a •/M/2 system
  - Because of the property that M/M/c systems have exponential inter-departure times, the second and third nodes are an M/M/1 and M/M/2 system with an arrival rate of 4 per hour
- The system can be analyzed as three independent single node systems
- The first node has a utilization factor of $u_1 = 4/15$ and thus the average number of patients in the first node is $WIP(1) = 4/11$
- The second node has a utilization factor of $u_2 = 2/3$ yielding $WIP(2) = 2$

---

## Slide n.17 → Title: Example – Emergency Room result

**Content:**
- For the third node, we first find the time spent waiting for the doctor, i.e., $CT_q(3) = 42.67$ min since $u_3 = 0.8$
- Adding the doctor's time to the wait time yields the time spent in third node as $CT(3) = 1.11$ hr
- Applying Little's Law gives the average number of patients at the node as $WIP(3) = 4.44$
- Thus, the total number in the emergency room is $WIP = 4/11 + 2 + 4.44 = 6.8$
- Applying Little's Law one more time, yields the average value for the total time a patient spends in the emergency room as $CT_s = 1.7$ hr

---

## Slide n.18 → Title: Generalization

**Content:**
- The analysis approach used in the Example is exact only under the assumptions of infinite capacity nodes and exponential distributions for inter-arrivals and processing times, but it provides the motivation for approximation schemes when these assumptions do not hold
- The analysis approach for general systems is based on the concept that a system's performance can be adequately approximated by separating the system into individual workstations
- The performance characteristics of the individual workstations are computed separately and then these results recombined for the total system behavior
- This decomposition approach is fundamental to the approximation of general network configurations

---

## Slide n.19 → Title: Example – 3-WS serial factory

**Content:**
- Consider a three-workstation factory with serial flow
- Each workstation has a single machine with the service time distribution parameters as listed in the table
- The inter-arrival time distribution for jobs to the factory has a mean of 15 minutes or a mean rate of 4 jobs per hour, and a squared coefficient of variation of 0.75
- The system mean work-in-process, cycle time, and throughput are desired

| Workstation $i$ | $E[T_s(i)]$ | $C_s^2(i)$ |
|-----------------|-------------|------------|
| 1 | 12 min | 2.0 |
| 2 | 9 min | 0.7 |
| 3 | 13.2 min | 1.0 |

---

## Slide n.20 → Title: Example – 3-WS factory, WS1

**Content:**
- Since arrivals to the system occur at the first workstation, $E[T_a(1)] = 15$ min yielding a utilization factor of $u_1 = E[T_s(1)]/E[T_a(1)] = 0.8$
- For the first workstation we have the following results:

$$CT(1) = \left(\frac{C_a^2(1)+C_s^2(1)}{2}\right)\left(\frac{u_1}{1-u_1}\right)E[T_s(1)] + E[T_s(1)]$$
$$= \left(\frac{0.75+2.0}{2}\right)\frac{0.8}{0.2}(12\text{ min}) + 12\text{ min} = 78\text{ min} = 1.3\text{ hr}$$

$$C_d^2(1) = (1-u_1^2)C_a^2(1) + u_1^2 C_s^2(1) = (1-0.8^2)\,0.75 + 0.8^2(2.0) = 1.55$$

$$WIP(1) = CT(1) \times \frac{1}{E[T_a(1)]} = \frac{1.3\text{ hr}}{0.25\text{ hr}} = 5.2$$

---

## Slide n.21 → Title: Example – 3-WS factory, WS2 e WS3

**Content:**
- Because this is a pure serial network, the arrival rate and throughput rate will be the same for each workstation
- Thus, the utilization factors for the other two workstations are $u_2 = E[T_s(2)]/E[T_a(1)] = 0.6$ and $u_3 = E[T_s(3)]/E[T_a(1)] = 0.88$

$$CT(2) = \left(\frac{1.55+0.7}{2}\right)\frac{0.6}{0.4}(0.15\text{ hr}) + 0.15\text{ hr} = 0.403\text{ hr}$$
$$C_d^2(2) = (1-0.6^2)\,1.55 + 0.6^2(0.7) = 1.244$$
$$WIP(2) = CT(2)/E[T_a(1)] = 1.613$$

$$CT(3) = \left(\frac{1.244+1.0}{2}\right)\frac{0.88}{0.12}(0.22\text{ hr}) + 0.22\text{ hr} = 2.030\text{ hr}$$
$$C_d^2(3) = (1-0.88^2)\,1.244 + 0.88^2(1.0) = 1.055$$
$$WIP_s(3) = CT(3)/E[T_a(1)] = 8.121$$

---

## Slide n.22 → Title: Example – 3-WS factory totals

**Content:**
- Finally, the total factory performance characteristics for this serial system are:

$$WIP_s = 5.200 + 1.613 + 8.121 = 14.933\text{ jobs}$$
$$th_s = \frac{1}{E[T_a(1)]} = 4\text{/hr}$$
$$CT_s = \frac{WIP_s}{th_s} = 3.733\text{ hr}$$

---

## Slide n.23 → Title: Exercise 1

**Content:**
- Find the system performance measures of $CT_s$, $WIP_s$, and throughput for a pure serial system consisting of three single capacity workstations
- The arrival rate to the system is 3 jobs per hour, with the inter-arrival time being exponentially distributed
- The processing time data are:

| Workstation $i$ | $E[T_i]$ | $C^2[T_i]$ |
|-----------------|----------|------------|
| 1 | 0.25 hr | 4 |
| 2 | 0.29 hr | 3 |
| 3 | 0.30 hr | 2 |

---

## Slide n.24 → Title: Exercise 1 – Solution

**Content:**
Dati di ingresso (sistema): $E[T_a] = 1/3$ hr, $c_a^2 = 1$, $\lambda_a = 3$ u/hr

**WS1:**
- $E[T_e(1)] = 0.25$ hr, $c_e^2(1) = 4$
- $u_1 = \dfrac{0.25}{1/3} = 0.75$
- $CT_{q1} = \dfrac{c_a^2 + c_{e1}^2}{2}\cdot\dfrac{u}{1-u}\cdot E[T_e(1)] = 1.875$ h
- $CT_1 = CT_{q1} + E[T_e(1)] = 2.125$ h
- $WIP_1 = CT_1 \cdot \lambda_a = 6.375$
- $c_d^2(1) = u^2\cdot c_e^2 + (1-u^2)\cdot c_a^2 = 2.68 = c_{a2}^2$

**WS2:**
- $E[T_e(2)] = 0.29$ hr, $c_e^2(2) = 3$
- $u_2 = \dfrac{0.29}{1/3} = 0.87$
- $CT_{q2} = \dfrac{c_a^2 + c_{e2}^2}{2}\cdot\dfrac{u}{1-u}\cdot E[T_e(2)] = 5.51$ h
- $CT_2 = CT_{q2} + E[T_e(2)] = 5.80$ h
- $WIP_2 = CT_2 \cdot \lambda_a = 17.4$
- $c_d^2(2) = u^2\cdot c_e^2 + (1-u^2)\cdot c_a^2 = 2.92 = c_{a3}^2$

**WS3:**
- $E[T_e(3)] = 0.30$ hr, $c_e^2(3) = 2$
- $u_3 = \dfrac{0.30}{1/3} = 0.90$
- $CT_{q3} = \dfrac{c_a^2 + c_{e3}^2}{2}\cdot\dfrac{u}{1-u}\cdot E[T_e(3)] = 6.64$ h
- $CT_3 = CT_{q3} + E[T_e(3)] = 6.94$ h
- $WIP_3 = CT_3 \cdot \lambda_a = 20.83$

**Totali:**
$$\mathbf{CT_{TOT} = 14.865} \qquad \mathbf{WIP_{TOT} = 47}$$

**Image reference:** `images05/image24.jpg`

**Image description:** Schema seriale WS1→WS2→WS3 con i parametri di ingresso a sinistra ($E[T_a]=1/3$ h, $c_a^2=1$, $\lambda_a=3$ u/hr) e i calcoli completi sotto ciascuna stazione (riportati integralmente nel testo). In fondo, i totali $CT_{TOT}=14.865$ e $WIP_{TOT}=47$.

---

## Slide n.25 → Title: Exercise 2

**Content:**
- Find the system performance measures of $CT_s$, $WIP_s$, and throughput for a three workstation pure serial system
- The arrival rate to the system is one job every two hours with an SCV of 2.0
- The machine data for the three single-capacity workstations are given below:

| Workstation $i$ | $E[T_i]$ | $C^2[T_i]$ | Availability | $E[R]$ | $C^2[R]$ |
|-----------------|----------|------------|--------------|--------|----------|
| 1 | 1.6 hr | 0.75 | 0.85 | 2.0 hr | 1.30 |
| 2 | 1.5 hr | 1.50 | 0.90 | 2.5 hr | 1.50 |
| 3 | 1.7 hr | 2.00 | 0.90 | 3.0 hr | 1.75 |

---

## Slide n.26 → Title: Exercise 2 – Solution (1): WS1

**Content:**
Dati di ingresso (sistema): $E[T_a] = 2$ h, $c_a^2 = 2$, $\lambda_a = 0.5$ u/h

**WS1** (formula del tempo effettivo con guasti/riparazioni):
- $E[T_s(1)] = 1.6$ h *(nota: nella slide questo valore è etichettato per refuso come "E[Ts(2)] = 1,5 h", ma i calcoli usano correttamente $E[T_s(1)]=1.6$ h della tabella)*
- $c_{s1}^2 = 0.75$
- $a = 0.85$
- $E_1[R] = 2$ h, $c_1^2[R] = 1.3$
- $E[T_e(1)] = \dfrac{E[T_s(1)]}{a} = 1.88$ h
- $c_{e1}^2 = c_{s1}^2 + \dfrac{(1+c_1^2[R])\,a\,(1-a)\,E_1[R]}{E[T_s(1)]} = 1.12$
- $u_1 = \dfrac{E[T_e(1)]}{E[T_a]} = 0.94$
- $c_d^2(1) = u^2\cdot c_e^2 + (1-u^2)\cdot c_a^2 = 1.22$
- $CT_{q1} = \dfrac{c_a^2 + c_{e1}^2}{2}\cdot\dfrac{u}{1-u}\cdot E[T_e(1)] = 45.94$ h
- $\mathbf{CT_1 = CT_{q1} + E[T_e(1)] = 47.83}$ h
- $\mathbf{WIP_1 = CT_1 \cdot \lambda_a = 24}$

**Image reference:** `images05/image26.jpg`

**Image description:** Schema WS1 con freccia di ingresso ($E[T_a]=2$ h, $c_a^2=2$, $\lambda_a=0.5$ u/h) → box WS1 → freccia di uscita. Sotto e a destra, i calcoli completi riportati nel testo. Risultati in grassetto: $CT_1=47.83$ h, $WIP_1=24$.

---

## Slide n.27 → Title: Exercise 2 – Solution (2): WS2

**Content:**
Dati di ingresso a WS2: $E[T_a] = 2$ h, $c_{a2}^2 = c_{d1}^2 = 1.22$, $\lambda_a = 0.5$ u/h

**WS2:**
- $E[T_s(2)] = 1.5$ h *(nota: nella slide questo valore è etichettato per refuso come "E[Ts(1)] = 1,6 h", ma i calcoli usano correttamente $E[T_s(2)]=1.5$ h della tabella)*
- $c_{s2}^2 = 1.50$
- $a = 0.90$
- $E_2[R] = 2.5$ h, $c_2^2[R] = 1.5$
- $E[T_e(2)] = \dfrac{E[T_s(2)]}{a} = 1.78$ h
- $c_{e2}^2 = c_{s2}^2 + \dfrac{(1+c_2^2[R])\,a\,(1-a)\,E_2[R]}{E[T_s(2)]} = 1.85$
- $u_2 = \dfrac{E[T_e(2)]}{E[T_a]} = 0.89$
- $c_d^2(2) = u^2\cdot c_e^2 + (1-u^2)\cdot c_a^2 = 1.71$
- $CT_{q2} = \dfrac{c_a^2 + c_{e2}^2}{2}\cdot\dfrac{u}{1-u}\cdot E[T_e(2)] = 22.10$ h
- $\mathbf{CT_2 = CT_{q2} + E[T_e(2)] = 23.88}$ h
- $\mathbf{WIP_2 = CT_2 \cdot \lambda_a = 12}$

**Image reference:** `images05/image27.jpg`

**Image description:** Schema WS2 con freccia di ingresso ($E[T_a]=2$ h, $c_{a2}^2=c_{d1}^2=1.22$, $\lambda_a=0.5$ u/h) → box WS2 → uscita. Calcoli completi riportati nel testo. Risultati in grassetto: $CT_2=23.88$ h, $WIP_2=12$.

---

## Slide n.28 → Title: Exercise 2 – Solution (3): WS3 + totali

**Content:**
Dati di ingresso a WS3: $E[T_a] = 2$ h, $c_{a3}^2 = c_{d2}^2 = 1.71$, $\lambda_a = 0.5$ u/h

**WS3:**
- $E[T_s(3)] = 1.7$ h
- $c_{s3}^2 = 2.00$
- $a = 0.90$
- $E_3[R] = 3.0$ h, $c_3^2[R] = 1.75$
- $E[T_e(3)] = \dfrac{E[T_s(3)]}{a} = 1.89$ h
- $c_{e3}^2 = c_{s3}^2 + \dfrac{(1+c_3^2[R])\,a\,(1-a)\,E_3[R]}{E[T_s(3)]} = 2.436$
- $u_3 = \dfrac{E[T_e(3)]}{E[T_a]} = 0.945$
- $CT_{q3} = \dfrac{c_a^2 + c_{e3}^2}{2}\cdot\dfrac{u}{1-u}\cdot E[T_e(3)] = 35.26$ h
- $\mathbf{CT_3 = CT_{q3} + E[T_e(3)] = 37.15}$ h
- $\mathbf{WIP_3 = CT_3 \cdot \lambda_a = 19}$

**Totali:**
$$\mathbf{CT_{TOT} = 108.86} \qquad \mathbf{WIP_{TOT} = 55}$$

**Image reference:** `images05/image28.jpg`

**Image description:** Schema WS3 con ingresso ($E[T_a]=2$ h, $c_{a3}^2=c_{d2}^2=1.71$, $\lambda_a=0.5$ u/h) → box WS3 → uscita. Calcoli completi nel testo. Freccia verso il basso con i risultati finali del sistema: $CT_{TOT}=108.86$, $WIP_{TOT}=55$.

---

## Slide n.29 → Title: Exercise 3

**Content:**
- Items arrive with interarrival times $E[T_a] = 21$ min, exponentially distributed
- Let's consider the following stations:
  - **WSA**: $E[T_s(a)] = 20$ min (exponentially distributed)
  - **WSB**: $E[T_s(b)] = 20$ min, $\sigma_s = 5$
- The product X needs to be processed by both WSA and WSB
- Having the possibility to choose the sequence, is it better to put WSA before WSB or WSB before WSA in the line?
- Motivate the answer by computing total CT and WIP on the line in both cases

---

## Slide n.30 → Title: Exercise 3 – Solution (1): WSA→WSB

**Content:**
Dati di ingresso: $E[T_a] = 21$ min, $c_a^2 = 1$, $\lambda_a = \dfrac{1}{21}$ u/min

Sequenza: **WSA (M/M/1) → WSB (M/G/1)**, con $c_d(a) = c_a(b)$ e $\lambda_d(a) = \lambda_a(b)$.

**WSA (M/M/1):**
- $E[T_e(a)] = 20$ min, $c_e^2 = 1$
- $u_a = \dfrac{20}{21} = 0.952$
- $WIP(a) = \dfrac{u}{1-u} = 19.8$
- $CT(a) = \dfrac{WIP}{\lambda_a} = 416$ min
- $CT_q(a) = CT - E[T_e(a)] = 396$ min
- $WIP_q(a) = \lambda_a \cdot CT_q(a) = 18.8$
- $c_d^2(a) = u^2\cdot c_e^2 + (1-u^2)\cdot c_a^2 = 1$

**WSB (M/G/1):**
- $E[T_e(b)] = 20$ min, $\sigma_e = 5$
- $c_e = \dfrac{\sigma_e}{E[T_e(b)]} = \dfrac{5}{20} = 0.25$
- $u_b = \dfrac{20}{21} = 0.952$
- $CT_q(b) = \dfrac{c_a^2 + c_e^2}{2}\cdot\dfrac{u}{1-u}\cdot E[T_e(b)] = 210$ min
- $WIP_q(b) = \lambda_b \cdot CT_q(b) = 10$
- $CT(b) = CT_q(b) + E[T_e(b)] = 230$ min
- $WIP(b) = \lambda_b \cdot CT(b) = 10.95$

**Totali:**
$$\mathbf{CT_{TOT} = 416 + 230 = 646\text{ min}} \qquad \mathbf{WIP_{TOT} = 19.8 + 10.95 = 31}$$

**Image reference:** `images05/image30.jpg`

**Image description:** Schema sequenza WSA (M/M/1) → WSB (M/G/1) con freccia di ingresso ($E[T_a]=21$ min, $c_a^2=1$, $\lambda_a=1/21$ u/min) e le relazioni di collegamento $c_d(a)=c_a(b)$, $\lambda_d(a)=\lambda_a(b)$. Calcoli completi riportati nel testo. Risultati: $CT_{TOT}=646$ min, $WIP_{TOT}=31$.

---

## Slide n.31 → Title: Exercise 3 – Solution (2): WSB→WSA — **BETTER PERFORMANCE**

**Content:**
Dati di ingresso: $E[T_a] = 21$ min, $c_a^2 = 1$, $\lambda_a = \dfrac{1}{21}$ u/min

Sequenza: **WSB (M/G/1) → WSA (G/M/1)**, con $c_d(a) = c_a(b)$ e $\lambda_d(a) = \lambda_a(b)$.

**WSB (M/G/1):**
- $E[T_e(b)] = 20$ min, $\sigma_e = 5$
- $c_e = \dfrac{\sigma_e}{E[T_e(b)]} = \dfrac{5}{20} = 0.25$
- $u_b = \dfrac{20}{21} = 0.952$
- $CT_q(b) = \dfrac{c_a^2 + c_e^2}{2}\cdot\dfrac{u}{1-u}\cdot E[T_e(b)] = 210$ min
- $WIP_q(b) = \lambda_b \cdot CT_q(b) = 10$
- $CT(b) = CT_q(b) + E[T_e(b)] = 230$ min
- $WIP(b) = \lambda_b \cdot CT(b) = 10.95$
- $c_d^2(a) = u^2\cdot c_e^2 + (1-u^2)\cdot c_a^2 = 0.15$

**WSA (G/M/1)** (ora alimentata dall'uscita di WSB, quindi $c_a^2 = 0.15$):
- $E[T_e(a)] = 20$ min, $c_e^2 = 1$
- $u_a = \dfrac{20}{21} = 0.952$
- $WIP(a) = \dfrac{u}{1-u} = 19.8$
- $CT_q(a) = \dfrac{c_a^2 + c_e^2}{2}\cdot\dfrac{u}{1-u}\cdot E[T_e(a)] = 230$ min
- $WIP_q(a) = \lambda_a \cdot CT_q(a) = 11$
- $CT(a) = CT_q(a) + E[T_e(a)] = 250$ min
- $WIP(a) = \lambda_a \cdot CT(a) = 12$

**Totali:**
$$\mathbf{CT_{TOT} = 230 + 250 = 480\text{ min}} \qquad \mathbf{WIP_{TOT} = 10.95 + 12 = 23}$$

**BETTER PERFORMANCE**: mettere prima la stazione a minor variabilità (WSB) riduce $c_d^2$ in ingresso alla seconda stazione (da 1 a 0.15), abbassando $CT_{TOT}$ (480 vs 646 min) e $WIP_{TOT}$ (23 vs 31).

**Image reference:** `images05/image31.jpg`

**Image description:** Schema sequenza WSB (M/G/1) → WSA (G/M/1) con stessi parametri di ingresso e relazioni $c_d(a)=c_a(b)$, $\lambda_d(a)=\lambda_a(b)$. Calcoli completi riportati nel testo. Riquadro evidenziato "BETTER PERFORMANCE". Risultati: $CT_{TOT}=480$ min, $WIP_{TOT}=23$.

---

## Slide n.32 → Title: Nonserial Network Models

**Content:**
- Many production systems have more than one inflow point into the production system
- Products that may have been found defective or that have broken may be sent back to the manufacturing facility to be reworked
  - These units will not necessarily enter the production line at the same point as a new job
  - If a defect is found during inspection after partially completing production, it may be sent to a rework station and then re-enter the production sequence at the appropriate point

---

## Slide n.33 → Title: Nonserial Network Models

**Content:**
- To study factory structures that are more realistic than pure serial systems, two additional structures must be studied in order to compute the squared coefficients of the various streams of jobs within the factory:
  1. merging of streams entering a workstation
  2. splitting of output streams that come from a single workstation but are routed to more than one workstation
- These two processes are firstly addressed separately, and then combined for a general network model

---

## Slide n.34 → Title: Merging Inflow Streams

**Content:**
- When multiple inflow streams arrive at a workstation with differing inter-arrival time distributions, the composite inter-arrival time distribution parameters need be computed
- The process of merging inflow streams is technically called a *superposition* of the individual inter-arrival processes
- It is assumed that the individual input streams are independent of one another and that each has independent and identically distributed inter-arrival times
  - each of these input streams is said to be a *renewal process*

**Image reference:** `images05/image34.jpg`

**Image description:** Schema di merging: tre frecce di ingresso etichettate $(\lambda_1, C_1^2)$, $(\lambda_2, C_2^2)$, $(\lambda_3, C_3^2)$ convergono verso un nodo centrale, da cui esce una freccia etichettata $(\lambda, C_a^2)$. Rappresenta la superposizione di tre flussi di arrivo indipendenti.

---

## Slide n.35 → Title: Merging Inflow Streams – Formulas

**Content:**
- Consider an arrival stream that is formed by merging $n$ individual arrival processes
- The individual streams have mean arrival rates given by $\lambda_i = 1/E[T_i]$ and squared coefficients of variation denoted by $C^2_i$ for $i = 1, \ldots, n$
- The mean arrival rate $\lambda_a$ and the squared coefficient of variation $C^2_a$ for a renewal process used to approximate the merged arrival process are given by:

$$\lambda_a = \sum_{i=1}^{n}\lambda_i = \sum_{i=1}^{n}\frac{1}{E[T_i]}$$

$$C_a^2 = \sum_{i=1}^{n}\frac{\lambda_i}{\lambda_a}C_i^2$$

**Image reference:** `images05/image35.jpg`

**Image description:** Schema merging con tre flussi $(\lambda_1,C_1^2)$, $(\lambda_2,C_2^2)$, $(\lambda_3,C_3^2)$ → nodo → $(\lambda,C_a^2)$, affiancato dalle due formule in box evidenziati: $\lambda_a=\sum\lambda_i$ e $C_a^2=\sum(\lambda_i/\lambda_a)\,C_i^2$.

---

## Slide n.36 → Title: Example – Merging (lubricating facility)

**Content:**
- An automated lubricating facility is located in the center of a manufacturing plant
- Arrivals of parts needing lubrication come from three sources: manufactured parts needing assembly, defective parts that have been disassembled and will be returned for reassembly, and parts coming from a sister manufacturing facility in another part of the town
- The three arrival streams have been analyzed separately:
  - The mean arrival rates for the three streams are given by the vector $(\lambda_1, \lambda_2, \lambda_3) = (13.2$/hr, $3.6$/hr, $6.0$/hr$)$
  - The squared coefficients of variation for the three inflow streams are $(C^2_1, C^2_2, C^2_3) = (5.0, 3.0, 2.2)$
- Find the inter-arrival time distribution parameters

---

## Slide n.37 → Title: Example – Merging result

**Content:**
- The total inflow into the workstation is the sum of the individual inflows so that $\lambda_a = 22.8$/hr
- The relative weights, 13.2/22.8, 3.6/22.8, and 6.0/22.8, are thus used to determine the composite inflow stream's squared coefficient of variation as:

$$C_a^2 = \frac{13.2}{22.8}5.0 + \frac{3.6}{22.8}3.0 + \frac{6.0}{22.8}2.2 = 3.947$$

- To compute the mean and standard deviation of the inter-arrival times, remember that mean rates and mean times are reciprocals:

$$E[T_a] = \frac{1}{22.8}\text{ hr} = 2.63\text{ min}, \qquad V[T_a] = 3.947(2.63^2) = 27.30\text{ min}^2$$

---

## Slide n.38 → Title: Exercise – Merge

**Content:**
Find the inter-arrival time distribution parameters for the following system:

**Image reference:** `images05/image38.jpg`

**Image description:** Schema di merging con due flussi di ingresso: in alto $\lambda_1=1$, $C_1^2=1.365$, e in basso $\lambda_2=3$, $C_2^2=2.095$, che convergono in un nodo "Merge" dal quale esce una freccia con $\lambda=?$ e $C_a^2(\text{merged})=?$.

---

## Slide n.39 → Title: Solution – Merge

**Content:**
$$\lambda_a = \sum_n \lambda_i = 1 + 3 = 4$$
$$c_a^2 = \sum_n \frac{\lambda_i}{\lambda_a}c_i = \frac{1}{4}\cdot 1.365 + \frac{3}{4}\cdot 2.095 = 1.91$$

**Image reference:** `images05/image39.jpg`

**Image description:** Schema di merging identico alla slide 38 con i risultati calcolati: $\lambda_a=1+3=4$ e $c_a^2=\frac14\cdot1.365+\frac34\cdot2.095=1.91$.

---

## Slide n.40 → Title: Splitting of Departure Stream

**Content:**
- Jobs that exit from a workstation can be transferred to different workstations based on several possibilities:
  - Multiple products can be made by specializing a partially processed product
    - the processing sequences can be identical through some steps, and then the items are branched to their unique completion workstations or sequence of workstations
  - After a quality control test, good items continue their normal route, while bad items are reworked or corrected at a different workstation before continuing normal processing

---

## Slide n.41 → Title: Splitting of Departure Stream – Formulas

**Content:**
- Consider a departure stream from a specified workstation with a mean inter-departure time and coefficient of variation given by $E[T_d]$ and $C^2_d$, respectively
- When a job departs from the specified workstation, there is a probability $p$ that the job will be routed to a target workstation
- If there are no other arriving streams to the target workstation, then the mean inter-arrival time and squared coefficient of variation for arrivals to the target workstation are given by:

$$E[T_a] = \frac{E[T_d]}{p} \quad \text{or} \quad \lambda_a = p\,\lambda_d$$
$$C_a^2 = p\,C_d^2 + 1 - p$$

**Image reference:** `images05/image41.jpg`

**Image description:** Le due formule per lo splitting del flusso di uscita in box evidenziato: $E[T_a]=E[T_d]/p$ (oppure $\lambda_a=p\,\lambda_d$) e $C_a^2=p\,C_d^2+1-p$.

---

## Slide n.42 → Title: Example – Splitting (quality control WS5)

**Content:**
- The fifth workstation within a manufacturing facility performs a quality control check on partially manufactured items
- Parts receive an unqualified pass from the inspector with probability 0.8 and they are then sent to Workstation 6 to continue the manufacturing process
- Approximately 18% of the time, a part has a partial pass of the quality check and is sent to Workstation 10 for rework
- And approximately 2% of the time, a part completely fails the test and is sent to the hazardous waste station for disposal which is designated as Workstation 99
- The throughput rate for Workstation 5 is 7 jobs per hour and the coefficient of variation for the inter-departure times is 3 ($\lambda=7$, $C^2_d=3$)

**Image reference:** `images05/image42.jpg`

**Image description:** Schema splitting da WS5 ($\lambda=7$, $C_d^2=3$): tre frecce in uscita con probabilità $p=0.8$ → box 6, $p=0.18$ → box 10, $p=0.02$ → box 99.

---

## Slide n.43 → Title: Example – Splitting results

**Content:**
The results are the following (as a check, the arrival rates can be summed and they must equal the departure rate from the original stream before it was split):

$$\lambda_a(5,6) = 0.8 \times 7 = 5.6\text{/hr}, \qquad C_a^2(5,6) = 0.8 \times 3 + 0.2 = 2.6$$
$$\lambda_a(5,10) = 0.18 \times 7 = 1.26\text{/hr}, \qquad C_a^2(5,10) = 0.18 \times 3 + 0.82 = 1.36$$
$$\lambda_a(5,99) = 0.02 \times 7 = 0.14\text{/hr}, \qquad C_a^2(5,99) = 0.02 \times 3 + 0.98 = 1.04$$

Verifica: $5.6 + 1.26 + 0.14 = 7$ ✓

---

## Slide n.44 → Title: Exercise – Network (merge + split)

**Content:**
Analyze the network reported in the figure and find the arrival parameters at workstations 2, 3, and 4.

Formule di riferimento (riportate nella slide):
$$\lambda_a = p\,\lambda_d \qquad C_a^2 = p\,C_d^2 + 1 - p$$
$$\lambda_a = \sum_{i=1}^{n}\lambda_i \qquad C_a^2 = \sum_{i=1}^{n}\frac{\lambda_i}{\lambda_a}C_i^2$$
$$C_d^2(G/G/1) \approx (1-u^2)\,C_a^2 + u^2 C_s^2$$

**Image reference:** `images05/image44_diagram.jpg`

**Image description:** Schema rete: WS1 ($\lambda_d(1)=6$ j/h, $C_d^2(1)=3$) si splitta con $p=0.5$ → WS2 ($u_2=0.8$, $C_s^2(2)=1$) e $p=0.5$ → WS3 ($u_3=0.8$, $C_s^2(3)=1$). Un flusso esterno $\gamma=2$ j/h con $C_a^2=1$ entra in WS2 (merge). WS2 e WS3 confluiscono entrambi → WS4.

---

## Slide n.45 → Title: Solution WS2 (merge + split)

**Content:**
**Workstation 2**: merging di due flussi in ingresso (uno esterno e uno splittato da WS1) e calcolo della variabilità in uscita.

Flusso splittato da WS1 verso WS2:
$$\lambda(1,2) = 0.5 \times 6 = 3\text{ j/h}$$
$$C_a^2(1,2) = 0.5 \times 3 + 1 - 0.5 = 2$$

Merge con flusso esterno ($\gamma=2$ j/h, $C_a^2=1$):
$$\lambda(2) = 2 + 3 = 5\text{ j/h}$$
$$C_a^2(2) = \frac{2}{5}\cdot 1 + \frac{3}{5}\cdot 2 = 1.6$$

Variabilità in uscita da WS2:
$$C_d^2(2) = (1-0.8^2)\cdot 1.6 + 0.8^2\cdot 1 = 1.22$$

**Image reference:** `images05/image45.jpg`

**Image description:** Schema WS2 con flusso esterno ($\gamma=2$ j/h, $C_a^2=1$) dall'alto e flusso split da WS1 ($\lambda(1,2)=3$ j/h, $C_a^2(1,2)=2$). Formule di merge e splitting affiancate. Calcoli completi riportati nel testo.

---

## Slide n.46 → Title: Solution WS3 (split only)

**Content:**
**Workstation 3**: un solo flusso splittato da WS1 e calcolo della variabilità in uscita.

Flusso splittato da WS1 verso WS3:
$$\lambda(1,3) = 0.5 \times 6 = 3\text{ j/h}$$
$$C_a^2(1,3) = 0.5 \times 3 + 1 - 0.5 = 2$$

Quindi:
$$\lambda(3) = 3\text{ j/h}$$
$$C_a^2(3) = 2$$

Variabilità in uscita da WS3:
$$C_d^2(3) = (1-0.8^2)\cdot 2 + 0.8^2\cdot 1 = 1.36$$

**Image reference:** `images05/image46.jpg`

**Image description:** Schema WS3 alimentata solo dal flusso split da WS1 ($\lambda(1,3)=3$ j/h, $C_a^2(1,3)=2$). Formula di splitting affiancata. Calcoli completi riportati nel testo.

---

## Slide n.47 → Title: Solution WS4 (merge WS2+WS3)

**Content:**
**Workstation 4**: merging di due flussi in ingresso (da WS2 e da WS3).

$$\lambda(2,4) = 5\text{ j/h}, \qquad C_a^2(2,4) = C_d^2(2) = 1.22$$
$$\lambda(3,4) = 3\text{ j/h}, \qquad C_a^2(3,4) = C_d^2(3) = 1.36$$

Merge:
$$\lambda(4) = 3 + 5 = 8\text{ j/h}$$
$$C_a^2(4) = \frac{5}{8}\cdot 1.22 + \frac{3}{8}\cdot 1.36 = 1.27$$

**Image reference:** `images05/image47.jpg`

**Image description:** Schema WS4 con merge dei flussi da WS2 ($\lambda(2,4)=5$ j/h, $C_a^2(2,4)=C_d^2(2)=1.22$) e da WS3 ($\lambda(3,4)=3$ j/h, $C_a^2(3,4)=C_d^2(3)=1.36$). Formule di merge affiancate. Calcoli completi nel testo.

---

## Slide n.48 → Title: General Network Approximation Model

**Content:**
- To address a general factory network connection topology, the possibilities of external flows into any one of the workstations must be considered along with job branching for rework purposes, splitting of the output from a workstation to different next workstations, etc.
  - Workstation inflows can come from a variety of sources, external as well as other workstations within the factory, and this is handled by the flow merging mechanism
  - Probabilistic branching of workstation outflow requires departure stream splitting mechanics
- Since there is no longer sequential flows, parameter dependencies are also not sequential so that equations relating the parameters will have to be solved simultaneously instead of sequentially

---

## Slide n.49 → Title: General Network Approximation Model – schema

**Content:**
- With a non-serial network, determining the arrival stream characteristics is more complicated than for the serial systems
- Since the flow rate into Workstation 1 is not known as yet, the inflow into Workstation 2 cannot be computed directly
- The resolution requires that all of the flow rates are computed simultaneously
- The problem can be solved by means of a system of linear equations:

$$\lambda_1 = \gamma + \beta\lambda_2$$
$$\lambda_2 = \lambda_1 + \alpha\lambda_2$$

**Image reference:** `images05/image49.jpg`

**Image description:** Schema rete non seriale con due workstation e feedback: il flusso esterno $\gamma$ e $\lambda_1$ entrano in WS1; WS1 invia $\lambda_2$ a WS2; WS2 ha tre output: $\alpha$ (ritorno a WS2 stessa / ricircolo), $\beta$ (ritorno a WS1), $(1-\alpha-\beta)$ (uscita dal sistema). Il feedback $\beta$ crea la dipendenza circolare che richiede soluzione simultanea.

---

## Slide n.50 → Title: General Network Approximation Model – matrice

**Content:**
- The parameters $\alpha$, $\beta$, $\gamma$ are all known data
- This linear system rearranged in terms of the unknowns on the left side of the equality is:

$$\lambda_1 - \beta\lambda_2 = \gamma$$
$$-\lambda_1 + (1-\alpha)\lambda_2 = 0$$

- The solution to this system can be written in matrix form as:

$$\begin{pmatrix}\lambda_1 \\ \lambda_2\end{pmatrix} = \begin{pmatrix}1 & -\beta \\ -1 & 1-\alpha\end{pmatrix}^{-1}\begin{pmatrix}\gamma \\ 0\end{pmatrix}$$

---

## Slide n.51 → Title: General Network Approximation Model – routing matrix

**Content:**
- Consider a network consisting of workstations numbered from 1 to $n$
- The *switching rule* for the network is defined by an $n \times n$ matrix $P = (p_{i,j})$, where $p_{i,j}$ is the probability that an arbitrary job leaving Workstation $i$ will be routed directly to Workstation $j$
- The matrix $P$ is called the *routing matrix* for the network
- Row $i$ of the routing matrix consists of the probabilities relating to the splitting of the outflow from Workstation $i$ into the various resultant successor Workstations $j$
- The $j_{th}$ column of the matrix represents the probabilities that jobs leaving the various workstations go to Workstation $j$

---

## Slide n.52 → Title: General Network Approximation Model – flow equations

**Content:**
- Define $\gamma_i$ as the external inflow rate and $\lambda_i$ as the total inflow rate into Workstation $i$
- The total rate into Workstation $i$ must satisfy the following equation:

$$\lambda_i = \gamma_i + \sum_{k=1}^{n}p_{ki}\lambda_k, \quad \text{for } i = 1, \cdots, n$$

- or in standard matrix form:

$$\boldsymbol{\lambda} = P^T\boldsymbol{\lambda} + \boldsymbol{\gamma}$$

---

## Slide n.53 → Title: General Network Approximation Model – soluzione

**Content:**
- Consider a general network of $n$ workstations with switching rule defined by the routing matrix $P$ and assume that the sum of at least one row of $P$ is strictly less than one (i.e., jobs exit the network from at least one workstation)
- Let $\boldsymbol{\gamma} = (\gamma_1, \cdots, \gamma_n)$ denote a vector consisting of the mean arrival rate of jobs from an external source to the workstations
- Let $\boldsymbol{\lambda} = (\lambda_1, \cdots, \lambda_n)$ be the unknown vector denoting mean arrival rates of all jobs to the workstations
- The vector $\boldsymbol{\lambda}$ is given by:

$$\boldsymbol{\lambda} = (I - P^T)^{-1}\boldsymbol{\gamma}$$

where $I$ is an $n \times n$ identity matrix.

---

## Slide n.54 → Title: Example – 3-WS non-serial factory

**Content:**
- Consider the factory network of workstations depicted in the figure, with the noted branching probabilities and an external flow rate into the first workstation of 5 jobs per hour
- The system of equations defining the workstation total arrival rates are:

$$\lambda_1 = 5 + 0.10\lambda_2 + 0.05\lambda_3$$
$$\lambda_2 = 0 + 0.75\lambda_1$$
$$\lambda_3 = 0 + 0.25\lambda_1 + 0.90\lambda_2$$

**Image reference:** `images05/image54.jpg`

**Image description:** Schema rete factory con 3 WS e feedback (coerente con il sistema di equazioni). Flusso esterno 5 j/h → WS1; WS1 split con $p=3/4$ → WS2 e $p=1/4$ → WS3; WS2 split con $p=9/10$ → WS3 e $p=1/10$ → WS1 (feedback); WS3 split con $p=19/20$ → uscita e $p=1/20$ → WS1 (feedback). Il reingresso in WS1 dei flussi provenienti da WS2 (1/10) e WS3 (1/20) crea la dipendenza circolare che impone la soluzione simultanea.

---

## Slide n.55 → Title: Example – 3-WS non-serial, soluzione

**Content:**
- This system rearranged is:

$$1\lambda_1 - 0.10\lambda_2 - 0.05\lambda_3 = 5$$
$$-0.75\lambda_1 + 1\lambda_2 + 0\lambda_3 = 0$$
$$-0.25\lambda_1 - 0.90\lambda_2 + 1\lambda_3 = 0$$

- which has the unique solution:

$$\lambda_1 = 5.690, \quad \lambda_2 = 4.267, \quad \lambda_3 = 5.263$$

- Thus, the first workstation receives 5.690 jobs per hour; 5 of these from the external source and the remaining 0.690 jobs from Workstations 2 and 3
- The second workstation receives 4.267 jobs per hour, all of these from Workstation 1
- The third workstation receives a total of 5.263 jobs per unit time as the combined inflow from Workstations 1 and 2

---

## Slide n.56 → Title: Exercises – mean flow rates

**Content:**
Compute the mean flow rates for the systems illustrated in the two figures.

**Image reference:** `images05/image56.jpg`

**Image description:** Due schemi di rete. Schema 1 (in alto, senza feedback): flusso 10 → WS1 che si splitta con $p=3/4$ → WS2 e $p=1/4$ → WS3; WS2 → WS3 → uscita. Schema 2 (in basso, con feedback): flusso esterno 10 → WS1 che si splitta con $p=3/4$ → WS2 e $p=1/4$ → WS3; WS2 split con $p=2/3$ → WS3 e $p=1/3$ → WS1 (feedback); WS3 split con $p=4/5$ → uscita e $p=1/5$ → WS1 (feedback). I due rami di ritorno a WS1 (1/3 da WS2 e 1/5 da WS3) creano la dipendenza circolare.

---

## Slide n.57 → Title: Solution (1) – no feedback

**Content:**
$$\lambda_1 = 10$$
$$\lambda_2 = \frac{3}{4}\cdot \lambda_1 = 7.5$$
$$\lambda_3 = \lambda_2 + \frac{1}{4}\cdot \lambda_1 = 10$$

**Image reference:** `images05/image57.jpg`

**Image description:** Schema rete 1 (senza feedback) con i calcoli: $\lambda_1=10$, $\lambda_2=\frac34\lambda_1=7.5$, $\lambda_3=\lambda_2+\frac14\lambda_1=10$.

---

## Slide n.58 → Title: Solution (2) – con feedback

**Content:**
$$\lambda_1 = 10 + \frac{1}{3}\cdot \lambda_2 + \frac{1}{5}\cdot \lambda_3 = 16.67$$
$$\lambda_2 = \frac{3}{4}\cdot \lambda_1 = 12.5$$
$$\lambda_3 = \frac{2}{3}\cdot \lambda_2 + \frac{1}{4}\cdot \lambda_1 = 12.5$$

**Image reference:** `images05/image58.jpg`

**Image description:** Schema rete 2 (con feedback verso WS1) con il sistema di equazioni e la soluzione: $\lambda_1=16.67$, $\lambda_2=12.5$, $\lambda_3=12.5$.

---

## Slide n.59 → Title: General Network Approximation Model – SCV arrivi

**Content:**
- To obtain the squared coefficients of variation for the composite arrival stream into each workstation, a system of linear equations relating all of these coefficients must be solved
  - solution procedure is similar to obtaining the net inflow rates
  - individual equations much more complex
- The inflow into a given workstation $j$ is made up of the proportions of the departure stream from those workstations that feed into $j$ along with any external stream that comes directly to $j$:

$$C_a^2(j) = \frac{\gamma_j}{\lambda_j}C_a^2(0,j) + \sum_{k=1}^{n}\frac{\lambda_k p_{k,j}}{\lambda_j}C_a^2(k,j)$$

$$C_a^2(j) = \frac{\gamma_j}{\lambda_j}C_a^2(0,j) + \sum_{k=1}^{n}\frac{\lambda_k p_{k,j}}{\lambda_j}\left(p_{k,j}C_d^2(k) + 1 - p_{k,j}\right)$$

---

## Slide n.60 → Title: Exercise – rete con Ca² (WS1, WS2, WS3)

**Content:**
Analyze the network reported in the figure and find the arrival parameters at all the workstations.

**Image reference:** `images05/image60.jpg`

**Image description:** Schema rete: flusso esterno $\gamma_1=3$ j/h, $C_a^2(0,1)=1$ → WS1 ($u_1=0.7$, $C_s^2(1)=1$). Un secondo flusso esterno $\gamma_2=2$ j/h, $C_a^2(0,2)=1$ entra in WS2. WS1 si splitta: $p=0.5$ → WS2 e $p=0.5$ → WS3. WS2 ($u_2=0.9$, $C_s^2(2)=1$) → WS3. Tutti i parametri di utilization e $C_s^2$ sono etichettati nel diagramma.

---

## Slide n.61 → Title: Solution – Routing matrix

**Content:**
Routing matrix:

| | WS1 | WS2 | WS3 |
|--|-----|-----|-----|
| **WS1** | 0 | 0.5 | 0.5 |
| **WS2** | 0 | 0 | 1 |
| **WS3** | 0 | 0 | 0 |

**Image reference:** `images05/image61.jpg`

**Image description:** Schema rete semplificato (WS1, WS2, WS3 con le frecce di routing: WS1→WS2 e WS1→WS3 con 0.5 ciascuna, WS2→WS3) affiancato dalla routing matrix 3×3 con valori 0, 0.5, 1.

---

## Slide n.62 → Title: Solution – WS1 dettaglio

**Content:**
**Workstation 1** (riceve solo $\gamma_1$; nessun flusso interno entra in WS1, prima colonna della routing matrix tutta nulla):

$$\lambda_1 = \gamma_1 = 3\text{ j/h}$$
$$C^2_a(1) = \frac{\gamma_1}{\lambda_1}\cdot C^2_a(0,1) + 0 = 1$$
$$C^2_d(1) = 1$$

(Equazioni di riferimento mostrate nella slide: $\lambda_i = \gamma_i + \sum_{k=1}^{n}p_{ki}\lambda_k$ e $C_a^2(j) = \frac{\gamma_j}{\lambda_j}C_a^2(0,j) + \sum_{k=1}^{n}\frac{\lambda_k p_{k,j}}{\lambda_j}(p_{k,j}C_d^2(k)+1-p_{k,j})$.)

---

## Slide n.63 → Title: Solution – WS2 dettaglio

**Content:**
**Workstation 2** (riceve $\gamma_2=2$ j/h esterno + $0.5\lambda_1$ da WS1):

$$\lambda_2 = \gamma_2 + 0.5\cdot \lambda_1 = 2 + 0.5\cdot 3 = 3.5\text{ j/h}$$
$$C^2_a(2) = \frac{\gamma_2}{\lambda_2}C^2_a(0,2) + \frac{\lambda_1 p_{12}}{\lambda_2}(p_{12}C^2_d(1)+1-p_{12})$$
$$= \frac{2}{3.5}\cdot 1 + \frac{3 \cdot 0.5}{3.5}\cdot(0.5 \cdot 1 + 1 - 0.5) = 1$$
$$C^2_d(2) = 1$$

---

## Slide n.64 → Title: Solution – WS3 dettaglio

**Content:**
**Workstation 3** (riceve da WS1 con $p=0.5$ e da WS2 con $p=1$):

$$\lambda_3 = 0.5\lambda_1 + \lambda_2 = 0.5 \cdot 3 + 3.5 = 5\text{ j/h}$$
$$C^2_a(3) = \frac{\lambda_1 p_{13}}{\lambda_3}(p_{13}C^2_d(1)+1-p_{13}) + \frac{\lambda_2 p_{23}}{\lambda_3}(p_{23}C^2_d(2)+1-p_{23})$$
$$= \frac{3 \cdot 0.5}{5}(0.5 \cdot 1+1-0.5) + \frac{3.5 \cdot 1}{5}\cdot 1 = 1$$

---

## Slide n.65 → Title: General Network Approximation Model – procedura

**Content:**
To analyze a general network:
1. The **mean arrival rate** into each workstation is first determined
2. Then workstation **utilization factors** are calculated since these depend on the just computed arrival rates
3. Finally the **squared coefficients of variation for the arrival streams** are computed either by a successive substitution iteration or by finding the inverse matrix
4. At this point, the network can be decomposed and each **workstation treated individually**
5. Finally, these **results are combined** to estimate the performance characteristics of the system as a whole

---

## Slide n.66 → Title: Example – 4-WS non-serial factory

**Content:**
- Consider a factory that consists entirely of single-server workstations with service time data for each workstation given in the Table
- The arrivals from an external source enter into the factory at the first workstation, and the arrivals are exponentially distributed with a mean rate of 5 jobs per hour
- The topology of the factory is shown in the figure
- Find the mean cycle time for jobs, the factory inventory levels, and the workloads of each workstation

| Workstation $i$ | $E[T_s(i)]$ | $C_s^2(i)$ |
|-----------------|-------------|------------|
| 1 | 7.80 min | 1.0355 |
| 2 | 7.80 min | 1.7751 |
| 3 | 9.60 min | 0.3906 |
| 4 | 3.84 min | 2.4414 |

**Image reference:** `images05/image66.jpg`

**Image description:** Schema rete factory a 4 WS con feedback (coerente con le equazioni di Step 1: $\lambda_1=5+\frac{1}{10}\lambda_4$, $\lambda_2=\frac23\lambda_1+\frac{2}{10}\lambda_4$, $\lambda_3=\frac13\lambda_1+\frac{3}{10}\lambda_4$, $\lambda_4=\lambda_2+\lambda_3$). Flusso esterno 5 j/h → WS1; WS1 split $p=2/3$ → WS2 e $p=1/3$ → WS3; WS2 invia tutto il flusso → WS4; WS3 invia tutto il flusso → WS4; WS4 splitta in feedback: $p=1/10$ → WS1, $p=2/10$ → WS2, $p=3/10$ → WS3, e la quota rimanente $p=4/10$ esce dal sistema. I tre rami di feedback da WS4 creano la dipendenza circolare risolta simultaneamente.

---

## Slide n.67 → Title: Step 1 – Workstation Arrival Rates

**Content:**
The first goal is to obtain the composite inflow rate into each workstation:

$$\lambda_1 = 5 + \frac{1}{10}\lambda_4$$
$$\lambda_2 = 0 + \frac{2}{3}\lambda_1 + \frac{2}{10}\lambda_4$$
$$\lambda_3 = 0 + \frac{1}{3}\lambda_1 + \frac{3}{10}\lambda_4$$
$$\lambda_4 = 0 + \lambda_2 + \lambda_3$$

$$(\lambda_1, \lambda_2, \lambda_3, \lambda_4) = (6.25, 6.667, 5.833, 12.5)$$

---

## Slide n.68 → Title: Step 2 – Workstation utilizations

**Content:**
The workload to each workstation is the mean job arrival rate multiplied by the mean processing time per job which then equals the utilization factor.

| Workstation $i$ | $\lambda_i$ | $E[T_s(i)]$ | $u_i$ | $u_i^2$ | $1-u_i^2$ |
|-----------------|------------|-------------|--------|---------|-----------|
| 1 | 6.250/hr | 0.130 hr | 0.8125 | 0.6602 | 0.3398 |
| 2 | 6.667/hr | 0.130 hr | 0.8667 | 0.7512 | 0.2488 |
| 3 | 5.833/hr | 0.160 hr | 0.9333 | 0.8710 | 0.1290 |
| 4 | 12.50/hr | 0.064 hr | 0.8000 | 0.6400 | 0.3600 |

---

## Slide n.69 → Title: Step 3 – Squared Coefficients of Variation (equazioni)

**Content:**
Squared coefficients of variations of the job inter-arrival times for each workstation:

$$C_a^2(1) = \frac{5}{6.25} + \frac{12.5(0.1)}{6.25}\left[\frac{1}{10}(0.36C_a^2(4)+0.64\times 2.4414)+\frac{9}{10}\right]$$

$$C_a^2(2) = \frac{6.25(0.6667)}{6.6667}\left[\frac{2}{3}(0.3398C_a^2(1)+0.6602\times 1.0355)+\frac{1}{3}\right]$$
$$\quad + \frac{12.5(0.2)}{6.6667}\left[\frac{2}{10}(0.36C_a^2(4)+0.64\times 2.4414)+\frac{8}{10}\right]$$

$$C_a^2(3) = \frac{6.25(0.3333)}{5.8333}\left[\frac{1}{3}(0.3398C_a^2(1)+0.6602\times 1.0355)+\frac{2}{3}\right]$$
$$\quad + \frac{12.5(0.3)}{5.8333}\left[\frac{3}{10}(0.36C_a^2(4)+0.64\times 2.4414)+\frac{7}{10}\right]$$

$$C_a^2(4) = \frac{6.6667(1)}{12.5}\left[1(0.2488C_a^2(2)+0.7512\times 1.7751)+0\right]$$
$$\quad + \frac{5.8333(1)}{12.5}\left[1(0.1290C_a^2(3)+0.8710\times 0.3906)+0\right]$$

---

## Slide n.70 → Title: Step 3 – Squared Coefficients of Variation (soluzione)

**Content:**
Simplified system and solution:

$$C_a^2(1) = 0.0072C_a^2(4) + 1.0112$$
$$C_a^2(2) = 0.1416C_a^2(1) + 0.0270C_a^2(4) + 0.9104$$
$$C_a^2(3) = 0.0405C_a^2(1) + 0.0694C_a^2(4) + 1.0708$$
$$C_a^2(4) = 0.1327C_a^2(2) + 0.0602C_a^2(3) + 0.8699$$

$$\mathbf{c}_a^2 = \begin{pmatrix}1 & 0 & 0 & -0.0072 \\ -0.1416 & 1 & 0 & -0.0270 \\ -0.04045 & 0 & 1 & -0.0694 \\ 0 & -0.1327 & -0.0602 & 1\end{pmatrix}^{-1}\begin{pmatrix}1.0112 \\ 0.9104 \\ 1.0708 \\ 0.8699\end{pmatrix} = \begin{pmatrix}1.0190 \\ 1.0840 \\ 1.1874 \\ 1.0852\end{pmatrix}$$

---

## Slide n.71 → Title: Step 4 – Decomposition

**Content:**
With the determination of arrival rates and squared coefficients of variation, each workstation is analyzed as if it were an isolated workstation:

$$CT(1) = \left(\frac{1.0191+1.0355}{2}\right)\left(\frac{0.8125}{1-0.8125}\right)(0.130) + 0.130 = 0.709\text{ hr}$$
$$WIP_s(1) = 0.709 \times 6.25 = 4.429$$

$$CT(2) = \left(\frac{1.0840+1.7751}{2}\right)\left(\frac{0.8667}{1-0.8667}\right)(0.130) + 0.130 = 1.338\text{ hr}$$
$$WIP_s(2) = 1.338 \times 6.6667 = 8.920$$

$$CT(3) = \left(\frac{1.1874+0.3906}{2}\right)\left(\frac{0.9333}{1-0.9333}\right)(0.160) + 0.160 = 1.927\text{ hr}$$
$$WIP_s(3) = 1.927 \times 5.8333 = 11.243$$

$$CT(4) = \left(\frac{1.0852+2.4414}{2}\right)\left(\frac{0.8}{1-0.8}\right)(0.064) + 0.064 = 0.515\text{ hr}$$
$$WIP_s(4) = 0.5154 \times 12.5 = 6.443$$

---

## Slide n.72 → Title: Step 5 – Factory Performance Measures

**Content:**
- The factory throughput rate is equal to the inflow rate: $TH_s = 5$/hr
- The work in process for the whole factory is the sum of the individual workstation work in process numbers: $WIP_s = 31.03$
- Little's Law yields the mean cycle time: $CT_s = 31.03/5 = 6.206$ hr
  - Notice that $CT_s$ is greater than the sum of the individual workstation cycle times because most jobs visit some of the workstations more than once

---

## Slide n.73 → Title: Exercise – Final network

**Content:**
- Consider a factory that consists of three single-server workstations with service time data reported in the table
- The arrivals from an external source have a mean rate of 10 jobs per hour and a squared coefficient of variation of 1.5
- The topology is shown in the figure
- Compute the system performance measures of throughput, cycle time and work in process for this network

| Workstation $i$ | $E[T_s(i)]$ | $C_s^2(i)$ |
|-----------------|-------------|------------|
| 1 | 0.086 | 1.3521 |
| 2 | 0.110 | 0.8264 |
| 3 | 0.080 | 1.5625 |

**Image reference:** `images05/image73.jpg`

**Image description:** Tabella con i dati delle 3 workstation e schema rete: flusso 10 j/h → WS1; WS1 split $p=3/4$ → WS2 e $p=1/4$ → WS3; WS2 → WS3 → uscita (sistema puramente seriale senza feedback).

---

## Slide n.74 → Title: Solution – Final network

**Content:**
**Tassi di arrivo:**
$$\lambda_1 = 10$$
$$\lambda_2 = \frac{3}{4}\cdot \lambda_1 = 7.5$$
$$\lambda_3 = \lambda_2 + \frac{1}{4}\cdot \lambda_1 = 10$$

**Utilizzi:**
$$u_1 = 10 \cdot 0.086 = 0.86$$
$$u_2 = 7.5 \cdot 0.11 = 0.825$$
$$u_3 = 10 \cdot 0.08 = 0.8$$

**SCV degli arrivi:**
$$c_{a1}^2 = 1.5$$
$$c_{a2}^2 = \frac{3}{4}\cdot c_{d1}^2 + 1 - \frac{3}{4} = \frac{3}{4}\cdot\big((1 - u_1^2)\cdot c_{a1}^2 + u_1^2\cdot c_{s1}^2\big) + 1 - \frac{3}{4} = 1.293$$
$$c_{a3}^2 = \frac{1}{4}\cdot\frac{10}{10}\cdot\left(\frac{1}{4}\cdot c_{d1}^2 + 1 - \frac{1}{4}\right) + 1\cdot\frac{7.5}{10}\cdot c_{d2}^2 = 1.006$$

**Cycle time e WIP per stazione:**
$$CT_1 = \frac{c_a^2 + c_e^2}{2}\cdot\frac{u}{1-u}\cdot E[T_s(1)] + E[T_s(1)] = 0.8394\text{ h}, \qquad WIP_1 = CT_1 \cdot \lambda_1 = 8.394$$
$$CT_2 = \frac{c_a^2 + c_e^2}{2}\cdot\frac{u}{1-u}\cdot E[T_s(2)] + E[T_s(2)] = 0.66\text{ h}, \qquad WIP_2 = CT_2 \cdot \lambda_2 = 4.95$$
$$CT_3 = \frac{c_a^2 + c_e^2}{2}\cdot\frac{u}{1-u}\cdot E[T_s(3)] + E[T_s(3)] = 0.491\text{ h}, \qquad WIP_3 = CT_3 \cdot \lambda_3 = 4.91$$

**Totali:**
$$\mathbf{WIP_{TOT} = 18.254}$$
$$\mathbf{CT_{TOT} = \frac{WIP_{TOT}}{TH} = 1.825}$$

**Image reference:** `images05/image74.jpg`

**Image description:** Schema rete (10 → WS1; WS1 split 3/4 → WS2 e 1/4 → WS3; WS2 → WS3 → uscita) con tabella dati e tutti i calcoli a passi riportati integralmente nel testo. Totali finali: $WIP_{TOT}=18.254$, $CT_{TOT}=1.825$.
