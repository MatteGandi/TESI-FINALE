---
type: slides
chapter: 00
topic: Course description and introduction (aims, learning outcomes, exam, materials, production-system concepts and KPIs)
priority: 1
description: Slide ufficiali della professoressa. Fonte primaria autorevole.
---

# Analysis and Management of Production Systems – Course Description

*Prof. Giulia Bruno — Department of Management and Production Engineering (Politecnico di Torino), giulia.bruno@polito.it*

These are the official introductory slides of the course. They present the course aims, learning outcomes, prerequisites, contents, exam format, materials, schedule, and the foundational concepts used throughout (production systems, performance evaluation, KPIs, and the analysis workflow).

---

## Description

Several courses of the Degree in Management Engineering present the broad theme of the production of goods and services from multiple points of view: technological, plant engineering, economic, operational management, and quality.

The aim of this course is to provide students of the Master's Degree in Management Engineering with complementary knowledge, both through the development of new analysis tools and approaches and through their integration into the perspective of contemporary business — which is characterized by inclusion in globalized and competitive markets, and considers not only traditional concepts of value and cost but also new aspects such as sustainability.

---

## Expected Learning Outcomes

The course aims to develop the ability of students to analyze, evaluate and design a production system — both manufacturing and services — coherently with the company strategy and organization.

This is achieved by learning new technical skills, by creating connections between skills already developed, and by becoming familiar with the most important changes taking place in the production sectors.

---

## Pre-requirements

Adequate knowledge of the topics covered in courses dedicated to Production Systems, Production Planning and Control, and Economics and Business Organization.

---

## Course Purposes (Contents)

The course covers:
- Operations strategy
- Formalization of production processes
- Manufacturing systems modeling and analysis (queueing theory)
- Basic concepts of discrete-event simulation and Industry 4.0

---

## Exam

The exam is a **written exam**, including both numerical exercises and questions on theoretical aspects (qualitative and quantitative). The questions can be open, multiple choice, or true/false. Numerical exercises and theoretical questions can be integrated in the same exercise. During the written exam it is **not possible to consult any support** (formularies, handouts, texts, etc.).

---

## Course Material

- Slides and notes, available online on the course page.
- Suggested reference books:
  - Curry G.L., Feldman R.M., *Manufacturing Systems Modeling and Analysis*, Springer, 2011.
  - Slack N., Lewis N., *Operations Strategy*, Pearson, 2017.
- Additional material: Internet.

---

## Schedule and Contacts

| Day     | Hours       | Type            | Place |
|---------|-------------|-----------------|-------|
| Monday  | 11.30–14.30 | Lesson          | R1b   |
| Tuesday | 11.30–13.00 | Lesson          | R1b   |
| Tuesday | 13.00–14.30 | Lesson/Practice | R1b   |

**Contacts:**
- Lessons — Prof. Giulia Bruno (giulia.bruno@polito.it), Prof. Marco Cantamessa (marco.cantamessa@polito.it)
- Practices — Prof. Valentino Razza (valentino.razza@polito.it)
- Part-time student representative — Martina Agnese (martina.agnese@studenti.polito.it)
- Course page: https://didattica.polito.it/pls/portal30/gap.pkg_guide.viewGap?p_cod_ins=01PPOPH&p_a_acc=2024

A Telegram group is also available to join for the course.

---

## Introduction to Production Systems

**A plant is a space where several machines, of different types, are located.** To produce a product, the flow among the machines of the plant has to be defined.

*Description of the plant-layout figures.* The slides show technical floor plans of a real plant (a ground floor, "Pianta Piano Terreno", and a first floor, "Piano Primo") with many numbered machine positions arranged in different rooms/zones. The second figure overlays arrows on the layout to illustrate the production flow: the path that components follow as they move from machine to machine through the plant (including operations such as galvanic treatment and phosphating, "Trattamento galvanico" and "Bonifica e Fosfatazione"). The message is that the physical arrangement of machines and the routing of material between them together define how a product is made.

### Responsibilities of a Management Engineer

- **Analyze a manufacturing plant**, where a production process is implemented to manufacture one or more final products.
- **Manage personnel and machines** that operate in the plant — respectively controlling and executing production operations.

The course deals only with **discrete production processes**, that is, processes dedicated to the production of distinct units of products, as in sectors such as automotive, electronics, home furniture, and agro-food.

### Three Main Phases for the Analysis and Management of a Production System

- **a) ANALYZE** — the structure of a production process inside a plant, composed of resources (machines) that process the components of the final product according to a production flow.
- **b) EVALUATE** — the performance of the process, using data collected from the resources and applying statistical procedures.
- **c) MANAGE** — the production flows (the physical movements of components from one resource to another), by applying production planning and control procedures.

### What Does "Evaluating Performance" Mean?

1. **Evaluate the production plant structure:** identify the critical points of the structure of the production system.
2. **Evaluate the plant performance:** assess whether the operations are realized at a good level of:
   - **efficiency** (high utilization of resources),
   - **effectiveness** (satisfaction of the product request),
   - **economic convenience** (acceptable revenues from commercializing the product).

### Critical Points and KPIs

**1) Possible critical points:**
- **Bottleneck** — the production resource with the lowest production rate / highest utilization.
- **Critical path** — the longest path from the raw material to the final product, which negatively affects production rates.
- **Unbalanced units** — resources with different production rates.

**2) Example KPIs (Key Performance Indicators):**
- **Throughput** — the number of final products that exit the system per unit of time.
- **Cycle Time** — the time a product remains inside the system.
- **Work In Process (WIP)** — the number of products (or batches) present in the system at the same time.
- **Utilization** — the fraction of time the system/resource is processing a product.

### The Analysis Workflow

- **Step 1.** Describe the production system and identify its elements.
- **Step 2.** Adopt appropriate formal models (qualitative and quantitative) to represent the production system.
- **Step 3.** Estimate the critical points of the system and the values of the KPIs, using quantitative models or simulations.
- **Step 4.** Compare the estimated KPIs with the expected KPIs, evaluating whether the production system is working correctly.

*Description of the workflow diagram.* A block diagram summarizes this logic: the **Demand** enters a block labelled **"Models of manufacturing systems"**, which produces the **estimated key point indicators**. These estimates are then compared (at a junction node) with the separately provided **expected key point indicators**, and the comparison yields the **estimated differences** — the gap that tells whether the system performs as intended.

### Elements of the Production System

*Description of the photo collage.* A slide illustrates the physical elements with photographs: raw material (metal sheets), a collaborative robot arm, a spot-welding machine, a drilling operation with operators, a warehouse with storage racks, a CNC turning/milling operation, an automated guided vehicle (AGV) and a forklift for material handling, finished metal components, and a milling machine. Together these depict the products, resources and handling equipment that make up a plant.

**The course focuses on these elements:**
- **Products** — made of components and raw materials.
- **Operations** — performed to produce products starting from raw materials.
- **Resources** — used to perform the operations.
- **Relationships** — among these entities (products, operations, resources).

---

*End of document – Course description and introduction slides (official course material).*
