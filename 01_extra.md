1) FLOW PROCESS CHART EXAMPLE

# 1. Flow Process Chart – Example (Paper Production)

## 1.1 Purpose of the Example
This example illustrates how to represent a **manufacturing process** using the **Flow Process Chart** formalism.  
The objective is to translate a textual description into standardized symbols, making reasonable assumptions where information is missing.

> Important: when details are not explicitly stated in the text, **assumptions are allowed** and should be clearly documented near the diagram.

---

# 2. General Assumptions
- The process includes both **internal production** (company forest) and **external sourcing** (supplier).
- Transport activities are included when materials move between physically distinct locations.
- When it is unclear whether activities occur in the same location, **either solution is acceptable**.
- Time data are not provided; however, placeholders for time can be added near symbols.

---

# 3. Raw Material Supply

## 3.1 Sources of Wood
Wood is obtained from two sources:
- Company-owned forest
- External supplier

Two valid representations are possible:
1. Represent forest and supplier as **initial warehouses**
2. Start directly with **transport activities**

Both approaches are acceptable.

## 3.2 Initial Activities
- **Operation**: Cutting trees (internal activity)
- **Operation**: Receiving wood from supplier (treated as an activity for clarity)
- **Transport**: Wood conveyed via artificial channel to storage area

---

# 4. Wood Preparation Phase

## 4.1 Storage
- **Inventory**: Wood storage area

## 4.2 Chipping
- **Transport**: Wood to chipper
- **Operation**: Chipping (standard size: 1 × 2 inches)

## 4.3 Dimensional Quality Control
- **Inspection**: Chip size inspection

### 4.3.1 Flow Splitting
- Chips too large → returned to chipper
- Chips too small → removed from the process
- Conforming chips → proceed to silos

This split can be represented by:
- Multiple outgoing arrows
- Or a single inspection followed by branched flows

---

# 5. Chip Storage and Chemical Treatment

## 5.1 Storage
- **Inventory**: Chip silos

## 5.2 Boiling
- **Transport**: Chips from silos to boiling station
- **Operation**: Boiling in caustic soda and sodium sulfide

## 5.3 Fiber Separation
- **Operation**: Low-pressure discharge vat (fiber separation)

Transport between boiling and separation may be omitted if assumed to occur in the same location.

---

# 6. Fiber Processing

## 6.1 Mechanical Treatment
- **Operation**: Centrifugation
- **Operation**: Pressing

## 6.2 Bleaching
- **Operation**: Bleaching of pulp

---

# 7. Resting Phase

## 7.1 Resting Operation
- **Delay / Waiting**: Pulp resting phase

Although physically stored in a warehouse, this phase is modeled as **waiting**, because resting is an intentional process activity.

Optional:
- **Transport** to resting area
- **Inventory** symbol if storage is emphasized

---

# 8. Paper Production

## 8.1 Pulp Processing
- **Transport**: Pulp to paper machine
- **Operation**: Water removal and compression in steam-heated cylinders
- **Operation**: Drying
- **Operation**: Wrapping into large reels

## 8.2 Storage
- **Inventory**: Reel warehouse (waiting for customer orders)

---

# 9. Final Processing and Delivery

## 9.1 Order Fulfillment
- **Transport**: Reels to cutting/rewinding machine
- **Operation**: Cutting and rewinding into smaller reels

## 9.2 Delivery
- **Transport**: Final delivery to customer

The process typically ends with:
- A **transport** (delivery)
- Or a **warehouse** (finished goods storage)

---

# 10. Notes on Diagram Construction

## 10.1 Symbols Used
- Operation: circle
- Transport: arrow
- Inspection: square
- Inventory / Storage: triangle
- Delay / Waiting: delay symbol

## 10.2 Interpretation Flexibility
- Different numbers of transport activities are acceptable.
- The key requirement is **coherence with the text**.
- If the real process is known, representation should reflect physical reality.
- Otherwise, clearly stated assumptions are sufficient.

---

# 11. Key Takeaway
The Flow Process Chart is a flexible but rigorous formalism.  
Correct representation depends less on a single “right” solution and more on:
- Logical consistency
- Clear assumptions
- Proper use of standard symbols

