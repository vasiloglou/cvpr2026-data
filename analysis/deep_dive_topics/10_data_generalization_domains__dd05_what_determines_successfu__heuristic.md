## Answer

Successful model merging under heterogeneous or non-IID conditions is determined by the geometric alignment of task-specific parameter updates, specifically the preservation of **directional consistency** and the mitigation of **subspace overlap**.

1.  **Directional Consistency (DC-Merge):** Success relies on preserving the direction of singular spaces rather than energy magnitude. Methods break down when energy distribution is imbalanced (few singular values dominate), causing overemphasis on high-energy directions and hindering generalization.
2.  **Orthogonal Subspace Projection (AlphaMerging/SCORE):** Success is determined by projecting task vectors onto the orthogonal complement of conflicting subspaces. These methods break down when the overlap between task-matrix singular subspaces is significantly higher in domain generalization scenarios than in standard multi-task settings, requiring conflict-resolving merging (SCORE) to mitigate performance degradation.
3.  **Essential Subspace (ESM):** Success is achieved by decomposing activation shifts rather than weight updates, isolating task-specific knowledge more effectively than conventional SVD.

## Evidence

### DC-Merge: Directional Consistency

**Summary:** DC-Merge identifies that maintaining directional consistency of singular spaces between merged vectors and individual task vectors is key to knowledge retention. It fails when energy distribution is imbalanced, where a few singular values capture most energy, causing the model to overemphasize high-energy directions.

**Source Details:**
- Presentation: "DC-Merge: Improving Model Merging with Directional Consistency"
- Presentation ID: ca2c984c5c978632b7ef258e2d0d7c66857d67252644bd7b2755555df9d02fad
- Timestamp: N/A (Paper Text)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/ca2c984c5c978632b7ef258e2d0d7c66857d67252644bd7b2755555df9d02fad.pdf`

**Verbatim Quote:**
> "In this paper, we identify that the key to this knowledge retention lies in maintaining the directional consistency of singular spaces between merged multi-task vector and individual task vectors. However, this consistency is frequently compromised by two issues: i) an imbalanced energy distribution within task vectors, where a few singular values capture most of the energy... causing the model to overemphasize on high-energy directions and thereby hindering generalization and directional geometry preservation."

**Source Type:** [LOCAL]

### AlphaMerging: Orthogonal Subspace Projection

**Summary:** AlphaMerging reduces task interference by projecting target task vectors onto the orthogonal complement of conflicting subspaces (subspaces heavily reused by other tasks). This produces task vectors less interfering with others.

**Source Details:**
- Presentation: "AlphaMerging: Orthogonal Subspace Projection of Task Vectors to Reduce Task Interference for Multi-Task Model Merging"
- Presentation ID: cvf_8936b82607c32f14703e
- Timestamp: N/A (Paper Text)
- Slide: N/A
- File paths: `storage/papers/proceedings/cvf_findings/cvf_8936b82607c32f14703e.pdf`

**Verbatim Quote:**
> "AlphaMerging then projects the target task vector onto the orthogonal complement of these conflicting subspaces. Because the conflicting subspace captures directions heavily reused by other tasks but not very likely by the current one, projecting onto its orthogonal complement produces a task vector that is substantially less interfering with the other tasks."

**Source Type:** [LOCAL]

### SCORE: Subspace Conflict-Resolving Merging

**Summary:** SCORE addresses domain generalization where merging models fine-tuned on distinct domains. It finds that the overlap of task-matrix singular subspaces under domain generalization is significantly higher than under multi-task scenarios, causing conflicts that challenge standard SVD-based merging.

**Source Details:**
- Presentation: "Bridging Domains through Subspace-Aware Model Merging"
- Presentation ID: 080840dcea1f7309319c65b086ef7bef33f25f4ab6844af40608bae110dd4606
- Timestamp: N/A (Paper Text)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/080840dcea1f7309319c65b086ef7bef33f25f4ab6844af40608bae110dd4606.pdf`

