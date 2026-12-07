## Answer

Geospatial Foundation Models (GeoFMs) achieve cross-modal invariance and handle irregular temporal sampling through three primary mechanisms: **physics-grounded encoding**, **temporal embedding strategies**, and **adaptive tuning engines**.

1.  **Handling Irregular Sampling & Temporal Dynamics:**
*   **TESSERA** addresses irregular sampling and cloud occlusion by using "Temporal Embeddings of Surface Spectra." Instead of compositing data (which flattens phenology), it embeds temporal dynamics directly, allowing for anytime reconstruction and cloud removal without expensive fine-tuning [EVIDENCE #19].
*   **SHRUG-FM** introduces reliability-awareness to handle real-world uncertainty and distribution shifts, acknowledging that standard in-distribution metrics fail to capture robustness to real-world shifts [EVIDENCE #3, #4].
*   **Asynchronous Fusion** methods (e.g., RESTORE-DiT benchmark) fuse SAR (all-weather) and Optical (S2) time series, representing SAR with specific channels (VV, VH, VV/VH) to reconstruct optical data under cloud cover [EVIDENCE #17].

2.  **Cross-Modal Invariance (SAR/Optical/Text):**
*   **FUSAR-GPT** uses a "Spatiotemporal Feature-Embedded and Two-Stage Decoupled Visual Language Model" to align SAR imagery with text, achieving competitive performance in vision-language tasks [EVIDENCE #21].
*   **CrossEarth-Gate** employs a "Fisher-Guided Adaptive Tuning Engine" to handle spatial, semantic, and frequency variations across domains, injecting trainable parameters into spatial, semantic, and frequency modules [EVIDENCE #8, #26].
*   **SAR Covariance Prediction** models treat spatial dimensions as data dimensions, allowing irregular sampling of multi-frequency (C, X, L-band) acquisitions to predict covariance matrices, facilitating sensor fusion [EVIDENCE #15].

3.  **Prompting vs. Fine-Tuning:**
*   **Fine-tuning improves in-distribution performance but not robustness:** Evidence from Hannah Kerner’s talk indicates that while full fine-tuning boosts in-distribution benchmarks, it **does not** translate to out-of-distribution (OOD) robustness [EVIDENCE #5].
*   **Embedding Design Matters:** "How to Embed Matters" suggests that intermediate representations (embeddings) are critical for task-agnostic reuse, but the aggregation and combination of these embeddings significantly affect downstream performance [EVIDENCE #1, #16].
*   **Prompting Limitations:** While prompt optimization exists (e.g., "Attack for Defense" for SAM), the consensus in the workshop is that prompt engineering alone is insufficient for specialized spectral data; physics-grounded or weight-centric approaches (like GeoSANE) are emerging as alternatives [EVIDENCE #27, #23].

## Evidence

### TESSERA: Temporal Embeddings for Irregular Sampling

**Summary:** TESSERA introduces temporal embeddings to handle irregular satellite time series, cloud occlusion, and the need for phenological data, avoiding the flattening of seasonal dynamics caused by compositing.

**Source Details:**
- Presentation: "TESSERA: Temporal Embeddings of Surface Spectra for Earth Representation and Analysis"
- Presentation ID: 56p_YHC-YtE
- Timestamp: 0.24-118.55
- Type: [LOCAL]

**Verbatim Quote:**
> "Earth observation satellites give us a continuous view of our planet... But the raw data is hard to use. Time series are huge. Observations are irregular. Clouds often block what we want to see... Existing foundation models work around this with patchbased pre-training on cloud filtered or composited inputs, but compositing flattens the phenology, the seasonal dynamics that downstream models actually need."

### Fine-Tuning vs. Robustness (Hannah Kerner)

**Summary:** Hannah Kerner presents evidence that full fine-tuning improves in-distribution performance but fails to improve out-of-distribution robustness, challenging the assumption that fine-tuning is the primary path to robust GeoFMs.

**Source Details:**
- Presentation: "CV4Science: Using Computer Vision for the Sciences"
- Presentation ID: 3yHWeFwZ5NE
- Timestamp: 7558.96-7677.28
- Type: [LOCAL]

**Verbatim Quote:**
> "We don't see any like improvement uh between like if we fully fine-tune these models doesn't get us more robustness. It gets us better in distribution performance if we fully fine-tune. We see this on many of our benchmarks. Fine-tuning gives us more performance but this doesn't translate to out of distribution generally."

### CrossEarth-Gate: Adaptive Tuning for Domain Gaps

**Summary:** CrossEarth-Gate proposes a Fisher-Guided Adaptive Tuning Engine to address spatial, semantic, and frequency variations in cross-domain remote sensing segmentation, using PEFT (Parameter-Efficient Fine-Tuning) to inject trainable parameters into specific model pathways.

**Source Details:**
- Presentation: "CrossEarth-Gate: Fisher-Guided Adaptive Tuning Engine for Efficient Adaptation of Cross-Domain Remote Sensing Semantic Segmentation"
- Presentation ID: 7746d2d057abeb5540467df722b057e1145aa19a9094297fdbe242978eb04a27
- Slide: N/A (Paper)
- Type: [LOCAL]

**Verbatim Quote:**
> "To address this, we propose CrossEarth-Gate, a Fisher-Guided adaptive tuning engine for Cross-domain PEFT in Earth observation. Our methods provide a dynamic and comprehensive solution to multifaceted domain gaps, which comprises two components. First, CrossEarth-Gate establishes a structured RS module toolbox, designed to inject trainable parameters into a different functional pathway of models, including spatial, semantic, and frequency modules using different PEFT method..."

### FUSAR-GPT: SAR-Text Alignment

**Summary:** FUSAR-GPT is a visual language model specifically designed for SAR imagery, using spatiotemporal feature embedding to achieve alignment between SAR visual data and text descriptions.

**Source Details:**
- Presentation: "FUSAR-GPT: A Spatiotemporal Feature-Embedded and Two-Stage Decoupled Visual Language Model for SAR Imagery"
- Presentation ID: 05be118d42fde34d80274d7e4d3141215e6ef3ce61b6491e7a56ac8d0c0db104
- Slide: N/A (Paper)
- Type: [LOCAL]

**Verbatim Quote:**
> "Experimental results show that FUSAR-GPT achieves competitive performance across multiple SAR vision–language downstream tasks."

### SAR Covariance Prediction for Irregular Sampling

**Summary:** Transformer-based SAR covariance prediction models handle irregular temporal sampling by treating spatial dimensions as data dimensions, allowing for the combination of sensors with different frequencies (C, X, L-band) sampled at irregular intervals.

**Source Details:**
- Presentation: "Covariance Meets Context: Transformer-Based SAR Covariance Prediction Across Frequencies and Time"
- Presentation ID: cvf_b6a46c23971fec30514b
- Slide: 8
- Type: [LOCAL]

**Verbatim Quote:**
> "This approach treats the spatial dimensions like the other data dimensions and allows irregular sampling, useful to combine sensors with different frequencies... The input consists of 3 C-band, 5 X-band, and 5 L-band acquisitions sampled at irregular time intervals as shown in the timeline (top)."

### GeoSANE: Weight-Centric Generation

**Summary:** GeoSANE shifts the paradigm from data-centric pretraining to weight-centric generation, learning a shared latent representation across diverse RSFMs to generate new models for target architectures and tasks, potentially bypassing the need for extensive fine-tuning on new spectral data.

**Source Details:**
- Presentation: "GeoSANE: Learning Geospatial Representations from Models, Not Data"
- Presentation ID: 723c0f07487ce777ab7300e6eebfa5d5da77455c2c90b6475159915cb1f4f23a
- Slide: 1
- Type: [LOCAL]

**Verbatim Quote:**
> "GeoSANE leverages a transformer-based encoder-decoder in weight space to embed these heterogeneous neural networks spanning different architectures, sensing modalities, and objectives, into a shared latent manifold. From this manifold, GeoSANE can sample new weights to generate entire models for a target architectures and a given remote sensing downstream task."

## Tensions And Caveats

1.  **The Robustness Paradox:** There is a significant tension between in-distribution performance and out-of-distribution robustness. Fine-tuning consistently improves benchmark scores but fails to improve robustness to real-world distribution shifts (e.g., seasonal changes, sensor differences) [EVIDENCE #5, #18].
2.  **Data Diversity vs. Architecture:** Performance differences in GeoFMs are often attributed to architecture, but evidence suggests the geographic composition and diversity of pretraining data play a critical, under-studied role [EVIDENCE #13, #18].
3.  **Compositing vs. Temporal Fidelity:** Standard practice of compositing images to remove clouds flattens phenological data, which is crucial for downstream tasks. TESSERA argues for preserving temporal embeddings, but this increases complexity and computational cost [EVIDENCE #19].
4.  **Prompting Limits:** While prompt engineering is popular in general CV (e.g., SAM), its efficacy in specialized spectral domains (SAR, multispectral) is limited compared to fine-tuning or weight-generation approaches, especially when physics-grounded features are required [EVIDENCE #27, #23].
5.  **Lack of Community Convergence:** There is no consensus on the best pretraining datasets or evaluation harnesses for GeoFMs, leading to fragmented progress and difficulty in comparing models [EVIDENCE #4, #18].

## Slide Implications

*   **Slide 1: The Challenge of Real-World Robustness**
*   *Key Point:* Fine-tuning boosts in-distribution accuracy but **fails** to improve out-of-distribution robustness.
*   *Evidence:* Hannah Kerner (CV4Science) [EVIDENCE #5].
*   *Implication:* We need new evaluation harnesses that measure robustness to distribution shifts, not just accuracy.

*   **Slide 2: Handling Irregular Temporal Sampling**
*   *Key Point:* Compositing destroys phenology. TESSERA uses **Temporal Embeddings** to preserve seasonal dynamics and handle irregular sampling.
*   *Evidence:* TESSERA Presentation [EVIDENCE #19].
*   *Implication:* Future GeoFMs must embed time explicitly, not just as a spatial patch.

*   **Slide 3: Cross-Modal Invariance (SAR/Optical/Text)**
*   *Key Point:* Alignment requires **physics-grounded encoding** (covariance, spectral features) and **adaptive tuning** (CrossEarth-Gate), not just contrastive learning.
*   *Evidence:* CrossEarth-Gate [EVIDENCE #8], FUSAR-GPT [EVIDENCE #21], SAR Covariance [EVIDENCE #15].
*   *Implication:* Modality invariance is achieved by injecting domain-specific priors (spatial, semantic, frequency) into the model.

*   **Slide 4: Beyond Fine-Tuning: Weight-Centric Approaches**
*   *Key Point:* GeoSANE suggests learning from **models, not data**, generating weights for new tasks/modalities, potentially bypassing the fine-tuning robustness trap.
*   *Evidence:* GeoSANE [EVIDENCE #23].
*   *Implication:* The future of specialized spectral data adaptation may lie in weight-space generation rather than parameter-space fine-tuning.
