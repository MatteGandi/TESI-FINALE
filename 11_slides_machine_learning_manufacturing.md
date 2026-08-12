Type: slides
Chapter: 11
Topic: machine learning in manufacturing – data-driven manufacturing – quality control – predictive maintenance – maintenance strategies – KDD – data preprocessing – supervised/unsupervised/reinforcement learning – classification – regression – decision tree – SVM – KNN – linear regression – polynomial regression – deep learning – ANN – tool wear prediction
Priority: 1
Description: slide ufficiali della professoressa con descrizioni immagini integrate. fonte primaria autorevole.

# Analysis and Management of Production Systems
# Lesson 11: Machine Learning in Manufacturing

---

## Slide n.01 → Title

Course: Analysis and Management of Production System — Lesson 11: Machine learning in manufacturing
Lecturer: Prof. Giulia Bruno — giulia.bruno@polito.it

---

## Slide n.02 → Title: Data driven manufacturing

- **Data driven approach**: training with ample amount of data to learn the full physics of the phenomenon
- Popular because the abundant supply of big data and cheap computational infrastructure
- Fine for scenarios where complex relationships are present that are not easily described by known physics

---

## Slide n.03 → Title: Applications

- **Quality Control**: Monitoring product quality in real-time, identifying defects early in the production process and reducing waste
- **Predictive Maintenance**: Monitoring equipment and machinery in real-time to predict when maintenance is needed, reducing downtime and preventing unexpected breakdowns
- **Process Optimization**: Analyzing production data to optimize manufacturing processes, including cycle times, energy usage, and resource allocation, to improve efficiency and reduce costs
- **Energy Management**: Monitoring and optimizing energy usage in manufacturing facilities to reduce costs and minimize environmental impact
- **Demand Forecasting**: Using historical data to forecast product demand, enabling more efficient production planning and reducing excess inventory

---

## Slide n.04 → Title: Quality control

- Predict the quality of the product to decrease the reject rate
- Examples of quality predictions:
  - Surface roughness for cutting processes
  - Weld bead dimensions or tensile strength for welding processes
  - Surface or part defects for forming processes
  - Volume porosity for additive manufacturing processes

(Foto: difetti al microscopio; weld bead; difetti di pressofusione FLAKES/CRACK/DIE SHIFT/SCALE PITS; porosity Optimum/Keyhole/Subcontour)

---

## Slide n.05 → Title: Maintenance definition

Maintenance is the set of activities that have the objective of maintaining an element, machine or system, in a state in which it can perform its function.

Three steps: **MONITORING** → **DECISION** → **ACTION**

---

## Slide n.06 → Title: Degradation of performance

- Due to the degradation of the material or components of the object
- Depends on the age and/or usage of the object
- Influenced by the working conditions and the environment

(Foto: ingranaggio danneggiato; confronto New tip / Used tip)

---

## Slide n.07 → Title: Cost of maintenance

**DIRECT COSTS:** due to maintenance and repair actions; costs which may be tracked down easily in account books.

**INDIRECT COSTS:** resulting from the consequences associated with failure or unplanned maintenance actions; higher than the direct costs and depend on the engineered object; difficult to measure.

---

## Slide n.08 → Title: Maintenance strategies

**Image reference:** `images11/image08.jpg`

**Image description:** Albero gerarchico delle strategie di manutenzione. MAINTENANCE si divide in UNPLANNED (EMERGENCY: performed after a general emergency of the plant; BREAKDOWN: intervention only when the failure occurs) e PLANNED (PREVENTIVE: AUTONOMOUS [performed by the operator himself], SHUTDOWN [performed only while the system is not in use], PERIODIC [performed regularly, according a planning], PREDICTIVE [performed after the estimation of the system condition and time to failure]; PROACTIVE: revisions aimed to improving the value of a system, as opposed to all other corrective maintenance).

---

## Slide n.09 → Title: Predictive maintenance

- Maintenance strategy that tries to predict when a piece of equipment might fail so that maintenance work can be performed just before that happens
  - Predictions are based on the condition of the equipment evaluated based on the data gathered through the use of various condition monitoring sensors and techniques
