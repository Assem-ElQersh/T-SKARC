# **Phase A Experimental Protocol: Phenomenological Validation of Conformal Selective-Risk Degradation under Continuous Temporal Staleness and Target Dynamics**

## **Executive Summary**

This document defines the Phase A experimental protocol for investigating whether continuous post-acquisition temporal staleness induces a reproducible, kinematics-dependent degradation of conformal selective-risk bounds in synchronized multimodal UAV perception. This phase strictly suspends the development of any novel risk-control architecture. The sole objective is to establish whether a stable, falsifiable empirical law governs the interaction between temporal asynchrony and target dynamics in degrading selective-risk behavior.

The central falsifiable hypothesis:

$$\frac{\partial^2 R}{\partial \Delta t \, \partial d_{\Delta t}} > 0$$

or stated plainly: **temporal staleness produces disproportionately greater selective-risk degradation when the target undergoes greater state evolution during the stale interval.**

If the hypothesized interaction is confirmed and shown to be predictable from deployment-observable state variables across independent trajectories and environments, it will scientifically justify Phase B (controller development). If the interaction proves chaotic, dataset-specific, or unpredictable, the research direction will be terminated under strict Go/No-Go criteria.

The experiment proceeds in two stages: a **Pilot** on a single dataset with reduced parameter space, followed by a **Full Benchmark** contingent on the Pilot demonstrating a meaningful interaction effect.

---

## **1. Formalizing the Dependent Variables: Selective-Risk Definition**

To avoid the post-hoc invention of statistical guarantees, the primary dependent variables and the selective-risk loss function are explicitly defined prior to model inference. We define an asymmetric selective-risk loss designed specifically for the operational constraints of Counter-UAS (C-UAS) detection, where false positives severely degrade operator trust.

In this binary detection setting, let $y \in \{0 \text{ (background)}, 1 \text{ (UAV)}\}$. We define a selective decision rule $\hat{y}_\lambda$ parameterized by the conformal threshold $\lambda$:

$$\hat{y}_\lambda(x) = \begin{cases} 1 & \text{if } 1 \in C_\lambda(x) \\ 0 & \text{if } 1 \notin C_\lambda(x) \text{ and } 0 \in C_\lambda(x) \\ \text{abstain} & \text{if } C_\lambda(x) = \emptyset \text{ or } C_\lambda(x) = \{0,1\} \end{cases}$$

The primary dependent variable is the **False Alarm Risk**:

$$\widehat{R}_{FA} = \frac{|\{i : \hat{y}_\lambda(x_i)=1 \wedge y_i = 0\}|}{|\{i : y_i = 0\}|}$$

measured alongside the **Missed Detection Risk**:

$$\widehat{R}_{MD} = \frac{|\{i : \hat{y}_\lambda(x_i)=0 \wedge y_i = 1\}|}{|\{i : y_i = 1\}|}$$

and the **Empirical Coverage**:

$$\widehat{\text{Coverage}} = \frac{|\{i : y_i \in C_\lambda(x_i)\}|}{n_{\text{test}}}$$

Supplemental metrics recorded at every experimental condition:
- Empirical prediction-set size $|C_\lambda(x)|$
- Empirical abstention rate $\widehat{R}_{\text{abs}}$
- Nonconformity score distribution statistics (mean, variance, quantiles)
- Change in class-posterior entropy: $\Delta H(p) = H(p_{\Delta t}) - H(p_0)$
- Change in UAV class posterior: $\Delta p_{\text{UAV}} = p_{\text{UAV}}(\Delta t) - p_{\text{UAV}}(0)$
- Embedding cosine similarity between synchronized and stale representations: $\text{sim}(z_0, z_{\Delta t})$

---

## **2. Dataset Selection and Statistical Independence Units**

To isolate the temporal variable, this experiment strictly avoids Radio Frequency (RF) data and artificial cross-domain dataset pairings. The protocol utilizes two genuinely synchronized, high-framerate RGB-Thermal multimodal datasets: the Multispectral UAV Detection Dataset (MUDD)[1] and the TDUAV dataset[2]. TDUAV is particularly critical as it contains 163,000 frames capturing highly dynamic intent-driven maneuvers across complex scenes (hills, towns, forests)[2].

The calibration and test splits are defined at the strict independence unit of the **entire flight/session trajectory**. Random frame-level splitting is strictly prohibited.

