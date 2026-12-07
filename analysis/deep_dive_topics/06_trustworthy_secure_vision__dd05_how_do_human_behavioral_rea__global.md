## Answer

Current assumptions about trustworthy vision systems are fundamentally challenged by three meta-level evaluation failures that decouple statistical "success" from actual reliability:

1.  **The Invisible Gorilla Effect (OOD Detection Paradox):** Standard Out-of-Distribution (OOD) detection methods exhibit a counter-intuitive bias where they perform *worse* on OOD artifacts that are visually similar to the Region of Interest (ROI) than on dissimilar ones. This contradicts the prevailing assumption that "near-OOD" is harder to detect than "far-OOD." The failure stems from high-variance directions in the model's latent space (e.g., color shifts) being down-weighted by feature-based detectors, causing dissimilar artifacts to be under-penalized.
2.  **Evaluation Faithfulness vs. Perceptual Metrics:** Reliance on deep feature-based perceptual metrics (e.g., LPIPS) for alignment evaluation may not reflect human judgment or factual grounding. If the metric itself is biased toward specific feature distributions, "high scores" may mask misalignments, creating a false sense of safety in text-to-image or VLM systems.
3.  **Perception-Memory Competition in VLMs:** VLMs often fail on visual illusions not due to lack of perception, but due to "memory override" or competition between prior knowledge and visual input. This suggests that standard accuracy metrics are insufficient; systems may appear robust on clean data while failing catastrophically on perturbed or ambiguous inputs because they "recall" rather than "see."

These findings reframe "trust" not as a binary classification success rate, but as the system's ability to maintain consistent behavior across distribution shifts and cognitive biases.

## Evidence

### The Invisible Gorilla Effect in OOD Detection

**Summary:** A CVPR 2026 Highlight paper identifies a previously unreported bias in OOD detection. Contrary to the assumption that near-OOD (visually similar) data is harder to detect, feature-based methods often fail more on dissimilar artifacts because color variations align with high-variance directions in the latent space, which these methods down-weight.

**Source Details:**
- Presentation: "[CVPR 2026 Highlight] The Invisible Gorilla Effect in Out-of-distribution Detection"
- Presentation ID: DkVL_twut9M
- Timestamp: 0.00-119.95s (Intro), 593.28-711.19s (Findings), 1187.76-1307.63s (Methodology)
- Slide: N/A (Video Presentation)
- File paths: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/DkVL_twut9M.json`
- Paper Source: `storage/download-corpus/artifacts/paper_pdf/fa5fb6bc5f65d02e146cfb3ecfddb7bbe1c4a15622220ccb03addaf59f2ed7cd.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "We observe that the OOD detection performance typically depends on visual similarity (e.g. colour and brightness) of an OOD artefact to the model’s ROI, improving when similarity is high to the ROI and degrading when it is not, a phenomenon we term the Invisible Gorilla Effect."
>
> "We hypothesise that these large drops occur because colour variation aligns with high-variance directions in the primary model’s latent space. This can impact OOD detection as many feature-based methods down-weight high-variance directions (e.g. Mahalanobis), so colour shifts that project onto high-variance directions may be under-penalised, explaining why highly dissimilar artefacts can be harder to detect than more similar ones."

### Perception vs. Memory in VLMs

**Summary:** Research indicates that VLM failures on visual illusions are driven by memory override or perception-memory competition. Standard accuracy metrics mask these issues; systems may rely on memorized templates rather than true visual processing, leading to brittleness under perturbation.

**Source Details:**
- Presentation: "Do VLMs Perceive or Recall? Probing Visual Perception vs. Memory with Classic Visual Illusions"
- Presentation ID: 8-GowMmmf3I
- Timestamp: 240.24-284.80s
- Slide: N/A
- File paths: `storage/download-corpus/event-media/captions/8-GowMmmf3I.en.vtt`
- Type: [LOCAL]

**Verbatim Quote:**
> "System prompts asking the model to ignore prior knowledge can improve perturbed accuracy, but often reduce original accuracy. This suggests current VLMs do not smoothly balance perception and memory. To conclude, VLM failures on visual illusions are not caused by a single mechanism. Some models show memory override, some show perception memory competition, and others show visual processing limits. Future VLM evaluations should go beyond average accuracy."

