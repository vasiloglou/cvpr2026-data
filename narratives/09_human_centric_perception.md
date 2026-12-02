# Human-Centric Perception: Motion, Avatars, Behavior, and Inclusion
Status: deep-narrative-v1

## Executive Summary

Human-centric perception is shifting from recognizing visible people and actions toward modeling humans as temporally evolving, physically constrained, socially situated agents. Across motion generation, avatar reconstruction, multimodal understanding, and embodied control, the central problem is no longer simply whether a model can identify a pose or produce a plausible frame. The harder requirement is consistency: across time, viewpoints, modalities, body structure, physical contact, social context, and the needs of the people represented. The source set shows substantial progress on each component, but it also reveals that visually convincing output can conceal serious failures in temporal reasoning, biomechanics, cross-view integration, and inclusion.

Motion research illustrates this transition most clearly. Models such as **MotionMaster**, **Superman**, and **LaMoGen** move beyond closed-set action synthesis by using multimodal foundation models, joint visual–skeleton representations, or symbolic motion descriptions. **InterPhys** and spatial-aware vision-language-action pretraining add scene geometry, forces, contacts, or visual–physical alignment. These methods expand semantic control and improve the prospects for reusable motion intelligence. Yet the conference-wide synthesis identifies an “MPJPE–Angle Paradox”: low joint-position error does not necessarily imply valid joint angles, stable contact, or biomechanically credible movement. Foot skating, interpenetration, and implausible force transfer remain possible even when conventional pose metrics look favorable.

Avatar work is converging on hybrid systems. Parametric bodies such as SMPL and SMPL-X provide topology and articulation priors, while 3D Gaussian representations and diffusion models provide appearance fidelity, flexible rendering, and increasingly interactive animation. **Motion-Aware Animatable Gaussian Avatars Deblurring** addresses a practical capture failure—motion blur—through a physics-based blur model; **Fresco**, **FlexAvatar**, and **StreamAvatar** target fine detail, partial supervision, and real-time interaction. The trade-off is structural: unconstrained neural or Gaussian appearance models can look realistic without guaranteeing coherent geometry, while parametric models can enforce body structure but inherit data-distribution biases and may suppress clothing, anatomy, and motion outside their training support.

The most important diagnostic result comes from human-centric foundation-model evaluation. **HumanVBench**, **CVBench**, **Time Blindness**, **MovieRecapsQA**, and **CrossHOI-Bench** collectively show that broad multimodal competence does not amount to reliable human understanding. The source reconciliation reports a striking headline result for **SpookyBench**: state-of-the-art video-language models reach 0% on its purely temporal patterns while humans exceed 98%. **CVBench** identifies a complementary “single-view bias,” in which models fail to reconcile conflicting or complementary camera evidence. Inclusion and privacy expose a parallel systems problem: sign-language research is technically advancing through temporal architectures, diffusion, cross-lingual keypoint representations, and non-RGB sensing, but the agenda and metrics are not yet consistently aligned with Deaf communities. Human-centric perception will therefore advance not through scale alone, but through redesigned evaluation, physical grounding, community-centered task definitions, and privacy-by-design sensing.

## Key Findings

- **Current multimodal models remain weak at genuinely temporal perception.** **Time Blindness: Why Video-Language Models Can’t See What Humans Can?** introduces **SpookyBench**, which removes or obscures spatial cues to isolate temporal patterns. The topic reconciliation records 0% model accuracy versus more than 98% human accuracy as the benchmark’s headline result, indicating that apparent video competence may depend heavily on frame-level appearance.

- **Multi-camera input does not automatically produce multi-view reasoning.** **Beyond Single-View Sufficiency: CVBench for Cross-View Human Understanding** tests the integration of complementary and occluded evidence from human-centric multi-camera video. Its central diagnosis is “single-view bias”: models may select a confident interpretation from one view rather than reconcile evidence across views.

- **Human-centric video failures span perception, affect, identity, and synchronization.** **HumanVBench: Probing Human-Centric Video Understanding in MLLMs with Automatically Synthesized Benchmarks** is designed to probe fine-grained human understanding at scale. The source synthesis reports weaknesses in subtle affective states, person recognition, and multimodal synchronization, suggesting that the problem is not reducible to action classification.

- **Open-ended reasoning is often bottlenecked by visual evidence extraction.** **MovieRecapsQA** requires integrating recap-video frames with aligned subtitles across narrative context. Its field-level conclusion, as represented in the source pack, is that visual perception rather than downstream reasoning is frequently the limiting stage.

- **Motion generation is becoming more compositional and interpretable.** **MotionMaster** uses pretrained multimodal large language models for generalizable text-driven generation and editing; **Superman** unifies skeleton and visual streams through a vision-guided motion tokenizer; and **LaMoGen** introduces the symbolic **LabanLite** representation for LLM-guided motion inference. Together they replace opaque text-to-motion retrieval with semantically structured motion modeling.

- **Physical validity is not guaranteed by conventional pose accuracy.** The reconciled deep dives identify an “MPJPE–Angle Paradox”: low mean per-joint position error can coexist with incorrect joint angles and biomechanically implausible movement. **InterPhys** responds at the generative level by modeling forces and contacts in dynamic scenes, but standardized evaluation of contact, balance, torque, and anatomical feasibility remains incomplete.

