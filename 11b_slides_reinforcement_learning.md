Type: slides
Chapter: 11b
Topic: reinforcement learning – RL definition – MDP – policy – reward – state-value function – action-value function – Q-learning – Monte Carlo – policy iteration – exploration vs exploitation – deep RL – DQN – applications in production systems – job shop scheduling – task scheduling
Priority: 1
Description: slide ufficiali del corso con descrizioni immagini integrate. Docente: Niccolò Giovenali. fonte primaria autorevole.

# Analysis and Management of Production Systems
# Lesson 11b: Reinforcement Learning

---

## Slide n.01 → Title

Course: Analysis and Management of production systems — Reinforcement Learning
Lecturer: Niccolò Giovenali — niccolo.giovenali@polito.it

---

## Slide n.02 → Title: INDEX

- Overview of RL characteristics
- Applications
- RL ingredients
- How it works (vanilla example)
- Types of RL
- Application examples in production systems

---

## Slide n.03 → Title: Types of ML

**Image reference:** `images11b/image03.jpg`

**Image description:** Albero gerarchico Machine Learning → tre rami: SUPERVISED (Task Driven, Predict next value, icona grafico) | UNSUPERVISED (Data Driven, Identify Clusters, icona gruppo persone) | REINFORCEMENT (Learn from Mistakes, icona robot).

---

## Slide n.04 → Title: Definition of Reinforcement Learning

- **Reinforcement Learning** is learning what to do — how to map situations to actions — so as to maximize a numerical **reward signal**.
- **Trial-and-error search**: The learner is not told which actions to take, but instead must discover which actions yield the most reward by trying them.
- **Delayed reward**: In the most interesting and challenging cases, actions may affect not only the immediate reward but also the next situation and, through that, all subsequent rewards.

**Image reference:** `images11b/image04.jpg`

**Image description:** Schema concettuale RL: agent (cane) → actions → environment (bambina con bacchetta), environment → rewards + observations → agent.

---

## Slide n.05 → Title: Advantages of RL

- We've got to tell **what** to do, but not **how** to do.
- This gives **flexibility** to the design.
- We wouldn't know how to program a robot to walk in a difficult environment, but we can teach it by Reinforcement Learning.
- The agent can be trained in a **simulated environment** and then tested in the real one.

---

## Slide n.06 → Title: Advantages of RL (video)

Video "DeepMind AI Learned How To Walk" — manichino 3D articolato che impara a correre tramite RL.

---

## Slide n.07 → Title: Advantages of RL – Suited when

**Suited when:**
- We cannot perform supervised learning because we don't have ground truth to train the algorithm with
- The optimal solution is hard or impossible to compute (NP-hard problems) — typically combinatorial problem
- Sequential decision making problems
- Continuous learning, and adaptation to dynamic changes are valuable
- Learning long time dependencies is valuable

---

## Slide n.08 → Title: Applications (section title)

---

## Slide n.09 → Title: Applications in production systems – Decision making

**Decision making:**
- **Production Planning and Scheduling**: RL can be used to optimize production schedules by learning from historical data and real-time information to determine the most efficient production sequences.
- **Resource Allocation and Management**: RL algorithms can optimize the allocation of resources such as machines, materials, and manpower to maximize productivity and minimize costs.
- **Supply Chain Optimization**: RL can help optimize supply chain management by learning to make better decisions regarding inventory levels, order fulfillment, and distribution.

---

## Slide n.10 → Title: Applications in production systems – Process Optimization

**Process Optimization:**
- **Parameters tuning**: RL can optimize complex manufacturing processes by learning to control various parameters and adapt to changes in real-time, leading to improved efficiency and reduced waste.
- **Quality Control**: RL can be applied to improve quality control processes by learning to identify patterns and anomalies in production data, leading to better detection of defects and ensuring product quality.

---

## Slide n.11 → Title: Applications in production systems – Robotics

**Robotics:**
- **Robotic Automation**: RL is used in programming robotic systems to learn complex tasks and adapt to changes in the manufacturing environment, improving flexibility and efficiency.
- **Automated logistic**: Optimize the paths and tasks of AGVs to improve overall efficiency, reduce transportation time, minimize energy consumption.

---

## Slide n.12 → Title: Other fields of application

