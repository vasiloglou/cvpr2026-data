# Real-World Vision: Driving, Remote Sensing, and Industrial Verticals
Status: deep-narrative-v1

## Executive Summary

Real-world vision is moving from modular, closed-set perception pipelines toward systems built around foundation models, open-vocabulary recognition, generative simulation, and multimodal reasoning. The important change is not simply the substitution of larger models for smaller ones. Across autonomous driving, remote sensing, maritime perception, and industrial inspection, researchers are reorganizing the stack around models that can transfer across tasks, accept language or geometric conditioning, discover previously unknown categories, and generate data or environments for training and evaluation. This expands capability, but also moves failure from well-bounded classification errors into harder-to-audit problems involving causal confusion, sensor mismatch, synthetic-data validity, and operationally misleading evaluation.

Autonomous driving most clearly exposes this transition. End-to-end and vision-language-action systems promise to collapse perception, prediction, and planning into a scalable learned policy, while cross-view grounding, long-tail expert distillation, and multimodal alignment attempt to preserve the geometric discipline of earlier stacks. Yet the conference evidence suggests that the central driving problem is becoming evaluation rather than raw representation. Binary collision counts and visually convincing generated videos can conceal whether a system respects geometry, produces physically meaningful trajectories, or reacts safely in closed loop. **World-Lens** and **Beyond Binary Metrics: Unveiling the Safety Illusion in Autonomous Driving Simulation** therefore represent a broader move toward 4D functional reliability and severity-aware risk measures. In parallel, work on VLA reasoning and causal intervention challenges the assumption that a plausible verbal explanation is a faithful account of how a trajectory was generated.

Remote sensing demonstrates why generic multimodal intelligence does not automatically transfer to specialized sensing regimes. Geospatial systems must reconcile optical, SAR, temporal, aerial, and street-level views whose semantics and noise properties differ substantially from internet imagery. **GeoSANE** proposes learning geospatial representations from existing models rather than returning to raw pretraining data; **FUSAR-GPT** embeds spatiotemporal features for SAR interpretation; **ConInfer** explores training-free open-vocabulary segmentation; and prompt-free unknown-label generation targets discovery during deployment. The combined lesson is nuanced: foundation models provide a useful substrate, but successful geospatial systems still require explicit mechanisms for modality selection, temporal structure, spatial grounding, or model-centric adaptation. Prompting alone is not established as a substitute for this specialization.

Industrial and edge deployments sharpen a different trade-off. The source pack reports that simple statistical modeling over frozen foundation-model features—specifically PCA over DINOv2 representations—can outperform more elaborate few-shot anomaly-detection pipelines, suggesting that the operational value of foundation models may lie as much in stable feature spaces as in generative reasoning. At the same time, subtle anomaly signals are vulnerable to quantization drift, domain definitions of “normal” are often unstable, and multimodal robustness comes with compute and calibration costs. The field-level implication is that deployment leadership will depend less on owning the largest model than on controlling the evaluation loop: physically grounded simulation, domain-appropriate adaptation, sensor-aware validation, and hardware-specific testing.

## Key Findings

- **Driving evaluation is shifting from appearance and binary events to functional risk.** **World-Lens: Full-Spectrum Evaluations of Driving World Models** evaluates geometry, safety, and 4D functional reliability beyond visual quality, while **Beyond Binary Metrics: Unveiling the Safety Illusion in Autonomous Driving Simulation** proposes a Composite Collision Metric that differentiates collision severity rather than treating every contact as equivalent. (`event_media_caption:yt-organizer-channels-20260917-caption:TeGwJLExWpY:segment:00069`; `paper_abstract:thecvf.com_CVPR_2026_Workshop_SAD_agV9SBQcRk`)

- **Language-mediated driving does not remove the need for explicit geometry.** **VGGDrive** adds cross-view 3D grounding to VLMs; **Look Before You Fuse** uses 2D-guided cross-modal alignment and is reported to achieve state-of-the-art results on nuScenes and Argoverse 2; **SemLT3D** evaluates semantic-guided expert distillation for long-tailed camera-only 3D detection under the official nuScenes and Argoverse 2 protocols. (`paper_abstract:7d6756e5d4d9723c9697e538c5a3d815972609a0648499299b318e2e5bc0f21f`; `paper_abstract:febe0d966d1e42ee93853eeed466a0a089c312ba115f7b62953219a49efa96eb`; `paper:283312251a6396154ff001d807fb3f853b0efb903c096a9c6ceaa216a55b06a4`)

- **Driving world models are becoming geometry-conditioned simulators rather than unconstrained video generators.** **Sim-Scale** uses multi-view Gaussian Splatting to produce synthetic driving data; **GenieDrive** conditions generation on 4D occupancy; and **DLWM** uses dual latent world models for Gaussian-centric pretraining. Together they place scene structure at the center of simulation. (`event_media_caption:7yopMOFDlFQ:segment:00014`; `paper_abstract:2daa939d21bcf595b0513bce59ca4cddaf7f7a8812b897112125a3c1a2edd523`; `paper:2d6c7896320da62d8b6b68aca67f4f2d6fa17b52720184fd8f7b2f2f0d6942c6`)

- **Synthetic data is useful when its invariants match the downstream domain.** The driving evidence favors geometrically reconstructed scenes, controllable scenarios, and occupancy-aware generation. The topic reconciliation contrasts this with evidence that generic synthetic-only training may fail in space or specialized sensing without adequate physics. The decisive question is therefore not whether data are synthetic, but whether the simulation preserves task-relevant geometry, sensor effects, and causal interactions.

