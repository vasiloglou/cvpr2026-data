# Structured Presenter Script

### [SLIDE 1] sl_01_trust-safety-security-provenance-and-adver
**SAY:**
> Trust, Safety, Security, Provenance, and Adversarial Robustness. Trust, Safety, Security, Provenance, and Adversarial Robustness: title cover by design; the thesis is carried by the opening narration, not a drawn map. SALMUBench: A Benchmark for Sensitive Association-Level Multimodal Unlearning is the source to keep in mind here.

### [SLIDE 2] s-events
**SAY:**
> What this talk draws on. Prepared by Nikolaos Vasiloglou. SALMUBench: A Benchmark for Sensitive Association-Level Multimodal Unlearning is the source to keep in mind here.

### [SLIDE 3] sl_02_the-illusion-of-erasure-forgetting-is-not
**SAY:**
> The illusion of erasure: forgetting is not deletion. The illusion of erasure: forgetting is not deletion: Compares three ways to check an unlearning claim: a known-prompt refusal check, the SALMUBench benchmark, and the pH-Strips baseline. SALMUBench: A Benchmark for Sensitive Association-Level Multimodal Unlearning is the source to keep in mind here.

### [SLIDE 4] sl_03_deleting-a-concept-without-breaking-everyt
**SAY:**
> Deleting a concept without breaking everything else. Deleting a concept without breaking everything else: Shows how a target concept is entangled with retained concepts and how geometric or alignment-aware constraints attempt clean removal. Unlearning without Forgetting: Securely Removing Targeted Concepts from Large-Scale Vision-Language Open-Vocabulary Detectors is the source to keep in mind here.

### [SLIDE 5] sl_04_fix-it-at-the-representation-not-the-respo
**SAY:**
> Fix it at the representation, not the response. Fix it at the representation, not the response: Maps intervention depth (response vs representation) against robustness to adversarial query change and retraining cost. A provably optimal method for unlearning representations via neural collapse is the source to keep in mind here.

### [SLIDE 6] sl_05_why-trustworthy-vision-keeps-breaking-the
**SAY:**
> Why trustworthy vision keeps breaking: the adaptive gap. Why trustworthy vision keeps breaking: the adaptive gap: A matrix of interventions against attacker degrees of freedom (query, modality, viewpoint) marking where each holds or breaks. SALMUBench: A Benchmark for Sensitive Association-Level Multimodal Unlearning is the source to keep in mind here.

### [SLIDE 7] sl_06_the-image-was-never-the-whole-attack-surfa
**SAY:**
> The image was never the whole attack surface. The image was never the whole attack surface: Attack progression from perturbed image to video-driven jailbreak and temporal composition, showing where framewise filters fail to observe intent. Breaking Multimodal LLM Safety via Video-Driven Prompting is the source to keep in mind here.

### [SLIDE 8] sl_07_attacks-moved-into-light-geometry-and-view
**SAY:**
> Attacks moved into light, geometry, and viewpoint. Attacks moved into light, geometry, and viewpoint: Physical and 3D attack vectors mapped against the environmental variable they exploit and why digital-only defenses miss them. Shedding Light on VLN Robustness: A Black-box Framework for Indoor Lighting-based Adversarial Attack is the source to keep in mind here.

### [SLIDE 9] sl_08_backdoors-move-the-attack-upstream-into-th
**SAY:**
> Backdoors move the attack upstream into the model. Backdoors move the attack upstream into the model: Two upstream backdoor paths: a diffusion model propagating via synthetic augmentation, and a poisoned RAG knowledge base, both bypassing input filters. Unleashing Stealthy Backdoor Pandemic by Infecting a Single Diffusion Model is the source to keep in mind here.

### [SLIDE 10] sl_09_one-expanded-threat-model-five-channels-de
**SAY:**
> One expanded threat model, four channels defenders must watch. One expanded threat model, four channels defenders must watch: A radial map of four attack channels around a defended system, showing which named work occupies each and where single-checkpoint filters go blind. Breaking Multimodal LLM Safety via Video-Driven Prompting is the source to keep in mind here.

### [SLIDE 11] sl_10_steering-safety-in-the-null-space-of-capab
**SAY:**
> Steering safety in the null space of capability. Steering safety in the null space of capability: Activation vector decomposed into utility-bearing directions and an orthogonal null space, with safety steering applied only in the null space. Principled Steering via Null-space Projection for Jailbreak Defense in Vision-Language Models is the source to keep in mind here.

### [SLIDE 12] sl_11_micro-regional-shields-hardening-the-pixel
**SAY:**
> Micro-regional shields: hardening the pixels you control. Micro-regional shields: hardening the pixels you control: Image with a micro-region (logo) hardened by adversarial training, acting as a localized defensive surface against jailbreak prompts. SafeLogo: Turning Your Logos into Jailbreak Shields via Micro-Regional Adversarial Training is the source to keep in mind here.

### [SLIDE 13] sl_12_the-geometry-of-robustness-curvature-meets
**SAY:**
> The geometry of robustness: curvature meets manifold alignment. The geometry of robustness: curvature meets manifold alignment: Hub map: two geometric levers (curvature, manifold alignment) feed GRACE fine-tuning, aimed at all three trade-off axes: ID accuracy, OOD generalization, adversarial robustness. The Geometry of Robustness: Optimizing Loss Landscape Curvature and Feature Manifold Alignment for Robust Finetuning of Vision-Language Models is the source to keep in mind here.

