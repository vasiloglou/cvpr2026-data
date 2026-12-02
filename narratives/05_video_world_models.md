# Video Understanding, Generation, and World Models
Status: deep-narrative-v1

## Executive Summary

Video AI is moving beyond the assumption that understanding, generation, and prediction are separate problems. The conference evidence instead points toward a shared technical objective: learning representations that preserve entities, motion, geometry, causality, and action consequences over time. On the understanding side, this appears as latent world modeling and motion-aware representation learning in systems such as **InternVideo-Next**, **VideoWorld 2**, and **ReMoRa**. On the generation side, it appears as controllable 4D scene evolution in **VerseCrafter**, action-conditioned simulation in robotics and driving, and interactive game environments. The unifying idea is not simply to process or synthesize more frames, but to represent the evolving state that those frames reveal.

This shift is being forced by a mismatch between nominal video capability and genuine temporal competence. Conventional Video-LLMs typically consume a sparse, uniformly sampled subset of a video, which makes long-form inference computationally tractable but discards short events, ordering cues, and high-frequency motion. **FPS-Bench** reports that state-of-the-art models achieve only about 30% accuracy on tasks requiring an average of roughly 7 FPS. The topic reconciliation further reports failures on controlled temporal benchmarks such as **TimeLens** and **SpookyBench**, where models can lose the spatial shortcuts that support performance on conventional question answering. These results suggest that scaling image-language architectures with more sampled frames is not equivalent to learning temporal reasoning.

The emerging response is to make video perception selective and active. **VideoThinker**, **LongVT**, and **Active Video Perception** treat long-video reasoning as iterative evidence acquisition; **SpecTemp** delegates cheap temporal search to a smaller model and verification to a larger one; **AdaSpark**, **ReMoRa**, visual-memory systems, and token-reduction methods compress or route visual computation rather than applying it uniformly. The strongest interpretation is that long-video understanding is becoming an information-allocation problem: a capable model must decide what to inspect, at what temporal resolution, and whether the available evidence is sufficient.

Generation is undergoing a parallel redefinition. High visual quality remains necessary, but it is no longer sufficient for a system described as a world model. **VerseCrafter** introduces explicit 4D geometric control over camera and object motion; **VideoWorld 2** separates action dynamics from appearance; **GenieDrive** uses 4D occupancy to guide driving-video generation; and conference talks describe action-conditioned simulators for robotics, autonomous driving, and interactive games. These systems are judged increasingly by controllability, long-horizon stability, physical plausibility, and utility for planning or safety evaluation—not merely by photorealism. The central field-level implication is that “video model” is becoming an overloaded term: the decisive boundary is whether a model can maintain and update a coherent state under interventions, rather than whether it can generate convincing clips.

## Key Findings

- **Uniform frame sampling is becoming the wrong default for long video.** **VideoThinker**, **LongVT**, **Active Video Perception**, **SpecTemp**, and question-guided compression methods all replace fixed observation with query-dependent evidence seeking. The shared premise is that relevant events are sparse and cannot be reliably captured by uniform low-rate sampling.

- **Efficiency gains increasingly come from structured sparsity rather than simple frame dropping.** **AdaSpark** partitions video into 3D cubes and applies context-aware attention and feed-forward selection, with the reconciliation reporting a 57% FLOP reduction while preserving long-range dependencies. **ReMoRa** combines sparse keyframes with refined motion representations, while **Token Reduction via Local and Global Contexts Optimization** explicitly considers both intra-frame and cross-frame redundancy.

- **High-frequency temporal perception remains a major weakness.** **FPS-Bench** finds approximately 30% accuracy among state-of-the-art video-language models on high-frame-rate tasks requiring an average of about 7 FPS. The result challenges benchmark suites in which decisive evidence remains visible under aggressive temporal downsampling.

- **Current benchmarks can reward spatial recognition while masking failures in dynamics.** **BOP-ASK** targets object-interaction properties such as grasp pose and affordance rather than only coarse relations such as “left of.” **Flat-Pack Bench** uses furniture assembly to test evolving spatial state, and **MASS** targets motion-aware grounding for physics reasoning. Together, these artifacts move evaluation from scene description toward interaction and transformation.

- **Video representation learning is being reframed as latent world modeling.** **InternVideo-Next** uses an Encoder–Predictor–Decoder design in which the predictor acts as a latent world model, separating semantic prediction from pixel reconstruction. **VideoWorld 2** uses a dynamics-enhanced latent dynamics model to decouple action dynamics from appearance and learn transferable knowledge from unlabeled real-world video.

- **Generation is shifting from text-conditioned appearance synthesis to state- and action-conditioned simulation.** **VerseCrafter** represents a scene using a static background point cloud plus per-object 3D Gaussian trajectories, enabling control of camera and multi-object motion. **GenieDrive**, the Waymo world-model talk, and the robotics workshop evidence similarly emphasize controllable scenario generation for planning and safety.

