## Answer

Data-centric curation strategies are overtaking raw scale by shifting focus from **volume** to **semantic density, geometric fidelity, and task-specific value**. The evidence highlights three primary mechanisms:

1.  **Dataset Distillation & Coreset Selection:** Moving beyond simple sampling to generating synthetic or highly representative subsets. **ManifoldGD** uses training-free hierarchical manifold guidance to create synthetic coresets that match full-dataset performance, while **BGFDQ** eliminates expensive bin-generation steps in dataset quantization, improving representational quality by adapting to sample-specific redundancy.
2.  **Active Learning & Progressive Filtering:** Instead of static curation, systems like **Refine** (from "Cleaning the Pool") use ensemble-based progressive filtering to remove uninformative instances before coverage-based selection, yielding up to 10% improvement over naive coreset methods.
3.  **Semantic & Density-Aware Curation:** Methods like **DKL** (CLIP-like Model as Density Ratio Estimator) curate data by retaining top semantic diversity (e.g., top 25% of pairs), beating no-filtering baselines with 1/4 the data. **Den-TP** addresses long-tail robustness by reshaping datasets at the sample level to balance high-density, safety-critical scenarios, rather than relying on feature-level debiasing.

**Where they fail to transfer:**
*   **Geometry Destruction:** In low-resource remote sensing, naive post-training pruning destroys accuracy unless coreset selection preserves local embedding geometry (**Geometry-Aware Coresets**).
*   **Task-Specific Metrics:** Generic learnability metrics fail in object detection; **DetGain** is required to decouple data flow from model internals to align with dataset-level mAP.
*   **Unlearning Risks:** Pruning-based unlearning risks concept recovery if "correct signs" and neuron magnitudes are not managed, indicating that structural curation can inadvertently preserve unwanted knowledge (**Roots Beneath the Cut**).

## Evidence

### ManifoldGD: Training-Free Hierarchical Manifold Guidance

**Summary:** A diffusion-based dataset distillation method that compresses large datasets into small synthetic coresets without optimization-based training loops, using hierarchical manifold guidance.

**Source Details:**
- Presentation: "ManifoldGD: Training-Free Hierarchical Manifold Guidance for Diffusion-Based Dataset Distillation"
- Presentation ID: -YiU2tru2B8
- Timestamp: 0.84-120.39s
- Type: [LOCAL]

**Verbatim Quote:**
> "Modern deep learning methods demand massive datasets, which are expensive to store and train on. Dataset distillation compresses a large dataset into small synthetic coreset, such that the model trained on the compressed set performs comparably to the one trained on the full dataset."

### Cleaning the Pool: Progressive Filtering in Active Learning

**Summary:** An ensemble active learning approach called "Refine" that uses progressive filtering to clean unlabeled pools of uninformative instances before applying coverage-based selection (e.g., uncertainty, herding).

**Source Details:**
- Presentation: "Cleaning the Pool: Progressive Filtering of Unlabeled Pools in Deep Active Learning"
- Presentation ID: -iLrkLYilZc
- Timestamp: 238.40-476.63s
- Type: [LOCAL]

**Verbatim Quote:**
> "We propose an ensemble active learning approach which we call refine. It is a two-stage procedure which first does progressive filtering and then coverage based selection... progressive filtering basically cleans the unlabelled pool through an ensemble of active learning strategies that keeps what's valuable and filters what's uninformative."

### DetGain: Model-Agnostic Data Curation for Object Detection

**Summary:** A post-hoc, model-agnostic image scoring metric aligned with dataset-level mAP, decoupling data flow from model internals to address the failure of generic learnability metrics in detection frameworks.

**Source Details:**
- Paper: "Online Data Curation for Object Detection via Marginal Contributions to Dataset-level Average Precision"
- Paper ID: 7e40dc41402d2620fe5bfe27b21456935ae229a557ec98d574863db6eb626c79
- Type: [LOCAL]

**Verbatim Quote:**
> "Such proper- ties make generic learnability metrics unreliable because teacher–student loss discrepancies often fail to reflect pre- diction quality in detection frameworks. DetGain instead offers a post-hoc, model-agnostic image score aligned with dataset-level mAP... We in- stead decouple the data flow from model internals, avoid..."

### Geometry-Aware Coresets for Remote Sensing

**Summary:** Demonstrates that data selection, quantization, and pruning are inseparable. Naive pruning destroys accuracy, but coreset selection that preserves local embedding geometry allows for performance recovery.

**Source Details:**
- Paper: "Geometry-Aware Coresets for Efficient Spatial Reasoning with Foundation Models in Low-Resource Remote Sensing"
- Paper ID: cvf_6513450a64c91c1776c6
- Type: [LOCAL]

**Verbatim Quote:**
> "Naive post-training pruning (PRUNE POST) destroys accuracy even at moderate sparsity levels, but a short fine-tuning (PRUNE TUNE) largely recovers perfor- mance, provided that the coreset preserves local embedding geometry. It helps in exploring that data selection, quanti- zation, and pruning are inseparable design choices."

### Den-TP: Density-Balanced Data Curation

