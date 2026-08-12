Type: slides
Chapter: 07
Topic: batch models – batching for transport – batch forming time – batch queue waiting time – batching for setup – batch service – batch line exercise – batch network exercise
Priority: 1
Description: slide ufficiali della professoressa con descrizioni immagini integrate. fonte primaria autorevole.

# Analysis and Management of Production Systems
# Lesson 07: Batch Models

---

## Slide n.01 → Title: Analysis and Management of Production System

**Content:**
Course: Analysis and Management of Production System
Lesson 7: Batch models
Lecturer: Prof. Giulia Bruno — giulia.bruno@polito.it

---

## Slide n.02 → Title: Introduction

**Content:**
- Grouping individual jobs into batches is a strategy frequently used in industry:
  - purpose of **sharing transportation** between workstations (pallet movement)
  - **sharing machine setup** by products of the same time, even though the items are processed individually
  - **multiple service capacity** resource such as ovens (heat treatment, plating processes)

---

## Slide n.03 → Title: Introduction

**Content:**
- The batching phenomenon has an impact on downstream processing stations
- E.g., consider the batch move concept where, say $k$, items are grouped together for the convenience of moving them to a subsequent single unit processing station
  - Items arrive at the next workstation $k$ at a time, so the work station might be idle for a while and then instantaneously have a queue of waiting units
  - Increased cycle times and larger *WIP* levels at the downstream workstation
  - The batch process causes an increased delay because units must wait for the completion of other units before they can be grouped and continue processing

---

## Slide n.04 → Title: Introduction

**Content:**
- Models are developed for various forms of batching, so that the benefits and costs of the grouping process under consideration can be quantified
- For the setup sharing situation, there will be a trade-off between the cycle time increase and the setup time savings due to batching

---

## Slide n.05 → Title: Batching for transport – batch move model structure

**Content:**
- **Batch move model structure:**
  - Items are grouped in batches of size $k$ at the completion of processing at a workstation that processes single units
  - Items wait in the incomplete batch until the proper quantity has been reached
  - The full batch is transported to the next workstation, where they are processed individually
- Basic assumption: transportation time is negligible (if significant, it can be approximated by considering the transporter as a separate workstation)

---

## Slide n.06 → Title: Batching for transport – cycle time components

**Content:**
Cycle time depends on three components:
1. **Batch forming time**
2. **Queue time for batches** (dependent on mean arrival rate of batches and squared coefficient of variation of the inter-arrival batch times)
3. **Processing time delay** due to the individual processing

**Image reference:** `images07/image06.jpg`

**Image description:** Schema del batch move: a sinistra un "Single Unit Server" (freccia arrivo → coda → server → freccia di uscita con batch forming area sotto). Al centro tre batch formati (ciascuno con k=2 elementi, etichettati "Queued Batches"). A destra il secondo "Single Unit Server" con una "Holding Area" e freccia di uscita.

---

## Slide n.07 → Title: Batch Forming Time

**Content:**
- Consider a batch formed by $k$ arriving items
- Let $T_d$ be the random variable denoting the time between departures from the source workstation that are to be batched for transportation to the destination workstation
- The inter-arrival rate of individuals $\lambda(I)$ to the destination workstation in the absence of batching:

$$\lambda(I) = \frac{1}{E[T_d]}$$

---

## Slide n.08 → Title: Batch Forming Time

**Content:**
- The inter-arrival time of batches $T(B)$ is a random variable given by the sum of $k$ individual inter-departure times:

$$T(B) = T_{d,1} + T_{d,2} + \ldots + T_{d,k}$$

- Since the individual inter-departure times are i.i.d.:

$$E[T(B)] = kE[T_d]$$

- The arrival rate of batches to the destination workstation:

$$\lambda(B) = \frac{1}{E[T(B)]} = \frac{1}{kE[T_d]} = \frac{\lambda(I)}{k}$$

---

## Slide n.09 → Title: Batch Forming Time – SCV

**Content:**
- The variance of the batch inter-arrival times at the destination workstation:

$$V[T(B)] = V[T_{d,1}+T_{d,2}+\ldots+T_{d,k}] = kV[T_d]$$

- The squared coefficient of variation of the batch inter-arrival times:

$$C^2[T(B)] = \frac{V[T(B)]}{E[T(B)]^2} = \frac{kV[T_d]}{(kE[T_d])^2} = \frac{C^2[T_d]}{k}$$

---

## Slide n.10 → Title: Batch Forming Time – mean delay

**Content:**
- The delay that an individual item encounters when being placed into a batch depends on its position among the $k$ batched items
- First departing item must wait for $k-1$ items to depart before the batch is ready: $D_1 = T_{d,2}+\ldots+T_{d,k}$
- The second item forming the new batch has to wait for $k-2$ succeeding departures: $D_2 = T_{d,3}+\ldots+T_{d,k}$
- Average delay is the expected value of the sum of all these delays divided by the batch size $k$:

$$E[D] = \frac{(k-1)+(k-2)+\ldots+(1)}{k}E[T_d] = \frac{(k-1)}{2}E[T_d]$$

---

## Slide n.11 → Title: Batch Queue Waiting Time

**Content:**
- The cycle time for the recipient workstation for the batch move situation has two distinct components: the queue time and the service time
- Let $\lambda(B)$ be the arrival rate of the batches to the queue with corresponding squared coefficient of variation $C^2[T(B)]$
- Let the random variable $T_s(B)$ be the service time to process all of the items within the batch:

$$T_s(B) = T_{s,1}(I)+T_{s,2}(I)+\ldots+T_{s,k}(I)$$

---

## Slide n.12 → Title: Batch Queue Waiting Time – batch service time

**Content:**
- The processing times $T_{s,i}(I)$ are i.i.d. random variables with known mean $E[T_s(I)]$ and squared coefficient of variation $C^2[T_s(I)]$
- Thus, the batch service time characteristics:

$$E[T_s(B)] = kE[T_s(I)]$$
$$C^2[T_s(B)] = \frac{C^2[T_s(I)]}{k}$$

- Utilization factor for the workstation:

$$u(B) = \lambda(B)E[T_s(B)] = \frac{\lambda(I)}{k}(kE[T_s(I)]) = \lambda(I)E[T_s(I)] = u(I)$$

---

## Slide n.13 → Title: Batch Queue Waiting Time – CTq identical

**Content:**
- The expected cycle time **in the queue** for individuals in a move batch is **identical** to the cycle time in the queue for the workstation operating in a single item mode:

$$CT_q(B) = \left(\frac{C^2[T_a(B)]+C^2[T_s(B)]}{2}\right)\left(\frac{u(B)}{1-u(B)}\right)E[T_s(B)]$$

$$= \left(\frac{\frac{C^2[T_a(I)]}{k}+\left(\frac{C^2[T_s(I)]}{k}\right)^2}{2}\right)\left(\frac{u(I)}{1-u(I)}\right)kE[T_s(I)]$$

$$= \left(C^2[T_a(I)]+(C^2[T_s(I)])^2\right)\left(\frac{u(I)}{1-u(I)}\right)E[T_s(I)] = CT_q(I)$$

*(Nota: la slide riporta la formula esattamente in questa forma, con il termine $C^2[T_s(I)]$ elevato al quadrato nel passaggio intermedio.)*

---

## Slide n.14 → Title: Batch Processing Time Delay

**Content:**
- The delay $D$ is equal to the item processing time plus the processing times of all items that were part of the batch and are processed before the item in question:

$$D = T_{s,1}+(T_{s,1}+T_{s,2})+\ldots+(T_{s,1}+\ldots+T_{s,k-1})$$
$$= (k-1)T_{s,1}+(k-2)T_{s,2}+\ldots+(1)T_{s,k-1}$$

- The expected value:

$$\frac{E[D]}{k} = \frac{k(k-1)/2}{k}E[T_s] = \frac{(k-1)}{2}E[T_s]$$

---

## Slide n.15 → Title: Total cycle time – batch move from WS i to WS j

