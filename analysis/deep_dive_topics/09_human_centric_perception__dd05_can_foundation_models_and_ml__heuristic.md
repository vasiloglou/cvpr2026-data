## Answer

Foundation models and MLLMs currently **fail** to reliably capture complex in-the-wild affective and cognitive states due to three primary limitations identified in the evidence:

1.  **Epistemic Emotion Blindness:** Web-trained Facial Expression Recognition (FER) models are optimized for canonical basic emotions and fail to detect subtle, subjective "epistemic emotions" (e.g., curiosity, conflict) prevalent in collaborative settings.
2.  **Spatial Reasoning Fragility:** Even high-performing VLMs lack fine-grained spatial reasoning capabilities, leading to high-confidence errors in interpreting articulated human structures (hands), which indicates a broader fragility in understanding complex human physical states.
3.  **Modality Reliability Instability:** In-the-wild valence-arousal estimation is hampered by inconsistent modality reliability across interaction stages. Models often incorporate noisy or unreliable signals (visual/audio) without dynamic weighting, leading to unstable predictions.

There is **no evidence** in the provided corpus regarding "CVBench," "cross-view human understanding," "single-view bias," or "adolescence boundary/developmental fragility." These specific claims from the prompt's rationale cannot be verified against the local evidence.

## Evidence

### Epistemic Emotions and Web-Training Bias

**Summary:** Models trained on web-sourced canonical emotion datasets fail to recognize epistemic emotions (curiosity, optimism, conflict) in collaborative problem-solving, as these manifest subtly and are subjective.

**Source Details:**
- Presentation: "Evaluating Web-trained Facial Expression Recognition in Naturalistic Collaborative Learning"
- Presentation ID: CVPR #21 (Workshop Paper)
- Timestamp: N/A (Paper Abstract/Intro)
- Slide: N/A
- File paths: `storage/workshops/papers/thecvf-com_cvpr_2026_workshop_cv4edu/FL77q9jyv9.pdf`

**Verbatim Quote:**
> "Popular facial expression recognition (FER) models are trained to predict canonical basic emotions from prototypical facial expression images, often obtained from web queries... In collaborative problem-solving (CPS), epistemic emotions such as curiosity, optimism, and conflict are often more relevant but manifest more subtly in facial behavior and are subjective in their nature."

### Fine-Grained Spatial Reasoning Failures (HandVQA)

**Summary:** Vision-Language Models (VLMs) fail to distinguish fine-grained hand poses (e.g., slightly bent vs. fully extended fingers), a critical failure mode for safety-critical applications. This indicates a lack of precise spatial grounding in foundation models.

**Source Details:**
- Presentation: "HandVQA: Diagnosing and Improving Fine-Grained Spatial Reasoning about Hands in Vision-Language Models"
- Presentation ID: RbsbBvEhUI0 (Transcript) / e70625d963464c40b01bc64bdec5d70f1966122a9aab3faa39edc562dc729e29 (Paper)
- Timestamp: 0.00-0.00s (Transcript)
- Slide: N/A
- File paths: `storage/transcription-ocr/evidence-lanes/yt-site-backlog-20260917-gemini/transcripts/RbsbBvEhUI0.json`, `storage/download-corpus/artifacts/paper_pdf/e70625d963464c40b01bc64bdec5d70f1966122a9aab3faa39edc562dc729e29.pdf`

**Verbatim Quote:**
> "In settings like robot-assisted surgery, chip manufacturing, and AR/VR, mistaking whether a finger is slightly bent or fully extended can cause real failure... Today's vision-language models handle broad scene understanding well, but they fail to achieve the level of precision required in real-world applications."

### Valence-Arousal Estimation and Modality Reliability

**Summary:** Continuous valence-arousal estimation in the wild is challenged by inconsistent modality reliability. Existing models overlook that reliability varies across interaction stages, leading to unstable predictions when noisy signals are fused.

**Source Details:**
- Presentation: "SAGE: Stage-Adaptive Guided Reliability Modeling for Continuous Valence-Arousal Estimation"
- Presentation ID: cvf_215c12971d9a4100dc4e (Workshop Paper)
- Timestamp: N/A
- Slide: N/A
- File paths: `storage/workshops/papers/openaccess.thecvf.com/CVPR2026_workshops/ABAW/cvf_215c12971d9a4100dc4e.pdf`