**Summary:** A framework for trajectory prediction that addresses long-tail robustness by examining scenario importance and applying density-aware selection to reshape the dataset at the sample level, improving coverage of rare high-density scenarios.

**Source Details:**
- Paper: "Den-TP: A Density-Balanced Data Curation and Evaluation Framework for Trajectory Prediction"
- Paper ID: 822b95228bd08bc702a9cf884d6ad55760b7242e37983d1ff40d7ef6e7c08c66
- Type: [LOCAL]

**Verbatim Quote:**
> "In contrast, our method examines the importance of each scenario and ap- plies a density-aware selection strategy that reshapes the dataset at the sample level. By constructing a compact yet balanced subset, it improves coverage of rare high-density scenarios and enables more robust prediction in c..."

### BGFDQ: Bin-Generation-Free Dataset Quantization

**Summary:** A dataset quantization method that removes the computationally expensive bin generation step and adapts patch dropping to diverse redundancy levels, improving the representational quality of the quantized coreset.

**Source Details:**
- Paper: "Is Bin Generation Indispensable? A Bin-Generation-Free Dataset Quantization via Semantic Perspective"
- Paper ID: e42606e506be67e2a3a52ff4f3a5709d58682e560fe4f0534a220e8af2eead79
- Type: [LOCAL]

**Verbatim Quote:**
> "Existing ap- proaches rely on a bin generation step that is computa- tionally expensive and inefficient for large-scale datasets. Moreover, a fixed drop ratio in its patch dropping step fails to adapt to the diverse redundancy levels across samples, which degrades the representational quality of the quan- tized coreset."

### DKL: CLIP-like Model as Density Ratio Estimator

**Summary:** Uses CLIP outputs as foundational density ratio estimators to curate pre-training data by retaining top semantic diversity (e.g., top 25%), beating no-filtering baselines with significantly less data.

**Source Details:**
- Presentation: "CLIP-like Model as a Foundational Density Ratio Estimator"
- Presentation ID: 7A7boHJ0hvU
- Timestamp: 239.36-298.16s
- Type: [LOCAL]

**Verbatim Quote:**
> "We link each image text pair by DKL or DKLR retain only the top 25% and pre-train clip on the subset with just one quarter of the data. We beat no filtering on image net and we match the average performance of lay on 2B filtering and basic huristics."

### OpenMMReasoner: Transparent Data Curation

**Summary:** Introduces a transparent, two-stage recipe for multimodal reasoning with rigorous step-by-step data curation for an 874K-sample Co-Star dataset, addressing the lack of reproducible data creation strategies.

**Source Details:**
- Presentation: "OpenMMReasoner: Pushing the Frontiers in Multimodal Reasoning with an Open and General Recipe"
- Presentation ID: eLFB3VB0jCw
- Timestamp: 0.00-0.00s
- Type: [LOCAL]

**Verbatim Quote:**
> "In the SFT stage, we construct an 874K-sample Co-Star dataset with rigorous step-by-step data curation, providi..."

## Tensions And Caveats

*   **Metric Misalignment:** Generic learnability metrics (e.g., teacher-student loss) fail to reflect prediction quality in complex frameworks like object detection, requiring task-specific metrics like DetGain [EVIDENCE #1].
*   **Geometry Sensitivity:** Coreset selection must preserve local embedding geometry; naive pruning or selection without geometric awareness destroys model utility, particularly in remote sensing [EVIDENCE #5].
*   **Unlearning Risks:** Structural curation (pruning) can inadvertently preserve unwanted concepts if "correct signs" and neuron magnitudes are not explicitly managed, leading to concept recovery [EVIDENCE #16].
*   **Computational Trade-offs:** While dataset distillation reduces storage/training costs, methods like ManifoldGD still require diffusion-based generation, and bin-generation-free methods (BGFDQ) are necessary to avoid the computational overhead of traditional quantization [EVIDENCE #13, #7].

## Slide Implications

*   **Slide 1: The Shift from Scale to Curation**
*   *Key Point:* Data quality > Data quantity.
*   *Evidence:* DKL retains top 25% semantic diversity to beat no-filtering baselines [EVIDENCE #18]. ManifoldGD creates synthetic coresets matching full-dataset performance [EVIDENCE #13].
*   **Slide 2: Active Learning & Progressive Filtering**
*   *Key Point:* Clean the pool before selecting.
*   *Evidence:* "Refine" method uses ensemble filtering to remove uninformative instances, improving coreset performance by 10% [EVIDENCE #14, #19].
*   **Slide 3: Task-Specific & Density-Aware Curation**
*   *Key Point:* One metric does not fit all tasks.
*   *Evidence:* DetGain decouples data flow for object detection mAP [EVIDENCE #1]. Den-TP balances high-density safety-critical scenarios for trajectory prediction [EVIDENCE #3].
*   **Slide 4: Caveats in Curation**
*   *Key Point:* Curation can break geometry or preserve unwanted knowledge.
*   *Evidence:* Geometry-aware coreset selection is critical for remote sensing [EVIDENCE #5]. Pruning risks concept recovery if signs/magnitudes are ignored [EVIDENCE #16].
