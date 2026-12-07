## Answer

Generative and action-conditioned world models are being deployed as interactive neural simulators primarily through **inference-time alignment** and **data synthesis for imitation learning**, rather than direct end-to-end control. The community is addressing the "imagination control gap"—where models generate visually plausible but physically invalid futures—by using latent world models as reward signals to filter or guide generative trajectories.

Key mechanisms include:
1.  **Inference-Time Physics Alignment:** Using latent world models (e.g., VJEPA) to compute a "surprise" reward that guides the denoising process of video diffusion models (MAGI-1, Sora-2) toward physically plausible outcomes without retraining.
2.  **Synthetic Data Flywheels:** Leveraging video diffusion models to generate reference demonstrations for **No-data Imitation Learning (NIL)**, allowing robots to learn whole-body control from generated videos, bypassing the need for curated real-world data.
3.  **Goal-Driven Reward Modeling:** Using video diffusion models to generate goal-conditioned videos and computing rewards based on the correlation between agent observations and these generated goals, enabling reinforcement learning without programmatic reward functions.

While these methods significantly improve physical plausibility (e.g., +6.78% on PhysicsIQ), they do not yet fully close the gap for real-time, closed-loop robotic control, as they remain largely offline or simulation-bound.

## Evidence

### Inference-Time Physics Alignment via Latent World Models

**Summary:** Researchers propose aligning pre-trained video diffusion models with latent world models at inference time. By using a reward derived from the latent world model's "surprise" score, they perform search on guided denoising trajectories to sample from a distribution that is tilted toward physics plausibility. This approach outperforms baselines on metrics like PhysicsIQ and human preference studies.

**Source Details:**
- Presentation: "Inference-time Physics Alignment of Video Generative Models with Latent World Models"
- Presentation ID: NQzKR3xqU10 (Transcript) / a1e722f6c00e32a9816ef821fb5e096f9ae8fce637b998d1fa6ffa79a9436622 (Paper)
- Timestamp: 0.00-0.00 (Transcript covers intro and results)
- Slide: Figure 1 (Paper)
- File paths: `storage/download-corpus/artifacts/paper_pdf/a1e722f6c00e32a9816ef821fb5e096f9ae8fce637b998d1fa6ffa79a9436622.pdf`, `storage/transcription-ocr/evidence-lanes/yt-site-backlog-20260917-gemini/transcripts/NQzKR3xqU10.json`

**Verbatim Quote:**
> "We improve the physics plausibility of video generation by aligning a pre-trained diffusion model with a latent world model at inference time. Using a reward derived from latent world models, we perform search on guided denoising trajectories to sample from a tilted physics plausible distribution."
>
> "WMReward wins by 11.4% on the physics plausibility with no degradation in the visual quality or prompt alignment. The gain are real and no artifact of automatic metrics."

**Source Type:** [LOCAL]

### No-data Imitation Learning (NIL) from Generated Videos

**Summary:** NIL is a framework that learns whole-body control policies without curated data by leveraging video diffusion models to generate reference demonstrations. This addresses the scarcity of expert demonstrations for non-human or unconventional robot morphologies, allowing the learning of 3D motor skills directly from generated video.

**Source Details:**
- Presentation: "NIL: No-data Imitation Learning"
- Presentation ID: j5cR2aG5fjs (Transcript)
- Timestamp: 0.00-0.00
- File paths: `storage/transcription-ocr/evidence-lanes/r6-asr-fallback/transcripts/j5cR2aG5fjs.txt`, `storage/download-corpus/artifacts/paper_pdf/73964cc391d4486efb609dfb81a056d4ad36bdbeb22b813266a153c743480bf2.pdf`

**Verbatim Quote:**
> "We introduce NIL, which stands for No Data Imitation Learning, the first imitation learning framework that learns whole-body control policies without curated data. NIL leverages recent video diffusion models to generate reference videos and learns 3D motor skills directly from them."

**Source Type:** [LOCAL]

### Goal-Driven Reward by Video Diffusion Models (GenReward)

**Summary:** GenReward utilizes pretrained video diffusion models as goal-driven reward models for Reinforcement Learning (RL). It generates goal-conditioned videos based on task descriptions and computes rewards by calculating the correlation between the latent representations of the agent's observations and the generated goal videos. This eliminates the need for carefully designed programmatic reward functions.

**Source Details:**
- Presentation: "Goal-Driven Reward by Video Diffusion Models for Reinforcement Learning"
- Presentation ID: b99b07075a29b81aa8fd3b2273faf881a69a026b3fffed79ebcdecc074d8956b (Paper)
- Timestamp: N/A (Paper only in evidence set)
- File paths: `storage/download-corpus/artifacts/paper_pdf/b99b07075a29b81aa8fd3b2273faf881a69a026b3fffed79ebcdecc074d8956b.pdf`

**Verbatim Quote:**
> "We employ the video encoder of the pretrained generative model to extract latent representations from both the agent’s observations and the generated goal videos. We then calculate the correlation between these representations as video-level rewards."

**Source Type:** [LOCAL]

### Latent World Models for Autonomous Driving (DLWM)

**Summary:** DLWM introduces dual latent world models for holistic Gaussian-centric pre-training in autonomous driving. It uses a Gaussian-flow-guided latent world model for temporal feature learning, predicting future dynamics directly in a compressed latent space rather than explicit image or occupancy forecasting. This improves 3D occupancy perception performance.

