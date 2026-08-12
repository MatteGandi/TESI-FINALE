Type: slides
Chapter: 08
Topic: discrete event simulation – DES – classificazione modelli – FlexSim – source/queue/processor/sink – dashboard – transient vs steady state – Penny Fab ONE e TWO – variability
Priority: 1
Description: slide ufficiali della professoressa con descrizioni immagini integrate. fonte primaria autorevole.

# Analysis and Management of Production Systems
# Lesson 08: Discrete Event Simulation

---

## Slide n.01 → Title: Analysis and Management of Production System

Course: Analysis and Management of Production System — Lesson 8: Discrete event simulation
Prof. Giulia Bruno — Department of Management and Production Engineering — giulia.bruno@polito.it

---

## Slide n.02 → Title: Definition of simulation

> "The process of designing a model of a real system and conducting experiments with this model for the purpose either of understanding the behavior of the system or of evaluating various strategies (within the limits imposed by a criterion or set of criteria) for the operation of the system."
> — *Shannon, R. E. 1975 – Systems Simulation – The Art and Science, Prentice-Hall.*

**In other words… Create a tool to do many test**

---

## Slide n.03 → Title: Definition of simulation

- **Simulation is the imitation of a system**
  - Based on knowledge or assumptions about the operation of the system
  - Used to monitor or predict the behavior of the system
- **Simulation is performed using a model**
  - An abstraction of the real system
  - Contains all the assumptions needed to solve a problem:
    - Algorithmic (sequence of steps)
    - Mathematical (equations)
    - Logical (conditions)
  - The model can be "run" to observe the system

---

## Slide n.04 → Title: Application areas

Simulation is applied in many engineering domains.

**Image reference:** `images08/image04.jpg`

**Image description:** Sei immagini di applicazioni reali della simulazione: ingranaggio con analisi FEM (mappa di sforzo a colori); componente meccanico a vasca con mappa di stress; portiera/carrozzeria auto con mappa termica/strutturale; sistema automatizzato di magazzino con conveyors e scaffalature 3D; operatore con braccio robotico in cella di lavoro; linea di robot industriali arancioni su layout di fabbrica.

---

## Slide n.05 → Title: Steps of a simulation

**Image reference:** `images08/image05.jpg`

**Image description:** Flowchart dei passi di una simulazione (due righe). Riga superiore: Problem formulation → Set objectives and plan → Conceptual model → Collect data. La freccia scende verso "Create simulation model". Riga inferiore (da destra a sinistra): Create simulation model → Experimental design → Production runs & analysis → Documentation & report. Sono indicati due cicli: **Validation** (freccia diagonale da Create simulation model verso Conceptual model) e **Verification** (cappio su Create simulation model).

- **Verification**: Writing a correct program
- **Validation**: Creating a correct model

---

## Slide n.06 → Title: Classification of Simulation types

**Image reference:** `images08/image06.jpg`

**Image description:** Albero gerarchico: radice "Model" → due rami "Deterministic" e "Stochastic"; ciascuno si divide in "Static" e "Dynamic"; ogni "Dynamic" si divide a sua volta in "Continuous" e "Discrete" (i nodi Continuous/Discrete sono evidenziati in azzurro).

---

## Slide n.07 → Title: Classification – Deterministic vs Stochastic

**Image reference:** `images08/image07.jpg`

**Image description:** Confronto in due colonne con uno schema di run per ciascuna.
- **DETERMINISTIC**: "Simulation models that contain no random variables are classified as deterministic. Deterministic models have a known set of inputs which will result in an unique set of outputs." Schema: gli input `u_1, u_2, …, u_n` sono numeri reali; due run identici (1 e 2) applicano le stesse funzioni `f_1(u), f_2(u), …, f_m(u)` e producono output uguali → `y_1 = y_2`.
- **STOCHASTIC**: "A stochastic simulation model has one or more random variables as inputs. Random inputs lead to random outputs. In a stochastic simulation, the output measures must be treated as statistical estimates of the true characteristics of the system." Schema: gli input `U_1, U_2, …, U_n` sono variabili stocastiche; due run (1 e 2) con le stesse funzioni `f_1(U), …, f_m(U)` producono output diversi → `y_1 ≠ y_2`.