------------------------------------------------------------------------------------------------------------------------------------------------------------

2) IDEFO EXAMPLE

# 1. IDEF0 – Example  
## Breakfast Distribution in a Hospital Department

## 1.1 Purpose of the Example
This example illustrates how to model a **real operational process** using the **IDEF0 formalism**, applying:
- functional decomposition,
- hierarchical consistency,
- explicit identification of inputs, outputs, controls, and resources (ICOM).

The process is modeled using **no more than two levels of detail**, to clearly demonstrate the hierarchical logic of IDEF0.

---

# 2. Process Description (Textual Summary)

Breakfast is served every morning in a hospital department.  
Breakfast consists of:
- liquid food (milk, tea, coffee),
- dry food (cookies, croissants),
- jams and sugar.

Breakfast is transported using **wheeled cabinets**:
- In the evening, cabinets are filled with dry food.
- In the morning, liquid food is heated in the kitchen and placed in thermos inside the cabinets.
- Breakfast is delivered to patients by distribution staff.
- Cabinets are transported via elevator.
- After delivery, cabinets are brought back to the kitchen and washed for reuse.

---

# 3. Level 0 Diagram – A0

## 3.1 Activity
**A0 – Breakfast Preparation and Distribution**

This diagram represents the **entire process** as a single macro-activity.

### Inputs
- Dry food  
- Liquid food  
- Jams  
- Sugar  

### Outputs
- Breakfast served to patients  
- Clean cabinets  

### Controls
- Preparation instructions  
- Distribution instructions  
- Washing instructions  

### Resources (Mechanisms)
- Cabinets  
- Hospital staff  
- Elevator  
- Dishwasher  
- Kitchen tools  

> Note: Some controls are not explicitly mentioned in the text but are **reasonably assumed**, as allowed in IDEF0 modeling.

---

# 4. Level 1 Diagram – Decomposition of A0

## 4.1 Expanded Activities
Activity **A0** is decomposed into three sub-activities:

- **A1 – Food Preparation**
- **A2 – Breakfast Distribution**
- **A3 – Cabinet Washing**

---

## 4.2 Activity A1 – Food Preparation

### Inputs
- Dry food  
- Liquid food  
- Jams  
- Sugar  

### Output
- Cabinets filled with breakfast  

### Controls
- Preparation instructions  

### Resources
- Preparation staff  
- Cabinets  
- Kitchen tools  

---

## 4.3 Activity A2 – Breakfast Distribution

### Input
- Cabinets filled with breakfast  

### Outputs
- Breakfast served to patients  
- Cabinets to be cleaned  

### Controls
- Distribution instructions  

### Resources
- Distribution staff  
- Elevator  

---

## 4.4 Activity A3 – Cabinet Washing

### Input
- Cabinets to be cleaned  

### Output
- Clean cabinets  

### Controls
- Washing instructions  

### Resources
- Washing staff  
- Dishwasher  

---

# 5. Level 2 Diagram – Decomposition of A1 (Food Preparation)

## 5.1 Expanded Activities
Activity **A1 – Food Preparation** is further decomposed into:

- **A1.1 – Dry Food Preparation**
- **A1.2 – Liquid Food Preparation**

---

## 5.2 Activity A1.1 – Dry Food Preparation

### Inputs
- Dry food  
- Jams  
- Sugar  

### Output
- Cabinets with dry food  

### Controls
- Dry food preparation instructions  

### Resources
- Preparation staff  
- Cabinets  

---

## 5.3 Activity A1.2 – Liquid Food Preparation

### Inputs
- Liquid food  
- Cabinets with dry food  

### Output
- Cabinets with breakfast  

### Controls
- Liquid food preparation instructions  

### Resources
- Preparation staff  
- Kitchen tools  

---

# 6. Consistency Checks Between Levels

IDEF0 requires **strict consistency** across hierarchical levels:

- All inputs of A0 must appear as inputs in at least one lower-level activity.
- All outputs generated at lower levels must be reflected in higher-level diagrams.
- Resources and controls must remain coherent across decompositions.

