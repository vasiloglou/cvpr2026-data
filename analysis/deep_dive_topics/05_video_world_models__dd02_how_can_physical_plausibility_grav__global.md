## Answer

Enforcing physical plausibility in generative video is shifting from aesthetic metrics (FVD/FID) to **physics-grounded benchmarks** and **latent reasoning engines**. Current state-of-the-art models exhibit systematic violations of classical mechanics, most notably "Sub-Earth Gravity" (objects falling at 5–20% of Earth’s gravity) and failures in momentum conservation.

**Methods for Enforcement:**
1.  **Code-Based Simulation (MoReGen):** Decoupling trajectory generation from rendering by using physics engines (Pygame/Pymunk) to enforce Newtonian motion before video synthesis.
2.  **Latent Physics Alignment (PHANTOM/VidRePA):** Jointly modeling visual and latent physical dynamics, or aligning video generation with foundation models that understand relational physics.
3.  **Local Conditioning (PhysVid):** Using frame-level captions and local conditioning to raise physical awareness during generation.
4.  **Test-Time Optimization:** Using small LoRA adapters (e.g., on Wan models) to correct specific physical laws like gravity with minimal data.

**Evaluation Shift:**
The field is moving toward **WorldLens** and **CrashTwin**, which evaluate:
*   **Physical Plausibility:** Do objects move according to real-world physics?
*   **Causal Fidelity:** Do collisions and interactions follow conservation laws?
*   **4D Consistency:** Coherence over space and time.
*   **Human-Aligned Safety:** Behavioral safety in driving/world models.

## Evidence

### Sub-Earth Gravity & Galileo’s Principle

**Summary:** State-of-the-art video models systematically violate Galileo’s equivalence principle, generating objects that fall significantly slower than real-world physics dictate. This "Sub-Earth Gravity" effect is quantifiable and can be partially corrected via test-time optimization.

**Source Details:**
- Presentation: "Objects in Generated Videos Are Slower Than They Appear: Models Suffer Sub-Earth Gravity and Don't Know Galileo's Principle...for now"
- Presentation ID: cvf_findings (CVPR 2026 Findings)
- Timestamp: N/A (Paper text)
- Slide: N/A
- File paths: `storage/papers/proceedings/cvf_findings/cvf_11d39a37afbd31f462e5.pdf`

**Verbatim Quote:**
> "We quantify systematic physics violations across state-of-the-art models, revealing effective gravity at 5–20% of Earth’s value in their native time gauge and showing that larger models can be less physically accurate than smaller ones."

**Source Type:** [LOCAL]

### MoReGen: Code-Based Physics Enforcement

**Summary:** MoReGen enforces physical plausibility by using a Multi-Agent Motion-Reasoning Engine that generates code-based trajectories via physics simulators (Pygame/Pymunk) before rendering. This ensures Newtonian motion and momentum conservation are baked into the video generation process.

**Source Details:**
- Presentation: "MoReGen: Multi-Agent Motion-Reasoning Engine for Code-based Text-to-Video Synthesis"
- Presentation ID: 18469819a4204f6ba1c328ddbbf87a206d046a219905dbd00e2bf32856874044
- Timestamp: N/A (Paper text)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/18469819a4204f6ba1c328ddbbf87a206d046a219905dbd00e2bf32856874044.pdf`

**Verbatim Quote:**
> "The generated module employs pygame—which integrates seamlessly with Pymunk—to interpret the simulation configuration, rebuild scene geometry, and replay the recorded object states in real time. This unified rendering pipeline produces videos... that not only reproduce the simulated Newtonian motion with high temporal and spatial fidelity but also ensure visual coherence across diverse motion types."

**Source Type:** [LOCAL]

### CrashTwin: Physics-Grounded Collision Evaluation

**Summary:** CrashTwin is a framework for quantifying physics-grounded evaluation in multi-agent dynamics, specifically using vehicle-to-vehicle collisions. It stresses test world models on abrupt, coupled state changes governed by classical conservation laws, which are often missed by standard aesthetic metrics.

**Source Details:**
- Presentation: "A Physics-Grounded Benchmark for Multi-Agent Dynamics in World Models"
- Presentation ID: RlMArW0XQ4 (Workshop FMEA)
- Timestamp: N/A (Paper text)
- Slide: N/A
- File paths: `storage/workshops/papers/thecvf-com_cvpr_2026_workshop_fmea/RlMArW0XQ4.pdf`

**Verbatim Quote:**
> "This setting provides a rigorous stress test for generative world models, since physical impacts induce abrupt, coupled state changes whose post-contact evolution is tightly governed by classical conservation laws... Verifying their structural integrity is crucial before world-model rollouts can be trusted as reliable simulations."

**Source Type:** [LOCAL]

### WorldLens: Full-Spectrum Driving World Model Evaluation

**Summary:** WorldLens evaluates driving world models on five aspects, including physical plausibility, 3D/4D consistency, and behavioral safety. It moves beyond pixel-level metrics to evaluate functional reliability and human-aligned safety, using large-scale human annotations and VLM-based reasoning.

**Source Details:**
- Presentation: "World-Lens: Full-Spectrum Evaluations of Driving World Models"
- Presentation ID: TeGwJLExWpY (Oral Session 5D)
- Timestamp: 23064.64-23184.40s
- Slide: N/A
- File paths: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/TeGwJLExWpY.json`

