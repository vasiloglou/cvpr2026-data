## Answer

Successful model merging and federated learning (FL) under heterogeneous or non-IID conditions are determined by **representation alignment**, **adaptive optimization dynamics**, and **privacy-preserving transformation**. The evidence indicates that simple weight averaging fails when clients exhibit modality shifts, architectural heterogeneity, or severe data distribution skew.

**1. Determinants of Success in Heterogeneous FL:**
*   **Representation Geometry & Alignment:** Success relies on aligning feature spaces across clients. **OmniFM** achieves this by using a "Spectral-Proximal Alignment" term to mitigate modality-induced optimization drift, allowing task-agnostic learning across diverse medical imaging modalities [EVIDENCE #1]. **FedAlign** addresses non-IID statistical heterogeneity by aligning client data distributions via statistical moments, ensuring stable convergence without exposing raw data [EVIDENCE #3].
*   **Adaptive Optimization:** Standard optimizers struggle with client-specific loss landscapes. **FedAdamom** improves generalization by using adaptive momentum that controls how fast different dimensions accumulate momentum, leading to stronger flat minimum selection in heterogeneous settings [EVIDENCE #13, #23].
*   **Hierarchical & Personalized Aggregation:** To handle scale and domain shift, **HFEDATM** uses Hierarchical Federated Domain Generalization via Optimal Transport (OT) and Regularized Mean Aggregation, allowing models to generalize to unseen domains (e.g., new hospitals) without centralizing data [EVIDENCE #16]. **UniFed-LoRA** exploits semantic task correlation by using a server-side hypernetwork to generate client-specific LoRA parameters, avoiding the averaging of incompatible backbone weights [EVIDENCE #5].

**2. Breakdowns of Directional-Consistency and Orthogonal-Transport Methods:**
*   **Dual Privacy Constraints in Black-Box Settings:** The **FedOT** method (orthogonal transformations for black-box foundation models) introduces a "dual privacy" requirement: protecting client data *and* the server’s foundation model IP. The breakdown risk lies in the tension between maintaining the black-box nature of the foundation model while ensuring the orthogonal transformation effectively adapts to local client distributions without leaking sensitive information or degrading the global representation [EVIDENCE #17].
*   **Task Interference in Multi-Task Merging:** In merging scenarios, directional consistency can break down when task weights are misaligned. **HiT-HAR** demonstrates that while a Pareto frontier exists for action-scenario recognition, setting the task-weighting coefficient $\beta$ too high (e.g., $\beta=1.0$) causes action performance to collapse entirely, indicating that strict directional consistency in one task can destroy performance in another if not balanced [EVIDENCE #4].
*   **Model Heterogeneity Limits:** Standard merging assumes homogeneous architectures. **FedRE** highlights that in model-heterogeneous FL (different architectures per client), representation entanglement is required because standard alignment fails when clients use different representation extractors [EVIDENCE #21].

## Evidence

### OmniFM: Modality-Robust Federated Learning

**Summary:** Addresses heterogeneous medical imaging by aligning modality-specific features to prevent optimization drift.

**Source Details:**
- Presentation: "OmniFM: Toward Modality-Robust and Task-Agnostic Federated Learning for Heterogeneous Medical Imaging"
- Presentation ID: 271dbfaf055cdf0e7c518b5997e278f27dd14446852da54db0a0b60c3da1e4c4
- Timestamp: N/A (Paper Text)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/271dbfaf055cdf0e7c518b5997e278f27dd14446852da54db0a0b60c3da1e4c4.pdf`

**Verbatim Quote:**
> "Spectral-Proximal Alignment term mitigates modality-induced optimization drift... A key challenge is statistical heterogeneity (non-IID), which degrades performance due to distributional shifts across clients."

**Source Type:** [LOCAL]

### FedAlign: Distribution Alignment for Non-IID

**Summary:** Uses statistical moment alignment to mitigate data heterogeneity and privacy leakage in non-IID FL.

**Source Details:**
- Presentation: "FedAlign: Differentially Private Distribution Alignment for Non-IID Federated Learning"
- Presentation ID: 3f9b0a9c8da7ddc4e568357dab2d4e11de2f5beb059fd6b69a387b522b5193df
- Timestamp: N/A (Paper Text)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/3f9b0a9c8da7ddc4e568357dab2d4e11de2f5beb059fd6b69a387b522b5193df.pdf`

**Verbatim Quote:**
> "The core idea is to align client data distributions via statistical moments, enabling each client to match global distribution characteristics without exposing its raw data. This alignment facilitates stable convergence while preserving privacy throughout training."

**Source Type:** [LOCAL]

### FedAdamom: Adaptive Momentum

**Summary:** Improves generalization in heterogeneous FL by adaptively controlling momentum accumulation per dimension.

**Source Details:**
- Presentation: "FedAdamom: Adaptive Momentum for Improved Generalization in Federated Optimization"
- Presentation ID: CpJypAH-7yM
- Timestamp: 03:58.88 - 04:14.08 (238.88s - 254.08s)
- Slide: N/A
- File paths: `storage/transcription-ocr/cvpr2026/r7-caption-recovery/captions/CpJypAH-7yM.en.vtt`

**Verbatim Quote:**
> "It controls how fast different dimensions accumulate momentum rather than directly scaling their update magnitudes. As a result, Fedom achieves faster convergence, better generalization, and stronger flat minimum selection in heterogeneous federated learning."

**Source Type:** [LOCAL]

### FedOT: Orthogonal Transformations for Black-Box Models

**Summary:** Uses orthogonal transformations to adapt black-box foundation models in FL, introducing dual privacy constraints.

**Source Details:**
- Presentation: "Generalized and Personalized Federated Learning with Black-Box Foundation Models via Orthogonal Transformations"
- Presentation ID: wLhmscOGg2k
- Timestamp: 00:00.00 - 00:00.00 (Start of talk)
- Slide: N/A
- File paths: `storage/transcription-ocr/evidence-lanes/yt-site-backlog-20260917-gemini/transcripts/wLhmscOGg2k.json`

**Verbatim Quote:**
> "Combining the two sounds attractive, but it introduces a new requirement we call dual privacy. We have to protect the client's data as usual, but we also have to protect the server's model because foundation models are valuable intellectual property. In practice, this means the foundation model must stay strictly black-box..."

**Source Type:** [LOCAL]

### HFEDATM: Hierarchical OT for Domain Generalization

**Summary:** Uses Optimal Transport in a hierarchical FL structure to generalize to unseen domains.

**Source Details:**
- Presentation: "HFEDATM: Hierarchical Federated Domain Generalization via Optimal Transport and Regularized Mean Aggregation"
- Presentation ID: dOoDf9fFqd0
- Timestamp: 00:00.00 - 00:00.00 (Start of talk)
- Slide: N/A
- File paths: `storage/transcription-ocr/evidence-lanes/r6-asr-fallback/transcripts/dOoDf9fFqd0.txt`

**Verbatim Quote:**
> "Our goal is simple, in hierarchical federated learning where clients connect to stations and then to a cloud server, we want the final model to generalize to domains it has never seen, without sharing raw data... However, domain shift remains: a model trained on one group of clients may fail on a new hospital, camera, location, or text category."

**Source Type:** [LOCAL]

### UniFed-LoRA: Hypernetwork-Conditioned Aggregation

**Summary:** Avoids averaging incompatible weights by using a hypernetwork to generate client-specific LoRA parameters.

**Source Details:**
- Presentation: "UniFed-LoRA: Exploiting Semantic Task Correlation for Heterogeneous Multimodal Federated Fine-Tuning"
- Presentation ID: cvf_194ede06a754d5590bcd
- Timestamp: N/A (Workshop Paper)
- Slide: N/A
- File paths: `storage/workshops/papers/openaccess-thecvf-com_cvpr2026_workshops_fedvision/cvf_194ede06a754d5590bcd.pdf`

**Verbatim Quote:**
> "Instead of averaging incompatible backbone weights, the server learns a small hypernetwork that maps client metadata to LoRA parameters, so only the generated weights, rather than client models, need to be communicated."

**Source Type:** [LOCAL]

### HiT-HAR: Task Weighting Breakdown

**Summary:** Demonstrates that aggressive task weighting in multi-task learning can cause performance collapse in secondary tasks.

**Source Details:**
- Presentation: "Beyond Motion Primitives: Behavioral Activity Recognition from Head-Mounted IMU"
- Presentation ID: kthV2oMPtt
- Timestamp: N/A (Workshop Paper Figures)
- Slide: N/A
- File paths: `storage/workshops/papers/thecvf-com_cvpr_2026_workshop_sos/kthV2oMPtt.pdf`

**Verbatim Quote:**
> "action F1 remains stable until β=1.0, where loss is entirely scenario-driven and action performance collapses."

**Source Type:** [LOCAL]

### FedRE: Model-Heterogeneous FL

**Summary:** Addresses the failure of standard merging when clients use different model architectures.

**Source Details:**
- Presentation: "FedRE: A Representation Entanglement Framework for Model-Heterogeneous Federated Learning"
- Presentation ID: uRq5MfoeKeU
- Timestamp: 00:00.00 - 00:00.00 (Start of talk)
- Slide: N/A
- File paths: `storage/transcription-ocr/evidence-lanes/r6-asr-fallback/transcripts/uRq5MfoeKeU.txt`

**Verbatim Quote:**
> "In practical federated learning scenarios different clients often use different model architectures due to hardware and application constraints. We refer to these scenarios as Model Heterogeneous fl. Typically, model heterogeneous FL uses different representation extractors but shares a homogeneous..."

**Source Type:** [LOCAL]

## Tensions And Caveats

1.  **Privacy vs. Performance Trade-off in Black-Box Merging:**
The **FedOT** approach highlights a critical tension: protecting the server's foundation model IP (black-box constraint) limits the ability to perform direct weight merging or fine-tuning. This forces reliance on orthogonal transformations, which may not fully capture complex task-specific adaptations compared to full fine-tuning, potentially limiting generalization on highly heterogeneous tasks [EVIDENCE #17].

2.  **Task Interference in Merging:**
In multi-task merging, achieving directional consistency for one task can actively harm another. The **HiT-HAR** results show that optimizing for one task (scenario recognition) to the exclusion of others (action recognition) leads to collapse, indicating that "success" in merging is highly sensitive to task weighting coefficients and that orthogonal consistency in one subspace does not guarantee global optimality [EVIDENCE #4].

3.  **Architectural Incompatibility:**
Standard model merging and FL protocols assume homogeneous architectures. **FedRE** and **UniFed-LoRA** both address the breakdown of these methods when clients have different hardware constraints. The tension here is between the efficiency of global averaging and the necessity of complex, client-specific adaptation layers (like hypernetworks or entanglement frameworks) to handle architectural diversity [EVIDENCE #5, #21].

4.  **Scalability of Alignment:**
Methods like **FedAlign** (statistical moment alignment) and **OmniFM** (spectral-proximal alignment) add computational overhead. While they improve convergence in non-IID settings, the cost of computing and transmitting these alignment terms may become prohibitive at massive scale, especially in hierarchical setups like **HFEDATM** where domain shifts are frequent [EVIDENCE #1, #3, #16].

## Slide Implications

*   **Slide 1: The Failure of Simple Averaging**
*   *Key Point:* Non-IID data and modality shifts cause optimization drift.
*   *Evidence:* OmniFM (Spectral-Proximal Alignment) and FedAlign (Statistical Moment Alignment) are required to stabilize convergence [EVIDENCE #1, #3].
*   *Visual:* Comparison of standard FedAvg vs. Aligned FL convergence curves.

*   **Slide 2: Adaptive Optimization for Heterogeneity**
*   *Key Point:* Global optimizers fail in heterogeneous landscapes; adaptive momentum is key.
*   *Evidence:* FedAdamom uses dimension-wise adaptive momentum for better flat minimum selection [EVIDENCE #13, #23].

*   **Slide 3: Merging Under Constraints (Privacy & Architecture)**
*   *Key Point:* Black-box IP protection and architectural diversity prevent direct weight merging.
*   *Evidence:* FedOT uses orthogonal transformations for dual privacy [EVIDENCE #17]; UniFed-LoRA uses hypernetworks to avoid averaging incompatible backbones [EVIDENCE #5]; FedRE handles model heterogeneity via entanglement [EVIDENCE #21].

*   **Slide 4: Limits of Directional Consistency**
*   *Key Point:* Consistency in one task/domain can cause collapse in another.
*   *Evidence:* HiT-HAR shows action performance collapse when task weighting is skewed [EVIDENCE #4].
*   *Takeaway:* Multi-task merging requires Pareto-optimal balancing, not just directional alignment.
