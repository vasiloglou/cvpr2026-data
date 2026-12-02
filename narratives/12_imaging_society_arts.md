# Computational Imaging, Physical Modeling, and Vision for Society & Arts
Status: deep-narrative-v1

## Executive Summary

Computational imaging is moving from a sequential pipeline—fixed optics, followed by generic reconstruction—toward **jointly designed sensing and inference systems**. Across the source pack, optical coding, multispectral sensors, metasurfaces, coded apertures, event and spike cameras, SPAD measurements, differentiable renderers, and learned priors are treated as components of one optimization problem. Systems such as *Spectrum from Defocus*, *Metaspectral+*, *Coded-E2LF*, *gQIR*, and the rapidly rotating SpokeND-filter camera do not merely improve images captured by conventional hardware; they alter what is measured so that otherwise inaccessible spectral, temporal, polarization, or dynamic-range information can be computationally recovered.

The corresponding change in modeling is a move away from unconstrained black-box restoration toward **physics-grounded learning**. Explicit image-formation models, spatial anchors, material parameters, exposure priors, and differentiable light transport increasingly serve as constraints on neural reconstruction. At the same time, diffusion and vision-language priors are entering inverse problems because they encode powerful natural-image statistics. The field’s central technical tension is therefore no longer “physics or learning,” but how to combine physical identifiability with learned expressiveness. The workshop evidence on frontier vision-language models is cautionary: visually plausible outputs can contain structural hallucinations in lensless reconstruction, compressive sensing, and aberration correction. For scientific, medical, and heritage applications, plausibility without measurement consistency is failure.

Physical modeling is also expanding beyond camera correction into object and scene understanding. *M-PhyGs* seeks material properties and novel dynamics from video; *NeAR* couples a neural asset representation to its renderer; *VideoMatGen* uses joint generative modeling to create part-specific physically based rendering materials. These projects indicate a broader convergence between vision, graphics, and simulation: reconstruction is becoming the recovery of a manipulable, relightable, and physically meaningful asset rather than a single corrected image.

Finally, “vision for society and arts” is becoming more interventionist. Cultural-heritage systems now attempt deformation reversal, character restoration, document rectification, and cross-archive discovery, while museum-facing AI mediates interpretation rather than only cataloging objects. This expands the field’s value, but also its obligations. Restoration systems can silently invent historically unsupported detail; conversational systems can direct visitor attention through object-salience and verbosity biases; privacy-sensitive multimodal associations may persist even when individual examples are removed. The important shift is thus not only technical. Computational imaging is becoming an epistemic infrastructure—one that determines what can be seen, reconstructed, searched, remembered, and trusted.

## Key Findings

- **Hardware and reconstruction are being optimized as a coupled system.** *Spectrum from Defocus: Fast Spectral Imaging with Chromatic Focal Stack* reconstructs spectra from chromatic focal stacks using simple optics and a physics-based algorithm. The reconciled deep-dive evidence reports performance competitive with or better than systems using as many as 20 optical elements, though that quantitative comparison should be checked against the primary paper before external publication.

- **Compact spectral sensing is moving toward consumer form factors.** *Metaspectral+* combines two-layer metasurfaces with conventional lenses to distribute spectral modulation across multiple channels, while *Leveraging Multispectral Sensors for Color Correction in Mobile Cameras* uses compact snapshot multispectral sensing for end-to-end mobile-camera color correction.

- **Neuromorphic and photon-limited systems are broadening the capture envelope.** *gQIR: Generative Quanta Image Reconstruction* adapts a large latent diffusion prior to sparse, noisy SPAD detections; *Coded-E2LF* reconstructs 4-D light fields from event data and a coded aperture; and *HFR and HDR Video from Multi-Attenuated Spikes Using a Rapidly Rotating SpokeND Filter* couples optical attenuation with spike sensing for high-frame-rate, high-dynamic-range video.

- **Physical constraints are increasingly used to control learned reconstruction.** *Physical Exposure-Prior and Gradual-Patch Network for Burst HDR Reconstruction*, *Guided Lensless Polarization Imaging*, and the NTIRE blind computational aberration correction challenge all address inverse problems in which unknown noise, alignment, polarization mixing, or spatially varying point-spread functions make generic enhancement insufficient.

- **Generative priors improve reconstruction capacity but create a verification problem.** The workshop talk *Benchmarking Frontier Vision Language Models for Computational Imaging Tasks* reports structural hallucinations on lensless, compressive, and aberration-correction tasks. *KLIP* addresses a related safety problem by localizing distribution shifts through KL divergence with diffusion priors.

- **Inverse rendering is becoming asset recovery.** *NeAR: Coupled Neural Asset-Renderer Stack* integrates a neural asset with a neural renderer for reconstruction, relighting, and novel views. *M-PhyGs: Multi-Material Object Dynamics from Video* targets material properties including Young’s modulus and density, while *VideoMatGen* generates part-specific PBR materials that can be used directly in content-creation and simulation workflows.

- **Cultural-heritage restoration is shifting from cosmetic enhancement to structure-aware reversal.** *Physics-Guided Multistep Deformation Reversal for Ancient Bamboo Slip Restoration* explicitly models the reversal of severe physical deformation. *LWTformer* combines learnable wavelet processing with a Transformer for ancient Chinese character images affected by erosion, fractures, abrasion, and noise.