Example:
- *Clean cabinets* appear as an output of A3 and must therefore be included as an output of A0.

---

# 7. Modeling Notes

- Temporal order can be represented by:
  - output → input connections, or
  - output → control connections.
- Decisions are **not explicitly modeled** in IDEF0.
- Reasonable assumptions are acceptable if explicitly stated.
- The goal is **functional clarity**, not operational timing.

---

# 8. Key Takeaway
This example demonstrates how IDEF0:
- decomposes a real process hierarchically,
- enforces semantic rigor through ICOM logic,
- ensures coherence across abstraction levels,
- supports clear functional understanding of service processes.

------------------------------------------------------------------------------------------------------------------------------------------------------------

3) IDEFO EXERCISE

# 1.3.2 IDEF0 Exercise – Order Fulfillment Process

This exercise shows how to **derive an IDEF0 model step by step** starting from a textual description of a real process.
The example refers to an **order fulfillment process** for the production of a mechanical component.

The goal is to:
- identify activities,
- decompose the process hierarchically,
- correctly classify **Inputs, Controls, Outputs, and Mechanisms (ICOMs)**.

---

## 1.3.2.1 Textual Description of the Process

The process concerns a manufacturing company that:

- receives a **customer request** for a mechanical component,
- prepares an **offer** involving:
  - the technical department,
  - the administrative department,
- receives a **customer order** if the offer is accepted,
- plans and executes production,
- performs **quality control**,
- completes the process with **invoicing and payment**.

The only element physically transformed during the process is the **raw material**, which becomes the **finished product**.

---

## 1.3.2.2 A0 Diagram – Order Fulfillment

### Activity
```
A0 – Order Fulfillment
```

### Inputs
- Raw materials

### Controls
- Customer request
- Customer order

### Outputs
- Finished product
- Invoice

### Mechanisms (Resources)
- Technical department
- Administrative department
- Equipment

---

## 1.3.2.3 Decomposition of A0

The A0 activity is decomposed into two main activities:

```
A1 – Offer Formulation
A2 – Production
```

Logical dependency:
- Production (**A2**) can start only after:
  - the offer is issued,
  - the customer order is received.

---

## 1.3.2.4 A1 – Offer Formulation

### Description
The offer formulation involves cooperation between:
- the **technical department**,
- the **administrative department**.

The offer is based on a preliminary definition of the manufacturing process.

### ICOMs

**Controls**
- Customer request

**Outputs**
- Offer

**Mechanisms**
- Technical department
- Administrative department

There is no physical input transformed in this activity.

---

## 1.3.2.5 Decomposition of A1 – Offer Formulation

A1 is decomposed into three sub-activities:

```
A11 – Process Definition
A12 – Cost Definition
A13 – Offer Formulation
```

---

### A11 – Process Definition

**Controls**
- Customer request

**Outputs**
- Process plan (general description)

**Mechanisms**
- Technical department

---

### A12 – Cost Definition

**Inputs**
- Process plan

**Outputs**
- Cost plan

**Mechanisms**
- Administrative department

---

### A13 – Offer Formulation

**Inputs / Controls**
- Cost plan

**Outputs**
- Offer

**Mechanisms**
- Administrative department

---

## 1.3.2.6 A2 – Production

### Description
Once the offer is accepted and the order is received, the company starts the production process.

### Controls
- Customer order
- Offer

### Inputs
- Raw materials

### Outputs
- Finished product
- Invoice

### Mechanisms
- Technical department
- Administrative department
- Equipment

---

## 1.3.2.7 Decomposition of A2 – Production

A2 is decomposed into the following activities:

```
A21 – Process Plan Definition
A22 – Production Planning
A23 – Raw Material Ordering
A24 – Processing
A25 – Quality Control
A26 – Invoicing
```

---

### A21 – Process Plan Definition

**Controls**
- Offer
- Customer order

**Outputs**
- Detailed process plan

**Mechanisms**
- Technical department

---

### A22 – Production Planning

**Controls**
- Process plan

**Outputs**
- Production plan

**Mechanisms**
- Technical department