- **Avatar systems are hybridizing around parametric structure and neural appearance.** **Motion-Aware Animatable Gaussian Avatars Deblurring** uses a physics-based blur formulation to reconstruct sharp animatable Gaussian avatars from imperfect capture. **Fresco**, **FlexAvatar**, and **StreamAvatar** extend the trend toward fine-grained, partially supervised, and interactive avatars. The unresolved tension is photorealism versus structural control.

- **Behavior understanding increasingly depends on latent social cues.** **Spot The Ball** evaluates inference of an unobserved scene property from gaze, pose, and orientation. **GazeVLM**, gaze-estimation work, and the talk **Modeling in an Ego-Centric World** similarly treat gaze not as an isolated landmark-estimation task but as a precursor to action and social intention.

- **Specialized human–object models and general-purpose VLMs remain complementary.** **CrossHOI-Bench** provides a unified evaluation setting for vision-language and HOI-specific methods. Its framing suggests that language models contribute semantic breadth while specialized detectors retain advantages in localization and structured interaction prediction.

- **Inclusive perception requires task governance as well as architecture.** The source pack covers continuous Arabic Sign Language Recognition through **TEMPO**, hand-pose sequence recognition with dual-level positional encoding, diffusion-based sign generation, and cross-lingual few-shot recognition from static hand keypoints. A deep-dive synthesis reports that 86% of sign-language AI papers focus on translation, but this percentage and its community-study provenance should be checked against the primary workshop source before external publication.

- **Privacy is moving from post-hoc masking toward sensing and data generation designed for privacy.** Event cameras, mmWave, and LiDAR-derived supervision reduce dependence on identifiable RGB appearance, while **Reinforcement-Guided Synthetic Data Generation for Privacy-Sensitive Identity Recognition** explores synthetic training data. These approaches reduce some exposure risks but do not remove the need to audit re-identification, motion signatures, gait, and other biometric leakage.

## Detailed Analysis

### 1. Human-Centric Benchmarks Are Exposing Architectural, Not Merely Scale, Failures

The benchmark cluster in this topic is unusually coherent. Rather than introducing one more broad video question-answering score, it decomposes human understanding into temporal, cross-view, multimodal, social, and interaction-specific capabilities. This matters because aggregate video benchmarks can reward shortcuts: object appearance may predict the action; one camera may contain enough information for most examples; subtitles may answer questions without visual grounding; or temporal order may be inferred from static scene state.

**Time Blindness** attacks one of these shortcuts directly. Its **SpookyBench** benchmark obscures spatial information so that success depends on recognizing purely temporal structure. The reported model–human gap is therefore more diagnostic than a conventional aggregate accuracy difference. If models collapse when appearance cues are removed, then video tokenization and attention are not necessarily learning event dynamics; they may instead be pooling recognizable frames. This interpretation is consistent with architectures that sample sparse frames, compress long sequences aggressively, or treat temporal position as weak metadata around a dominant image encoder.

**CVBench** exposes an analogous problem in space. Human social environments are naturally multi-view: people and objects occlude one another; one camera reveals the hand while another reveals the gaze target; an interaction may only be unambiguous after matching identities across cameras. CVBench pools multi-camera human-centric video and asks models to synthesize complementary evidence. Its diagnosis of single-view bias indicates that supplying multiple views is insufficient. The model must represent view correspondence, uncertainty, identity continuity, and evidential conflict. A system that separately captions each view and chooses the most confident answer has multi-view input but not multi-view perception.

**HumanVBench** broadens the audit to human-centric video capabilities, including fine-grained affect, recognition, and audiovisual synchronization. Its use of automatically synthesized benchmarks is strategically important because manual annotation is expensive and limits coverage. Automatic synthesis can generate a larger and more systematic capability matrix, but it introduces its own validity questions: generated questions may contain artifacts, and synthetic balancing may not reproduce the ambiguity of real interpersonal behavior. Its value is therefore strongest as a stress-test generator, with high-impact failure categories subsequently validated on curated human data.

**MovieRecapsQA** and **CrossHOI-Bench** help locate failure within the system. MovieRecapsQA combines recap frames and aligned subtitles in open-ended questions that may require evidence distributed across a narrative. The source synthesis concludes that extracting the relevant visual facts is often a larger bottleneck than reasoning over already-correct facts. CrossHOI-Bench, meanwhile, compares general vision-language systems with task-specific human–object interaction methods under a unified evaluation. The implication is not that specialist models are obsolete, but that semantic abstraction and spatially grounded detection solve different parts of the problem.

The field-level conclusion is that “human-centric understanding” should no longer be represented by a single leaderboard. A credible evaluation suite needs controlled slices for temporal order, duration, synchronization, cross-view fusion, hand and body articulation, social inference, occlusion, and interaction localization. It should also test whether a model can abstain when the evidence is genuinely ambiguous. The common failure across these benchmarks is premature semantic closure: models generate a plausible story before they have integrated the relevant perceptual evidence.

### 2. Motion Intelligence Is Expanding from Sequences to Semantics, Composition, and Physics

