## Answer

Based on the provided local evidence, there is **no direct evidence** supporting the specific failure modes or adaptation strategies for **Tell2Adapt**, **RobustMedSAM**, the **pediatric AI gap**, or **multi-center domain shift** as requested in the question. The supplied corpus focuses almost exclusively on **missing modality robustness** (incomplete data) rather than distribution shift across demographics or centers.

However, the evidence does provide detailed failure modes and adaptation strategies for **missing modalities** and **long-tailed modality combinations**, which are related but distinct challenges.

### 1. Failure Modes: Missing Modalities & Long-Tailed Distributions
*   **Catastrophic Performance Drop:** Models trained on complete multimodal data fail when modalities are missing at inference due to "gradient inconsistency and concept shift challenges" [EVIDENCE #10].
*   **Unimodal Bias:** Conventional methods yield "corrupted logits" when modalities are missing because they rely on cross-modal correlations that are absent [EVIDENCE #23].
*   **Long-Tailed Modality Combinations:** Standard methods fail on rare modality combinations (e.g., having only Genomics but no Pathology) due to imbalanced training distributions [EVIDENCE #10].

### 2. Adaptation Strategies for Missing Modalities
*   **Factorized Context Aggregation (Factorized CA):** Decomposes proxy representations into modality-specific and shared components. Uses soft re-ranked retrieval to find similar patients with complete data to generate "proxy representations" for missing modalities [EVIDENCE #21], [EVIDENCE #32].
*   **MUST (Modality-Specific Representation-Aware Transformer):** Explicitly decomposes global representations into shared and specific components using algebraic constraints. Uses conditional latent diffusion models to generate plausible representations for missing modalities [EVIDENCE #7], [EVIDENCE #8].
*   **CP-IMoE (Collaborative Prompt-Guided Interactive Mixture-of-Experts):** Uses a mixture-of-experts architecture with collaborative prompts to handle incomplete multimodal learning, ensuring accurate predictions even when only one modality is available [EVIDENCE #17], [EVIDENCE #18].
*   **DPL (Decoupled Prototype Learning):** Replaces missing modality representations with zero-padded vectors and uses decoupled prototypes to prevent unimodal bias [EVIDENCE #23], [EVIDENCE #25].
*   **CodeBrain:** Uses quantized codes to impute missing MRI modalities, enabling "virtual full-stack scanning" from incomplete scans [EVIDENCE #3], [EVIDENCE #26].

### 3. Tensions and Caveats
*   **No Evidence for Pediatric Gap:** The provided texts do not mention pediatric-specific domain shifts or the "pediatric AI gap."
*   **No Evidence for Tell2Adapt/RobustMedSAM:** These specific papers/models are not present in the local evidence.
*   **No Evidence for Multi-Center Domain Shift:** The evidence focuses on *modality* missingness, not *site* or *center* domain shift.

## Evidence

### [Factorized Context Aggregation for Robust Cancer Risk Estimation]

**Summary:** Addresses missing modalities in cancer risk estimation by using soft re-ranked retrieval to find similar patients with complete data, generating proxy representations for missing modalities. Decomposes these proxies into shared and specific components.

**Source Details:**
- Presentation: "Factorized Context Aggregation for Robust Cancer Risk Estimation via Soft Re-Ranked Retrieval and Hierarchical Anchors"
- Presentation ID: 0tQ3-O0yX44
- Timestamp: 237.88-356.03s
- Type: [LOCAL]

**Verbatim Quote:**
> "the time of inference, it has only around 1.4 relative gap compared with the fully multimodal method. This shows that the retrieved and aggregated proxy representations recover much of the prognostic value of the missing modalities."

### [MUST: Modality-Specific Representation-Aware Transformer]

**Summary:** Proposes a transformer that explicitly decomposes each modality’s representation into modality-specific and cross-modal contextualized components. Uses conditional latent diffusion to generate plausible representations for missing modalities.

**Source Details:**
- Paper Title: "MUST: Modality-Specific Representation-Aware Transformer for Diffusion-Enhanced Survival Prediction with Missing Modality"
- Paper ID: 564c32706292823fedb217c73fd3d96c65591fcfaac86f4975e4f57a5b061c5b
- Type: [LOCAL]

**Verbatim Quote:**
> "Unlike unconstrained cross-attention methods... our framework enforces algebraic invertibility: shared components are deterministically derivable from any available modality. For truly modality-specific information, we train conditional latent diffusion models to generate plausible representations conditioned on recovered shared components."

### [Rethinking Medical High-Modality Learning Under Missingness]

**Summary:** Identifies that existing methods fail on long-tailed modality combinations due to gradient inconsistency and concept shift. Proposes group distributionally robust optimization with adaptive multi-modal fusion.

**Source Details:**
- Paper Title: "Rethinking Medical High-Modality Learning Under Missingness -- A Long-Tailed Distribution Perspective"
- Paper ID: cvf_678f729053b8cc6a6f35
- Type: [LOCAL]

**Verbatim Quote:**
> "fail on tailed modality combinations due to gradient inconsistency and concept shift challenges. We propose a novel approach combining group distributionally robust optimization with adaptive multi-modal fusion mechanisms based on soft MoE structure, enabling learning group-specific fusion functions to effectively handle imbalanced distributions of modality combinations."

### [DPL: Decoupled Prototype Learning]

**Summary:** Enhances robustness of Vision-Language Transformers to missing modalities by decoupling prototypes. Replaces missing modality representations with zero-padded vectors to prevent unimodal bias.

**Source Details:**
- Paper Title: "DPL: Decoupled Prototype Learning for Enhancing Robustness of Vision-Language Transformers to Missing Modalities"
- Paper ID: 85047a1d7254061dd36acc1d9e9e555a637f54c384f72e6f9cfa434129176ba4
- Type: [LOCAL]

**Verbatim Quote:**
> "When some modalities are unavailable, the conventional method yield corrupted logits, whereas DPL uses missing-aware decomposition... the representation of the missing modality is replaced by a zero-padded vector, same as in [13], ensuring that only the available modality contributes to the logits."

### [CP-IMoE: Collaborative Prompt-Guided Interactive Mixture-of-Experts]

**Summary:** A framework for incomplete multimodal learning that uses collaborative prompts and a mixture-of-experts architecture to handle missing modality scenarios.

**Source Details:**
- Paper Title: "CP-IMoE: Collaborative Prompt-Guided Interactive Mixture-of-Experts for Incomplete Multimodal Learning"
- Paper ID: cvf_3722fa9db1315a6f5056
- Type: [LOCAL]

**Verbatim Quote:**
> "The goal is to design a robust model capable of handling missing-modality scenarios, ensuring accurate predictions even when only one modality is available."

### [CodeBrain: Virtual Full-stack Scanning of Brain MRI]

**Summary:** Enables unified brain MRI modality imputation by imputing missing modalities from available incomplete scans using quantized codes.

**Source Details:**
- Presentation: "Virtual Full-stack Scanning of Brain MRI via Imputing Any Quantised Code"
- Presentation ID: oHKOVApCouk
- Type: [LOCAL]

**Verbatim Quote:**
> "Given an incomplete MRI modality set, CodeBrain can impute the missing modalities and produce a virtual full-stack MRI set... imputing missing modalities from available incomplete scans is highly desirable."

## Tensions And Caveats

1.  **Missing Evidence for Core Question Components:** The local evidence **does not contain** any information regarding:
*   **Tell2Adapt:** No presentation or paper with this title or concept was found.
*   **RobustMedSAM:** No presentation or paper with this title or concept was found.
*   **Pediatric AI Gap:** No evidence discusses pediatric-specific domain shifts or the failure of adult-trained models on children.
*   **Multi-Center Domain Shift:** The evidence focuses on *modality* missingness (e.g., no genomic data), not *site* or *center* domain shift (e.g., different hospitals).

2.  **Scope Mismatch:** The question asks about "real-world clinical distribution shift" in the context of Tell2Adapt/RobustMedSAM. The available evidence is strictly about **missing modality robustness** (incomplete data). While related, these are distinct failure modes. Distribution shift implies the data distribution changes (e.g., age, scanner type), whereas missing modality implies data is absent.

3.  **Uncertainty:** It is uncertain if Tell2Adapt or RobustMedSAM were presented at CVPR 2026 based on this local corpus. They may be in the full conference proceedings but not in the provided local evidence chunks.

## Slide Implications

*   **Slide Title:** Deployment Robustness: Missing Modalities vs. Distribution Shift
*   **Key Insight:** Current CVPR 2026 research heavily addresses **missing modality robustness** (e.g., MUST, CP-IMoE, Factorized CA) but **lacks explicit evidence** for pediatric domain shift or multi-center shift in the provided corpus.
*   **Failure Mode:** Models fail catastrophically when modalities are missing due to "gradient inconsistency" and "unimodal bias" [EVIDENCE #10], [EVIDENCE #23].
*   **Adaptation Strategy:** Use **factorized representations** (shared vs. specific) and **retrieval-based proxy generation** to recover prognostic value from incomplete data [EVIDENCE #21], [EVIDENCE #32].
*   **Gap:** The "pediatric AI gap" and "multi-center domain shift" are **not covered** in the local evidence. Further search required for Tell2Adapt/RobustMedSAM.