---

### A23 – Raw Material Ordering

**Controls**
- Process plan

**Outputs**
- Raw material availability

**Mechanisms**
- Administrative department

---

### A24 – Processing

**Inputs**
- Raw materials

**Controls**
- Production plan

**Outputs**
- Manufactured product

**Mechanisms**
- Technical department
- Equipment

---

### A25 – Quality Control

**Inputs**
- Manufactured product

**Outputs**
- Finished product

**Mechanisms**
- Technical department
- Equipment

---

### A26 – Invoicing

**Controls**
- Finished product

**Outputs**
- Invoice

**Mechanisms**
- Administrative department

---

## 1.3.2.8 Consistency Check

The IDEF0 model is consistent because:
- only **raw materials** are transformed,
- information flows are correctly modeled as controls,
- resources are never transformed,
- outputs of activities are reused coherently as inputs or controls.

---

## 1.3.2.9 Key Takeaways

- IDEF0 starts from a **textual process description**
- Decomposition must preserve:
  - logical precedence,
  - ICOM consistency
- Controls trigger activities but are not transformed
- This exercise illustrates a **complete IDEF0 modeling workflow**

------------------------------------------------------------------------------------------------------------------------------------------------------------

4) IDEFO THEORY

# 1. IDEF0 – Theory

## 1.1 Introduction
IDEF0 is the last formalism introduced in this course.  
It belongs to the **IDEF family** of diagrams, developed within the **ICAM (Integrated Computer Aided Manufacturing)** project.

Different IDEF formalisms exist (IDEF0, IDEF1, IDEF1X, IDEF2, etc.), each designed for specific purposes.  
This section focuses exclusively on **IDEF0**, which is used to build **functional models** of organizations or systems.

---

# 2. Purpose of IDEF0

IDEF0 is used to:
- represent **activities/functions** of a system,
- specify **constraints and controls** between activities,
- describe systems through a **hierarchical decomposition**,
- support functional understanding rather than detailed sequencing.

Compared to previous formalisms, IDEF0 introduces new conceptual elements:
- **controls**
- **resources (mechanisms)**

---

# 3. Key Characteristics

## 3.1 Simple Graphical Language
IDEF0 uses only:
- **boxes** → activities
- **arrows** → relationships

The expressive power comes from the **position** of arrows, not from different symbols.

## 3.2 Textual Emphasis
Each diagram includes:
- a title,
- an identification code (node),
- labeled activities and flows.

## 3.3 Hierarchical Structure
IDEF0 models are **multi-level**:
- high-level diagrams show general functions,
- lower-level diagrams refine activities into more detailed sub-functions.

The model is not a single diagram, but a **set of interconnected diagrams**.

---

# 4. Hierarchical Decomposition Logic

## 4.1 Top-Level Diagram (A0)
- Represents the entire system as **one single activity**.
- This activity is labeled **A0**.

## 4.2 Lower-Level Diagrams
- The activity A0 is decomposed into activities A1, A2, A3, …
- Each of these activities can be further decomposed:
  - A1 → A11, A12, A13
  - A4 → A41, A42, A43

Each diagram explicitly references its **parent activity**, ensuring traceability.

---

# 5. Activity Representation

## 5.1 Activity Box
- Represents a function or activity.
- Labeled with a verb or short description.
- Identified by a unique number in the lower-right corner.

### Constraint
- A maximum of **six activities per diagram** is allowed.
- If more are needed, further decomposition is required.

---

# 6. Arrow Semantics (ICOM Framework)

Each activity is connected by **four types of arrows**, depending on their position.

## 6.1 Input (Left)
- Enters from the **left side**.
- Represents what is **consumed or transformed** by the activity.
- Inputs are modified by the activity.

## 6.2 Output (Right)
- Exits from the **right side**.
- Represents the **result** produced by the activity.

## 6.3 Control (Top)
- Enters from the **top**.
- Represents constraints, rules, or documents.
- Controls are **not consumed**.
- Examples:
  - manuals,
  - production plans,
  - customer requirements.