- **Geometric rectification remains essential even in the foundation-model era.** *D2Dewarp* uses dual-dimension geometric representation learning rather than relying on only one family of text-line cues. *SAR2Net* learns spatially anchored representations for retrieval-guided cross-stain alignment of fragmented, extremely large whole-slide images.

- **AI mediation changes how audiences encounter art.** *Conversational Inquiry vs. Explanatory Narration: How AI Mediation Shapes Viewer Engagement with Art* and its associated workshop presentation report a shift from passive listening toward exploratory observation and reflection. The reconciled evidence also identifies object-salience and verbosity biases as design risks.

- **Creative control is becoming more factorized and evaluable.** *SplitFlux* separates content and style from a single image through constrained adaptation of Flux components; *TextPecker* rewards structural anomaly reduction in visual text rendering; and *PhotoFramer* provides multimodal composition guidance for common photographic errors such as tilted horizons.

- **Social deployment requires association-level governance, not only sample deletion.** *SALMUBench* evaluates sensitive association-level multimodal unlearning in CLIP-like contrastive encoders. This is a more demanding target than removing individual records because it asks whether a learned visual-textual relationship has actually been forgotten.

- **Evaluation is lagging behind model capability.** The source reconciliation finds that PSNR and SSIM increasingly diverge from human judgments for generative restoration. Yet no single replacement has become standard, and perceptual metrics alone do not establish physical or historical correctness.

## Detailed Analysis

### Co-Designed Optics Are Replacing the “Capture First, Correct Later” Pipeline

The strongest computational-imaging work in the source pack changes the forward measurement process rather than treating the camera as immutable. *Spectrum from Defocus* uses chromatic focal behavior to encode wavelength-dependent information into a focal stack. Its reconstruction algorithm then inverts that optical encoding to recover a spectrum. This is materially different from estimating spectral content from an ordinary RGB image: the optics create measurements whose blur varies with wavelength, supplying information that RGB sensing would otherwise discard. The associated conference talk emphasizes material identification beyond RGB, positioning spectral recovery as a sensing capability rather than a colorization task.

*Metaspectral+* advances the same idea through a different optical design. The talk describes a compact broadband camera built from two-layer metasurfaces and conventional lenses, with modulation decomposed across multiple optical channels. This hybrid design is significant because it avoids treating metasurfaces as standalone replacements for all conventional optics. Instead, specialized nanophotonic modulation is assigned to the portion of the imaging problem where it adds information, while conventional lenses retain broadband focusing and practical integration functions. The source does not provide complete resolution, spectral-band, throughput, or calibration results, so the system’s production readiness cannot be judged from this pack alone.

The mobile-camera paper *Leveraging Multispectral Sensors for Color Correction in Mobile Cameras* brings spectral sensing into a more immediately deployable context. Compact snapshot multispectral sensors provide information about scene reflectance and illumination that is unavailable from RGB values alone. An end-to-end correction system can therefore address ambiguities that conventional color constancy must infer indirectly. Its likely product value lies not only in more attractive color, but in increased consistency across illuminants and camera modules. The unresolved systems question is whether the improvement justifies additional sensor area, calibration effort, synchronization, and power.

The field-level implication is a shift from “optics first” to **differentiable acquisition**. Optical design is increasingly judged by the recoverability of task-relevant information after computation, not solely by the quality of the raw image. The reconciled deep dives reinforce this with MetaTele, for which a telephoto ratio of 0.44 is reported against an approximately 0.5 conventional refractive limit, and Lumosaic, an active hyperspectral-video example. Because their full primary-paper records are not present in the supplied chunks, those numerical claims should be retained as follow-up leads rather than treated as fully verified headline results.

### Extreme Sensing Couples New Measurements to Strong Priors

Event, spike, and single-photon sensing address regimes in which conventional frame cameras fail: very high temporal rates, extreme dynamic range, and severe photon scarcity. Their advantage comes with a cost. The raw data are indirect, sparse, asynchronous, or binary, so reconstruction is more underdetermined and more dependent on an accurate sensor model.

*HFR and HDR Video from Multi-Attenuated Spikes Using a Rapidly Rotating SpokeND Filter* is a direct hardware-software response. A rotating neutral-density pattern creates differently attenuated observations, while a spike camera supplies high-temporal-resolution measurements. Reconstruction combines these measurements into high-frame-rate HDR video. The method attacks a physical limitation—the inability of a conventional exposure to simultaneously preserve rapid motion and wide radiance variation—by diversifying exposure optically rather than relying only on post hoc tone mapping.

*Coded-E2LF: Coded Aperture Light Field Imaging from Events* similarly uses a coded aperture to make event measurements informative about a 4-D light field. Events provide temporal changes rather than ordinary intensity frames; the aperture supplies additional angular coding. The method therefore depends on both the coding model and the event-generation model. It is representative of a broader trend: neuromorphic sensors rarely solve an imaging problem alone. Their value appears when a deliberate optical code makes the inverse problem sufficiently identifiable.

*gQIR* takes a more prior-heavy route. It adapts a large text-to-image latent diffusion model to reconstruct images from sparse and noisy photon detections produced by SPAD sensors. This can supply powerful image statistics in photon-starved settings, but it also creates the report’s sharpest fidelity concern. When measurements are weak, a generative prior has greater freedom to produce likely content that was not physically observed. The appropriate benchmark must therefore test more than perceptual quality: it should measure photon-level consistency, recovery of small or rare structures, calibration under changing flux, and the behavior of the method when the scene lies outside the prior’s training distribution.