- **Geospatial foundation models are converging on explicit specialization mechanisms.** **GeoSANE** derives geospatial representations from existing models; **FUSAR-GPT** incorporates SAR-specific spatiotemporal features; and TESSERA’s temporal embeddings preserve irregular dynamics that conventional compositing can flatten. Deep-dive evidence further indicates that modality selection must be learned during adaptation rather than enabled only through test-time prompting. (`paper:723c0f07487ce777ab7300e6eebfa5d5da77455c2c90b6475159915cb1f4f23a`; `paper:05be118d42fde34d80274d7e4d3141215e6ef3ce61b6491e7a56ac8d0c0db104`)

- **Open-world perception is moving from flagging uncertainty to producing operationally usable outputs.** **Prompt-Free Unknown Label Generation for Open World Detection in Remote Sensing** addresses the gap between detecting an unknown object and assigning it a usable label. **Learning to Identify Out-of-Distribution Objects for 3D LiDAR Anomaly Segmentation** trains against filtered synthetic anomaly objects from ModelNet while avoiding overlap with real-world LiDAR categories. (`paper:83ad3f5f6f4b3a662b5de61ab82efa91a6c5f0fcb3d628a6b8b242695fa699ee`; `paper:b60cf5110a2189ba6005a4d6fdddc793d2fa48ee3704116e640725630c97edb2`)

- **Simple adaptation can be stronger than complex retraining in industrial anomaly detection.** The industrial-anomaly talk and associated deep dive report state-of-the-art few-shot performance from PCA applied to frozen DINOv2 features without task-specific training. The same evidence warns that quantization can distort the subtle feature statistics on which this method depends. (`speech_transcript:yt-site-backlog-20260917-gemini_jul9gdeX9ac:segment:00000`; industrial/edge deep-dive reports)

- **Sensor diversity remains an engineering hedge against domain shift.** **DUALVISION** combines RGB and infrared reasoning for degraded visibility; the maritime challenge combines color, thermal, and LiDAR; and Waymo deployment discussions emphasize camera–LiDAR fusion in fog and winter conditions. These sources do not settle the camera-only versus multimodal debate, but they show that adverse-condition validation remains inseparable from sensor choice. (`proceedings_paper:cvf_findings:cvf_e39db836dcc2480f1d4f`; `event_media_caption:yt-organizer-channels-20260917-caption:RjE87W3xqg8:segment:00035`; `event_media_caption:yt-organizer-channels-20260917-caption:T8Z1Og8S_Xs:segment:00000`)

- **Efficiency methods must be evaluated as part of perception, not after it.** **GM-Skip** targets metric-guided transformer-block skipping for latency-sensitive VLM deployment, but the wider edge evidence indicates that efficiency transformations can alter anomaly-sensitive representations. Average latency and average accuracy are therefore insufficient deployment criteria. (`proceedings_paper:cvf_findings:cvf_8ef3adff1e454fc21288`)

## Detailed Analysis

### Driving is becoming foundation-model-centric, but geometry remains the control surface

The autonomous-driving evidence reflects a transition from AV systems composed of independently trained perception, prediction, and planning modules toward integrated learned systems. Conference talks describe this as a movement from “AV 1.0” to “AV 2.0”: data are no longer expected to flow through isolated model silos, and end-to-end learning is increasingly paired with generative world models and vision-language-action interfaces. Wayve-related material describes end-to-end models, generative simulation, and VLA systems operating on public roads, while **OmniDrive-R1** proposes reinforcement-driven, interleaved multimodal chain-of-thought for trustworthy vision-language autonomous driving. These are signals of architectural direction, not by themselves proof of deployment safety.

The strongest methods in the pack retain explicit geometric structure. **VGGDrive: Empowering Vision-Language Models with Cross-View Geometric Grounding for Autonomous Driving** addresses the mismatch between linguistically capable models and the cross-camera 3D relationships required by driving. **Look Before You Fuse: 2D-Guided Cross-Modal Alignment for Robust 3D Detection** uses 2D guidance to improve cross-modal alignment and is reported in the full-read summary to achieve state-of-the-art performance on nuScenes and Argoverse 2. **SemLT3D** addresses a different deployment failure—the scarcity of tail-class observations—through semantic-guided expert distillation for camera-only 3D detection. Its matched-paper evidence specifies evaluation under official protocols on nuScenes and Argoverse 2 with mAP reporting.

These papers indicate that the field is not choosing between foundation models and conventional geometric perception. It is instead using language and foundation representations while reintroducing geometry through cross-view grounding, alignment losses, specialized experts, and 3D supervision. This is a consequential correction. A VLM may identify a bus, reason about its likely behavior, or explain a scene, yet still fail if it cannot maintain metric consistency across views or estimate where the bus occupies space relative to the ego vehicle.

The benchmark limitation is comparability. nuScenes and Argoverse 2 provide established detection protocols, but long-tail detection, open-vocabulary reasoning, trajectory production, and natural-language explanation are not measured by the same outputs. A state-of-the-art mAP result does not establish planning safety, and a strong language answer does not establish calibrated 3D localization. The deployment implication is that end-to-end systems still need intermediate geometric probes, even if those probes are used for audit rather than as separately deployed modules.

