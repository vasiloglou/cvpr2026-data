# Structured Presenter Script

### [SLIDE 1] sl_01_generative-models-for-images-video-and-vis
**SAY:**
> Generative Models for Images, Video, and Visual Content. Generative Models for Images, Video, and Visual Content: the field frame and its anchor evidence. Hint2Gen: Bridging Understanding and Generation via Code-structured Hints is the source to keep in mind here.

### [SLIDE 2] s-events
**SAY:**
> What this talk draws on. Prepared by Nikolaos Vasiloglou. Hint2Gen: Bridging Understanding and Generation via Code-structured Hints is the source to keep in mind here.

### [SLIDE 3] sl_02_beautiful-pixels-broken-reasoning-the-core
**SAY:**
> Beautiful pixels, broken reasoning: the core failure. Beautiful pixels, broken reasoning: the core failure: Two paths on a maze task: a unified generator draws the image but fails the path; a VLM or LLM solves it in text but cannot generate the image (schematic by design: the bound sources supply no licensed example images or frames, so none are reproduced). Hint2Gen: Bridging Understanding and Generation via Code-structured Hints is the source to keep in mind here.

### [SLIDE 4] sl_03_externalizing-reasoning-code-structured-hi
**SAY:**
> Externalizing reasoning: code-structured hints close the gap. Externalizing reasoning: code-structured hints close the gap: Pipeline from prompt to understanding to code-structured hint, rendered as an overlay that conditions a FLUX.1 Kontext-based generator, to image, with accuracy annotation. Hint2Gen: Bridging Understanding and Generation via Code-structured Hints is the source to keep in mind here.

### [SLIDE 5] sl_04_understanding-as-a-critic-closing-the-gene
**SAY:**
> Understanding as a critic: closing the generation loop. Understanding as a critic: closing the generation loop: Closed loop showing generation branch producing an image scored by the understanding branch as intrinsic reward. Learning to Generate via Understanding: Understanding-Driven Intrinsic Rewarding for Unified Multimodal Models is the source to keep in mind here.

### [SLIDE 6] sl_05_honest-evaluation-aesthetics-is-not-a-prox
**SAY:**
> Honest evaluation: aesthetics is not a proxy for correctness. Honest evaluation: aesthetics is not a proxy for correctness: One weak proxy (ImageNet accuracy weakly predicts T2I quality, as reported without citable values in the bound talk) branching into compositional and reasoning-aware benchmark responses; no numeric chart or dated timeline because the bound sources give no correlation values or dates. Diffusion Model Generation: Pre-training, Post-training, and Benchmarking is the source to keep in mind here.

### [SLIDE 7] sl_06_one-target-three-parameterizations-the-sha
**SAY:**
> One target, three parameterizations: the shared engine. One target, three parameterizations: the shared engine: Three generative parameterizations mapped to a single optimal-denoiser target, showing shared loss structure and divergent numerics. Diffusion Models and the Optimal Denoiser is the source to keep in mind here.

### [SLIDE 8] sl_07_the-latent-space-is-not-neutral-local-rule
**SAY:**
> The latent space is not neutral: local rules, global order. The latent space is not neutral: local rules, global order: Latent-space local attraction/repulsion mechanism paired with before/after FID and PSNR gains from SRL. When Local Rules Create Global Order: Self-Organized Representation Learning for Latent Diffusion Models is the source to keep in mind here.

### [SLIDE 9] sl_08_collapsing-the-trajectory-mean-flow-to-one
**SAY:**
> Collapsing the trajectory: mean flow to one-step generation. Collapsing the trajectory: mean flow to one-step generation: Multi-step flow trajectory compressed via mean flow into a single learned jump, extended to Hilbert-space functions. Functional Mean Flow in Hilbert Space is the source to keep in mind here.

### [SLIDE 10] sl_09_reusing-computation-subspace-caching-and-r
**SAY:**
> Reusing computation: subspace caching and real-time decoding. Reusing computation: subspace caching and real-time decoding: DiT sampling loop with subspace feature caching (principal forecast + residual stabilization) feeding a FlashDecoder for real-time output. Forecast the Principal, Stabilize the Residual: Subspace-Aware Feature Caching for Diffusion Transformers is the source to keep in mind here.

### [SLIDE 11] sl_10_grpo-in-plain-language-rewarding-a-group-n
**SAY:**
> GRPO in plain language: scoring samples against their group. GRPO in plain language: scoring samples against their group: GRPO loop: one prompt spawns a group of samples, each scored by a reward, group-relative advantages drive the policy update. Seeing What Matters: Visual Preference Policy Optimization for Visual Generation is the source to keep in mind here.

### [SLIDE 12] sl_11_reshaping-the-reward-from-a-single-sample
**SAY:**
> Reshaping the reward: from a single sample to a whole set. Reshaping the reward: from a single sample to a whole set: Contrasts sample-level GRPO with set-level rewards from DPP-GRPO and identity-diversity GRPO across a generated batch. Diverse Video Generation with Determinantal Point Process-Guided Policy Optimization is the source to keep in mind here.

### [SLIDE 13] sl_12_where-does-the-reward-come-from-self-impro
**SAY:**
> Where does the reward come from? Self-improving preferences. Where does the reward come from? Self-improving preferences: OSPO's internal self-improving loop generating object-centric preference pairs to reduce hallucination without an external reward model. OSPO: Object-Centric Self-Improving Preference Optimization for Text-to-Image Generation is the source to keep in mind here.