---

## Slide n.08 → Title: Classification – Static vs Dynamic

**Image reference:** `images08/image08.jpg`

**Image description:** Confronto in due colonne.
- **STATIC**: "A static simulation model, sometimes called a Monte Carlo simulation, represents a system at a particular point in time." Immagine: analisi FEM di una struttura statica con mappa di colori e scala dei valori (Nodes/Elements).
- **DYNAMIC**: "Dynamic simulation models represent systems as they change over time." Immagine: chip/componente elettronico con mappa termica-elettromagnetica dinamica a colori.

---

## Slide n.09 → Title: Classification – Discrete vs Continuous

**Image reference:** `images08/image09.jpg`

**Image description:** Confronto in due colonne con grafico variabile di stato vs tempo.
- **DISCRETE**: "A discrete model is one in which the state variable(s) change only at a discrete set of points in time." Esempio: numero di clienti in coda. Grafico a gradini (step function) con valori interi 1, 2, 3.
- **CONTINUOUS**: "A continuous model is one in which the state variable(s) change continuously over time." Esempio: temperatura della macchina. Grafico a curva continua con picchi e valli.

---

## Slide n.10 → Title: Discrete Event Simulation (DES)

- Used to model systems that **change state** at **discrete points** in time as a result of specific **events**
- **Example of events:**
  - Order/part arrival
  - Product movements
  - Process start/finish
  - Machine breakdowns/repairs
- **Example of states:**
  - Machines: processing, idle, setup, blocked, down
  - Queues: empty, full
  - Operators: utilized, idle
  - Transports: travelling, loading, unloading

---

## Slide n.11 → Title: PROS-CONS of SIMULATION

**Image reference:** `images08/image11.jpg`

**Image description:** Due riquadri con icone animali. Coniglio verde (PROS) e tartaruga viola (CONS).
- **PROS**: Flexibility; Manipulate time; Improve understanding of system; Answer "what-if" questions; Model large and complex systems; Study problems with less danger and lower costs; Study new designs without interrupting real system; Study new designs without needing extra resources.
- **CONS**: More expensive than analytical model; Time consuming; Each model refers to a single family of problems; The result is not an optimal solution.

---

## Slide n.12 → Title: FlexSim simulation software

- **Discrete Event Simulation tool**
- Developed by *FlexSim Software Products Inc.*
- Programming environment that can reproduce any process or production environment and analyze all aspects of management

**Image reference:** `images08/image12.jpg`

**Image description:** A sinistra un esempio di codice (script tipo Python per scrivere un albero/AST). A destra screenshot dell'interfaccia FlexSim: Main menu in alto; Library a sinistra (Fixed Resources: Source, Queue, Processor, Sink, Combiner, Separator, MultiProcessor, Rack, BasicFR; Task Executers: Dispatcher, TaskExecuter, Operator, Transporter, Elevator, Robot, Crane, ASRSvehicle, BasicTE; Travel Networks; Conveyors; Visual); area 3D con un layout di esempio (Stamping1, Queue2, Punching, Queue5). In alto a destra il logo FlexSim.

---

## Slide n.13 → Title: FlexSim simulation software (features)

- Easy modeling
- 3D graphic vision
- High object customization
- Possibility to set the path and the activities that the various entities must follow and execute
- Possibility to create an interface that makes the insertion possible from input of the variables characterizing the objects and displaying all the output statistics requested by the user

**Image reference:** `images08/image13.jpg`

**Image description:** Composizione di schermate FlexSim sovrapposte in prospettiva, con un oggetto 3D (conveyor/nastro azzurro) che esce dallo schermo, a illustrare la vista grafica tridimensionale del software.

---

## Slide n.14 → Title: Download – current version

FlexSim Express scaricabile da https://www.flexsim.com/flexsim/ — version 19.0.2 (2019).

**Image reference:** `images08/image14.jpg`

