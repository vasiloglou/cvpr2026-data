# Structured Presenter Script

### [SLIDE 1] sl_01_3d-reconstruction-geometry-and-spatial-int
**SAY:**
> 3D Reconstruction, Geometry, and Spatial Intelligence. 3D Reconstruction, Geometry, and Spatial Intelligence: the field frame and its anchor evidence. Iris: Integrating Language into Diffusion-based Monocular Depth Estimation is the source to keep in mind here.

### [SLIDE 2] s-events
**SAY:**
> What this talk draws on. Prepared by Nikolaos Vasiloglou. Iris: Integrating Language into Diffusion-based Monocular Depth Estimation is the source to keep in mind here.

### [SLIDE 3] sl_02_the-3d-reconstruction-problem-recovering-p
**SAY:**
> The 3D Reconstruction Problem: Recovering Pose, Depth, Geometry. The 3D Reconstruction Problem: Recovering Pose, Depth, Geometry: A 2D image or video feeding an inverse-problem box that outputs three coupled unknowns: camera pose, depth map, and scene geometry, with a feedback arrow showin. Iris: Integrating Language into Diffusion-based Monocular Depth Estimation is the source to keep in mind here.

### [SLIDE 4] sl_03_why-correspondence-makes-pose-and-geometry
**SAY:**
> Why Correspondence Makes Pose and Geometry So Fragile. Why Correspondence Makes Pose and Geometry So Fragile: Contrasts pairwise keypoint matching (short broken tracks, noisy geometry) against sequence-aware detection (long stable tracks, cleaner triangulation) across a. From Pairs to Sequences: Track-Aware Policy Gradients for Keypoint Detection is the source to keep in mind here.

### [SLIDE 5] sl_04_what-representation-should-hold-the-recove
**SAY:**
> What Representation Should Hold the Recovered Geometry? What Representation Should Hold the Recovered Geometry?: Shows a raw point cloud passing through vector quantization into discrete tokens, fed directly into a multimodal LLM alongside text, with no separate pre-traine. event_media_caption is the source to keep in mind here.

### [SLIDE 6] sl_05_one-pass-to-pose-and-geometry-the-feed-for
**SAY:**
> One Pass to Pose and Geometry: The Feed-Forward Shift. One Pass to Pose and Geometry: The Feed-Forward Shift: Contrast staged SfM pipeline against single-pass feed-forward transformer that jointly emits pose, depth, and geometry. event_media_caption:2tY78O-CuWY is the source to keep in mind here.

### [SLIDE 7] sl_06_cupid-modeling-object-and-camera-pose-as-c
**SAY:**
> CUPID: Modeling Object and Camera Pose as Coupled Latents. CUPID: Modeling Object and Camera Pose as Coupled Latents: CUPID two-stage flow: generate coarse structure and correspondences, then solve pose and refine conditioned on it. CUPID: Generative 3D Reconstruction via Joint Object and Pose Modeling is the source to keep in mind here.

### [SLIDE 8] sl_07_decoupling-gaussian-prediction-from-pixels
**SAY:**
> Decoupling Gaussian Prediction from Pixels with Tokens. Decoupling Gaussian Prediction from Pixels with Tokens: Per-pixel splatting versus token-decoupled and Z-order-structured feed-forward Gaussian prediction. TokenGS: Decoupling 3D Gaussian Prediction from Pixels with Learnable Tokens is the source to keep in mind here.

### [SLIDE 9] sl_08_where-feed-forward-falls-short-scale-detai
**SAY:**
> Where Feed-Forward Falls Short: Scale, Detail, Outliers. Where Feed-Forward Falls Short: Scale, Detail, Outliers: Map feed-forward failure modes against mitigations: divide-and-conquer for scale, pose alignment for RGB-only refinement. Unlocking the Power of Critical Factors for 3D Visual Geometry Estimation is the source to keep in mind here.