- This approach promises cost savings over routine or time-based preventive maintenance, because tasks are performed only when warranted

**Image reference:** `images11/image09.jpg`

**Image description:** Grafico a barre "Predictive Maintenance Market Size, 2022 to 2032 (USD Billion)": valori crescenti da $4.5B (2022) a $49.34B (2032). Fonte: www.precedenceresearch.com.

---

## Slide n.10 → Title: Predictive maintenance – research trend

**Image reference:** `images11/image10.jpg`

**Image description:** Quattro grafici. (1) "Increasing research topic during the years": istogramma con crescita esponenziale di pubblicazioni PM. (2) "Publications in geographic areas": mappa mondiale con concentrazione in USA e Cina. (3) "Evolution of technologies": timeline 1990-2015 con tecniche (Fuzzy Classification, Neural Network, Markov Process, SVM, Data mining, ecc.). (4) "Publication trend of ML applications for PM": barre 2009-2018 con trend line crescente.

---

## Slide n.11 → Title: Example – CNC process

- CNC machines are programmable
- The program contains all necessary information to machine the part: Geometrical, Technological
- The program is read, interpreted and automatically executed by the MCU

(Foto: Milling machine e Turning machine; schema EIA/ISO Part Program → gestione utensili, azionamento assi, azionamento mandrino)

---

## Slide n.12 → Title: Example – CNC process – Flank wear

**Image reference:** `images11/image12.jpg`

**Image description:** Sinistra: foto della flank wear (VB misurato) su un inserto da taglio. Destra sopra: grafico Tool flank wear (FW) vs Time of cutting (min) con 3 fasi: I (Rapid initial wear, Break-in period), II (Steady-state wear region, Uniform wear rate), III (Failure region, Accelerating wear rate, Final failure). Destra sotto: curva Equipment Condition vs Time con Current Condition (verde) e Failure Condition (rosso), con Remaining Useful Life indicato. Nota: ISO 8688-1:1989 defines VB_max = 0.6mm.

---

## Slide n.13 → Title: Example – Welding process

- Joining technique: Resistance Spot Welding (RSW)
  - Two electrodes are pressed against the sheets to weld for a certain amount of time (squeeze time)
  - A high current flows through the electrodes and the sheet stack for a prefixed time (weld time)
  - The heat generated by the Joule effect provides the thermal energy to locally melt the sheets and form a nugget, which is the junction