### The driving bottleneck is shifting from generation quality to functional evaluation

World models are becoming a core part of driving development because real-road collection cannot densely cover rare interactions, dangerous counterfactuals, or combinations of weather and sensor degradation. **Sim-Scale: Learning to Drive via a Real-World Simulation at Scale** uses multi-view Gaussian Splatting to reconstruct environments and generate synthetic data for policy learning. **DLWM: Dual Latent World Models enable Holistic Gaussian-centric Pre-training in Autonomous Driving** similarly places Gaussian scene representations at the center of pretraining. **GenieDrive** goes further by using 4D occupancy to guide video generation, thereby imposing spatial and temporal structure on generated scenes.

The common methodological move is to constrain generation using representations that carry geometry. Gaussian splats provide a reconstructive scene substrate; 4D occupancy provides a physical scaffold across time; dual latent models separate or coordinate complementary world representations. **UniPR** supplies a related real-to-sim mechanism at the object level: from a single stereo pair, it jointly processes an entire scene in one inference and recovers object position, scale, and 3D shape in camera coordinates. This makes its output relevant not only to simulation but also to downstream manipulation and robotics.

Yet better scene generation creates an evaluation problem. A video can look convincing while containing inconsistent depth, implausible agent dynamics, or planning-critical errors. The **World-Lens** talk explicitly shifts evaluation toward 4D functional reliability, geometry, and safety rather than visual appearance alone. **Beyond Binary Metrics: Unveiling the Safety Illusion in Autonomous Driving Simulation** attacks a complementary weakness: binary collision metrics treat a minor contact or simulation jitter and a physically severe crash as the same event. Its Composite Collision Metric is intended to encode severity and physical risk.

This is more than benchmark refinement. It changes what simulation vendors and driving teams must optimize. Open-loop visual fidelity should be treated as a necessary interface check, not as evidence that a generated world is useful for policy validation. A credible evaluation stack needs at least four layers: perceptual fidelity, geometric consistency, dynamical plausibility, and closed-loop consequence. The source pack does not provide sufficient tables to compare World-Lens, the Composite Collision Metric, and existing driving benchmarks numerically, so their relative sensitivity remains to be verified from the full papers.

The same caution applies to language-based reasoning. The reconciliation cites **Is VLA Reasoning Faithful?**, which reports that reasoning fidelity under counterfactual perturbation is often below 50%. A separate CausalVAD deep dive describes subtracting contextual bias in logit space to address causal confusion. The pack cautions that CausalVAD’s reported collision-reduction figure is not directly verifiable from the supplied verbatim snippets, so the robust conclusion is methodological: explanations and trajectories must be tested under interventions, not judged solely by linguistic plausibility.

### Synthetic data works when it preserves the invariants that the policy consumes

The source pack presents an apparent tension. Driving work treats simulation and generated data as essential scaling mechanisms, while deep-dive evidence from space and other specialized settings warns that synthetic-only training may generalize poorly. The tension disappears once synthetic data are classified by what they preserve.

Driving methods such as Sim-Scale, DLWM, and GenieDrive do not rely on unconstrained image synthesis alone. They anchor generation in multi-view reconstruction, Gaussian scene structure, or 4D occupancy. The Waymo world-model talk similarly emphasizes controllable scenarios, novel weather, and sensor artifacts for testing planning and safety. These systems are designed to vary nuisance and risk factors while retaining scene structure that a driving policy consumes.

By contrast, synthetic data generated without accurate sensor formation, geometry, or domain physics can produce high apparent diversity but low decision relevance. This is particularly important for SAR, infrared, polarization, maritime, and space imagery, where the measurement process differs sharply from ordinary RGB capture. A synthetic image may be visually plausible to a human while being statistically wrong for the downstream sensor model.

The practical benchmark should therefore be transfer to real operational distributions, not synthetic validation performance. Useful tests include whether rankings between candidate policies are preserved, whether synthetic failure categories predict real failures, and whether sensor artifacts remain calibrated after rendering. None of the supplied summaries establishes a universal synthetic-to-real transfer metric. That absence itself is significant: the field has strong generation methods but lacks a common standard for determining when simulated gains are decision-relevant.

### Remote sensing is a test of model adaptation, not merely model scale

Remote sensing combines heterogeneous spatial resolutions, sensing physics, viewing geometries, and acquisition schedules. This makes it an unusually demanding test of foundation-model transfer. **GeoSANE: Learning Geospatial Representations from Models, Not Data** starts from the observation that existing geospatial foundation models each capture only part of the domain because they were trained on different modalities, datasets, and objectives. Instead of aggregating all original data, GeoSANE learns representations from existing models. This model-centric approach offers a possible route around inaccessible datasets and incompatible pretraining corpora, but its success depends on whether the constituent models contain complementary rather than redundant or conflicting information.

**FUSAR-GPT** addresses specialization from the opposite direction. It is a spatiotemporal feature-embedded, two-stage decoupled VLM designed for all-weather, all-time SAR interpretation. The method acknowledges that SAR cannot be treated as merely unusual grayscale photography: its features and temporal behavior require dedicated representation before language reasoning becomes reliable. TESSERA’s reported temporal-embedding approach makes a similar argument for time. Rather than compositing observations and flattening phenological variation, it learns over irregular temporal sampling and cloud occlusion so that actual surface dynamics remain available to downstream tasks.

