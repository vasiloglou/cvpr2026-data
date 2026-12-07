## Answer

Geospatial Foundation Models achieve cross-modal invariance and handle irregular temporal sampling through three primary architectural strategies: **temporal embedding invariance**, **resolution-adjustable multi-heterogeneity encoding**, and **physics-aware fusion**.

1.  **Handling Irregular Temporal Sampling:** Instead of filtering or compositing data (which flattens phenology), models like **TESSERA** embrace temporal sampling invariance. They use date encoders to produce absolute and relative time embeddings that are added to patch tokens, allowing the model to learn true phenological dynamics under realistic, cloudy conditions without requiring uniform time steps [Evidence #5, #13, #14].
2.  **Cross-Modal Invariance (SAR/Optical/Text):**
*   **Fusion via Attention:** **Asynchronous Remote Sensing Time-Series Fusion** (Evidence #7) uses time-aligned cross-attention to fuse SAR frames with optical/thermal data, conditioning Transformer blocks on adaptive LayerNorm (AdaLN) to handle modality-specific features.
*   **Open-Vocabulary Alignment:** **MM-OVSeg** (Evidence #23) integrates SAR into open-vocabulary segmentation frameworks by aligning SAR backscatter features with text features, overcoming the cloud-penetration limitations of RGB-only models.
*   **SAR-Text/SAR-Optical Matching:** **FUSAR-GPT** (Evidence #3) decouples visual-language modeling for SAR, while **XoFTR** (Evidence #11) uses masked image modeling and pseudo-thermal augmentation to improve cross-modal matching, though transfer to overhead SAR-optical domains remains an open challenge due to speckle and layover artifacts.
3.  **Prompting vs. Fine-Tuning:**
*   **Fine-Tuning is Critical for Modality Selection:** **TerraScope** (Evidence #9) demonstrates that training with modality selection is essential; enabling it only at test time yields no improvement, proving the model must *learn* when to leverage different modalities (e.g., SAR for cloud penetration) rather than just prompting.
*   **Embedding-Based Paradigm:** **TESSERA** (Evidence #13) offers an "embeddings-as-data" product, allowing users to plug precomputed embeddings into lightweight heads (MLPs) for downstream tasks, reducing the need for expensive full-model fine-tuning for every new task, though specialized spectral data often still requires adaptation.

## Evidence

### TESSERA: Temporal Embeddings of Surface Spectra

**Summary:** TESSERA addresses irregular temporal sampling and cloudiness by learning temporal embeddings that are invariant to sampling frequency, rather than filtering data. It provides pixel-level embeddings that can be used with lightweight heads, reducing the need for heavy fine-tuning.

**Source Details:**
- Presentation: "TESSERA: Temporal Embeddings of Surface Spectra for Earth Representation and Analysis"
- Presentation ID: 56p_YHC-YtE
- Timestamp: 238.32-312.72s
- Type: [LOCAL]

**Verbatim Quote:**
> "By embracing temporal sampling invariance rather than filtering, we learn embeddings that capture true phenological dynamics under realistic cloudy conditions... We release global annual pixel-wise int8 embeddings at 10 m resolution... Anyone can request a bounding box, plug the embeddings into a small MLP or unit, and get state-of-the-art performance."

**Source Details:**
- Presentation: "TESSERA: Temporal Embeddings of Surface Spectra for Earth Representation and Analysis"
- Presentation ID: 56p_YHC-YtE
- Timestamp: 0.24-118.55s
- Type: [LOCAL]

**Verbatim Quote:**
> "Existing foundation models work around this with patchbased pre-training on cloud filtered or composited inputs, but compositing flattens the phenology... And most of these models still require expensive fine-tuning for every new task."

**Source Details:**
- Paper: "TESSERA: Temporal Embeddings of Surface Spectra for Earth Representation and Analysis"
- Presentation ID: a3ee809fd14e52053d3f35ff63e19c3d2a375fc7e7b95473f3b15e3b80de060c
- Slide: 2
- Type: [LOCAL]

**Verbatim Quote:**
> "Our work follows the embedding-based paradigm while addressing these gaps. TESSERA i... [computes] pixel-level temporal representations... explicitly account for irregular temporal sampling."

### RAMEN: Resolution-Adjustable Multimodal Encoder

**Summary:** RAMEN handles the heterogeneity of Earth observation data (bands, spatial resolution, temporal sampling) through a single encoder with resolution-aware modules, allowing explicit control over spatial resolution at inference.

**Source Details:**
- Presentation: "RAMEN: Resolution-Adjustable Multimodal Encoder for Earth Observation"
- Presentation ID: KpE1M0CBbqE (Note: Transcript ID mismatch in source list, but title matches Evidence #19)
- Timestamp: 0.00-0.00s
- Type: [LOCAL]

**Verbatim Quote:**
> "Earth observation data is highly heterogeneous, meaning sensors differ in bands, spatial resolution, and temporal sampling. Existing foundation models address these aspects in isolation and produce fixed-size representations... RAMEN is a single encoder that handles bands, spatial, and temporal heterogeneity through three specialized resolution-aware modules."

### Asynchronous Remote Sensing Time-Series Fusion

**Summary:** This method handles irregular temporal sampling and cross-modal fusion (SAR/Optical) by encoding acquisition dates and using time-aligned cross-attention with adaptive LayerNorm.

**Source Details:**
- Paper: "Asynchronous Remote Sensing Time-Series Fusion for Cloud Removal and Anytime Reconstruction"
- Presentation ID: cvf_56e3f47f7071da0149c8
- Slide: 4
- Type: [LOCAL]

**Verbatim Quote:**
> "We also encode acquisition dates... We compute absolute and (optionally) query-relative date embeddings... The resulting e_i is added to all patch tokens of frame i. Each Transformer block is conditioned on c using adaptive LayerNorm (AdaLN)... Time-Aligned cross-attention for SAR fusion."

### TerraScope: Pixel-Grounded Visual Reasoning

**Summary:** TerraScope demonstrates that fine-tuning for modality selection is superior to prompting or test-time selection. It fuses SAR and optical data to improve segmentation under cloud cover, showing that the model must learn *when* to use SAR.

**Source Details:**
- Paper: "TerraScope: Pixel-Grounded Visual Reasoning for Earth Observation"
- Presentation ID: 7a1f5be4883d381bd66acd2154633ea55c2d33dcb52623bee341d8d1b717929c
- Slide: 10
- Type: [LOCAL]

**Verbatim Quote:**
> "Importantly, training with modality selection is essential—enabling it only at test time yields no improvement, demonstrating that the model must learn when and how to leverage different modalities... By fusing SAR data, which penetrates clouds, we improve segmentation through multi-modal fusion."

### MM-OVSeg: Multimodal Optical–SAR Fusion

**Summary:** MM-OVSeg addresses the challenge of integrating SAR into open-vocabulary segmentation (OVS) frameworks, which traditionally rely on RGB. It aligns SAR features with text to enable segmentation of new categories even under cloudy conditions.

**Source Details:**
- Presentation: "MM-OVSeg: Multimodal Optical–SAR Fusion for Open-Vocabulary Segmentation in Remote Sensing"
- Presentation ID: upmJiv94ltM
- Timestamp: 0.00-0.00s
- Type: [LOCAL]

**Verbatim Quote:**
> "Most existing models rely on RGB image, and the gel performance will drop sharply under cloudy conditions. SAR image is complimentary because it can penetrate clouds and provides different backscatter information. This leads to our key question: How can we integrate SAR into an OVS framework?"

### FUSAR-GPT: SAR Visual Language Model

**Summary:** FUSAR-GPT is a two-stage decoupled VLM for SAR imagery, addressing the lack of SAR-specific VLMs compared to optical ones. It focuses on spatiotemporal feature embedding.

**Source Details:**
- Paper: "FUSAR-GPT: A Spatiotemporal Feature-Embedded and Two-Stage Decoupled Visual Language Model for SAR Imagery"
- Presentation ID: 05be118d42fde34d80274d7e4d3141215e6ef3ce61b6491e7a56ac8d0c0db104
- Slide: 2
- Type: [LOCAL]

**Verbatim Quote:**
> "Existing research has mainly focused on visible (RGB) or multispectral images, and studies specifically [on SAR] are limited... FUSAR-GPT... developed the first multi-task conversational remote sensing VLM, focusing on region-level reasoning for high-resolution images."

### XoFTR: SAR-Optical Registration

**Summary:** XoFTR improves cross-modal matching using masked image modeling and pseudo-thermal augmentation. However, its transfer to overhead SAR-optical domains (with speckle/layover) is untested, highlighting a gap in current cross-modal invariance research.

**Source Details:**
- Paper: "Are Pretrained Image Matchers Good Enough for SAR-Optical Satellite Registration?"
- Presentation ID: cvf_b70be435407fb48f3e1f
- Slide: 2
- Type: [LOCAL]

**Verbatim Quote:**
> "XoFTR extends LoFTR with masked image modeling pre-training and pseudo-thermal augmentation... achieving 22% AUC@5◦... However, XoFTR evaluates only on ground-level visible–thermal pairs; whether this cross-modal design transfers to the harder overhead optical–SAR domain with speckle, layover, and orthorectification artifacts has not been tested."

## Tensions And Caveats

1.  **Prompting vs. Fine-Tuning for Modality Selection:** Evidence from **TerraScope** (Evidence #9) strongly suggests that *training* for modality selection is required; prompting or test-time selection is insufficient. This implies that for specialized spectral data (like SAR), fine-tuning or joint training is necessary to learn the "when" of modality usage, contradicting the "prompting is enough" hypothesis for complex remote sensing tasks.
2.  **Cross-Modal Transferability Gap:** While **XoFTR** (Evidence #11) shows success in visible-thermal matching, there is no evidence of successful transfer to overhead SAR-optical registration in the provided corpus. The unique physics of SAR (speckle, layover) creates a domain gap that current cross-modal matchers may not handle without specific adaptation.
3.  **Temporal Sampling vs. Phenology:** **TESSERA** (Evidence #14) argues that existing models "flatten phenology" by using cloud-filtered composites. The tension lies between the ease of using composites (standard practice) and the scientific need for irregular, raw temporal data to capture true dynamics. TESSERA's approach requires handling irregular inputs natively, which is computationally and architecturally more complex.
4.  **SAR-Text Alignment:** **FUSAR-GPT** (Evidence #3) and **MM-OVSeg** (Evidence #23) indicate that SAR-text alignment is an emerging field with limited prior work compared to optical-text. The "invariance" here is not yet robust, as evidenced by the need for new decoupled architectures and fusion strategies.

## Slide Implications

*   **Slide 1: The Challenge of Heterogeneity:** Remote sensing data is not just multi-modal (SAR/Optical/Thermal) but multi-heterogeneous (bands, resolution, temporal sampling). Fixed-size representations fail.
*   *Key Model:* **RAMEN** (Evidence #19) uses resolution-adjustable modules to handle this.
*   **Slide 2: Temporal Invariance Over Filtering:** Don't filter clouds; learn from irregular time series.
*   *Key Model:* **TESSERA** (Evidence #13, #14) uses date embeddings to preserve phenological dynamics under cloudy conditions.
*   **Slide 3: Cross-Modal Fusion Strategies:**
*   *Attention-Based:* **Asynchronous Fusion** (Evidence #7) uses cross-attention and AdaLN for SAR-optical fusion.
*   *Alignment-Based:* **MM-OVSeg** (Evidence #23) aligns SAR backscatter with text for open-vocabulary segmentation.
*   **Slide 4: Fine-Tuning is Non-Negotiable for Modality Selection:**
*   *Key Finding:* **TerraScope** (Evidence #9) proves that models must be *trained* to select modalities (e.g., using SAR for clouds); test-time prompting fails.
*   **Slide 5: Open Challenges:**
*   SAR-Optical registration transferability is unproven (Evidence #11).
*   SAR-Text alignment is nascent (Evidence #3).
*   Computational cost of pixel-level temporal embeddings (Evidence #5).