**Verbatim Quote:**
> "Continuous valence-arousal estimation in real-world environments is challenging due to inconsistent modality reliability and interaction-dependent variability in audio-visual signals. Existing approaches primarily focus on modeling temporal dynamics, often overlooking the fact that modality reliability can vary substantially across interaction stages."

### Micro-Expression Spotting Ambiguity

**Summary:** Weakly supervised micro-expression spotting suffers from temporal ambiguity in boundary detection and semantic inconsistency across subjects, highlighting the difficulty of capturing subtle, involuntary facial movements in long videos.

**Source Details:**
- Presentation: "Weakly Supervised Micro-Expression Spotting based on Boundary Refinement Mechanism and Cross-subject Learning Representation"
- Presentation ID: cvf_51950b2c5d4a5b91a7d2 (Findings Paper)
- Timestamp: N/A
- Slide: N/A
- File paths: `storage/papers/proceedings/cvf_findings/cvf_51950b2c5d4a5b91a7d2.pdf`

**Verbatim Quote:**
> "However, existing weakly supervised micro-expression spotting (MES) methods still suffer from temporal ambiguity in boundary spotting and semantic inconsistency in cross-subject feature representation."

### Multimodal Fusion Anchoring

**Summary:** In multimodal affective computing, text anchors provide more stable semantic grounding than visual or audio anchors, which are prone to noise and variability.

**Source Details:**
- Presentation: "Anchoring Emotions in Text: Robust Multimodal Fusion for Mimicry Intensity Estimation"
- Presentation ID: cvf_c716337956882d772e15 (Workshop Paper)
- Timestamp: N/A
- Slide: N/A
- File paths: `storage/workshops/papers/openaccess.thecvf.com/CVPR2026_workshops/ABAW/cvf_c716337956882d772e15.pdf`

**Verbatim Quote:**
> "Text serves as the most effective query anchor due to its high-level semantic stability... This performance gap strongly aligns with our physical intuition regarding multimodal affective data. Visual and acoustic [features are less stable]."

## Tensions And Caveats

1.  **Missing Evidence for Core Prompt Claims:** The prompt asks about "CVBench," "cross-view human understanding," "single-view bias," and "adolescence boundary." **None of these terms or concepts appear in the provided local evidence.** The report cannot address the "why they fail at cross-view human understanding" part of the question because the local corpus does not contain data on cross-view benchmarks or single-view bias in MLLMs.
2.  **Generalization vs. Specificity:** While HandVQA shows that fine-tuning for hand spatial reasoning improves generalization to other tasks (gesture recognition), this is a specific domain adaptation success, not a general solution to the broader "affective/cognitive state" failure.
3.  **Reliability Modeling is Reactive:** The SAGE model addresses reliability *after* the fact by weighting modalities dynamically. It does not prevent the initial failure to capture the state but mitigates the impact of unreliable signals.
4.  **Epistemic vs. Basic Emotions:** The evidence suggests a fundamental mismatch in training data (web canonical vs. naturalistic subtle) rather than a model architecture flaw alone.

## Slide Implications

*   **Slide 1: The Reliability Gap in Human-Centric AI**
*   *Key Point:* Foundation models excel at broad scene understanding but fail at fine-grained human articulation (e.g., hand poses) and subtle affective states.
*   *Evidence:* HandVQA (High-confidence errors in surgery/robotics contexts); SAGE (Modality reliability varies by interaction stage).

*   **Slide 2: Why Web-Scale Models Fail in the Wild**
*   *Key Point:* Training on canonical, web-sourced emotions creates a blind spot for "epistemic emotions" (curiosity, conflict) critical in collaborative human-AI interaction.
*   *Evidence:* CV4Edu Workshop (FER models miss subtle, subjective epistemic emotions).

*   **Slide 3: Mitigation Strategies: Anchoring and Dynamic Weighting**
*   *Key Point:* Robustness requires anchoring to stable semantic modalities (Text) and dynamically adjusting for modality reliability (SAGE) rather than static fusion.
*   *Evidence:* Anchoring Emotions in Text (Text anchors outperform Vision/Audio); SAGE (Stage-adaptive weighting improves CCC).

*   **Slide 4: Limitations & Unknowns**
*   *Key Point:* Current evidence does not support claims about cross-view bias (CVBench) or developmental fragility. The primary failure mode is **spatial/affective granularity**, not necessarily view-invariance.
*   *Action:* Further research needed on cross-view human understanding benchmarks.
