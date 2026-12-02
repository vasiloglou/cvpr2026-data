# Structured Presenter Script

### [SLIDE 1] sl_01_embodied-ai-robotics-and-vision-language-a
**SAY:**
> Embodied AI, Robotics, and Vision-Language-Action Agents. Embodied AI, Robotics, and Vision-Language-Action Agents: title cover slide by design; the thesis and its clusters are carried by the opening narration, not a drawn map. A Taxonomy and Architecture of Physical AI Models is the source to keep in mind here.

### [SLIDE 2] s-events
**SAY:**
> What this talk draws on. Prepared by Nikolaos Vasiloglou. A Taxonomy and Architecture of Physical AI Models is the source to keep in mind here.

### [SLIDE 3] sl_02_embodied-ai-and-the-sense-plan-act-loop
**SAY:**
> Embodied AI and the Sense-Plan-Act Loop. Embodied AI and the Sense-Plan-Act Loop: Closed sense-plan-act loop showing visual and proprioceptive inputs flowing through encoders to predicted actions that feed back into the world. A Taxonomy and Architecture of Physical AI Models is the source to keep in mind here.

### [SLIDE 4] sl_03_what-vla-means-vision-language-and-action
**SAY:**
> What VLA Means: Vision, Language, and Action in One Model. What VLA Means: Vision, Language, and Action in One Model: A single VLA block ingesting an image and a language instruction and emitting robot actions, annotated with the generalist-policy example. 4th Workshop on Generative Models for Computer Vision is the source to keep in mind here.

### [SLIDE 5] sl_04_three-deficiencies-of-reactive-2d-centric
**SAY:**
> Three Deficiencies of Reactive, 2D-Centric VLA Policies. Three Deficiencies of Reactive, 2D-Centric VLA Policies: Three-row matrix listing each deficiency of reactive 2D VLAs against the failure mode it produces and the supporting source. Learning to See and Act: Task-Aware Virtual View Exploration for Robotic Manipulation is the source to keep in mind here.

### [SLIDE 6] sl_05_from-reactive-vlas-to-spatial-stateful-fai
**SAY:**
> From Reactive VLAs to Spatial, Stateful, Failure-Aware Agents. From Reactive VLAs to Spatial, Stateful, Failure-Aware Agents: Layered agent stack replacing a flat reactive VLA: perception with 3D grounding, active sensing, VLA policy core, memory, and recovery. Learning to See and Act: Task-Aware Virtual View Exploration for Robotic Manipulation is the source to keep in mind here.

### [SLIDE 7] sl_06_why-2d-trained-vlms-fail-at-physical-geome
**SAY:**
> Why 2D-Trained VLMs Fail at Physical Geometry. Why 2D-Trained VLMs Fail at Physical Geometry: Maps what 2D-trained VLMs provide (semantics) against what embodied action requires (metric geometry), showing the unfilled gap. Abstract 3D Perception for Spatial Intelligence in Vision-Language Models is the source to keep in mind here.

### [SLIDE 8] sl_07_abstract-boxes-and-structural-guidance-bri
**SAY:**
> Abstract Boxes and Structural Guidance Bridge the Gap. Abstract Boxes and Structural Guidance Bridge the Gap: Two parallel pipelines showing how SandboxVLM and S²-MLLM inject 3D structure into a VLM without full reconstruction at inference. Abstract 3D Perception for Spatial Intelligence in Vision-Language Models is the source to keep in mind here.

### [SLIDE 9] sl_08_configuration-robust-detection-for-changin
**SAY:**
> Configuration-Robust Detection for Changing Sensor Rigs. Configuration-Robust Detection for Changing Sensor Rigs: Contrasts brittle fixed-rig detection against CoIn3D's configuration-invariance and STUR3D's spatio-temporal unification. CoIn3D: Revisiting Configuration-Invariant Multi-Camera 3D Object Detection is the source to keep in mind here.

### [SLIDE 10] sl_09_3d-perception-that-runs-online-at-the-edge
**SAY:**
> 3D Perception That Runs Online, at the Edge. 3D Perception That Runs Online, at the Edge: Positions ESAM++ (efficient online edge perception) and Percept-WAM (world-token VLM) on axes of latency versus perception quality under real deployment. ESAM++: Efficient Online 3D Perception on the Edge is the source to keep in mind here.

### [SLIDE 11] sl_10_3d-pretraining-cuts-robot-data-demand-by-2
**SAY:**
> 3D Pretraining Cuts Robot Data Demand by 20x. 3D Pretraining Cuts Robot Data Demand by 20x: Two-stage pipeline: 3D spatial pretraining of a VLM feeds a downstream VLA that reaches SOTA manipulation with far less robot data. SPEAR-1 is the source to keep in mind here.

### [SLIDE 12] sl_11_active-sensing-and-fast-tactile-paths-beat
**SAY:**
> Active Sensing and Fast Tactile Paths Beat Passive Loops. Active Sensing and Fast Tactile Paths Beat Passive Loops: Dual-rate agent: SaPaVe active-camera loop feeds a slow semantic path while AT-VLA runs a fast tactile reaction path in parallel. SaPaVe: Towards Active Perception and Manipulation in Vision-Language Action Models for Robotics is the source to keep in mind here.

### [SLIDE 13] sl_12_morphology-aware-action-interfaces-enable
**SAY:**
> Morphology-Aware Action Interfaces Enable Cross-Body Transfer. Morphology-Aware Action Interfaces Enable Cross-Body Transfer: Contrast between fixed-size per-timestep action vectors and SAT's variable-length joint-wise trajectories, tagged by an Embodied Joint Codebook and generated by flow matching. Structural Action Transformer for 3D Dexterous Manipulation is the source to keep in mind here.

