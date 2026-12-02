# Structured Presenter Script

### [SLIDE 1] sl_01_human-centric-perception-motion-avatars-be
**SAY:**
> Human-Centric Perception: Motion, Avatars, Behavior, and Inclusion. Human-Centric Perception: Motion, Avatars, Behavior, and Inclusion: the field frame and its anchor evidence. Time Blindness: Why Video-Language Models Can't See What Humans Can? is the source to keep in mind here.

### [SLIDE 2] s-events
**SAY:**
> What this talk draws on. Prepared by Nikolaos Vasiloglou. Time Blindness: Why Video-Language Models Can't See What Humans Can? is the source to keep in mind here.

### [SLIDE 3] sl_02_plausible-output-hides-real-perceptual-fai
**SAY:**
> Plausible Output Hides Real Perceptual Failure. Plausible Output Hides Real Perceptual Failure: A map contrasting apparent competence (fluent output) against true perceptual grounding, showing where each benchmark exposes a gap. Time Blindness: Why Video-Language Models Can't See What Humans Can? is the source to keep in mind here.

### [SLIDE 4] sl_03_time-blindness-models-cannot-see-purely-te
**SAY:**
> Time Blindness: Models Cannot See Purely Temporal Signals. Time Blindness: Models Cannot See Purely Temporal Signals: Bar chart of SpookyBench accuracy showing SOTA VLMs at 0% versus human performance above 98%, with an inset of spatially-obscured temporal stimuli. Time Blindness: Why Video-Language Models Can't See What Humans Can? is the source to keep in mind here.

### [SLIDE 5] sl_04_single-view-bias-many-cameras-still-one-po
**SAY:**
> Single-View Bias: Many Cameras, Still One Point of View. Single-View Bias: Many Cameras, Still One Point of View: Two camera views of an occluded interaction feeding a model that either fuses them correctly or collapses to a single confident view. Beyond Single-View Sufficiency: CVBench for Cross-View Human Understanding is the source to keep in mind here.

### [SLIDE 6] sl_05_the-bottleneck-is-seeing-not-reasoning
**SAY:**
> The Bottleneck Is Seeing, Not Reasoning. The Bottleneck Is Seeing, Not Reasoning: A two-stage pipeline (perceive visual facts -> reason over facts) highlighting that failures cluster in the first stage. MovieRecapsQA: A Multimodal Open-Ended Video Question-Answering Benchmark is the source to keep in mind here.

### [SLIDE 7] sl_06_specialists-and-generalists-solve-differen
**SAY:**
> Specialists and Generalists Solve Different Halves. Specialists and Generalists Solve Different Halves: Matrix comparing generalist VLMs and specialist HOI methods across semantic breadth and localization, with a reward-signal column for process-level supervision. CrossHOI-Bench: A Unified Benchmark for HOI Evaluation across Vision-Language Models and HOI-Specific Methods is the source to keep in mind here.

### [SLIDE 8] sl_07_from-monolithic-sequences-to-semantic-moti
**SAY:**
> From Monolithic Sequences to Semantic Motion Structure. From Monolithic Sequences to Semantic Motion Structure: Contrast between opaque embedding-based text-to-motion and LaMoGen's LLM-driven symbolic inference stage feeding motion synthesis. LaMoGen: Language to Motion Generation Through LLM-Guided Symbolic Inference is the source to keep in mind here.

### [SLIDE 9] sl_08_unifying-skeleton-and-vision-for-one-motio
**SAY:**
> Unifying Skeleton and Vision for One Motion Representation. Unifying Skeleton and Vision for One Motion Representation: Superman's dual-stream design where skeleton and RGB video feed a vision-guided motion tokenizer serving both perception and generation tasks. Superman: Unifying Skeleton and Vision for Human Motion Perception and Generation is the source to keep in mind here.