- **Gaming and Entertainment**: Game Playing; Game Design
- **Finance**: Algorithmic Trading; Portfolio Management
- **Transportation**: Autonomous Vehicles; Traffic Signal Control
- **Energy**: Smart Grids; Renewable Energy Management
- **Telecommunications**: Network Optimization
- **Marketing and Advertising**: Personalization; Ad Placement
- **E-commerce**: Recommendation Systems; Dynamic Pricing

---

## Slide n.13 → Title: Elements of Reinforcement Learning (section title)

---

## Slide n.14 → Title: Elements of RL

**Image reference:** `images11b/image14.jpg`

**Image description:** Schema dettagliato dell'architettura RL. AGENT (box verde): contiene POLICY (box arancio) e REINFORCEMENT LEARNING ALGORITHM (box arancio), connessi da POLICY UPDATE. Input dell'agent: OBSERVATION O_t (freccia blu) → POLICY → ACTION A_t (freccia nera). NEXT OBSERVATION O_{t+1} → RL ALGORITHM. REWARD R_{t|t+1} (freccia blu) sale dall'ENVIRONMENT verso RL ALGORITHM. Ciclo temporale t → t+1.

- The **agent** interacts with the **environment** through actions.
- Given the action, the environment will **evolve** according to its **dynamic**, producing a new state and a reward.
- The **state** (or **observation**) is the subset of meaningful and observable informations that describe the environment.

---

## Slide n.15 → Title: Elements of RL – Reward, Policy, RL Algorithm

(stesso schema slide 14)

- The **reward** defines the goal of a reinforcement learning problem.
- The **policy** defines the learning agent's way of behaving at a given time. Is a mapping from observation to actions.
- The **RL algorithm** will update the policy as a function of the time step evolution of observations, reward, and action.

---

## Slide n.16 → Title: Policies

A **policy** is a mapping from states to probabilities of selecting each possible action.

If the agent is following policy $\pi$ at time $t$, then $\pi(a|s)$ is the probability that $A_t = a$ if $S_t = s$.

Reinforcement learning methods specify how the agent's policy is changed as a result of its experience.

---

## Slide n.17 → Title: Gridworld: The Cliff

**Image reference:** `images11b/image17.jpg`