- **Long-horizon drift is becoming a first-class architectural problem.** **Spectral World Models** uses Koopman operator decomposition to linearize nonlinear dynamics and claims linear rather than exponentially compounding long-horizon error. **Causal State Compression** supplies a bounded-drift analysis and introduces Causal Selective State Compression. **Addressable Memory for Closed-Loop Video World Models** and the causal-distillation talk address state retention and training–inference mismatch from complementary directions.

- **Visual realism and physical fidelity are not interchangeable.** The reconciled deep-dive evidence reports “sub-Earth gravity,” with estimated generated accelerations at 5–20% of real gravity in examined settings, alongside failures of momentum and collision behavior. This motivates physics-oriented evaluations such as **WorldLens**, **CrashTwin**, and **PAI-Bench**, although their exact protocols and reported figures require primary-paper verification.

- **World-model representations are beginning to leave the generative loop and enter products.** **LinkedOut** extracts world-knowledge-aware representations from Video-LLM layers for low-latency retrieval and ranking, avoiding language generation as an intermediate bottleneck. **SO-Bench** complements this deployment perspective by testing whether multimodal models can produce outputs that conform to predefined schemas.

## Detailed Analysis

### From Video Features to Latent State and Dynamics

Earlier video representation learning was often organized around classification, retrieval, or alignment with captions. The present source pack shows a more ambitious objective: learning a latent state that supports understanding, prediction, and eventually action. That change matters because video-text pretraining can capture what is visible and nameable without necessarily representing how objects persist, interact, or change. **InternVideo-Next** explicitly identifies noisy synthetic captions and incomplete semantic coverage as limitations of large-scale video-text pretraining. Its Encoder–Predictor–Decoder framework separates three roles: encoding observations, predicting latent targets, and decoding or adapting those representations to downstream tasks. The predictor is interpreted as a latent world model, allowing learning to focus on semantic and dynamic structure rather than forcing all knowledge through caption supervision or pixel reconstruction.

**VideoWorld 2** takes a complementary approach. Its dynamics-enhanced Latent Dynamics Model, or dLDM, is designed to decouple action dynamics from visual appearance. This is important for transfer: a representation that binds motion to the textures and backgrounds of a training environment may reconstruct video successfully but fail when deployed in a new scene. By learning compact latent codes for changes between frames, VideoWorld 2 aims to extract action-relevant knowledge from unlabeled real-world videos and apply it to robotics. Related matched works—**Latent action pretraining from videos**, **Moto**, **Co-evolving latent action world models**, and **Villa-X**—suggest that latent motion or action tokens are becoming a bridge between passive human video and embodied control.

The same representational shift appears in **Physical Object Understanding with a Physically Controllable World Model**. Rather than treating an image as an undifferentiated visual embedding, the work uses probabilistic autoregressive world modeling to infer distributional object states and support operations involving 3D object manipulation and physical relationships, including a Visual Jenga setting. **Dyn-O**, identified in the matching evidence, similarly emphasizes object-centric structure. These approaches reflect an increasingly important distinction: predicting plausible pixels is not the same as maintaining object identity, contact relationships, support, and uncertainty.

The limitation is that the term “world model” covers substantially different commitments. A latent predictor used for representation learning, a controllable video generator, and a probabilistic state estimator may all carry that label, even though only some are action-conditioned or suitable for closed-loop planning. The conference evidence therefore supports a more precise taxonomy. At minimum, systems should be distinguished by whether they model observations only, latent state transitions, explicit actions, stochastic outcomes, and counterfactual interventions. Without those distinctions, improvements in video pretraining can be mistaken for demonstrated competence in simulation or planning.

### Long-Video Understanding as Adaptive Evidence Acquisition

Long video exposes a basic scaling problem. Dense encoding preserves short events but causes visual-token sequences and attention costs to grow rapidly. Sparse encoding controls cost but can remove the exact evidence needed to answer a query. The dominant response in the source pack is not simply a larger context window. It is selective computation at several levels: frame selection, motion compression, token pruning, memory formation, and tool-mediated reinspection.

**ReMoRa** replaces redundant sequential RGB observations with sparse keyframes and a refined motion representation. Its design recognizes that appearance and change need not be encoded at identical density. Static content can be retained by occasional keyframes, while motion-specific features represent what happened between them. The reported scaling is linear with sequence length, but the more important conceptual contribution is the separation of visual persistence from temporal change. The paper titled **Scaling the Long Video Understanding of Multimodal Large Language Models via Visual Memory Mechanism** pursues a related strategy through memory, while **Question-guided Visual Compression with Memory Feedback for Long-Term Video Understanding** uses the question itself to determine what should be compressed and retained.