### [SLIDE 10] sl_09_composition-atomic-decomposition-and-part
**SAY:**
> Composition: Atomic Decomposition and Part-Level Control. Composition: Atomic Decomposition and Part-Level Control: Two complementary compositional strategies: atomic decompose-and-recompose for open vocabulary, and part-guided dual generation for expressive coherence. Open the Motion Door: Atomic Motion Decomposition and Recomposition for Open-Vocabulary Motion Generation is the source to keep in mind here.

### [SLIDE 11] sl_10_from-one-body-to-many-coordinated-multi-pe
**SAY:**
> From One Body to Many: Coordinated Multi-Person Motion. From One Body to Many: Coordinated Multi-Person Motion: Interact2Ar's autoregressive diffusion generating two coordinated interactants frame-by-frame, with body and hand motion conditioned on shared history. Interact2Ar: Full-Body Human-Human Interaction Generation via Autoregressive Diffusion Models is the source to keep in mind here.

### [SLIDE 12] sl_11_the-mpjpe-angle-paradox-low-error-wrong-ph
**SAY:**
> The MPJPE-Angle Paradox: Low Error, Wrong Physics. The MPJPE-Angle Paradox: Low Error, Wrong Physics: Two motions with identical low MPJPE, one physically valid and one with foot skating and interpenetration, scored across a layered validity scorecard. Spatial-Aware VLA Pretraining through Visual-Physical Alignment from Human Videos is the source to keep in mind here.

### [SLIDE 13] sl_12_why-2d-perception-cannot-ground-3d-physica
**SAY:**
> Why 2D Perception Cannot Ground 3D Physical Action. Why 2D Perception Cannot Ground 3D Physical Action: Pipeline showing a 2D-only VLA failing in 3D versus a spatial-aware VLA that extracts physical structure from human videos before policy learning. Spatial-Aware VLA Pretraining through Visual-Physical Alignment from Human Videos is the source to keep in mind here.

### [SLIDE 14] sl_13_visual-physical-alignment-as-the-path-to-v
**SAY:**
> Visual-Physical Alignment as the Path to Valid Motion. Visual-Physical Alignment as the Path to Valid Motion: Axes of visual plausibility versus physical validity, showing appearance-only models scoring well on one axis while visual-physical alignment lifts both. Spatial-Aware VLA Pretraining through Visual-Physical Alignment from Human Videos is the source to keep in mind here.

### [SLIDE 15] sl_14_the-hybrid-avatar-stack-structure-plus-lea
**SAY:**
> The Hybrid Avatar Stack: Structure Plus Learned Appearance. The Hybrid Avatar Stack: Structure Plus Learned Appearance: Layered avatar stack showing parametric body prior at the base, Gaussian appearance in the middle, and diffusion synthesis on top, feeding an animatable output. Motion-Aware Animatable Gaussian Avatars Deblurring is the source to keep in mind here.

### [SLIDE 16] sl_15_reconstructing-sharp-avatars-from-motion-b
**SAY:**
> Reconstructing Sharp Avatars from Motion-Blurred Capture. Reconstructing Sharp Avatars from Motion-Blurred Capture: Pipeline from blurred multi-view video through a physics-based blur formation model to a deblurred, sharp, animatable Gaussian avatar. Motion-Aware Animatable Gaussian Avatars Deblurring is the source to keep in mind here.

### [SLIDE 17] sl_16_from-a-single-image-to-a-clothed-dynamical
**SAY:**
> From a Single Image to a Clothed, Dynamically Moving Avatar. From a Single Image to a Clothed, Dynamically Moving Avatar: Single image feeding a dynamic transformer that outputs a body avatar plus pose-conditioned cloth deformation across animation frames. Zero-Shot Reconstruction of Animatable 3D Avatars with Cloth Dynamics from a Single Image is the source to keep in mind here.

### [SLIDE 18] sl_17_discrete-tokens-tame-depth-ambiguity-in-ha
**SAY:**
> Discrete Tokens Tame Depth Ambiguity in Hand Reconstruction. Discrete Tokens Tame Depth Ambiguity in Hand Reconstruction: Contrast between continuous coordinate regression and discrete token classification for monocular hand mesh recovery, on depth ambiguity and efficiency. TokenHand: Discrete Token Representation for Efficient Hand Mesh Reconstruction is the source to keep in mind here.

