## Answer

The paradigm shift from aesthetic text-to-video to interactive, physics-grounded World Models is defined by three converging trends identified in the local evidence:

1.  **Action-Conditioned Interactivity:** The field is moving from fixed-length video prediction to autoregressive, action-conditioned generation. This allows agents to explore environments and receive feedback, a capability demonstrated by systems like Genie 3 and the "Generated Reality" framework, which integrates human pose control into video generation.
2.  **Physics and Geometric Grounding via 3DGS:** To ensure physical plausibility (rather than just visual realism), recent work leverages 3D Gaussian Splatting (3DGS) as a differentiable, geometrically explicit representation. This enables "Gaussian-centric" pre-training for autonomous driving (DLWM) and robust pose refinement, bridging the gap between 2D video prediction and 3D physical interaction.
3.  **Evaluation of Embodied Utility:** The community is shifting metrics from perceptual quality to behavioral success. Benchmarks like RoboWM-Bench explicitly test whether predicted video behaviors translate into successful robotic actions, highlighting that visual realism alone is insufficient for embodied AI.

## Evidence

### Action-Conditioned Interactive World Models

**Summary:** The core definition of a World Model is shifting from passive video generation to an interactive environment where an agent can take actions and observe outcomes. This is achieved through causal, action-conditioned models.

**Source Details:**
- Presentation: "Accelerated Diffusion Models: From Theory to Interactive World Models"
- Presentation ID: wvwUlcrLrTk
- Timestamp: 6425.92-6544.67
- Type: [LOCAL]

**Verbatim Quote:**
> "world model should be a environment that enable enables an agent to explore actions. And uh the act the the agent can observe their outc..."

**Source Details:**
- Presentation: "Accelerated Diffusion Models: From Theory to Interactive World Models"
- Presentation ID: wvwUlcrLrTk
- Timestamp: 6544.68-6663.39
- Type: [LOCAL]

**Verbatim Quote:**
> "the field is shifting from video world model of video diffusion models that predict uh fixed lengths of a videos into uh efficient action conditions and the AR world models... The first the the left one is uh example from Genie 3, which is a closed source system, which can simulate uh uh the uh 3D interactive environments."

### Human-Centric Interactive Generation

**Summary:** "Generated Reality" demonstrates the integration of human-tracked data (head and hand poses) into autoregressive video generation, creating immersive, interactive virtual environments without pre-designed 3D assets.

**Source Details:**
- Paper Title: "Generated Reality: Human-Centric World Simulation Using Interactive Video Generation with Hand and Camera Control"
- Presentation ID: cvf_2a88577adf79bbc19c9f
- Type: [LOCAL]

**Verbatim Quote:**
> "Generated reality is a concept that incorporates human-tracked data (left) into an autoregressive video generation model to enable immersive experiences (right). These generated virtual environments do not rely on laboriously designed 3D assets but are created in a zero-shot manner by the video generator."

### Geometric Grounding via 3D Gaussian Splatting

**Summary:** To move beyond 2D pixel prediction, researchers are using 3D Gaussian Splatting (3DGS) to learn holistic, geometrically consistent world models. This approach allows for self-supervised pre-training in autonomous driving by leveraging the differentiable nature of 3DGS for perception and forecasting.

**Source Details:**
- Paper Title: "DLWM: Dual Latent World Models enable Holistic Gaussian-centric Pre-training in Autonomous Driving"
- Presentation ID: 2d6c7896320da62d8b6b68aca67f4f2d6fa17b52720184fd8f7b2f2f0d6942c6
- Type: [LOCAL]

**Verbatim Quote:**
> "Gaussian-World [60] innovates by modeling scene evolution in a 3D Gaussian space, enhancing perception with scene priors... recent GaussianFlowOcc [1] and SQS [50] show that 3D Gaussians alone can be learned from unla-beled videos through differentiable RGB/depth rendering."

### Evaluation of Physical Plausibility vs. Visual Realism