Other papers explore lighter-weight transfer. **ConInfer** performs context-aware, training-free open-vocabulary remote-sensing segmentation using vision-language models. **ReSAM** uses a refine–requery–reinforce self-prompting loop for point-supervised remote-sensing segmentation, addressing both domain shift and the cost of dense masks. **HarmoniDiff-RS** applies a training-free diffusion process to satellite-image harmonization for composition, with proposed uses in augmentation, disaster simulation, and urban planning. These methods reduce adaptation cost, but they solve different problems: inference-time contextualization, weak supervision, and image composition should not be conflated with learning cross-sensor semantics.

The full-read summaries provide several benchmark-oriented signals. **PixDLM** introduces the DRSeg benchmark for UAV reasoning segmentation. **VLM4RSDet** reports gains for VLM-assisted closed-set remote-sensing detection, though the supplied summary does not provide dataset names or numerical margins. **Rethinking Language Models for Building Outline Extraction from Remote Sensing Imagery** reports state-of-the-art results across multiple benchmarks, but those benchmark names and scores are also absent from this pack. Consequently, the correct conclusion is that language models are entering structured geospatial tasks—not that one universal model has solved cross-domain remote sensing.

The deep-dive reconciliation reports that modality selection must be learned during training or adaptation; enabling it only at test time produces no improvement. That is strategically important, but its primary TerraScope attribution is not cleanly attached to a matching paper record in the supplied pack. It should therefore be highlighted as a finding to verify, not presented as a fully resolved citation. If confirmed, it would establish a useful boundary: prompting can select among concepts already represented, but it cannot reliably create missing cross-modal calibration.

### Open-world perception is becoming an operational labeling problem

Closed-set benchmarks assume that deployment categories are known in advance. Real roads, satellite scenes, warehouses, and maritime environments violate that assumption. The emerging research question is no longer simply whether a model can assign high uncertainty to an unfamiliar object, but whether it can localize the object, distinguish it from noise, produce a usable semantic description, and incorporate the discovery into later operation.

**Prompt-Free Unknown Label Generation for Open World Detection in Remote Sensing** directly addresses this problem. Existing open-world detectors may mark an object as unknown while leaving operators without a meaningful label. Prompt-free label generation attempts to turn detection into a usable discovery process without requiring a manually supplied vocabulary at deployment time. The key limitation is verification: generated labels may be semantically plausible but taxonomically inconsistent, overly broad, or wrong. Evaluation must therefore measure not only localization and unknown recall but also naming stability and operational utility.

**Learning to Identify Out-of-Distribution Objects for 3D LiDAR Anomaly Segmentation** approaches unknowns through synthetic anomaly exposure. Its matched evidence states that ModelNet objects are used as synthetic anomalies after filtering to avoid overlap with classes and objects in real-world LiDAR datasets. This is a stronger design than arbitrary cut-and-paste augmentation because it explicitly attempts to prevent category leakage. It nevertheless raises an important benchmark question: synthetic objects may teach generic objectness or shape discontinuity without reproducing the reflectance, sparsity, occlusion, and motion patterns of real hazards.

Long-tailed known classes create a related but distinct challenge. **SemLT3D** uses semantic-guided expert distillation to improve camera-only 3D detection for rare categories. The method’s expert structure recognizes that a single shared model can be dominated by frequent classes, while distillation is intended to consolidate specialized knowledge. The field should resist treating long-tail recognition and open-world discovery as interchangeable. One concerns insufficient examples of known categories; the other concerns categories absent from the training ontology. A deployment benchmark should report both.

### Industrial vision favors minimum sufficient adaptation—but hardware can invalidate it

Industrial anomaly detection is a useful counterpoint to the drive toward ever more complex multimodal systems. According to the industrial-anomaly talk and the topic deep dive, PCA over frozen DINOv2 features can reach state-of-the-art few-shot performance without training a dedicated anomaly model. This suggests a simple operating principle: if a foundation model already maps normal production examples into a compact and stable manifold, classical subspace modeling may be sufficient to expose deviations.

The advantage is operational. A PCA-based system can be fitted from a small number of normal samples, updated without retraining a deep network, and inspected through reconstruction or subspace residuals. It also avoids the instability of generative training when defect examples are rare. But “normal” is not a stationary category. Changes in illumination, tooling, camera position, materials, seasonal conditions, or production recipes can all create false anomalies. The method is only as robust as the normal-data collection protocol and the stability of the underlying feature extractor.

The deep-dive evidence identifies quantization drift as a central edge risk. Anomaly detection depends on small feature-space deviations; reduced precision or accelerator-specific kernels can change those deviations even when top-line classification accuracy appears unaffected. This makes standard edge evaluation inadequate. A quantized model should be compared with its full-precision counterpart at the level of feature distributions, anomaly rankings, and operating thresholds—not only aggregate accuracy.

Several adjacent works broaden the industrial picture. **UniPR** converts stereo observations into object-centric position, scale, and shape for real-to-sim and manipulation. **Dual-level Adapter Boosting Prompt-free Curvilinear Structure Segmentation** targets curvilinear structures, a class relevant to industrial inspection as well as medical and infrastructure imagery. **Guided Lensless Polarization Imaging** explores a cheaper and more compact path to polarization sensing, which can expose material information invisible in RGB and has applications in autonomous driving, remote sensing, and diagnostics. These systems show that industrial vision is not a single anomaly-detection benchmark; it spans metrology, reconstruction, inspection, and specialized sensing.

