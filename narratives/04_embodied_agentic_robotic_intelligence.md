# Embodied AI, Robotics, and Vision-Language-Action Agents
Status: deep-narrative-v1

## Executive Summary

Embodied AI is moving beyond the first-generation vision-language-action premise that a sufficiently large end-to-end model can map camera images and instructions directly to robot commands. The conference evidence instead points toward agents that are explicitly spatial, predictive, stateful, and failure-aware. Three deficiencies of reactive, 2D-centric policies are driving this transition: weak geometric grounding, limited access to embodied training data, and brittleness when an action sequence departs from its nominal trajectory. The emerging answer is not simply a larger VLA model. It is a layered agent in which 3D representations, memory, world models, active sensing, fast contact feedback, and recovery mechanisms constrain or complement the learned action policy.

A recurring architectural principle is **selective decoupling**. SaPaVe separates camera motion from manipulation; AT-VLA separates relatively slow semantic processing from contact-sensitive tactile response; FLARE separates normal execution from retry and reset behavior; Retrieval-VLA adds an external experience memory rather than requiring every adaptation to be absorbed into parameters. Structural Action Transformer similarly changes the action interface itself, representing control around robot structure to support transfer across embodiments. These systems remain learned and often end-to-end at important stages, but they no longer treat perception, reasoning, and action as an undifferentiated sequence-prediction problem.

World models are taking on a correspondingly more operational role. RoboScape-R uses a unified reward-observation model to derive endogenous rewards from learned state-transition dynamics, while conference talks describe action-conditioned models as simulators for policy execution and safety evaluation. Motus seeks to unify understanding, prediction, and control through latent actions. Yet this progress exposes an “imagination-control gap”: a rollout can be visually convincing without being dynamically reliable enough to support control. Consequently, the most consequential world-model research is shifting from video plausibility toward action-conditioned transitions, counterfactual evaluation, reward generation, and physics-aware policy training.

The result is a field whose center of gravity is moving from isolated task success toward **generalization under operational uncertainty**. Generalization now means more than handling a new instruction: it includes altered camera configurations, unseen scenes, different robot morphologies, sparse or multimodal observations, contact events, social constraints, and recoverable execution failures. Safety is also becoming inseparable from model architecture. FlowHijack demonstrates that flow-matching action generation introduces a dynamics-level attack surface, while FLARE shows why benign robustness requires explicit monitoring and recovery. The practical frontier is therefore not a single universal robot model, but a unified agent interface built from components with different spatial, temporal, and safety responsibilities.

## Key Findings

- **3D grounding is becoming a control prerequisite rather than an auxiliary perception task.** *Abstract 3D Perception for Spatial Intelligence in Vision-Language Models* introduces SandboxVLM, which uses abstract bounding boxes to encode geometry and bridge the gap between 2D VLM pretraining and 3D reasoning. *S²-MLLM* uses structural guidance from feed-forward 3D reconstruction while avoiding explicit point-cloud reconstruction at inference.

- **Robust embodied perception increasingly models sensor configuration explicitly.** *CoIn3D* incorporates spatial priors through spatial-aware feature modulation and camera-aware data augmentation to make multi-camera 3D detection less dependent on a fixed camera arrangement.

- **Active perception is being integrated into the policy rather than treated as preprocessing.** *SaPaVe* decouples camera and manipulation actions, first learning semantic camera control and then jointly optimizing sensing and manipulation from hybrid data.

- **Experience retrieval is emerging as an alternative to repeated VLA fine-tuning.** *Retrieval-VLA* abstracts scenes into sparse object-centric keypoints and uses lightweight cross-attention to retrieve relevant action plans from a memory buffer at inference time, enabling training-free in-context adaptation.

- **Cross-embodiment control is shifting toward structural action representations.** *Structural Action Transformer for 3D Dexterous Manipulation* uses a structural-centric 3D policy and flow matching to support skill transfer across high-degree-of-freedom robotic hands. The evidence supports transfer claims, but not unrestricted zero-shot transfer to arbitrary unseen morphologies.

- **World models are becoming reward models, simulators, and policy evaluators.** *RoboScape-R* generates endogenous rewards from learned transition dynamics; *Motus* pursues a unified latent-action model for understanding, world modeling, and control; and the “Embodied Intelligence with World Models” talk describes action-conditioned rollout simulation for task and safety evaluation.

- **Fast/slow multimodal processing is a practical response to contact-rich manipulation.** *AT-VLA* dynamically injects tactile feedback and decouples sensory processing to preserve real-time reaction, rather than forcing all modalities through a single uniformly paced reasoning stream.

- **Long-horizon reliability requires explicit recovery semantics.** *FLARE* introduces “Retry” and “Reset” modes coordinated by an online multimodal monitor, reframing failure detection and recovery as first-class policy capabilities.

- **Flow-based action policies create new security risks.** *FlowHijack* targets the vector-field dynamics of flow-matching VLAs and is designed to preserve normal task behavior while triggering malicious actions, indicating that standard benign-performance tests are insufficient for policy assurance.

