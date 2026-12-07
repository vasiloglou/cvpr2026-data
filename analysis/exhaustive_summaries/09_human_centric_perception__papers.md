# Human-Centric Perception: Motion, Avatars, Behavior, and Inclusion - papers

## Summary

Recent advancements in human-centric perception demonstrate a massive shift towards multimodal, physics-aware, and generative modeling of human motion, avatars, behavior, and inclusive technologies. In motion generation and avatar synthesis, 3D Gaussian Splatting and diffusion models are heavily utilized to create high-fidelity, animatable, and physically plausible digital humans, often driven by text, audio, or sparse sensor inputs. Pose and mesh recovery techniques are increasingly incorporating temporal dynamics, multi-view consistency, and non-visual modalities (like IMU, radar, and event cameras) to handle severe occlusions and complex human-object interactions. Affective computing and behavior analysis are moving beyond basic emotion categorization towards continuous valence-arousal estimation, micro-expression spotting, and complex cognitive state modeling (e.g., mind-wandering, ambivalence) in unconstrained, in-the-wild environments. Furthermore, there is a strong emphasis on inclusive vision, highlighted by significant progress in continuous and isolated sign language recognition (often leveraging privacy-preserving radar or skeleton data) and assistive technologies for blind and low-vision users, such as agentic navigation and specialized VQA. Across all subfields, the integration of Large Language Models (LLMs) and Vision-Language Models (VLMs) is providing powerful semantic priors, enabling open-vocabulary reasoning, and facilitating fine-grained, context-aware human understanding.

## Narrative

The landscape of human-centric perception is rapidly evolving, driven by the convergence of generative AI, multimodal foundation models, and physics-informed reasoning. A dominant trend is the synthesis of digital humans and motion. Researchers are leveraging 3D Gaussian Splatting and diffusion transformers to create highly expressive, audio-driven talking heads and full-body avatars that maintain identity and topological consistency even under complex deformations (e.g., hair and cloth dynamics). Motion generation has moved beyond simple text-to-motion, embracing hierarchical planning, physics-aware refinement, and multi-agent interactions, often utilizing LLMs to parse complex semantic constraints into actionable motion primitives.

In the realm of pose and mesh recovery, the focus has shifted from static, single-person estimation to dynamic, world-grounded, and multi-person scenarios. To combat occlusions and the limitations of RGB cameras, there is a marked increase in the use of alternative sensors—such as IMUs, mmWave radar, and event cameras—fused with visual data to ensure kinematic coherence and temporal stability. Interestingly, biomechanical fidelity is emerging as a critical evaluation axis, with studies showing that traditional metrics like MPJPE do not always correlate with accurate joint angle kinematics required for sports and clinical analysis.

Affective computing is tackling the nuances of human behavior in unconstrained environments. The field is moving past prototypical emotion classification to address continuous valence-arousal estimation, micro-expression spotting, and complex cognitive states like ambivalence, hesitancy, and mind-wandering. This is achieved through sophisticated multimodal fusion strategies that dynamically weight the reliability of audio, visual, and textual cues.

Crucially, human-centric AI is becoming more inclusive. Sign language recognition and translation are seeing breakthroughs via gloss-free learning, cross-lingual transfer, and the use of privacy-preserving radar and skeleton data, addressing the needs of the Deaf and Hard of Hearing communities. Simultaneously, assistive technologies for Blind and Low-Vision users are being enhanced by agentic LLM frameworks capable of parsing floor plans for navigation and resolving perceptual divergence in visual question answering. Together, these advancements signal a maturation of human-centric perception towards systems that are not only technically robust and physically grounded but also socially aware and inclusive.

## Key Points

- Generative Avatars and Motion: Widespread adoption of 3D Gaussian Splatting and diffusion models for creating photorealistic, animatable avatars and generating text/audio-driven human motion with physical plausibility.
- Robust Pose and Mesh Recovery: Advancements in 3D human mesh recovery (HMR) and pose estimation leverage temporal dynamics, multi-view lifting, and multi-sensor fusion (IMU, radar, event cameras) to overcome occlusions and domain gaps.
- Affective Computing in the Wild: Emotion recognition is evolving to capture continuous valence-arousal, micro-expressions, and complex states like ambivalence and mind-wandering using multimodal fusion and reliability-aware modeling.
- Inclusive and Assistive Vision: Significant strides in sign language recognition (SLR) and translation (SLT) using gloss-free, skeleton-based, and radar-based methods, alongside LLM-guided assistive tools for blind and low-vision (BLV) individuals.
- Human-Object and Social Interaction: Enhanced modeling of human-object interactions (HOI) and multi-person social dynamics through structured relational reasoning, contact-aware physics, and group activity feature learning.
- Gaze and Attention Modeling: Development of unified, geometry-grounded models for 3D gaze, point-of-regard, and scanpath prediction, particularly in egocentric and dynamic environments.
- Biometrics and Privacy: Innovations in face, gait, and whole-body recognition focus on extreme conditions, cross-modal retrieval, and privacy-preserving modalities, supported by synthetic data augmentation and test-time adaptation.

## Tensions Or Contrasts