## 6.4 Resource / Mechanism (Bottom)
- Enters from the **bottom**.
- Represents resources that enable the activity:
  - machines,
  - tools,
  - people,
  - departments.
- Resources are not consumed, only their **time** is used.

---

# 7. Input vs Control: Key Concept

- **Input**: transformed by the activity and becomes part of the output.
- **Control**: consulted but not modified.

Example:
- A work plan:
  - input for a *design* activity (it is modified),
  - control for a *production* activity (it is only consulted).

---

# 8. Parallel Activities

Parallel execution can be represented by:
- connecting the **output** of one activity to the **controls** of multiple activities,
- or by splitting outputs into multiple flows.

This indicates that activities can start independently once a prerequisite output is available.

---

# 9. Examples of Activity Relationships

## 9.1 Sequential Physical Processing
- Drilling → Polishing
- Output of drilling (drilled plate) becomes input of polishing.
- Same control (work cycle) can apply to both activities.

## 9.2 Design vs Production
- Design activity outputs a **work plan**.
- Production activity uses:
  - raw materials as input,
  - work plan as control,
  - machines and operators as resources.

---

# 10. Representing Alternatives (No Decision Symbol)

IDEF0 does **not** include explicit decision symbols.

Alternative outcomes are represented by:
- multiple outputs exiting the same activity.

Example:
- Book received:
  - correct → cataloging activity,
  - incorrect → return to vendor.

The branching is implicit in the outputs.

---

# 11. Modeling Complex Systems

IDEF0 diagrams can include:
- multiple activities,
- several interacting documents,
- departments modeled as resources,
- documents flowing as inputs, outputs, or controls.

The decomposition logic keeps diagrams readable despite complexity.

---

# 12. Advantages of IDEF0

- Clear functional representation.
- Easy to understand even for non-experts.
- Strong support for hierarchical reasoning.
- Useful for:
  - system understanding,
  - responsibility allocation,
  - cost analysis (costs can be aggregated bottom-up).

---

# 13. Key Takeaway
IDEF0 is a **functional modeling formalism** focused on:
- what activities do,
- what they need,
- what constrains them,
- and what they produce.

Its hierarchical nature makes it especially effective for analyzing complex systems at multiple levels of abstraction.

------------------------------------------------------------------------------------------------------------------------------------------------------------

5) EXTRA INTRO FORMALISMS & FLOW PROCESS CHART THEORY

# 1. Introduzione: perché servono i formalismi nel process modeling

## 1.1 Problema di fondo: comunicazione tra persone con background diversi
Nelle aziende, molte persone collaborano su processi e sistemi con linguaggi, esperienze e modelli mentali diversi. Descrivere un processo solo in forma narrativa può generare ambiguità interpretative. I formalismi servono a fornire un linguaggio condiviso e non ambiguo per la rappresentazione dei processi.

## 1.2 Metafora dello “swing”
La metafora dello swing evidenzia come ogni attore coinvolto in un progetto possa interpretare in modo diverso lo stesso requisito. Il risultato finale rischia quindi di non corrispondere alle reali esigenze dell’utente finale. L’uso di formalismi standard riduce tali fraintendimenti.

# 2. Product Lifecycle Management (PLM)

## 2.1 Definizione
Il Product Lifecycle Management descrive l’intero ciclo di vita di un prodotto, che include pianificazione, sviluppo, produzione, supporto e fine vita. Il ciclo è spesso circolare, poiché materiali e componenti possono essere riutilizzati.

## 2.2 Implicazioni per il process modeling
In ogni fase del PLM esistono processi che devono essere descritti e analizzati. La scelta del formalismo dipende dal tipo di processo e dal livello di dettaglio richiesto.

# 3. Definizione di processo
Un processo è un insieme di attività collegate che trasformano input in output. La corretta rappresentazione richiede un equilibrio tra visione d’insieme e dettaglio operativo.

# 4. Tipologie di processi
I processi possono essere classificati in information processes, physical processes e functional processes. A ciascuna categoria corrispondono formalismi più o meno adatti.

# 5. Formalismi per Information Processes

