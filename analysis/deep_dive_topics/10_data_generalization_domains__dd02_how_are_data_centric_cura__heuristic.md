## Answer

Data-centric curation strategies are overtaking raw scale by shifting from "more data" to "smarter data selection" and "synthetic compression." The evidence highlights three primary mechanisms:

1.  **Active Learning (AL) for Annotation Efficiency:** AL strategies like **PAL** (Portable Active Learning) and **ActiveAD** prioritize high-uncertainty, rare-class, or safety-critical samples, drastically reducing annotation costs in long-tailed domains (e.g., autonomous driving) while maintaining model performance.
2.  **Dataset Distillation (DD) via Generative Priors:** Methods like **DMGD**, **IMS3**, and **Learnability-Guided Diffusion** use diffusion models to synthesize compact datasets that match the semantic distribution of large corpora. This addresses the "distribution shift" and "redundancy" inherent in earlier optimization-based distillation, enabling training on synthetic data that generalizes across architectures.
3.  **Coreset Selection with Soft Labels:** Moving beyond hard labels, techniques like **Teacher-Guided Soft Labels** leverage pre-trained teacher models to identify informative samples, improving coreset selection accuracy by capturing nuanced sample utility that one-hot vectors miss.

**Where They Fail to Transfer:**
*   **Inconsistency in AL:** Active learning strategies are highly context-dependent; a strategy effective in early cycles may drop off later or fail in different scenarios (Evidence #25).
*   **Distributional Misalignment in DD:** Diffusion models optimized for generative likelihood often misalign with task-specific training dynamics, leading to "distributional aggregation" errors (Evidence #26).
*   **Cross-Architecture Generalization:** While realism improves generalization, distilled data often struggles to transfer to architectures significantly different from the training setup without specific regularization (Evidence #15).

## Evidence

### Portable Active Learning (PAL)

**Summary:** PAL is an annotation-efficient active learning framework for object detection that jointly exploits image-level signals, class-imbalance cues, and instance-level uncertainty. It uses a GUIDE score incorporating class-weighted image entropy, rare-class driven diversity, and rank-conditioned similarity penalty to select informative batches.

**Source Details:**
- Presentation: "Portable Active Learning for Object Detection"
- Presentation ID: f3e0b093b4294c60080d6dd69cda92c66e329156d572c8f14385a9a5705096e3
- Timestamp: N/A (Paper Text)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/f3e0b093b4294c60080d6dd69cda92c66e329156d572c8f14385a9a5705096e3.pdf`

**Verbatim Quote:**
> "We present Portable Active Learning (PAL)... PAL selects annotation batches that are informative, diverse, and address class imbalance... The GUIDE score incorporates: class-weighted image entropy, rare-class driven diversity index, and rank-conditioned similarity penalty." (Evidence #22, #23)

**Source Type:** [LOCAL]

### ActiveAD: Autonomous Driving Active Learning

**Summary:** ActiveAD addresses the long-tail issue in autonomous driving where most data is trivial. It poses the question of whether all raw data needs annotation, demonstrating that selective annotation of safety-critical cases is sufficient for optimal performance, alleviating data-related bottlenecks.

**Source Details:**
- Presentation: "ActiveAD: Planning-Oriented Active Learning for End-to-End Autonomous Driving"
- Presentation ID: b32618de6d4c273f14605be613f2d36f9994b27c0b8c6589d24cb591d67547fa
- Timestamp: N/A (Paper Text)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/b32618de6d4c273f14605be613f2d36f9994b27c0b8c6589d24cb591d67547fa.pdf`

**Verbatim Quote:**
> "Even worse, it is widely acknowledged that the AD task has serious long-tailed issues... only a few cases are safety-critical. Thus, strategies to alleviate data-related issues are of prime importance... we demonstrate that the annotation of all collected raw data is not necessary to achieve optimal performance." (Evidence #28)

**Source Type:** [LOCAL]

### DMGD: Train-Free Dataset Distillation

**Summary:** DMGD proposes a train-free dataset distillation method using diffusion models. It introduces Dual-Matching Guided Diffusion with Semantic Matching and Distribution Matching objectives. It proves that under semantic alignment, the optimal transport (OT) distance serves as an upper bound for risk discrepancy, avoiding additional fine-tuning stages.

**Source Details:**
- Presentation: "DMGD: Train-Free Dataset Distillation with Semantic-Distribution Matching in Diffusion Models"
- Presentation ID: f1bb39364429ac4a1a3d8869d89b0313732c40b3c6cd339674f5c1535f2e9d1d
- Timestamp: N/A (Paper Text)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/f1bb39364429ac4a1a3d8869d89b0313732c40b3c6cd339674f5c1535f2e9d1d.pdf`

**Verbatim Quote:**
> "We prove that under semantic alignment, the optimal transport (OT) distance between surrogate and target datasets serves as an upper bound for their risk discrepancy. Thus, we propose the Dual-Matching Guided Diffusion Model (DMGD)... incorporating two decoupled objectives: Semantic Matching and Distribution Matching." (Evidence #13)

**Source Type:** [LOCAL]

### IMS3: Breaking Distributional Aggregation

**Summary:** IMS3 identifies a fundamental goal misalignment in diffusion-based dataset distillation: diffusion models optimize for generative likelihood rather than task-specific training dynamics. It proposes breaking this "distributional aggregation" to better approximate real data training efficacy.

**Source Details:**
- Presentation: "IMS3: Breaking Distributional Aggregation in Diffusion-Based Dataset Distillation"
- Presentation ID: b1affcc63654e93a4cc9874c89422358cecb5e86d5a8adae8c103ca50cb0acb8
- Timestamp: N/A (Paper Text)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/b1affcc63654e93a4cc9874c89422358cecb5e86d5a8adae8c103ca50cb0acb8.pdf`

**Verbatim Quote:**
> "However, a fundamental goal misalignment persists: diffusion models are optimized for generative likelihood rather than task-specific training dynamics... IMS3: Breaking Distributional Aggregation in Diffusion-Based Dataset Distillation." (Evidence #26)

**Source Type:** [LOCAL]

### Teacher-Guided Soft Labels for Coreset Selection

**Summary:** This work challenges the assumption that hard labels are optimal for coreset selection. It proposes using soft labels (probabilistic estimates from a pre-trained teacher) to identify more informative samples, arguing that hard labels implicitly assume one-hot vectors provide the optimal signal, which is often not the case.

**Source Details:**
- Presentation: "Enhancing Coreset Selection Via Teacher-Guided Soft Labels"
- Presentation ID: cvf_fcd06802a92a2efc368e
- Timestamp: N/A (Paper Text)
- Slide: N/A
- File paths: `storage/workshops/papers/openaccess-thecvf-com_cvpr2026_workshops_datacv/cvf_fcd06802a92a2efc368e.pdf`

**Verbatim Quote:**
> "Prevailing techniques... implicitly assume that the ground-truth one-hot vectors provide the optimal signal for determining a sample’s utility. In this paper, we challenge this assumption and propose that soft labels... offer a superior signal for the coreset selection process." (Evidence #7)

**Source Type:** [LOCAL]

### Learnability-Guided Diffusion for Dataset Distillation

**Summary:** This paper addresses the issue of redundant training signals in diffusion-based dataset distillation, where disjoint subsets of distilled datasets capture 80–90% overlapping information. It proposes a learnability-guided approach to ensure diverse and non-redundant synthetic samples.

**Source Details:**
- Presentation: "Learnability-Guided Diffusion for Dataset Distillation"
- Presentation ID: 6eaa4661fa9ba2d57320d00bcb62a71ef1200a268c506432e06e1756fe47d360
- Timestamp: N/A (Paper Text)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/6eaa4661fa9ba2d57320d00bcb62a71ef1200a268c506432e06e1756fe47d360.pdf`

**Verbatim Quote:**
> "However, existing approaches produce redundant training signals, where samples convey overlapping information. Empirically, disjoint subsets of distilled datasets capture 80–90% overlapping signals." (Evidence #19)

**Source Type:** [LOCAL]

### Active Learning Inconsistency (Presentation)

**Summary:** A presentation on "Cleaning the Pool" highlights the inconsistency of active learning strategies. It notes that effectiveness varies between cycles and that a strategy working well in one scenario may fail in another, emphasizing the need for robust evaluation frameworks.

**Source Details:**
- Presentation: "Cleaning the Pool: Progressive Filtering of Unlabeled Pools in Deep Active Learning"
- Presentation ID: 64f7dbeb134899bf22c0a173585591354817f4ea59fca935f147bc80aa15e586
- Timestamp: 01:59:44 - 03:58:39 (119.44-238.39s)
- Slide: N/A
- File paths: `storage/download-corpus/event-media/captions/-iLrkLYilZc.en.vtt`

**Verbatim Quote:**
> "The problem with active learning strategies is now inconsistency um because an active learning strategy might work in one scenario but not work in the other. And here we have two examples. we have first the one um where we have the effectiveness basically varies between cycles. So one active learning strategy might work well in the beginning but can drop off later..." (Evidence #25)

**Source Type:** [LOCAL]

## Tensions And Caveats

1.  **Generative Likelihood vs. Task Dynamics:** There is a fundamental tension in diffusion-based dataset distillation. Models optimized for high-fidelity image generation (likelihood) do not necessarily optimize for the specific training dynamics required by the downstream task (Evidence #26, #10).
2.  **Redundancy in Synthetic Data:** Even with advanced diffusion models, synthetic datasets can suffer from high redundancy, where different samples convey nearly identical information, limiting the efficiency gains of distillation (Evidence #19).
3.  **Context-Dependence of Active Learning:** Active learning is not a universal solution. Its effectiveness is highly dependent on the specific data distribution, model state, and annotation budget, leading to inconsistent performance across different cycles and scenarios (Evidence #25).
4.  **Cross-Architecture Generalization:** While generative priors improve realism, distilled data may still struggle to generalize to neural architectures significantly different from those used during the distillation process, requiring careful regularization or expansion (Evidence #15).

## Slide Implications

*   **Slide 1: The Shift from Scale to Curation:**
*   *Key Point:* Raw data scale is no longer the primary bottleneck; annotation cost and data quality are.
*   *Evidence:* PAL and ActiveAD show significant annotation savings in long-tailed domains (AD, Object Detection).
*   **Slide 2: Active Learning: Precision Over Volume:**
*   *Key Point:* AL strategies must be adaptive and context-aware.
*   *Evidence:* PAL uses multi-signal scoring (entropy, diversity, class imbalance). Warning: AL strategies are inconsistent across cycles (Evidence #25).
*   **Slide 3: Dataset Distillation: Beyond Optimization:**
*   *Key Point:* Generative models (Diffusion) are replacing gradient-matching optimization for scalability.
*   *Evidence:* DMGD and IMS3 highlight the need to align generative likelihood with task-specific training dynamics.
*   **Slide 4: Coreset Selection: The Power of Soft Labels:**
*   *Key Point:* Hard labels are insufficient for identifying true sample utility.
*   *Evidence:* Teacher-guided soft labels provide a superior signal for coreset selection, capturing nuanced information missed by one-hot vectors.
*   **Slide 5: Challenges and Future Directions:**
*   *Key Point:* Redundancy and distributional misalignment remain critical hurdles.
*   *Evidence:* Learnability-guided diffusion addresses redundancy; IMS3 addresses distributional aggregation. Cross-architecture generalization remains an open challenge.