Motion generation is moving away from treating a human trajectory as a monolithic sequence conditioned by a short caption. **MotionMaster** uses pretrained multimodal large language models to provide more generalizable text-driven generation and editing. The important architectural idea is to reuse broad action semantics rather than learn every text–motion pairing from scratch. This creates a route to zero-shot composition and richer editing, but it also transfers foundation-model ambiguity into motion: semantically related instructions may still differ in timing, effort, handedness, or contact.

**Superman: Unifying Skeleton and Vision for Human Motion Perception and Generation** addresses another fragmentation. Skeletons are efficient and structurally meaningful, while RGB video contains appearance and contextual cues absent from joint coordinates. Its vision-guided motion tokenizer is intended to connect the two, supporting tasks such as estimating a 3D skeleton sequence from video and predicting future motion. This unification is attractive because the same representation can serve perception and generation. Its risk is representational compression: a tokenizer optimized for broad compatibility may underrepresent finger motion, facial behavior, contact geometry, or rare body configurations.

**LaMoGen** takes a different route by introducing **LabanLite**, a symbolic representation influenced by descriptive motion concepts. An LLM performs symbolic inference before motion synthesis, making temporal and qualitative structure more inspectable than a single text embedding. Symbolic intermediates can support editing and diagnosis—such as distinguishing direction, dynamics, or movement phases—but their vocabulary is also a bottleneck. If the symbolic language cannot represent an action’s culturally specific, physically subtle, or multi-person details, downstream generation cannot recover them.

The workshop evidence extends this compositional trend. **VISTA** extracts temporal style from source video to produce stylized 3D motion that text prompts alone do not adequately specify. **Interact2Ar** uses autoregressive diffusion for full-body human–human interaction, including detailed hand motion and temporal composition. A diffusion-based sign-language generation talk adds semantic-consistency guidance. Collectively, these methods recognize that motion meaning resides not only in pose endpoints but also in rhythm, coordination, hand configuration, and interaction timing.

Physics is the necessary counterweight to this semantic expansion. **InterPhys: Physics-aware Human Motion Synthesis in a Dynamic Scene** models forces and contact interactions so that motion is constrained by a changing environment. **Spatial-Aware VLA Pretraining through Visual-Physical Alignment from Human Videos** similarly argues that 2D visual inputs are insufficient for language-guided action and aligns visual evidence with 3D physical structure extracted from human videos. These approaches push human motion from animation toward embodied prediction.

The evaluation regime has not yet caught up. The deep-dive synthesis warns that low MPJPE does not guarantee correct joint angles or biomechanical validity. Positional averaging can conceal anatomically invalid articulation; visually smooth trajectories can contain foot skating; plausible body meshes can penetrate objects or fail to transfer weight. A complete benchmark should therefore combine positional error with angular limits, acceleration and jerk, center-of-mass stability, foot-contact consistency, collision and penetration, object-force plausibility, and task completion. Performance should also be stratified by body type, mobility pattern, assistive-device use, and motion domain rather than averaged over a narrow capture population.

### 3. Avatar Reconstruction Is Becoming Practical, but Structural Guarantees Lag Appearance Quality

The avatar literature is transitioning from carefully controlled capture toward imperfect input and interactive deployment. **Motion-Aware Animatable Gaussian Avatars Deblurring** directly addresses a real-world capture condition: people move, exposure times are finite, and multi-view footage is often blurred. Rather than requiring sharp inputs, the method incorporates a physics-based blur model into reconstruction to recover sharper animatable 3D Gaussian avatars. This is a meaningful methodological shift because it models the image-formation failure rather than treating blurred frames as corrupted samples to discard.

Gaussian representations are attractive because they can render fine appearance efficiently and support flexible deformation. The same flexibility creates a structural problem. A collection of learned primitives can reproduce views without representing a stable surface or anatomically coherent body. Under novel articulation, primitives may drift, stretch, or produce view-dependent artifacts. The conference synthesis therefore identifies hybrid systems—parametric-body priors combined with Gaussian or neural appearance—as the dominant direction. Parametric structure supplies pose control and correspondence, while learned appearance supplies hair, clothing, and fine texture.

The supplied full-read evidence covers several points along this spectrum. **FlexAvatar** learns complete 3D head avatars from partial supervision using 3D Gaussians, targeting realistic animation and cross-view consistency from limited input. **Fresco** uses frequency-spatial consistent optimization for fine-grained head-avatar modeling, addressing artifacts and view consistency. **StreamAvatar** applies streaming diffusion to real-time interactive avatars with coherent gestures and body motion. These works target different bottlenecks—missing supervision, high-frequency fidelity, and latency—but share the premise that avatar quality must hold over time and viewpoint, not only in selected rendered frames.

Body reconstruction remains equally consequential. The **SAM 3D Body** talk describes robust full-body human mesh recovery through a promptable design and dedicated decoders, including improved attention to pose and hand articulation. The **Understanding Parametric 3D Human Body Models** talk provides a necessary caution: SMPL and SMPL-X reflect the distributions from which they were learned and can exhibit overfitting artifacts, including asymmetry. Parametric bodies should therefore not be treated as neutral ground truth. Their topology, pose priors, and shape spaces encode assumptions about what bodies and motions are normal or representable.