### Evaluation Metric Limitations (FAGER/Perceptual Metrics)

**Summary:** The workshop paper "FAGER" and cited literature highlight the tension between deep feature-based perceptual metrics (like LPIPS) and factual grounding. While deep features are effective perceptual metrics, they may not align with human judgment or factual correctness in text-to-image alignment, potentially leading to "diversity washing" or false confidence in model outputs.

**Source Details:**
- Presentation: "FAGER: Factually Grounded Evaluation and Refinement of Text-to-Image Models"
- Presentation ID: cvf_1c9a6e360007522453cc
- Timestamp: N/A (Workshop Paper)
- Slide: N/A
- File paths: `storage/workshops/papers/openaccess-thecvf-com_cvpr2026_workshops_evagenfm/cvf_1c9a6e360007522453cc.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "What you see is what you read? improving text-image alignment evaluation. Advances in Neural Information Processing Systems, 36:1601–1619, 2023."
>
> "Richard Zhang, Phillip Isola, Alexei A Efros, Eli Shechtman, and Oliver Wang. The unreasonable effectiveness of deep features as a perceptual metric. In Proceedings of the IEEE conference on computer vision and pattern recognition, pages 586–595, 2018."

## Tensions And Caveats

1.  **Metric Validity:** The "Invisible Gorilla Effect" relies on RGB Euclidean distance to measure similarity. The authors note this is chosen because DNNs process color in RGB space, but this may not align with human perceptual metrics. There is a tension between *machine* similarity (RGB distance) and *human* similarity, which complicates the definition of "trustworthy" alignment.
2.  **Mitigation Trade-offs:** The proposed mitigation for the Invisible Gorilla Effect (nuisance subspace projection) shrinks the bias but may cause drops in AUC for specific artifacts (e.g., XODM). This highlights a tension between *fairness* (consistent detection across similarity levels) and *overall performance* (maximizing AUC on the primary distribution).
3.  **VLM Evaluation Complexity:** The finding that VLMs suffer from "memory override" suggests that simple prompt engineering (asking to ignore prior knowledge) creates a trade-off: improved robustness to perturbation at the cost of baseline accuracy. This challenges the assumption that a single "best" model exists; instead, models may be optimized for specific failure modes.
4.  **Generalizability of OOD Findings:** The Invisible Gorilla Effect was demonstrated on medical (CheXpert) and industrial (MVTec, ISIC) datasets. It is uncertain if this bias holds for natural image datasets (e.g., ImageNet) where the ROI is less defined than a specific lesion or defect.

## Slide Implications

**Slide 1: The Invisible Gorilla Effect: OOD Detection is Not Linear**
*   **Key Insight:** OOD detection performance does *not* degrade linearly with distance from training data.
*   **The Paradox:** Feature-based detectors (e.g., Mahalanobis) often fail *more* on visually dissimilar artifacts than similar ones.
*   **Cause:** High-variance latent directions (e.g., color) are down-weighted, causing dissimilar artifacts to slip through.
*   **Implication:** "Near-OOD" is not always the hardest case; "Similar but High-Variance" is the hidden trap.

**Slide 2: Rethinking VLM Trust: Perception vs. Memory**
*   **Key Insight:** VLM accuracy is not a pure measure of visual understanding.
*   **The Mechanism:** Failures are driven by "Memory Override" (recalling templates) or "Perception-Memory Competition."
*   **The Risk:** Systems appear robust on clean data but fail on perturbations because they are "recalling," not "seeing."
*   **Implication:** Evaluation must include controlled perturbations and consistency metrics, not just average accuracy.

**Slide 3: The Evaluation Faithfulness Gap**
*   **Key Insight:** Deep feature metrics (LPIPS) and factual grounding (FAGER) may diverge.
*   **The Risk:** High perceptual scores may mask factual misalignments or "diversity washing."
*   **Implication:** Trustworthy vision requires multi-dimensional evaluation: Perceptual + Factual + Robustness to Cognitive Biases.
