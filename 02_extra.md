01) CRITICAL PARAMETERS

# 2.3 Critical Parameters of Production Lines

## 2.3.1 Introduction
This section introduces the **critical parameters** used to analyze the performance of production lines.
These parameters allow us to:
- determine the **best achievable performance** of a system,
- compare optimal conditions with actual factory behavior,
- identify inefficiencies and improvement potential.

The analysis builds on the relationships between **WIP, throughput, and cycle time**.

---

# 2.3.2 Definition of Critical Parameters

Three critical parameters characterize a production line:

## Bottleneck Rate (Rᵦ)
- Defined as the **throughput of the bottleneck workstation**.
- The bottleneck is the workstation with the **lowest capacity**.
- Rᵦ represents the **maximum achievable throughput** of the line.

---

## Raw Process Time (T₀)
- Defined as the **sum of the average processing times** of all workstations.
- Represents the **minimum possible cycle time**.
- No job can exit the system faster than T₀.

---

## Critical WIP (W₀)
- Defined as:
```
W₀ = Rᵦ · T₀
```
- Represents the minimum WIP level required to achieve:
  - maximum throughput,
  - minimum cycle time.

---

# 2.3.3 Example 1 – Balanced Production Line

### System Description
- 4 machines in series
- Each machine has:
  - processing time = 2 hours
  - capacity = 1 / 2 = 0.5 jobs/hour
- No failures, no scrap, immediate transfer

### Critical Parameters
- Bottleneck rate:
```
Rᵦ = 0.5 jobs/hour
```
- Raw process time:
```
T₀ = 2 + 2 + 2 + 2 = 8 hours
```
- Critical WIP:
```
W₀ = 0.5 · 8 = 4 jobs
```

This is a **balanced line**, since all machines have the same capacity.

---

# 2.3.4 Example 2 – Unbalanced Line with Parallel Machines

### System Description
Four workstations in series:
- WS1: 1 machine, 2 h
- WS2: 2 machines, 5 h
- WS3: 6 machines, 10 h
- WS4: 2 machines, 3 h

### Workstation Capacities
Capacity of each workstation is the **sum of machine capacities**:
- WS1: 0.5 jobs/h
- WS2: 0.4 jobs/h
- WS3: 0.6 jobs/h
- WS4: 0.67 jobs/h

### Critical Parameters
- Bottleneck: WS2
```
Rᵦ = 0.4 jobs/hour
```
- Raw process time:
```
T₀ = 2 + 5 + 10 + 3 = 20 hours
```
- Critical WIP:
```
W₀ = 0.4 · 20 = 8 jobs
```

---

# 2.3.5 Industrial Example – Performance Comparison

Given:
- Bottleneck rate: 114 parts/hour
- Raw process time: 33.9 hours
- Critical WIP:
```
W₀ ≈ 3869 units
```

Actual performance:
- Throughput: 71.8 parts/hour
- WIP: 47,600 units
- Cycle time: 663 hours

### Interpretation
- Throughput ≈ 63% of maximum
- WIP ≈ 12 × critical WIP
- Cycle time ≈ 24 × raw process time

The system performs **far from optimal conditions**.

---

# 2.3.6 Relationship Between WIP, CT, and TH

Let:
- W = WIP level

Then:

### Cycle Time
```
CT(W) = T₀            if W ≤ W₀
CT(W) = W / Rᵦ        if W > W₀
```

### Throughput
```
TH(W) = W / T₀        if W ≤ W₀
TH(W) = Rᵦ            if W > W₀
```

---

# 2.3.7 Interpretation of the Curves

- For W ≤ W₀:
  - Throughput increases linearly
  - Cycle time remains minimal

- For W > W₀:
  - Throughput saturates at Rᵦ
  - Cycle time increases linearly with W

This region corresponds to **congestion**.

---

# 2.3.8 Exam-Style Exercise (Solved)

### Given
Three workstations in series with processing times:
- 3 min
- 2 min
- 4 min

### Solution
- Capacities:
  - WS1: 0.33 jobs/min
  - WS2: 0.5 jobs/min
  - WS3: 0.25 jobs/min
- Bottleneck:
```
Rᵦ = 0.25 jobs/min
```
- Raw process time:
```
T₀ = 3 + 2 + 4 = 9 min
```
- Critical WIP:
```
W₀ = 0.25 · 9 = 4.5 jobs
```

### Behavior for W > W₀
- Throughput remains constant at Rᵦ
- Cycle time increases as W / Rᵦ

---

# 2.3.9 Key Takeaways
- Critical parameters define **optimal system performance**.
- Bottleneck determines maximum throughput.
- Excess WIP increases cycle time without increasing throughput.
- Comparing actual vs critical values reveals inefficiencies.

------------------------------------------------------------------------------------------------------------------

02) INTRODUCTION, LITTLE'S LAW & EXERCISES

# 2.1 Introduction to Production System Modeling  
## Little’s Law and Exercises

## 2.1.1 Course Context and Objectives
This section introduces the **analysis and modeling of production systems**.  
It corresponds to **Chapter 2** of the reference textbook and defines the analytical framework used throughout the course.

The adopted approach is **analytical and hierarchical**:
- start from simple systems,
- derive fundamental relationships between KPIs,
- progressively extend the models to more complex systems.

---

# 2.1.2 Modeling Approach

The course follows a **bottom-up strategy**:
1. Single workstation (single machine)
2. Production line (series of workstations)
3. Networks with merging and splitting flows
4. Multiple product types
5. Batch arrivals

Each model is an **approximation** of reality:
- not all real-world elements are modeled,
- operators, transport systems, and detailed behaviors may be abstracted,
- assumptions must be justified by the analysis objectives.

---