## 5.1 Flowchart
Il flowchart rappresenta in modo semplice la sequenza delle attività e le decisioni. Utilizza simboli standard come attività, decisioni e flussi.

## 5.2 UML Activity Diagram
Gli UML Activity Diagram estendono i flowchart introducendo il concetto di parallelismo tramite fork e join, permettendo una rappresentazione più espressiva.

## 5.3 BPMN
La Business Process Model and Notation offre una notazione più ricca, includendo messaggi, eventi e gateway complessi. È particolarmente adatta alla modellazione di processi di business strutturati.

# 6. Formalismi per Physical Processes

## 6.1 Flow Process Chart
Il Flow Process Chart è utilizzato per rappresentare flussi materiali e produttivi. Si basa su cinque simboli principali: operation, transport, delay, inventory e inspection.

## 6.2 Utilizzo As-Is e To-Be
Questo formalismo consente di descrivere lo stato attuale del processo e di confrontarlo con uno stato futuro migliorato, supportando l’analisi delle inefficienze.

# 7. Esempio: Cookie Factory
L’esempio della cookie factory mostra come il Flow Process Chart permetta di individuare punti critici del processo produttivo, come elevati tassi di scarto, e di ipotizzare interventi di miglioramento.

# 8. Conclusione
I formalismi di process modeling sono strumenti fondamentali per garantire chiarezza, coerenza e condivisione nella descrizione dei processi. La scelta del formalismo corretto dipende dal contesto applicativo e dagli obiettivi dell’analisi.

------------------------------------------------------------------------------------------------------------------------------------------------------------

6) EXTRA VSM EXERCISE

# 1. Value Stream Mapping – Exercise (Firm TWI)

## 1.1 Objective of the Exercise
This exercise applies the **Value Stream Mapping (VSM)** formalism to a real‑like industrial case.  
The goal is to:
- translate a textual description into a VSM diagram,
- identify material flows, information flows, and inventories,
- compute lead time and value‑added time,
- justify modeling assumptions.

---

# 2. Company Context

## 2.1 Firm Description
- **Firm:** TWI  
- **Product:** Steering arms for tractors  
- **Working calendar:**  
  - 20 working days per month  
  - 2 shifts per day  
  - 8 hours per shift  
  - 2 breaks of 15 minutes per shift  

This information is used to compute **operator availability**.

---

# 3. Customer Information

## 3.1 Demand and Logistics
- Monthly demand: **24,000 units**
- Shipments: **once per day by truck**
- Purchase forecast: **60 days**
- Firm orders: **2 weeks before delivery**

---

# 4. Production Control and Planning

## 4.1 Internal Planning
- Weekly production schedule
- Weekly orders to suppliers
- Daily shipping plan for logistics

Information flow assumptions:
- External information exchanges are automated (ERP/MRP)
- Internal scheduling involves human intervention (manual information flow)

---

# 5. Supplier Information

## 5.1 Suppliers
Two different suppliers provide raw materials:
1. **Michigan Steel** – steel bars
2. **Indiana Casting** – raw joints

Common supplier characteristics:
- Deliveries: **2 times per month by truck**
- Guaranteed initial stock: **20 days**

Suppliers can be modeled:
- separately (recommended),
- or merged if parameters are identical.

---

# 6. Material Flow – Technological Processes

## 6.1 Parallel Initial Processes

### Bar Cutting
- Cycle time: **15 s**
- Changeover time: **–**
- Uptime: **100%**
- Operators: **1**
- Operator availability: **27,000 s/shift**
- Inventory before process: **20 days**

### Joint Finishing
- Cycle time: **30 s**
- Changeover time: **2 h**
- Uptime: **100%**
- Operators: **1**
- Operator availability: **27,000 s/shift**
- Inventory before process: **20 days**

These two processes are executed **in parallel**.

---

## 6.2 Welding Operations

### First Welding
- Cycle time: **30 s**
- Changeover time: **1 h**
- Uptime: **90%**
- Operators: **1**
- Inventory before process: **5 days**

### Second Welding
- Cycle time: **30 s**
- Changeover time: **1 h**
- Uptime: **80%**
- Operators: **1**
- Inventory before process: **3 days**