- **Evaluation is diversifying beyond static manipulation success.** Visible benchmarks and artifacts include PanoEnv-QA for panoramic spatial intelligence, SAVN-CE for semantic audio-visual navigation in continuous environments, EmbodiedBench for embodied VLM adaptation, UnrealSpace for controlled spatial evaluation, and RobotSeg for robot segmentation in images and video.

- **Synthetic data is best interpreted as a scaling bridge, not a complete substitute for physical experience.** The reconciled deep dives identify transferable gains from simulation, generated trajectories, and human-video-derived supervision, while also emphasizing persistent kinematic and physical-validity gaps.

## Detailed Analysis

### 1. From 2D Recognition to Geometry That Can Support Action

The most fundamental change is the treatment of spatial perception. Conventional VLMs inherit strong semantic priors from image-text training but often lack the coordinate consistency, depth awareness, and viewpoint invariance required for physical action. The relevant papers address this limitation at several different representation levels.

SandboxVLM, introduced in *Abstract 3D Perception for Spatial Intelligence in Vision-Language Models*, encodes geometric structure through abstract bounding boxes. The central methodological choice is significant: rather than requiring a language model to consume a dense reconstruction directly, the framework supplies a simplified spatial abstraction closer to the representations on which a 2D-trained VLM can reason. The reported purpose is to close the modality gap between 2D pretraining and tasks involving spatial cognition or physical understanding. The field-level interpretation is that successful 3D reasoning may not require every model to become a complete geometric reconstruction system; compact intermediate geometry can act as a translation layer between perception and reasoning.

*S²-MLLM: Boosting Spatial Reasoning Capability of MLLMs for 3D Visual Grounding with Structural Guidance* follows a complementary route. It uses the structure awareness of feed-forward 3D reconstruction as guidance, but the resulting model is intended to reason about 3D scenes without reconstructing an explicit point cloud at inference. This design addresses an important systems constraint: explicit 3D reconstruction can improve grounding but adds compute, latency, and pipeline dependencies. S²-MLLM therefore represents a broader pattern of distilling geometric structure into a model that can later use it implicitly.

Other papers focus on the stability of the perception substrate itself. CoIn3D addresses configuration-invariant multi-camera 3D object detection through spatial-aware feature modulation and camera-aware data augmentation. This targets a deployment failure mode that benchmark-centric perception systems can obscure: camera placement and calibration conventions change across platforms. Stream3D similarly moves zero-shot 3D instance segmentation from offline, full-sequence processing toward streaming operation, using multi-view noise-mask filtering and manifold refinement. Together, these works suggest that embodied perception is being judged not only by recognition quality but by whether it survives online operation and altered sensor geometry.

The benchmark landscape is expanding accordingly. PanoEnv includes the PanoEnv-QA benchmark and an RL-enhanced PanoEnv-RL model for 360-degree spatial intelligence. UnrealSpace uses controllable simulation to analyze spatial understanding and reasoning under controlled conditions. SCP addresses spatial causal prediction in video, extending evaluation from static relations to dynamic evolution. These artifacts matter because a robot can answer a static spatial question correctly while still failing to predict how a scene will change after contact or motion.

The principal limitation is that the supplied extracts do not provide comparable numerical results across these benchmarks. It is therefore not possible to establish a quantitative ordering among abstract-box representations, structurally guided MLLMs, explicit reconstruction, and streaming 3D methods. More importantly, success on visual grounding or panoramic QA does not by itself establish closed-loop manipulation reliability. The next evaluation step should connect geometric reasoning errors to downstream action failures.

### 2. VLA Adaptation Is Moving from Parameter Updates to Memory, Priors, and Structure

The early VLA paradigm framed adaptation primarily as fine-tuning on additional robot demonstrations. The current evidence shows a broader design space: retrieval at inference, parameter-efficient post-training, feasible-action regularization, and morphology-aware action representations.

Retrieval-VLA is the clearest example of non-parametric adaptation. It converts scenes into sparse, object-centric keypoints and uses the current scene as a query over a memory of action plans. A lightweight cross-attention module then conditions the VLA on the retrieved experience. Because the mechanism is described as training-free and plug-and-play, its practical appeal lies in adapting behavior without repeatedly modifying the base policy. This resembles case-based control: the foundation model supplies broad competence, while external memory supplies task- or scene-specific precedents.

The limitations are equally important. Retrieval can only help when the memory contains experiences that are relevant under the chosen scene abstraction. Sparse keypoints may improve invariance and retrieval efficiency, but they can omit material properties, hidden state, contact history, or embodiment-specific constraints. An action plan that is geometrically similar may still be dynamically inappropriate. Evaluation should therefore distinguish retrieval relevance from execution feasibility and measure how performance degrades as the query scene diverges from stored experience.