### Multimodal robustness and edge efficiency must be validated jointly

Real deployment often motivates both additional sensing and reduced computation. Those goals pull in opposite directions. **DUALVISION** adds infrared to RGB so that multimodal language models can continue reasoning when nighttime or degraded visibility makes RGB unreliable. The maritime segmentation challenge similarly uses color, thermal, and LiDAR to detect obstacles under changing illumination. Cooperative-perception work at UCLA smart intersections adds infrastructure sensing and digital twins, distributing perception beyond the ego vehicle.

These approaches can improve observability, but they also create calibration, synchronization, bandwidth, and failure-correlation problems. A system that performs well when all modalities are present may degrade unpredictably when one sensor is delayed, occluded, or misregistered. Cross-modal robustness benchmarks should therefore include missing-modality and corrupted-modality tests, not merely clean fusion.

At the same time, **GM-Skip: Metric-Guided Transformer Block Skipping for Efficient Vision-Language Models** targets adaptive reduction of VLM compute in latency-sensitive applications such as autonomous systems. Block skipping is attractive because it can preserve one model while varying execution cost, but the source summary does not provide the task-specific latency–quality frontier. Nor does it establish whether difficult or safety-critical frames receive more computation reliably.

The field-level lesson is that sensor and compute policy should be evaluated together. A low-light scene may require infrared input, deeper inference, or both; an easy daylight frame may permit aggressive skipping. Average throughput hides precisely the tail cases that matter most. Product benchmarks should couple sensor degradation, compute budgets, and safety-relevant outputs in the same test protocol.

## Slide Brief

1. **From benchmark perception to operational reliability**
Foundation models are absorbing more of the vision stack, but real-world leadership is shifting to geometry-aware, severity-aware, and closed-loop evaluation.

2. **Driving world models need a physics audit**
Sim-Scale, DLWM, and GenieDrive ground generation in Gaussian scenes or 4D occupancy; World-Lens and Composite Collision Metric show why visual quality alone is inadequate.

3. **Remote sensing breaks the “prompt and deploy” assumption**
SAR, irregular time series, cross-view imagery, and modality selection require explicit adaptation mechanisms; GeoSANE, FUSAR-GPT, TESSERA, and ConInfer illustrate different points on that spectrum.

4. **Industrial vision’s surprising baseline: frozen features plus PCA**
Simple subspace modeling over DINOv2 can rival complex anomaly systems, but quantization drift and unstable definitions of normal can erase the advantage at deployment.

5. **Multimodal sensing and edge efficiency must be co-designed**
RGB–infrared, thermal–LiDAR, cooperative perception, and block skipping should be tested under sensor loss, degraded weather, and tail-latency constraints—not only average-case accuracy.

## References And Sources

### Core papers and local artifacts