This is where avatar fidelity and inclusion intersect. A system can be photorealistic for in-distribution bodies while failing on uncommon anatomy, mobility aids, limb difference, loose garments, culturally specific clothing, or signing hands. The source pack does not contain enough technical evidence to assess amputee-aware mesh recovery or the referenced ResiHMR line, so no conclusion about those methods is warranted here. More broadly, avatar papers need evaluation beyond reconstruction quality: topology stability under articulation, identity preservation, uncertainty under unseen anatomy, hand and face fidelity, contact quality, and performance disaggregated across body and capture conditions.

### 4. Behavior Is Being Modeled Through Gaze, Coordination, Emotion, and Social Inference

Human behavior cannot be inferred reliably from body pose alone. Several sources expand perception toward the latent variables that organize action: gaze, attention, intention, affect, and coordination. **Spot The Ball: A Benchmark for Visual Social Inference** is a particularly clean example. The target is unobserved, so the model must infer it from people’s gaze, pose, and orientation. The benchmark therefore tests whether a system can treat other people as informative agents rather than merely visual objects.

The talk **Modeling in an Ego-Centric World** connects gaze to action forecasting in naturalistic settings. Its central framing is that gaze primes actions such as picking up or placing objects. The summarized method combines egocentric video, 3D reconstruction, and diffusion-based behavior prediction. This moves beyond gaze-point estimation toward modeling gaze as part of an action policy. **GazeVLM** similarly formulates gaze understanding as a multi-task vision-language problem involving person detection and gaze-target identification, while **Learning to Look** uses CLIP-guided dual-crop fusion to reduce sensitivity to head position, occlusion, and orientation.

**Learning Predictive Visuomotor Coordination** goes further by jointly representing head pose, 3D gaze endpoints, and upper-body joints. Given prior visuomotor observations and egocentric frames, it predicts future coordination. This representation is significant because it avoids treating gaze, head motion, and reach as independent outputs. For assistive systems and robotics, predictive coordination may be more useful than retrospective action labels: it provides an estimate of what a person is about to do and where interaction is likely to occur.

Affect is also being brought into action systems. **EmoThinker** combines structural token selection with visual-acoustic chain-of-thought reasoning for multimodal emotion analysis. **E3AD** introduces emotion awareness into an end-to-end vision-language-action model for autonomous driving. These directions are technically plausible but require unusually careful validation. Observable facial and acoustic signals do not uniquely determine internal emotional state, and “emotion-aware” behavior can become stereotyping if labels, cultural variation, uncertainty, and causal relevance are not audited. In safety-critical domains such as driving, action policies should not infer risk or intent from emotion labels unless the incremental benefit and failure modes are demonstrated across populations.

The field-level opportunity is to replace isolated classifiers with structured models of coordinated behavior. The corresponding danger is overclaiming access to internal states. Benchmarks should distinguish directly observable quantities—gaze direction, hand trajectory, speech prosody—from inferred constructs such as intent, confusion, or emotion. Models should report calibrated uncertainty and permit “insufficient evidence” outputs, particularly where a wrong behavioral inference could trigger intervention.

### 5. Inclusion and Privacy Must Be Treated as Core Modeling Constraints

Sign language is one of the strongest tests of whether human-centric perception is genuinely human-centered. Recognition requires fine hand configuration, two-handed coordination, facial grammar, body posture, and long-range temporal structure. Translation adds linguistic and cultural context that cannot be reduced to gesture classification.

The source pack presents several distinct technical approaches. One transcript describes a transformer recognizer that processes left- and right-hand pose sequences with dual-level positional encoding, intended to improve handling of out-of-vocabulary cases. **TEMPO**, a winning entry for continuous Arabic Sign Language Recognition, combines temporal adapters, multi-scale temporal convolutional networks, and a hybrid BiLSTM–transformer backend. Another talk uses diffusion to generate sign-language sequences under semantic-consistency guidance. **Geometry-Aware Metric Learning for Cross-Lingual Few-Shot Sign Language Recognition on Static Hand Keypoints** seeks language transfer through invariant geometric descriptors, reducing dependence on RGB appearance and large labeled sets.

These methods address representation and data scarcity, but the conference synthesis identifies a deeper agenda problem. It reports that sign-language AI is disproportionately organized around translation and that this may not reflect Deaf communities’ priorities around linguistic status, access, and cultural preservation. Because the supplied pack does not provide the primary study behind the reported 86% figure, that number should be verified before quotation. The underlying governance point is nevertheless well supported: benchmark choice determines what the field optimizes, and translation quality alone cannot measure usability, regional variation, consent, cultural fidelity, or whether a system supports rather than displaces signing communities.

Accessibility-oriented perception extends beyond sign language. **Agent2Seg** uses an agentic vision-language pipeline for few-shot localization and segmentation on accessibility-oriented images and is reported to perform strongly on **VizWiz-FewShot**. This is important because images captured by blind or low-vision users differ from conventional benchmark photography in framing, blur, lighting, and object visibility. Few-shot adaptation can help with sparse categories, but strong performance must be evaluated under the actual capture distribution and with user-centered error costs.