The selected talk on photon-limited video reconstruction and the deep-dive references to quanta, event, and spike methods confirm that extreme sensing is becoming a coherent subfield rather than a set of isolated sensor demonstrations. Its success criterion should be framed as **recoverable information per photon, event, or unit of latency**, not simply image aesthetics. That framing also argues for shared raw-data benchmarks with calibrated forward models, because rendered outputs alone conceal whether gains came from measurement recovery or semantic synthesis.

### Physics-Grounded Inverse Problems Need Local Reliability, Not Only Global Image Quality

Several works use physical or geometric structure to reduce ambiguity in inverse problems. *Guided Lensless Polarization Imaging* combines a lensless polarization measurement with RGB structural guidance through a Transformer-based fusion network. The RGB image supplies edges and spatial organization that the indirect polarization channel may not preserve cleanly. The central methodological risk is guidance leakage: structural detail from RGB can improve apparent sharpness while potentially imprinting boundaries unsupported by the polarization measurement. Evaluation should therefore separate reconstruction of shared structure from recovery of genuinely polarization-specific information.

*Physical Exposure-Prior and Gradual-Patch Network for Burst HDR Reconstruction* targets another mixed physical-statistical problem. Burst HDR reconstruction must handle exposure differences, noise, motion, and alignment. Encoding exposure relationships as a prior gives the network information about how observations should transform under changing integration levels, while gradual patch processing addresses large images and local misalignment. The method’s broader significance is that physical metadata—exposure, sensor response, noise characteristics—becomes part of the model rather than an incidental preprocessing variable.

Blind aberration correction is a harder test because the degradation itself is unknown. The NTIRE 2026 challenge focuses on recovering high-fidelity images with unknown lens aberrations and spatially varying point-spread functions. This is a better proxy for practical deployment than correction under a single calibrated kernel. The topic reconciliation reports that the broader NTIRE program is also emphasizing efficiency and real-world degradations, including a reported operating point of 5 million parameters and 100G FLOPs for high-fidelity RAW restoration. That efficiency claim should be validated against the challenge paper and track definitions before use in a public comparison.

*KLIP: Localized Distribution Shift Detection via KL-Divergence with Diffusion Priors in Inverse Problems* addresses a complementary issue: identifying where a learned prior is unreliable. Global out-of-distribution scores are insufficient for computational imaging because only a small part of a reconstruction may violate the prior. A localized detector can, in principle, flag regions where the diffusion prior and the inferred solution disagree. This suggests a productive architecture for safety-critical reconstruction: produce an image, a measurement-consistency map, and a spatial uncertainty or distribution-shift map together.

The field-level conclusion is that inverse-problem evaluation needs to become local and causal. A single PSNR, SSIM, or perceptual score cannot reveal whether a tumor boundary, inscription stroke, spectral peak, or document contour was invented. Benchmarks should include region-level physical residuals and tests that deliberately place rare structures where a learned prior is likely to erase or normalize them.

### Differentiable Rendering Is Turning Images into Editable Physical Assets

The inverse-rendering work in the pack aims to recover scene representations that can support relighting, novel views, simulation, and editing. *NeAR: Coupled Neural Asset-Renderer Stack* explicitly couples a neural asset representation with a neural renderer. This avoids a common mismatch in which geometry and materials are optimized under one rendering model but consumed by another. Its figure reports PSNR gains across forward rendering, reconstruction, relighting, and novel-view settings, including annotations of +4.4 dB, +1.23 dB, +0.48 dB, and +0.68 dB. The excerpt does not preserve enough table or baseline context to assign each number reliably, so those values should not be repeated as comparative claims without checking the PDF.

*M-PhyGs: Multi-Material Object Dynamics from Video* extends reconstruction into physical system identification. The method uses multi-material physical Gaussians to recover properties including Young’s modulus and density and to produce novel object dynamics. This is more ambitious than dynamic view synthesis: a representation that reproduces observed motion may still have incorrect material parameters and fail under a new force. The decisive benchmarks are therefore interventions—new loads, contact conditions, or boundary constraints—not only held-out camera views.

*VideoMatGen: PBR Materials through Joint Generative Modeling* attacks the forward content-creation side. Given 3-D models and text prompts, a fine-tuned video diffusion model generates distinct physically based rendering materials for individual parts. Joint generation is important because PBR channels must remain mutually consistent: albedo, roughness, normals, and other properties cannot be sampled independently without producing implausible light transport. The paper’s demonstration in a virtual factory also connects artistic content generation to physical-AI simulation, where material diversity can improve domain randomization. The open question is whether generated parameters remain physically meaningful or merely render plausibly under the tested lights.

The associated talks on physics-based differentiable rendering and neural materials place these papers in a larger transition. Rendering is no longer only a graphics endpoint; it is a differentiable explanatory model through which physical parameters can be inferred. Conversely, neural material representations compress or approximate light transport for downstream synthesis. The productive middle ground retains physically interpretable controls while using neural components for residual effects, compression, and computational efficiency.

### Generative Priors Require Measurement-Aware Guardrails

Generative models now appear throughout reconstruction, restoration, style control, text rendering, and material synthesis. Their attraction is clear: they provide rich priors where the observations are incomplete. Their danger is equally clear: the same capacity can conceal errors behind perceptually convincing texture.