**Content:**
- Assume a pure serial system layout with Workstation $i$ sending jobs directly to Workstation $j$ by batch moves of size $k$ and all jobs are processed one-at-a-time at $j$
- The mean system cycle time per job at Workstation $j$ is:

$$\boxed{CT(j) = \frac{(k-1)}{2}E[T_a(i)] + \left(\frac{C^2_d(i)+C^2_s(j)}{2}\right)\left(\frac{u}{1-u}\right)E[T_s(j)] + \frac{(k-1)}{2}E[T_s(j)] + E[T_s(j)]}$$

where the batch formation time after processing at Workstation $i$ is considered part of the cycle time at Workstation $j$.

---

## Slide n.16 → Title: Total cycle time – arrivals already in batch

**Content:**
- There are times in which a batch has already been formed so that the basic arrival rate is in terms of batches to a workstation in which processing is by individual job
- In this case the mean system cycle time per job at the workstation is:

$$\boxed{CT_s = \left(\frac{kC^2_a(B)+C^2_s(I)}{2}\right)\left(\frac{u}{1-u}\right)E[T_s(I)] + \frac{(k+1)}{2}E[T_s(I)]}$$

where the utilization is $u = kE[T_s(I)]/E[T_a(B)]$.

---

## Slide n.17 → Title: Variability of departures – batch move

**Content:**
- Where the batch arrives, if the workstation is busy processing items, the first item will only experience a service time inter-departure delay
- All other inter-departure times for items in the batch are merely separated by service time delays
- The general approach for modeling departures is to approximate them by a renewal process
- Thus, the inter-departure time squared coefficient of variation for individuals for the batch-move server for a single machine workstation is:

$$C^2_d(I) = kC^2_a(B)(1-u^2) + (k-1)(1-u)^2 + u^2C^2_s(I)$$

---

## Slide n.18 → Title: Variability of departures – WS j general

**Content:**
- In the context of a pure serial system layout, with Workstation $i$ sending jobs directly to Workstation $j$ by batch moves of size $k$, the squared coefficient of variation of inter-departures of individuals from workstation $j$ is given by:

$$C^2_d(j) = C^2_d(i)(1-u_j^2) + (k-1)(1-u_j)^2 + u_j^2C^2_s(j)$$

---

## Slide n.19 → Title: Example – batch move, 2 WS in series

**Content:**
- Consider two workstations in series consist of only one machine that process items at a rate of 3 per hour, with a squared coefficient of variation of the inter-arrivals of 2
- The first workstation processes jobs on average in 0.25 hours with SCV of 2
- The second workstation processes jobs on average in 0.25 hours with SCV of 1.5
- The batch size is $k=4$
- Find CT and $C^2_d$ of the second workstation

---

## Slide n.20 → Title: Example – batch move, solution

**Content:**
- Since the SCV of the inter-arrivals and service process of the first workstation are the same, the SCV of the inter-departures will also be the same = 2
- Mean of inter-departure of individuals from first workstation = 1/3
- Utilization factor for the second workstation: $u_2 = 3(0.25) = 0.75$
- Average cycle time per item:

$$CT(2) = \frac{4-1}{2}\left(\frac{1}{3}\right) + \frac{2+1.5}{2}\frac{0.75}{0.25}(0.25) + \frac{4-1}{2}(0.25) + 0.25 = 2.4375 \text{ hr}$$

$$C^2_d(2) = 2(1-0.75^2) + 3(1-0.75)^2 + 0.75^2(1.5) = 1.9063$$

---

## Slide n.21 → Title: Exercise – batch move, 2 WS

**Content:**
- Consider two workstations in series that consist of only one machine
- The items are moved from the first to the second workstation in batches of 10 items
- Both workstations process items at a rate of 1 j/h, with a squared coefficient of variation of processing times of 0.16
- The arrival rate is 0.9 j/h and the inter-arrival time are exponentially distributed
- Find the total CT of the line

---

## Slide n.22 → Title: Exercise – batch move, solution