**Source Details:**
- Presentation: "DLWM: Dual Latent World Models enable Holistic Gaussian-centric Pre-training in Autonomous Driving"
- Presentation ID: VozM-H4kCYQ (Transcript)
- Timestamp: 0.00-0.00
- File paths: `storage/transcription-ocr/evidence-lanes/yt-site-backlog-20260917-gemini/transcripts/VozM-H4kCYQ.json`, `storage/download-corpus/artifacts/paper_pdf/2d6c7896320da62d8b6b68aca67f4f2d6fa17b52720184fd8f7b2f2f0d6942c6.pdf`

**Verbatim Quote:**
> "Latent world model [22] has emerged as a key approach to unsupervised temporal prediction... By enabling the Gaussian flow module, the final 3D occupancy performance sees a significant boost... It indicates that Stage 2 Gaussian-flow-guided latent world model is effective for temporal feature learning."

**Source Type:** [LOCAL]

### Physical Plausibility Failure Modes (Matryoshka Transcoders)

**Summary:** This work highlights that while generative models are realistic, they suffer from physical plausibility failures (e.g., extra limbs, floating objects). It proposes using Matryoshka Transcoders to automatically identify and interpret these failure modes by analyzing hierarchical sparse features from a physical plausibility classifier, addressing the lack of frameworks for detecting specific physical errors.

**Source Details:**
- Presentation: "How does My Model Fail? Automatic Identification and Interpretation of Physical Plausibility Failure Modes with Matryoshka Transcoders"
- Presentation ID: cvf_6d457747e576cd3fb75f (Workshop Paper)
- Timestamp: N/A
- File paths: `storage/workshops/papers/openaccess-thecvf-com_cvpr2026_workshops_xai4cv/cvf_6d457747e576cd3fb75f.pdf`

**Verbatim Quote:**
> "Although recent generative models are remarkably capable of producing instruction-following and realistic outputs, they remain prone to notable physical plausibility failures... no framework exists for automatically identifying and interpreting specific physical error patterns."

**Source Type:** [LOCAL]

## Tensions And Caveats

1.  **Inference Cost vs. Real-Time Control:** While inference-time alignment improves physics, it requires search over denoising trajectories (e.g., "gradient plus best-of-N selection"), which is computationally expensive. This makes it unsuitable for real-time, closed-loop robotic control where latency is critical.
*   *Evidence:* "Our default gradient plus best-of-N selection scheme sharpen distribution further at higher number of particles." [LOCAL] (NQzKR3xqU10)
2.  **Visual vs. Physical Fidelity:** There is a persistent tension where models prioritize high-fidelity reconstruction and appearance over physical correctness. Tokenizers and diffusion models are often designed for photorealism, which is "irrelevant to the decision making and planning."
*   *Evidence:* "These tokenizers are designed for photorealistic generation and prioritize high-frequency details and high-fidelity reconstruction, which are considered irrelevant to the decision making and planning." [LOCAL] (12)
3.  **Evaluation Gaps:** Existing evaluation methods often miss physical violations, focusing instead on semantic alignment. This creates a "credibility problem" where models appear successful on standard metrics but fail in physical interactions.
*   *Evidence:* "Existing evaluation approaches primarily focus on semantic alignment or aggregate distribution quality, leaving specific physical violations largely undetected and unaddressed." [LOCAL] (9)
4.  **Simulation-to-Real Gap:** While NIL and GenReward use generated data, the transfer to real robots depends on the fidelity of the generated physics. The evidence shows success in "simulated" or "synthetic" contexts (e.g., Zero4D, RoboTransfer), but direct real-world deployment of these generative simulators is not yet demonstrated as a closed-loop solution.
*   *Evidence:* "RoboTransfer synthesizes high-quality data with strict multi-view consistency... experiments demonstrate that this synthetic data significantly enhances..." [LOCAL] (31)

## Slide Implications

*   **Slide 1: The Problem: The Imagination Control Gap**
*   *Visual:* Side-by-side comparison of visually realistic but physically impossible video generation (floating objects, collision errors) vs. ground truth.
*   *Key Point:* "Visually impressive results, but they often violate basic physics." [LOCAL] (11)
*   *Metric:* Current evaluations miss these errors; need for physical plausibility classifiers. [LOCAL] (9)

*   **Slide 2: Solution 1: Inference-Time Physics Alignment**
*   *Visual:* Diagram of Latent World Model (VJEPA) providing a "surprise" reward to guide Video Diffusion Model (MAGI-1/Sora-2) denoising.
*   *Key Point:* Align pre-trained models at inference time without retraining.
*   *Result:* +6.78% on PhysicsIQ; +11.4% in human preference for physics. [LOCAL] (4, 17)

*   **Slide 3: Solution 2: Generative Data Flywheels for Robotics**
*   *Visual:* NIL Framework: Video Diffusion Model -> Generated Reference Videos -> Imitation Learning Policy.
*   *Key Point:* Learn whole-body control without curated real-world data.
*   *Impact:* Bypasses the need for expert demonstrations for non-human morphologies. [LOCAL] (23)

*   **Slide 4: Solution 3: Generative Reward Models**
*   *Visual:* GenReward Pipeline: Task Description -> Goal-Conditioned Video Generation -> Latent Correlation Reward.
*   *Key Point:* Replace programmatic reward functions with generative priors.
*   *Benefit:* Model-free, demo-free, action-aware reward for RL. [LOCAL] (15, 29)

*   **Slide 5: Future Directions & Challenges**
*   *Key Point:* Move from offline alignment to real-time control.
*   *Challenge:* Computational cost of search-based alignment vs. latency requirements.
*   *Next Step:* Efficient tokenization and linear attention for faster planning (e.g., Attention Surgery, DeltaQuant). [LOCAL] (14, 26)