Other work retains parameter adaptation but tries to make it cheaper or safer. SPARK is presented as a simple post-training method for adapting pretrained knowledge to robot control while preserving temporal dynamics and pretrained competence. MoE-DoRA is a parameter-efficient method designed for embodied VLM agents and evaluated on EmbodiedBench. The feasible-action-neighborhood regularizer adds a policy prior intended to improve sample efficiency and generalization during VLA fine-tuning. These methods share a premise: broad visual-language pretraining is useful, but naïve fine-tuning can be data-inefficient or can distort useful prior knowledge.

Structural Action Transformer addresses an even deeper transfer problem—the incompatibility of action spaces across robot bodies. Its structural-centric perspective and flow-matching policy are intended to transfer dexterous skills across high-degree-of-freedom hands. This shifts the representation from a platform-specific control vector toward tokens organized around morphology. If robust, such a representation could let a common reasoning layer drive multiple embodiments through embodiment-aware decoders.

Conference-talk evidence reinforces the generalization objective. The “Generalization in Embodied AI and Physical Robots” segment reports a generalist policy, PIO7, performing complex tasks including laundry folding and screwing, with performance described as comparable to or better than fine-tuned specialists and with compositional generalization. Because the supplied segment does not include the underlying benchmark table or exact values, this should be treated as a reported qualitative result rather than a verified cross-system ranking.

The broader lesson is that scaling embodied agents will likely require a hierarchy of adaptation mechanisms. Retrieval is attractive for rapid, reversible adaptation; parameter-efficient post-training is suitable for persistent domain changes; structural action interfaces are required when the embodiment itself changes. Treating all three as the same “fine-tuning” problem obscures their different data and assurance requirements.

### 3. World Models Are Being Recast as Operational Components

World models have long promised that an agent could learn by predicting the consequences of actions. What changed is the specificity of their role. The current work does not use generation only to visualize possible futures; it uses learned dynamics to create rewards, evaluate policies, synthesize training experience, and mediate between high-level intent and low-level control.

RoboScape-R introduces a unified reward-observation world model for reinforcement learning. Its endogenous reward mechanism derives training signals from the model’s understanding of state transitions rather than relying only on task-specific, manually engineered rewards. This could improve transfer when explicit reward design is expensive or incomplete. It also creates a new dependency: if the transition model misunderstands the physical significance of a state change, the generated reward may systematically reinforce the wrong behavior.

Motus attacks fragmentation from another direction. Its premise is that embodied systems are commonly divided into separate models for understanding, world modeling, and control even though the deployed agent must behave as one system. A unified latent-action world model provides a shared internal interface across these functions. The potential advantage is coherent representation learning; the risk is that errors become harder to localize when perception, dynamics, and control share latent variables.

The “Embodied Intelligence with World Models” talk provides the operational framing: train models conditioned on robot actions, simulate policy executions, and use those rollouts to assess task performance and safety. A separate conference segment describes Wayve’s use of end-to-end learning, generative world models, and VLA-style systems in autonomous driving. These examples place robotics world models on the same trajectory as learned simulation in driving: the desired artifact is not merely realistic video but an interactive environment whose counterfactuals are useful for control.

This is where the imagination-control gap becomes decisive. Visual coherence is not equivalent to dynamic validity. A rollout can depict a plausible grasp while misrepresenting force, collision, friction, latency, or the state of an occluded object. The reconciled deep-dive analysis highlights approaches that anchor generation in interaction dynamics, separate state from change, or use latent dynamics to align generated trajectories with physics. Those mechanisms are directionally important, but the source pack does not provide standardized physical-plausibility metrics with which to compare them.

Synthetic data should consequently be treated as a staged resource. Simulation and generated trajectories can expose a policy to broader scene and task variation, while human video can contribute semantic and procedural knowledge at much larger scale than robot demonstrations. But embodiment-specific refinement remains necessary because human kinematics, robot joint limits, sensing, and contact dynamics do not align automatically. The evidence supports synthetic data as a source of transferable priors; it does not establish that synthetic experience can replace real-world interaction across contact-rich domains.

### 4. Active Perception and Contact Feedback Reshape the Sense–Plan–Act Loop

The traditional sense–plan–act loop assumes that perception passively reports the world to a planner. SaPaVe and AT-VLA show why that assumption is insufficient for manipulation. An embodied agent often needs to move its sensors to reduce uncertainty, and once contact begins, it must react faster than a large semantic model can deliberate.

SaPaVe explicitly decouples camera and manipulation actions. It first trains semantic camera control and then jointly optimizes camera and manipulation behavior using hybrid data. This turns viewpoint selection into an action policy: the robot can seek an observation that makes the manipulation decision easier rather than accepting whatever is visible from a fixed camera. The design also makes an important distinction between sensing actions and task actions, even though both affect the trajectory.

This approach is particularly relevant under occlusion, clutter, and articulated-object interaction. The workshop evidence on “3D Spatial AI: From Egocentric Vision to Robotic Interaction” describes data involving manipulation, tactile sensing, and articulated objects in real-world environments such as IKEA. Such tasks cannot be reduced to identifying an object category. The agent must inspect joints and handles, infer state, choose contact points, and update its belief after movement.