**Content:**
**Image reference:** `images07/image22.jpg`

**Image description:** Schema del sistema: freccia (ra=0.9 pz/h, Ca=1) → WS M1 (Ce=0.16h, te=1 h/pz, U1=0.90) → batch (K=10 pz) → WS M2 (Ce=0.16h, te=1 h/pz, U2=0.9). Formule: CT(1)=(1+0.16)/2 · 0.9/0.1 · 1 + 1 = 6.22h; Cd²(1)=(1−0.9²)·1 + 0.9²(0.16) = 0.32; CT(2)=(9/2)·(1/0.9)+(0.32+0.16)/2·0.9/0.1·1+(9/2)·1+1 = 12.66h; CT(line)=6.22+12.66=18.88h.

---

## Slide n.23 → Title: Batching for Setup Reduction

**Content:**
- When a single-unit processing workstation must be setup before processing a group of items of the same job type, a batch of size $k$ is formed to spread the batch setup time across $k$ jobs rather than one job
- There are many choices for the batch size for each item and a batch quantity should be chosen that balances the setup time reduction against the increased batching delay as the batching quantity is increased

**Image reference:** `images07/image23.jpg`

**Image description:** Schema batching for setup: a sinistra λ(I) con Ca²(I) → coda → machine; tre batch di k elementi ciascuno in coda; a destra schema setup batch con E[R] C²[R] e E[Ts(I)] Cs²(I) indicati.

---

## Slide n.24 → Title: Batching for Setup Reduction – batch service time

**Content:**
- Items arrive to the workstation one at-a-time with known mean rate $\lambda(I) = 1/E[T_a(I)]$ and known inter-arrival time SCV $C^2_a(I)$
- Each batch has a service time that consists of the **setup time** random variable $R$ plus $k$ individual random services $T_{s,1},T_{s,2},\ldots,T_{s,k}$:

$$E[T_s(B)] = E[R] + kE[T_s(I)]$$
$$V[T_s(B)] = V[R] + kV[T_s(I)]$$

---

## Slide n.25 → Title: Batching for Setup Reduction – SCV and utilization

**Content:**
- The squared coefficient of variation for the batch service time:

$$C^2[T_s(B)] = \frac{V[T_s(B)]}{E[T_s(B)]^2} = \frac{C^2[R]E[R]^2 + kC^2[T_s(I)]E[T_s(I)]^2}{E[T_s(B)]^2}$$

- The utilization factor accounting for the setup time:

$$u = \lambda(I)\frac{E[T_s(B)]}{k} = \lambda(I)\left(\frac{E[R]}{k} + E[T_s(I)]\right)$$

- The cycle time in the queue $CT_q$ is the same as that developed for transport batches.

---

## Slide n.26 → Title: Batching for Setup Reduction – total CT

**Content:**
- The mean cycle time per job at the workstation where a setup operation is performed before any of the individual jobs within each batch are processed:

$$\boxed{CT(I) = \frac{(k-1)}{2}E[T_a(I)] + \left(\frac{\frac{C^2_a(I)}{k}+C^2_s(B)}{2}\right)\left(\frac{u}{1-u}\right)E[T_s(B)] + \frac{(k+1)}{2}E[T_s(I)] + E[R]}$$

where $E[R]$ and $C^2[R]$ are the mean and squared coefficient of variation of the setup operation.

---

## Slide n.27 → Title: Batching for Setup Reduction – departure SCV

**Content:**
- The SCV for the inter-departure times from a workstation that processes jobs one-at-a-time with a batch set-up:

$$C^2[T_d(I)] = kC^2[T_a(B)](1-u^2) + k(1-u)^2 - 1 + \frac{2k(1-u)(E[R]+E[T_s(I)])}{E[T_a(B)]}$$
$$+ \frac{k(E[R]^2(C^2[R]+1) + kE[T_s(I)]^2(C^2[T_s(I)]+1) + 2E[R]E[T_s(I)])}{E[T_a(B)]^2}$$

---

## Slide n.28 → Title: Example – optimal batch size for setup