The workshop talk *Benchmarking Frontier Vision Language Models for Computational Imaging Tasks* directly tests this issue on lensless reconstruction, compressive sensing, and aberration correction. Its key result is qualitative but consequential: frontier models exhibit structural hallucinations rather than merely benign texture errors. This distinguishes low-level inverse problems from ordinary image editing. A model may understand what an object usually looks like while failing to recover the particular object that generated the measurement.

*UARE: A Unified Vision-Language Model for Image Quality Assessment, Restoration, and Enhancement* represents the opposite pressure: users and developers want one model that can compare image quality, explain defects, and perform restoration or enhancement. Such unification can make restoration more interactive and semantically controllable. It also risks conflating descriptive judgment with faithful inversion. A model trained to prefer clarity and sharpness may over-enhance an image whose blur or low contrast carries physical information. UARE-type systems should therefore expose whether an operation is measurement-preserving restoration, subjective enhancement, or generative editing.

In creative generation, more explicit factorization provides useful control. *SplitFlux* learns to decouple content and style from a single image by adapting single-stream Flux blocks; the reconciliation describes rank-constrained LoRA as the mechanism supporting separation. *TextPecker* introduces structural anomaly quantification as a reward for visual text rendering, targeting one of the most persistent diffusion-model failures: locally plausible but structurally invalid characters. These methods share a useful design principle—convert an ill-defined aesthetic objective into constrained factors or measurable structural errors.

Evaluation remains unresolved. The reconciliation reports a growing disconnect between PSNR/SSIM and human preference, with RQI and LPIPS-weighted measures discussed in the deep dives. Yet perceptual agreement is not equivalent to factual correctness. A robust evaluation stack needs at least three layers: signal fidelity to the observation, perceptual quality, and task-specific validity such as OCR accuracy, spectral error, material consistency, or conservation-law residuals. For heritage and scientific use, uncertainty and provenance should be evaluated as first-class outputs rather than optional metadata.

### Heritage Restoration Is Becoming a Physical and Epistemic Task

Cultural-heritage vision has historically emphasized digitization and recognition. The papers in this pack move toward active recovery of damaged or deformed artifacts. *Physics-Guided Multistep Deformation Reversal for Ancient Bamboo Slip Restoration* is especially representative. Excavated bamboo slips can undergo severe, spatially varying physical deformation; a one-shot image warp is unlikely to capture the underlying reversal. A multistep process guided by deformation physics is better aligned with how such objects changed over time and can constrain implausible rectifications.

*LWTformer: A Detail-Aware, Learnable Wavelet-Transformer for Ancient Chinese Character Image Restoration* addresses a different degradation family: erosion, abrasion, fractures, and noise. Wavelet processing separates information across spatial-frequency scales, while the Transformer supplies longer-range context. That combination is appropriate for inscriptions, where local stroke recovery must remain consistent with a larger character structure. It is also risky: language-level regularity can encourage the model to complete a damaged symbol as the most probable known character. Benchmarks should distinguish recovery of observed traces from conjectural completion and should preserve alternative readings where the evidence is ambiguous.

*D2Dewarp* treats document deformation through dual-dimension geometric representation learning. Existing systems often focus on one set of text-line cues; modeling geometry across both image dimensions is intended to improve rectification for documents in the wild. The method should be evaluated not only by visual flatness, but by line topology, character-shape preservation, and downstream OCR. Over-regularization can make a page appear planar while subtly changing glyph geometry.

The wider source reconciliation also points to fragment reconstruction, agent-driven restoration, and bias in heritage documentation infrastructures. This broadens the problem from “Can the model reconstruct the artifact?” to “Whose ontology determines what counts as a correct reconstruction?” Algorithmic debiasing alone cannot repair an archive whose categories, descriptions, or acquisition history systematically exclude certain cultures. Heritage systems need provenance that separates sensor evidence, algorithmic transformation, expert intervention, and speculative completion. Without that separation, restoration can overwrite uncertainty with visual authority.

### Vision for Arts and Society Is Moving from Recognition to Mediation

The museum study *Conversational Inquiry vs. Explanatory Narration: How AI Mediation Shapes Viewer Engagement with Art* compares inquiry-driven conversational mediation with traditional explanatory or audio-guide-style narration. The associated workshop talk reports greater engagement, emotional response, and reflection when visitors can converse with the system. The key change is behavioral: the AI does not simply deliver information but prompts exploratory observation.

That benefit introduces a new form of model influence. A conversational guide selects what to mention, which visual details to foreground, and when to supply an interpretation. The reconciled evidence identifies object-salience bias—for example, directing attention toward conspicuous scene objects rather than the artwork’s more meaningful features—and verbosity as practical limitations. Evaluation should therefore measure not only satisfaction and time-on-task, but diversity of observation, retention, interpretive independence, and whether the system systematically privileges particular objects or readings.

*PhotoFramer: Multi-modal Image Composition Instruction* offers a related but creator-facing form of mediation. Modern cameras already solve many exposure and noise problems, yet casual users still produce weak compositions. PhotoFramer addresses errors such as tilted horizons through multimodal composition instruction, shifting computational photography from automatic enhancement toward education and guidance. An important product distinction is whether the system silently edits an image or explains how the photographer could recapture it. The latter preserves authorial agency and can build transferable skill.