- **Training Split:** Flight/Session Group A
- **Calibration Split:** Flight/Session Group B (no tuning permitted on this partition after calibration)
- **Test Split:** Flight/Session Group C (untouched until final evaluation)

---

## **3. Baseline Validity Criterion**

The mechanistic justification for this step is: synchronization alone does not establish conformal validity. If the baseline is already materially miscalibrated, no temporal-degradation conclusion may be drawn.

**Protocol:**

```
Train on Group A
         |
Calibrate on Group B (compute nonconformity scores, determine quantile threshold)
         |
Evaluate on Group C (untouched test trajectories)
```

No tuning, threshold selection, or hyperparameter adjustment is permitted using Groups B or C after the initial calibration pass.

**Formal criterion:** Before temporal perturbation, the nominal conformal risk/coverage targets must be empirically achieved within a pre-specified tolerance on the untouched test set:

$$|\widehat{\text{Coverage}} - (1 - \alpha)| \leq \epsilon_{\text{cov}}$$

$$\widehat{R}_{FA} \leq \alpha_{FA} + \epsilon_{FA}$$

where $\epsilon_{\text{cov}}$ and $\epsilon_{FA}$ are pre-registered tolerances (e.g., $\epsilon_{\text{cov}} = 0.03$, $\epsilon_{FA} = 0.02$).

**Failure condition:** If the synchronized baseline violates these bounds, Phase A is declared invalid. No temporal-degradation experiment may proceed. The baseline model or calibration procedure must be diagnosed and corrected before re-attempting.

Report $\widehat{R}_{FA}$, $\widehat{R}_{MD}$, $\widehat{\text{Coverage}}$, mean prediction-set size, and abstention rate on untouched Group C trajectories. These constitute the pre-shift reference values.

---

## **4. Controlled C3 Latency Injection and the Matched Zero-Effect Control**

The independent temporal variable is continuous post-acquisition staleness, explicitly simulating Command, Control, and Communication (C3) network latency, not hardware-acquisition temporal integration.

During the inference phase on Test Group C, the thermal infrared sequence is synthetically delayed relative to the RGB sequence by a controlled offset:

$$\Delta t \in \{0, 50, 100, 200, 500\} \text{ ms (Pilot)}$$

$$\Delta t \in \{0, 25, 50, 100, 150, 200, 300, 500\} \text{ ms (Full Benchmark)}$$

### **The Matched Zero-Effect Control**

The mechanistic justification for this step is: unmatched comparisons between low-motion and high-motion segments confound kinematic effects with scene difficulty, target size, distance, illumination, and other covariates.

The protocol requires **matched** comparisons. For each high-dynamic trajectory segment used in the experimental group, identify a low-motion/hovering segment matched on:

| Confounder | Matching Criterion |
| :--- | :--- |
| Scene type | Same or equivalent scene category |
| Target distance | Within $\pm 20\%$ of mean target distance |
| Target apparent size | Within $\pm 25\%$ of mean bounding-box area |
| Illumination regime | Same broad category (day/dusk/night/IR-specific) |
| UAV type | Same airframe class where possible |
| Baseline confidence | Within $\pm 0.1$ of synchronized $p_{\text{UAV}}$ |
| Sequence length | Comparable number of frames |

The informative quantity is:

$$\Delta R_{\text{interaction}} = \Delta R_{\text{dynamic}} - \Delta R_{\text{static}}$$

computed within matched pairs, where $\Delta R = R(\Delta t) - R(0)$ for each metric. This difference isolates the kinematics-dependent component of degradation from the latency-only component.

The core prediction is:

$$\Delta R_{\text{dynamic}}(\Delta t) \gg \Delta R_{\text{static}}(\Delta t) \quad \text{for identical } \Delta t$$

---

## **5. Kinematic State Variables and Spatial Displacement**

The degradation of risk is hypothesized to be a function of staleness interacting with target motion. To prevent data leakage, the protocol strictly separates analysis variables from deployment-observable variables.

### **Phase A.1 (Analysis with Ground Truth)**

Map the degradation function using ground-truth kinematic variables from dataset annotations:

- $|\mathbf{v}_{GT}|$ (ground-truth velocity magnitude)
- $|\mathbf{a}_{GT}|$ (ground-truth acceleration magnitude)
- $d_{\Delta t} \approx |\mathbf{v}|\Delta t + \frac{1}{2}|\mathbf{a}|\Delta t^2$ (estimated spatial displacement during staleness)

