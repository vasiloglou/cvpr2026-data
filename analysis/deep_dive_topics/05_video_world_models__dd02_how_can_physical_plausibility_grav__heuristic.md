## Answer

Enforcing physical plausibility in generative video is shifting from post-hoc evaluation to **inference-time alignment** and **structured benchmarking**. Current methods address gravity, momentum, and causality through three primary mechanisms:

1.  **Inference-Time Optimization:** Models like **WMReward** utilize latent world models to guide generation at inference time. By using Beam Search (BoN) and gradient-based guidance ($\nabla$), these methods significantly improve Physical Consistency (PC) and Semantic Adherence (SA) without retraining the base model (Evidence #5, #10).
2.  **Physics-Infused Training:** Approaches like **PHANTOM** and **PAMotion** jointly model visual and latent physical dynamics. PHANTOM uses a recursive loss-weight scheduling strategy to balance visual fidelity against physical loss ($L_z$), preventing the physics branch from destabilizing training (Evidence #24). PAMotion infers contact states from object acceleration relative to gravity (Evidence #26).
3.  **Benchmarking Shift:** Evaluation is moving beyond FVD/FID (which measure aesthetic/temporal quality) to physics-grounded metrics. **PAI-Bench** introduces QA pairs for physical common sense (Evidence #3, #20). **CrashTwin** quantifies violations of conservation laws in multi-agent collisions (Evidence #9, #18). **WorldLens** evaluates driving world models on 4D consistency and behavioral safety, revealing that high visual fidelity often masks functional failures (Evidence #12, #15, #23).

## Evidence

### Inference-Time Physics Alignment (WMReward)

**Summary:** Latent World Models (WMReward) are used to align video generation at inference time, improving physical consistency scores across multiple base models (VideoCrafter2, Wan2.2, MAGI-1) using Beam Search and gradient guidance.

**Source Details:**
- Presentation: "Inference-time Physics Alignment of Video Generative Models with Latent World Models"
- Presentation ID: a1e722f6c00e32a9816ef821fb5e096f9ae8fce637b998d1fa6ffa79a9436622
- Timestamp: N/A (Paper Text)
- Slide: Table 4, Table 5
- File paths: `storage/download-corpus/artifacts/paper_pdf/a1e722f6c00e32a9816ef821fb5e096f9ae8fce637b998d1fa6ffa79a9436622.pdf`

**Verbatim Quote:**
> "Consistency (PC) and Semantic Adherence (SA) are computed with a VLM-based evaluator that measures how well generated videos follow physics laws and text prompts... +WMReward(∇+BoN) ... Wan2.2 ... SA 63.5 PC 18.1 ... +WMReward(∇+BoN) ... SA 55.2 PC 20.9" (Evidence #10)

### Physics-Infused Training (PHANTOM & PAMotion)

**Summary:** PHANTOM jointly models visual and latent physical dynamics, using a recursive loss-weight scheduling strategy to prevent the physics loss from destabilizing training. PAMotion uses acceleration vectors to infer physical contact states (e.g., free fall vs. held object).

**Source Details:**
- Presentation: "PHANTOM: Physics-Infused Video Generation via Joint Modeling of Visual and Latent Physical Dynamics"
- Presentation ID: 0c39b5f1f91cb6ffe578e014d5aec9831481b8c7d3da1afd2510356b76a65100
- Timestamp: N/A (Paper Text)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/0c39b5f1f91cb6ffe578e014d5aec9831481b8c7d3da1afd2510356b76a65100.pdf`

**Verbatim Quote:**
> "In practice, we observe that the magnitude and gradient norm of physical loss Lz is substantially larger than that of visual loss Lv , which can destabilize training. To address this issue, we employ a recursive loss-weight scheduling strategy... This cyclic weighting stabilizes optimization by preventing the physics branch from over..." (Evidence #24)

> "First, if an object’s acceleration aligns with gravity, it is most likely in free fall with no human or object contact. Second, if an object remains stationary in mid-air, the external force from a human or another object balances gravity, implying physical contact." (Evidence #26)

### Benchmarking Shift: PAI-Bench & WorldLens

**Summary:** PAI-Bench evaluates Physical AI through video generation, controllable generation, and video understanding tracks, focusing on physical common sense rather than just visual quality. WorldLens evaluates driving world models on 4D consistency and behavioral safety, noting that current metrics fail to capture physical causality.

**Source Details:**
- Presentation: "PAI-Bench: A Comprehensive Benchmark For Physical AI"
- Presentation ID: a1a6235ece91f33c596414565ccdd1f92cf6653300d374d9cb84e60d7b9fdb8f
- Timestamp: N/A (Paper Text) / 20 (Transcript)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/a1a6235ece91f33c596414565ccdd1f92cf6653300d374d9cb84e60d7b9fdb8f.pdf`

**Verbatim Quote:**
> "Physical ai needs more than object recognition or visually pleasing videos. A useful system must see what is happening, anticipate what may happen next, and reason about the effects of actions. Existing evaluations are still fragmented. Generation benchmarks often focus on visual quality while understanding benchmarks often focus on general video question answering." (Evidence #20)

> "Most widely used metrics emphasize frame quality and aesthetics [1, 37, 38, 44], but reveal little about physical causality, multi-view geometry, or functional reliability under control [5, 26, 107, 110, 116, 126, 128]." (Evidence #15)

### Multi-Agent Physics Evaluation (CrashTwin)

**Summary:** CrashTwin evaluates world models on vehicle-to-vehicle collisions, a stress test for conservation laws. It quantifies physics-grounded evaluation by checking for unrealistic motion flow, physics law violations, and instance switching.

**Source Details:**
- Presentation: "A Physics-Grounded Benchmark for Multi-Agent Dynamics in World Models"
- Presentation ID: RlMArW0XQ4
- Timestamp: N/A (Paper Text)
- Slide: N/A
- File paths: `storage/workshops/papers/thecvf-com_cvpr_2026_workshop_fmea/RlMArW0XQ4.pdf`

**Verbatim Quote:**
> "This setting provides a rigorous stress test for generative world models, since physical impacts induce abrupt, coupled state changes whose post-contact evolution is tightly governed by classical conservation laws [4, 5]." (Evidence #9)

> "We present CrashTwin, a framework for quantifying the Physics-grounded Evaluation Initial World State Unrealistic motion flow? Physics law violation? Instance switching / ID loss?" (Evidence #9)

## Tensions And Caveats

*   **Visual Fidelity vs. Physical Correctness:** High aesthetic scores (FVD/FID) do not correlate with physical correctness. WorldLens shows that even the best-performing models in visual quality often fail functional tasks (e.g., colliding within seconds of a routine maneuver) (Evidence #15, #22).
*   **Training Instability:** Integrating physical losses can destabilize training due to gradient magnitude disparities. PHANTOM addresses this with complex scheduling, but this adds computational overhead and hyperparameter sensitivity (Evidence #24).
*   **Evaluation Scalability:** While VLM-based evaluators (like those in WorldLens) provide interpretable judgments, they are not yet fully automated replacements for human evaluation. The goal is to make human-aligned evaluation scalable, but "not to replace human evaluation entirely" (Evidence #23).
*   **Domain Specificity:** Many benchmarks are domain-specific (e.g., WorldLens for driving, CrashTwin for collisions, PAI-Bench for general physical AI). A unified benchmark covering all physical domains (fluid, solid, multi-agent) remains elusive (Evidence #3, #9, #15).

## Slide Implications

*   **Slide 1: The Problem:** Current metrics (FVD/FID) measure aesthetics, not physics. Models look real but behave unrealistically (collisions, floating objects).
*   **Slide 2: The Solution - Inference-Time Alignment:** Use Latent World Models (WMReward) to guide generation at inference. Improves Physical Consistency (PC) by ~5-10 points without retraining.
*   **Slide 3: The Solution - Training Integration:** Jointly model visual and physical dynamics (PHANTOM, PAMotion). Use acceleration/gravity cues to infer contact states. Requires careful loss weighting to prevent instability.
*   **Slide 4: The New Benchmarks:**
*   **PAI-Bench:** QA pairs for physical common sense.
*   **CrashTwin:** Conservation laws in multi-agent collisions.
*   **WorldLens:** 4D consistency and behavioral safety in driving.
*   **Slide 5: Key Takeaway:** Physical plausibility is no longer optional. Evaluation must shift from "does it look real?" to "does it obey physics?"