**Content:**
- Consider finding the batch size $k$ that results in the minimum cycle time for a single product with $E[T_s(I)] = 0.1$ hours, $C^2_s(I) = 1.5$, $E[R] = 0.2$ hours and $C^2[R] = 1$
- Assume that the arrival rate of individual units is $\lambda(I) = 5.666$ per hour ($E[T_a(I)] = 0.1765$ hours), and $C^2_a(I) = 3.0$
- The workstation utilization: $u = \lambda(B)E[T_s(B)] = \frac{5.666}{k}(0.2+0.1k)$
- The feasibility condition: $u < 1$, hence $k \geq 3$

---

## Slide n.29 → Title: Example – SCV of batch service time

**Content:**
- To compute the SCV of the batch service time $C^2[T_s(B)]$, the following variance relationships are used:

$$V[R] = C^2[R]E[R]^2, \quad V[T_s(I)] = C^2[T_s(I)]E[T_s(I)]^2$$
$$V[T_s(B)] = V[R] + kV[T_s(I)]$$

- Then the batch service time (including setup) has a SCV of:

$$C^2[T_s(B)] = \frac{V[R]+kV[T_s(I)]}{(E[R]+kE[T_s(I)])^2}$$

---

## Slide n.30 → Title: Example – table of CT vs batch size k

**Content:**
The following table displays the computed information for each batch size over the range $k \in \{3,\ldots,9\}$. The **optimal batch size occurs at $k=6$** using the minimum $CT_s$ as the criterion.

**Image reference:** `images07/image30.jpg`

**Image description:** Tabella colorata con 7 righe (k=3..9) e 4 colonne: k, u, E[Ts(B)], C²[Ts(B)], CTs. Valori: k=3: u=0.944, E[Ts(B)]=0.5, C²=0.340, CT=6.254; k=4: 0.850, 0.6, 0.278, 2.460; k=5: 0.793, 0.7, 0.235, 1.974; k=6: 0.755, 0.8, 0.203, **1.860** (minimo, evidenziato); k=7: 0.728, 0.9, 0.179, 1.863; k=8: 0.708, 1.0, 0.160, 1.917; k=9: 0.692, 1.1, 0.145, 1.998.

---

## Slide n.31 → Title: Batch Service

**Content:**
- A **batch server** is a processor that can process several jobs simultaneously
- Service cannot start until a full batch is available

**Image reference:** `images07/image31.jpg`

**Image description:** Schema batch service: flusso λ(I) con Ca²(I) → coda individuale → tre batch formati di k elementi → server batch (ovale con k elementi dentro) → freccia di uscita con E[Ts(B)] Cs²(B) indicati.

---

## Slide n.32 → Title: Batch Service – CT formula

**Content:**
- Consider a single-server workstation that processes jobs in fixed batches of size $k$
- Jobs arrive individually and are placed in batches before proceeding into the workstation
- The mean system cycle time per job at the workstation:

$$\boxed{CT_s = \frac{(k-1)}{2}E[T_a(I)] + E[T_s(B)] + \left(\frac{C^2[T_a(B)]+C^2[T_s(B)]}{2}\right)\left(\frac{u(B)}{1-u(B)}\right)E[T_s(B)]}$$

where $E[T_s(B)]$ is the mean batch processing time and $u(B) = \lambda(B)E[T_s(B)]$.

---

## Slide n.33 → Title: Batch Service – departure SCV

**Content:**
- At the end of the processing, the batch is unloaded and the individual items are moved into their subsequent workstations
- The SCV of the inter-departures of individuals from the batch service workstation:

$$C^2_d(I) = kC^2_d(B) + k - 1$$

- Which can be written in terms of the basic workstation characteristics for batches as:

$$C^2_d(I) = k[(1-u^2)C^2_a(B) + u^2C^2_s(B)] + k - 1$$

---

## Slide n.34 → Title: Example – batch service