Privacy introduces another axis of inclusion. Event cameras and mmWave sensing can capture motion while exposing less conventional appearance information than RGB. **Seeing Motion Through Polarity for Event-based Action Recognition** develops polarity-aware event representations for dynamic behavior under difficult conditions. Another transcript describes using LiDAR-derived data to expand mmWave pose-estimation datasets. These sensors offer privacy and robustness advantages, but “non-RGB” does not mean anonymous: gait, body proportions, trajectories, and signing style can remain identifying.

Synthetic data offers a complementary strategy. **Reinforcement-Guided Synthetic Data Generation for Privacy-Sensitive Identity Recognition** uses reinforcement-guided generation to support identity recognition without relying exclusively on sensitive real images. This can reduce direct data exposure, but privacy depends on generator training, memorization, identity leakage, and the realism of demographic and environmental variation. Synthetic data should be evaluated simultaneously for utility, membership leakage, re-identification risk, and representational distortion.

The durable direction is privacy by design rather than privacy by cosmetic transformation. Sensor choice, on-device processing, retention policy, consent, release format, and downstream biometric risk should be part of the model specification. Inclusion similarly needs to be encoded in data governance and benchmark design rather than added as a final fairness analysis.

## Slide Brief

1. **From Pose Accuracy to Human Validity**
- Motion systems are becoming semantically powerful, but low MPJPE does not ensure correct angles, contact, balance, or forces.
- Anchor examples: **MotionMaster**, **Superman**, **LaMoGen**, **InterPhys**.
- Visual: conventional pose metric versus a physical-validity scorecard.

2. **Foundation Models Still Do Not “See” Time or Multiple Views**
- **SpookyBench:** reconciliation reports 0% for state-of-the-art VLMs versus more than 98% for humans on purely temporal patterns.
- **CVBench:** multi-view input is undermined by single-view bias.
- Visual: two failure diagrams—frame shortcut and failed camera fusion.

3. **The Hybrid Avatar Stack**
- Parametric bodies provide control; 3D Gaussians and diffusion provide realism and interactivity.
- Anchor examples: **Motion-Aware Animatable Gaussian Avatars Deblurring**, **Fresco**, **FlexAvatar**, **StreamAvatar**, **SAM 3D Body**.
- Message: photorealism is advancing faster than structural guarantees.

4. **Behavior Is Coordination, Not Just Classification**
- Gaze, head pose, body motion, audio, and social context jointly predict action.
- Anchor examples: **Spot The Ball**, **GazeVLM**, **Learning Predictive Visuomotor Coordination**, **EmoThinker**.
- Message: separate observed cues from inferred internal states.

5. **Inclusion and Privacy Change the Technical Objective**
- Sign language requires linguistic and community-centered evaluation, not only translation scores.
- Event, mmWave, LiDAR, and synthetic data offer privacy advantages but still carry biometric leakage risks.
- Anchor examples: **TEMPO**, geometry-aware cross-lingual recognition, **Agent2Seg**, event-based action recognition.

## References And Sources

### Core papers and local artifacts

- **HumanVBench: Probing Human-Centric Video Understanding in MLLMs with Automatically Synthesized Benchmarks**
Extraction ID: `paper:113d89a585543d4d84bc3e4cf671df45a56f3cbfe6b45e3b7b18c797b61d49f9`
Path: `storage/download-corpus/artifacts/paper_pdf/113d89a585543d4d84bc3e4cf671df45a56f3cbfe6b45e3b7b18c797b61d49f9.pdf`

- **Beyond Single-View Sufficiency: CVBench for Cross-View Human Understanding**
Extraction ID: `paper:9d4c729ff241db789b5ced294f20736e6d331747f2ad8f416868eb3785b880ee`
Path: `storage/download-corpus/artifacts/paper_pdf/9d4c729ff241db789b5ced294f20736e6d331747f2ad8f416868eb3785b880ee.pdf`

- **Time Blindness: Why Video-Language Models Can’t See What Humans Can?**
Extraction ID: `paper:77b48be0433022709635f349db7fc77edac3a4277770bc2bded325180d6fbf12`
Path: `storage/download-corpus/artifacts/paper_pdf/77b48be0433022709635f349db7fc77edac3a4277770bc2bded325180d6fbf12.pdf`
Project resource: `https://timeblindness.github.io/`

- **MovieRecapsQA: A Multimodal Open-Ended Video Question-Answering Benchmark**
Extraction ID: `paper:f2fcb255fde4b5e77c177d167b15b362da39df1206821f1d2e9fda26e79feee1`
Path: `storage/download-corpus/artifacts/paper_pdf/f2fcb255fde4b5e77c177d167b15b362da39df1206821f1d2e9fda26e79feee1.pdf`

- **CrossHOI-Bench: A Unified Benchmark for HOI Evaluation across Vision-Language Models and HOI-Specific Methods**
Extraction ID: `paper:feb718aa805ca7b85c7e72e22ddb81bbc95d2aad06647793889f5b809c93641e`
Path: `storage/download-corpus/artifacts/paper_pdf/feb718aa805ca7b85c7e72e22ddb81bbc95d2aad06647793889f5b809c93641e.pdf`
Project resource: `https://github.com/ChelsieLei/CrossHOI-Bench`