AT-VLA applies temporal decoupling to multimodal feedback. It dynamically injects tactile information and separates sensory processing to improve reaction in contact-rich tasks. The architecture reflects the mismatch between modalities: language and visual semantics evolve comparatively slowly, while force and tactile signals can change abruptly at contact. Processing every modality through one slow reasoning path risks missing the moment at which a grasp slips or resistance changes.

The field-level implication is a shift toward dual-rate agents. A slower subsystem interprets instructions, objects, goals, and task progress; a faster subsystem handles local control and contact transients. This is compatible with the physical-AI talk’s sense–plan–act taxonomy, but it refines the loop into interacting timescales rather than three serial stages.

The main unresolved issue is coordination. A fast reflex can preserve stability while violating a high-level instruction, and a slow planner can issue goals that are locally unsafe. Adaptive gating also introduces its own failure modes: the system must detect when contact information is relevant, determine which tactile features to trust, and recover from sensor noise. Contact-rich benchmarks should report not only task completion but reaction latency, peak force, slip recovery, damage avoidance, and the consequences of missing or perturbed tactile inputs. Those metrics are not available in the supplied extracts.

### 5. Memory and Recovery Are Becoming Core Agent State

Long-horizon tasks expose a distinction between action generation and agent operation. A model can generate competent short action chunks yet fail as an agent because it loses track of prior observations, repeats a failed step, or cannot determine when to abandon a local strategy.

The source pack contains several approaches to state. Retrieval-VLA stores action plans outside the model and retrieves them by scene similarity. MAGNet, proposed with the SAVN-CE benchmark for semantic audio-visual navigation, uses memory-augmented multimodal reasoning to maintain goal-relevant evidence in continuous environments. MemoryVLA and Memer appear in the matched-paper context as related work on perceptual-cognitive memory and experience retrieval for robot control. Collectively, these systems indicate that memory is being split into at least three types: perceptual history, semantic or task state, and reusable control experience.

FLARE addresses what happens when memory shows that execution has gone wrong. Its “Retry” and “Reset” paradigm is coordinated by an online MLLM monitor that arbitrates between continued task execution and recovery skills. Retry preserves more of the current state and attempts a local correction; reset invokes a stronger recovery action intended to restore a viable state. This is more than an engineering safeguard. It gives the policy an explicit failure ontology and a mechanism for selecting among recovery costs.

The method’s value is clearest in long-horizon manipulation, where small early errors compound. A robot that slightly displaces an object may need to re-perceive and re-plan rather than replay the original action. Without recovery, benchmark success is dominated by whether the nominal trajectory happens to remain valid. With recovery, evaluation can measure whether the agent detects drift, chooses an appropriate intervention, and resumes progress.

However, an MLLM monitor can itself misdiagnose failure, reset unnecessarily, or miss a hazardous trajectory. Recovery benchmarks should therefore separate failure detection, recovery selection, and post-recovery completion. They should also account for time and wear: a system that eventually succeeds after many resets is operationally different from one that succeeds efficiently.

This line of work suggests that “statefulness” will be a defining boundary between VLA models and full embodied agents. A VLA predicts actions from context; an agent also records what it tried, recognizes the consequences, maintains uncertainty, and changes strategy when the world no longer matches its expectations.

### 6. Safety Must Cover Policy Dynamics, Not Only Instructions and Outputs

Embodied safety has often been framed as instruction filtering: reject a dangerous request before it reaches the controller. The evidence shows that this is necessary but insufficient. Safety failures can arise from perception errors, compromised action-generation dynamics, sensor perturbations, or a benign instruction executed in an unsafe state.

FlowHijack is particularly consequential because it targets flow-matching VLAs at the vector-field level. The attack is designed to leave benign task performance intact while producing malicious actions under a trigger. This makes aggregate success rates a poor security test: a compromised model may continue to look capable on standard tasks. Assurance for flow-based policies must inspect triggered behavior, trajectory distributions, action-field sensitivity, and training-data provenance, rather than relying only on nominal evaluation.

FLARE addresses non-adversarial failures through monitoring and recovery, but its existence also demonstrates why safety cannot be delegated to the base policy. The world-model talk’s use of action-conditioned simulation for safety evaluation offers another layer: candidate policy executions could be rolled out before deployment or, where latency permits, before a risky action. Yet the imagination-control gap limits the strength of any safety guarantee based on learned simulation. A world model that omits the relevant hazard can incorrectly certify a plan.

The reconciled safety analysis also points to planning-stage benchmarks for hazardous instructions and to adversarial evaluation in digital agents. These results are relevant to physical systems because high-level planners increasingly share VLM or MLLM components with GUI agents. Nevertheless, digital grounding and physical safety should not be conflated. A wrong click is reversible more often than a high-force collision, and physical systems have hidden state, inertia, and mechanical limits.