**Image description:** Sequenza guidata di download in 4 passi annotati: (1) "Go to FlexSim website and Click on FREE DOWNLOAD" (confronto FlexSim Express, max 30 oggetti, vs FlexSim, oggetti illimitati); (2) "Click on Create a new FlexSim Account and Start the Registration"; (3) "After Completing the Registration the Download Link will appear – Click Download under Download FlexSim Express" (Version 19.0.2, Size 1.2 GB); (4) "Open the Downloaded File. Select Accept and Click on Install" (FlexSim 2019 Installation, accettazione License Agreement).

---

## Slide n.15 → Title: FlexSim Terminology

- **MODEL**: a collection of FlexSim objects representing an actual system — *with just enough detail to answer the questions you are concerned with*
- **OBJECT**: a building block with inherited behaviour, and user-definable **attributes**, **variables**, and **visual properties**
- **FLOWITEM**: the entity that flows through a model such as a product, customer, paperwork, phone call, etc.

**Image reference:** `images08/image15.jpg`

**Image description:** Schema con riquadro rosso "MODEL" che contiene un box azzurro "OBJECTS" con frecce verso oggetti 3D di una linea (conveyor, macchine/processori, operatore). Frecce verdi indicano i "FLOWITEMS" che si muovono attraverso gli oggetti. In alto logo FlexSim e Politecnico di Torino.

---

## Slide n.16 → Title: Flexsim Environment

**Image reference:** `images08/image16.jpg`

**Image description:** Screenshot annotato dell'ambiente FlexSim con etichette colorate: MAIN MENU (barra superiore), SIMULATION EXECUTION (Reset/Run/Stop/Step + Run Time/Run Speed), LIBRARY (pannello sinistro con Fixed Resources, Task Executers, Travel Networks, ecc.), MODEL BUILDING (barra strumenti in alto a destra), QUICK PROPERTIES (pannello destro View/View Settings), 3D VIEW (area centrale griglia).

Legenda pulsanti:
- **Reset**: destroy FlowItems in the model and reset objects
- **Run**: run simulation at run speed
- **Stop**: stop simulation at current time
- **Step**: step to the next event

---

## Slide n.17 → Title: Simulation execution

- Create a new model – Open a model – Save current model
- In the **Execute** menu you have the simulation execution commands and the "accelerators" (shortcut) keys to control simulation execution
- **Run Time**: see the current run time and set a simulation stop time
- **Run Speed** slider: control run speed (it has no effect on the simulation results)

Shortcuts: Reset = Ctrl+Left; Run = Ctrl+Space; Stop = Ctrl+Space; Step = Ctrl+Right; Increase Run Speed = Ctrl+Up; Decrease Run Speed = Ctrl+Down.

---

## Slide n.18 → Title: Object Port Connections

**Image reference:** `images08/image18.jpg`

**Image description:** Schemi delle connessioni tra porte.
- **OUTPUT → INPUT Ports**: "Output-to-Input port connections defines possible FlowItem routes to/from Fixed Resources." Schema di un box con INPUT PORTS a sinistra (1: Conveyor1) e OUTPUT PORTS a destra (1: Processor1, 2: Processor2).
- **CENTER Ports**: "used for referencing purposes; typically used to point to a TaskExecuter to be called for the processing or transportation of a FlowItem." Schema di un box con porta centrale (rossa) collegata a 1: Operator1.

---

## Slide n.19 → Title: Example 1

- Items arrive every 25 seconds on average
  - The statistical probability distribution that best represents the inter-arrival pattern is an exponential distribution with mean 25
- The processing time at the workstation is exponentially distributed with an average value of 20 seconds
- Build a model in FlexSim to simulate the process

---

## Slide n.20 → Title: Modelling steps

1. Start a new model
2. Drag and drop objects from the library to create a layout
3. Connect ports
4. Edit object properties (double click on object)

**Image reference:** `images08/image20.jpg`

**Image description:** Screenshot 3D del modello FlexSim base: Source1 → Queue1 → Processor1 → Sink1 disposti in serie su griglia, collegati da connessioni di porta.

---

## Slide n.21 → Title: Source properties

- Source is used to introduce FlowItems into the model
- You can decide what type of FlowItem is created by this Source; it creates copies of the Flowitem class selected object
- The arrival style of FlowItems can be based on:
  - **Inter-Arrival Time** → you define this time (può essere il risultato di una distribuzione) nella specifica funzione
  - **Arrival Schedule** → define times and quantities for every arrival
  - **Arrival Sequence** → define the quantities in sequence

