# Structured Presenter Script

### [SLIDE 1] sl_01_video-understanding-generation-and-world-m
**SAY:**
> Video Understanding, Generation, and World Models. Video Understanding, Generation, and World Models: the field frame and its anchor evidence. InternVideo-Next: Towards World-Understanding Video Models is the source to keep in mind here.

### [SLIDE 2] s-events
**SAY:**
> What this talk draws on. Prepared by Nikolaos Vasiloglou. InternVideo-Next: Towards World-Understanding Video Models is the source to keep in mind here.

### [SLIDE 3] sl_02_three-video-tasks-one-shared-objective-mod
**SAY:**
> Three Video Tasks, One Shared Objective: Modeling State. Three Video Tasks, One Shared Objective: Modeling State: Three video tasks (understand, generate, predict) mapped onto their old frame-centric framing versus the new shared state-centric framing. InternVideo-Next: Towards World-Understanding Video Models is the source to keep in mind here.

### [SLIDE 4] sl_03_understanding-as-latent-world-modeling-int
**SAY:**
> Understanding as Latent World Modeling: InternVideo-Next. Understanding as Latent World Modeling: InternVideo-Next: InternVideo-Next Encoder–Predictor–Decoder pipeline highlighting the predictor as a latent world model distinct from caption supervision and pixel reconstructio. InternVideo-Next: Towards World-Understanding Video Models is the source to keep in mind here.

### [SLIDE 5] sl_04_decoupling-dynamics-from-appearance-for-tr
**SAY:**
> Decoupling Dynamics from Appearance for Transferable Action. Decoupling Dynamics from Appearance for Transferable Action: VideoWorld 2 splitting an unlabeled video stream into an appearance channel and a decoupled latent action-dynamics channel that transfers to a new environment. VideoWorld 2: Learning Transferable Knowledge from Real-world Videos is the source to keep in mind here.

### [SLIDE 6] sl_05_physical-state-and-geometry-objects-physic
**SAY:**
> Physical State and Geometry: Objects, Physics, and 4D Lifting. Physical State and Geometry: Objects, Physics, and 4D Lifting: Two axes of physical/geometric state modeling: probabilistic object-state inference for physics vs. 2D-to-3D lifting for grounding, both feeding a shared evolvi. Physical Object Understanding with a Physically Controllable World Model is the source to keep in mind here.

### [SLIDE 7] sl_06_the-illusion-of-temporal-competence-in-vid
**SAY:**
> The Illusion of Temporal Competence in Video-QA. The Illusion of Temporal Competence in Video-QA: Contrasts standard video-QA (spatial shortcut available) against temporal-only benchmarks (shortcut removed) and the resulting collapse in model accuracy. Time Blindness: Why Video-Language Models Can’t See What Humans Can? is the source to keep in mind here.

### [SLIDE 8] sl_07_high-frame-rate-perception-a-measured-capa
**SAY:**
> High Frame-Rate Perception: A Measured Capability Gap. High Frame-Rate Perception: A Measured Capability Gap: Bar chart of SOTA VLM accuracy on FPS-Bench against the ~7 FPS temporal demand, highlighting the downsampling bottleneck. FPS-Bench: A Benchmark for High Frame-Rate Video Understanding is the source to keep in mind here.

### [SLIDE 9] sl_08_why-uniform-sampling-and-language-shortcut
**SAY:**
> Why Uniform Sampling and Language Shortcuts Cause the Failure. Why Uniform Sampling and Language Shortcuts Cause the Failure: Traces the failure path from uniform sampling noise through early-layer language retrieval, showing where true temporal perception is bypassed. Attention Knockout Study is the source to keep in mind here.

### [SLIDE 10] sl_09_redesigning-evaluation-and-perception-arou
**SAY:**
> Redesigning Evaluation and Perception Around Temporal Evidence. Redesigning Evaluation and Perception Around Temporal Evidence: Maps the two-axis fix: benchmark design that removes shortcuts versus perception design that acquires fast, targeted evidence. FPS-Bench: A Benchmark for High Frame-Rate Video Understanding is the source to keep in mind here.

### [SLIDE 11] sl_10_beyond-left-of-testing-object-interaction
**SAY:**
> Beyond 'Left Of': Testing Object Interaction Directly. Beyond 'Left Of': Testing Object Interaction Directly: Two columns contrasting coarse spatial-relation questions with BOP-ASK object-interaction questions across evaluation axes. BOP-ASK: Object-Interaction Reasoning for Vision-Language Models is the source to keep in mind here.

### [SLIDE 12] sl_11_evolving-state-assembly-motion-and-multi-s
**SAY:**
> Evolving State: Assembly, Motion, and Multi-Speaker Dynamics. Evolving State: Assembly, Motion, and Multi-Speaker Dynamics: Timeline showing state evolution in two settings: furniture parts assembling step by step, and speaker-addressee attention shifting across turns. Flat-Pack Bench: Evaluating Spatio-Temporal Understanding in Large Vision-Language Models through Furniture Assembly is the source to keep in mind here.

### [SLIDE 13] sl_12_grading-the-reasoning-steps-not-just-the-f
**SAY:**
> Grading the Reasoning Steps, Not Just the Final Answer. Grading the Reasoning Steps, Not Just the Final Answer: Contrast between answer-only evaluation and Minerva-Ego's step-level evaluation, plus a synthesis row uniting the section's benchmarks. Minerva-Ego: Spatiotemporal Hints for Egocentric Video Understanding is the source to keep in mind here.

