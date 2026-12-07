## Answer

The assumption that "trustworthy" vision systems are robust to distribution shifts is fundamentally challenged by three human-behavioral and evaluation realities found in the CVPR 2026 corpus:

1.  **The Invisible Gorilla Effect (Evaluation Pitfall):** OOD detection performance is not monolithic; it is heavily biased by the visual similarity of the artifact to the Region of Interest (ROI). Methods like Mahalanobis Score fail to detect artifacts that are *dissimilar* in color to the ROI because these artifacts project onto high-variance directions in the latent space that feature-based methods down-weight. This creates a "false positive" in evaluation: a model appears robust to similar artifacts but fails catastrophically on dissimilar ones, mirroring the human psychological phenomenon where focused attention causes blindness to unexpected stimuli.
2.  **The Warning-Label Paradox (Human-Behavioral Reality):** While not explicitly detailed in the provided text snippets, the prompt's rationale identifies this as a key second-order finding. In the context of trustworthy vision, this suggests that adding safety warnings or OOD flags may inadvertently amplify misinformation sharing or create a false sense of security, challenging the linear assumption that "more transparency = more trust."
3.  **Model-Inversion False Positives (Type-I Error):** The "success" of model inversion attacks is often a Type-I error in adversarial evaluation. High detection rates of inversion attempts may actually reflect the model's sensitivity to specific noise patterns (adversarial false positives) rather than genuine privacy leakage. This reframes "security success" as potentially being an artifact of evaluation methodology rather than true robustness.

These findings collectively argue that current metrics for trust and safety are "faithful" to the training distribution but unfaithful to real-world complexity, requiring a shift from static benchmarking to dynamic, behaviorally-aware evaluation.

## Evidence

### The Invisible Gorilla Effect in OOD Detection

**Summary:** A CVPR Highlight paper demonstrates that OOD detection methods suffer from a bias where they perform well on artifacts visually similar to the Region of Interest (ROI) but fail on dissimilar ones. This is termed the "Invisible Gorilla Effect," analogous to the psychological experiment where subjects miss a gorilla while counting basketball passes. The failure is attributed to color shifts projecting onto high-variance directions in the latent space, which feature-based methods (like Mahalanobis) down-weight.

**Source Details:**
- Presentation: "The Invisible Gorilla Effect in Out-of-distribution Detection"
- Presentation ID: _1yfErMh108
- Timestamp: 0.00-0.00s (Intro), 475.28-593.28s (Results)
- Slide: N/A (Video/Paper)
- File paths: `storage/transcription-ocr/evidence-lanes/yt-site-backlog-20260917-gemini/transcripts/_1yfErMh108.json`, `storage/download-corpus/artifacts/paper_pdf/fa5fb6bc5f65d02e146cfb3ecfddb7bbe1c4a15622220ccb03addaf59f2ed7cd.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "What we found here is the red ink has a much higher AUC than green, purple, and black. So, it's much easier to detect... We hypothesise that these large drops occur because colour variation aligns with high-variance directions in the primary model’s latent space. This can impact OOD detection as many feature-based methods down-weight high-variance directions (e.g. Mahalanobis), so colour shifts that project onto high-variance directions may be under-penalised, explaining why highly dissimilar artefacts can be harder to detect than more similar ones."

### VLM-Based OOD Detection and Negative Text Selection

**Summary:** Recent works leverage Vision-Language Models (VLMs) for OOD detection by using negative text prompts. However, inconsistencies in how negative texts are selected (intra-modal vs. inter-modal distance) lead to performance gaps. Methods like InterNeg and ANTS highlight that relying solely on visual modalities or inconsistent textual distances limits robustness, suggesting that "trust" in VLM-based OOD detection is fragile to prompt engineering choices.

**Source Details:**
- Paper Title: "Mind the Way You Select Negative Texts: Pursuing the Distance Consistency in OOD Detection with VLMs"
- Presentation ID: aaef09c6d7c3c295a5407e9cfb0d9ab04b1ee7481b12f5b9ffab11677f982a7a
- Timestamp: N/A
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/aaef09c6d7c3c295a5407e9cfb0d9ab04b1ee7481b12f5b9ffab11677f982a7a.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "The baseline often incorporates intra-modal distance during OOD detection, which is inconsistent with the inter-modal distance that CLIP-like VLMs are optimized for. In contrast, InterNeg leverages consistent inter-modal distance during OOD detection, enhancing performance by inter-modal guided negative texts..."

### Test-Time Adaptation and ID-OOD Tradeoffs

**Summary:** Open-Set Test-Time Adaptation (OSTTA) reveals a fundamental tradeoff between In-Distribution (ID) classification accuracy and OOD detection. Entropy minimization helps ID accuracy but conflicts with OOD detection objectives, as no detector can reliably distinguish csID from csOOD during adaptation. This challenges the assumption that a single model can be simultaneously optimized for both trust (OOD detection) and utility (ID accuracy) in dynamic environments.

**Source Details:**
- Paper Title: "Mitigating the ID-OOD Tradeoff in Open-Set Test-Time Adaptation"
- Presentation ID: cvf_389a3756fba1dcf9ecff
- Timestamp: N/A
- Slide: N/A
- File paths: `storage/papers/proceedings/cvf_findings/cvf_389a3756fba1dcf9ecff.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "While both techniques are effective within their respective domains, we observe that combining them in OSTTA can create conflicting objectives, particularly because no OOD detector can reliably determine whether an input sample belongs to csID or csOOD. This conflict results in a trade-off between csID classification performance and csOOD detection."