| Paper or artifact | Identifier | Local source path |
|---|---|---|
| **SemLT3D: Semantic-Guided Expert Distillation for Camera-only Long-Tailed 3D Object Detection** | `paper:283312251a6396154ff001d807fb3f853b0efb903c096a9c6ceaa216a55b06a4` | `storage/download-corpus/artifacts/paper_pdf/283312251a6396154ff001d807fb3f853b0efb903c096a9c6ceaa216a55b06a4.pdf` |
| **DLWM: Dual Latent World Models enable Holistic Gaussian-centric Pre-training in Autonomous Driving** | `paper:2d6c7896320da62d8b6b68aca67f4f2d6fa17b52720184fd8f7b2f2f0d6942c6` | `storage/download-corpus/artifacts/paper_pdf/2d6c7896320da62d8b6b68aca67f4f2d6fa17b52720184fd8f7b2f2f0d6942c6.pdf` |
| **OmniDrive-R1: Reinforcement-driven Interleaved Multi-modal Chain-of-Thought for Trustworthy Vision-Language Autonomous Driving** | `proceedings_paper:cvf_findings:cvf_867b284f76f86707276e` | `storage/papers/proceedings/cvf_findings/cvf_867b284f76f86707276e.pdf` |
| **Learning to Identify Out-of-Distribution Objects for 3D LiDAR Anomaly Segmentation** | `paper:b60cf5110a2189ba6005a4d6fdddc793d2fa48ee3704116e640725630c97edb2` | `storage/download-corpus/artifacts/paper_pdf/b60cf5110a2189ba6005a4d6fdddc793d2fa48ee3704116e640725630c97edb2.pdf` |
| **UniPR: Unified Object-level Real-to-Sim Perception and Reconstruction from a Single Stereo Pair** | `paper:607d867f0a323270300d494cf49bedc265204ccb398062b4cb26755e448ab61f` | `storage/download-corpus/artifacts/paper_pdf/607d867f0a323270300d494cf49bedc265204ccb398062b4cb26755e448ab61f.pdf` |
| **GeoSANE: Learning Geospatial Representations from Models, Not Data** | `paper:723c0f07487ce777ab7300e6eebfa5d5da77455c2c90b6475159915cb1f4f23a` | `storage/download-corpus/artifacts/paper_pdf/723c0f07487ce777ab7300e6eebfa5d5da77455c2c90b6475159915cb1f4f23a.pdf` |
| **Prompt-Free Unknown Label Generation for Open World Detection in Remote Sensing** | `paper:83ad3f5f6f4b3a662b5de61ab82efa91a6c5f0fcb3d628a6b8b242695fa699ee` | `storage/download-corpus/artifacts/paper_pdf/83ad3f5f6f4b3a662b5de61ab82efa91a6c5f0fcb3d628a6b8b242695fa699ee.pdf` |
| **FUSAR-GPT: A Spatiotemporal Feature-Embedded and Two-Stage Decoupled Visual Language Model for SAR Imagery** | `paper:05be118d42fde34d80274d7e4d3141215e6ef3ce61b6491e7a56ac8d0c0db104` | `storage/download-corpus/artifacts/paper_pdf/05be118d42fde34d80274d7e4d3141215e6ef3ce61b6491e7a56ac8d0c0db104.pdf` |
| **Learning complete and explainable visual representations from itemized text supervision** | `paper:975c25b242df592769852182b408435d1efe09476b7f095f57bdb2cf7b998430` | `storage/download-corpus/artifacts/paper_pdf/975c25b242df592769852182b408435d1efe09476b7f095f57bdb2cf7b998430.pdf` |
| **ReSAM: Refine, Requery, and Reinforce: Self-Prompting Point-Supervised Segmentation for Remote Sensing Images** | `paper:109b78b9417a1101cfc430e416a04c0c8d2351dd6f9d43124596c7aceae7af3f` | `storage/download-corpus/artifacts/paper_pdf/109b78b9417a1101cfc430e416a04c0c8d2351dd6f9d43124596c7aceae7af3f.pdf` |
| **ConInfer: Context-Aware Inference for Training-Free Open-Vocabulary Remote Sensing Segmentation** | `proceedings_paper:cvf_findings:cvf_22ede4844e6d4f58af23` | `storage/papers/proceedings/cvf_findings/cvf_22ede4844e6d4f58af23.pdf` |
| **HarmoniDiff-RS: Training-Free Diffusion Harmonization for Satellite Image Composition** | `proceedings_paper:cvf_findings:cvf_87c0804fba7f3ef62d36` | `storage/papers/proceedings/cvf_findings/cvf_87c0804fba7f3ef62d36.pdf` |
| **Unified Urban Tuning: Co-Enhancing Satellite and Street View Reasoning with a Progressive Tuning Framework** | `proceedings_paper:cvf_findings:cvf_dde237814cb7a90ebfab` | `storage/papers/proceedings/cvf_findings/cvf_dde237814cb7a90ebfab.pdf` |
| **DUALVISION: RGB-Infrared Multimodal Large Language Models for Robust Visual Reasoning** | `proceedings_paper:cvf_findings:cvf_e39db836dcc2480f1d4f` | `storage/papers/proceedings/cvf_findings/cvf_e39db836dcc2480f1d4f.pdf` |
| **GM-Skip: Metric-Guided Transformer Block Skipping for Efficient Vision-Language Models** | `proceedings_paper:cvf_findings:cvf_8ef3adff1e454fc21288` | `storage/papers/proceedings/cvf_findings/cvf_8ef3adff1e454fc21288.pdf` |
| **Guided Lensless Polarization Imaging** | `proceedings_paper:cvf_findings:cvf_f372f92320f6db9f19cc` | `storage/papers/proceedings/cvf_findings/cvf_f372f92320f6db9f19cc.pdf` |
| **Dual-level Adapter Boosting Prompt-free Curvilinear Structure Segmentation** | `paper:5c37c60e355baffd7c47c25a02d3c69d7ce6324f026df669a78feeb16c440099` | `storage/download-corpus/artifacts/paper_pdf/5c37c60e355baffd7c47c25a02d3c69d7ce6324f026df669a78feeb16c440099.pdf` |

### Full-read paper records used in the analysis

- **Beyond Binary Metrics: Unveiling the Safety Illusion in Autonomous Driving Simulation**
Paper ID: `workshop_paper:thecvf.com/CVPR/2026/Workshop/SAD:agV9SBQcRk`
Unit ID: `paper_abstract:thecvf.com_CVPR_2026_Workshop_SAD_agV9SBQcRk`
Local text: `storage/workshops/papers/thecvf-com_cvpr_2026_workshop_sad/text/cvpr2026-workshop-thecvf-com_cvpr_2026_workshop_sad-agV9SBQcRk-beb0931a8ec1.txt`

- **Look Before You Fuse: 2D-Guided Cross-Modal Alignment for Robust 3D Detection**
Paper ID: `paper:febe0d966d1e42ee93853eeed466a0a089c312ba115f7b62953219a49efa96eb`
Unit ID: `paper_abstract:febe0d966d1e42ee93853eeed466a0a089c312ba115f7b62953219a49efa96eb`
Local text: `storage/corpus/paper-text/cvpr2026-main-paper-febe0d966d1e42ee93853eeed466a0a089c312ba115f7b62953219a49efa96eb-9326dc89cf08.txt`

- **GenieDrive: Towards Physics-Aware Driving World Model with 4D Occupancy Guided Video Generation**
Paper ID: `paper:2daa939d21bcf595b0513bce59ca4cddaf7f7a8812b897112125a3c1a2edd523`
Unit ID: `paper_abstract:2daa939d21bcf595b0513bce59ca4cddaf7f7a8812b897112125a3c1a2edd523`
Local text: `storage/corpus/paper-text/cvpr2026-main-paper-2daa939d21bcf595b0513bce59ca4cddaf7f7a8812b897112125a3c1a2edd523-42f77ab908d1.txt`