**Content:**
- Consider a batch-processing workstation in which arrivals occur from another batch server in **batches of size 5** with a mean rate of 3 batches per hour and an SCV of batch inter-arrival times of 0.75
- The SCV of the batch service time is also 0.75 with a workstation utilization of 84%
- The average time each job spends in the workstation:

$$CT = 16.8 + \frac{0.75+0.75}{2} \times \frac{0.84}{1-0.84} \times 16.8 = \mathbf{82.95 \text{ min}}$$

(16.8 min is the service time in minutes obtained by dividing the utilization factor by the arrival rate; the first $(k-1)/2$ term is not used since arrivals were already in batches)

---

## Slide n.35 → Title: Example – batch service, departure SCV

**Content:**
- Since the SCV of the inter-arrival times and the service times are the same, it is also the SCV of the inter-departure times for batches
- The approximation for the inter-departure SCV of individuals:

$$C^2_d(I) = 5(1-0.84^2)(0.75) + 0.84^2(0.75) + 4 = \mathbf{7.75}$$

---

## Slide n.36 → Title: Batch line exercise

**Content:**
- A production line consists of 2 workstations and produces 40 pieces per day with an 8-hour shift; the inter-arrival times are distributed exponentially ($\lambda = 5$ j/h, $C^2_a = 1$)
- **WS1**: 3 parallel machines with a process time of 30 minutes with a standard deviation of 15 minutes ($C^2_s = 0.25$)
- **WS2**: single machine with average process time of 8 minutes, which appears to be very worn and has breakdowns every hour with repair times that are **uniform between 4 and 12 minutes**
- The pieces leaving the line are transferred in **batch of 40 pieces** to a second line located in another plant about 30 km away
- In this plant the line is made up of two single-machine workstations with variable average process times of 8 minutes and 10 minutes respectively
- Calculate the resulting cycle time (excluding the time due only to the transfer)

*(Nota: nella soluzione le quattro workstation sono indicate come WS1 e WS2 della prima linea e WS3 e WS4 della seconda linea; il batch move di k=40 pezzi avviene tra le due linee.)*

---

## Slide n.37 → Title: Solution – Uniform distribution reminder

**Content:**
**Uniform Probability Distribution** (needed for repair time distribution):

$$E(x) = (a+b)/2, \qquad \text{Var}(x) = (b-a)^2/12$$

**Image reference:** `images07/image37.jpg`

**Image description:** Grafico della distribuzione uniforme: asse Y f_X(x) con valore 1/(b-a), asse X con valori a e b. Rettangolo piatto (PDF uniforme) con etichetta "PDF". Valori verticali tratteggiati a x=a e x=b.

---

## Slide n.38 → Title: Solution – WS1 (3 parallel machines)

**Content:**
**Image reference:** `images07/image38.jpg`

**Image description:** Tabella soluzione WS1: Arrival rate λ(I)=5 job/hours; SCV Ca²(I)=1; parallel machines c=3; Service Time E[Ts]=0.5 hours; SCV Cs²(I)=0.25; Utilization u=0.833333. CT=**0.947819 h** (in grassetto); dep SCV Ca²(I)=0.699297. A destra: formule G/G/c per CTq e Cd².

---

## Slide n.39 → Title: Solution – WS2 (single machine with breakdowns)

**Content:**
**Image reference:** `images07/image39.jpg`

**Image description:** Tabella soluzione WS2: Arrival rate λ(I)=5; SCV Ca²(I)=0.699297; parallel machines c=1; Service Time E[Ts]=0.133333 h; SCV Cs²(I)=1; MTBF E[F]=1h; MTTR E[R]=0.133333 h; Var[R]=0.001481 h²; Ce²(R)=0.083333; Availability a=0.882353; Effective service E[Te]=0.151111 h; Effective SCV Ce²(I)=1.112457; Utilization u=0.755556. CT=**0.57422 h**; dep SCV Ca²(I)=0.935155. Batch forming: size k=40; CT=3.9 h (batch forming time aggiunto). A destra la formula Ce² con breakdowns.

---

## Slide n.40 → Title: Solution – WS3 (batch move k=40 da WS2)

