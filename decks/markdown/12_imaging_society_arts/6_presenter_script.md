# Structured Presenter Script

### [SLIDE 1] sl_01_computational-imaging-physical-modeling-an
**SAY:**
> Computational Imaging, Physical Modeling, and Vision for Society. Computational Imaging, Physical Modeling, and Vision for Society Arts: the field frame and its anchor evidence. Leveraging Multispectral Sensors for Color Correction in Mobile Cameras is the source to keep in mind here.

### [SLIDE 2] s-events
**SAY:**
> What this talk draws on. Prepared by Nikolaos Vasiloglou. Leveraging Multispectral Sensors for Color Correction in Mobile Cameras is the source to keep in mind here.

### [SLIDE 3] sl_02_the-old-pipeline-capture-first-correct-lat
**SAY:**
> The old pipeline: capture first, correct later. The old pipeline: capture first, correct later: Two-stage legacy pipeline versus a multispectral-augmented capture path, showing where information is lost or preserved. Leveraging Multispectral Sensors for Color Correction in Mobile Cameras is the source to keep in mind here.

### [SLIDE 4] sl_03_encode-information-in-the-blur-then-invert
**SAY:**
> Encode information in the blur, then invert it. Encode information in the blur, then invert it: Chromatic focal stack encodes wavelength as focus-dependent blur; a physics-based solver inverts it into a per-pixel spectrum. Spectrum from Defocus: Fast Spectral Imaging with a Chromatic Focal Stack is the source to keep in mind here.

### [SLIDE 5] sl_04_metasurfaces-shrinking-the-code-onto-the-c
**SAY:**
> Metasurfaces: shrinking the code onto the chip. Metasurfaces: shrinking the code onto the chip: Hybrid metasurface-plus-lens camera encoding spectrum into a single snapshot, decoded across channels. Metaspectral+: A Compact Broadband Metasurface Camera for Snapshot Hyperspectral+ Imaging is the source to keep in mind here.

### [SLIDE 6] sl_05_optics-as-computation-diffraction-inside-t
**SAY:**
> Optics as computation: diffraction inside the network. Optics as computation: diffraction inside the network: Diffraction physics embedded as a complex-convolution layer inside a network that jointly optimizes the mask and the optical outcome. Optical Diffraction-based Convolution for Semiconductor Lithography is the source to keep in mind here.

### [SLIDE 7] sl_06_why-the-camera-and-the-algorithm-are-now-o
**SAY:**
> Why the camera and the algorithm are now one system. Why the camera and the algorithm are now one system: Maps four co-designed systems by optical complexity versus recoverable information, showing the shared shift to joint sensing-inference design. Spectrum from Defocus: Fast Spectral Imaging with a Chromatic Focal Stack is the source to keep in mind here.

### [SLIDE 8] sl_07_when-the-frame-breaks-event-spike-and-phot
**SAY:**
> When the frame breaks: event, spike, and photon-limited sensors. When the frame breaks: event, spike, and photon-limited sensors: Frame camera versus spike and photon-limited sensing across speed, dynamic range, and photon budget. HFR and HDR Video from Multi-Attenuated Spikes Using a Rapidly Rotating SpokeND Filter is the source to keep in mind here.

### [SLIDE 9] sl_08_diversifying-the-measurement-optical-atten
**SAY:**
> Diversifying the measurement: optical attenuation meets spikes. Diversifying the measurement: optical attenuation meets spikes: Scene light passes through a rotating spoke ND filter into a spike camera, then a reconstruction network outputs HFR HDR video. HFR and HDR Video from Multi-Attenuated Spikes Using a Rapidly Rotating SpokeND Filter is the source to keep in mind here.

### [SLIDE 10] sl_09_why-extreme-sensing-leans-hard-on-reconstr
**SAY:**
> Why extreme sensing leans hard on reconstruction priors. Why extreme sensing leans hard on reconstruction priors: Sparse extreme-sensing measurements plus priors span from measurement-consistent recovery to hallucinated content. Inter-Photon-Limited Videography is the source to keep in mind here.

### [SLIDE 11] sl_10_modeling-the-whole-imaging-chain-including
**SAY:**
> Modeling the whole imaging chain, including the ISP. Modeling the whole imaging chain, including the ISP: Full imaging chain with physical models attached at optics, sensor, and ISP stages feeding reconstruction. PPISP: Physically-Plausible Compensation and Control of Photometric Variations in Radiance Field Reconstruction is the source to keep in mind here.

### [SLIDE 12] sl_11_plausible-pixels-can-hide-invented-structu
**SAY:**
> Plausible pixels can hide invented structure. Plausible pixels can hide invented structure: A two-axis map plotting perceptual plausibility against measurement consistency, showing where generative priors drift into invented structure. Benchmarking Frontier Vision Language Models for Computational Imaging Tasks is the source to keep in mind here.

### [SLIDE 13] sl_12_frontier-vlms-hallucinate-on-low-level-ima
**SAY:**
> Frontier VLMs hallucinate on low-level imaging tasks. Frontier VLMs hallucinate on low-level imaging tasks: Matrix of three inverse-problem tasks against VLM behavior, contrasting semantic plausibility with structural fidelity failures. Benchmarking Frontier Vision Language Models for Computational Imaging Tasks is the source to keep in mind here.