Creative-generation papers such as *SplitFlux*, *TextPecker*, and *Hierarchical Enhancement of Semantic Priors for Disentangled Text-Driven Motion Generation* likewise seek controllability rather than unconstrained synthesis. This supports a broader interpretation of AI for the arts: the most valuable systems may be those that expose meaningful creative factors—content, style, motion semantics, typography, composition—without collapsing the artist’s decisions into a single prompt.

### Socially Sensitive Vision Needs Semantic, Spatial, and Institutional Reliability

The same technical concerns recur in medicine, privacy, and open-world recognition. *MUSE: Harnessing Precise and Diverse Semantics for Few-Shot Whole Slide Image Classification* addresses the extreme scale and limited labels of computational pathology through stochastic multi-view semantic enhancement derived from language-model knowledge and attention-guided multiple-instance learning. This can improve few-shot learning by supplying diverse descriptions of a class, but language-generated semantics may encode medically irrelevant or unsupported associations. Clinical evaluation must separate gains from valid morphology from gains caused by dataset-specific language shortcuts.

*SAR2Net* solves a complementary pathology problem: aligning whole-slide images across stains. Retrieval-guided matching and spatially anchored representations are designed for extremely large, fragmented tissues and nonlinear deformation. This is not merely a registration convenience; cross-stain alignment determines whether morphology and molecular evidence are associated with the correct region. Benchmarks should emphasize local correspondence in diagnostically important structures rather than only global overlap.

*SALMUBench* reframes privacy for multimodal models. In a contrastively trained encoder, sensitive information may persist as an association between visual and textual concepts even after individual examples are removed. The benchmark therefore targets association-level unlearning. A successful method must forget the prohibited relationship while retaining unrelated capabilities, and it must resist trivial prompt reformulations. This is directly relevant to medical archives, personal-image search, and cultural collections containing restricted or sovereign material.

The paper *Mind the Way You Select Negative Texts: Pursuing the Distance Consistency in OOD Detection with VLMs* provides a more positive view of foundation models than the computational-imaging benchmark. Its InterNeg approach uses negative-text selection and inter-modal distance consistency to improve OOD detection. The contrast is instructive: vision-language models can be effective when the task is aligned with their semantic embedding geometry, but unreliable when asked to solve precise low-level inversion. Foundation-model capability should therefore be assessed by task structure, not treated as a single scalar property.

## Slide Brief

1. **From optics-first to differentiable acquisition**
- Metasurfaces, chromatic focal stacks, coded apertures, multispectral sensors.
- Core message: the camera and reconstruction network are becoming one designed system.
- Visual anchors: *Metaspectral+*, *Spectrum from Defocus*, mobile multispectral color correction.

2. **Extreme sensing expands what can be observed—but increases dependence on priors**
- SPADs, spike cameras, and event cameras enable photon-limited, high-speed, HDR, and light-field imaging.
- Core tension: stronger priors improve recovery while increasing hallucination risk.
- Examples: *gQIR*, SpokeND spike imaging, *Coded-E2LF*.

3. **Physics is the guardrail for generative inverse problems**
- Exposure priors, differentiable rendering, material parameters, spatial anchors.
- Contrast visually plausible restoration with measurement-consistent reconstruction.
- Include the VLM structural-hallucination finding as the cautionary point.

4. **Restoration is becoming active reconstruction**
- Bamboo-slip deformation reversal, ancient-character restoration, document dewarping.
- Emphasize explicit separation of observed evidence from speculative completion.
- Product implication: provenance and uncertainty must ship with the restored artifact.

5. **AI now mediates art, memory, and access**
- Conversational museum AI can deepen observation but also steer attention.
- Association-level unlearning and archive governance become central.
- Closing message: these systems do not merely represent culture; they shape what is seen and remembered.

## References And Sources

### Core research records

- Research ID: `cvpr2026-live-production:12_imaging_society_arts:603d485932ef`
- Query plan: `analysis/provenance/query_plans/12_imaging_society_arts.json`
- Topic reconciliation:
- `analysis/topic_reconciliations/12_imaging_society_arts.json`
- `analysis/topic_reconciliations/12_imaging_society_arts.md`
- Paper summary: `analysis/exhaustive_summaries/12_imaging_society_arts__papers.md`
- Transcript summary: `analysis/exhaustive_summaries/12_imaging_society_arts__transcripts.md`
- Reference ledger: `analysis/topic_reference_ledgers/12_imaging_society_arts.json`
- Full-read topic extraction: `storage/extractions/cvpr2026-live-production/llm-full-read/by-topic/12_imaging_society_arts.json`
- Full-read receipt: `storage/workflow-runs/cvpr2026-live-production/14A-llm-full-read-extraction-receipt.json`

### Computational imaging and physical modeling

- **Leveraging Multispectral Sensors for Color Correction in Mobile Cameras**
Extraction ID: `paper:062f15ab2718f603c3b9d06cb97560fe077cd0b04e6a20a1f2d7a82d6fb6eafd`
Source: `storage/download-corpus/artifacts/paper_pdf/062f15ab2718f603c3b9d06cb97560fe077cd0b04e6a20a1f2d7a82d6fb6eafd.pdf`