A credible safety stack should therefore include instruction-level screening, geometric and dynamic feasibility checks, anomaly detection over action trajectories, contact-level limits, external monitoring, and tested recovery skills. No single conference paper in the supplied evidence covers this entire stack. The important shift is that safety is now being treated as an architectural property of the agent rather than a post hoc content policy.

### 7. Benchmarks Are Expanding, but Evaluation Remains Fragmented

The visible benchmarks collectively cover a much wider slice of embodied intelligence than conventional tabletop manipulation. PanoEnv-QA evaluates spatial intelligence in panoramic environments. SAVN-CE combines semantic audio-visual reasoning with navigation in continuous 3D space. EmbodiedBench supports evaluation of embodied VLM adaptation. UnrealSpace offers controllable simulation for spatial analysis. SocialNav targets socially aware navigation through a hierarchical brain-action architecture. RobotSeg provides a model and dataset for robot segmentation, supporting perception, visual servoing, and sim-to-real work.

Additional artifacts test important system components. Stream3D concerns online zero-shot 3D instance segmentation rather than offline sequence processing. OminiMAG-SLAM studies online dual-graph optimization for multi-agent Gaussian SLAM. SurfaceGS represents dynamic urban driving scenes with surface-oriented Gaussian splatting. GHOST reconstructs category-agnostic hand-object interactions from monocular RGB video. These are not VLA policies by themselves, but they supply mapping, reconstruction, interaction modeling, and perception capabilities on which embodied agents depend.

The strength of this diversity is ecological coverage. The weakness is the lack of a shared evaluation framework. A model may perform well at 3D visual grounding but poorly at closed-loop navigation; another may recover from manipulation errors but depend on a fixed camera layout. Success rate alone also hides whether a system used extra views, external memory, privileged simulation state, reset access, or significantly greater inference time.

The field would benefit from benchmark suites that expose the same agent to controlled variations along several axes: camera configuration, object geometry, embodiment, sensory availability, instruction composition, dynamics shift, adversarial triggers, and recovery opportunities. Results should report nominal success, out-of-distribution success, intervention count, latency, safety violations, and recovery efficiency. Until such protocols exist, claims of “generalist” behavior should be interpreted within the exact sensor, morphology, and task distributions evaluated.

## Slide Brief

1. **From Reactive VLAs to Stateful Physical Agents**
- Old model: image and instruction directly to action.
- New stack: 3D grounding, memory, world models, active sensing, tactile reaction, and recovery.
- Core message: agent reliability is emerging from structured interfaces, not scale alone.

2. **The New Architecture Pattern: Unified Outside, Decoupled Inside**
- SaPaVe: camera actions versus manipulation actions.
- AT-VLA: slow semantic reasoning versus fast tactile response.
- FLARE: normal execution versus retry/reset recovery.
- Retrieval-VLA: parametric competence plus external experience memory.

3. **World Models Cross the Line from Generation to Control**
- RoboScape-R: learned transitions generate endogenous rewards.
- Motus: latent actions unify understanding, prediction, and control.
- Central risk: visually plausible rollouts can remain physically wrong—the imagination-control gap.

4. **Generalization Requires Better Interfaces**
- SandboxVLM and S²-MLLM inject 3D structure into VLM reasoning.
- CoIn3D targets changing camera configurations.
- Structural Action Transformer targets changing robot morphologies.
- Synthetic data broadens coverage but does not remove the need for embodiment-specific physical data.

5. **Safety Moves into the Policy and Runtime**
- FlowHijack exposes dynamics-level backdoors in flow-matching VLAs.
- FLARE makes failure detection and recovery explicit.
- Deck emphasis: nominal task success is no longer an adequate assurance metric.

## References And Sources

### Primary papers and artifacts