### [SLIDE 10] sl_09_geometry-as-a-learned-prior-transformer-fr
**SAY:**
> Geometry as a Learned Prior: Transformer Front End to Geometry. Geometry as a Learned Prior: Transformer Front End to Geometry: Unified pipeline: feed-forward prior generation feeding structured Gaussian prediction and geometric refinement. CUPID: Generative 3D Reconstruction via Joint Object and Pose Modeling is the source to keep in mind here.

### [SLIDE 11] sl_10_3d-gaussian-splatting-photorealism-in-real
**SAY:**
> 3D Gaussian Splatting: Photorealism in Real Time. 3D Gaussian Splatting: Photorealism in Real Time: Pipeline from input images through differentiable Gaussian optimization to a rendered novel view, highlighting the local-basis-function representation. Hermite Radial Basis Function for Surface Reconstruction via Differentiable Rendering is the source to keep in mind here.

### [SLIDE 12] sl_11_making-3dgs-practical-faster-training-and
**SAY:**
> Making 3DGS Practical: Faster Training and Mobile Speed. Making 3DGS Practical: Faster Training and Mobile Speed: Two-panel chart contrasting EDGS training-time savings and SEELE mobile speedup and model-size reduction against a standard 3DGS baseline. event_media_caption is the source to keep in mind here.

### [SLIDE 13] sl_12_photorealism-is-not-a-usable-surface
**SAY:**
> Photorealism Is Not a Usable Surface. Photorealism Is Not a Usable Surface: Matrix contrasting photometric rendering versus surface geometry across cases like thin structures and sharp edges, showing where translucent splats succeed and. Hermite Radial Basis Function for Surface Reconstruction via Differentiable Rendering is the source to keep in mind here.

### [SLIDE 14] sl_13_from-blobs-to-editable-analytic-primitives
**SAY:**
> From Blobs to Editable, Analytic Primitives. From Blobs to Editable, Analytic Primitives: Map placing representations on axes of photorealism versus geometric editability, from unstructured Gaussian splats to analytic superfrusta and dual superquadri. Residual Primitive Fitting of 3D Shapes with SuperFrusta is the source to keep in mind here.

### [SLIDE 15] sl_14_from-static-splats-to-motion-aware-4d-reco
**SAY:**
> From Static Splats to Motion-Aware 4D Reconstruction. From Static Splats to Motion-Aware 4D Reconstruction: Feed-forward 4D pipeline: input video frames to pixel-aligned dynamic Gaussians rendered as novel views of the moving scene. MoVieS: Motion-Aware 4D Dynamic View Synthesis in One Second is the source to keep in mind here.

### [SLIDE 16] sl_15_separating-what-moves-lifespans-and-flow-s
**SAY:**
> Separating What Moves: Lifespans and Flow Supervision. Separating What Moves: Lifespans and Flow Supervision: Two strategies for structuring time: temporal lifespan windows per Gaussian vs flow-guided dynamic/static routing. SharpTimeGS: Sharp and Stable Dynamic Gaussian Splatting via Lifespan Modulation is the source to keep in mind here.

### [SLIDE 17] sl_16_from-deformation-to-parts-articulation-rea
**SAY:**
> From Deformation to Parts: Articulation-Ready Structure. From Deformation to Parts: Articulation-Ready Structure: From geometry to articulation: Gaussian parts and feed-forward joint inference producing revolute and prismatic kinematics. Part$^{2}$GS: Part-aware Modeling of Articulated Objects using 3D Gaussian Splatting is the source to keep in mind here.

### [SLIDE 18] sl_17_fast-dynamics-under-hard-sensing-event-onl
**SAY:**
> Fast Dynamics Under Hard Sensing: Event-Only 4DGS. Fast Dynamics Under Hard Sensing: Event-Only 4DGS: Event-only deformable Gaussian pipeline: event stream drives time-varying Gaussians for fast dynamic scenes, outperforming baselines on PSNR. FastEventDGS: Deformable Gaussian Splatting for Fast Dynamic Scenes from a Single Event Camera is the source to keep in mind here.