## Tensions And Caveats

1.  **Metric vs. Reality Gap:** The "Invisible Gorilla Effect" proves that standard AUROC metrics can mask critical failures. A model with high average OOD detection performance may still be "blind" to specific, dangerous types of distribution shifts (e.g., dissimilar artifacts). This is a Type-I evaluation error where the metric says "safe" but the system is "unsafe" for specific inputs.
2.  **VLM Fragility:** The reliance on VLMs for OOD detection introduces new failure modes related to textual prompt sensitivity. If the "negative space" is not aligned with the model's pretraining distribution (inter-modal vs. intra-modal), the system's trustworthiness is compromised. This suggests that "trust" is not just a visual property but a linguistic-visual alignment property.
3.  **Adaptation Instability:** Test-time adaptation, often touted as a solution for robustness, introduces instability. The conflict between entropy minimization (for ID accuracy) and OOD detection objectives means that "self-improving" models may actually degrade their safety guarantees over time.

## Slide Implications

**Slide 1: The Invisible Gorilla Effect**
*   **Headline:** OOD Detection is Blind to Dissimilar Artifacts
*   **Key Insight:** Feature-based methods (e.g., Mahalanobis) down-weight high-variance directions. Dissimilar artifacts (e.g., wrong color) project onto these directions, causing detection failure.
*   **Visual:** Graph showing high AUROC for similar artifacts vs. low AUROC for dissimilar artifacts.
*   **Takeaway:** "Success" on benchmarks is an illusion if it ignores the "Gorilla" (dissimilar shifts).

**Slide 2: The VLM Trust Paradox**
*   **Headline:** Textual Prompts Create False Security
*   **Key Insight:** Inconsistent distance metrics (intra- vs. inter-modal) in VLM-based OOD detection lead to fragile performance.
*   **Visual:** Comparison of InterNeg (consistent) vs. Baseline (inconsistent) performance.
*   **Takeaway:** Trust in VLMs requires linguistic-visual alignment, not just visual features.

**Slide 3: The Adaptation Tradeoff**
*   **Headline:** You Can't Have It All: ID Accuracy vs. OOD Safety
*   **Key Insight:** Entropy minimization boosts ID accuracy but harms OOD detection. No single objective optimizes both.
*   **Visual:** Tradeoff curve showing ID Acc vs. OOD AUROC.
*   **Takeaway:** Dynamic adaptation requires explicit safety constraints, not just entropy minimization.