**AdaSpark** introduces adaptive sparsity inside the network. It partitions videos into spatiotemporal cubes and uses context-aware selection in attention and feed-forward computation. The reconciled report attributes a 57% FLOP reduction to this design while maintaining long-range dependency modeling. **Token Reduction via Local and Global Contexts Optimization** addresses a related deficiency in pruning systems: removing spatial redundancy within each frame is insufficient when nearby frames repeat the same content. **POINTS-Long** adds adaptive dual-mode visual reasoning, reflecting the broader move toward changing processing strategy according to context rather than imposing a single fixed token budget.

A more consequential shift is from compression to agency. **VideoThinker** trains a VideoLLM on synthetic tool-interaction trajectories, including temporal retrieval and zoom operations. Rather than answering from one static sample, the model can search for a relevant interval and inspect it at higher resolution. **Active Video Perception** similarly frames inference as iterative evidence seeking from video pixels. **LongVT** uses native tool calling and global-to-local temporal grounding, with the stated aim of reducing hallucination. These systems turn the model’s uncertainty and current hypothesis into a perception policy.

The talk **Thinking with Drafts: Speculative Temporal Reasoning for Efficient Long Video Understanding** presents **SpecTemp**, a dual-model design in which a smaller model proposes salient frames or temporal evidence and a larger model verifies the result. The reconciliation reports average use of approximately 14.5 frames and latency reductions of 14–23%, while also reporting accuracy improvements. This is analogous to speculative decoding at the perception level: inexpensive processing drafts an observation plan, and expensive processing is reserved for validation.

These methods share a vulnerability. Query-aware selection can become query-induced blindness: evidence that appears irrelevant early may prove necessary after later reasoning. A small proposal model can also impose a hard recall ceiling on the larger verifier. Memory systems may preserve summaries while discarding fine-grained ordering, and tool calls introduce sequential latency even when they reduce total visual computation. Evaluation should therefore report not only final answer accuracy and FLOPs, but evidence recall, tool-call count, wall-clock latency, sensitivity to paraphrased questions, and performance when the required temporal interval is extremely short.

### Temporal Blindness and the Redesign of Evaluation

The benchmark evidence challenges the assumption that strong video question-answering results imply robust temporal reasoning. Many common questions can be answered from a single representative frame, scene context, subtitles, or semantic priors. A model may therefore perform well while remaining insensitive to frame order, motion direction, duration, or brief transitions.

**FPS-Bench** directly tests this weakness by evaluating high-frame-rate understanding. The source reconciliation reports that its tasks require an average of about 7 FPS and that state-of-the-art models reach only approximately 30% accuracy. This is significant because typical Video-LLM pipelines are trained and evaluated on much more aggressively downsampled input. The benchmark is therefore measuring not merely model size or language reasoning, but whether the observation pipeline preserves fast temporal evidence in the first place.

The deep-dive reconciliation reports an even sharper diagnostic from **TimeLens** and **SpookyBench**: 0% model accuracy on selected purely temporal pattern-recognition tasks, compared with 98% for humans. That result should be interpreted within the scope of the controlled tasks rather than as a claim that Video-LLMs have no temporal capability. Its value is diagnostic. By suppressing static visual shortcuts, such benchmarks reveal whether a model actually tracks change and order. **HERBench**, with its MRFS metric, and **TimeBlind** minimal pairs are presented as additional attempts to isolate dependence on temporal evidence.

Other benchmarks broaden the definition of temporal understanding. **BOP-ASK** argues that evaluations of “left of” or “behind” can mask weaknesses in object interaction. It focuses instead on grasp configurations, affordances, and fine-grained relations needed for manipulation. **Flat-Pack Bench** uses furniture assembly, where the identity and configuration of parts evolve over time and where procedural order matters. **MASS** introduces motion-aware spatiotemporal grounding for physics reasoning, while **Minerva-Ego** incorporates spatiotemporal hints into egocentric reasoning and calls attention to the absence of intermediate-reasoning evaluation in many existing benchmarks. **Multi-speaker Attention Alignment for Multimodal Social Interaction** adds another temporal axis: tracking who is speaking, who is being addressed, gaze, and gesture across multiple participants.

Collectively, these benchmarks imply that video evaluation should be stratified by the temporal information required. At least four regimes are visible: low-frequency semantic change; high-frequency motion; long-horizon state and procedural tracking; and interaction or causality. A single aggregate score obscures which regime a model solves. Evaluation should also include counterfactual controls such as shuffled frames, reversed clips, temporally matched still images, and alternative sampling rates. If performance remains unchanged when time is disrupted, the task is not establishing temporal competence.

### From Text-to-Video to Controllable 4D Worlds