**Image reference:** `images08/image21.jpg`

**Image description:** Pannello Source: Arrival Style = Inter-Arrival Time; FlowItem Class = Box; Arrival at time 0; Item Type = 1.00; Inter-Arrivaltime = exponential(0, 10, 0).

---

## Slide n.22 → Title: Queue properties

- Queue is used to stage FlowItems for downstream operations
- Queues are used in the model wherever work-in-process (WIP) exists between process steps
- A Queue may be a table, basket, line, or waiting room
- You can set:
  - the queue max content
  - if it works in FIFO (First In First Out) or in LIFO (Last In First Out)
  - if it performs batching by releasing items only when target batch size or max wait time are reached
  - how to place FlowItems in it

**Image reference:** `images08/image22.jpg`

**Image description:** Pannello Queue: Maximum Content = 1000.00; checkbox LIFO; Batching (Perform Batching, Target Batch Size = 2.00, Max Wait Time = 0.00, Flush contents between batches); Visual: Item Placement = Stack inside Queue, Stack Base Z = 0.10.

---

## Slide n.23 → Title: Processor properties

- A Processor is used anytime an operation is performed on a FlowItem
- A Processor can be any kind of machine or station; anything that would take **time** to manipulate a FlowItem
- The FlowItems must stay in the Processor for the sum of: the Setup Time + the Process Time + any Blocked Time
- The dwell time may also include time waiting for an operator, time waiting for a transporter and time waiting for the Processor to be repaired if broken down

**Image reference:** `images08/image23.jpg`

**Image description:** Pannello Processor (tab Processor/Breakdowns/Flow…): Maximum Content = 1.00, Convey Items Across Processor Length; Setup Time = 0 (Use Operator(s) for Setup, Number of Operators 1.00); Process Time = 10 (Use Operator(s) for Process); Pick Operator = centerobject(current, 1); Priority = 0.00; Preemption = no preempt. Frecce rosse evidenziano Setup Time e Process Time.

---

## Slide n.24 → Title: Dashboards

- Dashboards are the fastest solution to build runtime statistics on your model
- Add a new Dashboard from the Toolbox or from the Dashboards button (drag & drop widgets)

**Image reference:** `images08/image24.jpg`

**Image description:** Screenshot FlexSim con Library/Toolbox a sinistra (categorie dashboard) e area Dashboard a destra (vuota). Annotazioni: "Drag & Drop widgets for the Dashboard" e "Dashboard". Watermark "For Educational Use Only". In basso pulsante Dashboards.

---

## Slide n.25 → Title: Example 2

Add a dashboard to the first model to report:
- Utilization of the processor
- Average staytime in the processor and in the queue
- Average WIP in the processor and in the queue

---

## Slide n.26 → Title: Flow panel – Send to port

**Image reference:** `images08/image26.jpg`

**Image description:** Pannello Flow (tab) di una Queue con sezione Output: Send To Port = "first available"; Use Transport = centerobject(current, 1); Priority = 0.00; Preemption = no preempt; checkbox "Reevaluate Sendto on Downstream Availability". A destra schema della Queue con uscite verso 1: Processor1 e 2: Processor2 (input 1: Source).