### [SLIDE 14] sl_13_test-time-defense-and-the-myth-of-purifica
**SAY:**
> Test-time defense meets purification-resistant attacks. Test-time defense meets purification-resistant attacks: Two uses of transformations: energy-guided test-time correction pulling inputs to a benign region, versus PureProof attacks engineered to persist through purification. A Provable Energy-Guided Test-Time Defense Boosting Adversarial Robustness of Large Vision-Language Models is the source to keep in mind here.

### [SLIDE 15] sl_14_certification-and-transferability-the-oute
**SAY:**
> Certification and transferability: the outer bounds of guarantees. Certification and transferability: the outer bounds of guarantees: Spectrum of guarantee strength: formal verification (provable, narrow) versus empirical robustness against transferable attacks (broad, unproven), each mapped to its threat model. Lipschitz Optimization for Formal Verification of Homographies is the source to keep in mind here.

### [SLIDE 16] sl_15_why-one-watermark-is-never-enough
**SAY:**
> Why one watermark is never enough. Why one watermark is never enough: A watermarked image passing through two removal attacks (novel-view synthesis, visual paraphrasing) that strip the mark while preserving semantics. RAVEN: Erasing Invisible Watermarks via Novel View Synthesis is the source to keep in mind here.

### [SLIDE 17] sl_16_attribution-naming-the-generator-without-t
**SAY:**
> Attribution: naming the generator behind the content. Attribution: naming the generator behind the content: Two attribution approaches contrasted by target (artifact vs model), access (sample vs query), and signal type. SWIFT: Sliding Window Reconstruction for Few-Shot Training-Free Generated Video Attribution is the source to keep in mind here.

### [SLIDE 18] sl_17_ownership-signals-embedding-evidence-befor
**SAY:**
> Ownership signals: embedding evidence before abuse. Ownership signals: embedding evidence before abuse: Two proactive ownership pipelines: null-space optical mark at capture with tamper localization, and dual-injection trigger images that query suspect MLLM derivatives. NOWA: Null-space Optical Watermark for Invisible Capture Fingerprinting and Tamper Localization is the source to keep in mind here.

### [SLIDE 19] sl_18_provenance-as-a-redundant-stack-not-a-sing
**SAY:**
> Provenance as a redundant stack, not a single check. Provenance as a redundant stack, not a single check: A layered stack where each provenance signal is paired with the specific removal attack it survives or fails, showing coverage overlap. SWIFT: Sliding Window Reconstruction for Few-Shot Training-Free Generated Video Attribution is the source to keep in mind here.

### [SLIDE 20] sl_19_ood-detection-at-two-scales-whole-images-a
**SAY:**
> OOD detection at two scales: whole images and single objects. OOD detection at two scales: whole images and single objects: Two-scale OOD pipeline where object-level region features and image-level context feed a shared cross-context attention module producing a unified OOD score. UNI-OOD: Unified Object- and Image-level Out-of-Distribution Detection via Cross-Context Attentive Vision-Language Modeling is the source to keep in mind here.

### [SLIDE 21] sl_20_the-hidden-calibration-traps-in-vision-lan
**SAY:**
> The hidden calibration traps in vision-language OOD scoring. The hidden calibration traps in vision-language OOD scoring: Contrasts well-chosen vs poorly-chosen negative texts and similar vs dissimilar artifacts, showing which combinations yield reliable versus failing OOD scores. Mind the Way You Select Negative Texts: Pursuing the Distance Consistency in OOD Detection with VLMs is the source to keep in mind here.

### [SLIDE 22] sl_21_grounded-forensics-reasoning-must-be-tied
**SAY:**
> Grounded forensics: reasoning must be tied to visible evidence. Grounded forensics: reasoning must be tied to visible evidence: Forensic pipeline where a deepfake detector's verdict and explanation are checked for visual grounding by an MLLM judge, gating between trusted output and abstention. Pixels Don't Lie (But Your Detector Might): Bootstrapping MLLM-as-a-Judge for Trustworthy Deepfake Detection and Reasoning Supervision is the source to keep in mind here.

### [SLIDE 23] sl_22_faithful-explanations-from-plausible-stori
**SAY:**
> Faithful explanations: from plausible stories to mechanism. Faithful explanations: from plausible stories to mechanism: Pipeline contrasting a post-hoc heatmap that rationalizes a decision against sparse-autoencoder concept traces, plus an intervention test this deck proposes as an added check. Faithful Concept Traces for Explaining Neural Network Decisions is the source to keep in mind here.

### [SLIDE 24] sl_23_shared-autonomy-keeping-a-capable-human-in
**SAY:**
> Shared autonomy: keeping a capable human in the loop. Shared autonomy: keeping a capable human in the loop: Shared-autonomy split where the human gives high-level instructions, the AI handles low-level control, and a takeover check on collision risk or instruction compliance returns control to the human. AURA: Multi-modal Shared Autonomy for Urban Navigation is the source to keep in mind here.

### [SLIDE 25] sl_24_trust-is-a-system-property-not-a-single-mo
**SAY:**
> Trust is a system property, not a single model score. Trust is a system property, not a single model score: Two-axis map showing explanation faithfulness against control allocation, placing each cited work on the one axis it addresses, with the combined region as this deck's proposal. Faithful Concept Traces for Explaining Neural Network Decisions is the source to keep in mind here.

### [SLIDE 26] s-resources
**SAY:**
> Sources & further reading. Prepared by Nikolaos Vasiloglou.