### [SLIDE 14] sl_13_reusable-adaptation-and-continual-sim-to-r
**SAY:**
> Reusable Adaptation and Continual Sim-to-Real Cut Retraining. Reusable Adaptation and Continual Sim-to-Real Cut Retraining: Two efficiency mechanisms: a reusable cross-modal adapter and GeCo-SRT's geometry-aware MoE with prioritized replay for continual sim-to-real. Decoupled and Reusable Adaptation for Efficient Cross-Modal Transfer is the source to keep in mind here.

### [SLIDE 15] sl_14_what-a-world-model-is-imagining-the-conseq
**SAY:**
> What a World Model Is: Imagining the Consequences of Action. What a World Model Is: Imagining the Consequences of Action: Loop showing state and action feeding a learned dynamics model that predicts next state, used to score outcomes before real execution. Embodied Intelligence with World Models is the source to keep in mind here.

### [SLIDE 16] sl_15_from-video-generation-to-reward-simulation
**SAY:**
> From Video Generation to Simulation, Evaluation, and Control. From Video Generation to Simulation, Evaluation, and Control: Contrast old video-generation world models against operational world models spanning simulation, evaluation, and unified control. Motus: A Unified Latent Action World Model is the source to keep in mind here.

### [SLIDE 17] sl_16_the-imagination-control-gap-plausible-is-n
**SAY:**
> The Imagination-Control Gap: Plausible Is Not Reliable. The Imagination-Control Gap: Plausible Is Not Reliable: Axes of visual plausibility versus dynamic validity, showing appearance-only rollouts as high-plausibility low-validity and DynBridge closing the gap. DynBridge: Bridging Imagination and Control through Interaction Dynamics for Robot Manipulation is the source to keep in mind here.

### [SLIDE 18] sl_17_closing-the-gap-reasoning-data-and-whole-b
**SAY:**
> Closing the Gap: Reasoning, Data, and Whole-Body Control. Closing the Gap: Reasoning, Data, and Whole-Body Control: Dual-system agent with slow reasoning and fast control, fed by scaled synthetic trajectories, driving whole-body manipulation. 1st Workshop on Multi-Agent Robotic Systems: Scaling with Compositional Intelligence is the source to keep in mind here.

### [SLIDE 19] sl_18_statefulness-the-line-between-a-policy-and
**SAY:**
> Statefulness: The Line Between a Policy and an Agent. Statefulness: The Line Between a Policy and an Agent: Two-column contrast between a stateless action predictor and a stateful long-horizon agent across four capability axes. FLARE: A Failure-Aware Framework for Autonomous Correction and Recovery in Visual-Language Robotic Manipulation is the source to keep in mind here.

### [SLIDE 20] sl_19_flare-making-failure-detection-and-recover
**SAY:**
> FLARE: Failure Detection and Recovery, Built In. FLARE: Failure Detection and Recovery, Built In: Closed-loop pipeline where an online MLLM monitor branches execution into continued action, Retry, or Reset. FLARE: A Failure-Aware Framework for Autonomous Correction and Recovery in Visual-Language Robotic Manipulation is the source to keep in mind here.

### [SLIDE 21] sl_20_memory-and-theory-of-mind-reasoning-about
**SAY:**
> Memory and Theory-of-Mind: Reasoning About Humans. Memory and Theory-of-Mind: Reasoning About Humans: Layered memory and social reasoning stack showing perceptual history, environmental belief, and human-intent inference feeding action. Semantic Audio-Visual Navigation in Continuous Environments is the source to keep in mind here.

### [SLIDE 22] sl_21_social-awareness-completes-the-reliable-lo
**SAY:**
> Social Awareness Completes the Reliable Long-Horizon Agent. Social Awareness Completes the Reliable Long-Horizon Agent: Four-quadrant synthesis mapping the assigned works onto memory, recovery, theory-of-mind, and social-awareness axes of agent reliability. SocialNav: Training Human-Inspired Foundation Model for Socially-Aware Embodied Navigation is the source to keep in mind here.

### [SLIDE 23] sl_22_safety-is-an-architectural-property-not-an
**SAY:**
> Safety Is an Architectural Property, Not an Input Filter. Safety Is an Architectural Property, Not an Input Filter: Flow-matching VLA pipeline showing where a dynamics-level backdoor injects, and the assurance layers that nominal success testing misses. FlowHijack: A Dynamics-Aware Backdoor Attack on Flow-Matching Vision-Language-Action Models is the source to keep in mind here.

### [SLIDE 24] sl_23_humanoid-whole-body-control-closes-the-sim
**SAY:**
> Two Routes to Humanoid Whole-Body Sim-to-Real Control. Two Routes to Humanoid Whole-Body Sim-to-Real Control: Two humanoid control architectures compared: end-to-end language-action model with RL residual head versus modular RL-retargeting plus state estimation. Sentinel is the source to keep in mind here.

### [SLIDE 25] sl_24_decentralized-policies-scale-multi-agent-i
**SAY:**
> Decentralized Policies Scale Multi-Agent Interaction. Decentralized Policies Scale Multi-Agent Interaction: Decentralized transformer policy shared across N agents cooperating on one object, beside a separate tactile and articulated-object dataset. TeamHOI is the source to keep in mind here.

### [SLIDE 26] sl_25_honest-benchmarks-evaluation-is-fragmented
**SAY:**
> Honest Benchmarks: Evaluation Is Fragmented by Design. Honest Benchmarks: Evaluation Is Fragmented by Design: Matrix of embodied benchmarks against evaluation axes, showing gaps where no shared protocol measures the same agent across capabilities. RobotSeg: A Model and Dataset for Segmenting Robots in Image and Video is the source to keep in mind here.

### [SLIDE 27] s-resources
**SAY:**
> Sources & further reading. Prepared by Nikolaos Vasiloglou.