- **Spectrum from Defocus: Fast Spectral Imaging with Chromatic Focal Stack**
Paper ID: `paper:98e34d0b1c24c22bf78aa2d69e704052aa629fc2a5b7e04031d2f56902e3ec70`
Source: `storage/corpus/paper-text/cvpr2026-main-paper-98e34d0b1c24c22bf78aa2d69e704052aa629fc2a5b7e04031d2f56902e3ec70-d4461aa4abfc.txt`

- **HFR and HDR Video from Multi-Attenuated Spikes Using a Rapidly Rotating SpokeND Filter**
Paper ID: `paper:296a1b1d7f266423a479078f3441f18c01a5cdf36e1a38abaf7a12084efef42c`
Source: `storage/corpus/paper-text/cvpr2026-main-paper-296a1b1d7f266423a479078f3441f18c01a5cdf36e1a38abaf7a12084efef42c-9872b42ffee9.txt`

- **gQIR: Generative Quanta Image Reconstruction**
Paper ID: `paper:d24c33d9aa4884ae046c9ea9722bd9c1b69f91218149189e56d44098e0f47599`
Source: `storage/corpus/paper-text/cvpr2026-main-paper-d24c33d9aa4884ae046c9ea9722bd9c1b69f91218149189e56d44098e0f47599-f9a4562d3a68.txt`

- **Coded-E2LF: Coded Aperture Light Field Imaging from Events**
Extraction ID: `paper:6c1bb432728fb094ba1c39dffb3f7d03a5411005e099fcaaf4a8bc5f0a910fc6`
Source: `storage/corpus/paper-text/cvpr2026-main-paper-6c1bb432728fb094ba1c39dffb3f7d03a5411005e099fcaaf4a8bc5f0a910fc6-c6478b7242fb.txt`

- **Guided Lensless Polarization Imaging**
Paper ID: `proceedings_paper:cvf_findings:cvf_f372f92320f6db9f19cc`
Source: `storage/papers/proceedings/cvf_findings/text/proceedings-cvf_findings-cvf_f372f92320f6db9f19cc-a1f44e04325f.txt`

- **Learning Latent Transmission and Glare Maps for Lens Veiling Glare Removal**
Extraction ID: `paper:27b432422a7733ef65695bb1b99d8f2fd38f42e5a733673d1b42794f0c70421e`
Source: `storage/corpus/paper-text/cvpr2026-main-paper-27b432422a7733ef65695bb1b99d8f2fd38f42e5a733673d1b42794f0c70421e-2202586ebf60.txt`

- **KLIP: Localized Distribution Shift Detection via KL-Divergence with Diffusion Priors in Inverse Problems**
Extraction ID: `paper:6e08f85a27c145e66a4e0a16f5850015d499144c8223ed97deec33e0809ec517`
Source: `storage/download-corpus/artifacts/paper_pdf/6e08f85a27c145e66a4e0a16f5850015d499144c8223ed97deec33e0809ec517.pdf`

- **NeAR: Coupled Neural Asset-Renderer Stack**
Extraction ID: `paper:6db8fe39be75fcac2858e6a5261beaeafaff5fec10fe5a4d625250c6644ec5d9`
Source: `storage/download-corpus/artifacts/paper_pdf/6db8fe39be75fcac2858e6a5261beaeafaff5fec10fe5a4d625250c6644ec5d9.pdf`

- **M-PhyGs: Multi-Material Object Dynamics from Video**
Extraction ID: `proceedings_paper:cvf_findings:cvf_f71bc10ec916935cfea0`
Source: `storage/papers/proceedings/cvf_findings/cvf_f71bc10ec916935cfea0.pdf`
Project: `https://vision.ist.i.kyoto-u.ac.jp/research/m-phygs/`

- **VideoMatGen: PBR Materials through Joint Generative Modeling**
Extraction ID: `proceedings_paper:cvf_findings:cvf_10d3d039b9f98ad103c4`
Source: `storage/papers/proceedings/cvf_findings/cvf_10d3d039b9f98ad103c4.pdf`

### Restoration, heritage, and creative systems

- **Physics-Guided Multistep Deformation Reversal for Ancient Bamboo Slip Restoration**
Extraction ID: `paper:4c42d872cc08f959b0d8fadc526f52e8b7375f1d2488c8dc90285232020809d1`
Source: `storage/download-corpus/artifacts/paper_pdf/4c42d872cc08f959b0d8fadc526f52e8b7375f1d2488c8dc90285232020809d1.pdf`

- **LWTformer: A Detail-Aware, Learnable Wavelet-Transformer for Ancient Chinese Character Image Restoration**
Extraction ID: `proceedings_paper:cvf_findings:cvf_0cb0a7fdf685673c6155`
Source: `storage/papers/proceedings/cvf_findings/cvf_0cb0a7fdf685673c6155.pdf`

- **D2Dewarp: Dual Dimensions Geometric Representation Learning Based Document Image Dewarping**
Extraction ID: `paper:5eea2b962c686364d6e913de80dff51fc91ae6af5fb9d710db74b8d268497b26`
Source: `storage/download-corpus/artifacts/paper_pdf/5eea2b962c686364d6e913de80dff51fc91ae6af5fb9d710db74b8d268497b26.pdf`

- **SplitFlux: Learning to Decouple Content and Style from a Single Image**
Extraction ID: `paper:12ff465af2dc4ae0b8b1e083a4a8439aa7d6f042b34fbc05af845202d42dd503`
Source: `storage/download-corpus/artifacts/paper_pdf/12ff465af2dc4ae0b8b1e083a4a8439aa7d6f042b34fbc05af845202d42dd503.pdf`

