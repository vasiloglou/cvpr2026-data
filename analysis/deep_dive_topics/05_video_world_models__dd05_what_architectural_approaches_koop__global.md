## Answer

Based on the provided local evidence, the primary architectural approach addressing temporal drift and exposure bias in long-horizon autoregressive video generation is **Backwards Aggregation (BAgger)**. This method mitigates drift by reversing the model's own erroneous rollouts to create "corrective trajectories," which are then aggregated into the training set to teach the model how to recover from drifted states.

Other related concepts found in the evidence include:
*   **Causal State Compression (CSSC):** A theoretical framework proposing bounded-drift theory for long-horizon world models, though specific architectural details are limited in the provided snippets.
*   **Causal Distillation / Diffusion Forcing:** Approaches that address the trade-off between bidirectional teacher models and causal student models, using independent noise levels per frame to reduce compute costs and mitigate some aspects of exposure bias.

The specific keywords **Koopman operators**, **feature-space delta tokenization**, and **TrajViT** are **not present** in the supplied local evidence. Claims regarding "exponential→linear error" for Koopman or "2000x FLOP reduction" for Delta World cannot be substantiated by the current corpus.

## Evidence

### Backwards Aggregation (BAgger)

**Summary:** BAgger addresses exposure bias in autoregressive video diffusion models by treating the model's own drifting rollouts as supervision signals. By reversing these rollouts, the method generates corrective trajectories that teach the model to recover from drifted contexts, effectively closing the train-test gap without requiring external expert data.

**Source Details:**
- Presentation: "BAgger: Backwards Aggregation for Mitigating Drift in Autoregressive Video Diffusion Models"
- Presentation ID: paper:95c7748541bf46996ac7e7436616f208c5da22a72e7a3d0964bd44aa4c38a4c7
- Timestamp: N/A (Paper Text)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/95c7748541bf46996ac7e7436616f208c5da22a72e7a3d0964bd44aa4c38a4c7.pdf`

**Verbatim Quote:**
> "We reverse the model’s own rollouts to form corrective trajectories that exemplify how to undo drifted states. A DAgger-style aggregation..."
> "Given an AR rollout that may exhibit drift, we treat the reversed clip as a supervision signal for recovering from drifted contexts. This converts the model’s own mistakes into training data without requiring an external expert or teacher network."
> "Iterating this process closes the train–test gap by teaching the model to ac..."

**Source Type:** [LOCAL]

### Gordon Wetzstein on DAgger and Drift Mitigation

**Summary:** Gordon Wetzstein discusses the application of Dataset Aggregation (DAgger) from robotics to video generation. He highlights that while DAgger is common in robotics for correcting trajectory drift (e.g., self-driving cars), applying it to video generation requires a way to generate "expert demonstrations" of recovery without human intervention.

**Source Details:**
- Presentation: "[CVPR 2026] 1st Workshop on Generative 3D Reconstruction - Gordon Wetzstein"
- Presentation ID: yt-lost-recordings-20260917-caption:VUAokop0MTA
- Timestamp: 1427.68-1547.51s
- Slide: N/A
- File paths: `storage/transcription-ocr/evidence-lanes/yt-lost-recordings-20260917-caption/transcripts/VUAokop0MTA.json`

**Verbatim Quote:**
> "So, it just results in content that's not very pleasing. This happens in many tasks in robotics, and people have uh used for a long time a method called DAgger, or dataset aggregation. So, this is typical in robotics. Imagine a self-driving car driving on a road, and it's just drifting off the road. So, what's going to happen? An expert is going to come in and correct the trajectory of the vehicle to steer it back onto the manifold or onto the street in this case. And so, you're going to collect a lot of these expert demonstrations, and then train the model in an iterative fashion over and over again by leveragin..."

**Source Type:** [LOCAL]

### Causal State Compression (CSSC) Theory

**Summary:** A CVPR 2026 submission proposes a theoretical analysis of temporal drift in autoregressive video world models. It proves that naive autoregressive conditioning incurs expected drift proportional to $O(LT \epsilon)$, where $L$ is the Lipschitz constant and $\epsilon$ is the one-step error. It introduces Causal Selective State Compression (CSSC) as an efficient architecture.

**Source Details:**
- Presentation: "Causal State Compression for Long-Horizon Video World Models: A Bounded-Drift Theory and Efficient Architecture"
- Presentation ID: workshop_paper:thecvf.com/CVPR/2026/Workshop/VideoWorldModel_Non-Proceedings_Track:E84PFjlIyy
- Timestamp: N/A (Paper Abstract)
- Slide: N/A
- File paths: `storage/workshops/papers/thecvf-com_cvpr_2026_workshop_videoworldmodel_non-proceedings_track/E84PFjlIyy.pdf`

**Verbatim Quote:**
> "Autoregressive video world models suffer from temporal drift: per-step prediction errors compound over a rollout, degrading generation quality exponentially with horizon length. We provide the first rigorous theoretical analysis of this phenomenon, proving that naive autoregressive conditioning incurs O(LT ϵ) expected drift after T steps for a model with per-step Lipschitz constant L > 100 and one-step error ϵ. We then introduce Causal Selective State Compression (CSSC), an archi..."

**Source Type:** [LOCAL]

### Causal Distillation and Diffusion Forcing

**Summary:** In the context of interactive video world models, causal distillation is discussed as a method to distill bidirectional teacher models into causal student models. Diffusion Forcing is highlighted as a framework that uses causal attention and independent noise levels per frame to overcome issues in teacher forcing, though it is noted as having performance trade-offs.

**Source Details:**
- Presentation: "Accelerated Diffusion Models: From Theory to Interactive World Models"
- Presentation ID: yt-organizer-channels-20260917-caption:wvwUlcrLrTk
- Timestamp: 7138.88-7257.71s, 7376.96-7494.99s
- Slide: N/A
- File paths: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/wvwUlcrLrTk.json`