- Every Fixed Resource has the **Flow** panel: qui decidi dove inviare i FlowItem (Output) o le condizioni di ricezione (Input).
- **Send To Port**: questa funzione è chiamata quando il FlowItem è pronto per essere rilasciato e permette di decidere la porta di uscita. Puoi restituire:
  - **the port number** (es. 2 per inviare il FlowItem a Processor2)
  - **0**: invia al primo oggetto in output (seguendo l'ordine delle porte) che ha spazio per riceverlo
  - **-1**: per impedire l'uscita del FlowItem

---

## Slide n.27 → Title: Example 3

- Add a second processor in the previous model
  - 40% of items go to Processor1
  - 60% of items go to Processor2
- Add the corresponding elements to the dashboard

---

## Slide n.28 → Title: Let's Flex-Simulate

**Image reference:** `images08/image28.jpg`

**Image description:** Schermata di avvio di FlexSim ("FlexSim – problem solved.") in prospettiva, con sezioni New Model, Explore Tutorials, What's New in FlexSim 2019?, FlexSim in Education, Recent Models, Open. Un oggetto 3D azzurro esce dallo schermo. Slide di transizione che invita a iniziare a simulare con FlexSim.

---

## Slide n.29 → Title: Example flow variability – Scenario 1

**SCENARIO 1** – Constant process time = 10 min, Constant arrival rate.
Cases:
- A) 1/30 pz/min → Inter-arrival (30 min) > Process time (10 min) → Q = 0, u < 100%
- B) 1/20 pz/min → Inter-arrival (20 min) > Process time (10 min) → Q = 0, u < 100%
- C) 1/10 pz/min → Inter-arrival (10 min) = Process time (10 min) → Q = 0, u = 100%
- D) < 1/10 pz/min → Inter-arrival < Process time → Q > 0, u = 100%

**Image reference:** `images08/image29.jpg`