- **TextPecker: Rewarding Structural Anomaly Quantification for Enhancing Visual Text Rendering**
Extraction ID: `paper:74826aaa2c5d92c7f63478bba721ec07e5934a8c2428418ccaea4baf36916b22`
Source: `storage/download-corpus/artifacts/paper_pdf/74826aaa2c5d92c7f63478bba721ec07e5934a8c2428418ccaea4baf36916b22.pdf`
Project: `https://github.com/CIawevy/TextPecker`

- **PhotoFramer: Multi-modal Image Composition Instruction**
Extraction ID: `paper:c8729545987f0caf12997ba7262e6964a2a72f2ee7979160e34feccbea026a6d`
Source: `storage/download-corpus/artifacts/paper_pdf/c8729545987f0caf12997ba7262e6964a2a72f2ee7979160e34feccbea026a6d.pdf`

- **Conversational Inquiry vs. Explanatory Narration: How AI Mediation Shapes Viewer Engagement with Art**
Paper ID: `workshop_paper:openaccess.thecvf.com/CVPR2026_workshops/AI4VA:cvf_934c9edc09725dcddf16`
Source: `storage/workshops/papers/openaccess-thecvf-com_cvpr2026_workshops_ai4va/text/cvpr2026-workshop-openaccess-thecvf-com_cvpr2026_workshops_ai4va-cvf_934c9edc09725dcddf16-1e47ba8ffdbe.txt`

### Medical, reliability, and governance references

- **MUSE: Harnessing Precise and Diverse Semantics for Few-Shot Whole Slide Image Classification**
Extraction ID: `paper:79ee73621776ca543547bf687ad2b59a70dd265e3dfe59d3c4da5d3eb7de9132`
Source: `storage/download-corpus/artifacts/paper_pdf/79ee73621776ca543547bf687ad2b59a70dd265e3dfe59d3c4da5d3eb7de9132.pdf`

- **SAR2Net: Learning Spatially Anchored Representations for Retrieval-Guided Cross-Stain Alignment**
Extraction ID: `paper:717881f54abb7bb73d2d9e0a9791e27799320c06dbecaace60da5536b016f04f`
Source: `storage/download-corpus/artifacts/paper_pdf/717881f54abb7bb73d2d9e0a9791e27799320c06dbecaace60da5536b016f04f.pdf`

- **SALMUBench: A Benchmark for Sensitive Association-Level Multimodal Unlearning**
Extraction ID: `paper:5f85fbb91637a1f02fa64a0b140b9f6a51e7275657fd34b732eb5cc28f0a4b56`
Source: `storage/download-corpus/artifacts/paper_pdf/5f85fbb91637a1f02fa64a0b140b9f6a51e7275657fd34b732eb5cc28f0a4b56.pdf`
Project: `http://cvc-mmu.github.io/salmubench`

- **Mind the Way You Select Negative Texts: Pursuing the Distance Consistency in OOD Detection with VLMs**
Extraction ID: `paper:aaef09c6d7c3c295a5407e9cfb0d9ab04b1ee7481b12f5b9ffab11677f982a7a`
Source: `storage/download-corpus/artifacts/paper_pdf/aaef09c6d7c3c295a5407e9cfb0d9ab04b1ee7481b12f5b9ffab11677f982a7a.pdf`

### Principal talk and transcript records

- **Metaspectral+: A Compact Broadband Metasurface Camera for Snapshot Hyperspectral+ Imaging**
Unit ID: `event_media_caption:yt-organizer-channels-20260917-caption:Uuy9arZwWaM:segment:00013`
Source: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/Uuy9arZwWaM.json`

- **Benchmarking Frontier Vision Language Models for Computational Imaging Tasks**
Unit ID: `event_media_caption:r7-caption-recovery:DJ5zUeSHqB0:segment:00059`
Source: `storage/transcription-ocr/cvpr2026/r7-caption-recovery/captions/DJ5zUeSHqB0.en.vtt`

- **Recent Advances in Physics-Based Differentiable and Inverse Rendering**
Unit ID: `event_media_caption:yt-organizer-channels-20260917-caption:QsUUquWD9eY:segment:00061`
Source: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/QsUUquWD9eY.json`

- **Spectrum from Defocus: Fast Spectral Imaging with a Chromatic Focal Stack**
Unit ID: `event_media_caption:yt-organizer-channels-20260917-caption:VY_ukM6gIuM:segment:00069`
Source: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/VY_ukM6gIuM.json`

- **Neural Materials and Light Transport**
Unit ID: `event_media_caption:yt-organizer-channels-20260917-caption:rnAjRWq3ukw:segment:00018`
Source: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/rnAjRWq3ukw.json`

- **Conversational AI for Art Engagement in Museums**
Unit ID: `event_media_caption:6okpLAfBfcc:segment:00015`
Source: `storage/download-corpus/event-media/captions/6okpLAfBfcc.en.vtt`

## Cross-References

Related deep-dive analysis documents visible in the source pack include:

- **Hardware-software co-design**
- `analysis/deep_dive_topics/12_imaging_society_arts__dd01_how_is_hardware_software_co_desi__global.md`
- `analysis/deep_dive_topics/12_imaging_society_arts__dd01_how_is_hardware_software_co_desi__heuristic.md`