**Image description:** Griglia rettangolare (4×12 circa). In basso a sinistra: S (Start). In basso a destra: G (Goal). Lungo il fondo: "The Cliff" (zona grigia). Reward: R=-1 su tutto tranne The Cliff, R=-100 su The Cliff (che rimanda all'inizio). Due percorsi: Safer path (blu, percorso lungo attraverso la parte superiore della griglia) e Optimal path (rosso, percorso breve lungo il bordo del cliff).

- **Environment**: gridworld
- **Agent**: starts in S, has to reach G without falling off The Cliff
- **State**: agent position (grid coordinates)
- **Actions**: move up, down, left, right
- **Reward**: -1 on all transitions; -100 if agent enters The Cliff and is sent back to start

---

## Slide n.18 → Title: Gridworld: The Cliff – Reward design

- The Reward is -1 on all transitions except those into the region marked "The Cliff"
- Stepping into The Cliff incurs a reward of -100 and sends the agent instantly back to the start

---

## Slide n.19 → Title: Goals and Rewards

- The agent's **goal is to maximize the total amount of reward** it receives. This means maximizing not immediate reward, but cumulative reward in the long run.
- It is thus critical that the **rewards we set up truly indicate what we want to be accomplished**:
  - (icona robot) To make a robot learn to walk, researchers have provided reward on each time step proportional to the robot's forward motion.
  - (icona labirinto) In making a robot learn how to escape from a maze, the reward is often -1 for every time step that passes prior to escape; this encourages the agent to escape as quickly as possible.
  - (icona scacchiera) For an agent to learn to play checkers or chess, the natural rewards are +1 for winning, -1 for losing, and 0 for drawing and for all non-terminal positions.

---

## Slide n.20 → Title: Elements of RL – State-Value Function

**The State-Value Function:**
- Roughly speaking, the value of a state is the total amount of reward an agent can expect to accumulate over the future, starting from that state.
- Is one of the key factors in the update of the agent policy.

**State-Value function vs Reward:**
- Whereas the reward signal indicates what is good in an immediate sense, a value function specifies what is good in the long run.
- Rewards determine the immediate, intrinsic desirability of environmental states; values indicate the long-term desirability of states after taking into account the states that are likely to follow and the rewards available in those states.

**Image reference:** `images11b/image20.jpg`

**Image description:** Schema disegnato a mano: 8 celle in fila etichettate S0…S7. La cella S0 (a sinistra) riporta R=5€, la cella S7 (a destra) riporta R=50€. L'agente (omino verde) si trova in S2 con due frecce che indicano le possibili direzioni (azzurra verso sinistra/S1, rossa verso destra/S3): pur essendo S0 immediatamente più vicino, il valore a lungo termine spinge verso S7 (reward maggiore). Illustra la differenza tra reward immediato e valore a lungo termine.

---

## Slide n.21 → Title: Return and Episode

**Expected return:**

$$G_t \doteq R_{t+1} + R_{t+2} + R_{t+3} + \cdots + R_T$$

where $T$ is a final time step.

**Discounted return:**

$$G_t \doteq R_{t+1} + \gamma R_{t+2} + \gamma^2 R_{t+3} + \cdots = \sum_{k=0}^{\infty} \gamma^k R_{t+k+1}$$

Where $\gamma$ is the **discount rate**, $0 \leq \gamma \leq 1$. A reward received $k$ time steps in the future is worth only $\gamma^{k-1}$ times what it would be worth if received immediately.

---

## Slide n.22 → Title: State-Value Functions

The **state-value function** of a state $s$ under a policy $\pi$, denoted $v_\pi(s)$, is the expected return when starting in $s$ and following $\pi$ thereafter. We can define $v_\pi$ formally by:

$$v_\pi(s) \doteq \mathbb{E}_\pi[G_t \mid S_t = s] = \mathbb{E}_\pi\left[\sum_{k=0}^{\infty} \gamma^k R_{t+k+1} \mid S_t = s\right], \text{ for all } s \in \mathcal{S}$$

where $\mathbb{E}_\pi[\cdot]$ denotes the expected value of a random variable given that the agent follows policy $\pi$, and $t$ is any time step.

---

## Slide n.23 → Title: How it works (section title)

---

## Slide n.24 → Title: Value function calculation example

**Image reference:** `images11b/image24.jpg`

**Image description:** Sinistra: gridworld 2×2 con START (s1, in alto a sx), GOAL (s2, in alto a dx, evidenziato verde), s3 (in basso a sx) e s4 (in basso a dx). Tutte le transizioni sono disegnate con archi etichettati dall'azione (a1–a4) e dal reward associato (r1/r2); le azioni che escono dalla griglia riportano l'agente nella stessa cella. Destra: tre riquadri con le definizioni del problema —
- **ACTIONS:** a1 = right (→), a2 = left (←), a3 = up (↑), a4 = down (↓).
- **POLICY:** action $a = \pi(s)$ = random number from 1 to 4, $\forall s \in \mathcal{S}$ (policy casuale uniforme).
- **REWARDS:** r1 = +10 for being in state s6 [N.B. refuso nella slide: si riferisce allo stato GOAL], r2 = -1 for being in any other state.

Nota: nella slide il GOAL è etichettato s2 ma il reward positivo è indicato "for being in state s6"; è un refuso del docente. Coerentemente con il resto dell'esempio, il reward positivo è quello dello stato GOAL.

---

## Slide n.25 → Title: Value function calculation example – s1

**Image reference:** `images11b/image25.jpg`

**Image description:** Sinistra: formula per il calcolo di $v_\pi(s1)$ espansa nei 4 termini delle 4 azioni, con $\pi(a_i|s1)=0.25$ e $p(s'|s,a)=1$. Risultato compatto: $v_\pi(s1) = 3.18 + 0.41\,v_\pi(s2) + 0.41\,v_\pi(s3)$, con $\gamma = 0.9$. Centro: albero di backup con s1 in cima (cerchio bianco), 4 rami verso i nodi-azione a1–a4 (ciascun ramo con $\pi=0.25$ e $p=1$: $p(s2,r1|s1,a1)=1$, $p(s1,r2|s1,a2)=1$, $p(s1,r2|s1,a3)=1$, $p(s3,r2|s1,a4)=1$) e foglie s2/s1/s3. Tre ellissi colorate evidenziano nella formula generale i fattori $\pi(a|s)$ (blu), $p(s',r|s,a)$ (arancio) e $[r + \gamma v_\pi(s')]$ (verde). Destra: gridworld 2×2 con s1 (START) evidenziato in verde.

Calcolo espanso (con $\gamma = 0.9$):

$$v_\pi(s1) = \pi(a1|s1)\,p(s2,r2|s1,a1)\,[r1 + \gamma v_\pi(s2)] + \pi(a2|s1)\,p(s1,r2|s1,a2)\,[r2 + \gamma v_\pi(s1)] + \pi(a3|s1)\,p(s1,r2|s1,a3)\,[r2 + \gamma v_\pi(s1)] + \pi(a4|s1)\,p(s4,r2|s1,a4)\,[r2 + \gamma v_\pi(s3)]$$

$$v_\pi(s1) = 3.18 + 0.41\,v_\pi(s2) + 0.41\,v_\pi(s3)$$

La definizione è solo il caso generale matematico (equazione di Bellman per $v_\pi$):

$$v_\pi(s) \doteq \mathbb{E}_\pi[G_t \mid S_t = s] = \mathbb{E}_\pi[R_{t+1} + \gamma G_{t+1} \mid S_t = s] = \sum_a \pi(a|s) \sum_{s',r} p(s',r|s,a)\left[r + \gamma v_\pi(s')\right], \text{ for all } s \in \mathcal{S}$$

---

## Slide n.26 → Title: Value function calculation example – solution

**Image reference:** `images11b/image26.jpg`

**Image description:** Sistema di equazioni lineari per tutti gli stati: v_pi(s1)=3.18+0.41*v_pi(s2)+0.41*v_pi(s3); v_pi(s2)=0; v_pi(s3)=-1.81+0.41*v_pi(s4)+0.41*v_pi(s1); v_pi(s4)=3.18+0.41*v_pi(s2)+0.41*v_pi(s3). Freccia → gridworld con valori calcolati: s1=3.67 (verde), s2=0 (GOAL verde), s3=1.20, s4=3.67.

$$\begin{cases} v_\pi(s1) = 3.18 + 0.41v_\pi(s2) + 0.41v_\pi(s3) \\ v_\pi(s2) = 0 \\ v_\pi(s3) = -1.81 + 0.41v_\pi(s4) + 0.41v_\pi(s1) \\ v_\pi(s4) = 3.18 + 0.41v_\pi(s2) + 0.41v_\pi(s3) \end{cases}$$

Going on for all the states leads to questo sistema. Lo si può risolvere in molti modi (sistema di equazioni lineari). Soluzione: $v_\pi(s1) = 3.67$, $v_\pi(s2) = 0$, $v_\pi(s3) = 1.20$, $v_\pi(s4) = 3.67$.

---

## Slide n.27 → Title: Policy improvement

**Image reference:** `images11b/image27.jpg`

**Image description:** Due griglie 2×2 affiancate. Sinistra ("Value function $v_\pi(s)$"): valori 3.67 (s1) / GOAL verde (s2) / 1.20 (s3) / 3.67 (s4). Destra ("Random policy $\pi$"): in ogni cella frecce in tutte e quattro le direzioni (la cella GOAL resta verde e vuota), a indicare che la policy sceglie le azioni in modo casuale.

- Even though we have calculated the value functions for all the states, we are still not **exploiting** this information.
- Our policy is still to randomly select an action.
- Let's see how we can improve our policy being **greedy** with respect to the value functions we have computed.

---

## Slide n.28 → Title: Action-Value function

**Image reference:** `images11b/image28.jpg`

**Image description:** Sinistra: gridworld 2×2 con s1 (START, v=3.67) evidenziato in verde, s2 (GOAL, v=0), s3 (sotto s1, v=1.20); transizioni etichettate con azioni a1–a4 e reward r1. Destra: formula $q_\pi(s1,a4)$ con due riquadri-annotazione: uno (viola) attorno a $r1$ con didascalia "the immediate reward for going to the next state s3", l'altro (arancio) attorno a $\gamma v_\pi(s3)$ con didascalia "the (discounted) value of then being in s3", uniti dal segno "+".

If the agent is in state $s1$, how good would it be to arbitrarily take action $a4$ (go down), **and then** follow the usual policy $\pi$? I would get:

$$q_\pi(s1, a4) = p(s3, r1|s1, a4)\,[\,r1 + \gamma v_\pi(s3)\,] = 1 \cdot [-1 + 0.9 \cdot 1.20] = 0.08$$

dove $r1$ è il reward immediato per passare allo stato successivo s3, e $\gamma v_\pi(s3)$ è il valore (scontato) del trovarsi poi in s3.

We call $q_\pi(s, a)$ the **action-value function for policy** $\pi$:

$$q_\pi(s, a) \doteq \mathbb{E}[R_{t+1} + \gamma v_\pi(S_{t+1}) \mid S_t = s, A_t = a] = \sum_{s', r} p(s', r|s, a)\left[r + \gamma v_\pi(s')\right]$$

---

## Slide n.29 → Title: Policy improvement – greedy

**Image reference:** `images11b/image29.jpg`

**Image description:** Sinistra: vettore delle action-value per s1 calcolate su tutte le azioni: $q_\pi(s1,a) = [q_\pi(s1,a1),\,q_\pi(s1,a2),\,q_\pi(s1,a3),\,q_\pi(s1,a4)]^T = [10,\,2.30,\,2.30,\,0.08]^T$, con il valore 10 (azione a1 = right) cerchiato. Destra: nota che il valore di trovarsi in s1 seguendo la random policy $\pi$ era 3.67 (anch'esso cerchiato), con il gridworld 2×2 dei valori v(si). Due frecce convergono sulla conclusione in basso.

Computing $q$ for all possible actions in state $s1$ gives us:

$$q_\pi(s1, a) = \begin{bmatrix} q_\pi(s1,a1) \\ q_\pi(s1,a2) \\ q_\pi(s1,a3) \\ q_\pi(s1,a4) \end{bmatrix} = \begin{bmatrix} 10 \\ 2.30 \\ 2.30 \\ 0.08 \end{bmatrix}$$

The value of being in s1 and following the random policy $\pi$ instead was **3.67**.

**Conclusione:** It is more valuable to be in s1 and go right (a1, $q=10$), than to be in s1 and follow the random policy $\pi$ ($v=3.67$).

---

## Slide n.30 → Title: Policy improvement – greedy policy

It is a natural extension to consider changes at all states and to all possible actions, selecting at each state the action that appears best according to $q_\pi(s, a)$. In other words, to consider the new greedy policy $\pi'$, given by:

$$\pi'(s) \doteq \arg\max_a q_\pi(s, a)$$

The **greedy policy** $\pi'$ takes the action that looks best in the short term — after one step of lookahead — according to $v_\pi$.

---

## Slide n.31 → Title: Gridworld example – policy improvement

**Image reference:** `images11b/image31.jpg`

**Image description:** Due griglie 2×2 separate da una grande freccia blu (da $\pi$ a $\pi'$). Sinistra ($\pi$, vecchia random policy): in ogni cella (tranne GOAL) frecce in tutte le direzioni a1–a4. Destra ($\pi'$, nuova policy greedy): s1 (in alto a sx) → solo a1 (right); s2 → GOAL (verde, nessuna azione); s3 (in basso a sx) → frecce a1 e a3 (right e up); s4 (in basso a dx) → solo a3 (up).

New policy:

$$\pi'(s) = \begin{bmatrix} \pi(s1) \\ \pi(s2) \\ \pi(s3) \\ \pi(s4) \end{bmatrix} = \begin{bmatrix} a1 \\ - \\ a1,\ a3 \\ a3 \end{bmatrix}$$

---

## Slide n.32 → Title: Policy Iteration

Once a policy $\pi$ has been improved using $v_\pi$ to yield a better policy $\pi'$, we can then compute $v_{\pi'}$ and improve it again to yield an even better $\pi''$, and so on:

$$\pi_0 \xrightarrow{E} v_{\pi_0} \xrightarrow{I} \pi_1 \xrightarrow{E} v_{\pi_1} \xrightarrow{I} \pi_2 \xrightarrow{E} \cdots \xrightarrow{I} \pi_* \xrightarrow{E} v_*$$

where $\xrightarrow{E}$ denotes policy *evaluation* and $\xrightarrow{I}$ denotes policy *improvement*.

---

## Slide n.33 → Title: Generalized Policy Iteration

**Image reference:** `images11b/image33.jpg`

**Image description:** Sinistra: ciclo GPI — evaluation (V ~> v_pi) e improvement (pi ~> greedy(V)) con convergenza verso pi*, v*. Centro: grafico a triangolo con zig-zag (V, pi) che converge verso il vertice (v*, pi*), con le rette $v = v_\pi$ e $\pi = \text{greedy}(v)$. Destra: tabella con l'evoluzione iterativa su gridworld 4×4 — colonna $v_k$ (value function per la random policy) e colonna "greedy policy w.r.t. $v_k$", per $k = 0$ (valori tutti 0.0, random policy), $k=1$, $k=2$, $k=3$ (valori negativi via via più grandi in modulo, policy che migliora), $k=10$ e $k=\infty$ (i valori e la policy convergono a quelli ottimali: l'ultima riga è etichettata "optimal policy"). Le due celle d'angolo grigie sono gli stati terminali.

---

## Slide n.34 → Title: Types of RL algorithms (section title)

---

## Slide n.35 → Title: Exact vs. approximate solutions

- We don't always have a perfect representation of the environment model
- We won't always deal with simple tasks in which the state and action spaces are small
- Computational power and memory constraint force to build up approximation of value functions
- **Approximate methods** only find approximate solutions but can be applied effectively to much larger problems

---

## Slide n.36 → Title: State-Value Function Estimation

- The value functions can be estimated **from experience**.
- For example, if an agent follows policy $\pi$ and maintains an average, for each state encountered, of the actual returns that have followed that state, then the average will converge to the state's value $v_\pi(s)$ as the number of times that state is encountered approaches infinity.
- We call estimation methods of this kind **Monte Carlo methods** because they involve averaging over many random samples of actual returns.

---

## Slide n.37 → Title: Monte Carlo Methods

- Monte Carlo methods **require only experience**: sample sequences of states, actions, and rewards from actual or simulated interaction with an environment.
- Monte Carlo methods learn the **state-action value function** $q_\pi(s, a)$ for a given **policy** directly.
  - An obvious way to estimate it from experience is simply to **average the returns observed after visits to that state**. As more returns are observed, the average should converge to the expected value.

---

## Slide n.38 → Title: Monte Carlo Methods – example

**Image reference:** `images11b/image38.jpg`

**Image description:** Schema three-step MC: (1) Q table #0 (griglia 5x5 con tutti 0, posizione agente in (3,2) verde) + pi#0 (random policy con frecce colorate). Freccia nera "Generate episode". (2) Agent's Path under pi#1 (griglia 5x5 con percorso viola dell'agente, punto verde = GOAL in (3,3)). Formula discounted return: G_t = R_{t+1} + gamma*R_{t+2} + ... Freccia nera "Update Q & pi". (3) V(pi)#1 (griglia 5x5 con valori da -7.5 a +4.5, colorati rosso-giallo-verde) + pi#1 (nuova policy con frecce aggiornate).

---

## Slide n.39 → Title: Monte Carlo Methods – convergence

**Image reference:** `images11b/image39.jpg`

**Image description:** "A few episodes later" (sinistra): Q table con valori aggiornati (da negativi a positivi) e policy pi con frecce più orientate. "What the optimal solution would look like" (destra): V* (griglia con valori crescenti verso GOAL 0.0, da 1.8 a 10.0) e pi* (optimal policy con frecce tutte dirette verso GOAL).

---

## Slide n.40 → Title: Exploration vs Exploitation

- **Exploration**: Trying new actions to discover their effects and potential rewards.
- **Exploitation**: Choosing known actions that yield the highest reward based on past experience.
- **The challenge**: Balancing exploration to gather information and exploitation to maximize reward.
- **Why balance is important**:
  - Too much exploration can lead to suboptimal performance as the agent spends too much time trying out less promising actions.
  - Too much exploitation can cause the agent to miss out on potentially better actions and become stuck in a local optimum.
  - Different strategies to balance exploration and exploitation give birth to many different RL algorithms.

---

## Slide n.41 → Title: RL algorithms taxonomy

**Image reference:** `images11b/image41.jpg`

**Image description:** Albero gerarchico degli algoritmi RL: radice "RL Algorithms" → due rami: "Model-Free RL" e "Model-Based RL". Model-Free: Policy Optimization (Policy Gradient, A2C/A3C, PPO, TRPO; + DDPG, TD3, SAC) e Q-Learning (DQN, C51, QR-DQN, HER). Model-Based: Learn the Model (World Models, I2A, MBMF, MBVE) e Given the Model (AlphaZero).

---

## Slide n.42 → Title: Other than tabular methods

- We have seen iterative methods to **approximate the value functions**, for tasks that can be represented as tabular cases.
- That's not suitable for state-action spaces of big dimensions.
- Another approach: approximate value function not as a table but as a **parameterized functional form with weight vector** $w \in \mathbb{R}^d$
  - $\hat{v}(s, w) \approx v_\pi(s)$ for the approximate value of state $s$ given weight vector $w$
- $\hat{v}$ might be the function computed by a **multi-layer artificial neural network**, with $w$ the vector of connection weights in all the layers

---

## Slide n.43 → Title: Deep Reinforcement Learning

**Image reference:** `images11b/image43.jpg`

**Image description:** Schema Deep RL: ciclo Agent → Environment → Reward. Dentro Agent: State (input) → DNN con policy pi_theta(s,a) e parametri theta (rete neurale con hidden layers) → Take action → Environment. Ambiente produce reward che torna all'Agent. "Extending reinforcement learning to function approximation also makes it applicable to **partially observable problems**, in which the full state is not available to the agent."

---

## Slide n.44 → Title: Applications in production systems (section title)

---

## Slide n.45 → Title: Job Shop Scheduling (1)

In job shop scheduling, RL can be utilized to optimize the assignment and sequencing of jobs to minimize makespan (total completion time), maximize machine utilization, and meet due dates.

**Image reference:** `images11b/image45.jpg`

**Image description:** Sinistra: Gantt chart con 5 macchine (y) vs Time 0-80 (x), 4 job colorati (job1=verde, job2=arancio, job3=viola, job4=rosa) distribuiti non linearmente sulle macchine. Destra sopra: schema RL: Environment (Job queue → Assign tasks to devices → Machine) → Observe workshop state S_i → Decision-making module (RL agent con State space: Job state, Machine state) → Chosen action a_i → Environment; Reward r_i for taken action a_i → RL agent. Destra sotto: adaptive decision-making process — System features (Job state: Operation type, Order urgency, Expected processing time; Machine state: Machine type, Occupation time, Buffer occupancy) → Decision-making model (Multi-layer perceptron) → Action selection (Scheduling action: Machine 1, Machine 2, ..., Machine m; Standby).

---

## Slide n.46 → Title: Job Shop Scheduling – Environment and Action Space

**Image reference:** `images11b/image46.jpg`

**Image description:** Schema RL agent per Job Shop: Environment (Job queue → Assign tasks to devices → Machine) ↔ RL Agent (Decision-making module con State space: Job state blu + Machine state blu). Frecce: Observe workshop state S_i → Decision-making module; Chosen action a_i → Environment; Reward r_i → Decision-making module.

- **Environment**: A job shop with multiple machines and a set of jobs, each with a specific sequence of operations.
- **Observation Space**: Current status of all jobs (job start times, remaining processing times), machine status (availability, current workload), job priorities, and due dates.
- **Action Space**: Assignment of jobs to machines, sequencing of jobs on each machine, and rescheduling of jobs in case of disruptions.

---

## Slide n.47 → Title: Job Shop Scheduling – Reward Design

**Reward Design**: The reward is proportional to the efficiency of job scheduling and meeting deadlines:
- **Positive rewards** for minimizing the makespan (total completion time) of all jobs.
- **Negative rewards** for delays, idle times, and machine underutilization.
- **Additional positive rewards** for meeting or exceeding due dates and optimizing resource utilization.

Source: Y. Zhang et al., Dynamic job shop scheduling based on deep reinforcement learning for multi-agent manufacturing systems, Robotics and Computer-Integrated Manufacturing 78 (2022) 102412

---

## Slide n.48 → Title: Job Shop Scheduling – complete schema

**Image reference:** `images11b/image48.jpg`

**Image description:** Schema completo RL-based scheduling. Environment: Job queue → Assign tasks to devices → Machine, con frecce bidirezionali verso RL Agent. RL Agent: Decision-making module (rete neurale) con State space (Job state blu + Machine state blu). Frecce: Observe workshop state S_i, Chosen action a_i, Reward r_i. Sotto: framework completo con System features → Decision-making model (Multi-layer perceptron) → Action selection con tutte le macchine e Standby.

---

## Slide n.49 → Title: Task scheduling – Predictive Maintenance

**Image reference:** `images11b/image49.jpg`

**Image description:** Sinistra: schema della pipeline PdM (Predictive Maintenance) in tre fasi — Remote Monitoring (sensori deployati su fabbrica IoT, dati raccolti/salvati) → Failure Prediction (AI usata per predire i guasti dai dati raccolti; vengono generati automaticamente i maintenance ticket: Task Z, Task X, …, Task Y) → Task scheduling (i task di manutenzione sono schedulati e viene assegnato un tecnico). Etichette: "Inputs of this research work" per Remote Monitoring e Failure Prediction; "Contribution of this research work" per Task scheduling; "Main scope of Predictive Maintenance (PdM)" lungo l'intera pipeline. Destra: schema dell'ENVIRONMENT (Section 3.1) con agenti $A_1 … A_i$ che scambiano $a_i$ (action) e $o_i, r_i$ (observation, reward); MACHINES $M_1…M_i$ (States; Components C1…Ck con Life, State, failure dist.; Data: Assigned tech., #events; stati w=working, b=breakdown, m=maintenance) e TECHNICIANS $T_1…T_j$ (States; Data: Time to repair, Assigned machine; stati w=working, f=free).

Source: M.L. Ruiz Rodríguez et al., Multi-agent deep reinforcement learning based Predictive Maintenance on parallel machines, Robotics and Computer-Integrated Manufacturing 78 (2022) 102406.

---

## Slide n.50 → Title: Production Line Optimization

- In production line optimization, RL can help in balancing production rates, reducing bottlenecks, and improving overall efficiency.
- The RL agent observes the current state of the production line, including machine performance and product quality.
- It makes decisions on how to adjust machine settings, allocate resources, and schedule tasks to optimize the production flow.
- The feedback from the environment includes metrics like increased throughput, reduced cycle times, and improved product quality, which are used to refine the RL agent's strategies.

**Image reference:** `images11b/image50.jpg`

**Image description:** Destra sopra: schema "Manufacturing/Remanufacturing System": raw materials → S0 → MF1 → S1 → MF2 → S2 → customers, con sotto un "Reinforcement Learning / ad-hoc planning integrated framework" e due agenti (1st agent, 2nd agent); le frecce verticali indicano Selected Action, Action / Reward / System State per ciascun agente. Destra sotto: tabella "Factory Environment" con quattro colonne (Lithography, Implant, Buffer/Other, Furnace), righe Constraints (reticle management; setup optimization; batch transfer to the next step; time coupling) e Dispatching (ODD, FIFO; setup optimization, ODD, FIFO; — ; batching, ODD, FIFO), più tre righe TC1/TC2/TC3 con i Raw Process Times (RPTs in arbitrary time units, CoV del 50%, process flows re-entrant: es. Lithography 18.8/19.1/16.9, Implant 8.0/12.0/7.7, Buffer 25.0/25.0/25.0, Furnace 48.0/64.0/52.1; molteplicità 4x, 5x, 3x).

Source: Bernd Waschneck et al., Optimization of global production scheduling with deep reinforcement learning, Procedia CIRP, Volume 72, 2018, Pages 1264-1269, ISSN 2212-8271.

---

## Slide n.51 → Title: References

- Python package with tutorials to play with RL: https://gymnasium.farama.org/
- Free bible book about RL (Sutton & Barto): https://web.stanford.edu/class/psych209/Readings/SuttonBartoIPRLBook2ndEd.pdf

---

## Slide n.52 → Title: Thanks for your attention

Niccolò Giovenali — niccolo.giovenali@polito.it