**Verbatim Quote:**
> "We show that the overlap of task-matrix singular subspaces under domain generalization is significantly higher than under multi-task scenarios. We argue that such conflicts is challenging for SVD-based model merging and, to mitigate this issue, we propose SCORE, a Subspace COnflict-Resolving mErging method."

**Source Type:** [LOCAL]

### EpiMer: Geometric Perspective on Loss Landscapes

**Summary:** EpiMer casts model merging as solving the Fréchet mean on a Riemannian manifold restricted to a low-rank subspace spanned by task vectors, using the expected Hessian as the metric. It questions when curvature matters versus when flat-geometry merging is sufficient.

**Source Details:**
- Presentation: "Model Merging on Loss Landscapes: A Geometric Perspective"
- Presentation ID: cvf_7414058ff932d4df5d18
- Timestamp: N/A (Paper Text)
- Slide: N/A
- File paths: `storage/papers/proceedings/cvf_findings/cvf_7414058ff932d4df5d18.pdf`

**Verbatim Quote:**
> "We propose EpiMer, a framework that casts model merging as solving the Fréchet mean on a Riemannian manifold and restricts the computation to a low-rank subspace spanned by the task vectors. With the expected Hessian as the metric, we reveal a connection between local curvature and epistemic uncertainty of the..."

**Source Type:** [LOCAL]

### ACE-Merging: Adaptive Covariance Estimation

**Summary:** ACE-Merging estimates input covariance from fine-tuning-induced weight displacements under a local linear approximation. It shows that fine-tuning updates contain second-order structure related to task input statistics, providing a basis for covariance-aware data-free merging.

**Source Details:**
- Presentation: "ACE-Merging: Data-Free Model Merging with Adaptive Covariance Estimation"
- Presentation ID: 670331fc5550853de41e14ccc6597e8aa00b1c5f2330b187b42bdd7bbdbee4ae
- Timestamp: N/A (Paper Text)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/670331fc5550853de41e14ccc6597e8aa00b1c5f2330b187b42bdd7bbdbee4ae.pdf`

**Verbatim Quote:**
> "We show that, under a local linear approximation, fine-tuning-induced weight displacements contain informative second-order structure related to task input statistics, providing a principled basis for covariance-aware data-free merging."

**Source Type:** [LOCAL]

## Tensions And Caveats

1.  **Energy vs. Direction:** DC-Merge highlights a tension where preserving energy distribution can hinder generalization if it leads to overemphasis on high-energy directions, whereas preserving direction is critical for knowledge retention.
2.  **Domain vs. Multi-Task Overlap:** SCORE reveals a critical distinction: subspace overlap is significantly higher in domain generalization (heterogeneous domains) than in standard multi-task settings, making standard SVD-based merging less effective for domain bridging.
3.  **Curvature vs. Flat Geometry:** EpiMer raises the unresolved question of when curvature (Hessian-based metrics) actually matters in model merging versus when flat-geometry merging is sufficient, suggesting current methods may ignore geometric justification.
4.  **Privacy vs. Utility:** Defending unauthorized merging (e.g., via weight protection) disrupts merging compatibility, which inherently harms the performance of the merged model, creating a tension between security and utility.

## Slide Implications

*   **Key Insight:** Successful merging requires **directional consistency** (DC-Merge) and **orthogonal projection** (AlphaMerging/SCORE) to mitigate task interference.
*   **Failure Mode:** Methods break down when **energy distribution is imbalanced** (DC-Merge) or when **subspace overlap is high** in domain generalization scenarios (SCORE).
*   **Geometric Necessity:** Merging should consider **loss landscape curvature** (EpiMer) and **input covariance** (ACE-Merging) rather than just parameter space heuristics.
*   **Domain Generalization:** Merging models from distinct domains faces **higher subspace conflict** than multi-task learning, requiring specialized conflict-resolving methods like SCORE.