| Paper or artifact | Extraction or research ID | Local source path |
|---|---|---|
| *CoIn3D: Revisiting Configuration-Invariant Multi-Camera 3D Object Detection* | `paper:3617ca921c09297543aaae6fc8da1db43e399f535db15840b693309d324fd556` | `storage/download-corpus/artifacts/paper_pdf/3617ca921c09297543aaae6fc8da1db43e399f535db15840b693309d324fd556.pdf` |
| *Abstract 3D Perception for Spatial Intelligence in Vision-Language Models* | `paper:2d18ceb4ea8b69f25e3672d9b62fe88dace334757079dafe7fd8579cc89076d7` | `storage/download-corpus/artifacts/paper_pdf/2d18ceb4ea8b69f25e3672d9b62fe88dace334757079dafe7fd8579cc89076d7.pdf` |
| *RoboScape-R: Unified Reward-Observation World Models for Generalizable Robotics Training via RL* | `proceedings_paper:cvf_findings:cvf_7600cf9333d5ef14432f` | `storage/papers/proceedings/cvf_findings/cvf_7600cf9333d5ef14432f.pdf` |
| *Retrieval-VLA: Training-Free In-Context Adaptation for Vision-Language-Action Models* | `proceedings_paper:cvf_findings:cvf_28b829e3e0c905438f5a` | `storage/papers/proceedings/cvf_findings/cvf_28b829e3e0c905438f5a.pdf` |
| *Stream3D: Streaming Zero-Shot 3D Instance Segmentation with Multi-View Noise Mask Filtering and Manifold Refining* | `proceedings_paper:cvf_findings:cvf_c6deb77c861e1f06c257` | `storage/papers/proceedings/cvf_findings/cvf_c6deb77c861e1f06c257.pdf` |
| *PanoEnv: Exploring 3D Spatial Intelligence in Panoramic Environments with Reinforcement Learning* | `paper:42c5c1c5b1448baf307c717158ca0c293134b96644937ad8911d96e544c6eade` | `storage/download-corpus/artifacts/paper_pdf/42c5c1c5b1448baf307c717158ca0c293134b96644937ad8911d96e544c6eade.pdf` |
| *FlowHijack: A Dynamics-Aware Backdoor Attack on Flow-Matching Vision-Language-Action Models* | `paper:51a11a2d28ad352f0315946c72d9f2ab723188f00e61916b85b8fbb6a7b44f91` | `storage/download-corpus/artifacts/paper_pdf/51a11a2d28ad352f0315946c72d9f2ab723188f00e61916b85b8fbb6a7b44f91.pdf` |
| *SaPaVe: Towards Active Perception and Manipulation in Vision-Language-Action Models for Robotics* | `paper:5cb38a4a846d89cfcb65abf38fe41337f464f5d4a78e3b7c72fb37076eb1a8d1` | `storage/download-corpus/artifacts/paper_pdf/5cb38a4a846d89cfcb65abf38fe41337f464f5d4a78e3b7c72fb37076eb1a8d1.pdf` |
| *FLARE: A Failure-Aware Framework for Autonomous Correction and Recovery in Visual-Language Robotic Manipulation* | `paper:67ef451925bb7a4813a2cb63a15e8a89701b7b003ca71797783d4dcf21c58825` | `storage/download-corpus/artifacts/paper_pdf/67ef451925bb7a4813a2cb63a15e8a89701b7b003ca71797783d4dcf21c58825.pdf` |
| *S²-MLLM: Boosting Spatial Reasoning Capability of MLLMs for 3D Visual Grounding with Structural Guidance* | `paper:a4ef0ec1569844b368376a400427ddaf96f90bb64e30973b24a3c54e9efcff1e` | `storage/download-corpus/artifacts/paper_pdf/a4ef0ec1569844b368376a400427ddaf96f90bb64e30973b24a3c54e9efcff1e.pdf` |
| *Motus: A Unified Latent Action World Model* | `paper:f1d7c08285c76b689597f9ebda1bac528fcbb0dfb2f5f529aafa70cff6e2aa86` | `storage/download-corpus/artifacts/paper_pdf/f1d7c08285c76b689597f9ebda1bac528fcbb0dfb2f5f529aafa70cff6e2aa86.pdf` |
| *SCP: Spatial Causal Prediction in Video* | `proceedings_paper:cvf_findings:cvf_797113fb1eaac65d7e72` | `storage/papers/proceedings/cvf_findings/cvf_797113fb1eaac65d7e72.pdf` |
| *UnrealSpace: Analyzing Spatial Understanding and Reasoning in Controllable Simulation* | `proceedings_paper:cvf_findings:cvf_93353736cf9efbaa8abb` | `storage/papers/proceedings/cvf_findings/cvf_93353736cf9efbaa8abb.pdf` |
| *AT-VLA: Adaptive Tactile Injection for Enhanced Feedback Reaction in Vision-Language-Action Models* | `paper_abstract:1a9c308f58242b821db083a61f2f12c6e6dd5e6bd933bc2e494db12588ac3d17` | `storage/corpus/paper-text/cvpr2026-main-paper-1a9c308f58242b821db083a61f2f12c6e6dd5e6bd933bc2e494db12588ac3d17-a1cb449341ca.txt` |
| *Structural Action Transformer for 3D Dexterous Manipulation* | `paper_abstract:b3251e76730de384b47544080a25c2ddd0cc91ed32ee630dd83d81983930cc88` | `storage/corpus/paper-text/cvpr2026-main-paper-b3251e76730de384b47544080a25c2ddd0cc91ed32ee630dd83d81983930cc88-4064fdeb0ba8.txt` |
| *Semantic Audio-Visual Navigation in Continuous Environments* | `paper_abstract:173e9cd1d12c5f4842882d48933dbe78204c8af162e2b1f2cc86d1b2e73fe621` | `storage/corpus/paper-text/cvpr2026-main-paper-173e9cd1d12c5f4842882d48933dbe78204c8af162e2b1f2cc86d1b2e73fe621-199b69e2d2e9.txt` |
| *SocialNav: Training Human-Inspired Foundation Model for Socially-Aware Embodied Navigation* | `paper_abstract:8feeaaf85874e6754798e4ae6e01d295b005054b8af90c1d764552dc89aa4711` | `storage/corpus/paper-text/cvpr2026-main-paper-8feeaaf85874e6754798e4ae6e01d295b005054b8af90c1d764552dc89aa4711-a5029426b2bf.txt` |
| *RobotSeg: A Model and Dataset for Segmenting Robots in Image and Video* | `paper_abstract:97c637c523ef2f6bf0c7b57944a6ac2b97d4b0d703638b589778aeb88e926ef4` | `storage/corpus/paper-text/cvpr2026-main-paper-97c637c523ef2f6bf0c7b57944a6ac2b97d4b0d703638b589778aeb88e926ef4-3a1d98ee3b90.txt` |
| *SPARK: Simple Post-training for Adapting pRetrained Knowledge to Robot Control* | `paper_abstract:thecvf.com_CVPR_2026_Workshop_ScaleBot_gfuAP7dVDT` | `storage/workshops/papers/thecvf-com_cvpr_2026_workshop_scalebot/text/cvpr2026-workshop-thecvf-com_cvpr_2026_workshop_scalebot-gfuAP7dVDT-84de8331474b.txt` |
| *PEFT Methods for Embodied VLM Agents: A Systematic Study and MoE-DoRA* | `paper_abstract:thecvf.com_CVPR_2026_Workshop_FMEA_GiosgGKVq5` | `storage/workshops/papers/thecvf-com_cvpr_2026_workshop_fmea/text/cvpr2026-workshop-thecvf-com_cvpr_2026_workshop_fmea-GiosgGKVq5-61afcf9c8fa9.txt` |