**Verbatim Quote:**
> "In this part, we evaluate physical plausibility asking whether objects move and interact accordingly to real world physics. We evaluate 3D and 4D consistency, checking whether the world remain coherent over space and time. Most importantly, we evaluate behavioral safety, asking whether the generated driving behavior follows basic traffic rules and avoids dangerous situations."

**Source Type:** [LOCAL]

### PhysVid: Local Conditioning for Physical Awareness

**Summary:** PhysVid introduces physics-aware local conditioning to improve physical plausibility in generative video. The authors claim that local guidance is an effective step toward physically grounded video generation, improving upon standard FID metrics with real-world physical consistency.

**Source Details:**
- Presentation: "PhysVid: Physics Aware Local Conditioning for Generative Video Models"
- Presentation ID: BKmVitsRpZU
- Timestamp: 358.24-389.36s
- Slide: N/A
- File paths: `storage/download-corpus/event-media/captions/BKmVitsRpZU.en.vtt`

**Verbatim Quote:**
> "Of local conditioning and contractual guidance, we can significantly raise physical awareness. Our core claim that local guidance is an effective step towards physically grounded video generation is reinforced from the qualitative examples comparing fid with real videos."

**Source Type:** [LOCAL]

### Causal Distillation & Temporal Physics

**Summary:** In the context of interactive world models, speakers highlight that current video models often fail to respect physical constraints like gravity, rigid body dynamics, and temporal causality (e.g., melting ice cream). Evaluation is identified as a critical gap, requiring models to "remember and forget" correctly over time.

**Source Details:**
- Presentation: "Accelerated Diffusion Models: From Theory to Interactive World Models"
- Presentation ID: wvwUlcrLrTk
- Timestamp: 9043.00-9139.28s
- Slide: N/A
- File paths: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/wvwUlcrLrTk.json`

**Verbatim Quote:**
> "Video models tend to be looking right, but it does not mean it behaves right. There are a lot of physical constraints need to be concerned. For example, collisions, gravity, rigid body uh dynamics... Time is very interesting to me... this requires the model to to remember something and also forget something. I think it right now is not easy to tackle from the current systems."

**Source Type:** [LOCAL]

## Tensions And Caveats

1.  **Visual Plausibility vs. Physical Correctness:** Models can look realistic (high FID/FVD) but fail basic physics. As noted in the "Sub-Earth Gravity" paper, larger models can sometimes be *less* physically accurate than smaller ones, indicating that scale alone does not enforce physical laws [Evidence #7].
2.  **Evaluation Fragmentation:** Existing benchmarks often reduce aesthetics to a single score or focus on pixel-to-ground-truth matching, missing causal fidelity. WorldLens and CrashTwin attempt to bridge this, but no single benchmark universally excels across all physical domains (e.g., driving vs. general object interaction) [Evidence #9, #15].
3.  **Complexity of Multi-Agent Physics:** While vehicle collisions are a good stress test for conservation laws, generalizing these priors to heterogeneous accident types or complex multi-agent interactions remains difficult due to inconsistent geometry and motion patterns [Evidence #1].
4.  **Human-in-the-Loop Necessity:** Fully automated metrics are insufficient for behavioral safety and high-level physical plausibility. WorldLens relies on large-scale human annotations and VLM reasoning to capture subjective but critical aspects of world fidelity [Evidence #15, #23].

## Slide Implications

*   **Slide 1: The Physics Gap:** "Visual Realism ≠ Physical Fidelity." Current SOTA models exhibit "Sub-Earth Gravity" (5-20% of real gravity) and fail momentum conservation.
*   **Slide 2: New Evaluation Paradigm:** Shift from FVD/FID to **Physics-Grounded Benchmarks**.
*   *Key Benchmarks:* WorldLens (Driving/4D Consistency), CrashTwin (Collision/Conservation Laws), MoReSet (Newtonian Motion).
*   **Slide 3: Enforcement Methods:**
*   *Code-Based:* MoReGen (Pygame/Pymunk simulation).
*   *Latent Alignment:* PHANTOM, VidRePA.
*   *Local Conditioning:* PhysVid.
*   **Slide 4: Future Directions:** Test-time optimization (LoRA for gravity correction) and Causal Distillation for temporal consistency (remembering/forgetting states).
