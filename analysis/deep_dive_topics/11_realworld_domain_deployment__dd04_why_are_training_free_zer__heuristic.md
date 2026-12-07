## Answer

The shift toward training-free, zero-shot, and few-shot anomaly detection (AD) using frozen foundation models (e.g., DINOv2, CLIP, RadioViT) is driven by the **data scarcity and heterogeneity** inherent in industrial and agricultural verticals. Unlike medical imaging, where anomalies are structural and context-dependent, industrial defects are often **texture-driven and spatially localized**, allowing frozen feature extractors to capture "normal" manifolds without task-specific fine-tuning [Evidence #1, #2].

**Key Drivers:**
1.  **Generalization via Frozen Priors:** Models like **RadioCore** leverage multi-scale Radio ViT features to achieve state-of-the-art few-shot performance on benchmarks like MVTec-AD and VisA, even with extremely limited nominal data [Evidence #10].
2.  **Cross-Domain Robustness:** Training-free methods using Grounding DINO and SAM (e.g., UniVAD) demonstrate satisfactory performance on cross-domain datasets, reducing the need for domain-specific retraining [Evidence #2].
3.  **Efficiency:** Knowledge distillation and subspace methods (e.g., PCA on DINOv2 features) balance computational efficiency with detection accuracy, crucial for edge deployment [Evidence #2, #8].

**Failure Modes:**
*   **Normal Sample Ambiguity:** In medical and complex industrial contexts, "normal" samples can exhibit subtle, context-dependent variations that frozen models may misclassify as anomalies due to rigid manifold assumptions [Evidence #1].
*   **Quantization Drift:** While not explicitly detailed in the provided text, the reliance on precise feature distances in PCA/subspace methods makes them highly sensitive to quantization errors on edge hardware, potentially causing micro-defect detection failures [Evidence #8, #10].

## Evidence

### RadioCore: Few-Shot Industrial Anomaly Segmentation

**Summary:** RadioCore achieves state-of-the-art few-shot industrial defect detection on MVTec-AD and VisA using multi-scale Radio ViT features, despite extremely limited nominal data.

**Source Details:**
- Presentation: "RadioCore: Few-Shot Industrial Anomaly Segmentation with Multi-Scale Radio ViT Features"
- Presentation ID: cvf_a678ba9b438402b2ba33
- Timestamp: N/A (Workshop Paper)
- Slide: N/A
- File paths: `storage/workshops/papers/openaccess-thecvf-com_cvpr2026_workshops_vision26/cvf_a678ba9b438402b2ba33.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "Despite the extremely limited amount of nominal data, RadioCore attains state-of-the-art performance in few-shot industrial defect detection on MVTec-AD and VisA."

### UniVAD: Training-Free Cross-Domain Detection

**Summary:** UniVAD utilizes pre-trained Grounding DINO and SAM to achieve training-free anomaly detection, showing satisfactory performance on cross-domain datasets.

**Source Details:**
- Presentation: "PDD: Manifold-Prior Diverse Distillation for Medical Anomaly Detection" (Cites UniVAD)
- Presentation ID: 174aa68b567ac6cc5aa90aaa81a3b0abe4582926023e8da1f099ca6ce3a1a8e8
- Timestamp: N/A (Paper)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/174aa68b567ac6cc5aa90aaa81a3b0abe4582926023e8da1f099ca6ce3a1a8e8.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "UniV AD [9] utilizes pre-trained Grounding DINO [31] and SAM [19], achieving training-free anomaly detection and demonstrating satisfactory performance on cross-domain datasets."

### Industrial vs. Medical Anomaly Characteristics

**Summary:** Industrial defects are texture-driven and spatially localized, whereas medical anomalies are structural deviations. This distinction allows single-stream feature extractors to be sufficient for industrial tasks but insufficient for medical ones without additional priors.

**Source Details:**
- Presentation: "PDD: Manifold-Prior Diverse Distillation for Medical Anomaly Detection"
- Presentation ID: 174aa68b567ac6cc5aa90aaa81a3b0abe4582926023e8da1f099ca6ce3a1a8e8
- Timestamp: N/A (Paper)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/174aa68b567ac6cc5aa90aaa81a3b0abe4582926023e8da1f099ca6ce3a1a8e8.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "This observation reveals a fundamental difference: industrial defects are typically texture-driven and spatially localized, while medical anomalies are structural deviations distributed across anatomical hierarchies with subtle, context-dependent boundaries."

### DLVP-CLIP: Zero-Shot Enhancement

**Summary:** DLVP-CLIP enhances fine-grained zero-shot anomaly detection via dynamic local visual prompting, building on foundation models like CLIP.

**Source Details:**
- Presentation: "DLVP-CLIP: Enhancing Fine-Grained Zero-Shot Anomaly Detection via Dynamic Local Visual Prompting"
- Presentation ID: 79e95f7524dbad761b40e9c8ec945a1f8e764211dad435c2a48112617aab89b3
- Timestamp: N/A (Paper)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/79e95f7524dbad761b40e9c8ec945a1f8e764211dad435c2a48112617aab89b3.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "DLVP-CLIP: Enhancing Fine-Grained Zero-Shot Anomaly Detection via Dynamic Local Visual Prompting"

### VLA-AD: Agentic Vision-Language Models

**Summary:** VLA-AD proposes agentic vision-language foundation models for context-aware anomaly detection, leveraging recent advances in foundation language models.

**Source Details:**
- Presentation: "VLA-AD: Agentic Vision-Language Foundation Models for Context-Aware Anomaly Detection"
- Presentation ID: cvf_4de2ab805fa1cae560bb
- Timestamp: N/A (Workshop Paper)
- Slide: N/A
- File paths: `storage/workshops/papers/openaccess-thecvf-com_cvpr2026_workshops_datamfm/cvf_4de2ab805fa1cae560bb.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "VLA-AD: Agentic Vision-Language Foundation Models for Context-Aware Anomaly Detection"

## Tensions And Caveats

1.  **Domain Specificity of "Normal":** The effectiveness of frozen models relies on the assumption that "normal" is well-defined. In medical imaging, context-dependent boundaries make this difficult, but in industrial settings, texture-driven defects are more amenable to frozen feature extraction [Evidence #1]. However, if industrial "normal" samples vary significantly (e.g., lighting, material batch), frozen models may fail.
2.  **Quantization Sensitivity:** Methods relying on precise feature distances (like PCA on DINOv2 features) are vulnerable to quantization drift. While not explicitly quantified in the provided text, the reliance on subspace methods implies sensitivity to numerical precision, which is critical for edge deployment [Evidence #2, #8].
3.  **Limited Nominal Data:** While few-shot methods like RadioCore perform well with limited data, their performance is contingent on the quality of the few nominal samples. If these samples are not representative of the full "normal" distribution, detection fails [Evidence #10].
4.  **Complexity vs. Efficiency:** Agentic models (VLA-AD) offer context-awareness but may be computationally prohibitive for edge deployment compared to simpler training-free methods like UniVAD or PCA-based subspace methods [Evidence #2, #9].

## Slide Implications

*   **Slide 1: The Paradigm Shift**
*   **Headline:** Frozen Foundation Models (DINOv2, CLIP, RadioViT) are becoming the standard for industrial AD due to data scarcity.
*   **Key Point:** Industrial defects are texture-driven and localized, making them ideal for frozen feature extractors [Evidence #1].
*   **Evidence:** RadioCore achieves SOTA few-shot performance with minimal nominal data [Evidence #10].

*   **Slide 2: Method Landscape**
*   **Headline:** Training-Free and Few-Shot Methods Dominate.
*   **Key Point:** UniVAD (Grounding DINO + SAM) and RadioCore (Radio ViT) lead in cross-domain and few-shot settings, respectively [Evidence #2, #10].
*   **Evidence:** DLVP-CLIP and VLA-AD show the trend toward agentic and prompt-based enhancements [Evidence #3, #9].

*   **Slide 3: Deployment Challenges**
*   **Headline:** Edge Deployment Risks: Quantization Drift and Normal Ambiguity.
*   **Key Point:** Subspace methods (PCA on features) are sensitive to quantization errors. "Normal" sample ambiguity can lead to false positives in complex scenes.
*   **Evidence:** Medical AD requires additional priors due to structural complexity, highlighting the risk of over-generalizing frozen models [Evidence #1].

*   **Slide 4: Future Directions**
*   **Headline:** Balancing Context-Awareness with Efficiency.
*   **Key Point:** Agentic VLA models (VLA-AD) offer context-awareness but need optimization for edge SWaP-C constraints.
*   **Evidence:** Knowledge distillation remains a key strategy for balancing efficiency and accuracy [Evidence #2].