- **MotionMaster: Generalizable Text-Driven Motion Generation and Editing**
Extraction ID: `paper:2d70c551b298abe5425b90762a80b8e269a2a6665c28fc8f2b41e7a77744716c`
Path: `storage/download-corpus/artifacts/paper_pdf/2d70c551b298abe5425b90762a80b8e269a2a6665c28fc8f2b41e7a77744716c.pdf`

- **Superman: Unifying Skeleton and Vision for Human Motion Perception and Generation**
Extraction ID: `paper:31e990e33b544df875296ea4bbda1d98b79f46722061b562e496aec428ce5f7b`
Path: `storage/download-corpus/artifacts/paper_pdf/31e990e33b544df875296ea4bbda1d98b79f46722061b562e496aec428ce5f7b.pdf`
Project resource: `https://github.com/BradleyWang0416/Superman`

- **LaMoGen: Language to Motion Generation Through LLM-Guided Symbolic Inference**
Extraction ID: `paper:33654ba336303d7cc5c1a09ed41b7a812d886ba1af1fa27a675f97eba7ff1968`
Path: `storage/download-corpus/artifacts/paper_pdf/33654ba336303d7cc5c1a09ed41b7a812d886ba1af1fa27a675f97eba7ff1968.pdf`

- **Spatial-Aware VLA Pretraining through Visual-Physical Alignment from Human Videos**
Extraction ID: `paper:21f9e0388334ca4f5a89025f2a23102b50cafbc42af9950147abfe1a387b219d`
Path: `storage/download-corpus/artifacts/paper_pdf/21f9e0388334ca4f5a89025f2a23102b50cafbc42af9950147abfe1a387b219d.pdf`

- **Motion-Aware Animatable Gaussian Avatars Deblurring**
Extraction ID: `paper:ba449500136445c2d530193b68050f364b57009df4dcb6bc94019ab134703151`
Path: `storage/download-corpus/artifacts/paper_pdf/ba449500136445c2d530193b68050f364b57009df4dcb6bc94019ab134703151.pdf`

- **Learning Predictive Visuomotor Coordination**
Extraction ID: `proceedings_paper:cvf_findings:cvf_75504000d637d23a5c2d`
Path: `storage/papers/proceedings/cvf_findings/cvf_75504000d637d23a5c2d.pdf`

- **Spot The Ball: A Benchmark for Visual Social Inference**
Extraction ID: `paper:5c2494f18d717767f9da61e8dfcfb3e354ac68fa8ebe1f5acaf37509264d7a92`
Path: `storage/download-corpus/artifacts/paper_pdf/5c2494f18d717767f9da61e8dfcfb3e354ac68fa8ebe1f5acaf37509264d7a92.pdf`

- **EmoThinker: Advancing Visual-Acoustic Emotion Analysis via Structural Token Selection and Chain-of-Thought Reasoning**
Extraction ID: `paper:3aa4e8a10e8ce0da6f67add64ea87565c1647a762dff7a1f4c4f8388df570df9`
Path: `storage/download-corpus/artifacts/paper_pdf/3aa4e8a10e8ce0da6f67add64ea87565c1647a762dff7a1f4c4f8388df570df9.pdf`

- **Seeing Motion Through Polarity for Event-based Action Recognition**
Extraction ID: `paper:5172280e7c1af243e86eba6fb51520bb770092da13dd23fd19346a29431a7e1e`
Path: `storage/download-corpus/artifacts/paper_pdf/5172280e7c1af243e86eba6fb51520bb770092da13dd23fd19346a29431a7e1e.pdf`

- **Reinforcement-Guided Synthetic Data Generation for Privacy-Sensitive Identity Recognition**
Extraction ID: `paper:3542f5131c7bf0d743dcd5a6c8231787579a174d1560bf50981a07c7aa390833`
Path: `storage/download-corpus/artifacts/paper_pdf/3542f5131c7bf0d743dcd5a6c8231787579a174d1560bf50981a07c7aa390833.pdf`

- **E3AD: An Emotion-Aware Vision-Language-Action Model for Human-Centric End-to-End Autonomous Driving**
Extraction ID: `paper:5451c141c0fdea471996139e44aebe4fb5663537e624c7ecd144679664ad4a1c`
Path: `storage/download-corpus/artifacts/paper_pdf/5451c141c0fdea471996139e44aebe4fb5663537e624c7ecd144679664ad4a1c.pdf`

### Full-read papers and workshop artifacts

- **InterPhys: Physics-aware Human Motion Synthesis in a Dynamic Scene**
Unit ID: `paper_abstract:6192ba39dc8bd79881a4d5c4249edfdd8594ab990439d178a8b924b2dc11a7c2`
Path: `storage/corpus/paper-text/cvpr2026-main-paper-6192ba39dc8bd79881a4d5c4249edfdd8594ab990439d178a8b924b2dc11a7c2-07705a3d2d5d.txt`

- **StreamAvatar: Streaming Diffusion Models for Real-Time Interactive Human Avatars**
Unit ID: `paper_abstract:cfe2dbf1e0b272c99d16b928e787525f93381cdb875bcae194e2a7e76dbbe71b`
Path: `storage/corpus/paper-text/cvpr2026-main-paper-cfe2dbf1e0b272c99d16b928e787525f93381cdb875bcae194e2a7e76dbbe71b-43bceac77f38.txt`