**Image description:** In alto schema SOURCE → QUEUE → PROCESSOR → SINK con le icone FlexSim. In basso grafico "Unità in attesa di processazione" (asse y) vs "Utilizzo" 0–100 (asse x): i casi A e B si collocano a basso/medio utilizzo con coda nulla, C a utilizzo ≈100% con coda nulla, D a utilizzo 100% con coda che tende a infinito (curva che sale verso l'alto sul lato destro).

---

## Slide n.30 → Title: Example flow variability – Considerations

**CONSIDERATIONS**
- If Inter-arrival time = Process time → Q = 0, Utilization = 100%
- If Inter-arrival time > Process time → Q = 0, Utilization < 100%
- If Inter-arrival time < Process time → Q > 0, Utilization = 100%

**Image reference:** `images08/image30.jpg`

**Image description:** Schema SOURCE → QUEUE → PROCESSOR → SINK con icone FlexSim, sopra il riquadro delle tre considerazioni.

---

## Slide n.31 → Title: Example flow variability – Scenario 2

**SCENARIO 2** – Constant process time = 10 min, Variable arrival rate.

**Image reference:** `images08/image31.jpg`

**Image description:** Due grafici "Unità in attesa" vs "Utilizzo".
- Sinistra: famiglie di curve esponenziali con freccia "Variabilità decrescente" (più bassa è la variabilità, più la curva si schiaccia verso destra).
- Destra: piano con tre punti commentati — "Elevato utilizzo, ma lunghi tempi di attesa" (punto X), "Riduzione della variabilità del processo" (transizione X→Z), "Tempi brevi di attesa ma bassa utilizzazione" (punti Y e Z).
Conclusione: elevato utilizzo combinato con alta variabilità → lunghi tempi di attesa; ridurre la variabilità del processo permette alto utilizzo con tempi di attesa contenuti.

---

## Slide n.32 → Title: Penny Fab line

**Penny Fab One** è una semplice linea di produzione che realizza giant one-cent pieces (monete da un centesimo giganti) usate esclusivamente nelle parate del Fourth of July. La linea è composta da 4 macchine in sequenza che usano processi noti e stabili.

**Image reference:** `images08/image32.jpg`

**Image description:** Foto della linea Penny Fab in sequenza con frecce blu: la materia prima è una zinc sheet (lamiera di zinco) → (1) punch press che taglia i penny blanks → (2) press che stampa il volto di Lincoln su un lato e il Memorial sul retro → (3) terza macchina che applica il bordo (rim) alla moneta → (4) quarta macchina che rimuove le bave (burrs). Prodotto finale: la penny (moneta).

---

## Slide n.33 → Title: Assumptions – Penny Fab ONE

- Each machine takes exactly **2 hours** to perform its operation
- After each penny is processed, it is **moved immediately** to the next machine
- The line is available 24h per day (ideal machines)
- The market for giant pennies can be assumed to be unlimited, so there are always arrivals for the line (**continuous arrivals**)

---

## Slide n.34 → Title: Flexsim model – Penny Fab ONE

**Image reference:** `images08/image34.jpg`

**Image description:** Modello FlexSim completo a forma di U: Source → Q1 → P1 → Q2 → P2 → Q3 → P3 → Q4 → P4 → Sink (4 Processor con etichette verdi P1–P4 e 4 Queue marroni Q1–Q4). Pannelli di proprietà visibili: Source (Arrival Style = Inter-Arrival Time, FlowItem Class = Box, Arrival at time 0, Inter-Arrivaltime = 120) e Processor (Maximum Content = 1, Setup Time = 0, Process Time = 120, Convey Items Across Processor Length).

---

## Slide n.35 → Title: Analysis of the line – Penny Fab ONE

- Since this is a simple line with no yield loss, the bottleneck is defined as the slowest workstation
- The capacity of each machine is the same and equals one-half penny per hour
- Hence, any of the 4 machines can be regarded as the bottleneck with $r_b = 0.5\text{ penny/h}$
- This line is **balanced**, since all stations have equal capacity

---

## Slide n.36 → Title: Dashboard – Penny Fab ONE

**Image reference:** `images08/image36.jpg`

**Image description:** Schema del workflow per costruire la dashboard. Si trascina il widget dal Library/Toolbox ("Drag it to the Dashboard"); con "State Pie" e selezione oggetti (VisualTools, Sources, Queues, Processors, Sinks) si compongono i grafici. Risultati mostrati: State Pie (Utilization per processor — P1 = 100.00%, P2 = 99.50%, P3 = 99.00%, P4 = 98.51%); Throughput Per Hour (P1 = 0.50, P3 = 0.49, P2 = 0.50, P4 = 0.49); Staytime line chart per Q1–Q4 nel tempo. Annotazioni: "Use these names to select items in the library", "Utilization per each processor", "Throughput per each processor", "Number items per each queue during time".

---

## Slide n.37 → Title: Simulation run

- 3 days as simulation duration
- In minutes is $3 \times 24 \times 60 = \mathbf{4320}\text{ min} + 1$

**Image reference:** `images08/image37.jpg`

**Image description:** Due schermate del pannello Execute/Run Speed: a sinistra senza Stop Time; a destra con Stop Time = 4320.00 inserito (evidenziato in verde). Display Mode = Minutes; opzioni Date and Time, Warmup Time = 0.00 (8:00:00 AM 4/26/2019).

---

## Slide n.38 → Title: Simulation run – Penny Fab ONE (transient issue)

**Image reference:** `images08/image38.jpg`

**Image description:** Modello 3D (Source output = 36) con P1–P4 e Q1–Q4, più la Dashboard: State Pie (P1 = 100.00%, P3 = 94.44%, P2 = 97.22%, P4 = 91.67%); Throughput Per Hour (P1 = 0.49, P3 = 0.46, P2 = 0.47, P4 = 0.44); Staytime line chart per Q1–Q4 (≈0 nel periodo Sat 27 → Apr 28 → Mon 29). Nota rossa: "The duration of the simulation was not enough to allow the system to pass the transient state."

---

## Slide n.39 → Title: Transient and steady state

**Image reference:** `images08/image39.jpg`

**Image description:** Definizioni affiancate con foto e schemi.
- **TRANSIENT STATE**: "A system is said to be in a transient state when a process variable or variables have been changed and the system has not yet reached a steady state. The time taken for the circuit to change from one steady state to another steady state is called the **transient time**." Immagini: barca veloce che lascia una scia + bicchiere d'acqua agitata; schema con processore e coda lunga in ingresso.
- **STEADY STATE**: "A system is in a steady state if the state variables, which define the behavior of the system, are unchanging in time. In discrete time, it means that the **first difference** of each property $k$ is zero or in any case less than a threshold $s_k$ and remains so: $p_k(t+1) - p_k(t) \leq s_k,\ \forall t \geq t_0$, where $t_0$ is the transient time." Immagini: mare calmo + bicchiere d'acqua ferma; schema con processore e coda stabile.

---

## Slide n.40 → Title: Transient and steady state (diagram)

**Image reference:** `images08/image40.jpg`

**Image description:** Diagramma con 3 proprietà ($p_1$ rossa, $p_2$ verde, $p_3$ grigia) tracciate nel tempo. Zona sinistra = transitorio: ogni proprietà ha il proprio "Transient time $p_1$ / $p_2$ / $p_3$". Una linea verticale segna il "Transient time of the system" (il massimo dei transitori). Zona destra (gialla) = "STEADY STATE SYSTEM", dove ogni proprietà oscilla entro una banda di ampiezza $2s_i$. $p_1$ converge dall'alto, $p_2$ oscilla e converge, $p_3$ sale a gradino e converge.

---

## Slide n.41 → Title: Experiment – Penny Fab ONE

**Image reference:** `images08/image41.jpg`

**Image description:** Tabella di 9 configurazioni con colonne IT source, PT1–PT4, U1–U4 (utilizzi), Q1–Q4 (code), TH (throughput). La cella del **collo di bottiglia** è evidenziata in giallo per ogni riga.

| IT source | PT1 | PT2 | PT3 | PT4 | U1 | U2 | U3 | U4 | Q1 | Q2 | Q3 | Q4 | TH |
|-----------|-----|-----|-----|-----|------|------|------|------|----|----|----|----|------|
| 120 | 120 | 120 | 120 | 120 | 100% | 100% | 100% | 100% | 0 | 0 | 0 | 0 | 0.5 |
| 120 | 120 | 120 | 120 | 100 | 100% | 100% | 100% | 83.3% | 0 | 0 | 0 | 0 | 0.5 |
| 120 | 120 | 120 | 140 | 100 | 100% | 100% | 100% | 71.7% | 0 | 0 | >0 | 0 | 0.43 |
| 120 | 140 | 120 | 140 | 100 | 100% | 86.1% | 100% | 71.7% | >0 | 0 | 0 | 0 | 0.43 |
| 140 | 140 | 120 | 140 | 100 | 100% | 86.1% | 100% | 71.7% | 0 | 0 | >0 | 0 | 0.43 |
| 150 | 120 | 120 | 120 | 120 | 80.5% | 80.6% | 81.2% | 81.9% | 0 | 0 | 0 | 0 | 0.4 |
| 150 | 140 | 130 | 120 | 110 | 93.5% | 87.5% | 80.6% | 74.5% | 0 | 0 | 0 | 0 | 0.4 |
| 110 | 120 | 130 | 140 | 150 | 100% | 100% | 100% | 100% | >0 | >0 | >0 | >0 | 0.39 |
| 100 | 100 | 100 | 100 | 120 | 100% | 100% | 100% | 100% | 0 | 0 | 0 | >0 | 0.5 |

Note: nella prima riga la linea è bilanciata (tutti 120, u = 100%, Q = 0, TH = 0.5). Quando una PT è maggiore delle altre, quella stazione è il collo di bottiglia, riduce il TH e accumula coda a monte. Se IT (source) è elevato, l'utilizzo scende sotto 100% (source-limited).

---

## Slide n.42 → Title: Penny Fab TWO – FlexSim model

**Image reference:** `images08/image42.jpg`

**Image description:** Modello FlexSim Penny Fab TWO: SOURCE → QUEUE → [Station 1: 1 PROCESSOR, riquadro verde] → QUEUE → [Station 2: 2 PROCESSOR in parallelo, riquadro giallo] → QUEUE → [Station 3: 6 PROCESSOR in parallelo, riquadro blu] → QUEUE → [Station 4: 1 PROCESSOR, riquadro rosso] → SINK. Le stazioni sono etichettate Station 1–4; le code alimentano le macchine parallele di ogni stazione.

---

## Slide n.43 → Title: Penny Fab TWO – station specifications

**Image reference:** `images08/image43.jpg`

**Image description:** In alto rendering 3D delle quattro stazioni su piani colorati (verde, giallo, azzurro, rosa). In basso tabella con colonne Station number, Number of machines, Process time of machines (minute), Station capacity (jobs/hour). La **Station 2** è evidenziata con bordo rosso come collo di bottiglia.

| Station number | Number of machines | Process time (minute) | Station capacity (jobs/hour) |
|----------------|--------------------|-----------------------|------------------------------|
| 1 | 1 | 120 | 0.5 |
| 2 | 2 | 300 | **0.4 (Bottleneck)** |
| 3 | 6 | 600 | 0.6 |
| 4 | 1 | 120 | 0.5 |

Etichetta "Bottleneck" in rosso sotto la tabella (Station 2).

---

## Slide n.44 → Title: Penny Fab TWO – simulation results

**Image reference:** `images08/image44.jpg`

**Image description:** Dashboard di Penny Fab TWO. Utilization (Idle/Processing) per ogni processore: P1_a = 100.00%, P2_a = 100.00%, P2_b = 100.00%, P3_a = 79.17%, P3_b = 79.17%, P3_c = 72.23%, P3_d = 69.43%, P3_e = 72.23%, P3_f = 69.43%, P4_a = 69.91%. Average WIP: Q1 = 0.00, P1_a = 1.00, Q2 = 3.50 (coda davanti al bottleneck Station 2), P2_a = 1.00, P2_b = 0.97, Q3 = 0.00, P3_a = 0.83, P3_b = 0.76, P3_c = 0.72, P3_d = 0.65, P3_e = 0.69, P3_f = 0.00, Q4 = 0.00, P4_a = 0.58. CT statistics: Avg = **1604.00** min, Min = 1400.00, Max = 1900.00.

---

## Slide n.45 → Title: Penny Fab TWO – variability comparison

**Image reference:** `images08/image45.jpg`

**Image description:** Tre distribuzioni del process time sovrapposte con i relativi rendering 3D delle stazioni sotto.
- **Low Variability** $N(120, 21)$, $CV = 0.175$ — picco stretto e alto (blu)
- **Low Variability** $N(120, 36)$, $CV = 0.3$ — picco medio (verde)
- **Medium Variability** $N(120, 120)$, $CV = 1$ — distribuzione larga e bassa (rosa)
Maggiore è la variabilità (CV più alto, curva più larga), maggiori sono i tempi di attraversamento (CT) e il WIP del sistema.

---

## Slide n.46 → Title: Penny Fab TWO – scenario con variabilità

**Image reference:** `images08/image46.jpg`

**Image description:** Rendering 3D delle quattro stazioni su piani colorati + tabella con colonne Station number, Number of machines, Process time of machines (minute), CV, Expected station capacity (jobs/hour). La Station 2 è evidenziata con bordo rosso come collo di bottiglia.

| Station | Num machines | Process time (min) | CV | Expected capacity (jobs/hour) |
|---------|--------------|--------------------|----|-------------------------------|
| Source | — | Exp(0.00833) | — | — |
| 1 | 1 | N(120, 36²) | 0.3 LV | 0.5 |
| 2 | 2 | N(300, 150²) | 0.5 LV | **0.4 (Bottleneck)** |
| 3 | 6 | N(600, 150²) | 0.25 LV | 0.6 |
| 4 | 1 | N(120, 120²) | 1 MV | 0.5 |

(LV = Low Variability, MV = Medium Variability). Etichetta "Bottleneck" in rosso sotto la tabella.

---

## Slide n.47 → Title: Penny Fab TWO – final simulation results

**Image reference:** `images08/image47.jpg`

**Image description:** Dashboard finale di Penny Fab TWO (con variabilità). Utilization (Idle/Processing): P1_a = 98.01%, P2_a = 47.27%, P2_b = 23.40%, P3_a = 100.00%, P3_b = 100.00%, P3_c = 99.06%, P3_d = 93.46%, P3_e = 93.93%, P3_f = 91.80%, P4_a = 89.37%. TH per hour: P1_a = 0.47, P2_a = 0.33, P2_b = 0.15, P3_a = 0.08, P3_b = 0.08, P3_c = 0.08, P3_d = 0.08, P3_e = 0.08, P3_f = 0.07, P4_a = 0.36. Average WIP: Q1 = 2.07, P1_a = 0.98, Q2 = 0.00, P2_a = 0.47, P2_b = 0.23, Q3 = 2.02, P3_a = 1.00, P3_b = 1.00, P3_c = 0.99, P3_d = 0.93, P3_e = 0.94, P3_f = 0.92, Q4 = 4.31, P4_a = 0.89. CT statistics: Avg = **2095.00** min, Min = 1702.00, Max = 2512.00.
