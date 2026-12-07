## Answer

Training-free, zero-shot, and few-shot anomaly detection methods using frozen foundation models (specifically DINOv2) are becoming state-of-the-art because they resolve the "fundamental data problem" in industrial inspection: the scarcity of clean reference data and the high cost of training complex pipelines. By leveraging the dense, transferable features of frozen DINOv2 models, methods like **SubspaceAD** and **RadioCore** achieve superior performance using only simple statistical operations (e.g., PCA on features) rather than memory banks, auxiliary datasets, or multi-modal tuning.

However, these methods face two critical deployment barriers:
1.  **Quantization Drift:** Post-training quantization for edge hardware (SWaP-C constraints) systematically distorts the subtle feature statistics required for micro-defect detection, causing significant performance degradation.
2.  **Normal Sample Ambiguity:** When "normal" reference samples contain high variance (e.g., different orientations or background artifacts), the learned subspace becomes too broad, leading to false positives on ambiguous but valid samples.

## Evidence

### SubspaceAD: The Efficacy of Frozen DINOv2 + PCA

**Summary:** SubspaceAD demonstrates that a training-free method using PCA on frozen DINOv2 features outperforms complex few-shot and zero-shot baselines. It operates in two stages: fitting a PCA model on a few normal images and scoring anomalies via reconstruction residuals.

**Source Details:**
- Presentation: "The Third Workshop on Anomaly Detection with Foundation Models"
- Presentation ID: 5hA7Wuyf0cI
- Timestamp: 5554.56 - 5673.03
- Type: [LOCAL]

**Verbatim Quote:**
> "subspace AD which has two stages and no training. So in the fitting stage we take K reference images uh pass it through a pre-trained feature extractor in this case Dinov2 aggregate the middle seven layers and those become our features over which we fit a standard PCA model and that's it right so for uh each object category the model is described by the PCA basis and the mean feature vector and then to score anomalies or to at least score query images we pass it through the same feature extraction pipeline and then project its features onto the retained PCA basis and repro back into feature space and measure the uh..."

**Source Details:**
- Presentation: "The Third Workshop on Anomaly Detection with Foundation Models"
- Presentation ID: 5hA7Wuyf0cI
- Timestamp: 5318.40 - 5435.19
- Type: [LOCAL]

**Verbatim Quote:**
> "Hi my name is Camille and today I'll present subspace 80 which is a joint work with and I bond at the Ankova University of Technology. Now we believe our paper is a close fit for this workshop as we show that with strong foundation model features a simple PCA based method can outperform recent state-of-the-art methods in few shot anomaly detection using no training prompt tuning or memory bands."

**Source Details:**
- Paper: "SubspaceAD: Training-Free Few-Shot Anomaly Detection via Subspace Modeling"
- Source Path: `storage/download-corpus/artifacts/paper_pdf/db1f3e7d2d50c89c3680499f04086b245d6a9afa5d0bd74c19b81372fee0f616.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "Foundation vision models, such as DINOv2, produce dense and transferable features that capture both semantic and structural properties of images, even for domains they were never trained on [ 6, 27, 36]. With features of such quality, one may ask a simple question:do we still need complex pipelines, large memory banks, and multi-stage tuning to detect anomalies? This paper argues that the answer is no."

### RadioCore: Multi-Scale ViT Features

**Summary:** RadioCore utilizes multi-scale Radio ViT features to achieve state-of-the-art few-shot industrial defect detection, attaining high performance despite extremely limited nominal data.

**Source Details:**
- Paper: "RadioCore: Few-Shot Industrial Anomaly Segmentation with Multi-Scale Radio ViT Features"
- Source Path: `storage/workshops/papers/openaccess-thecvf-com_cvpr2026_workshops_vision26/cvf_a678ba9b438402b2ba33.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "Despite the extremely limited amount of nominal data, RadioCore attains state-of- the-art performance in few-shot industrial defect detection on MVTec-AD and VisA."

### Quantization Drift: The Edge Deployment Failure Mode

**Summary:** SubtleDC identifies "quantization drift" as a critical failure mode where post-training quantization distorts encoder features, specifically damaging micro-defect detection when few normal support images are available.