- **Fresco: Frequency-Spatial Consistent Optimization for Fine-Grained Head Avatar Modeling**
Unit ID: `paper_abstract:82a561094482cc36920a501a23d895bf8bf6f79496abcb59970892b19892aa8a`
Path: `storage/corpus/paper-text/cvpr2026-main-paper-82a561094482cc36920a501a23d895bf8bf6f79496abcb59970892b19892aa8a-a7ce19a22042.txt`

- **GazeVLM: A Vision-Language Model for Multi-Task Gaze Understanding**
Unit ID: `paper_abstract:openaccess.thecvf.com_CVPR2026_workshops_AI4RWC_cvf_da4ee5ca7ec85e0977ab`
Path: `storage/workshops/papers/openaccess-thecvf-com_cvpr2026_workshops_ai4rwc/text/cvpr2026-workshop-openaccess-thecvf-com_cvpr2026_workshops_ai4rwc-cvf_da4ee5ca7ec85e0977ab-d152b42bbf71.txt`

- **Agent2Seg: Agentic VLM-Guided Few-Shot Object Localization and Segmentation for Accessibility-Oriented Images**
Unit ID: `paper_abstract:workshop-site_35980_site_57a2fda6e4821bceb5cd`
Path: `storage/workshops/papers/workshop-site_35980/text/cvpr2026-workshop-workshop-site_35980-site_57a2fda6e4821bceb5cd-90476a47b23c.txt`

- **Geometry-Aware Metric Learning for Cross-Lingual Few-Shot Sign Language Recognition on Static Hand Keypoints**
Unit ID: `paper_abstract:openaccess.thecvf.com_CVPR2026_workshops_MSLR_cvf_277aebef308446012324`
Path: `storage/workshops/papers/openaccess-thecvf-com_cvpr2026_workshops_mslr/text/cvpr2026-workshop-openaccess-thecvf-com_cvpr2026_workshops_mslr-cvf_277aebef308446012324-c86ea25ef291.txt`

### Talks and transcript artifacts

- **SAM 3D Body: Robust Full Body Human Mesh Recovery**, Sitong Yang
Unit ID: `event_media_caption:89jso-uEXxA:segment:00021`
Path: `storage/download-corpus/event-media/captions/89jso-uEXxA.en.vtt`

- **Modeling in an Ego-Centric World**, Dima Damen
Unit ID: `event_media_caption:yt-organizer-channels-20260917-caption:ofRYg0VtNG4:segment:00075`
Path: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/ofRYg0VtNG4.json`

- **TEMPO: Winning Entry for Continuous Arabic Sign Language Recognition**, Ahmed Hassan
Unit ID: `event_media_caption:yt-organizer-channels-20260917-caption:mVAHEQn5Iuc:segment:00025`
Path: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/mVAHEQn5Iuc.json`

- **VISTA: Video-Injected Stylized Text-to-Animation**, Anindita
Unit ID: `event_media_caption:yt-organizer-channels-20260917-caption:MbvkBrsX5N0:segment:00107`
Path: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/MbvkBrsX5N0.json`

- **Understanding Parametric 3D Human Body Models**, Roma Reier
Unit ID: `event_media_caption:yt-organizer-channels-20260917-caption:IXgwEVKl18g:segment:00014`
Path: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/IXgwEVKl18g.json`

- **FlexAvatar** transcript artifact
Unit ID: `event_media_caption:r6-asr-fallback:g8wxqYBlRGY:segment:00000`
Path: `storage/transcription-ocr/evidence-lanes/r6-asr-fallback/transcripts/g8wxqYBlRGY.txt`

### Research and extraction records

- Research ID: `cvpr2026-live-production:09_human_centric_perception:b1a09d08b61d`
- Query plan: `analysis/provenance/query_plans/09_human_centric_perception.json`
- Topic reconciliation: `analysis/topic_reconciliations/09_human_centric_perception.md`
- Paper summary: `analysis/exhaustive_summaries/09_human_centric_perception__papers.md`
- Transcript summary: `analysis/exhaustive_summaries/09_human_centric_perception__transcripts.md`
- Full-read topic extraction: `storage/extractions/cvpr2026-live-production/llm-full-read/by-topic/09_human_centric_perception.json`
- Full-read receipt: `storage/workflow-runs/cvpr2026-live-production/14A-llm-full-read-extraction-receipt.json`

## Cross-References

Related analysis documents visible in the source pack include:

- **Physics and biomechanics in human motion**
- `analysis/deep_dive_topics/09_human_centric_perception__dd01_how_are_physics_and_biomecha__global.md`
- `analysis/deep_dive_topics/09_human_centric_perception__dd01_how_are_physics_and_biomecha__heuristic.md`

- **Architectures and data for avatars**
- `analysis/deep_dive_topics/09_human_centric_perception__dd02_what_architectural_and_data__global.md`
- `analysis/deep_dive_topics/09_human_centric_perception__dd02_what_architectural_and_data__heuristic.md`