- **VGGDrive: Empowering Vision-Language Models with Cross-View Geometric Grounding for Autonomous Driving**
Paper ID: `paper:7d6756e5d4d9723c9697e538c5a3d815972609a0648499299b318e2e5bc0f21f`
Unit ID: `paper_abstract:7d6756e5d4d9723c9697e538c5a3d815972609a0648499299b318e2e5bc0f21f`
Local text: `storage/corpus/paper-text/cvpr2026-main-paper-7d6756e5d4d9723c9697e538c5a3d815972609a0648499299b318e2e5bc0f21f-3315c3769997.txt`

- **PixDLM: A Dual-Path Multimodal Language Model for UAV Reasoning Segmentation**
Paper ID: `paper:764de4ce77e718b2d1e0feff326ae2a39448b8c91a5034eb6ccf452b05f03fd8`
Unit ID: `paper_abstract:764de4ce77e718b2d1e0feff326ae2a39448b8c91a5034eb6ccf452b05f03fd8`
Local text: `storage/corpus/paper-text/cvpr2026-main-paper-764de4ce77e718b2d1e0feff326ae2a39448b8c91a5034eb6ccf452b05f03fd8-94366d36b267.txt`

- **VLM4RSDet: Collaborative Optimization with Vision-Language Model for Enhancing Remote Sensing Object Detection**
Paper ID: `paper:ad48515fa30051722cc53075d47f9f2863f64121eb89fe975a5a3edbeca483d1`
Unit ID: `paper_abstract:ad48515fa30051722cc53075d47f9f2863f64121eb89fe975a5a3edbeca483d1`
Local text: `storage/corpus/paper-text/cvpr2026-main-paper-ad48515fa30051722cc53075d47f9f2863f64121eb89fe975a5a3edbeca483d1-b3c29ed40118.txt`

### Talks and transcript artifacts

- **Sim-Scale: Learning to Drive via a Real-World Simulation at Scale**, Ho Chen
Unit: `event_media_caption:7yopMOFDlFQ:segment:00014`
Caption artifact: `storage/download-corpus/event-media/captions/7yopMOFDlFQ.en.vtt`

- **World-Lens: Full-Spectrum Evaluations of Driving World Models**, Lindon
Unit: `event_media_caption:yt-organizer-channels-20260917-caption:TeGwJLExWpY:segment:00069`
Transcript: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/TeGwJLExWpY.json`

- **Opening Keynote: Cooperative Perception and Digital Twins for Autonomous Driving**, Walter Watima
Unit: `event_media_caption:yt-organizer-channels-20260917-caption:OZNlhfIKoec:segment:00011`
Transcript: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/OZNlhfIKoec.json`

- **Waymo world-model discussion**
Unit: `event_media_caption:yt-organizer-channels-20260917-caption:8MgX61rXzU4:segment:00005`
Transcript: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/8MgX61rXzU4.json`

- **Waymo lessons from autonomous operation at scale**
Unit: `event_media_caption:yt-organizer-channels-20260917-caption:T8Z1Og8S_Xs:segment:00000`
Transcript: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/T8Z1Og8S_Xs.json`

- **Challenge Summary: Multimodal Semantic Segmentation**, 4th Workshop on Maritime Computer Vision
Unit: `event_media_caption:yt-organizer-channels-20260917-caption:RjE87W3xqg8:segment:00035`
Transcript: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/RjE87W3xqg8.json`

### Research and synthesis records

- Research ID: `cvpr2026-live-production:11_realworld_domain_deployment:4fbbc728acd1`
- Query plan: `analysis/provenance/query_plans/11_realworld_domain_deployment.json`
- Topic extraction: `storage/extractions/cvpr2026-live-production/llm-full-read/by-topic/11_realworld_domain_deployment.json`
- Full-read receipt: `storage/workflow-runs/cvpr2026-live-production/14A-llm-full-read-extraction-receipt.json`
- Topic reconciliation: `analysis/topic_reconciliations/11_realworld_domain_deployment.md`
- Paper summary: `analysis/exhaustive_summaries/11_realworld_domain_deployment__papers.md`
- Transcript summary: `analysis/exhaustive_summaries/11_realworld_domain_deployment__transcripts.md`
- Reference ledger: `analysis/topic_reference_ledgers/11_realworld_domain_deployment.json`
- Validation record: `analysis/topic_reference_validation/11_realworld_domain_deployment.json`

### Web and project resources

- UniPR project: `https://xingyoujun.github.io/unipr`
- Supplemental matched research: **Synthetic Counterfactual World Models for Multimodal Spatial Reasoning in Low-Resource 3D Domains** — `https://openreview.net/forum?id=9N0DmqB0XV`

## Cross-References