The generation papers show a movement away from unconstrained clip synthesis and toward explicit control of an evolving scene. **VerseCrafter** is a representative example. Its 4D Geometric Control representation combines a static background point cloud with per-object 3D Gaussian trajectories. This construction separates background geometry, camera motion, and individual object motion, enabling control that is difficult to obtain from text prompts alone. The model’s target is not only appearance realism but consistency under simultaneous camera and multi-object movement.

This explicit geometric representation addresses a recurrent problem in video generation: visually acceptable frames can still disagree about object shape, depth, identity, or occlusion. By anchoring generation in 3D structure and object trajectories, VerseCrafter reduces the degrees of freedom left to an implicit video prior. The related talk **From 2D to 4D Visual Language Models** presents a similar representational intuition for understanding: lift image and video features into 3D using predicted depth and positional encodings, then use the resulting structure for grounding and question answering. In both understanding and generation, geometry acts as a compression and consistency mechanism.

Action conditioning adds another requirement. **VideoWorld 2** learns latent action dynamics from real-world video, while the talk **Embodied Intelligence with World Models** discusses world models conditioned on robot actions to simulate policy executions and evaluate safety. The **Genie 3 as a First Step to Open-Ended World Generation** session frames the broader transition as one from generating video to simulating environment dynamics conditional on agent behavior. **Interactive Game World Models** describes a related control problem: player actions must affect the world while non-player characters retain autonomous behavior. Decoupling those control channels is essential if an environment is to remain interactive rather than merely replaying a conditioned animation.

Autonomous driving provides an especially concrete deployment target. **GenieDrive: Towards Physics-Aware Driving World Model with 4D Occupancy Guided Video Generation** uses 4D occupancy as structural guidance. The Waymo world-model talk describes controllable generation of varied driving scenarios, including novel weather and sensor artifacts, for planning and safety tests. These uses make clear why conventional generative metrics are insufficient: a driving world model must preserve road geometry, actor trajectories, visibility conditions, and the consequences of ego actions.

The field-level change is thus from text-to-video toward action-to-world. However, action conditioning alone does not prove that a model has learned causal dynamics. A generator can correlate an action token with a stereotyped visual change without responding correctly under unusual states, combinations of actions, or long rollouts. Strong evaluation needs intervention coverage, state-recovery tests, branching consistency, and closed-loop policy behavior—not just prompt adherence or short-horizon visual similarity.

### Physical Plausibility and the Long-Horizon Drift Problem

Physical plausibility is emerging as the main fault line between attractive video generation and useful world simulation. The reconciled deep dives describe “sub-Earth gravity,” with generated falling objects displaying only 5–20% of real gravitational acceleration in examined cases, as well as violations of momentum and collision behavior. These observations reinforce a general warning: photorealistic texture, lighting, and motion smoothness can coexist with incorrect dynamics.

The proposed solutions fall into three categories. One integrates physical constraints during training, as represented in the reconciliation by approaches such as **PHANTOM** and **PhysVid**. A second applies inference-time alignment or external simulation, represented by **WMReward** and **MoReGen**. A third changes the latent dynamics architecture so that errors are less likely to compound.

**Spectral World Models: Provably Consistent Long-Horizon Video Generation via Koopman Operator Decomposition** belongs to the third category. It uses Koopman operator theory to map nonlinear dynamics into a representation with linear evolution. The claimed advantage is that long-horizon prediction error grows linearly rather than exponentially. This is a meaningful target because autoregressive video generators repeatedly condition on their own imperfect outputs; small deviations can therefore alter later inputs and produce rapid drift. The supplied reconciliation supports the linear-drift claim but explicitly does not support a separate “2000× FLOP reduction” attributed elsewhere to Delta World, so that number should not be used.

**Causal State Compression for Long-Horizon Video World Models** provides a related bounded-drift perspective. Its analysis characterizes drift as \(O(LT\epsilon)\) and introduces Causal Selective State Compression to preserve information needed for future prediction without retaining the full history. **Addressable Memory for Closed-Loop Video World Models** modifies the inference-time key–value cache through LoopMem, while the talk **Causal Distillation for Interactive Video World Models** addresses the mismatch between training and causal rollout through block-wise causal attention and diffusion-forcing ideas. These techniques operate at different layers, but all recognize that closed-loop generation has a distribution-shift problem: the model must remain competent in states produced by its own errors.

Physical correctness and drift should not be collapsed into one metric. A model can be temporally stable but stably wrong about gravity; conversely, a physically informed one-step predictor can drift in appearance or identity over a long rollout. Evaluation consequently needs separate measures for geometric consistency, object persistence, action responsiveness, conservation behavior, stochastic calibration, and recovery after perturbed states. Benchmarks named in the reconciliation—**WorldLens**, **CrashTwin**, and **PAI-Bench**—signal this direction, but their exact scoring procedures and reliance on human or LLM judges require closer primary-source review.