---

## 6.3 Subsequent Processes

### Boring
- Uptime: **100%**
- Operators: **1**
- Inventory before process: **3 days**

### Painting (Outsourced)
- External process
- Lead time: **2 days**
- Considered **non‑value‑added**
- Inventory before process: **5 days**

### Assembly
- Cycle time: **195 s**
- Changeover time: **10 min**
- Uptime: **100%**
- Operators: **6**
- Inventory before process: **6 days**

### Shipping
- Inventory before shipping: **4 days**
- Transport to customer: **daily by truck**

---

# 7. Information Flow Representation

## 7.1 External Information Flows (Electronic)
- Customer → Company:
  - 60‑day forecast
  - Bi‑weekly firm orders
- Company → Suppliers:
  - Weekly orders

## 7.2 Internal Information Flows (Manual)
- Production control → processes:
  - Weekly production schedule
- Production control → shipping:
  - Daily shipping plan

The internal system can be labeled as **MRP**.

---

# 8. Timeline Construction

## 8.1 Non‑Value‑Added Time (Upper Timeline)
- Initial inventories: **20 days**
- Post‑cutting inventory: **5 days**
- Post‑welding inventories: **3 days**
- Pre‑painting inventory: **5 days**
- Painting (outsourced): **2 days**
- Pre‑assembly inventory: **6 days**
- Pre‑shipping inventory: **4 days**

## 8.2 Value‑Added Time (Lower Timeline)
- Bar cutting / joint finishing: **max(15 s, 30 s)**
- First welding: **30 s**
- Second welding: **30 s**
- Assembly: **195 s**

---

# 9. Performance Indicators

## 9.1 Total Lead Time
- **Total production lead time:** ≈ **48 days**

## 9.2 Total Value‑Added Time
- Sum of processing times only (seconds)
- Negligible compared to total lead time

---

# 10. Modeling Notes and Assumptions
- Parallel processes use the **maximum processing time** in the timeline.
- Outsourced processes are treated as **non‑value‑added**.
- Inventories may be merged or separated depending on interpretation.
- Assumptions are acceptable if explicitly stated.

---

# 11. Key Takeaway
This exercise shows how Value Stream Mapping:
- reveals the dominance of non‑value‑added time,
- supports comparison between current and future states,
- provides a structured basis for Lean improvement decisions.

------------------------------------------------------------------------------------------------------------------------------------------------------------

7) EXTRA VSM THEORY

# 1. Value Stream Mapping (VSM) – Theory

## 1.1 Introduction
Value Stream Mapping (VSM) is the second formalism introduced for representing **material processes**.  
Although it primarily focuses on material flows, it also allows the representation of **high-level information flows** between:
- the company,
- its suppliers,
- its customers,
- and internal production control.

VSM was introduced in the 1980s by Japanese engineers working at **Toyota** and is a core tool of **Lean Manufacturing**.

---

# 2. Lean Philosophy Context

## 2.1 Lean Manufacturing
Lean Manufacturing is a production philosophy aimed at:
- reducing waste,
- eliminating non-value-added activities,
- improving overall process efficiency.

## 2.2 Role of Value Stream Mapping
Value Stream Mapping is a **diagnostic tool** used to:
- distinguish value-added vs non-value-added activities,
- visualize the entire production process at a high level,
- identify improvement opportunities.

---

# 3. Purpose of Value Stream Mapping

VSM is used to:
- represent the **current state** of a production system,
- analyze value-added and non-value-added activities,
- design and compare a **future state** with improved performance.

This logic is analogous to the *As-Is* and *To-Be* comparison previously introduced with the Flow Process Chart.

---

# 4. Structure of a Value Stream Mapping Diagram

A Value Stream Mapping diagram is divided into **three main sections**:

## 4.1 Central Section – Material Flow
- Represents the flow of materials inside the company.
- Starts from raw material arrival and ends with delivery to the customer.
- Includes only **technological processes** (e.g. cutting, welding, milling).
- Shows inventory accumulation points.

## 4.2 Upper Section – Information Flow
- Represents high-level information exchanges.
- Includes:
  - orders,
  - forecasts,
  - production planning and scheduling.