The mechanistic justification for adding $d_{\Delta t}$ is: this quantity directly encodes the expected spatial mismatch between the stale modality and the true target state. Two examples:

$$v = 1 \text{ m/s}, \quad \Delta t = 500\text{ms} \Rightarrow d \approx 0.5\text{m}$$

$$v = 15 \text{ m/s}, \quad \Delta t = 500\text{ms} \Rightarrow d \approx 7.5\text{m}$$

These represent radically different temporal errors. The displacement $d_{\Delta t}$ may prove to be the cleaner explanatory variable because it captures the physical mechanism directly.

### **Phase A.2 (Observable Verification)**

If a relationship is established, repeat the analysis replacing ground-truth variables with estimated kinematics from auditable tracking models (constant velocity, 2D Kalman filter)[3]:

- $|\hat{\mathbf{v}}|$ (estimated velocity)
- $|\hat{\mathbf{a}}|$ (estimated acceleration)
- $\hat{d}_{\Delta t}$ (estimated displacement)

Motion regimes are categorically tracked as covariates: hover/static, straight-line constant velocity, and aggressive maneuver.

---

## **6. Operationalizing "Latent Semantic Confidence"**

The mechanistic justification for this step is: if risk degradation is entirely explained by bounding-box pixel overlap loss (IoU), then the finding is geometrically trivial and does not demonstrate a statistical phenomenon worthy of a controller. We must show degradation *beyond* what spatial misalignment alone predicts.

The following measurable quantities operationalize the concept of semantic confidence collapse:

| Quantity | Definition |
| :--- | :--- |
| $\Delta p_{\text{UAV}}$ | Change in UAV class posterior probability under delay |
| $\Delta H(p)$ | Change in predictive entropy of the class posterior |
| $\Delta \|C_\lambda\|$ | Change in prediction-set size |
| $\Delta s_{\text{nc}}$ | Change in nonconformity score |
| $\text{sim}(z_0, z_{\Delta t})$ | Cosine similarity between latent embeddings (synchronized vs. stale) |
| $\text{IoU}(\Delta t)$ | Bounding-box IoU between the stale annotation and the current ground truth |

**Criterion 4 test:** Regress risk degradation $\Delta R$ on $\text{IoU}(\Delta t)$ alone, then test whether adding $\Delta p_{\text{UAV}}$, $\Delta H(p)$, $\text{sim}(z_0, z_{\Delta t})$, and $\Delta s_{\text{nc}}$ significantly improves the model. If the semantic variables provide no additional explanatory power beyond IoU, Criterion 4 fails.

Formally, compare:

- **Model G (Geometric):** $\Delta R \sim \beta_0 + \beta_1 \cdot \text{IoU}(\Delta t)$
- **Model S (Semantic):** $\Delta R \sim \beta_0 + \beta_1 \cdot \text{IoU}(\Delta t) + \beta_2 \cdot \Delta p_{\text{UAV}} + \beta_3 \cdot \Delta H(p) + \beta_4 \cdot \text{sim}(z_0, z_{\Delta t})$

Criterion 4 passes if and only if Model S explains significantly more variance than Model G (likelihood-ratio test, $p < 0.01$).

---

## **7. The Experimental Sequence**

### **Stage 1: Pilot**

Scope: **One dataset** (TDUAV). Reduced parameter space.

| Parameter | Pilot Values |
| :--- | :--- |
| $\Delta t$ | $\{0, 50, 100, 200, 500\}$ ms |
| Motion regimes | 2 (low-motion, high-dynamic) |
| Baseline seeds | 3 random initialization seeds |

**Pilot measurements:** For each $(\Delta t, \text{regime})$ combination, record all dependent variables from Section 1.

**Pilot decision gate:** If there is no meaningful interaction between $\Delta t$ and motion regime (i.e., $\Delta R_{\text{interaction}}$ is statistically indistinguishable from zero across all $\Delta t$ values), **stop the experiment**. The phenomenon does not exist at a detectable magnitude, and no further resources should be invested.

If the Pilot shows a meaningful interaction, proceed to the Full Benchmark.

### **Stage 2: Full Benchmark**

Expand to both datasets with finer temporal resolution:

| Parameter | Full Benchmark Values |
| :--- | :--- |
| $\Delta t$ | $\{0, 25, 50, 100, 150, 200, 300, 500\}$ ms |
| Motion regimes | 3 (hover, constant velocity, aggressive maneuver) |
| Datasets | TDUAV and MUDD |
| Baseline seeds | 5 random initialization seeds |

