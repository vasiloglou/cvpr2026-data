## Answer

Multimodal contact sensing (force, tactile, vibration) is integrated into Vision-Language-Action (VLA) models primarily through **decoupled fast/slow architectures** and **hybrid control loops** to reconcile high-frequency physical feedback with the high-latency reasoning of large language models.

1.  **Decoupling Reaction from Reasoning:** The dominant architectural solution is separating the "slow" language-driven planning from the "fast" reactive control. **ImplicitRDP** utilizes a "Structural Slow-Fast Learning" approach, using causal attention to process low-frequency visual tokens (planning) and high-frequency force tokens (reactive control) within a single action chunk, allowing closed-loop control without waiting for LLM inference.
2.  **Force as Active Control Signal:** **ForceVLA2** addresses the brittleness of purely visual policies by treating force not just as passive perception, but as an *active control signal*. It employs hybrid force-position control, enabling the robot to adaptively regulate contact forces during manipulation tasks (e.g., assembly, cleaning) where visual feedback alone is insufficient.
3.  **Tactile Injection:** **AT-VLA** (Adaptive Tactile Injection) enhances feedback reaction by dynamically injecting tactile data into the VLA architecture, improving robustness in contact-rich scenarios.
4.  **Vibration Sensing:** While less integrated into core VLAs in this corpus, **structural vibration sensing** is identified as a complementary, privacy-preserving modality for gait and motion recognition, bridging the gap when visual sensors fail due to occlusion.

## Evidence

### ImplicitRDP: Structural Slow-Fast Learning

**Summary:** ImplicitRDP proposes an end-to-end visual-force diffusion policy that unifies visual planning and reactive force control. It solves the latency mismatch by using causal attention to process low-frequency visual tokens and high-frequency force tokens separately within an action chunk.

**Source Details:**
- Presentation: ImplicitRDP: An End-to-End Visual-Force Diffusion Policy with Structural Slow-Fast Learning
- Presentation ID: implicitrdp_cvpr2026
- Timestamp: N/A (Paper Abstract)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/edc03743f4f505b76b7aef46fcf6c1b423e84d67b21a35fbe1daa8e009087a95.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "Contact-rich manipulation requires combining global visual context with local force feedback. We propose ImplicitRDP, an end-to-end visual-force diffusion policy that unifies visual planning and reactive force control in a single network. Our Structural Slow-Fast Learning uses causal attention to process low-frequency visual tokens and high-frequency force tokens for closed-loop control within an action chunk."

### ForceVLA2: Hybrid Force-Position Control

**Summary:** ForceVLA2 extends the $\pi_0$ framework to address the lack of physical dynamics reasoning in current VLAs. It treats force as an active control signal rather than a passive input, enabling adaptive regulation of force during contact-rich tasks.

**Source Details:**
- Presentation: ForceVLA2: Unleashing Hybrid Force-Position Control with Force Awareness for Contact-Rich Manipulation
- Presentation ID: forcevla2_cvpr2026
- Timestamp: 0.00-0.00s
- Slide: N/A
- File paths: `storage/transcription-ocr/evidence-lanes/yt-site-backlog-20260917-gemini/transcripts/EYLV2Is5fhU.json`
- Type: [LOCAL]

**Verbatim Quote:**
> "Existing vision language action, VLA, models fall short in contact rich tasks. They lack the fine-grained reasoning required for physical interactions and typically treat force merely as a passive perceptual input rather than an active control signal. Consequently, they cannot adaptively regulate force during manipulation."

### AT-VLA: Adaptive Tactile Injection

**Summary:** AT-VLA focuses on enhancing feedback reaction in VLA models through adaptive tactile injection, addressing the brittleness of visual-only policies under physical perturbation.

**Source Details:**
- Presentation: AT-VLA: Adaptive Tactile Injection for Enhanced Feedback Reaction in Vision-Language-Action Models
- Presentation ID: at_vla_cvpr2026
- Timestamp: N/A (Paper Reference)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/1a9c308f58242b821db083a61f2f12c6e6dd5e6bd933bc2e494db12588ac3d17.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "AT-VLA: Adaptive Tactile Injection for Enhanced Feedback Reaction in Vision-Language-Action Models"