- **Foundation Models for Autonomous Driving** workshop, including cooperative perception, digital twins, simulation, VLA systems, and world-model evaluation.
- **4th Workshop on Maritime Computer Vision**, especially multimodal color–thermal–LiDAR segmentation under changing illumination.
- **EarthVision** workshop material on building-outline extraction and geospatial model adaptation.
- `analysis/deep_dive_topics/11_realworld_domain_deployment__dd01_how_are_researchers_diagn__global.md` — driving diagnosis, causal confusion, and safety evaluation.
- `analysis/deep_dive_topics/11_realworld_domain_deployment__dd02_how_is_3d_gaussian_splatt__global.md` — Gaussian Splatting and real-world simulation.
- `analysis/deep_dive_topics/11_realworld_domain_deployment__dd03_how_are_geospatial_founda__global.md` — geospatial foundation models and modality heterogeneity.
- `analysis/deep_dive_topics/11_realworld_domain_deployment__dd04_why_are_training_free_zer__global.md` — training-free and zero-shot industrial methods.
- `analysis/deep_dive_topics/11_realworld_domain_deployment__dd05_how_are_onboard_edge_proc__global.md` — onboard and edge processing.
- Corresponding `__heuristic.md` deep dives for each of the five questions, which are useful for checking local-evidence coverage and identifying unsupported global claims.
- Related technical themes visible in the source pack: open-vocabulary detection, multimodal foundation models, 3D reconstruction, world models, efficient VLM inference, weakly supervised segmentation, and evidence-grounded multimodal reasoning.

## Recommendations

1. **Make the driving evaluation crisis the lead narrative.** The strongest cross-source agreement is not that one end-to-end architecture has won, but that binary collision counts, open-loop video quality, and plausible chain-of-thought are inadequate safety evidence. Pair World-Lens with the Composite Collision Metric and VLA faithfulness work in the deck.

2. **Show a three-stage world-model diagram.** Organize Sim-Scale, DLWM, and GenieDrive as: real-scene capture or reconstruction; geometry-conditioned generation; functional closed-loop evaluation. This avoids presenting generative driving work as a collection of visually impressive videos.

3. **Separate perception benchmarks from policy claims.** nuScenes and Argoverse 2 results should support claims about 3D detection and alignment only. Do not allow mAP improvements to stand in for trajectory safety, intervention robustness, or calibrated uncertainty.

4. **Frame remote sensing around heterogeneity rather than generic “foundation models for Earth.”** Contrast model-weight integration in GeoSANE, SAR specialization in FUSAR-GPT, temporal embedding in TESSERA, and training-free contextual inference in ConInfer. The slide-level message should be that each method addresses a different source of domain mismatch.

5. **Verify the modality-selection attribution before publication.** The reconciliation’s TerraScope context and the supplied EarthVision paper record do not align cleanly. Locate the primary paper and its ablation before repeating the claim that test-time modality selection yields no improvement.

6. **Reproduce the DINOv2-plus-PCA anomaly baseline under deployment constraints.** Evaluate full precision and target quantization side by side, reporting feature drift, anomaly ranking stability, threshold migration, false-positive rate, latency, and memory—not just average anomaly accuracy.

7. **Add missing-modality tests to multimodal product evaluations.** RGB–infrared, camera–LiDAR, and maritime color–thermal–LiDAR systems should be tested under dropout, misregistration, delay, saturation, and weather-specific corruption.

8. **Treat unknown-label generation as a human-in-the-loop workflow.** For open-world remote sensing and LiDAR anomalies, measure whether generated labels are stable enough for analyst confirmation and ontology updates. Free-form semantic plausibility is not sufficient.

9. **Prioritize full-paper verification where the pack contains only abstracts or transcript summaries.** In particular, extract exact benchmark tables and ablations for World-Lens, Composite Collision Metric, VLA faithfulness, ConInfer, PixDLM/DRSeg, VLM4RSDet, the building-outline work, and the industrial anomaly baseline before using numerical claims externally.

## Questions For Further Investigation

- How strongly do World-Lens scores and severity-aware collision metrics correlate with real closed-loop policy failures rather than simulator-specific artifacts?

- What exact counterfactual protocol produces the reported sub-50% VLA reasoning fidelity, and is fidelity predictive of trajectory quality or safety?

- Do Gaussian Splatting and 4D occupancy world models preserve rare-agent behavior and sensor physics, or primarily static scene geometry and visual appearance?

- Can synthetic-to-real evaluation measure whether a simulator preserves the ranking of competing driving policies, not merely their absolute benchmark scores?

- Which nuScenes and Argoverse 2 categories benefit most from semantic-guided expert distillation and 2D-guided cross-modal alignment, particularly in the long tail?

- What training data or teacher-model access does GeoSANE require, and how does it handle contradictory representations inherited from different geospatial foundation models?

- Which primary source supports the modality-selection finding attributed to the TerraScope context, and what modalities, datasets, and ablations were used?

- How are prompt-free unknown labels evaluated for correctness, granularity, consistency, and compatibility with an existing geospatial ontology?

- Does ModelNet-based anomaly insertion transfer to realistic LiDAR hazards with different reflectance, sparsity, occlusion, and motion characteristics?

- What DRSeg task definitions, splits, and metrics distinguish UAV reasoning segmentation from conventional language-conditioned segmentation?

- Under what normal-sample counts and industrial datasets does DINOv2 plus PCA outperform specialized anomaly methods, and how sensitive is it to production drift?

- How much of the reported edge degradation comes from quantization precision, calibration data, operator implementation, or accelerator-specific numerical behavior?

- Does metric-guided block skipping allocate more compute to genuinely difficult or safety-critical inputs, and how does its tail latency compare with fixed-depth inference?

- What is the cost–benefit boundary at which infrared, LiDAR, polarization, or infrastructure sensing produces more operational value than improving a camera-only model?

- The local corpus lacks verified end-to-end evidence for neuromorphic spacecraft pose-estimation deployment. Which hardware demonstrations, if any, can close that gap without relying on theoretical or non-local claims?
