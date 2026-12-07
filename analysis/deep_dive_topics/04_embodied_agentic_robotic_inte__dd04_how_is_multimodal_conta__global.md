## Answer

Multimodal contact sensing (tactile, force, vibration) is being integrated into Vision-Language-Action (VLA) models primarily through **decoupled dual-stream architectures** and **adaptive gating mechanisms**. This approach reconciles the high latency of language-driven reasoning with the need for high-frequency physical reaction by separating "slow" semantic reasoning from "fast" reflexive control.

**1. Architectural Decoupling (The "Fast/Slow" Solution)**
Current VLAs are brittle in contact-rich tasks because they rely on slow, autoregressive reasoning that cannot react to rapid physical changes (e.g., a slipping object). To solve this, recent works like **AT-VLA** and **ForceVLA2** introduce dual-stream systems:
*   **Slow Stream:** Handles visual-language reasoning and high-level task planning.
*   **Fast Stream:** Processes high-frequency tactile/force signals to generate immediate motor corrections without waiting for the LLM.

**2. Adaptive Injection vs. Continuous Fusion**
Rather than forcing tactile data into the main transformer at every step (which interferes with pretrained visual representations), models use **adaptive gating**:
*   **AT-VLA** uses a "Tactile Gate" that only injects tactile tokens into the Action Expert when contact is detected. This preserves the pretrained VLA’s semantic knowledge while allowing rapid reaction only when necessary.
*   **ForceVLA2** treats force not just as passive perception but as an **active control signal**, enabling hybrid force-position control for precise contact-rich manipulation.

**3. Data and Sensing Modalities**
The integration is supported by new datasets like **Hoi!**, which provide temporally and spatially aligned multimodal sequences including RGB-D, end-effector forces, and tactile data. This allows models to learn the correlation between visual appearance and physical interaction forces.

## Evidence

### AT-VLA: Adaptive Tactile Injection

**Summary:** AT-VLA addresses the interference of tactile feedback with pretrained visual representations by using an adaptive gate. It decouples the system into a slow stream for semantic reasoning and a fast stream for tactile reaction, ensuring that tactile data is only injected when contact occurs.

**Source Details:**
- Presentation: "ATVA: Adaptive Tactile-Visual Attention for Contact-Rich Manipulation"
- Presentation ID: JA7X0mW2M3Q
- Timestamp: 475.44-593.43s (Qualitative demos), 237.20-356.23s (Architecture/Latency), 119.28-237.19s (Interference problem)
- Type: [LOCAL]

**Verbatim Quote:**
> "VA inference is relative slow because of the huge parameters and it involves large scale visual language reasoning. By the time the model finishes reasoning, the physical interaction may already have changed. So even if the model understand the tactile feedback and can predict an accurate uh action adjustion it may still fail because the reaction comes too late. So this motivates us over next component which is tactile reaction due stream. The key idea here is to decouple reasoning from reaction. We designed two streams of different operating frequencies."

> "The real problem here is how can we add tile feedback only when it is useful and in a way that does not destroy what the portrained VA already knows and our core idea is simple do not inject tactile feedback all the time inject it only upon contact"

### ForceVLA2: Hybrid Force-Position Control

**Summary:** ForceVLA2 extends the $\pi_0$ framework by incorporating force inputs to improve contact-rich manipulation accuracy. It treats force as an active control signal rather than a passive perceptual input, allowing for adaptive regulation of force during manipulation.

**Source Details:**
- Presentation: "ForceVLA2: Unleashing Hybrid Force-Position Control with Force Awareness for Contact-Rich Manipulation"
- Presentation ID: EYLV2Is5fhU
- Timestamp: 0.00-0.00s (Intro/Problem Statement)
- Type: [LOCAL]

**Verbatim Quote:**
> "Existing vision language action, VLA, models fall short in contact rich tasks. They lack the fine-grained reasoning required for physical interactions and typically treat force merely as a passive perceptual input rather than an active control signal. Consequently, they cannot adaptively regulate force during manipulation."

### Hoi! Dataset: Multimodal Force-Grounded Data

**Summary:** The Hoi! dataset bridges the gap in physical manipulation data by providing aligned multimodal sequences that include visual streams (RGB-D) and physical signals (forces, tactile data, 3D structure), enabling the training of force-grounded policies.