### [SLIDE 19] sl_18_lifting-2d-semantics-into-3d-the-geometry
**SAY:**
> Lifting 2D Semantics into 3D: The Geometry Problem. Lifting 2D Semantics into 3D: The Geometry Problem: Pipeline showing 2D VLM features distilled into a 3D scene, with geometry-repair and geometry-semantics decoupling stages. GeoGuide: Hierarchical Geometric Guidance for Open-Vocabulary 3D Semantic Segmentation is the source to keep in mind here.

### [SLIDE 20] sl_19_recognition-improves-detection-even-in-the
**SAY:**
> Recognition Improves Detection, Even in the Long Tail. Recognition Improves Detection, Even in the Long Tail: Camera-only detection pipeline where semantic experts distill knowledge into a long-tailed 3D detector via 2D-to-3D alignment. SemLT3D: Semantic-Guided Expert Distillation for Camera-only Long-Tailed 3D Object Detection is the source to keep in mind here.

### [SLIDE 21] sl_20_naming-an-object-is-not-knowing-where-it-i
**SAY:**
> Naming an Object Is Not Knowing Where It Is. Naming an Object Is Not Knowing Where It Is: Two viewpoints of the same scene where a VLM outputs the same distance despite changed evidence, contrasted with the correct changing answer. 9th Multimodal Learning and Applications Workshop is the source to keep in mind here.

### [SLIDE 22] sl_21_two-tracks-diverging-vocabulary-vs-metric
**SAY:**
> Two Tracks Diverging: Vocabulary vs. Metric Geometry. Two Tracks Diverging: Vocabulary vs. Metric Geometry: Two diverging tracks: semantic transfer progressing upward, metric reasoning flat, with recommended diagnostics gating the claim of spatial intelligence. GeoGuide: Hierarchical Geometric Guidance for Open-Vocabulary 3D Semantic Segmentation is the source to keep in mind here.

### [SLIDE 23] sl_22_when-rgb-fails-radar-and-adverse-condition
**SAY:**
> When RGB Fails: Radar and Adverse-Condition Reconstruction. When RGB Fails: Radar and Adverse-Condition Reconstruction: Matrix mapping each robust-sensing method to the RGB assumption it breaks and the sensing modality it adds. RF4D:Neural Radar Fields for Novel View Synthesis in Outdoor Dynamic Scenes is the source to keep in mind here.

### [SLIDE 24] sl_23_uncertainty-as-a-first-class-output-not-an
**SAY:**
> Uncertainty as a First-Class Output, Not an Afterthought. Uncertainty as a First-Class Output, Not an Afterthought: Evidential NeRF separates aleatoric from epistemic uncertainty; each suggests a different response. Evidential Neural Radiance Fields is the source to keep in mind here.

### [SLIDE 25] sl_24_from-rendering-for-display-to-reconstructi
**SAY:**
> From Rendering for Display to Reconstruction for Decisions. From Rendering for Display to Reconstruction for Decisions: Axis from passive display reconstruction to active, interactive twins, placing Wanderland and Dexterous World Models on the actionable end. Wanderland: Geometrically Grounded Simulation for Open-World Embodied AI is the source to keep in mind here.

### [SLIDE 26] sl_25_the-trustworthy-spatial-stack-sensing-unce
**SAY:**
> The Trustworthy Spatial Stack: Sensing, Uncertainty, Action. The Trustworthy Spatial Stack: Sensing, Uncertainty, Action: Three-layer stack: multimodal sensing at base, calibrated uncertainty in the middle, embodied action and simulation on top. Evidential Neural Radiance Fields is the source to keep in mind here.

### [SLIDE 27] s-resources
**SAY:**
> Sources & further reading. Prepared by Nikolaos Vasiloglou.