### [SLIDE 19] sl_18_behavior-lives-in-gaze-not-just-pose
**SAY:**
> Behavior Lives in Gaze, Not Just Pose. Behavior Lives in Gaze, Not Just Pose: Pipeline from observable cues (gaze, pose, orientation) to an inferred unobserved scene property, contrasted with a pose-only path that stops short. Spot The Ball: A Benchmark for Visual Social Inference is the source to keep in mind here.

### [SLIDE 20] sl_19_emotion-is-a-sparse-asynchronous-multimoda
**SAY:**
> Emotion Is a Sparse, Asynchronous Multimodal Signal. Emotion Is a Sparse, Asynchronous Multimodal Signal: EmoThinker flow: raw visual and acoustic streams pass through structural token selection into a chain-of-thought reasoner producing an emotion inference. EmoThinker: Advancing Visual-Acoustic Emotion Analysis via Structural Token Selection and Chain-of-Thought Reasoning is the source to keep in mind here.

### [SLIDE 21] sl_20_generating-behavior-speech-face-and-body-t
**SAY:**
> Generating Behavior: Speech, Face, and Body Together. Generating Behavior: Speech, Face, and Body Together: Parallel diffusion transformer stacks emitting synchronized speech, facial expression, and body motion streams for interactive agents. IPA: Interactive Physical AI Workshop is the source to keep in mind here.

### [SLIDE 22] sl_21_observed-cue-vs-inferred-state-a-safety-bo
**SAY:**
> Observed Cue vs. Inferred State: A Safety Boundary. Observed Cue vs. Inferred State: A Safety Boundary: A boundary map separating directly observable cues from inferred internal states, with safety consequences plotted against confidence and where each system sits. E3AD: An Emotion-Aware Vision-Language-Action Model for Human-Centric End-to-End Autonomous Driving is the source to keep in mind here.

### [SLIDE 23] sl_22_sign-language-a-litmus-test-for-human-cent
**SAY:**
> Sign Language: A Litmus Test for Human-Centric AI. Sign Language: A Litmus Test for Human-Centric AI: Signed video flows through an autoregressive translator whose long-sequence drift is corrected by a diffusion semantic enhancer, contrasted against community pr. BoostSLT: Boosting Sign Language Translation via a Plug-and-Play Diffusion-Based Semantic Enhancer is the source to keep in mind here.

### [SLIDE 24] sl_23_non-rgb-sensing-reduces-exposure-but-is-no
**SAY:**
> Non-RGB Sensing Reduces Exposure but Is Not Anonymous. Non-RGB Sensing Reduces Exposure but Is Not Anonymous: Maps sensing modality against appearance exposure and residual biometric leakage, placing event-based sensing as lower-exposure but not zero-leakage. Seeing Motion Through Polarity for Event-based Action Recognition is the source to keep in mind here.

### [SLIDE 25] sl_24_synthetic-data-and-identity-utility-versus
**SAY:**
> Synthetic Data and Identity: Utility Versus Leakage. Synthetic Data and Identity: Utility Versus Leakage: Reinforcement-guided generator produces synthetic identity data feeding recognition and XR authentication, gated by a leakage-and-fairness audit stage. Reinforcement-Guided Synthetic Data Generation for Privacy-Sensitive Identity Recognition is the source to keep in mind here.

### [SLIDE 26] sl_25_provenance-and-watermarking-as-inclusion-i
**SAY:**
> Provenance and Watermarking as Inclusion Infrastructure. Provenance and Watermarking as Inclusion Infrastructure: Generated human content is watermarked with PECCAVI, subjected to a visual paraphrasing attack, and provenance is verified downstream to establish trust. PECCVAI: Overcoming the Brittleness of AI Image Watermarking Under Visual Paraphrasing Attacks is the source to keep in mind here.

### [SLIDE 27] s-resources
**SAY:**
> Sources & further reading. Prepared by Nikolaos Vasiloglou.