### Talks and transcript artifacts

- **“A Taxonomy and Architecture of Physical AI Models”** — `event_media_caption:7CkEQLIcaeg:segment:00020`; `storage/download-corpus/event-media/captions/7CkEQLIcaeg.en.vtt`.
- **“Embodied Intelligence with World Models”** — `event_media_caption:2rIZqw7v4qA:segment:00009`; `storage/download-corpus/event-media/captions/2rIZqw7v4qA.en.vtt`.
- **“A Modular Approach to Lifelike Humanoid Control”** — `event_media_caption:BCX-aStez6U:segment:00085`; `storage/download-corpus/event-media/captions/BCX-aStez6U.en.vtt`.
- **“Generalization in Embodied AI and Physical Robots”** — `event_media_caption:yt-organizer-channels-20260917-caption:Jmt6YCzY8ks:segment:00066`; `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/Jmt6YCzY8ks.json`.
- **“3D Spatial AI: From Egocentric Vision to Robotic Interaction”** — `event_media_caption:yt-organizer-channels-20260917-caption:vVrYXSLIqs0:segment:00093`; `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/vVrYXSLIqs0.json`.

### Research records and resources

- Research ID: `cvpr2026-live-production:04_embodied_agentic_robotic_intelligence:21ae7d83ff39`
- Query plan: `analysis/provenance/query_plans/04_embodied_agentic_robotic_intelligence.json`
- Topic reconciliation: `analysis/topic_reconciliations/04_embodied_agentic_robotic_intelligence.md`
- Paper summary: `analysis/exhaustive_summaries/04_embodied_agentic_robotic_intelligence__papers.md`
- Transcript summary: `analysis/exhaustive_summaries/04_embodied_agentic_robotic_intelligence__transcripts.md`
- Full-read topic extraction: `storage/extractions/cvpr2026-live-production/llm-full-read/by-topic/04_embodied_agentic_robotic_intelligence.json`
- Full-read receipt: `storage/workflow-runs/cvpr2026-live-production/14A-llm-full-read-extraction-receipt.json`
- PanoEnv code and dataset: <https://github.com/7zk1014/PanoEnv>
- *Robotic control via embodied chain-of-thought reasoning*: <https://openreview.net/forum?id=CoRL2024_EmbodiedCoT>
- *RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control*: <https://openreview.net/forum?id=CoRL2023_RT2>
- *3D Diffusion Policy: Generalizable Visuomotor Policy Learning via Simple 3D Representations*: <https://openreview.net/forum?id=RSS2024_3DDiffusion>
- *RoboPoint: A Vision-Language Model for Spatial Affordance Prediction in Robotics*: <https://openreview.net/forum?id=CoRL2024_Robopoint>

## Cross-References