**Full experimental progression:**

> 1. **Baseline Generation:** Evaluate synchronized conformal fusion ($\Delta t = 0$) on the temporally independent Test Split. Verify the Baseline Validity Criterion (Section 3). Record all baseline metrics.
> 2. **Univariate Temporal Shift:** Evaluate $\Delta R(\Delta t)$ ignoring kinematics.
> 3. **Bivariate Shift + Velocity:** Evaluate $\Delta R(\Delta t, v)$. Determine if velocity predictably scales the damage caused by $\Delta t$.
> 4. **Trivariate Shift + Acceleration:** Evaluate $\Delta R(\Delta t, v, a)$.
> 5. **Displacement Analysis:** Evaluate $\Delta R(\Delta t, d_{\Delta t})$. Test whether $d_{\Delta t}$ provides a cleaner single explanatory variable.
> 6. **Observable Variable Substitution:** Evaluate $\Delta R(\Delta t, \hat{v}, \hat{a}, \hat{d}_{\Delta t})$ to confirm the phenomenon is accessible to a deployed sensor system.

---

## **8. Statistical Analysis Framework**

### **8.1 The Null Model and Interaction Test**

The mechanistic justification for this step is: the central scientific claim is not merely $\Delta t \rightarrow R$ (latency hurts) but $(\Delta t, \text{motion}) \rightarrow R$ (the interaction is the phenomenon).

**Null hypothesis:**

$$H_0: \text{Degradation is explained by latency alone; motion state adds no explanatory power.}$$

**Alternative hypothesis:**

$$H_1: \text{Degradation depends on temporal staleness interacting with target dynamics.}$$

**Interaction regression model:**

$$R = \beta_0 + \beta_1 \Delta t + \beta_2 v + \beta_3 a + \beta_4 d_{\Delta t} + \beta_5 (\Delta t \cdot v) + \beta_6 (\Delta t \cdot a) + \beta_7 (\Delta t \cdot d_{\Delta t}) + \epsilon$$

Test $H_0: \beta_5 = \beta_6 = \beta_7 = 0$ via F-test or likelihood-ratio test.

**Nested model comparison:**

| Model | Formula |
| :--- | :--- |
| **Model A** (latency only) | $R \sim \Delta t$ |
| **Model B** (latency + velocity) | $R \sim \Delta t + v$ |
| **Model C** (latency + velocity + acceleration) | $R \sim \Delta t + v + a$ |
| **Model D** (latency + velocity + acceleration + displacement) | $R \sim \Delta t + v + a + d_{\Delta t}$ |
| **Model E** (full interaction) | $R \sim \Delta t + v + a + d_{\Delta t} + \Delta t \cdot v + \Delta t \cdot a + \Delta t \cdot d_{\Delta t}$ |

Test whether complexity (adding more variables and interactions) actually buys generalization, not merely in-sample fit.

### **8.2 Repeated-Measures Handling**

The mechanistic justification for this step is: multiple frames from the same trajectory are not independent observations. Treating thousands of correlated frames as independent samples produces absurdly deflated p-values and inflated significance, which is especially dangerous given that the entire project studies temporal dependence.

**Inferential unit:** The **flight/session/sequence** is the primary experimental unit for all inferential statistics.

**Procedure:** Compute per-trajectory summary statistics (mean $\Delta R$, mean $\Delta H(p)$, etc.) and conduct inferential tests (t-tests, ANOVA, regression) at the trajectory level.

**Alternative:** If the number of independent trajectories is too small for trajectory-level tests, use a hierarchical/mixed-effects model with random intercepts for trajectory nested within dataset:

$$R_{ij} = \beta_0 + \beta_1 \Delta t_j + \beta_2 v_{ij} + \beta_3 (\Delta t_j \cdot v_{ij}) + u_i + \epsilon_{ij}$$

where $u_i \sim \mathcal{N}(0, \sigma^2_u)$ is the random effect for trajectory $i$, and $j$ indexes experimental conditions.

Report both trajectory-level aggregated statistics and mixed-effects results. If they disagree, the trajectory-level result takes precedence for the Go/No-Go decision.

### **8.3 Predictability Assessment: Beyond $R^2$**

The mechanistic justification for this step is: a high $R^2$ on a single dataset may reflect overfitting and fail catastrophically on new scenes.

**Three-tier evaluation:**