**Content:**
**Image reference:** `images07/image40.jpg`

**Image description:** Tabella soluzione WS3: Arrival rate λ(I)=5 j/h; SCV Ca²(I)=0.935155; parallel machines c=1; Service Time E[Ts]=0.133333 h; SCV Cs²(I)=1; Utilization u=0.666667. CT=**6.891354 h**; dep SCV Ca²(I)=5.297308. A destra la formula CT(j) per batch move e Cd²(j).

---

## Slide n.41 → Title: Solution – WS4 e TOTAL CT

**Content:**
**Image reference:** `images07/image41.jpg`

**Image description:** Tabella WS4: Arrival rate λ(I)=5 j/h; SCV Ca²(I)=5.297308; parallel machines c=1; Service Time E[Ts]=0.166667 h; SCV Cs²(I)=1; Utilization u=0.833333. CT=**2.790545 h**. Sotto in evidenza: **TOTAL CT = 11.20394 h** (somma CT WS1+WS2+WS3+WS4 = 0.948+0.574+6.891+2.791).

---

## Slide n.42 → Title: Batch Network Exercise – enunciato

**Content:**
- Consider three workstations:
  - **WS1**: setup-batch processing workstation
  - **WS2**: oven-batch processing workstation
  - **WS3**: single unit server with batch arrivals
- The arrival rate of individuals to WS1 is a Poisson process (SCV=1) with mean rate **5 units per hour**
- The batch size of WS1 is **$k=3$**; the batch forming time is added to the cycle time for WS1
- Items remain in batches until they exit the system; all probabilistic branches are made on batches
- Routing: 2/3 of batches from WS1 → WS2; 1/3 → WS3
- From WS2: 1/4 of batches exit the system; 3/4 → WS3
- At WS3: items are separated and leave as individuals

---

## Slide n.43 → Title: Batch Network Exercise – schema e dati

**Content:**
- The batch setup time has a mean of 12 minutes and a variance of 1080 minutes²
- The individual processing time has a mean of 6 minutes and a variance of 240 minutes²
- The oven batch processing time has a mean of 48 minutes and a service SCV of 0.75
- The mean and standard deviation of the individual processing times (WS3) are 12 and 8.458 minutes

**Image reference:** `images07/image43.jpg`

**Image description:** Schema del batch network: freccia individuale → Batch Form (Size=k) → WS1 Setup Batch (cerchio con coda). WS1 si biforca con p verso WS3 Single Item (con holding area e coda individuale) e con 1-p verso WS2 Oven Batch (con coda di batch). WS2 si biforca con q verso uscita e 1-q verso WS3.

---

## Slide n.44 → Title: Workstation 1 Including Batch Forming Time – start

**Content:**
- The average batch forming time $BT$, to be associated with each individual item:

$$BT_\text{start} = \frac{(3-1)}{2} \cdot \frac{1}{5} = 0.2 \text{ hr}$$

- The arrival rate of batches to WS1: $\lambda_1(B) = 5/3$ per hour
- SCV for the inter-arrival time of batches: $C^2_B[T_a(1)] = C^2_a/k = 1/3$

---

## Slide n.45 → Title: Workstation 1 – batch service time characteristics

**Content:**
- The batch setup time: $E[R] = 12$ min, $V[R] = 1080$ min²
- The individual processing time: $E[T_s(I)] = 6$ min, $V[T_s(I)] = 240$ min²
- Characteristics for processing the entire batch:

$$E[T_{s,1}(B)] = 12 + 3\times 6 = 30 \text{ min} = 0.5 \text{ hr}$$
$$V[T_{s,1}(B)] = 1080 + 3\times 240 = 1800 \text{ min}^2 = 0.5 \text{ hr}^2$$
$$C^2_{s,1}(B) = \frac{0.5}{0.5^2} = 2$$

- Workstation utilization: $u_1 = \lambda_1(B) \times E[T_{s,1}(B)] = (5/3)(0.5) = 0.8333$
- Batch forming time after processing: $BT_\text{end} = \frac{(3-1)}{2} \times 0.1 = 0.1 \text{ hr}$

