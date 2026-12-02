# Structured Presenter Script

### [SLIDE 1] sl_01_real-world-vision-driving-remote-sensing-a
**SAY:**
> Real-World Vision: Driving, Remote Sensing, Industrial Verticals. Real-World Vision: Driving, Remote Sensing, and Industrial Verticals: the field frame and its anchor evidence. Tutorial Introduction and Overview is the source to keep in mind here.

### [SLIDE 2] s-events
**SAY:**
> What this talk draws on. Prepared by Nikolaos Vasiloglou. Tutorial Introduction and Overview is the source to keep in mind here.

### [SLIDE 3] sl_02_closed-set-benchmarks-assume-the-world-sto
**SAY:**
> Closed-set benchmarks assume the world stops changing. Closed-set benchmarks assume the world stops changing: Two-column matrix contrasting closed-set lab assumptions against messy deployment realities across ontology, sensing, motion, and evaluation. Tutorial Introduction and Overview is the source to keep in mind here.

### [SLIDE 4] sl_03_scale-and-range-break-perception-built-for
**SAY:**
> Scale and range break perception built for short horizons. Scale and range break perception built for short horizons: Scorecard of the two datasets bound on this slide: TruckDrive's long-range highway regime (detection benchmarked to 1,000 m in 2D and 400 m in 3D, 20-second highway sequences, 165,000 annotated frames) beside URScenes' unstructured open-pit-mine roads under dust, fog and snow. TruckDrive: Long-Range Autonomous Highway Driving Dataset is the source to keep in mind here.

### [SLIDE 5] sl_04_the-same-signal-to-noise-trap-recurs-acros
**SAY:**
> The same signal-to-noise trap recurs across every vertical. The same signal-to-noise trap recurs across every vertical: Maps input length/clutter against reasoning fidelity, showing the shared signal-to-noise degradation curve across documents, driving, and remote sensing. DocSeeker: Structured Visual Reasoning with Evidence Grounding for Long Document Understanding is the source to keep in mind here.

### [SLIDE 6] sl_05_from-module-accuracy-to-verifiable-operati
**SAY:**
> From module accuracy to verifiable operational reliability. From module accuracy to verifiable operational reliability: Pipeline from closed-set lab assumptions through the three deployment stressors to a unified verifiable-reliability success criterion. Tutorial Introduction and Overview is the source to keep in mind here.

### [SLIDE 7] sl_06_visual-realism-is-not-a-safety-signal-for
**SAY:**
> Visual realism is not a safety signal for driving world models. Visual realism is not a safety signal for driving world models: Two evaluation regimes for driving world models: appearance-only versus World-Lens full-spectrum, mapped across visual, geometric, dynamical, and safety axes. World-Lens: Full-Spectrum Evaluations of Driving World Models is the source to keep in mind here.

### [SLIDE 8] sl_07_binary-collision-counts-hide-the-differenc
**SAY:**
> Binary collision counts hide contact vs. catastrophe. Binary collision counts hide contact vs. catastrophe: Three collision events of very different severity, each tallied as one by a binary collision count but kept apart by a severity-aware measure. World-Lens: Full-Spectrum Evaluations of Driving World Models is the source to keep in mind here.

### [SLIDE 9] sl_08_plausible-explanations-are-not-faithful-ac
**SAY:**
> De-confounding beats plausibility: the causal test. De-confounding beats plausibility: the causal test: CausalVAD pipeline showing a confounded end-to-end policy corrected by causal intervention, yielding lower collision rates on nuScenes. CausalVAD: De-confounding End-to-End Autonomous Driving via Causal Intervention is the source to keep in mind here.

### [SLIDE 10] sl_09_evaluation-is-the-bottleneck-functional-ca
**SAY:**
> Evaluation is the bottleneck: functional and causal probes. Evaluation is the bottleneck: functional and causal probes: Three evaluation pillars (World-Lens functional reliability, CausalVAD causal intervention, cooperative perception with digital twins) feeding one owned evaluation loop for operational reliability. World-Lens: Full-Spectrum Evaluations of Driving World Models is the source to keep in mind here.

### [SLIDE 11] sl_10_why-synthetic-driving-data-usually-fails-g
**SAY:**
> Why synthetic driving data usually fails: geometry drift. Why synthetic driving data usually fails: geometry drift: Two-axis map contrasting visual realism against geometric/sensor fidelity, showing which synthetic data is decision-relevant. Sim-Scale: Learning to Drive via a Real-World Simulation at Scale is the source to keep in mind here.

### [SLIDE 12] sl_11_gaussian-anchored-world-models-geometry-as
**SAY:**
> Gaussian-anchored world models: geometry as the substrate. Gaussian-anchored world models: geometry as the substrate: Two separate methods side by side, no shared pipeline: Sim-Scale turns multi-view Gaussian Splatting into policy-training data; DLWM pre-trains dual latent world models on a Gaussian-centric scene representation. Sim-Scale: Learning to Drive via a Real-World Simulation at Scale is the source to keep in mind here.

### [SLIDE 13] sl_12_object-level-real-to-sim-recovering-positi
**SAY:**
> Object-level real-to-sim: recovering position, scale, and shape. Object-level real-to-sim: recovering position, scale, and shape: UniPR taking a stereo pair through unified inference to per-object position, scale, and shape in camera coordinates. UniPR: Unified Object-level Real-to-Sim Perception and Reconstruction from a Single Stereo Pair is the source to keep in mind here.