- **Physical laws in learned imaging**
- `analysis/deep_dive_topics/12_imaging_society_arts__dd02_how_are_physical_laws_diffractio__global.md`
- `analysis/deep_dive_topics/12_imaging_society_arts__dd02_how_are_physical_laws_diffractio__heuristic.md`

- **Neuromorphic and extreme sensing**
- `analysis/deep_dive_topics/12_imaging_society_arts__dd03_how_do_neuromorphic_and_extreme__global.md`
- `analysis/deep_dive_topics/12_imaging_society_arts__dd03_how_do_neuromorphic_and_extreme__heuristic.md`

- **Computer vision for society and arts**
- `analysis/deep_dive_topics/12_imaging_society_arts__dd04_how_is_computer_vision_transform__global.md`
- `analysis/deep_dive_topics/12_imaging_society_arts__dd04_how_is_computer_vision_transform__heuristic.md`

- **Generative and diffusion priors in imaging**
- `analysis/deep_dive_topics/12_imaging_society_arts__dd05_how_are_generative_diffusion_pri__global.md`
- `analysis/deep_dive_topics/12_imaging_society_arts__dd05_how_are_generative_diffusion_pri__heuristic.md`

Relevant conference workshops include:

- **The 8th UG2+ Workshop and Challenge: Bridging the Gap between Computational Photography and Visual Perception**
- **See the World in a Different Light: Physical Appearance Modeling and Relighting in the Age of Generative AI**
- **Appearance Understanding and Generation**
- **The 3rd AI for Visual Arts Workshop and Challenges**
- **NTIRE 2026**, particularly burst HDR and blind computational aberration correction.

## Recommendations

1. **Center the conference narrative on co-design, not isolated model accuracy.** Compare systems by the complete acquisition stack: optics, sensor, calibration, reconstruction, runtime, and failure behavior.

2. **Use three representative technical case studies in the deck.**
- *Spectrum from Defocus* for low-complexity optical coding.
- *gQIR* or the SpokeND system for extreme sensing.
- *M-PhyGs* or *NeAR* for the transition from image reconstruction to physical asset recovery.

3. **Make hallucination risk a primary theme rather than a footnote.** Pair generative reconstruction results with the VLM benchmark evidence and require measurement-consistency visualizations wherever possible.

4. **Do not present PSNR or perceptual preference as sufficient evidence.** For each application, add a domain metric: spectral error, OCR validity, local registration, photon consistency, PBR-channel consistency, or intervention-based dynamics error.

5. **For heritage products, implement layered provenance.** Preserve raw capture, calibrated observation, deterministic correction, learned restoration, expert annotation, and speculative completion as separately inspectable layers.

6. **For museum and creative-assistance systems, evaluate agency and attention.** Measure whether users learn, explore broadly, and retain interpretive control—not only whether they engage longer or rate the interaction positively.

7. **Treat multimodal privacy as relationship governance.** Product reviews should test whether sensitive visual-text associations persist under paraphrases, related images, and downstream retrieval, following the problem formulation in SALMUBench.

8. **Verify the reconciliation’s strongest quantitative claims before public use.** In particular, confirm the MetaTele 0.44 ratio, the “up to 20 optical elements” comparison for *Spectrum from Defocus*, the NTIRE 5M-parameter/100G-FLOP point, and the baseline mapping for NeAR’s reported PSNR gains.

9. **Prioritize raw-data and cross-device evaluation.** Co-designed systems can overfit a specific calibration, optical prototype, or simulator. Follow-up reading should focus on calibration drift, device variation, real-noise generalization, and reproducibility of the physical setup.

## Questions For Further Investigation

- How much of the reported gain in co-designed cameras survives calibration drift, manufacturing variation, temperature changes, and device-to-device differences?

- Can generative inverse methods provide statistically calibrated uncertainty at the pixel, spectral-band, or object-structure level?

- Which measurement-consistency tests are strong enough to detect plausible but incorrect outputs from diffusion and vision-language priors?

- Do SPAD, spike, and event-camera benchmarks include rare structures and out-of-distribution scenes that conflict with natural-image priors?

- For *M-PhyGs*, are recovered Young’s modulus and density identifiable individually, or can different parameter combinations reproduce the same observed motion?

- Do generated PBR materials remain valid under unseen illumination and rendering engines, or only under the training renderer?

- How should heritage benchmarks score a model that produces a likely complete character when the surviving physical evidence supports several interpretations?

- What provenance format would allow museums and archives to expose algorithmic transformations without overwhelming nontechnical users?

- Does conversational museum AI broaden visual attention across an artwork, or concentrate it around objects that are easiest for a vision-language model to name?

- Are the observed museum-engagement gains robust across cultures, languages, accessibility needs, age groups, and prior art knowledge?

- How effectively does association-level unlearning transfer to downstream retrieval, captioning, and generative systems built on the same encoder?

- Can a unified evaluation framework combine fidelity, perception, physical consistency, efficiency, and societal risk without collapsing them into a misleading single score?

- Several names in the reconciled deep dives— including MetaTele, Lumosaic, HalluGen, HAD, RQI, Missing GAP, EpiAgent, ArCH, and Neuroflux Fields—lack complete primary-paper records in the supplied chunks. Their titles, identifiers, metrics, and publication status require verification before citation in a final publication.