### [SLIDE 14] sl_13_making-grpo-efficient-and-honest-for-flow
**SAY:**
> Making GRPO efficient and honest for visual generation. Making GRPO efficient and honest for visual generation: Three GRPO variants placed on axes of training efficiency versus reward robustness for visual generation; only Neighbor GRPO is flow-model specific. Neighbor GRPO: Contrastive ODE Policy Optimization Aligns Flow Models is the source to keep in mind here.

### [SLIDE 15] sl_14_why-text-alone-fails-as-a-machine-control
**SAY:**
> Why text alone struggles as a machine control channel. Why text alone struggles as a machine control channel: Text-instruction editing versus one-example editing across everyday transformations (schematic contrast of the two editing contracts; the bound source gives no reproducible example edits or scores here). Language-Free Generative Editing from One Visual Example is the source to keep in mind here.

### [SLIDE 16] sl_15_preserving-identity-from-multi-subject-ima
**SAY:**
> Preserving identity: from multi-subject images to any video. Preserving identity: from multi-subject images to any video: Identity control from multi-subject image composition to reference-conditioned video (schematic by design: the bound sources supply no licensed example images or frames, so none are reproduced). MultiCrafter: High-Fidelity Multi-Subject Generation via Disentangled Attention and Identity-Aware Preference Alignment is the source to keep in mind here.

### [SLIDE 17] sl_16_disentangled-concepts-and-structured-condi
**SAY:**
> Disentangled concepts and structured conditioning channels. Disentangled concepts and structured conditioning channels: Overloaded single prompt versus separated conditioning channels for concept, geometry, and structure. ConceptPrism: Concept Disentanglement in Personalized Diffusion Models via Residual Token Optimization is the source to keep in mind here.

### [SLIDE 18] sl_17_sliders-and-adaptive-prompts-control-as-a
**SAY:**
> Sliders and adaptive prompts: control as a continuous axis. Sliders and adaptive prompts: control as a continuous axis: Continuous control axes: edit strength via token adapters and adaptive prompt refinement at inference. Slider Edit: Continuous Image Editing with Fine-Grain Instruction Control is the source to keep in mind here.

### [SLIDE 19] sl_18_long-video-is-a-memory-problem-not-just-a
**SAY:**
> Long video is a memory problem, not just a scaling problem. Long video is a memory problem, not just a scaling problem: Two long-video strategies: multimodal conditioning for consistency versus coarse-to-fine frame-rate densification over a fixed blueprint (schematic by design: the bound sources supply no licensed example images or frames, so none are reproduced). Narrative Weaver: Towards Controllable Long-Range Visual Consistency with Multi-Modal Conditioning is the source to keep in mind here.

### [SLIDE 20] sl_19_making-motion-obey-physics-without-retrain
**SAY:**
> Making motion obey physics without retraining the generator. Making motion obey physics without retraining the generator: PSIVG pipeline: template video, 4D perception, physical simulation, then simulator-guided generation with no retraining (schematic by design: the bound sources supply no licensed example images or frames, so none are reproduced). Physical Simulator In-the-Loop Video Generation is the source to keep in mind here.

### [SLIDE 21] sl_20_test-time-self-improvement-agents-that-ref
**SAY:**
> Test-time self-improvement: agents that refine their own video. Test-time self-improvement: agents that refine their own video: VISTA's six-step multi-agent loop cycling between generation, critique across modalities, and re-generation at inference. VISTA: A Test-Time Self-Improving Video Generation Agent is the source to keep in mind here.

### [SLIDE 22] sl_21_toward-holistic-digital-humans-across-text
**SAY:**
> Toward holistic digital humans in one unified model. Toward holistic digital humans in one unified model: Unified digital-human model consuming and coherently generating text, audio, motion, and visual streams under shared identity state. Archon: A Unified Multimodal Model for Holistic Digital Human Generation is the source to keep in mind here.

### [SLIDE 23] sl_22_anonymization-as-generation-rewriting-sens
**SAY:**
> Anonymization as generation: rewriting sensitive regions in place. Anonymization as generation: rewriting sensitive regions in place: Unsafe2Safe pipeline: privacy detection feeds region-localized diffusion rewriting, evaluated against dual failure axes of anonymization strength and retained u. Unsafe2Safe: Controllable Image Anonymization for Downstream Utility is the source to keep in mind here.

### [SLIDE 24] sl_23_cross-modal-jailbreaks-when-image-and-text
**SAY:**
> Cross-modal jailbreaks: when image and text combine into harm. Cross-modal jailbreaks: when image and text combine into harm: RunawayEvil attack path: coordinated text jailbreak instructions and image tampering are fed together to an I2V generator to bypass its cross-modal safety checks and produce unsafe video. RunawayEvil: Jailbreaking the Image-to-Video Generative Models is the source to keep in mind here.

### [SLIDE 25] sl_24_watermarking-that-survives-visual-paraphra
**SAY:**
> Watermarking that survives visual paraphrasing attacks. Watermarking that survives visual paraphrasing attacks: PECCAVI watermarking flow: distortion-free embedding survives a visual paraphrasing attack that defeats brittle prior watermarks, preserving provenance detection. PECCVAI: Overcoming the Brittleness of AI Image Watermarking Under Visual Paraphrasing Attacks is the source to keep in mind here.

### [SLIDE 26] s-resources
**SAY:**
> Sources & further reading. Prepared by Nikolaos Vasiloglou.