**Source Details:**
- Paper: "SubtleDC: Drift-Guided Coreset Selection for Robust Few-Shot Industrial Anomaly Detection under Fixed Post-Training Quantization"
- Source Path: `storage/workshops/papers/openaccess-thecvf-com_cvpr2026_workshops_svc/cvf_0648794acb1221f13a7c.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "We identify a fail- ure mode called quantization drift: a systematic, layer- and image-dependent distortion of encoder features that is espe- cially damaging when only a handful of normal support im- ages are available."

### Normal Sample Ambiguity and False Positives

**Summary:** SubspaceAD acknowledges that high variance in normal samples (e.g., different orientations) broadens the normal subspace, making it harder to separate anomalies and leading to false positives.

**Source Details:**
- Presentation: "The Third Workshop on Anomaly Detection with Foundation Models"
- Presentation ID: 5hA7Wuyf0cI
- Timestamp: 6028.72 - 6147.91
- Type: [LOCAL]

**Verbatim Quote:**
> "2 category in viz a which has a lot of um different orientations and also kind of background artifacts. This can broaden the normal subspace making anomalies harder to separate and leading to slightly more uh false positive detections."

## Tensions And Caveats

1.  **Complexity vs. Performance Trade-off:**
*   *Tension:* Recent few-shot methods often rely on memory banks, auxiliary datasets, or multi-modal tuning (e.g., CLIP prompt tuning) to achieve strong results.
*   *Caveat:* SubspaceAD argues this complexity is unnecessary for many industrial tasks, as frozen DINOv2 features alone are sufficient for state-of-the-art performance via simple subspace modeling. However, this assumes the foundation model features are robust enough for the specific domain, which may not hold for highly specialized textures or domains far from the pre-training distribution.

2.  **Edge Deployment vs. Feature Fidelity:**
*   *Tension:* Industrial deployment requires edge hardware with strict SWaP-C (Size, Weight, Power, and Cost) constraints, necessitating post-training quantization.
*   *Caveat:* Quantization introduces "drift" that systematically distorts the subtle feature statistics required for detecting micro-defects. This creates a gap between high-performance cloud-based models and deployable edge models, requiring new techniques like coreset selection (SubtleDC) to mitigate drift.

3.  **Zero-Shot Generalization vs. Subtle Defect Detection:**
*   *Tension:* Zero-shot methods (e.g., CLIP-based) use text prompts to detect anomalies in unseen classes without training data.
*   *Caveat:* These methods struggle with subtle defects (cracks, contamination) that language descriptions do not capture well. Few-shot methods (1-4 normal images) bridge this gap but require *some* reference data, which may be scarce or ambiguous.

4.  **Ambiguous "Normal" Samples:**
*   *Tension:* The assumption that normal samples define a clear, low-dimensional subspace.
*   *Caveat:* In real-world scenarios, normal samples may have high variance (orientations, backgrounds). This broadens the subspace, reducing the margin for anomaly detection and increasing false positives. Current methods score patches in isolation, failing to capture global composition or context.

## Slide Implications

*   **Slide 1: The Paradigm Shift**
*   **Headline:** Training-Free is the New SOTA for Industrial VAD.
*   **Key Point:** Frozen DINOv2 + PCA (SubspaceAD) beats complex few-shot/zero-shot baselines.
*   **Evidence:** "Simple PCA based method can outperform recent state-of-the-art... using no training prompt tuning or memory bands." (SubspaceAD, CVPR 2026 Workshop)

*   **Slide 2: The Edge Deployment Bottleneck**
*   **Headline:** Quantization Drift Threatens Micro-Defect Detection.
*   **Key Point:** Post-training quantization distorts feature statistics, causing systematic errors in few-shot models.
*   **Evidence:** "Quantization drift: a systematic, layer- and image-dependent distortion of encoder features... especially damaging when only a handful of normal support images are available." (SubtleDC, CVPR 2026 Workshop)

*   **Slide 3: Limitations of Current Methods**
*   **Headline:** Ambiguous Normals and Isolated Patch Scoring.
*   **Key Point:** High variance in normal data broadens the subspace, increasing false positives. Patch-level scoring misses global context.
*   **Evidence:** "Broaden the normal subspace making anomalies harder to separate and leading to slightly more uh false positive detections." (SubspaceAD, CVPR 2026 Workshop)

*   **Slide 4: Future Directions**
*   **Headline:** Beyond Patch-Level Scoring.
*   **Key Point:** Need for global aggregation, graph representations, or drift-aware coreset selection to handle real-world deployment challenges.
*   **Evidence:** "Future directions... directly tackle this weakness of uh scoring patches in isolation... global aggregation or building a graph representation." (SubspaceAD, CVPR 2026 Workshop)