**Verbatim Quote:**
> "So, this is the so-called exposure bias. This is also very severe in video generation. The second drawback is um as you can see, you interleave the clean frames with noisy frames. So, you have to put the computes of a clean frames into the attention computation. So, this actually increase the the compute cost. Yeah. Um so, there's some like uh for example, diffusion forcing is uh is a new framework to to overcome some issues in teacher forcing for causal distillation causal diffusion. Um the key idea is a causal attention plus independent perform perform noise levels. Um so, instead of denoising all the frames from the same noise levels, in diffusion forcing, every frame has its own independent sample noise levels."

**Source Type:** [LOCAL]

## Tensions And Caveats

1.  **Missing Evidence for Koopman/Delta World:** The rationale explicitly mentions "Koopman: exponential→linear error" and "Delta World: 2000x FLOP reduction." However, **no local evidence** (papers, transcripts, or slides) in the provided corpus contains these specific terms or metrics. Any claim linking Koopman operators or Delta World to these specific quantitative improvements is unsupported by the current data.
2.  **BAgger vs. External Experts:** BAgger solves the "expert demonstration" problem identified by Wetzstein by using the model's own reversed rollouts. However, the evidence notes that this is an iterative process ("Iterating this process closes the train–test gap"), implying potential training complexity or stability issues not fully detailed in the snippets.
3.  **Theoretical vs. Practical:** The CSSC paper provides a rigorous theoretical bound ($O(LT \epsilon)$) for drift, but the provided text is limited to the abstract. It is unclear from the local evidence if CSSC has been empirically validated against BAgger or other methods in this specific corpus.
4.  **Distillation Trade-offs:** The discussion on causal distillation notes that while Diffusion Forcing addresses compute costs and some exposure bias issues, it is described as "not good" in terms of performance in the specific context discussed, suggesting a tension between efficiency and quality in these architectural choices.

## Slide Implications

*   **Slide 1: The Drift Problem:**
*   *Key Concept:* Autoregressive video generation suffers from compounding errors (exposure bias).
*   *Evidence:* CSSC theory proves $O(LT \epsilon)$ drift; BAgger visualizes "degrading image quality, contrast, and disintegration of content."
*   *Quote:* "Per-step prediction errors compound over a rollout, degrading generation quality exponentially with horizon length."

*   **Slide 2: Solution: Backwards Aggregation (BAgger):**
*   *Key Concept:* Self-supervised correction by reversing model rollouts.
*   *Mechanism:* Reverse drifted trajectories $\rightarrow$ Aggregate into training data $\rightarrow$ Teach recovery.
*   *Benefit:* No external expert/teacher needed; closes train-test gap.
*   *Quote:* "Converts the model’s own mistakes into training data without requiring an external expert or teacher network."

*   **Slide 3: Alternative Approaches & Theories:**
*   *Causal State Compression:* Theoretical bounds on drift; selective state compression for efficiency.
*   *Causal Distillation/Diffusion Forcing:* Uses independent noise levels per frame to reduce compute and mitigate teacher-forcing issues, though with performance trade-offs.
*   *Note:* Koopman operators and Delta World are **not** supported by current local evidence.

*   **Slide 4: Open Challenges:**
*   *Training Stability:* Iterative aggregation (BAgger) may impact stability.
*   *Efficiency vs. Quality:* Distillation paradigms face trade-offs between bidirectional teacher performance and causal student efficiency.
*   *Long-Horizon Consistency:* Requires architectural changes beyond simple next-token prediction (e.g., mixed token resolution issues noted in Wetzstein's talk).