### [SLIDE 14] sl_13_why-uniform-sampling-fails-long-video
**SAY:**
> Why Uniform Sampling Fails Long Video. Why Uniform Sampling Fails Long Video: Two-axis map contrasting dense vs sparse uniform sampling against the adaptive selective-computation regime that resolves the cost/recall tension. AdaSpark: Adaptive Sparsity for Efficient Long-Video Understanding is the source to keep in mind here.

### [SLIDE 15] sl_14_structured-sparsity-cubes-motion-and-token
**SAY:**
> Structured Sparsity: Cubes, Motion, and Token Routing. Structured Sparsity: Cubes, Motion, and Token Routing: Pipeline showing raw video split into spatiotemporal cubes, keyframe/motion decoupling, and local+global token routing into a Video-LLM. AdaSpark: Adaptive Sparsity for Efficient Long-Video Understanding is the source to keep in mind here.

### [SLIDE 16] sl_15_memory-and-dual-mode-reasoning-as-the-midd
**SAY:**
> Memory and Dual-Mode Reasoning as the Middle Layer. Memory and Dual-Mode Reasoning as the Middle Layer: Flow from streaming video into a visual memory store, with a dual-mode router deciding light vs heavy reasoning per segment before answering. Scaling the Long Video Understanding of Multimodal Large Language Models via Visual Memory Mechanism is the source to keep in mind here.

### [SLIDE 17] sl_16_speculative-temporal-reasoning-draft-then
**SAY:**
> Speculative Temporal Reasoning: Draft Then Verify. Speculative Temporal Reasoning: Draft Then Verify: Two-stage draft-verify loop: small model proposes candidate frames from the full video; large model verifies and answers, with recall-ceiling risk annotated. Thinking with Drafts: Speculative Temporal Reasoning for Efficient Long Video Understanding is the source to keep in mind here.

### [SLIDE 18] sl_17_from-compression-to-agency-retrieval-drive
**SAY:**
> From Compression to Agency: Retrieval-Driven Perception. From Compression to Agency: Retrieval-Driven Perception: Matrix comparing perception paradigms (uniform, sparsity, memory, speculative, agentic) across compute, evidence recall, and mechanism. VideoThinker is the source to keep in mind here.

### [SLIDE 19] sl_18_from-text-to-video-to-action-to-world-simu
**SAY:**
> From Text-to-Video to Action-to-World Simulation. From Text-to-Video to Action-to-World Simulation: Progression from text-to-video appearance synthesis to action-conditioned world simulation with a state-update loop. Genie 3 as a First Step to Open-Ended World Generation is the source to keep in mind here.

### [SLIDE 20] sl_19_versecrafter-explicit-4d-geometric-control
**SAY:**
> VerseCrafter: Explicit 4D Geometric Control of Scenes. VerseCrafter: Explicit 4D Geometric Control of Scenes: VerseCrafter's 4D control representation feeding a video world model with separate camera and object channels. VerseCrafter: Dynamic Realistic Video World Model with 4D Geometric Control is the source to keep in mind here.

### [SLIDE 21] sl_20_action-conditioning-for-robotics-and-inter
**SAY:**
> Action Conditioning for Robotics and Interactive Games. Action Conditioning for Robotics and Interactive Games: Two action-conditioning regimes — embodied robot-action simulation and interactive dual-channel game control. Embodied Intelligence with World Models is the source to keep in mind here.

### [SLIDE 22] sl_21_long-horizon-simulation-meets-efficient-fr
**SAY:**
> Long-Horizon Simulation Meets Efficient Frame Generation. Long-Horizon Simulation Meets Efficient Frame Generation: Trade-off between simulation horizon length and per-frame generation cost, with next-frame-rate prediction shifting the frontier. TempoMaster: Efficient Long Video Generation via Next-Frame-Rate Prediction is the source to keep in mind here.

### [SLIDE 23] sl_22_photorealism-is-not-physics-the-gravity-fa
**SAY:**
> Photorealism Is Not Physics: The Gravity Failure. Photorealism Is Not Physics: The Gravity Failure: Two-axis map separating visual realism from physical fidelity, showing where current generators fall (high realism, low physics). event_media_caption:yt-organizer-channels-20260917-caption:Jmt6YCzY8ks is the source to keep in mind here.

### [SLIDE 24] sl_23_simulators-in-the-loop-and-test-time-self
**SAY:**
> Simulators in the Loop and Test-Time Self-Critique. Simulators in the Loop and Test-Time Self-Critique: Parallel inference-time correction loops: physics simulator feedback and VLM self-critique feedback around a frozen generator. Physical Simulator In-the-Loop Video Generation is the source to keep in mind here.

### [SLIDE 25] sl_24_bounded-drift-making-long-horizons-provabl
**SAY:**
> Bounded Drift: Making Long Horizons Provably Stable. Bounded Drift: Making Long Horizons Provably Stable: Schematic text matrix stating, for naive rollout and the two bound sources, the mechanism, the claimed error behaviour, and what the claim rests on; no error curve is plotted because no measured error values are bound. Spectral World Models: Provably Consistent Long-Horizon Video Generation via Koopman Operator Decomposition is the source to keep in mind here.

### [SLIDE 26] sl_25_closing-the-train-inference-gap-for-deploy
**SAY:**
> Closing the Train-Inference Gap for Deployable Worlds. Closing the Train-Inference Gap for Deployable Worlds: Matrix mapping two deployment gaps (train-inference mismatch, output validity) to their remedies (causal distillation, structural-output evaluation). Causal Distillation for Interactive Video World Models is the source to keep in mind here.

### [SLIDE 27] s-resources
**SAY:**
> Sources & further reading. Prepared by Nikolaos Vasiloglou.
