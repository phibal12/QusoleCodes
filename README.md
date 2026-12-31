# QuSole: Quantum Social Lens Coding Simulator and Database
Technical: [![On GitHub](https://img.shields.io/badge/GitHub-SoftwareImpacts-009688.svg?style=flat&amp;logo=github)](https://github.com/SoftwareImpacts/SIMPAC-2024-159)
[![Mendeley Badge](https://img.shields.io/badge/Mendeley_Data-v.3%2B-%239D1620?logo=mendeley&logoColor=%239D1620
)](https://data.mendeley.com/datasets/gf2s8jkdjf/3)
[![VSCode Badge](https://img.shields.io/badge/Code%20in%20VS%20Code-v.1.3-blue.svg?style=flat&amp;logo=vscode)](https://codeocean.com/capsule/6853712/tree/v2/code/root/lab/sim/QFLCC%20classifiers/QAI-LCode_QFLCC.py)
[![Code in Python v>3.1](https://img.shields.io/badge/Python-v.3+-3776AB.svg?style=flat&amp;logo=python&amp;logoColor=white)](https://codeocean.com/capsule/6853712/tree/v2/code/root/lab/sim/QFLCC%20classifiers/QDF-LCode_IBMQ-2024-codable.py)
[![Jupyter Lab](https://img.shields.io/badge/Jupyter-Lab-F37626.svg?style=flat&amp;logo=Jupyter)](https://codeocean.com/capsule/6853712/tree/v2/code/root/lab/sim/QFLCC%20classifiers/QDF-LCode_IBMQ-2024-raw-codable.ipynb)
[![Open in Code Ocean](https://img.shields.io/badge/CS-Open_in_Code_Ocean-%2329A7DF?logo=codecrafters&logoColor=%2329A7DF
)](https://codeocean.com/capsule/6853712/tree/v2)
[![Retool](https://img.shields.io/badge/Retool-Code_%2B_Connect_DBs_%7C_v.2%2B-orange?logo=retool&logoColor=orange
)](https://codeocean.com/capsule/6853712/tree/v2)
[![Open as HTML/JS BI](https://img.shields.io/badge/BI-Visualize_Data_in_HTML_JS-%23FBBC04?logo=zaim&logoColor=%23FBBC04
)](./assets/datasets/PowerBI_QDF.pbix)
[![Open AI](https://img.shields.io/badge/Open_AI-OAI_Dataset_Analysis-purple?logo=openai&logoColor=purple
)](https://codeocean.com/capsule/6853712/tree/v2)
[![UN SDG](https://img.shields.io/badge/UN_SDG_AI-Qusole_SDG_results-blue?logo=unitednations&logoColor=blue
)](https://raw.githack.com/phibal12/QusoleCodes/main/assets/datasets/Qusole_SDGs_web.html)


Social: [![GitHub Profile](https://img.shields.io/badge/GitHub-phibal12%20profile%20+%20projects-009688.svg?style=flat&amp;logo=github)](https://github.com/phibal12)
[![Author's LinkedIn](https://img.shields.io/badge/LinkedIn-blue.svg?style=flat&amp;logo=linkedin&logoColor=white)](http://ca.linkedin.com/pub/philip-baback-alipour/b/b13/b35)

Academic: [![Author's ORCID](https://img.shields.io/badge/ORCID-0000--0003--1037--018X-A6CE39?logo=orcid)](https://orcid.org/0000-0003-1037-018X)
[![Author's Publications](https://img.shields.io/badge/Elsevier-Author_Publications-%23FF6C00?logo=elsevier&logoColor=%23FF6C00
)](https://www.sciencedirect.com/science/article/pii/S2665963824000915)

Legal: [![CC BY 4.0][cc-by-shield]][cc-by]
<hr/>

This repository contains the dataset, concept and code (<i>in progress</i>) for the Qusole (Quantum Social Lensing) CS (Code Simulator) as an addition (add-on) to the ongoing project of the Quantum Field Lens Coding algorithm, QFLCA (Quantum Field Lens Coding Algorithm).
A Qusole model examines  ($\pm$) products impacting societies, and provides solutions against the negative impacts, prior to occurrence through its simulation program as apart of the QFLCA project.
The QFLCA project repositories are available at https://data.mendeley.com/datasets/gf2s8jkdjf/3 and https://doi.org/10.24433/CO.9905505.v2, which include the code, project website documentation, and demo video files. The current status of the Qaunsole project is: "In Progress"

```mermaid
flowchart TD
    %% Define Global Styles
    classDef macro fill:#161b22,stroke:#30363d,stroke-width:2px,color:#c9d1d9
    classDef core fill:#0d1117,stroke:#58a6ff,stroke-width:3px,color:#fff
    classDef optimal fill:#238636,stroke:#fff,color:#fff,stroke-width:2px
    classDef indeterminate fill:#f85149,stroke:#fff,color:#fff,stroke-width:2px
    classDef ids fill:#a277ff,stroke:#fff,color:#000,stroke-width:2px
    classDef final fill:#0f1115,stroke:#f0e68c,stroke-width:3px,color:#f0e68c

    A["Macroscopic Qusole Dataset (M rows)\nImport: Orig C, κ, ρ"]:::macro --> B("QF-LCA Tri-Core Validator\nSubset Boundary N"):::core
    B --> B2("QDF Tripartite ABE Operation\n|T⟩|A⟩|B⟩|E⟩: (|A⟩ ⊗ |B⟩) ⊕ |E⟩\nDecode Bell State & Check C × 2 ≤ 2.0"):::core
    B2 --> C{"Thermodynamic\nGround State Evaluation"}:::core

    C -->|"P ≥ 0.67 & Stability ≤ 2.05"| D["Safe Ground State\nParameters Preserved"]:::optimal
    C -->|"P < 0.67 or Stability > 2.05"| E["Indeterminate State\nTrigger IDS Rerouting"]:::indeterminate

    subgraph IDS ["Intelligent Decision Simulator (Proportional Rerouting)"]
        E --> F["1. Microscopic Recalibration\nρ_rec = 2N / [3(N − 1)]"]:::ids
        F --> G["2. Ground State Stability\nκ_rec = √(1.95 / ρ_rec)"]:::ids
        G --> H["3. Probability Focusing\nShift d_rec for P ≥ 0.68"]:::ids
    end

    D --> V("Decoupled Simulated AI Validator Layer\nPreset Profiles (η = 0.1), Bounded by L±"):::core
    H -->|"Calculate S_rec and W_rec\nLabel: Stable (Optimal Reroute)"| V
    V --> I((("Final Validated\nDataset Report (.csv)"))):::final
```
  
### Image Description: QF-LCA Tri-Core Validator Flowchart

**Overview:**
This flowchart illustrates the thermodynamic evaluation and data rerouting architecture of the QF-LCA Tri-Core Validator. It demonstrates how macroscopic Target System (TS) data—such as datasets classifying cancer cells versus other cell types—is processed through strict microscopic subset boundaries at the QDF circuit level. This ensures that classifications are mathematically verified as safe, or dynamically corrected if indeterminate.

**Detailed Process Flow:**

1. **Data Ingestion (Input Phase):**
   * The process begins with the **Macroscopic QuSole Dataset Import**, which feeds historical parameters (Original Correlation $C$, Coupling $\kappa$, and Density $\rho$) representing the macroscopic Target System (TS) into the validator.
   * The **QF-LCA Tri-Core Validator** applies a strict Microscopic Subset Boundary ($N$) to map this macroscopic data down to the quantum double-field (QDF) circuit level.

2. **Thermodynamic Ground State Evaluation (Decision Node):**
   * The system evaluates each dataset row (e.g., a specific cell classification) against strict thermodynamic boundaries to determine entanglement stability. 
   
   * **Path A: Safe Ground State (Verified / Validated)**
     * *Condition:* Probability ($P$) $\ge 0.67$ AND Stability $\le 2.05$ satsifying the limtit $|\kappa^2|\rho \le 2$, according to [Chapter II of the Quantum Field Lens Coding dissertation](https://dspace.library.uvic.ca/items/1f92ade8-80c2-4580-ad03-16fb059133d2).
     * In the calculation engine of the QDF dataset validator, the code explicitly defines it as:
`const stability = (K * K) * rho;` "the validator calculates the boundary condition using the `(K * K) * rho` formula to determine if the state is stable. If the result exceeds the `2.05` threshold as `stability > 2.05`, the system returns a verdict of `LOSS` and triggers the IDS rerouting protocol."
       * *Stability Condition Example:*
       * <details>
           <summary><b>Click here to view a stable state classification</b></summary> What this means for the Target System (TS): If you are e.g., classifying cancer cells, the $|\kappa^2|\rho \le 2$ limit is the "heat limit" or "coherence limit" of the classification. If the density of the data ($\rho$) requires too extreme of a coupling force ($\kappa$) to process, the stability factor exceeds 2, meaning the classification is too chaotic to trust. By forcing the state back under the limit ($\le 1.95$), the framework guarantees that the classification is happening within a safe, calm, and mathematically verified quantum ground state!
       </details>
     * *Action:* The row has successfully reached the sublevels of the Ground State (GS) where the subset of particles safely entangles on microscopic levels. The TS classification (e.g., detecting a cancer cell) is strictly verified and validated. Original parameters are preserved.

   * **Path B: Indeterminate State (Unstable)**
     * *Condition:* Probability ($P$) $< 0.67$ OR Stability $> 2.05$.
     * *Action:* The particle entanglement is mathematically unstable, meaning the TS classification is uncertain or risky. This triggers the **Intelligent Decision Simulator (IDS) Rerouting** protocol.

3. **Intelligent Decision Simulator (IDS) Sub-Process:**
   * For indeterminate classifications, the IDS abandons the compromised parameters and calculates a definitive cure:
     1. **Microscopic Recalibration:** Calculates an optimal, strict subset density ($\rho_{rec} = \frac{2N}{3(N-1)}$) required for stable entanglement at the QDF circuit level.
     2. **Ground State Stability:** Computes a newly prescribed coupling coefficient ($\kappa_{rec} = \sqrt{\frac{1.95}{\rho_{rec}}}$) to guarantee the subset is locked safely under the boundary limit.
     3. **Probability Focusing:** Shifts the Lens Distance ($D_{rec}$) to pull the state into a minimum safe probability of $P \ge 0.68$, resolving the uncertainty.

4. **Output Generation (Final Phase):**
   * The IDS recalculates the Thermodynamic Entropy ($S_{rec}$) and Work Output ($W_{rec}$) for the corrected state.
   * Both paths converge to generate the **Final Validated Dataset Report**, yielding a unified dataset where every TS classification is proven thermodynamically stable and highly verified.
  
### Applied Example: Biomedical Target Systems (Cancer Cell Classification)

To understand the physical mechanics of the QF-LCA Tri-Core Validator, consider a macroscopic **Target System (TS)** representing a biomedical dataset tasked with classifying cancer cells versus healthy cells. The validator maps these macroscopic data rows down to the Quantum Double-Field (QDF) circuit level to test if the classification can achieve a stable, entangled **Ground State**.

**1. The Coherence Limit ($|\kappa^2|\rho \le 2$)**
At the core of the validation engine is the strict thermodynamic boundary limit: $|\kappa^2|\rho \le 2$. In the context of cancer cell classification, this equation represents the "coherence limit" or "heat limit" of the data. The interaction between the required classification force (Coupling, $\kappa$) and the complexity of the data subset (Density, $\rho$) determines if the diagnostic result is viable. 

**2. The Safe Ground State (Verified Classification)**
When a dataset row naturally evaluates with a Probability ($P$) $\ge 0.67$ and a Stability factor $\le 2.05$, the system has reached a **Safe Ground State**. Physically, this means the subset of particles has safely entangled at the microscopic sublevels of the QDF circuit. Practically, the TS classification is strictly verified—the system confidently confirms, without interference, that the data accurately identifies the cell type.

**3. Indeterminate States and the IDS "Cure"**
If the density of the biomedical data ($\rho$) requires too extreme of a coupling force ($\kappa$) to process, the stability factor exceeds the $2.05$ threshold. The classification becomes chaotic, uncertain, or "Indeterminate," meaning the diagnosis cannot be trusted. 

Rather than allowing the system to fail or simply flagging the error, the **Intelligent Decision Simulator (IDS)** actively intervenes:
* **Subset Recalibration:** The IDS abandons the unstable macroscopic density and recalculates the strict microscopic limit required for entanglement: $\rho_{rec} = \frac{2N}{3(N-1)}$.
* **Forced Stability:** It computes a newly prescribed coupling coefficient ($\kappa_{rec}$) based on this optimal density. 
* **The Mathematical Cure:** The IDS intentionally does not push the system to the absolute edge of failure (2.0). Instead, it locks the subset at a highly secure stability factor of **$1.95$**. 

By calculating this definitive mathematical cure, the QF-LCA framework forces the indeterminate state back under the physical limit, guaranteeing that the final classification is resolved within a safe, calm, and mathematically validated quantum ground state.

<kbd> ![UQFCM Example](./assets/img/SOCIMPAC_QFLCM.png) </kbd> 

The QFLC simulation program as part of QFCM (figure above) analyzes the measurement outcome probability ($\cal P$) data from datasets generated by Quantum Double-field (QDF) Circuits and Macroscopic Event from different labs (state samples like e.g., cancer cells and healthy cells). The datasets are compared between ES and GS states as a $\cal P$ indicator generated for measurement samples. Small dataset samples on a quantum scale denote:

- **a)** A particle pair’s energy state in a QDF (different GS states or sublevels of a GS, or see Sec. 3 of the published article at https://doi.org/10.1016/j.simpa.2024.100703), 
- **b)** a particle state in an SF, an ES relative to a GS from (a.), prior to its transform into a QDF, and, 
- **c)** the expected transformation of fields (ES $\longleftrightarrow$ GS) and their $⟨{\frak M}(\cal{P}, \psi_{ij})⟩$, as in Sec. 3 of the published article.

For more detailed illustration and the QFLCS itself, visit https://github.com/SoftwareImpacts/SIMPAC-2024-159. On the other hand, any dataset sample in the Qusole model to process from one scale to another by its simulator denote: <br>

- **a)** An event pair, a pair of human decision points or TSs from $2{\bf n}$ datasets (see Sec. 3.2 of the published Qusole article), <br>
- **b)** An entangled state between the dataset values determined after a QDF-based QAI dataset processing relative to an event or state from (a.), prior to its transform into a QDF as a TS:
  - QDF’s four operations on datasets (Quad-FOOD) are supported by the Qusole function, which generate a QDF-based QAI dataset: <i> dataset swapping, combining, shuffling </i> and <i>entanglement</i> between $2{\bf n}$ datasets, and, <br>
- **c)** the expected transformation of fields ($\boxed{+ {\rm TS}} \longleftrightarrow -{\rm TS}$) and their $⟨{\frak M}(\cal{P}, \psi_{ij})⟩$, as in Sec. 3 of the published Qusole article.

Either dataset samples after processing by the UQFCM at IDS decision points for the user of the program satisfy the following expected outcome as a strong prediction: 

**Strong prediction:** The probability of transitioning to a targeted state (TS) increases: prediction values improve from $\color{orange}{\langle {\cal P} \rangle \geq 1/N} \to (2N/3) \langle {\cal P} \rangle \geq 2/3$ as more QDFs (at various scales: <u><i> events </i></u> $\leftarrow 2n$ <i>qubit</i> scale) are used.
  

|<kbd> ![Qusole Example 01](<./assets/img/SOCIMPAC_Example01.png>) </kbd>|
|:--:| 
|*An example of the Qusole function for Table 1 examples in the Qusole paper.
Information from social media DBs are propagated by a media actor at an IDS point [START].
Real-time algorithms and applications evaluate the information to see if it is classed as an MDM (mis/dis/malinformation), a threat, or an attack.
Upper left, with the emphases on cyber-threat and security, here its data submitted to the UQFCM for an IDS solution. QDF algorithm is used to predict further prorogation or necessary corrections needed for the users (including the media actor) of that information in the future, if an MDM is validated preemptively on its credibility and objectivity (top-left to bottom-left).
This is done by QDF entanglement complementing the Quad-FOOD between datasets (bottom-center), which is submitted to the QDF program of the UQFCM to generate its QAI map. The analyzed dataset results from the Quad-FOOD in the UQFCM model, and QAI map $\langle {\cal P} \rangle$ projections, are presented to the UQFCM user for an IDS decision [HALT] over a TS, or SDGs \#3, 4, 11 and 16*|

Qusole application highights and its future 
---

**Most Important Information & Highlights:**

- **Core Idea:**  
  Societies aim to achieve SDGs by producing and managing multiple events to reach a target state (TS). A TS is attainable by using QFCMs that simulate events.

- **Key Concept – Social Lensing (SoLe) Vector:**  
 this TS is described as a social lensing vector, representing an event’s impact on society from the smallest (quantum/qubit) to the largest (macro/𝑁 fields) scale.

- **Quantum Double-Field (QDF) Algorithm:**  
  - A QDF algorithm is used to simulate physical systems and predict events with high probability.
  - The probability of transitioning to a targeted state increases: prediction values improve from $\color{orange}{\langle {\cal P} \rangle \geq 1/N} \to (2N/3) \langle {\cal P} \rangle \geq 2/3$ as more QDFs (at various scales) are used.

- **Application Example – Cybersecurity:**  
  - Prevent misinformation/cyber threats by strong predictions based on (de-)focusing state distributions from a QDF as a Qusole method in cybersecurity.

- **Data & Algorithms:**
- Datasets are processed/combined with QFLC and AI datasets, mapped as Qusole codes allow for robust event prediction and classification at decision points.

- **Practical Examples:**  
  - **Medicine:** Reconstruct damaged DNA to predict virus/cancer targets and their interaction with healthy cells.
  - **Law:** Distinguish genuine from forged documents using QDF probabilities.

- **Broader Goal:**  
  Outlining these concepts and applications proposes the use of “Qusole” to create a more sustainable global environment.

---

- **Summary of Concept:**  
This project introduces an advanced, quantum-inspired framework (QDF, SoLe/Qusole, QFLC) for simulating, predicting, and managing events that impact societies at every scale, aiming to improve decision-making in critical fields (like cybersecurity, medicine, and law) and ultimately support global sustainability.

**Structure Notes:**  
- General concept with key terms defined explaining the Qusole algorithm, which provides real-world examples, and concludes a vision for global impact based on a QDF strong prediction method.
- The most technical and central elements are the definitions of TS, SoLe, QDF, QFLC, and their interrelations.

|<kbd> ![Qusole Example 02](<./assets/img/SOCIMPAC_Example02.png>) </kbd>|
|:--:| 
|*QDF Circuit Measured from a Sum (&nbsp;&Sigma;&nbsp;) of Single Field (SF) to QDF Transformations of Qbit-pairs*|

This repository's file structure is a sample mirror of the Mendeley repository file structure of v3+ at https://data.mendeley.com/datasets/gf2s8jkdjf/3, but with a much smaller file size for efficient download and use of the QFLCA project's code without the documentation (website) and demo video files. Certain small updates have been made in the main python file uploaded on Code Ocean for minor debugging purposes at https://doi.org/10.24433/CO.9905505.v2 or [Code Ocean](https://doi.org/10.24433/CO.9905505.v2). 

* QFLCA project's code without the documentation (website) and demo video files can be found under the <code></code/root/lab/sim/QFLCC classifiers></code> directory in <code></code/root/lab/sim/QFLCC classifiers/docs></code> and <code></code/root/lab/sim/QFLCC classifiers/site></code> folders at https://doi.org/10.24433/CO.9905505.v2 or [Code Ocean](https://doi.org/10.24433/CO.9905505.v2).
* The main file is <code></code/root/lab/sim/QFLCC classifiers/QAI-LCode_QFLCC></code> which imports and executes the <code></code/root/lab/sim/QFLCC classifiers/QDF-LCode_IBMQ-2024-codable></code> or <code>QDF-LCode_IBMQ-2024</code> code for the simulation under Win OS or Linux OS.

|<kbd> ![QInspire QDF_Circuit Experiment](<./root/lab/sim/QFLCC classifiers/QI_Exp_03.png>) </kbd>|
|:--:| 
|*QInspire QDF Circuit Experiment*|
|&#8597;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#8597;|
|<kbd> ![QInspire QDF_Circuit_Experiment Results](<./root/lab/sim/QFLCC classifiers/QI_Exp_03_H.png>) </kbd>|
|*QInspire QDF Circuit Experiment Results*|
|<kbd> ![IBM QDF_Circuit_Experiment](<./root/lab/sim/QFLCC classifiers/QDFCircuit_2023.png>) </kbd>|
|*IBM QDF Circuit Experiment*|
|${\color{orange}{In(}} {\color{red}{[\ QInspire\ ,\ IBMQ\ ]\ } }QDF\ Circuit\ {\color{orange}{)&nbsp;&#8594;&nbsp;}} {\color{orange}{QFLCS}} {\color{orange}{&nbsp;&#8594;&nbsp; Out(}}{ {\color{red}{[\ QInspire\ ,\ IBMQ\ ]\ }}  QDF\ Circuit\ Data\ }{\color{orange}{)&nbsp;&#8594;&nbsp; In(}}{\color{green}{QFLCC}}{\color{orange}{)&nbsp;&#8594;&nbsp; Out(&#8628;)}}$|
|<kbd> ![QDF_Circuit_Sim and Dataset Analysis](QDF_circuit_screenshot.jpg) </kbd>|
|${\color{red}{[\ QInspire\ ,\ IBMQ\ ]\ }} QDF\ Circuit\ Simulation\ and\ Dataset\ Analysis\ by\ QFLCS\ and\ QFLCC\$|

* For the QDF datasets, we recommend downloading the entire <code><root/...></code> directory according to the folder structure and run <code>[QAI-LCode_QFLCC.py]</code> in VSC with python latest packages installed for Windows OS (the QDF game is developed for Windows OS, yet parts of the code for sound and display can be rewritten for Linux OS), e.g. <code>"winsound"</code> package as a compatible option. Other packages are needed to be installed or code rewritten for <code>"sound"</code> and <code>"display"</code> compatibility under other operating systems.
* The <code>[QAI-LCode_QFLCC.py]</code> file has a Pygame GUI and other packages suited for local machine runs, rather than running this file on the [Code Ocean](https://doi.org/10.24433/CO.9905505.v2) platform which could take hours to compile and run a compatible program/game with packages. 
However, the <code>[QDF-LCode_IBMQ-2024-codable.py]</code> can be run here as the core of the simulation program simulating the QDF circuit. 
A short presentation explaining these points are given in the <code></site/assets/video></code> directory as the <code>[QAI-COcean-Demo.mp4]</code> file from [Code Ocean](https://doi.org/10.24433/CO.9905505.v2).


* The User and Developer's documentation/manual/demo is found under the <code></code/root/lab/sim/QFLCC&nbsp;classifiers></code> directory, as <code><site-prints/...></code> and <code><site/...></code> contents.
* In each folder: <code><QFLCC classifiers/IBMQ>, <.../sim/QAI>, </QFLCC classifiers></code>, and <code><QI/...></code>, under <code></code/root/lab/sim></code>, <code>[Tips.txt]</code> and/or <code>[ReadMe.txt]</code> files exist to explain the contents of that directory. Also, under <code></code/root/lab></code> directory, a ReadMe file exists explaining the manual computation and presentation parts of the project.

# Visual Project Summary
The QFLCA project is going through stages of development resulting in software products, such as QFLCC and QFLCS programs. These products have been summarized in form of peer-reviewed published articles with their corresponding Graphical Abstracts representing this project.  
The SDG results are presented for the Qusole project in progress as well: 

|<kbd> ![SDG Results](./assets/img/elsevier-sdg-multi-mid-full.png) </kbd>|
|:--:| 
|*An SDG wheel of SDG P Results for the Qusole project in progress ([![click here to view the SDG webpage and dataset](https://raw.githack.com/phibal12/QusoleCodes/main/assets/datasets/Qusole_SDGs_web.html)](https://raw.githack.com/phibal12/QusoleCodes/main/assets/datasets/Qusole_SDGs_web.html))*|

* The following figure is a downloadable High-Res Graphical Abstract of the published QFLCS article in Software Impacts, Elsevier BV, at: https://www.sciencedirect.com/science/article/pii/S2665963824000915
 
|<kbd> ![QFLCS Graphical Abstract (SIMPAC journal)](./root/SOCIMPAC_GAbstract.png) </kbd>|
|:--:| 
|*Graphical Abstract of Qusole*|

* The following figure, is a downloadable High-Res Graphical Abstract of the published QFLCA article in Data in Brief, Elsevier BV, at: https://www.sciencedirect.com/science/article/pii/S2352340924007546

|<kbd> ![QFLCA Graphical Abstract (DIB journal)](./root/DIB_GAbstract.png) </kbd>|
|:--:| 
|*Graphical Abstract of QFLCA Dataset*|

* The following figure is a downloadable High-Res Graphical Abstract of the published QFLCA article in MethodsX, Elsevier BV, at: https://www.sciencedirect.com/science/article/pii/S221501612300136X

|<kbd> ![QFLCA Graphical Abstract (MethodsX journal)](./root/MethX_GAbstract.png) </kbd>|
|:--:| 
|*Graphical Abstract of QFLCA Model and Method*|

# Codes and Dataset Samples
Logic of the Qusole Codes (Python Implementation)

The paper references the QF-LCC (Quantum Field Lens Coding and Classification) program. While the full library is extensive, the core logic follows this flow:

A. Quad-FOOD Dataset Operations
The script processes datasets using four functions to prepare the "QAI map":
- **1.** Swap: Interchanges qubit states between datasets.
- **2.** Combine: Merges classical and quantum data points.
- **3.**  Shuffle: Randomizes state distributions to break "loop locks" or errors.
- **4.** Entangle: Maps $N$-qubit states over an entanglement length ($L_{\cal E}$).

B. Predictive Function Structure
The Python script (often named QAI-LCode_QFLCC.py or similar in the author's GitHub) uses a functional component $\mathfrak{M}_{QSole}$ to evaluate events:

```python
# Conceptual logic of the Qusole Lensing Component
def M_QSole(event_input, target_state_P):
    # 1. Apply QDF transformation to double the probability space
    doubled_P = (2 * N / 3) * target_state_P
    
    # 2. Measure Entanglement Entropy (EE) and Correlation (C)
    if doubled_P >= 0.67 and delta_C == 1:
        verdict = "TRUE"  # Strong Prediction / TS Hit
    else:
        verdict = "FALSE" # Unattainable / Weak Prediction
        
    return verdict
```

C. Generating Validation Verdicts (VVs)
The results are outputted as binary verdicts (Yes/No) that guide the Intelligent Decision Simulator (IDS). These are typically exported in <code>.csv</code> or <code>.json</code> formats for visualization in tools like Power BI or Retool.

## Next Steps
We focus on the entanglement entropy (EE) calculation formulas, and we look at how this model is specifically applied to detecting misinformation (MDM) in social media datasets.

To analyze the Qusole (Quantum Social Lensing) codes, you can use a dataset structured to represent discrete societal events as "qubit-to-macro" states. The paper specifically highlights Misinformation, Disinformation, and Malinformation (MDM) in social media as a primary test case (pp. 1, 4).
Sample Dataset: Social Media MDM Analysis
The following represents a typical input dataset (MDM_Social_Lensing.csv) used to generate a Validation Verdict (VV) for strong predictions (pp. 2, 7).

## Sample Dataset: Social Media MDM Analysis
The following represents a typical input dataset (MDM_Social_Lensing.csv) used to generate a Validation Verdict (VV) for strong predictions (pp. 2, 7).

| First Header | Second Header |
| ------------- | ------------- |
| Content Cell | Content Cell |
| Content Cell | Content Cell |

How the Code Analyzes this Data
When you run this through the QF-LCC (Quantum Field Lens Coding and Classification) algorithm, it performs the following transformations (pp. 3, 6):
Identify the Social Lensing Vector: It maps the "Reach" and "Source" into a target state (TS) vector (p. 2).
Apply QDF Doubling: It takes the "Initial Prob" (
) of 
 and applies the 
 transformation.
Result: The probability of a "Risky" transition is boosted to 
 (the strong prediction threshold) (pp. 1, 6).
Measure Entanglement Entropy (EE): Using the 
 and 
 columns, the code determines if the "Risky" state is becoming entangled across the network. If 
, the prediction is considered a "100% TS Hit" (p. 6).
Output Validation Verdict (VV):
E-001: Returns VV = TRUE (Strong prediction of an MDM spread attack).
E-002: Returns VV = FALSE (Weak correlation, likely a non-event) (pp. 6-7).
Available Repositories
You can find more extensive versions of these datasets (in .csv, .json, or .xml formats) and the source code on the author's official project pages:
Mendeley Data: QF-LCA Dataset (pp. 1, 12).
GitHub: phibal12/QusoleCodes (pp. 1, 12).


[Link to QSole Codes and Datasets supplementary file.](<root/Codes_Datasets.md>)

# Citation
If you find this repository useful in your research, please cite one or both of the following articles as: 
<hr />

- P. B. Alipour, T. A. Gulliver,
QF-LCA Dataset: Quantum Field Lens Coding Algorithm for System State Simulation and Strong Predictions, Data in Brief, Eslevier BV,
2024, 110789, ISSN 2352-3409, https://doi.org/10.1016/j.dib.2024.110789.

```
@article{110789, 
author = {Alipour, P.B. and Gulliver, T.A.},  
title = {QF-LCA Dataset: Quantum Field Lens Coding Algorithm for System State Simulation and Strong Predictions}, 
journal = {Data in Brief, Eslevier BV}, 
year = {2024}, 
artnum = {110789}, 
doi = {10.1016/j.dib.2024.110789}, 
url = {https://www.sciencedirect.com/science/article/pii/S2352340924007546} 
}
```

- P. B. Alipour, T. A. Gulliver,
QF-LCS: Quantum Field Lens Coding Simulator and Game Tool for Strong System State Predictions, Software Impacts, Eslevier BV,
2024, 100703, ISSN 2665-9638, https://doi.org/10.1016/j.simpa.2024.100703.

```
@article{100703, 
author = {Alipour, P.B. and Gulliver, T.A.}, 
title = {QF-LCS: Quantum Field Lens Coding Simulator and Game Tool for strong system state predictions}, 
journal = {Software Impacts, Eslevier BV}, 
pages = {100703}, 
year = {2024}, 
issn = {2665-9638}, 
doi = {doi.org/10.1016/j.simpa.2024.100703}, 
url = {https://www.sciencedirect.com/science/article/pii/S2665963824000915} 
}
```

<hr />

[![CC BY-NC-ND 4.0][cc-by-nc-nd-shield]][cc-by-nc-nd]

This work is licensed under a
[Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International License][cc-by-nc-nd].

[![CC BY-NC-ND 4.0][cc-by-nc-nd-image]][cc-by-nc-nd]

[cc-by-nc-nd]: http://creativecommons.org/licenses/by-nc-nd/4.0/
[cc-by-nc-nd-image]: https://i.creativecommons.org/l/by-nc-nd/4.0/88x31.png
[cc-by-nc-nd-shield]: https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-lightgrey.svg