- Metric Disconnect in Pose Estimation: Standard positional error metrics (like MPJPE) for 3D pose estimation correlate poorly with the biomechanical joint angle fidelity required for clinical and sports applications.
- Generative Priors vs. Physical Plausibility: While diffusion models generate visually realistic human motion, they often violate physical constraints (e.g., foot skating, interpenetration), necessitating the integration of physics simulators or physics-aware loss functions.
- Web-Scale Emotion Models vs. Naturalistic Behavior: Emotion recognition models trained on web-scale datasets for basic emotions fail to generalize to subtle, epistemic emotions (like confusion or mind-wandering) in real-world collaborative learning environments.
- RGB Vision vs. Privacy-Preserving Sensors: There is a tension between the rich semantic information provided by RGB cameras and the privacy concerns they raise, driving the development of radar, IMU, and event-camera-based methods for tasks like sign language recognition and motion capture.
- Single-View Bias in MLLMs: Multimodal Large Language Models default to confident but incorrect single-view predictions when faced with cross-view human understanding tasks, highlighting a lack of true spatiotemporal fusion.

## Open Questions

- How can we effectively bridge the gap between kinematic pose estimation and true biomechanical fidelity without relying on expensive marker-based systems?
- What are the optimal strategies for fusing highly heterogeneous modalities (e.g., RGB, radar, IMU, event streams) when some modalities are intermittently missing or noisy?
- How can generative motion models be constrained to strictly adhere to complex physical laws and multi-agent interaction dynamics in real-time?
- Can foundation models be adapted to reliably recognize complex, subjective cognitive states (e.g., mind-wandering, ambivalence) without requiring massive amounts of expensive, self-reported annotations?
- How can we scale sign language translation systems to support the hundreds of under-resourced sign languages globally, minimizing the need for dense gloss annotations?

## Analysis Feed

### What To Emphasize

- The shift towards 3D Gaussian Splatting for high-fidelity, animatable human avatars.
- The integration of physics and biomechanics into generative motion models to ensure physical plausibility.
- The rise of privacy-preserving and multi-sensor fusion (IMU, radar, event cameras) for robust human tracking and sign language recognition.
- The strong focus on inclusive AI, particularly sign language translation and assistive technologies for blind and low-vision users.
- The evolution of affective computing towards continuous, in-the-wild modeling of complex cognitive states.

### Representative Examples

- GauMVC and ProgressiveAvatars for 3D Gaussian avatar modeling.
- SignEval 2026 Challenge for advancing continuous and isolated sign language recognition.
- SceMoS and GIRAF for scene-aware and object-aware human motion synthesis.
- CVBench for evaluating MLLM capabilities in cross-view human understanding.
- Agent2Seg and LLM-Guided Floor Plan Parsing for accessibility-oriented visual tasks.

### Risks Or Caveats

- The reliance on MPJPE may mislead progress in biomechanically accurate pose estimation.
- MLLMs exhibit severe single-view bias and struggle with fine-grained spatial reasoning regarding human anatomy.
- Emotion models trained on canonical datasets fail on subtle, real-world cognitive states like mind-wandering.
- Synthetic data for avatars and motion must be carefully verified to avoid introducing physical implausibilities or identity drift.

## Notable Evidence

- Lower MPJPE in 3D pose estimation models does not necessarily equate to better biomechanical joint angle fidelity. (`workshop-site_36108_site_99c7535a9a0024c89935`)
- Multimodal Large Language Models exhibit a 'Single-View Bias', defaulting to confident but incorrect single-view predictions and failing at true cross-view spatiotemporal fusion. (`paper_abstract:9d4c729ff241db789b5ced294f20736e6d331747f2ad8f416868eb3785b880ee`)
- Foundation models encode human adolescence as a highly unstable, low-margin boundary layer in facial embedding space, revealing geometric fragility during this developmental phase. (`openaccess.thecvf.com_CVPR2026_workshops_CV4CHL_cvf_9576189d4a3773bf5f9a`)
- LLM-guided multi-agent systems can successfully parse floor plans to generate safe and accessible indoor navigation instructions for blind and low-vision individuals. (`openaccess.thecvf.com_CVPR2026_workshops_GRAIL-V_cvf_371201aa2e7f0cabde24`)
- Radar-based sensing provides a robust, privacy-preserving alternative to vision-based methods for isolated and continuous sign language recognition. (`openaccess.thecvf.com_CVPR2026_workshops_MSLR_cvf_477a116fed98b732d1cd, openaccess.thecvf.com_CVPR2026_workshops_MSLR_cvf_274e6f4757e7965361e8, openaccess.thecvf.com_CVPR2026_workshops_MSLR_cvf_50fed907d034db5c31fd, openaccess.thecvf.com_CVPR2026_workshops_MSLR_cvf_c2ae51c5d588c161776a`)
- Emotion recognition models trained on web-scale datasets for basic emotions fail to generalize to subtle, epistemic emotions like mind-wandering in naturalistic learning environments. (`thecvf.com_CVPR_2026_Workshop_CV4Edu_FL77q9jyv9, thecvf.com_CVPR_2026_Workshop_CV4Edu_sguKBKq354`)