# 2.1.3 System Boundaries

The analysis focuses on the **factory system only**:
- jobs arrive at the factory with given parameters,
- jobs follow a routing inside the factory,
- completed jobs exit the system (delivery or storage not analyzed further).

---

# 2.1.4 Basic Definitions

## Jobs
The terms *job*, *item*, and *order* are used interchangeably to indicate a physical entity entering the production system.

## Factory
A factory is composed of multiple **workstations**.

## Workstation
A workstation is a set of **identical machines or operators**:
- same processing parameters,
- parallel operation,
- identical processing time distributions.

## Queue
A physical or logical place where jobs wait when machines are busy.

## Routing
The ordered sequence of workstations visited by a job.

Different product types may follow **different routings** within the same factory.

---

# 2.1.5 Arrival Process

Jobs may arrive:
- individually,
- in batches.

Arrival is characterized by:
- average arrival rate,
- average inter-arrival time,
- probability distribution (often exponential).

These are **input parameters** of the model.

---

# 2.1.6 Processing Times

Processing times:
- are not deterministic,
- follow probability distributions,
- are characterized by mean value and variability.

---

# 2.1.7 Key Performance Indicators (KPIs)

## Cycle Time (CT)
The **cycle time** is the time a job spends inside the system.

Terminology note:
- in Value Stream Mapping this quantity is often called *lead time*,
- in queueing theory and analytical models it is called *cycle time*.

Two notions:
- real cycle time: directly measured in the plant,
- planned cycle time: conservative estimate used for planning and scheduling.

### System vs Workstation Cycle Time
- CTᵢ: cycle time at workstation *i*
- CTₛ: total cycle time of the system

At workstation level:
```
CTᵢ = CTQᵢ + E[TSᵢ]
```

---

## Work In Process (WIP)
WIP is the **average number of jobs inside the system**:
- jobs being processed,
- jobs waiting in queues.

---

## Throughput (TH)
Throughput is the **rate of completed jobs** leaving the system:
- jobs per hour,
- jobs per day.

In steady state:
```
TH = arrival rate
```

---

# 2.1.8 Steady-State Assumption

Performance measures are evaluated in **steady state**:
- after initial transient effects disappear,
- independent of initial system conditions.

Instantaneous values fluctuate due to variability,  
but **average values converge** to steady-state limits.

---

# 2.1.9 Arrival and Departure Functions

Define for job *i*:
- arrival time: aᵢ
- departure time: dᵢ

Define:
- A(t): cumulative arrival function
- D(t): cumulative departure function

The number of jobs in the system at time *t* is:
```
N(t) = A(t) − D(t)
```

---

# 2.1.10 Average Cycle Time

For a time interval [a, b]:

```
CT = (1 / Nₐᵦ) · Σ (dᵢ − aᵢ)
```

---

# 2.1.11 Average WIP

Average WIP over [a, b]:

```
WIP = (1 / (b − a)) · ∫ N(t) dt
```

---

# 2.1.12 Little’s Law

```
WIP = TH · CT
```

Equivalent form:
```
WIP = λ · CT
```

---

# 2.1.13 Exercise 1

**Given:**
- WIP = 25 jobs  
- λ = 4 jobs/hour  
- E[TS] = 14.5 minutes  

**Solution:**
- CT = 25 / 4 = 6.25 hours  
- E[TS] = 0.24 hours  
- CTQ = 6.01 hours  

---

# 2.1.14 Exercise 2

**Given:**
- λ = 10 jobs/day = 0.417 jobs/hour  
- CT₁ = 4.2 hours  
- CT₂ = 5.3 hours  

**Solution:**
- WIP = λ · (CT₁ + CT₂) = 3.96 jobs  

---

# 2.1.15 Key Takeaways
- Steady-state averages are central.
- Little’s Law links WIP, CT, and TH.
- Valid at all system levels.

------------------------------------------------------------------------------------------------------------------

3) PENNY FAB MODEL

# 2.2 Penny Fab Model  
## Single Workstation and Factory-Level Analysis

## 2.2.1 Purpose of the Model
The **Penny Fab Model** is a didactic example used to introduce:
- analytical modeling of production systems,
- performance evaluation using **Little’s Law**,
- the impact of variability and system boundaries.

---

# 2.2.2 Modeling Philosophy
The analytical approach:
- decomposes the factory into simple components,
- models each component separately,
- recomposes the system to analyze global behavior.

This is an approximation of reality and abstracts from operators and transport systems.

---

# 2.2.3 System Boundaries
The analysis focuses only on the factory:
- jobs arrive with known parameters,
- jobs follow a routing,
- completed jobs exit the system.

---

# 2.2.4 Core Definitions

## Workstation
A workstation is a set of identical machines or operators working in parallel.

## Queue
Jobs wait in a queue when machines are busy.

## Routing
The ordered sequence of workstations visited by a job.

---

# 2.2.5 Arrival Process
Jobs may arrive individually or in batches.
Arrival is characterized by the arrival rate λ and its distribution.

---

# 2.2.6 Processing Times
Processing times are random variables with known mean and variability.

---

# 2.2.7 Performance Measures

### Cycle Time (CT)
```
CT = CTQ + E[TS]
```

### Work In Process (WIP)
Average number of jobs inside the system.

### Throughput (TH)
Completed jobs per unit of time.
In steady state:
```
TH = λ
```

---

# 2.2.8 Little’s Law
```
WIP = TH · CT
```

---

# 2.2.9 Key Insights
- Variability generates waiting.
- Waiting dominates cycle time.
- Little’s Law links all KPIs.

---

# 2.2.10 Key Takeaway
The Penny Fab Model shows how simplified analytical models provide deep insight into production system behavior.