---

## Slide n.46 → Title: Workstation 1 – CT and departures

**Content:**
- The CT per job at WS1:

$$CT(1) = BT_\text{start} + \frac{\frac{1}{3}+2}{2}\cdot\frac{0.8333}{1-0.8333}\cdot 0.5 + \frac{3+1}{2}(0.1) + 0.2 + BT_\text{end} = 3.616 \text{ hr}$$

- The departing SCV for batches:

$$C^2_{d,1}(B) = (1-0.8333^2)(1/3) + 0.8333^2(2) = 1.491$$

- The two branches going to WS2 and WS3:

$$\lambda_{1\to 2}(B) = \frac{2}{3} \times \frac{5}{3} = 1.111\text{/hr}; \quad C^2_{a,1\to 2}(B) = \frac{2}{3}(1.491)+\frac{1}{3} = 1.327$$

$$\lambda_{1\to 3}(B) = \frac{1}{3} \times \frac{5}{3} = 0.556\text{/hr}; \quad C^2_{a,1\to 3}(B) = \frac{1}{3}(1.491)+\frac{2}{3} = 1.164$$

---

## Slide n.47 → Title: Workstation 2 – Oven Batch Processing

**Content:**
- The oven batch processing time: $E[T_{a,2}(B)] = 0.9$ hours and $C^2_{a,2}(B) = 1.327$
- Utilization: $u_2 = 1.111 \times 0.8 = 0.889$
- The CT:

$$CT(2) = 0.8 + \frac{(1.327+0.75)}{2}\cdot\frac{0.889}{1-0.889}\cdot(0.8) = 7.454 \text{ hr}$$

- The inter-departure time SCV for batches:

$$C^2_{d,2}(B) = (1-0.889^2)\times 1.327 + 0.889^2 \times 0.75 = 0.871$$

- The departure stream going to WS3 is $3/4$:

$$\lambda_{2\to 3}(B) = \frac{3}{4}\times 1.111 = 0.833\text{/hr}; \quad C^2_{a,2\to 3}(B) = \frac{3}{4}(0.871)+\frac{1}{4} = 0.903$$

---

## Slide n.48 → Title: Workstation 3 – Batch-Arrival Individual Service

**Content:**
- Total mean arrival rate from WS1 and WS2:

$$\lambda_3(B) = \lambda_{1\to 3}(B) + \lambda_{2\to 3}(B) = 0.556 + 0.833 = 1.389\text{/hr}$$

- SCV of the arrival stream (weighted average):

$$C^2_{a,3}(B) = \frac{0.556}{1.389}\times 1.164 + \frac{0.833}{1.389}\times 0.903 = 0.4\times 1.164 + 0.6\times 0.903 = 1.007$$

- Individual processing: $E[T_s(I)] = 12\text{ min} = 0.2\text{ hr}$, $\sigma = 8.458\text{ min}$
- Utilization: $u_3 = 3\times 1.389\times 0.2 = 0.833$
- Mean time per job within WS3 (batch arrivals formula):

$$CT(3) = \frac{3\times 1.007 + 0.5}{2}\cdot\frac{0.833}{1-0.833}\cdot 0.2 + \frac{3+1}{2}(0.2) = 2.156 \text{ hr}$$

---

## Slide n.49 → Title: Network performance measures

**Content:**
The throughput rate of individual items equals the arrival rate of 5 jobs per hour. The cycle time is determined by computing the WIP at each workstation, then summing to obtain the system WIP.

| Workstation $i$ | $\lambda_i(I)$ | $CT(i)$ | $WIP(i)$ |
|-----------------|--------------|---------|---------|
| 1 | 5/hr | 3.616 hr | 18.08 |
| 2 | 3.333/hr | 7.454 hr | 24.84 |
| 3 | 4.167/hr | 2.156 hr | 8.98 |

- **Total WIP = 51.9 jobs**
- **Average cycle time for individual jobs = 51.9/5 = 10.38 hours**