- Does not describe detailed information processes (other formalisms are used for that).

## 4.3 Lower Section – Timeline
- Represents time consumption across the process.
- Divided into:
  - **value-added time** (processing),
  - **non-value-added time** (waiting, inventory, transport).
- Used to compute total production lead time and total value-added time.

---

# 5. Key Characteristics of VSM

## 5.1 High-Level Representation
- Shows the whole process without detailing individual tasks.
- Complements analytical and quantitative models used later.

## 5.2 Waste Identification
- Helps identify where waste occurs.
- Does not directly identify causes, but highlights critical areas.

## 5.3 Common Language
- Provides a shared representation of production processes.
- Widely used in manufacturing and logistics contexts.

## 5.4 Link Between Material and Information Flows
- One of the few formalisms that explicitly connects material and information flows.

## 5.5 Qualitative but Time-Aware
- Mainly qualitative.
- Includes time information sufficient to compute lead times and efficiency indicators.

---

# 6. Main Symbols in Value Stream Mapping

## 6.1 External Entities (Supplier / Customer)
- Represented by an external factory symbol.
- Used for suppliers and customers.

### Data Box (External)
Contains information such as:
- order frequency,
- delivery frequency,
- lot size,
- material characteristics.

---

## 6.2 Process
- Represented by a rectangular box.
- Refers to **technological processes**, not entire business processes.

### Data Box (Process)
Includes:
- **Cycle Time (CT)**: processing time only (not waiting or setup).
- **Changeover Time (CO)**: setup time.
- **Uptime**: percentage of time the machine is operational.
- **Shifts / operator availability**.
- **Number of operators** (if manual activation is required).

Note:
In VSM, *cycle time* means only **effective processing time**, not total lead time.

---

## 6.3 Operators
- Represented by a specific operator icon.
- Indicates manual operation of the process.
- The number of operators is specified.

---

## 6.4 Inventory
- Represented by a triangle.
- Indicates accumulation points (buffers).
- Usually placed before processes.

Inventory data can be expressed as:
- average number of items,
- or average waiting time.

---

## 6.5 Material Flow Arrows

### Internal Flow (Push System)
- Represented by a **solid arrow**.
- Items move to the next process regardless of downstream status.

### External Flow
- Represented by a **white arrow**.
- Used between supplier–company and company–customer.

Transport mode (truck, ship, train, plane) and frequency can be specified.

---

# 7. Push vs Pull Systems

## 7.1 Push System
- Production is triggered upstream.
- Items are sent forward regardless of downstream congestion.
- This course focuses mainly on push systems.

## 7.2 Pull System
- Downstream stations authorize upstream production.
- Represented with different symbols (not covered here).

---

# 8. Information Flow Representation

## 8.1 Manual Information Flow
- Represented by a straight arrow.
- Involves human interaction (calls, emails, meetings).

## 8.2 Electronic Information Flow
- Represented by a lightning arrow.
- Fully automated (ERP systems, forecasting tools).

Each arrow is labeled with the type of information exchanged
(e.g. monthly orders, weekly scheduling).

---

# 9. Timeline Interpretation

## 9.1 Structure
- Lower part: **value-added time**.
- Upper part: **non-value-added time**.

## 9.2 Interpretation
- Waiting, transport, and inventory times are non-value-added.
- Processing times are value-added.

## 9.3 Performance Insight
- Often, total lead time is dominated by non-value-added time.
- This highlights improvement potential.

Example:
- Total production time: 14 days.
- Total value-added time: ~500 seconds.

---

# 10. Method to Build a Value Stream Map

1. Identify technological processes.
2. Add suppliers and customers with data boxes.
3. Define material flow and inventories.
4. Specify transport modes and frequencies.
5. Insert the timeline and compute times.
6. Add information flows.
7. Analyze current state.
8. Design and compare future state.

---

# 11. Key Takeaway
Value Stream Mapping is a powerful Lean tool that:
- visualizes the entire production system,
- highlights inefficiencies,
- links material and information flows,
- supports structured process improvement.