- **Inclusive AI and sign language**
- `analysis/deep_dive_topics/09_human_centric_perception__dd03_how_is_inclusive_ai_sign_lan__global.md`
- `analysis/deep_dive_topics/09_human_centric_perception__dd03_how_is_inclusive_ai_sign_lan__heuristic.md`

- **Privacy-preserving human perception**
- `analysis/deep_dive_topics/09_human_centric_perception__dd04_how_are_privacy_preserving_a__global.md`
- `analysis/deep_dive_topics/09_human_centric_perception__dd04_how_are_privacy_preserving_a__heuristic.md`

- **Foundation models and multimodal human understanding**
- `analysis/deep_dive_topics/09_human_centric_perception__dd05_can_foundation_models_and_ml__global.md`
- `analysis/deep_dive_topics/09_human_centric_perception__dd05_can_foundation_models_and_ml__heuristic.md`

Related workshops and conference threads include **PhysHuman: Physically Grounded Human Perception and Modeling**, the **Workshop on Multimodal Human Motion Analysis**, the **2nd Workshop on Multimodal Sign Language Recognition**, gaze-estimation workshops, affective-behavior analysis, accessibility-oriented vision, human–object interaction, embodied VLA systems, and privacy-preserving sensing.

## Recommendations

1. **Make benchmark diagnosis the narrative spine of the deck.** Lead with Time Blindness and single-view bias, then show how physics, avatar structure, and inclusion are manifestations of the same problem: visually plausible output without adequate evidence integration or validity constraints.

2. **Use the SpookyBench result only with explicit attribution.** The 0% versus more than 98% comparison is contained in the reconciled source material and is highly slide-worthy, but the final deck should verify model set, task definition, and evaluation protocol against the full paper.

3. **Replace MPJPE-only reporting with a layered motion scorecard.** Require joint-position and joint-angle error, contact stability, collision, center-of-mass behavior, acceleration, jerk, anatomical-limit violations, and task success. For interactive motion, add partner coordination and object-force metrics.

4. **Evaluate avatars as dynamic systems rather than image renderers.** Include cross-view consistency, topology stability, identity preservation, hand and face articulation, latency, long-sequence drift, and performance under blur, partial supervision, unusual clothing, and out-of-distribution bodies.

5. **Preserve specialist modules where grounding is safety-critical.** CrossHOI-Bench and the benchmark evidence do not support replacing structured detection with unconstrained VLM generation. Product systems should combine semantic foundation models with explicit tracking, pose, gaze, contact, and geometry modules where errors carry operational cost.

6. **Separate observation from interpretation in behavior products.** Expose gaze, pose, trajectory, and acoustic evidence independently from inferred intent or emotion. Calibrate uncertainty and support abstention rather than presenting latent-state predictions as fact.

7. **Treat sign-language communities as task owners.** Follow-up work should involve Deaf researchers and users in defining language coverage, annotation, evaluation, consent, and acceptable deployment. Translation accuracy should be supplemented with linguistic fidelity, regional variation, signing naturalness, usability, and community benefit.

8. **Audit privacy beyond visible identity.** For event, radar, LiDAR, avatarized, or synthetic data, test gait and motion re-identification, attribute leakage, membership inference, memorization, and cross-modal linkage. Non-RGB sensing should be described as privacy-reducing, not inherently anonymous.

9. **Prioritize full-paper verification for externally quoted metrics.** The supplied source pack is strong for thematic synthesis but provides abstracts or transcript summaries for several methods. Exact benchmark scores, ablations, latency, compute, and dataset composition should be taken from the primary papers before product or investment comparisons.

## Questions For Further Investigation

- Which architectures fail least on SpookyBench, and do denser frame sampling or explicitly temporal objectives resolve the failure, or merely expose different shortcuts?

- Does CVBench measure identity correspondence, geometric reconstruction, evidential conflict, and temporal synchronization separately, or combine them into a single cross-view score?

- How robust are automatically synthesized HumanVBench items to annotation artifacts, language leakage, and synthetic-question bias?

- Can perception-centric process reward models improve temporal and cross-view evidence gathering without rewarding verbose but ungrounded reasoning traces?

- Which physical metrics correlate best with expert assessments of motion realism and safety? In particular, how should contact, torque, joint limits, and center-of-mass stability be standardized?

- Do hybrid SMPL–Gaussian avatars retain structural integrity under motions and body shapes outside the parametric model’s training distribution?

- What privacy leakage remains in event streams, mmWave returns, LiDAR gait traces, and synthetic identity data when attackers have auxiliary multimodal observations?

- How do sign-language systems perform across regional languages, dialects, non-manual markers, two-handed occlusion, code-switching, and signers with limb differences?

- What primary source supports the reported figure that 86% of sign-language AI papers focus on translation, and how were paper categories and community priorities defined?

- Are emotion-aware VLA systems demonstrably safer than systems based on directly observable behavior, or do emotion labels introduce unstable and culturally dependent proxies?

- The pack provides limited evidence on amputee-aware mesh recovery and ResiHMR. Which datasets, body models, and evaluation protocols substantiate inclusion claims for limb difference and assistive-device use?

- Exact quantitative comparisons are absent for several avatar, gaze, accessibility, and privacy methods. Full-paper extraction is still needed for benchmark names, splits, ablations, runtime, demographic composition, and licensing constraints.