### From Research Models to Operational Video Systems

The practical significance of these developments is visible in work that treats video models as components rather than endpoints. **LinkedOut** extracts world-knowledge-aware representations from internal Video-LLM layers for recommendation retrieval and ranking. This bypasses free-form language generation, which is too slow and unstable for many large-scale ranking systems. The work suggests that the most valuable output of a Video-LLM may sometimes be an embedding enriched by latent world knowledge rather than a textual answer.

**SO-Bench** exposes a different deployment constraint. Agentic systems often require outputs that are not only semantically correct but valid under a predefined schema. A model that identifies the right event but emits malformed JSON or inconsistent fields may be unusable in a production pipeline. Structural-output evaluation therefore belongs alongside temporal and semantic evaluation, particularly as Video-LLMs gain tool access.

Adaptation is another operational requirement. **Condensed Test-Time Adaptation of VLMs for Action Recognition** addresses generalization at inference time, while memory and sparse-computation methods address cost. **Molmo2** contributes open weights and data for video understanding, grounding, and tracking, which is relevant because reproducible grounding behavior is central to systems that must identify when and where evidence occurs. The cumulative implication is that model quality will increasingly be judged at the system level: perception policy, grounding, output contract, latency, uncertainty, and adaptation all affect whether nominal understanding becomes reliable behavior.

## Slide Brief

1. **Video AI’s New Center: State, Not Frames**
- Understanding, generation, and planning are converging around latent state and dynamics.
- Anchor examples: **InternVideo-Next**, **VideoWorld 2**, **Physical Object Understanding**.
- Message: a convincing clip is not yet a world model.

2. **Long Video Becomes an Active-Perception Problem**
- Uniform sampling gives way to retrieval, zoom, memory, and adaptive sparsity.
- Anchor examples: **VideoThinker**, **LongVT**, **SpecTemp**, **AdaSpark**.
- Metrics to feature with attribution: 57% FLOP reduction for AdaSpark; 14–23% latency reduction and approximately 14.5 frames for SpecTemp in the reconciliation.

3. **The Temporal-Blindness Reality Check**
- **FPS-Bench**: approximately 30% accuracy on tasks requiring about 7 FPS.
- Controlled temporal benchmarks reveal dependence on spatial shortcuts.
- Visual: contrast “many frames available” with “decisive event actually observed.”

4. **From Text-to-Video to Action-to-World**
- **VerseCrafter**: background geometry plus per-object 3D Gaussian trajectories.
- Robotics, driving, and games add action conditioning and closed-loop requirements.
- Message: controllability and state consistency are replacing aesthetics as the differentiator.

5. **World Models Need Physics and Drift Tests**
- Visual realism does not guarantee correct gravity, collision behavior, or momentum.
- **Spectral World Models**, CSSC, LoopMem, and causal distillation attack long-horizon failure.
- Deck caution: omit the unsupported Delta World “2000× FLOP” claim.

## References And Sources

### Primary papers and artifacts

- **VideoWorld 2: Learning Transferable Knowledge from Real-world Videos**
Extraction ID: `paper:b2d6383690eccd3b51ee3290aab10254df0ed4b50ecb006def3d3c5da81025aa`
Local artifact: `storage/download-corpus/artifacts/paper_pdf/b2d6383690eccd3b51ee3290aab10254df0ed4b50ecb006def3d3c5da81025aa.pdf`
Project resource: `https://VideoWorld2.github.io/`

- **VerseCrafter: Dynamic Realistic Video World Model with 4D Geometric Control**
Extraction ID: `paper:beb4d2e1ae34a51c6905eb7ff1def0e1c4520facbc576b5bcb680030c50bec45`
Local artifact: `storage/download-corpus/artifacts/paper_pdf/beb4d2e1ae34a51c6905eb7ff1def0e1c4520facbc576b5bcb680030c50bec45.pdf`
Project resource: `https://sixiaozheng.github.io/VerseCrafter_page/`

- **InternVideo-Next: Towards World-Understanding Video Models**
Extraction ID: `paper:c557b78219a9410fcc2a333d8e561f643dd58e1dc3fccba8bcc560089022f377`
Local artifact: `storage/download-corpus/artifacts/paper_pdf/c557b78219a9410fcc2a333d8e561f643dd58e1dc3fccba8bcc560089022f377.pdf`

- **ReMoRa: Multimodal Large Language Model based on Refined Motion Representation for Long-Video Understanding**
Extraction ID: `paper:04f1df17c01e2752994170157676f09324e6c204af6d1aa85ee63cd6dfd4984d`
Local artifact: `storage/download-corpus/artifacts/paper_pdf/04f1df17c01e2752994170157676f09324e6c204af6d1aa85ee63cd6dfd4984d.pdf`