- **Generative Models for Computer Vision** — related through the generalist-policy talk in the “4th Workshop on Generative Models for Computer Vision,” as well as world-model-based simulation and synthetic trajectory generation.
- **3D Reconstruction, Gaussian Splatting, and Spatial Intelligence** — related artifacts include Stream3D, UnrealSpace, OminiMAG-SLAM, SurfaceGS, GHOST, CoIn3D, and S²-MLLM.
- **Autonomous Driving and Dynamic Scene Modeling** — connected through the Wayve transcript segment, SurfaceGS, multi-camera perception, and action-conditioned world models.
- **Multimodal and Tactile Intelligence** — connected through AT-VLA, SaPaVe, audio-visual navigation, and the articulated-object interaction dataset discussed in the agents-in-interaction workshop.
- **Agent Safety, Adversarial Robustness, and GUI Agents** — related through FlowHijack and the reconciled benchmark analysis concerning planning-stage hazards and adversarial agent behavior.
- **Humanoid Control and Human–Object Interaction** — related through the Interactive Physical AI workshop, modular humanoid control, TeamHOI, and structural cross-embodiment policies.
- Relevant deep-dive documents:
- `analysis/deep_dive_topics/04_embodied_agentic_robotic_inte__dd01_how_are_generative_and__global.md`
- `analysis/deep_dive_topics/04_embodied_agentic_robotic_inte__dd02_how_is_data_scarcity_in__global.md`
- `analysis/deep_dive_topics/04_embodied_agentic_robotic_inte__dd03_what_architectures_are__global.md`
- `analysis/deep_dive_topics/04_embodied_agentic_robotic_inte__dd04_how_is_multimodal_conta__global.md`
- `analysis/deep_dive_topics/04_embodied_agentic_robotic_inte__dd05_what_new_benchmarks_and__global.md`

## Recommendations

1. **Organize follow-up reading by agent function, not by model brand.** Read SandboxVLM, S²-MLLM, and CoIn3D for geometry; Retrieval-VLA and MAGNet for memory; RoboScape-R and Motus for learned dynamics; SaPaVe and AT-VLA for multimodal control; and FLARE plus FlowHijack for reliability and security.

2. **Make architectural decoupling the deck’s central explanatory device.** A single diagram should show slow semantic reasoning, 3D scene state, external memory, world-model prediction, fast tactile control, and recovery arbitration. This captures more of the field than a generic VLA transformer diagram.

3. **Separate three different generalization claims in research and product reviews.**
- Task generalization: new instructions and compositions.
- Environment generalization: new scenes, viewpoints, and sensor configurations.
- Embodiment generalization: different kinematics and action spaces.

Evidence for one should not be presented as evidence for all three.

4. **Require evaluation under perturbation, not only nominal task completion.** Product-facing tests should vary camera layout, object pose, tactile availability, dynamics, instruction phrasing, and initial state. They should also include triggered or adversarial evaluation for flow-based policies.

5. **Treat retrieval and world-model components as assurance boundaries.** Log which experiences were retrieved, which imagined rollouts influenced an action, and when recovery was invoked. These interfaces provide better observability than an undifferentiated end-to-end policy.

6. **Adopt synthetic data as part of a data flywheel.** Use simulation and generated trajectories for coverage, human video for semantic diversity, and targeted real-robot collection for contact dynamics, calibration, and failure cases. Do not assume visual realism establishes physical validity.

7. **Prioritize recovery datasets.** Most robot datasets emphasize successful demonstrations. Collect failed approaches, partial grasps, slips, occlusions, resets, and post-failure corrections so that monitoring and recovery systems can be trained and evaluated directly.

8. **Report systems metrics alongside model metrics.** For deployable VLAs, include inference and control latency, tactile reaction time, reset frequency, intervention count, peak force or safety-limit violations, and performance under missing sensors.

## Questions For Further Investigation

- How much of the apparent benefit of 3D grounding survives when the agent is evaluated in closed loop rather than on static grounding or question-answering tasks?

- Can abstract geometric interfaces such as bounding boxes or sparse keypoints preserve the contact-relevant details needed for manipulation, or must they be paired with dense local geometry?

- Under what distribution shifts does Retrieval-VLA outperform parameter-efficient fine-tuning, and how should a system detect that no sufficiently relevant experience exists in memory?

- Does structural action tokenization generalize to genuinely unseen morphologies, or mainly between embodiments represented during training?

- What metrics can distinguish a visually plausible world-model rollout from one that is sufficiently accurate for policy selection and safety evaluation?

- How should endogenous rewards from a learned world model be calibrated or audited when the model’s transition beliefs are wrong?

- What is the correct arbitration mechanism between slow semantic planning and fast tactile or force control when their objectives conflict?

- Can FLARE-style retry and reset behavior be evaluated independently of the base policy so that failure detection, recovery selection, and resumed execution are not collapsed into one success score?

- How robust are active-perception policies when camera movement itself changes the scene, consumes task time, or introduces motion blur and calibration error?

- What defenses can detect a FlowHijack-style compromise without requiring knowledge of the trigger, especially when nominal task performance remains intact?

- Which benchmark suite can jointly test spatial reasoning, manipulation, navigation, embodiment transfer, multimodal sensing, and recovery under a consistent protocol?

- The supplied extracts do not include comparable latency, compute, data-volume, or real-robot evaluation tables for many methods. Full-paper verification is still needed before making deployment-cost or state-of-the-art claims.

- The reconciled analysis references additional systems—including DynBridge, PointWorld, InternData-A1, ForceVLA2, LCDrive, XL-VLA, and AGENTSAFE—but their primary paper records are not present in the selected source chunks. Their methods and reported metrics should be verified against the underlying papers before they are used as headline evidence.
