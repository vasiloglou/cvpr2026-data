## Answer

Deploying foundation models in clinical settings faces three primary failure modes: **pediatric distribution shift**, **image degradation/missing modalities**, and **multi-center domain shift**.

1.  **Pediatric AI Gap:** Adult-trained models fail due to continuous anatomical and physiological changes from birth to adolescence. Static models are prone to distribution shift, requiring systems that adapt to individual developmental trajectories rather than static adult priors [EVIDENCE #5, #9].
2.  **Degradation & Missing Modalities:** Models like SAM achieve high performance on clean benchmarks but degrade under noise, blur, and motion artifacts. Furthermore, real-world clinical data is often incomplete (missing modalities), requiring robustness to partial data availability [EVIDENCE #7, #20].
3.  **Multi-Center Domain Shift:** Source-free domain adaptation (SFUDA) is critical when source data is unavailable. Existing methods often fail to generalize across multi-modalities and multi-targets. Adaptation must also preserve statistical exchangeability to maintain conformal uncertainty guarantees, which are essential for clinical reliability [EVIDENCE #2, #15, #17].

**Adaptation Strategies:**
*   **RobustMedSAM:** Uses parameter-efficient medical domain alignment and uncertainty rectification to handle degradation and prompt automation jointly [EVIDENCE #3, #7].
*   **Tell2Adapt:** A unified SFUDA framework using vision foundation models with visual plausibility refinement via statistical priors (BiomedParse) to correct anatomically implausible predictions [EVIDENCE #2, #11].
*   **LATA:** Uses Laplacian-assisted transductive adaptation to maintain conformal uncertainty guarantees in Medical VLMs under domain shift [EVIDENCE #15, #17].

## Evidence

### RobustMedSAM: Degradation-Resilient Segmentation

**Summary:** Addresses the failure of SAM on degraded medical images (noise, blur, artifacts) by combining parameter-efficient adaptation with uncertainty rectification.

**Source Details:**
- Presentation: "RobustMedSAM: Degradation-Resilient Medical Image Segmentation via Robust Foundation Model Adaptation"
- Presentation ID: cvf_75f9159856f48b23d8e2 (Workshop Paper)
- Timestamp: N/A (Paper Abstract/Intro)
- Slide: N/A
- File paths: `storage/workshops/papers/openaccess-thecvf-com_cvpr2026_workshops_cv4clinic2026/cvf_75f9159856f48b23d8e2.pdf`

**Verbatim Quote:**
> "Medical image segmentation models built on Segment Anything Model (SAM) achieve strong performance on clean benchmarks, yet their reliability often degrades under realistic image corruptions such as noise, blur, motion artifacts, and modality-specific distortions."

**Source Type:** [LOCAL]

### Tell2Adapt: Source-Free Domain Adaptation

**Summary:** Proposes a unified SFUDA framework to handle multi-modalities and multi-targets without source data, using visual plausibility refinement to correct errors.

**Source Details:**
- Presentation: "Tell2Adapt: A Unified Framework for Source Free Unsupervised Domain Adaptation via Vision Foundation Model"
- Presentation ID: 056d04bc069190575554779de742e17d1b3dfccc9747eb340bff36ffbd5b15b7
- Timestamp: N/A (Paper Abstract/Section 3.3)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/056d04bc069190575554779de742e17d1b3dfccc9747eb340bff36ffbd5b15b7.pdf`

**Verbatim Quote:**
> "Source Free Unsupervised Domain Adaptation (SFUDA) is critical for deploying deep learning models across diverse clinical settings. However, existing methods are typically designed for low-gap, specific domain shifts and cannot generalize into a unified, multi-modalities, and multi-target framework..."

**Source Type:** [LOCAL]

### Pediatric AI: Developmental Distribution Shift

**Summary:** Highlights that pediatric AI requires continuous adaptation due to biological fragility and developmental changes, contrasting with static adult models.

**Source Details:**
- Presentation: "A Survey on Embodied AI for Pediatrics"
- Presentation ID: cvf_00063fb8dd40710b7b56 (Workshop Paper)
- Timestamp: N/A (Section 5.3/Challenges)
- Slide: N/A
- File paths: `storage/workshops/papers/openaccess-thecvf-com_cvpr2026_workshops_cv4chl/cvf_00063fb8dd40710b7b56.pdf`

**Verbatim Quote:**
> "First, development from birth to adolescence entails continuous changes in anatomy, physiology, cognition, and motor abilities. This heterogeneity makes static models prone to distribution shift, necessitating systems that learn continuously and adapt to an individual’s developmental trajectory."

**Source Type:** [LOCAL]

### LATA: Conformal Uncertainty in Medical VLMs

**Summary:** Addresses the failure of VLMs to maintain calibrated uncertainty under domain shift, proposing Laplacian-assisted transductive adaptation.

**Source Details:**
- Presentation: "LATA: Laplacian-Assisted Transductive Adaptation for Conformal Uncertainty in Medical VLMs"
- Presentation ID: Lspv-w6CXOU (Transcript)
- Timestamp: 0.00-239.00s
- Slide: N/A
- File paths: `storage/transcription-ocr/evidence-lanes/yt-site-backlog-20260917-gemini/transcripts/Lspv-w6CXOU.json`

**Verbatim Quote:**
> "However, in medical deployment, accuracy alone is not enough. The main question we address is, how can we make VLMs more reliable under domain shift while preserving conformal uncertainty guarantees?"

**Source Type:** [LOCAL]

### Missing Modalities & Robustness

**Summary:** Notes that real-world clinical settings often lack complete multimodal data, requiring methods that perform robustly with partial inputs.

**Source Details:**
- Presentation: "Factorized Context Aggregation for Robust Cancer Risk Estimation via Soft Re-Ranked Retrieval and Hierarchical Anchors"
- Presentation ID: 0tQ3-O0yX44 (Caption)
- Timestamp: 356.04-372.60s
- Slide: N/A
- File paths: `storage/download-corpus/event-media/captions/0tQ3-O0yX44.en.vtt`

**Verbatim Quote:**
> "...our method outperforms prior models and provides strong patient stratification, making it suitable for real-world clinical settings where complete multimodal data is often unavailable."

**Source Type:** [LOCAL]

## Tensions And Caveats

1.  **Calibration vs. Adaptation:** There is a tension between adapting to new domains and maintaining statistical exchangeability required for conformal prediction. LATA notes that adaptation must preserve the similarity between calibration and test samples to ensure uncertainty guarantees hold [EVIDENCE #17].
2.  **Clean Benchmarks vs. Real-World Degradation:** A significant gap exists between performance on clean benchmarks (e.g., standard SAM evaluations) and real-world conditions involving noise, blur, and motion artifacts. RobustMedSAM highlights that existing methods address adaptation OR robustness, but rarely both jointly [EVIDENCE #7].
3.  **Static Models vs. Pediatric Heterogeneity:** Adult-trained models fail catastrophically in pediatrics not just due to data scarcity, but due to fundamental biological changes over time. This requires a shift from static generalization to continuous, individualized adaptation [EVIDENCE #9].
4.  **Source Data Availability:** Many clinical settings are "source-free," meaning the original training data cannot be accessed for adaptation due to privacy or logistical constraints. Tell2Adapt addresses this barrier, noting that existing methods often fail in these multi-modal, multi-target source-free scenarios [EVIDENCE #2].

## Slide Implications

*   **Slide 1: The Deployment Gap:** Visualize the drop in performance from clean benchmarks to real-world conditions (noise, blur, missing modalities). Cite RobustMedSAM [EVIDENCE #7].
*   **Slide 2: The Pediatric Challenge:** Contrast adult static models with pediatric dynamic needs. Highlight "continuous changes in anatomy... making static models prone to distribution shift" [EVIDENCE #9].
*   **Slide 3: Adaptation Strategies:**
*   **RobustMedSAM:** Jointly handles domain alignment and corruption robustness [EVIDENCE #3].
*   **Tell2Adapt:** SFUDA with visual plausibility refinement for multi-modal settings [EVIDENCE #11].
*   **LATA:** Preserves conformal uncertainty during transductive adaptation [EVIDENCE #15].
*   **Slide 4: Key Constraint:** Emphasize that adaptation must preserve **exchangeability** for uncertainty quantification (SCP) to remain valid in clinical deployment [EVIDENCE #17].