- **AdaSpark: Adaptive Sparsity for Efficient Long-Video Understanding**
Extraction ID: `paper:4ae87514a3d8e950b230bf95970844683fe68683804a8514b1978926a2077bc4`
Local artifact: `storage/download-corpus/artifacts/paper_pdf/4ae87514a3d8e950b230bf95970844683fe68683804a8514b1978926a2077bc4.pdf`

- **FPS-Bench: A Benchmark for High Frame-Rate Video Understanding**
Extraction ID: `paper:212f291c4e238d4fbe0bbdf4048d5d5a13a6484101506b9a9806d3e803d368ae`
Local artifact: `storage/download-corpus/artifacts/paper_pdf/212f291c4e238d4fbe0bbdf4048d5d5a13a6484101506b9a9806d3e803d368ae.pdf`

- **Physical Object Understanding with a Physically Controllable World Model**
Extraction ID: `paper:4dc41d6b1f82b5f9891105a03383c5d815a9321adf04485afcdb152bd84193bf`
Local artifact: `storage/download-corpus/artifacts/paper_pdf/4dc41d6b1f82b5f9891105a03383c5d815a9321adf04485afcdb152bd84193bf.pdf`

- **VideoThinker: Building Agentic VideoLLMs with LLM-Guided Tool Reasoning**
Extraction ID: `proceedings_paper:cvf_findings:cvf_7f3b978f999be1bbf195`
Local artifact: `storage/papers/proceedings/cvf_findings/cvf_7f3b978f999be1bbf195.pdf`

- **BOP-ASK: Object-Interaction Reasoning for Vision-Language Models**
Extraction ID: `paper:588e9b52cba72e9e4dd4972c67c7cac48c613b3f8e6d4c64b2fa95a82680923a`
Local artifact: `storage/download-corpus/artifacts/paper_pdf/588e9b52cba72e9e4dd4972c67c7cac48c613b3f8e6d4c64b2fa95a82680923a.pdf`

- **Flat-Pack Bench: Evaluating Spatio-Temporal Understanding in Large Vision-Language Models through Furniture Assembly**
Extraction ID: `paper:be2a75ae11076a3e8445806fa7e3f2887d0b6f7ae43163221103ad2d28d56c52`
Local artifact: `storage/download-corpus/artifacts/paper_pdf/be2a75ae11076a3e8445806fa7e3f2887d0b6f7ae43163221103ad2d28d56c52.pdf`
Project resource shown in source: `flat-pack-bench.github.io`

- **MASS: Motion-Aware Spatial-temporal Grounding for Physics Reasoning and Comprehension in Vision-Language Models**
Extraction ID: `proceedings_paper:cvf_findings:cvf_9186bc483ec9bb923e24`
Local artifact: `storage/papers/proceedings/cvf_findings/cvf_9186bc483ec9bb923e24.pdf`

- **LinkedOut: Linking World Knowledge Representation Out of Video LLM for Next-Generation Video Recommendation**
Extraction ID: `proceedings_paper:cvf_findings:cvf_3219494a34bd1aee7d39`
Local artifact: `storage/papers/proceedings/cvf_findings/cvf_3219494a34bd1aee7d39.pdf`
Resource: `https://openreview.net/forum?id=cvf_3219494a34bd1aee7d39`

- **SO-Bench: A Structural Output Evaluation of Multimodal LLM**
Extraction ID: `paper:0f0d012c7a24f475eed395fab49d35dd2627be094e73ae842855d4a9b894c76b`
Local artifact: `storage/download-corpus/artifacts/paper_pdf/0f0d012c7a24f475eed395fab49d35dd2627be094e73ae842855d4a9b894c76b.pdf`

- **Question-guided Visual Compression with Memory Feedback for Long-Term Video Understanding**
Extraction ID: `paper_abstract:070837ea925bd59ef8b60ed218472d7b736983458f590d39601252457987ce85`
Local text: `storage/corpus/paper-text/cvpr2026-main-paper-070837ea925bd59ef8b60ed218472d7b736983458f590d39601252457987ce85-e696e7157968.txt`

- **Spectral World Models: Provably Consistent Long-Horizon Video Generation via Koopman Operator Decomposition**
Extraction ID: `paper_abstract:thecvf.com_CVPR_2026_Workshop_VideoWorldModel_Non-Proceedings_Track_c7UEXxYkLp`
Local text: `storage/workshops/papers/thecvf-com_cvpr_2026_workshop_videoworldmodel_non-proceedings_track/text/cvpr2026-workshop-thecvf-com_cvpr_2026_workshop_videoworldmodel_non-proceedings_track-c7UEXxYkLp-2ea35209e3b6.txt`