| Tier | Definition | Scope |
| :--- | :--- | :--- |
| $R^2_{\text{within}}$ | Explained variance on test trajectories within the training dataset | Internal validity |
| $R^2_{\text{cross-session}}$ | Explained variance on held-out sessions not used in model fitting | Session generalization |
| $R^2_{\text{cross-dataset}}$ | Model fitted on TDUAV, evaluated on MUDD (and vice versa) | Environmental transfer |

For each tier, compare Models A through E (Section 8.1). The complexity that generalizes wins. If Model E overfits (high $R^2_{\text{within}}$, low $R^2_{\text{cross-dataset}}$), the simpler model that generalizes is preferred.

---

## **9. Strict Go/No-Go Decision Criteria**

Upon completion of the experimental sequence, the data will be evaluated against the following falsification criteria. The project proceeds to Phase B (Controller Development) if and only if **all** conditions are met.

- **Criterion 1 (Reproducibility):** Risk degradation with temporal offset ($\Delta t$) is reproducible across multiple independent flight sessions and environmental scenes in both TDUAV and MUDD datasets.

- **Criterion 2 (Matched Interaction):** The matched zero-effect control is validated. The interaction term $\Delta R_{\text{interaction}} = \Delta R_{\text{dynamic}} - \Delta R_{\text{static}}$ is materially and statistically larger than zero for identical $\Delta t$ values, using trajectory-level paired tests or mixed-effects models.

- **Criterion 3 (Airframe Generalization, Conditional):** When the dataset contains sufficient airframe diversity to support a genuine unseen-airframe split, the statistical relationship survives evaluation on held-out, unseen UAV airframes. If the dataset does not contain sufficient diversity, this criterion is noted as untestable and does not block the Go decision, but is flagged as a mandatory validation target for Phase B.

- **Criterion 4 (Beyond Geometric Overlap):** The observed risk degradation is not trivially explained solely by the loss of bounding-box pixel overlap. Formally, Model S (including semantic variables $\Delta p_{\text{UAV}}$, $\Delta H(p)$, $\text{sim}(z_0, z_{\Delta t})$) explains significantly more variance than Model G (IoU alone), per likelihood-ratio test at $p < 0.01$.

- **Criterion 5 (Generalizable Predictability):** A low-dimensional set of observable variables $(\Delta t, \hat{v}, \hat{a}, \hat{d}_{\Delta t})$ predicts the degree of selective-risk degradation substantially better than $\Delta t$ alone, measured via:
    - $R^2_{\text{within}} > 0.5$ (explanatory power)
    - $R^2_{\text{cross-session}} > 0.3$ (session generalization)
    - $R^2_{\text{cross-dataset}} > 0.2$ (environmental transfer)
    
    These thresholds are indicative; the critical requirement is that $R^2_{\text{cross-dataset}}$ is meaningfully positive.

- **Criterion 6 (Robustness):** The interaction effect ($\beta_5$, $\beta_6$, $\beta_7 \neq 0$ jointly) remains statistically significant ($p < 0.01$ on the joint F-test) across repeated random initialization seeds and strict flight-level calibration/test separations.

**Failure Condition:** If the analysis fails to meet any of these six criteria (with Criterion 3 conditionally excluded per dataset support), a formal **NO-GO** decision will be declared. A failure indicates that temporal staleness is too chaotic, dataset-specific, or poorly correlated with observable kinematics to justify the mathematical development of an age-aware conformal risk controller. In this event, the research direction will be terminated and reported as a negative phenomenological finding.

---

#### **Works cited**

> 1. Structure-Aware Heterogeneous Dual-Stream Network with Wavelet-Guided Fusion for UAV Infrared-Visible Object Detection - MDPI, [https://www.mdpi.com/2504-446X/10/8/614](https://www.mdpi.com/2504-446X/10/8/614)
> 2. CVPR Poster JTD-UAV: MLLM-Enhanced Joint Tracking and Description Framework for Anti-UAV Systems, [https://cvpr.thecvf.com/virtual/2025/poster/33012](https://cvpr.thecvf.com/virtual/2025/poster/33012)
> 3. Sentry-cal: conformal calibration of kinematic envelopes for visual trajectory prediction of Unmanned Aerial Vehicles (UAVS) - Research, Society and Development, [https://rsdjournal.org/rsd/article/download/51188/40148/517842](https://rsdjournal.org/rsd/article/download/51188/40148/517842)