### [SLIDE 14] sl_13_anchored-geometry-pays-off-in-the-long-tai
**SAY:**
> Long-tail detection and render-matched lunar navigation. Long-tail detection and render-matched lunar navigation: Two separate works side by side, with no shared method: SemLT3D's semantic-guided expert distillation for camera-only long-tail 3D detection, and Blue Ghost's render-vs-real camera matching for real-time lunar navigation. SemLT3D: Semantic-Guided Expert Distillation for Camera-only Long-Tailed 3D Object Detection is the source to keep in mind here.

### [SLIDE 15] sl_14_earth-observation-is-not-internet-imagery
**SAY:**
> Earth observation is not internet imagery. Earth observation is not internet imagery: Matrix contrasting web-image assumptions against remote-sensing modalities across viewpoint, sensor physics, noise, and label statistics, with the resulting dom. GeoMMBench and GeoMMAgent: Toward Expert-Level Multimodal Intelligence in Geoscience and Remote Sensing is the source to keep in mind here.

### [SLIDE 16] sl_15_sar-and-time-are-not-grayscale-photos-enco
**SAY:**
> SAR and time are not grayscale photos: encode them explicitly. SAR and time are not grayscale photos: encode them explicitly: A naive path that treats SAR or time as plain grayscale imagery and ends in unreliable interpretation, beside two dedicated encodings: FUSAR-GPT's sensor-aware spatiotemporal embedding and Time Without Time's pseudo-temporal representation. FUSAR-GPT: A Spatiotemporal Feature-Embedded and Two-Stage Decoupled Visual Language Model for SAR Imagery is the source to keep in mind here.

### [SLIDE 17] sl_16_adapt-the-model-don-t-just-adapt-the-promp
**SAY:**
> Adapt the model, don't just adapt the prompt. Adapt the model, don't just adapt the prompt: Axis from prompt-level to weight-level intervention, placing test-time multi-prompt adaptation, GeoSANE model integration, and full retraining along the special. GeoSANE: Learning Geospatial Representations from Models, Not Data is the source to keep in mind here.

### [SLIDE 18] sl_17_expert-level-geospatial-intelligence-needs
**SAY:**
> Expert-level geospatial intelligence needs its own evaluation. Expert-level geospatial intelligence needs its own evaluation: Benchmark layers chart mapping generic VQA to domain-native tests (GeoMMBench reasoning, OccuFly 3D completion), with rare-class sensitivity called out. GeoMMBench and GeoMMAgent: Toward Expert-Level Multimodal Intelligence in Geoscience and Remote Sensing is the source to keep in mind here.

### [SLIDE 19] sl_18_from-flagging-unknowns-to-naming-them-at-d
**SAY:**
> From flagging unknowns to naming them at deployment. From flagging unknowns to naming them at deployment: Pipeline contrasting a legacy open-world detector that stops at 'unknown' with a prompt-free path that discovers, localizes, and names in one deployment pass. Prompt-Free Unknown Label Generation for Open World Detection in Remote Sensing is the source to keep in mind here.

### [SLIDE 20] sl_19_teaching-lidar-to-see-anomalies-with-filte
**SAY:**
> Teaching LiDAR to see anomalies with filtered synthetic objects. Teaching LiDAR to see anomalies with filtered synthetic objects: Synthetic-exposure pipeline: ModelNet CAD objects filtered against real LiDAR classes, injected into scans, training an OOD segmentation head. Learning to Identify Out-of-Distribution Objects for 3D LiDAR Anomaly Segmentation is the source to keep in mind here.

### [SLIDE 21] sl_20_weak-supervision-turning-points-and-prompt
**SAY:**
> Weak supervision: turning points and prompts into dense masks. Weak supervision: turning points and prompts into dense masks: Two weak-supervision routes: ReSAM's self-prompting loop from point labels and a dual-level adapter for prompt-free curvilinear segmentation. ReSAM: Refine, Requery, and Reinforce: Self-Prompting Point-Supervised Segmentation for Remote Sensing Images is the source to keep in mind here.

### [SLIDE 22] sl_21_grounding-labels-itemized-text-and-spatial
**SAY:**
> Grounding labels: itemized text and spatial referring. Grounding labels: itemized text and spatial referring: Grounding stack: itemized text supervision feeds representations, position guidance resolves 3D referring, referring-by-tracking propagates the named target. Learning complete and explainable visual representations from itemized text supervision is the source to keep in mind here.

### [SLIDE 23] sl_22_fusion-helps-only-if-you-test-it-under-sen
**SAY:**
> Fusion helps only if you test it under sensor loss. Fusion helps only if you test it under sensor loss: Fusion stack with clean vs degraded evaluation branches, showing where sensor-diversity gains survive or collapse. 4th Workshop on Maritime Computer Vision is the source to keep in mind here.

### [SLIDE 24] sl_23_real-time-correspondence-noise-breaks-mult
**SAY:**
> Real-time correspondence noise breaks multi-view fusion. Real-time correspondence noise breaks multi-view fusion: Two camera views drifting out of correspondence due to async sampling and congestion, with a bootstrap correction stage at test time. Bootstrapping Multi-view Learning for Test-time Noisy Correspondence is the source to keep in mind here.

### [SLIDE 25] sl_25_co-validate-fusion-and-efficiency-or-you-v
**SAY:**
> Three stressors, one deployment protocol. Three stressors, one deployment protocol: Scorecard of the three works bound on this slide, each probing a different deployment stressor: long-input signal-to-noise (DocSeeker), visual paraphrase attacks on watermarks (Dixit et al.), and remote-inference delay (DeDelayed). DocSeeker: Structured Visual Reasoning with Evidence Grounding for Long Document Understanding is the source to keep in mind here.

### [SLIDE 26] s-resources
**SAY:**
> Sources & further reading. Prepared by Nikolaos Vasiloglou.