- **Causal State Compression for Long-Horizon Video World Models: A Bounded-Drift Theory and Efficient Architecture**
Extraction ID: `paper_abstract:thecvf.com_CVPR_2026_Workshop_VideoWorldModel_Non-Proceedings_Track_E84PFjlIyy`
Local text: `storage/workshops/papers/thecvf-com_cvpr_2026_workshop_videoworldmodel_non-proceedings_track/text/cvpr2026-workshop-thecvf-com_cvpr_2026_workshop_videoworldmodel_non-proceedings_track-E84PFjlIyy-94367098a6b0.txt`

- **GenieDrive: Towards Physics-Aware Driving World Model with 4D Occupancy Guided Video Generation**
Paper ID: `paper:2daa939d21bcf595b0513bce59ca4cddaf7f7a8812b897112125a3c1a2edd523`
Local text: `storage/corpus/paper-text/cvpr2026-main-paper-2daa939d21bcf595b0513bce59ca4cddaf7f7a8812b897112125a3c1a2edd523-42f77ab908d1.txt`

- **Molmo2: Open Weights and Data for Vision-Language Models with Video Understanding and Grounding**
Paper ID: `paper:1971b6354bb23ddb77adf24d1878797d838fe233480f4c18ff02fbc7e859acc1`
Local text: `storage/corpus/paper-text/cvpr2026-main-paper-1971b6354bb23ddb77adf24d1878797d838fe233480f4c18ff02fbc7e859acc1-a6f6d939b797.txt`

### Talks and transcript evidence

- **Thinking with Drafts: Speculative Temporal Reasoning for Efficient Long Video Understanding**
Unit ID: `event_media_caption:7NpMzIb3nIc:segment:00017`
Local caption: `storage/download-corpus/event-media/captions/7NpMzIb3nIc.en.vtt`
Segment: 2264.0–2444.0 seconds.

- **Embodied Intelligence with World Models**
Unit ID: `event_media_caption:2rIZqw7v4qA:segment:00009`
Local caption: `storage/download-corpus/event-media/captions/2rIZqw7v4qA.en.vtt`
Workshop: *From Lab Demos to Daily Tasks: Embodied Intelligence in the Wild*.

- **Genie 3 as a First Step to Open-Ended World Generation**
Unit ID: `event_media_caption:yt-organizer-channels-20260917-caption:sRvevEA-o28:segment:00090`
Local transcript: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/sRvevEA-o28.json`

- **Interactive Game World Models**
Unit ID: `event_media_caption:yt-organizer-channels-20260917-caption:s0MBIpWaxUs:segment:00073`
Local transcript: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/s0MBIpWaxUs.json`

- **Causal Distillation for Interactive Video World Models**
Unit ID: `event_media_caption:yt-organizer-channels-20260917-caption:wvwUlcrLrTk:segment:00059`
Local transcript: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/wvwUlcrLrTk.json`

- **From 2D to 4D Visual Language Models**
Unit ID: `event_media_caption:yt-organizer-channels-20260917-caption:Veih2QnfK4Y:segment:00015`
Local transcript: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/Veih2QnfK4Y.json`

### Research and synthesis records

- Research ID: `cvpr2026-live-production:05_video_world_models:421d852f8460`
- Query plan: `analysis/provenance/query_plans/05_video_world_models.json`
- Topic reconciliation: `analysis/topic_reconciliations/05_video_world_models.md`
- Topic reconciliation JSON: `analysis/topic_reconciliations/05_video_world_models.json`
- Paper summary: `analysis/exhaustive_summaries/05_video_world_models__papers.md`
- Transcript summary: `analysis/exhaustive_summaries/05_video_world_models__transcripts.md`
- Topic full-read record: `storage/extractions/cvpr2026-live-production/llm-full-read/by-topic/05_video_world_models.json`
- Full-read receipt: `storage/workflow-runs/cvpr2026-live-production/14A-llm-full-read-extraction-receipt.json`
- Paper-matching research: `<redacted:home_path>/github-repos/neurips-foundation-conf-pipeline-cvpr2026/conferences/cvpr2026/storage/paper-matching/cvpr2026-live-production/05_video_world_models/paper_gpt_researcher_findings.md`

## Cross-References

- **Embodied intelligence and robot learning:** action-conditioned world models, latent action representations, policy simulation, and safety evaluation.
- **Efficient multimodal models:** adaptive sparsity, token compression, visual memory, frame selection, and speculative temporal reasoning.
- **3D/4D vision and scene representation:** depth lifting, point clouds, 3D Gaussian trajectories, occupancy, geometric grounding, and object persistence.
- **Multimodal agents and tool use:** VideoThinker, LongVT, Active Video Perception, structured outputs, and evidence-seeking inference.
- **Autonomous driving and simulation:** GenieDrive and the Waymo world-model evidence.
- **Physical reasoning and object interaction:** Physical Object Understanding, BOP-ASK, MASS, Flat-Pack Bench, WorldLens, CrashTwin, and PAI-Bench.
- **Interactive media and game generation:** Genie 3, GameCraft-2, Interactive Game World Models, and causal generation.