(Foto: resistance spot welding con fascio luminoso visibile; video: https://www.youtube.com/watch?v=QDayHY-1obg)

---

## Slide n.14 → Title: Example – Welding process – Electrode wear

- Majority of the defective spot welds due to worn electrodes
- Electrode damage by wear due to electrical, chemical, mechanical and thermal phenomena
  - Enlargement of the electrode tip diameter
  - Reduction of the electrode length
  - Erosion of the electrode surface
- Electrode wear causes lower joint quality

**Image reference:** `images11/image14.jpg`

**Image description:** Sinistra: foto di elettrodi nuovi (coppie) e usati (forma deformata). Destra: grafico Tip Diameter (mm) vs Number of Welds (0-900): due curve Upper Tip (blu) e Lower Tip (rosso) con crescita progressiva del diametro (da ~5 mm a ~7.5 mm).

---

## Slide n.15 → Title: Knowledge discovery process (KDD)

**Image reference:** `images11/image15.jpg`

**Image description:** Flowchart KDD a gradini ascendenti: Data (cilindro verde) → Selection → Target Data → Preprocessing → Preprocessed Data → Transformation → Transformed Data → Data Mining → Patterns → Interpretation/Evaluation → Knowledge (cubo rosso).

---

## Slide n.16 → Title: Data preprocessing – validation and cleaning

Data validation and cleaning:
- Detect and manage the incorrect data
- Examples of data quality problems: Wrong data, Missing values, Duplicate data, Outliers

---

## Slide n.17 → Title: Data transformation/manipulation

- **Data reduction**: Aggregation, Sampling
- **Dimensionality reduction**: Feature selection, Feature creation
- **Discretization and binarization**
- **Attribute transformation**

---

## Slide n.18 → Title: Data mining vs Machine learning

**Image reference:** `images11/image18.jpg`

**Image description:** Due schemi affiancati. Sinistra: Data Mining — schema con Data (tabella) → Clustering, Association Rules, Predictive Modeling, Anomaly Detection. Destra: Machine Learning taxonomy wheel — al centro "Machine Learning" con tre rami: Unsupervised Learning (Clustering, Recommender Systems, Dimensionality Reduction, Big data Visualisation; applicazioni: Customer Segmentation, Targeted Marketing, Structure Discovery, Feature Elicitation, Image Compression); Supervised Learning (Regression, Classification; applicazioni: Advertising Popularity Prediction, Weather Forecasting, Market Forecasting, Estimating life expectancy, Population Growth Prediction, Identity Fraud Detection, Image Classification, Diagnostics, Customer Retention); Reinforcement Learning (Real-time decisions, Game AI, Robot Navigation, Skill Acquisition, Learning Tasks).

---

## Slide n.19 → Title: Supervised learning

**Image reference:** `images11/image19.jpg`

**Image description:** Schema supervised learning: Labeled Data (forme geometriche colorate con etichette Hexagon/Square/Triangle) → Model Training (ingranaggio) → Prediction (stelle) → classificazione in Square e Triangle. Sotto: Test Data (forme non etichettate). Uses labeled datasets to train algorithms to predict outcomes.

---

## Slide n.20 → Title: Unsupervised learning

**Image reference:** `images11/image20.jpg`

**Image description:** Schema unsupervised learning: Unlabelled data (forme miste non etichettate) → Model (ingranaggio) → Results (stelle) → Group 1 (esagoni), Group 2 (triangoli), Group 3 (quadrati). "Finding groups of objects such that the object of a group is more similar to the objects of the same group than to the objects of the other groups."

---

## Slide n.21 → Title: Reinforcement learning

**Image reference:** `images11/image21.jpg`

**Image description:** Schema RL: ellisse "Environment" con frecce che collegano State → Agent (robot toy) → Action. Freccia Reward torna da Environment ad Agent. "Training of an intelligent agent to take actions in a dynamic environment to maximize the cumulative reward."

---

## Slide n.22 → Title: Supervised learning – Regression vs Classification

Depending on the type of output variable:
- **Regression**: Predict a continuous variable (e.g., What will be the temperature tomorrow? → 84°F)
- **Classification**: Predict a class — binary or discrete variable (e.g., Will it be hot or cold tomorrow? → COLD | HOT)

---

## Slide n.23 → Title: Definition – Supervised learning

- Algorithms that use input objects (e.g., a vector of predictor variables) and a desired output value to train a model
  - The training data is processed, building a function that maps new data on expected output values
- Given a set of predictors $X = (X_1, ..., X_{|X|})$ referring to values of variables under analysis, the goals is choosing a model $f$ for the relation $Y = f(X) + \epsilon$ to estimate unknown values $\hat{Y} = f(X)$
  - $Y$ could be a vector if more than one target variables exists: $Y = (Y_1, ..., Y_{|Y|})$

---

## Slide n.24 → Title: Application example – tool wear prediction

Predict the wear of the tools → Problem of SUPERVISED LEARNING:
- **Regression**: predict the tool wear value (continuous value)
- **Classification**: predict the state of the tool (good/worn)

---

## Slide n.25 → Title: Framework – tool wear prediction

**Image reference:** `images11/image25.jpg`

**Image description:** Schema del framework completo: sinistra: Machine monitoring → Signal and Process Parameter Acquisition → Data Collection. Freccia verso: Data validation and Stationary window selection → Feature extraction → Feature normalization → Feature selection. Freccia verso destra: Model Training → Tool wear Prediction → Remaining Useful Life.

---

## Slide n.26 → Title: Process parameter data

Parameters set before the execution of the manufacturing process.

**Image reference:** `images11/image26.jpg`

**Image description:** Schema di un processo di fresatura con 5 parametri etichettati: CUTTING SPEED (freccia circolare attorno all'utensile), SPINDLE SPEED (freccia rotazione), FEED RATE (freccia orizzontale di avanzamento), DEPTH OF CUT (freccia verticale), MATERIAL con sottocategorie Hardness, Toughness, Wear resistance.

---

## Slide n.27 → Title: Sensor data

Parameters that describe physical effects generated by the manufacturing activity.

**Image reference:** `images11/image27.jpg`

**Image description:** Tabella Equipment vs Sensor type. Righe: Pump, Valve, Motor/Fan, Heat Exchangers, Steam Turbine, Electrical & Electronic Equipment, Cables and Connectors, Pump Seal, Piping/Structures, Compressor. Colonne: Vibration, Humidity, Ambient Temperature, Ambient Pressure, Acoustic Signal, Thermography, Motor Current, Insulation Resistance, Electrical Capacitance, Electrical Inductance. Checkmark nei campi applicabili.

---

## Slide n.28 → Title: Preprocessing – feature extraction

**Image reference:** `images11/image28.jpg`

**Image description:** In alto: schema di sliding window con segnale y, osservazioni centrate su t_i con finestra [t_i - w, t_i + w]. Sotto due tabelle affiancate. TIME DOMAIN features (9): Maximum (X_MAX), Mean (mu), Root mean square (X_RMS), Variance (X_V), Standard deviation (sigma), Skewness (X_S), Kurtosis (X_K), Peak-to-peak (X_P2P), Crest factor (X_CF). FREQUENCY DOMAIN features (7): Maximum of band power spectrum, Sum of band power spectrum, Mean of band power spectrum, Variance of band power spectrum, Skewness of band power spectrum, Kurtosis of band power spectrum, Relative spectral peak per band.

---

## Slide n.29 → Title: Supervised learning – results for tool wear

**Image reference:** `images11/image29.jpg`

**Image description:** Schema: Algorithm selection → Training → Test → Results. Sinistra: grafici VB (flank wear) e RUL (Remaining Useful Life) stimati (est_VB / est_RUL) vs reali (VB / RUL) per 3 run (tool 5, 7, 16). Destra: due boxplot RMSE per 5 metodi (BDT, BLR, DF, LM, NN): in alto rmse per VB, in basso rrse per RUL.

---

## Slide n.30 → Title: Real time utilization

**Image reference:** `images11/image30.jpg`

**Image description:** Sinistra: Proposed framework — DATA ACQUISITION and PROCESSING (sensori dalla MILLING PROCESS via sensori wireless) → TCM PREDICTION e RUL PREDICTION. Destra: Web application con campi: Material (Cast iron / Steel), Feed=0.5, DoC=1.5; output VB LEVEL=0.5, REMAINING RUNS=3.

---

## Slide n.31 → Title: Classification algorithms

**Base Classifiers:** Logistic regression, Decision Tree, Support Vector Machines, Nearest-neighbor, Rule-based methods, Deep learning algorithms.

**Ensemble Classifiers:** Boosting, Bagging, Random Forests.

---

## Slide n.32 → Title: Performance indicators for classification

- Comparison between actual values and predicted values
- 4 possible results for each sample: True positive, True negative, False positive, False negative
- Computation of the **confusion matrix**

**Image reference:** `images11/image32.jpg`

**Image description:** Confusion matrix 2×2: assi Actual condition (Positive/Negative) vs Predicted condition (Positive PP / Negative PN). Celle: True positive (TP) = Actual Positive, Predicted Positive; False negative (FN) = Actual Positive, Predicted Negative; False positive (FP) = Actual Negative, Predicted Positive; True negative (TN) = Actual Negative, Predicted Negative. Esempio di tabella con 12 individual numbers mostrando FN, TP, FP, TN.

---

## Slide n.33 → Title: Performance indicators for classification – formulas

From the confusion matrix:

$$\text{ACCURACY} = \frac{\text{correct values}}{\text{all values}} = \frac{TP + TN}{TP + FP + FN + TN}$$

$$\text{SENSITIVITY} = \frac{\text{correct positive}}{\text{real positive}} = \frac{TP}{TP + FN}$$

$$\text{PRECISION} = \frac{\text{correct positive}}{\text{predicted positive}} = \frac{TP}{TP + FP}$$

---

## Slide n.34 → Title: Regression algorithms

**Base regression:**
- Linear regression
- Polynomial regression
- Ridge regression
- Lasso regression
- Elastic Net regression

**Other classification-based algorithms:** Regression tree, Support vector regressor, Nearest-neighbor regressor, ...

---

## Slide n.35 → Title: Performance indicators for regression

$$MAE = \frac{1}{n}\sum_i |y_i - \hat{y}_i|$$

$$MSE = \frac{1}{n}\sum_i (y_i - \hat{y}_i)^2$$

The lower the values of MAE and MSE the better the model. MSE tends to penalize less errors close to 0.

$$R^2 = 1 - \frac{\sum(y_i - \hat{y})^2}{\sum(y_i - \bar{y})^2}$$

$R^2$ is close to 1 means most predicted values are equal to the original ones. $R^2$ negative or close to 0 means wrong predictions.

---

## Slide n.36 → Title: Decision tree

It works by creating a tree-like structure of decisions, where each decision splits the data into smaller and smaller subsets.
- Leaves represent class labels
- Branches represent conjunctions of features that lead to those class labels

Can be extended to regression problem, in this case it is called **Regression tree**. Among the most popular ML algorithms given their intelligibility and simplicity.

**Image reference:** `images11/image36.jpg`

**Image description:** Schema albero decisionale: Root Node → Split → due Decision Node → Split ciascuno → Leaf Node (classi). Un ramo ha un ulteriore Decision Node → Split → due Leaf Node.

---

## Slide n.37 → Title: Decision Tree: example

**Image reference:** `images11/image37.jpg`

**Image description:** Sinistra: tabella Data con colonne (categorical) Home Owner, (categorical) Marital Status, (continuous) Annual Income, (class) Defaulted Borrower — 10 record con valori Yes/No, Single/Married/Divorced, 60K-220K, No/Yes. Destra: DT model con nodo radice "Home Owner" → ramo Yes → foglia "NO"; ramo No → nodo "MarSt" → Single/Divorced → nodo "Income" → <80K foglia "NO", >80K foglia "YES"; → Married → foglia "NO".

---

## Slide n.38 → Title: Regression tree

Decision trees where the target variable can take continuous values.

**Image reference:** `images11/image38.jpg`

**Image description:** Sinistra: tabella con Predictors (Outlook, Temp, Humidity, Windy) e Target (Hours Played) — 14 osservazioni con valori Rainy/Overcast/Sunny, Hot/Mild/Cool, High/Normal, True/False, e ore 26-62. Destra: regression tree con nodo radice "Outlook" → Sunny/Overcast/Rainy; sotto Sunny: nodo "Windy" → FALSE=47.7, TRUE=26.5; sotto Overcast: foglia 46.3; sotto Rainy: nodo "Temp" → Cool=38, Hot=27.5, Mild=41.5.

---

## Slide n.39 → Title: Support vector machine

A sample is viewed as a dimensional vector and the objective is to find the hyperplane that better separate the points belonging to different classes (linear classifier). There are many hyperplanes that might classify the data. One reasonable choice as the best hyperplane is the one that represents the largest separation, or margin, between the two classes.

**Image reference:** `images11/image39.jpg`

**Image description:** Grafico 2D con punti cerchio (classe 1) e punti pieno (classe 2). Tre iperpiani H1 (rosso, non separa), H2 (verde, separa con piccolo margine), H3 (blu, separa con margine massimale). H1 does not separate the classes. H2 does, but only with a small margin. H3 separates them with the maximal margin.

---

## Slide n.40 → Title: Support vector regression

- Same procedure, but the aim is to find the hyperplane that best fits the data points
- Find the hyperplane that passes through as many data points as possible within a certain distance, called margin

**Image reference:** `images11/image40.jpg`

**Image description:** Grafico SVR: linea centrale (HyperPlane = 0), due Boundary Lines (+epsilon, -epsilon) come linee tratteggiate parallele. Punti dati + segnati sia dentro che fuori la banda epsilon.

---

## Slide n.41 → Title: K Nearest-Neighbor

**Image reference:** `images11/image41.jpg`

**Image description:** Scatterplot con due classi (+ e -). Punto rosso "Unknown record" al centro di un cerchio tratteggiato che include i K nearest neighbors (mix di + e -). K vicini di classe + → classificato come +.

Uses proximity to make classifications or predictions about the grouping of an individual data point.
- **Classification**: the object is assigned to the class most common among its k nearest neighbors
- **Regression**: the predicted value is the average of the values associated to the k nearest neighbors

---

## Slide n.42 → Title: Linear regression

It assumes a linear relationship between the independent variables and the target variables.

- **Simple linear regression**: $Y = \beta_0 + \beta_1 X_1$
- **Multiple linear regression**: $Y = \beta_0 + \beta_1 X_1 + \beta_2 X_{12} + \cdots + \beta_n X_n$

**Image reference:** `images11/image42.jpg`

**Image description:** Due grafici. Simple Linear Regression: scatter plot 2D con retta rossa che minimizza gli errori verticali. Multiple Linear Regression (2 Independent Variables x1, x2): scatter plot 3D con piano rosso che interpola i punti.

---

## Slide n.43 → Title: Polynomial regression

It is an extension of linear regression where the relationship between the variables is modeled using a polynomial equation. More flexibility in capturing nonlinear relationships between the input features and the target variable.

$$Y = \beta_0 + \beta_1 X_1 + \beta_{12} X_1^2 + \cdots + \beta_2 X_2 + \beta_{22} X_2^2 + \cdots$$

**Image reference:** `images11/image43.jpg`

**Image description:** Tre grafici affiancati mostrando lo stesso dataset con polinomi di grado crescente: degree=1 (Underfit, linea retta che non cattura il pattern), degree=3 (Correct Fit, curva che interpola bene i punti), degree=20 (Overfit, curva che passa esattamente per ogni punto oscillando fortemente).

---

## Slide n.44 → Title: Deep learning

**Image reference:** `images11/image44.jpg`

**Image description:** Sinistra: schema cerchi concentrici AI > ML > Neural Networks > Deep Learning, con tecniche elencate per ogni livello (Natural language processing, Visual perception, Intelligent robot, Automatic reasoning, Knowledge representation; k-Means, Support vector machine, Principal component analysis, Random forest, k-Nearest neighbor; Boltzmann neural networks, MLP; CNN, RNN, GAN, DBN). Destra sopra: Machine Learning pipeline — Input (foto auto) → Feature extraction (persona al computer) → Classification (rete neurale) → Output (Car/Not Car). Destra sotto: Deep Learning pipeline — Input (foto auto) → Feature extraction + Classification (rete profonda) → Output (Car/Not Car).

---

## Slide n.45 → Title: Artificial neural networks (ANN)

- Branch of machine learning models that are built using principles of neuronal organization constituting animal brains
- The basic building block is the **neuron**
- A set of different neurons are interconnected through the ANN in different layers
  - A network is called **deep** if it has at least 2 hidden layers
- A neuron receives data from the connected neurons, processes it and sends the output to the other neurons

**Image reference:** `images11/image45.jpg`

**Image description:** Sinistra: schema cerchi concentrici AI → Machine Learning → Deep Learning → ANN, CNN. Destra: "Architecture of a deep ANN" con tre layer visibili: Input Layer (nodi a sinistra), Hidden Layers (due layer centrali con nodi e connessioni dense), Output Layer (nodi a destra). Connessioni complete tra tutti i nodi di layer adiacenti (fully connected).
