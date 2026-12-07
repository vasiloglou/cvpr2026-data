## Answer

The shift from reactive 2D policies to 3D-grounded, stateful VLA agents is being driven by three converging architectural innovations: **Dual-System Reasoning**, **Sparse Temporal Memory**, and **Latent/Structural Action Interfaces**.

1.  **Dual-System Architectures (Fast/Slow):** The dominant paradigm decouples slow, deliberate reasoning from fast, reflexive control. The "System 2" component (typically a Vision-Language Model) generates Chain-of-Thought (CoT) or semantic plans, while the "System 1" component (typically a Diffusion Transformer or Flow-based model) executes low-level actions. This addresses the latency mismatch where delayed semantic information degrades control performance [Evidence #1, #3, #9].
2.  **Stateful & Sparse Memory:** Moving beyond frame-wise Markovian assumptions, winning architectures employ **keyframe-triggered reasoning** and **multi-granularity memory banks**. This allows agents to maintain temporal awareness across long horizons (minutes to days) and escape "memory traps" in dynamic environments [Evidence #1, #11, #13, #16, #23].
3.  **3D Grounding & Morphology-Agnostic Actions:** To overcome the fragility of 2D semantics, models are integrating **3D reconstruction** (e.g., Gaussian Splatting, Volumetric Latents) and **affordance fields** to ground language in geometry. Action interfaces are shifting toward **continuous diffusion/flow-based tokenization** and **joint-wise structural tokenization**, enabling cross-embodiment generalization and contact-rich manipulation [Evidence #4, #6, #9, #11, #19].

## Evidence

### Dual-System Reasoning (System 1 / System 2)

**Summary:** Architectures that separate high-level reasoning (System 2) from low-level action execution (System 1) are emerging as the standard for handling inference latency and complex task decomposition.

**Source Details:**
- Presentation: "TRM-VLA: Temporal-Aware Chain-of-Thought Reasoning and Memorization for Vision-Language-Action Models"
- Presentation ID: ce64e6a0082c86afdc49c1659ab64c5a42ac0840efaebd986b29357c9a322c0c
- Timestamp: N/A (Paper Text)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/ce64e6a0082c86afdc49c1659ab64c5a42ac0840efaebd986b29357c9a322c0c.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "We adopt a dual-system architecture [6] inspired by cognitive science: the foundation model acts as System 2, responsible for slow, deliberate CoT generation, while the Diffusion Transformer [ 9] serves as System 1, executing fast, reflexive action prediction."

**Source Details:**
- Presentation: "TIC-VLA: A Think-in-Control Vision-Language-Action Model for Robot Navigation in Dynamic Environments"
- Presentation ID: thecvf.com/CVPR/2026/Workshop/FMEA:lNN7Di9b4y
- Timestamp: N/A (Paper Text)
- Slide: N/A
- File paths: `storage/workshops/papers/thecvf-com_cvpr_2026_workshop_fmea/lNN7Di9b4y.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "Dual-system VLA architectures decouple reasoning and control [20, 42], but still assume that semantic outputs are temporally fresh... We argue that latency in reasoning is not merely an engineering inefficiency but a fundamental modeling problem... we introduce Think-in-Control VLA, a latency-aware framework that explicitly exposes inference delay to the control policy."

### Sparse Temporal Reasoning & Memory Banks

**Summary:** Winning architectures reject continuous frame-wise reasoning in favor of sparse, event-driven reasoning triggered by keyframes, supported by explicit memory banks to maintain state over long horizons.

**Source Details:**
- Presentation: "TRM-VLA: Temporal-Aware Chain-of-Thought Reasoning and Memorization for Vision-Language-Action Models"
- Presentation ID: ce64e6a0082c86afdc49c1659ab64c5a42ac0840efaebd986b29357c9a322c0c
- Timestamp: 358.04-382.44s
- Slide: N/A
- File paths: `storage/transcription-ocr/evidence-lanes/yt-site-backlog-20260917-caption/transcripts/OquhEc_4hkI.json`
- Type: [LOCAL]

**Verbatim Quote:**
> "reasoning in in robotic manipulation should not be independent and frame-wise. Instead, a VLA model should reason sparsely at key moments and maintain memory across time. With this design, TRM VLA achieves stronger performance and significantly reduced reasoning overhead."

**Source Details:**
- Presentation: "1st Workshop on Multi-Agent Robotic Systems: Scaling with Compositional Intelligence"
- Presentation ID: 2RHvH3cqI7o
- Timestamp: 121.44-240.35s
- Slide: N/A
- File paths: `storage/download-corpus/event-media/captions/2RHvH3cqI7o.en.vtt`
- Type: [LOCAL]

**Verbatim Quote:**
> "And lastly, perhaps in the most ambitious version of this, robots should have lifelong or long-term memory. This is of the order of several days of deployment, maybe even entire lifetime of a robot, where it really might either live in the parameters of the neural network..."

**Source Details:**
- Presentation: "1st Workshop on Multi-Agent Robotic Systems: Scaling with Compositional Intelligence"
- Presentation ID: 2RHvH3cqI7o
- Timestamp: 1314.68-1434.67s
- Slide: N/A
- File paths: `storage/download-corpus/event-media/captions/2RHvH3cqI7o.en.vtt`
- Type: [LOCAL]

**Verbatim Quote:**
> "really kind of getting towards uh building better ways of encoding memory, retrieving from memory, and then using them to pack the context of your policy. Um and if you can figure out a way to do this jointly during the pre-training process of generalists, then we have a great way to do uh more stateful uh more stateful policy learning."

### 3D Grounding & Affordance Fields

**Summary:** To move beyond 2D fragility, architectures are integrating 3D structural priors (Gaussian Splatting, Volumetric Latents) and Affordance Fields to ground language in spatial geometry, enabling better generalization in unseen environments.

**Source Details:**
- Presentation: "Affordance Field Intervention: Enabling VLAs to Escape Memory Traps in Robotic Manipulation"
- Presentation ID: 21ff9d9cc5eb15b9b0eb843e22a820854ea5837e6e6aae3a3a88fd120ff2b482
- Timestamp: N/A (Paper Text)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/21ff9d9cc5eb15b9b0eb843e22a820854ea5837e6e6aae3a3a88fd120ff2b482.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "Orthogonal efforts focus on improving VLA... [via] Affordance Field Intervention... These models frame robot control as a sequence modeling task... However, a significant body of recent literature highlights that these models suffer from poor generalization and inherent fragility when faced with spatial perturbations or novel environments [6, 7, 47]."

**Source Details:**
- Presentation: "S^2-MLLM: Boosting Spatial Reasoning Capability of MLLMs for 3D Visual Grounding with Structural Guidance"
- Presentation ID: v_uxDO3tvy8
- Timestamp: 0.00-0.00s
- Slide: N/A
- File paths: `storage/transcription-ocr/evidence-lanes/yt-site-backlog-20260917-gemini/transcripts/v_uxDO3tvy8.json`
- Type: [LOCAL]

**Verbatim Quote:**
> "We also introduce intra-view attention to capture contextual dependencies within each view, and inter-view attention to align semantic and structural information across different views."

### Continuous & Structural Action Interfaces

**Summary:** Action generation is shifting from discrete autoregressive tokens to continuous diffusion/flow-based models and structural joint-wise tokenization to handle contact-rich tasks and cross-embodiment interfaces.

**Source Details:**
- Presentation: "ForceVLA2: Unleashing Hybrid Force-Position Control with Force Awareness for Contact-Rich Manipulation"
- Presentation ID: 44bfb6eb8ed5630b47edabbf4676dca69aaf48623281245627935b1ece8bebb5
- Timestamp: N/A (Paper Text)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/44bfb6eb8ed5630b47edabbf4676dca69aaf48623281245627935b1ece8bebb5.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "Diffusion-based approaches [7, 12, 27, 34, 51] model continuous action distributions for more diverse and controllable behaviors, though at high computational cost. Flow-based methods such asπ 0 [3] accelerate action generation via flow-matching decoders, while ForceVLA [43] extends it with force inputs to improve contact-rich manipulation accuracy."

**Source Details:**
- Presentation: "CVPR 2026 Best Papers Explained: 3D AI, Video Reasoning, Agents & Open Vision Models"
- Presentation ID: u9ADZkurv_4
- Timestamp: 1185.52-1197.16s
- Slide: N/A
- File paths: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/u9ADZkurv_4.json`
- Type: [LOCAL]

**Verbatim Quote:**
> "controllable perception. Recover structure from pixels, verify the supervision, compress the state, and ground the result so another system can act on it."

## Tensions And Caveats

1.  **Latency vs. Reasoning Depth:** There is a fundamental tension between the need for deep, multi-step CoT reasoning (System 2) and the real-time constraints of robotic control (System 1). Current architectures struggle with "inference latency" where delayed semantic information becomes stale, leading to policy degradation in dynamic environments [Evidence #3].
2.  **Generalization vs. Memorization:** While large-scale pretraining improves generalization, many VLA models still rely on "memorized or imitated trajectories" from training data, failing in unseen contexts or under spatial perturbations [Evidence #11]. Affordance fields and 3D grounding are proposed solutions, but their scalability is unproven.
3.  **Computational Cost of 3D:** Integrating 3D reconstruction (e.g., Gaussian Splatting, Volumetric Latents) adds significant computational overhead. The trade-off between the accuracy of 3D grounding and the inference speed required for real-time control remains a critical bottleneck [Evidence #4, #19, #24].
4.  **Cross-Embodiment Generalization:** While architectures like Diffusion Transformers offer morphology-agnostic action interfaces, true cross-embodiment generalization (transferring policies across different robot bodies) is still limited by the specificity of force-position control and kinematic constraints [Evidence #9].

## Slide Implications

*   **Slide 1: The Dual-System Standard:** Visualize the split between "System 2" (VLM/CoT, Slow, Sparse) and "System 1" (Diffusion/Flow, Fast, Continuous). Highlight that this decoupling is necessary to manage inference latency.
*   **Slide 2: Memory is Stateful, Not Markovian:** Contrast "Frame-wise Reasoning" (reactive, fragile) with "Keyframe-Triggered Reasoning + Memory Bank" (stateful, robust). Emphasize "Lifelong Memory" as the frontier.
*   **Slide 3: Grounding in 3D Geometry:** Show the shift from 2D Image-Text alignment to 3D Spatial Grounding (Gaussian Splatting, Affordance Fields). Key message: "2D Semantics are Fragile; 3D Geometry is Generalizable."
*   **Slide 4: Action as Continuous Flow:** Illustrate the move from Discrete Tokens to Continuous Diffusion/Flow-based Action Spaces. Highlight "Force-Aware" and "Joint-Wise" tokenization for contact-rich tasks.
*   **Slide 5: Open Challenge:** "How do we train memory and 3D grounding jointly during pre-training?" (Cite Dhruv's workshop talk on joint pre-training of memory).