Related deep-dive analysis documents include:

- `analysis/deep_dive_topics/05_video_world_models__dd01_how_is_video_generation_being_re_a__global.md`
- `analysis/deep_dive_topics/05_video_world_models__dd02_how_can_physical_plausibility_grav__global.md`
- `analysis/deep_dive_topics/05_video_world_models__dd03_what_evidence_reveals_temporal_bli__global.md`
- `analysis/deep_dive_topics/05_video_world_models__dd04_how_are_agentic_rl_driven_and_spec__global.md`
- `analysis/deep_dive_topics/05_video_world_models__dd05_what_architectural_approaches_koop__global.md`

Corresponding heuristic versions are present under the same directory with the `__heuristic.md` suffix.

## Recommendations

1. **Organize follow-up reading around capabilities, not model labels.** Compare systems separately on temporal observation, state representation, action conditioning, closed-loop rollout, and physical validity. Avoid treating every latent video predictor as equivalent to a planning-ready world model.

2. **Lead the conference deck with the shift from passive sampling to active perception.** VideoThinker, LongVT, SpecTemp, ReMoRa, and AdaSpark form a coherent narrative and connect architectural innovation directly to the long-video bottleneck.

3. **Use temporal-blindness results as diagnostics, with scope caveats.** Feature FPS-Bench prominently. Present the reported TimeLens and SpookyBench results as controlled stress tests rather than universal measures of video intelligence, pending primary-source verification.

4. **Separate generation quality into at least four axes:** visual fidelity, geometric consistency, physical plausibility, and action responsiveness. Product evaluations based only on preference judgments or conventional generative metrics will miss failures that matter in simulation.

5. **For world-model product work, prioritize intervention tests.** Evaluate the same initial state under different actions, repeated actions, conflicting controls, and recovery from perturbed states. Closed-loop utility should be measured through downstream planning or safety behavior.

6. **Benchmark evidence-selection systems for recall, not only efficiency.** Report whether the selected frames contain the decisive event, how performance changes with event duration, and whether a larger verifier can recover from mistakes made by the sampler.

7. **Treat geometry and occupancy as strategic inductive biases.** VerseCrafter and GenieDrive indicate that explicit 3D/4D structure can improve control and consistency. Teams working in robotics, driving, or scene editing should compare such representations against purely implicit video tokens.

8. **Retain human validation for safety- and physics-critical judgments.** LLM-based judges can scale evaluation but may reproduce linguistic or perceptual biases. Use them for triage, not as the sole arbiter of collision safety, physical correctness, or behavioral realism.

9. **Do not repeat unsupported efficiency claims.** In particular, omit the “2000× FLOP reduction” attributed to Delta World unless a primary source is located and verified.

## Questions For Further Investigation

- How much of the reported progress on long-video benchmarks comes from better evidence acquisition versus improvements in the underlying temporal representation?

- Do agentic video systems remain effective when the question is underspecified, changes during inference, or requires integrating many individually unremarkable events?

- What is the proposal-recall ceiling in speculative systems such as SpecTemp? Can the larger verifier request additional evidence after rejecting the initial draft?

- How robust are sparse and memory-based systems to very brief events, repeated visually similar actions, and questions about exact ordering or duration?

- Do the latent dynamics learned by VideoWorld 2 transfer across morphology, embodiment, viewpoint, and action spaces, or primarily across visual environments?

- How should the field distinguish a predictive representation from a controllable simulator and a planning-grade world model? A standardized capability taxonomy remains absent from the supplied evidence.

- Do Koopman-based and causal-compression methods preserve semantic state and object identity as effectively as they control numerical drift over long horizons?

- How do explicit geometric systems behave when depth estimates, object decomposition, or camera calibration are wrong? Their structural advantages may introduce brittle upstream dependencies.

- Are “sub-Earth gravity” and related physics failures consistent across model families and scene types? The 5–20% figure should be checked against primary benchmark protocols, sample sizes, and measurement procedures.

- How well do LLM judges correlate with human judgments on WorldLens-style physical and behavioral criteria, especially for subtle collision, support, and conservation failures?

- Can driving and robotics world models improve downstream policy safety under genuinely novel conditions, or do they mainly produce plausible variations of the training distribution?

- Primary-source records are still needed in this pack for the exact protocols and headline metrics associated with TimeLens, SpookyBench, HERBench, WorldLens, CrashTwin, PAI-Bench, PHANTOM, PhysVid, WMReward, MoReGen, and BAgger.