**Summary:** A critical tension exists between visual realism and physical plausibility. New benchmarks like RoboWM-Bench are introduced to evaluate whether world models can predict behaviors that translate into successful real-world actions, rather than just looking realistic.

**Source Details:**
- Paper Title: "RoboWM-Bench: A Benchmark for Evaluating World Models in Robotic Manipulation"
- Presentation ID: ayzxybKvBJ
- Type: [LOCAL]

**Verbatim Quote:**
> "Recent advances in large-scale video world models have enabled realistic future prediction, suggesting potential for robot learning from imagined videos. However, visual re-alism does not imply physical plausibility, and behaviors from such videos may fail in real-world execution... lacking an evaluation of whether predicted be-haviors can translate into successful actions."

### Modular Coupling of LLMs and World Models

**Summary:** Frameworks like ModularAgent propose bidirectional coupling between Multimodal Large Language Models (MLLMs) and World Models, allowing semantic guidance to influence dynamic imagination and vice versa, supporting open-ended embodied decision-making.

**Source Details:**
- Paper Title: "ModularAgent: A Task-Aware Modular Framework for Joint Optimization of Multimodal Large Language Models and World Models"
- Presentation ID: f84e5ee54d4a7c3f71f65e442929765d4ee4be7ecec7f90f8898b69553316115
- Type: [LOCAL]

**Verbatim Quote:**
> "We propose ModularAgent, a task-aware dynamic joint framework that enables bidirectional coupling between MLLMs and World Models... aligns the MLLM’s seman-tic space with the WM’s imagination dynamics via text- conditioned dense rewards."

## Tensions And Caveats

1.  **Visual Realism vs. Physical Plausibility:** The evidence explicitly states that "visual realism does not imply physical plausibility" (RoboWM-Bench). Current world models may generate visually coherent but physically impossible videos, leading to failure in real-world robotic execution.
2.  **Perception vs. Action:** Existing benchmarks focus heavily on perception (e.g., pose estimation, scene reconstruction) but lack evaluation of whether predicted behaviors translate into successful actions (RoboWM-Bench).
3.  **Computational Cost of 3DGS:** While 3DGS offers geometric grounding, it is susceptible to "computation cost attacks" where manipulated inputs trigger excessive Gaussian generation, threatening system stability (RemedyGS).
4.  **Pose Uncertainty:** Refining poses in 3DGS is vulnerable to inaccurate priors and geometric errors. Methods must account for geometric uncertainty to avoid unstable refinement (Rethinking Pose Refinement).

## Slide Implications

*   **Slide 1: The Paradigm Shift**
*   *Headline:* From Text-to-Video to Action-Conditioned World Models.
*   *Key Point:* The field is shifting from fixed-length prediction to interactive, autoregressive models (Genie 3) where agents explore actions.
*   *Source:* wvwUlcrLrTk (65:44)

*   **Slide 2: Geometric Grounding with 3DGS**
*   *Headline:* 3D Gaussian Splatting as the Bridge to Physical Plausibility.
*   *Key Point:* 3DGS enables differentiable, self-supervised pre-training for autonomous driving (DLWM), moving beyond 2D pixel prediction to 3D geometric consistency.
*   *Source:* 2d6c7896320da62d8b6b68aca67f4f2d6fa17b52720184fd8f7b2f2f0d6942c6

*   **Slide 3: The Evaluation Gap**
*   *Headline:* Visual Realism ≠ Physical Plausibility.
*   *Key Point:* New benchmarks (RoboWM-Bench) are required to test if world model predictions translate into successful robotic actions, not just realistic video.
*   *Source:* ayzxybKvBJ

*   **Slide 4: Interactive Embodied AI**
*   *Headline:* Human-in-the-Loop and Modular Coupling.
*   *Key Point:* Integration of human pose control (Generated Reality) and bidirectional coupling of LLMs with World Models (ModularAgent) enables open-ended embodied decision-making.
*   *Source:* cvf_2a88577adf79bbc19c9f; f84e5ee54d4a7c3f71f65e442929765d4ee4be7ecec7f90f8898b69553316115
