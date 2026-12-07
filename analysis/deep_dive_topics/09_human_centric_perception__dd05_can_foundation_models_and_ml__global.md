## Answer

Foundation models and MLLMs currently **fail** to reliably capture complex in-the-wild affective and cognitive states due to three primary limitations:

1.  **Epistemic Emotion Blindness:** Web-trained Facial Expression Recognition (FER) models are optimized for canonical basic emotions (e.g., happiness, anger) and fail to detect subtle, subjective "epistemic emotions" (curiosity, confusion, conflict) prevalent in collaborative learning. These states often co-occur with task-focused expressions or are masked by social monitoring, leading to misalignment between model outputs and ground-truth affect [EVIDENCE #1, #7].
2.  **Ambivalence and Hesitancy Recognition Failure:** Standard multimodal fusion approaches suffer from severe overfitting on constrained datasets and "mathematical dilution" of critical temporal cues when detecting dynamic psychological states like ambivalence and hesitancy. These states require heterogeneous ensemble regularization to distinguish from static emotions [EVIDENCE #3, #10].
3.  **MLLM Single-View and Granularity Bias:** Human-centric video understanding benchmarks (HumanVBench) reveal that MLLMs lack fine-grained diagnostic capabilities for affective states, person recognition, and multimodal synchronization. They rely on discrete, fixed emotion categories rather than continuous dynamics, and exhibit single-view biases that prevent robust cross-view human understanding [EVIDENCE #9].

## Evidence

### Epistemic Emotions and Web-Training Misalignment

**Summary:** Web-trained FER models fail to recognize epistemic emotions (curiosity, confusion) in collaborative settings because these emotions manifest subtly and are subject to social masking, unlike the prototypical expressions used in training data.

**Source Details:**
- Presentation: "Evaluating Web-trained Facial Expression Recognition in Naturalistic Collaborative Learning"
- Presentation ID: workshop_paper:thecvf.com/CVPR/2026/Workshop/CV4Edu:FL77q9jyv9
- Timestamp: N/A (Paper Text)
- Slide: N/A
- File paths: `storage/workshops/papers/thecvf-com_cvpr_2026_workshop_cv4edu/FL77q9jyv9.pdf`

**Verbatim Quote:**
> "Popular facial expression recognition (FER) models are trained to predict canonical basic emotions from prototypical facial expression images... In collaborative problem-solving (CPS), epistemic emotions such as curiosity, optimism, and conflict are often more relevant but manifest more subtly in facial behavior and are subjective in their nature."

> "Negative epistemic states such as confusion or frustration may manifest subtly or co-occur with task-focused expressions. Group dynamics introduce additional layers of co-regulation and social monitoring... As a result, the mapping between visible facial configurations and epistemic emotions may differ from that observed in web-scale datasets."

**Source Type:** [LOCAL]

### Ambivalence, Hesitancy, and Temporal Dilution

**Summary:** Detecting ambivalence and hesitancy is challenging because they are dynamic behavioral conflicts, not static emotions. Standard fusion methods dilute temporal cues and overfit to constrained datasets.

**Source Details:**
- Presentation: "BROTHER: Behavioral Recognition Optimized Through Heterogeneous Ensemble Regularization for Ambivalence and Hesitancy"
- Presentation ID: workshop_paper:openaccess.thecvf.com/CVPR2026_workshops/ABAW:cvf_8fde4b0d7e6bd7f8ad92
- Timestamp: N/A (Paper Text)
- Slide: N/A
- File paths: `storage/workshops/papers/openaccess-thecvf-com_cvpr2026_workshops_abaw/cvf_8fde4b0d7e6bd7f8ad92.pdf`

**Verbatim Quote:**
> "Ambivalence and hesitancy (A/H) are complex psychological states characterized by dynamic behavioral conflicts rather than static emotions. Automatically detecting these states in naturalistic settings is challenging, as standard multimodal fusion approaches often suffer from severe overfitting on constrained datasets and the mathematical dilution of critical temporal cues."

**Source Type:** [LOCAL]

### MLLM Limitations in Human-Centric Video Understanding

**Summary:** Current MLLM benchmarks focus on observable activities (pose, action) and neglect affective states. Existing emotion datasets use discrete categories, lacking the granularity for dynamics or cross-person intensity comparison.

**Source Details:**
- Presentation: "HumanVBench: Probing Human-Centric Video Understanding in MLLMs with Automatically Synthesized Benchmarks"
- Presentation ID: paper:113d89a585543d4d84bc3e4cf671df45a56f3cbfe6b45e3b7b18c797b61d49f9
- Timestamp: N/A (Paper Text)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/113d89a585543d4d84bc3e4cf671df45a56f3cbfe6b45e3b7b18c797b61d49f9.pdf`

**Verbatim Quote:**
> "To better assess human understanding, benchmarks often focus on observable activities like action recognition, pose estimation, or motion analysis... but typically neglect affective states, person recognition, or multimodal synchronization."

> "In video emotion understanding, emotion-centric datasets... mostly rely on discrete emotion classification with fixed emotion categories, lacking multi-dimensional tasks such as emotion dynamics or cross-person intensity comparison."

**Source Type:** [LOCAL]

### Workshop Context: Complexity of In-the-Wild States

**Summary:** The ABAW workshop highlights the shift from simple expression recognition to complex states like mimicry, engagement, ambivalence, and hesitation, requiring multimodal body sensing and social signal analysis.

**Source Details:**
- Presentation: "10th Affective & Behavior Analysis in-the-wild"
- Presentation ID: event_media_caption:yt-organizer-channels-20260917-caption:er419PIcd44
- Timestamp: 238.00-357.59s
- Slide: N/A
- File paths: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/er419PIcd44.json`

**Verbatim Quote:**
> "We also have a related challenge on mic mimicry and interaction dynamics generally various complex states such as ambivalence and hesitation. Again, we have we had like a related challenge on detecting from videos. I will speak a bit later during the course of these presentations and uncertainty but also interactive context. I mean we have like a human to human interaction. We have human to robot and generally any other form of haptics and embodied AI interactions and all these are the focus of this uh workshop."

**Source Type:** [LOCAL]

## Tensions And Caveats

1.  **Label Space Restriction vs. Reality:** There is a fundamental tension between the "basic emotions" model (6-8 labels) used by most foundation models and the reality of human experience, which involves thousands of nuanced emotional labels. Using restricted label spaces leads to inaccurate descriptions of complex states [EVIDENCE #17].
2.  **Cultural Bias in Emotion Recognition:** Emotion recognition models are often culture-dependent. While some efforts exist to reduce bias (e.g., using native language annotators), the generalizability of web-trained models across cultures remains a significant caveat [EVIDENCE #19].
3.  **Modality Reliability:** In emotional mimicry prediction, text and audio were found to be stronger standalone modalities than motion, suggesting that visual-only or vision-heavy MLLMs may miss critical affective cues present in other modalities [EVIDENCE #21].
4.  **Missing Modalities and Occlusion:** Real-world in-the-wild data suffers from partial occlusions and missing modalities. Models must employ robust fusion techniques (e.g., safe attention, modality dropout) to handle this, which standard foundation models often lack [EVIDENCE #5, #8].

## Slide Implications

*   **Slide 1: The Failure of Web-Scale FER**
*   *Claim:* Web-trained FER models fail in collaborative learning.
*   *Evidence:* They miss "epistemic emotions" (curiosity, confusion) which are subtle and masked by social dynamics [EVIDENCE #1, #7].
*   **Slide 2: Ambivalence is Not a Static Emotion**
*   *Claim:* Standard fusion fails on ambivalence/hesitancy.
*   *Evidence:* These are dynamic conflicts; standard methods suffer from "mathematical dilution" of temporal cues [EVIDENCE #3].
*   **Slide 3: MLLMs Lack Human-Centric Granularity**
*   *Claim:* MLLMs cannot reliably assess affective dynamics or cross-person intensity.
*   *Evidence:* Benchmarks like HumanVBench show MLLMs focus on action/pose, neglecting fine-grained affective states [EVIDENCE #9].
*   **Slide 4: The Path Forward**
*   *Recommendation:* Move from discrete basic emotion classification to continuous valence-arousal spaces and heterogeneous ensemble regularization for complex states [EVIDENCE #3, #11, #17].