### [SLIDE 14] sl_13_unified-quality-and-restoration-models-blu
**SAY:**
> Unified quality-and-restoration models blur the line. Unified quality-and-restoration models blur the line: Pipeline showing a unified VLM branching into three operation types, with a labeling layer that separates fidelity-preserving from generative outputs. UARE: A Unified Vision-Language Model for Image Quality Assessment, Restoration, and Enhancement is the source to keep in mind here.

### [SLIDE 15] sl_14_localized-reliability-flag-where-the-prior
**SAY:**
> Localized reliability: flag where the prior can't be trusted. Localized reliability: flag where the prior can't be trusted: Reconstruction stack emitting three co-registered outputs: the image, a measurement-consistency map, and a KLIP-style localized distribution-shift map. KLIP: Localized Distribution Shift Detection via KL-Divergence with Diffusion Priors in Inverse Problems is the source to keep in mind here.

### [SLIDE 16] sl_15_differentiable-rendering-turns-images-into
**SAY:**
> Differentiable rendering turns images into physical parameters. Differentiable rendering turns images into physical parameters: Loop from observed image, through a differentiable renderer, to recovered physical parameters, then back to re-rendered image for gradient-based fitting. Recent Advances in Physics-Based Differentiable and Inverse Rendering is the source to keep in mind here.

### [SLIDE 17] sl_16_neural-materials-compress-light-transport
**SAY:**
> Neural materials: compress light transport, keep it editable. Neural materials: compress light transport, keep it editable: Neural material block sitting inside a physically based renderer, feeding compressed appearance into relighting and novel-view outputs. Appearance Understanding and Generation is the source to keep in mind here.

### [SLIDE 18] sl_17_factorizing-generative-control-content-sty
**SAY:**
> Factorizing generative control: content, style, and structure. Factorizing generative control: content, style, and structure: Two generative-control methods mapped against what they factorize and how they make the factor measurable. SplitFlux: Learning to Decouple Content and Style from a Single Image is the source to keep in mind here.

### [SLIDE 19] sl_18_disentangled-priors-extend-from-pixels-to
**SAY:**
> Disentangled priors extend from pixels to motion semantics. Disentangled priors extend from pixels to motion semantics: Spectrum from entangled isotropic latents to hierarchically disentangled semantic priors, with motion generation placed alongside image factorization. Hierarchical Enhancement of Semantic Priors for Disentangled Text-Driven Motion Generation is the source to keep in mind here.

### [SLIDE 20] sl_19_structure-aware-restoration-reversing-phys
**SAY:**
> Structure-aware restoration: reversing physical damage. Structure-aware restoration: reversing physical damage: Damaged artifact flows through physics-guided multistep reversal and dual-dimension geometric rectification, then splits observed evidence from speculative fill. Physics-Guided Multistep Deformation Reversal for Ancient Bamboo Slip Restoration is the source to keep in mind here.

### [SLIDE 21] sl_20_from-reconstructing-the-artifact-to-mediat
**SAY:**
> From reconstructing the artifact to mediating the encounter. From reconstructing the artifact to mediating the encounter: Two mediation modes compared on visitor outcomes, showing conversational inquiry raising engagement, emotion, and reflection over explanatory narration. The 3rd AI for Visual Arts Workshop and Challenges is the source to keep in mind here.

### [SLIDE 22] sl_21_the-mediation-risk-whose-attention-whose-r
**SAY:**
> The mediation risk: whose attention, whose reading? The mediation risk: whose attention, whose reading?: Axes of restoration authority vs. mediation steering, mapping where AI adds value against where it can overwrite uncertainty or bias interpretation. Physics-Guided Multistep Deformation Reversal for Ancient Bamboo Slip Restoration is the source to keep in mind here.

### [SLIDE 23] sl_22_shared-lesson-spatial-fidelity-and-diverse
**SAY:**
> Shared lesson: spatial fidelity and diverse semantics. Shared lesson: spatial fidelity and diverse semantics: Two pathology systems shown as reusable reliability patterns: spatially anchored cross-stain alignment and semantics-enhanced few-shot classification, mapped on. SAR2Net: Learning Spatially Anchored Representations for Retrieval-Guided Cross-Stain Alignment is the source to keep in mind here.

### [SLIDE 24] sl_23_watermarks-must-survive-the-paraphrase-not
**SAY:**
> Watermarks must survive the paraphrase, not just the pixel. Watermarks must survive the paraphrase, not just the pixel: Pipeline showing a watermarked image surviving or failing a visual paraphrase attack, contrasting fragile marks with PECCAVI's distortion-free design. PECCVAI: Overcoming the Brittleness of AI Image Watermarking Under Visual Paraphrasing Attacks is the source to keep in mind here.

### [SLIDE 25] sl_24_unlearning-must-forget-associations-not-ju
**SAY:**
> Unlearning must forget associations, not just examples. Unlearning must forget associations, not just examples: Contrast between example-level deletion and association-level unlearning in a CLIP-style encoder, showing where sensitive links persist. SALMUBench: A Benchmark for Sensitive Association-Level Multimodal Unlearning is the source to keep in mind here.

### [SLIDE 26] sl_25_computational-imaging-as-epistemic-infrast
**SAY:**
> Computational imaging as epistemic infrastructure. Computational imaging as epistemic infrastructure: Two-axis map placing provenance robustness and unlearning completeness as the joint requirements for trustworthy imaging infrastructure. PECCVAI: Overcoming the Brittleness of AI Image Watermarking Under Visual Paraphrasing Attacks is the source to keep in mind here.

### [SLIDE 27] s-resources
**SAY:**
> Sources & further reading. Prepared by Nikolaos Vasiloglou.