### ManiFeel: Visuotactile Policy Learning

**Summary:** ManiFeel highlights that supervised visuomotor policies struggle in confined spaces or low-light conditions, necessitating tactile feedback. It benchmarks visuotactile policies, noting that visual feedback is often used for coarse localization while tactile sensing is critical for fine contact adjustment.

**Source Details:**
- Presentation: ManiFeel: Benchmarking and Understanding Visuotactile Manipulation Policy Learning
- Presentation ID: manifeel_cvpr2026
- Timestamp: N/A (Workshop Paper)
- Slide: N/A
- File paths: `storage/workshops/papers/thecvf-com_cvpr_2026_workshop_sos/f6eOLa6gOO.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "In such tasks, improvements in vision-only performance often translate proportionally to gains in visuotactile policies. In contrast, exploration tasks, including object search and ball sorting, depend more on tactile sensing for object recognition and classification under occluded or low-light conditions."

### Structural Vibration Sensing

**Summary:** Structural vibrations induced by footsteps offer a complementary, privacy-preserving signal to vision for gait recognition, particularly when visual sensors fail due to occlusion.

**Source Details:**
- Presentation: When One Sense Fails: Towards Multi-Modal Gait Recognition Framework Bridging Vision and Structural Vibration Sensing
- Presentation ID: gait_vibration_cvpr2026
- Timestamp: N/A (Workshop Paper)
- Slide: N/A
- File paths: `storage/workshops/papers/thecvf-com_cvpr_2026_workshop_biometrics/iROKAEFmq6.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "Structural vibrations induced by footsteps offer a complementary signal that is inherently privacy-preserving, but this modality still lacks the benchmarks and principled fusion strategies necessary for real-world use."

## Tensions And Caveats

1.  **Architectural Complexity vs. Latency:** Integrating high-frequency force/tactile data (300 Hz in ForceVLA2) into discrete language models is architecturally difficult. The "slow-fast" decoupling (ImplicitRDP) adds complexity to the attention mechanism, requiring careful design to ensure the "fast" loop does not interfere with the "slow" reasoning tokens.
2.  **Data Scarcity in Contact-Rich Domains:** Unlike visual imitation, the visuotactile domain lacks comprehensive, large-scale benchmarks. ManiFeel notes the absence of a "similarly comprehensive and reliable benchmark for large-scale and rigorous evaluation," limiting generalizability.
3.  **Modality Conflict:** Dynamic multimodal fusion faces challenges with "modal conflicts" where inconsistent data quality or predictive distributions across modalities (e.g., vision vs. force) degrade performance. CoRiM highlights that static fusion weights fail to adapt to these dynamic conflicts.
4.  **Vibration Sensing Maturity:** While vibration sensing is promising for privacy and occlusion, it currently lacks the "benchmarks and principled fusion strategies" for real-world deployment compared to vision and force sensing.

## Slide Implications

*   **Slide 1: The Latency Problem:** Purely visual VLAs are brittle in contact-rich tasks. High-frequency force feedback (300Hz) cannot be processed by slow LLM reasoning loops directly.
*   **Slide 2: Solution: Decoupled Control:** ImplicitRDP introduces "Structural Slow-Fast Learning." Visual tokens (slow) plan; Force tokens (fast) react. Causal attention separates these streams within a single action chunk.
*   **Slide 3: Force as Active Control:** ForceVLA2 moves beyond passive perception. It uses hybrid force-position control, allowing robots to *regulate* contact force, not just sense it.
*   **Slide 4: Tactile & Vibration:** AT-VLA injects tactile data for enhanced reaction. Vibration sensing offers a privacy-preserving, occlusion-resistant alternative for motion/gait, though benchmarks are immature.
*   **Slide 5: Key Challenge:** Dynamic fusion must handle "modal conflicts" (CoRiM). Static fusion weights fail when modalities disagree. Future VLAs need adaptive fusion mechanisms.