**Source Details:**
- Presentation: "Hoi! - A Multimodal Dataset for Force-Grounded, Cross-View Articulated Manipulation"
- Presentation ID: sNxGsuRC0p0
- Timestamp: 0.00-261.00s
- Type: [LOCAL]

**Verbatim Quote:**
> "Robots that interact with the physical world need to both see and feel, yet existing vision datasets don't capture physical signals. Our goal is to bridge that gap. We present a dataset that captures articulated object interactions from multiple viewpoints simultaneously... and pairs those visual streams with rich physical signals, RGBD, end-effector forces, tactile data, and 3D structure."

### TRM-VLA: Sparse Reasoning for Latency Reduction

**Summary:** TRM-VLA reduces reasoning overhead by reasoning sparsely at key moments and maintaining memory across time, rather than performing frame-wise reasoning, which helps mitigate latency issues in dynamic environments.

**Source Details:**
- Presentation: "TRM-VLA: Temporal-Aware Chain-of-Thought Reasoning and Memorization for Vision-Language-Action Models"
- Presentation ID: OquhEc_4hkI
- Timestamp: 358.04-382.44s
- Type: [LOCAL]

**Verbatim Quote:**
> "reasoning in in robotic manipulation should not be independent and frame-wise. Instead, a VLA model should reason sparsely at key moments and maintain memory across time. With this design, TRM VLA achieves stronger performance and significantly reduced reasoning overhead."

## Tensions And Caveats

1.  **Interference with Pretrained Priors:** Injecting tactile tokens directly into the main transformer can interfere with pretrained visual-language representations, causing attention distributions to shift away from relevant objects (e.g., the handle of a drawer) [Evidence #21]. This necessitates the "adaptive injection" strategy rather than continuous fusion.
2.  **Latency vs. Accuracy Trade-off:** While decoupling allows for fast reaction, the "slow" stream still suffers from the inherent latency of large language models. If the physical environment changes faster than the slow stream can update, the robot may still fail, even with a fast reflex stream [Evidence #17].
3.  **Data Scarcity:** Most existing video datasets lack integrated multimodal physical signals (forces/tactile). The field is currently dependent on specialized datasets like Hoi! and ForceMimic to train these hybrid models, limiting generalizability [Evidence #11, #23].
4.  **Computational Cost:** Dual-stream architectures and hybrid force-position control increase the computational burden. While diffusion-based and flow-based methods accelerate action generation, adding tactile encoders and gating mechanisms adds complexity to the inference pipeline [Evidence #5, #9].

## Slide Implications

*   **Slide 1: The Latency Problem in Contact-Rich Manipulation**
*   *Key Point:* VLAs are brittle because LLM reasoning is too slow for dynamic physical interactions.
*   *Evidence:* AT-VLA presentation (475s-593s).
*   *Visual:* Diagram showing "Slow Reasoning" vs. "Fast Physical Change."

*   **Slide 2: Solution: Decoupled Dual-Stream Architecture**
*   *Key Point:* Separate "Slow" semantic reasoning from "Fast" tactile reaction.
*   *Evidence:* AT-VLA (237s-356s), ForceVLA2 (0s-0s).
*   *Visual:* AT-VLA architecture diagram showing Fast/Slow streams and Tactile Gate.

*   **Slide 3: Adaptive Tactile Injection**
*   *Key Point:* Do not inject tactile data continuously; use a gate to inject only upon contact to preserve pretrained visual priors.
*   *Evidence:* AT-VLA (119s-237s).
*   *Visual:* Attention map comparison: "Without Tactile" (focused on handle) vs. "With Continuous Tactile" (distorted attention).

*   **Slide 4: Force as Active Control, Not Just Perception**
*   *Key Point:* ForceVLA2 treats force as an active control signal for hybrid force-position control, enabling precise contact-rich tasks.
*   *Evidence:* ForceVLA2 (0s-0s).
*   *Visual:* ForceVLA2 performance comparison on contact-rich tasks.

*   **Slide 5: Data Foundation: Hoi! Dataset**
*   *Key Point:* Training requires aligned multimodal data (RGB-D + Force + Tactile).
*   *Evidence:* Hoi! Presentation (0s-261s).
*   *Visual:* Hoi! dataset sample showing synchronized visual and force/tactile streams.
