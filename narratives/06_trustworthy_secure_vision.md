# Trust, Safety, Security, Provenance, and Adversarial Robustness
Status: deep-narrative-v1

## Executive Summary

The conference evidence points to a change in what “trustworthy vision” means. The field is moving beyond isolated detectors and static safety filters toward layered assurance spanning training data, representations, inference-time behavior, generated media, and human oversight. This change is being driven less by a single breakthrough than by accumulating evidence that apparently successful interventions—concept erasure, watermarking, jailbreak filtering, post-hoc explanation, or benchmark-level robustness—often fail when an adversary changes modality, viewpoint, temporal structure, or query strategy.

Machine unlearning is the clearest example. SALMUBench reframes forgetting as removal of sensitive *associations*, rather than only classes or samples, and reports failure modes at both ends: insufficient forgetting and excessive collateral erasure. Work on open-vocabulary detectors and stable vision-language alignment attempts to preserve retained capabilities through geometric constraints or alignment-aware objectives. Yet TINA, RUB, and pH-Strips collectively challenge the premise that low response rates to ordinary prompts constitute verified deletion. In particular, the reported recovery of erased diffusion concepts through text-free latent-noise inversion suggests that some methods suppress access pathways without eliminating the underlying visual knowledge. The operational distinction is crucial: policy compliance requires resistance to adaptive recovery, not merely failure under the prompt templates used during unlearning.

The adversarial surface has also expanded from bounded image perturbations to temporal, physical, agentic, and model-supply-chain attacks. The source pack includes video-driven jailbreaks, indirect prompt injection against multimodal agents, indoor-lighting attacks on vision-and-language navigation, targeted black-box attacks designed to survive diffusion processing, backdoors in dynamic visual-prompt architectures, and viewpoint-specific attacks on 3D Gaussian Splatting. Defenses are becoming correspondingly structural: null-space safety steering, micro-regional adversarial training, curvature and feature-manifold regularization, multi-view test-time correction, energy-guided inference, and formal verification. Nevertheless, the evidence is fragmented across threat-specific demonstrations; there is not yet a common evaluation regime showing that one defense remains effective across adaptive attacks, modalities, and transformations.

Provenance is undergoing a parallel transition from after-the-fact fake detection to a mixed stack of attribution, watermarking, ownership verification, and proactive data protection. SWIFT uses sliding-window reconstruction for few-shot, training-free generated-video attribution; CSF fingerprints text-to-image systems from black-box compositional behavior; NSGuard and Echoes of Ownership embed ownership signals into models or multimodal systems. At the same time, RAVEN and the PECCVAI discussion show why provenance cannot be reduced to a watermark-presence test: visual paraphrasing, model adaptation, and novel-view synthesis can erase or bypass marks. The strongest field-level conclusion is therefore not that trust has been solved, but that trustworthy deployment must combine preventive controls, provenance signals, open-world monitoring, adversarial evaluation, and mechanisms for abstention or human intervention.

## Key Findings

- **Unlearning is increasingly evaluated as a security property, not simply as an optimization objective.** SALMUBench tests sensitive association-level multimodal unlearning, while RUB explicitly evaluates adversarial recovery of residual knowledge. pH-Strips supplies a deliberately simple diagnostic baseline against which more elaborate forgetting claims can be compared. Sources: *SALMUBench: A Benchmark for Sensitive Association-Level Multimodal Unlearning* (`paper:5f85...`), *RUB: Evaluating Residual Knowledge in Unlearned Models* (`paper_abstract:openaccess.thecvf.com_CVPR2026_workshops_MUV_cvf_a6d19e...`), and *pH-Strips for Selective Forgetting* (`paper:7a3d...`).

- **The main unresolved unlearning problem is “concept revival.”** TINA reportedly regenerates supposedly erased diffusion concepts through text-free latent-noise inversion. This supports the interpretation that some methods break ordinary text-to-image access while leaving recoverable visual representations in the model. Source: TINA (`paper_abstract:3923442b1805749aa014cd2d314e5830956306a2d9fb64ed8ab92abc14408bda`), as reconciled with SALMUBench, RUB, and the unlearning deep dives.

- **Utility preservation has become inseparable from deletion quality.** *Unlearning without Forgetting* applies geometrically constrained removal to open-vocabulary detectors, while SineProject focuses on preserving stable vision-language alignment. Their shared premise is that indiscriminate parameter modification can make a model reject benign concepts or damage cross-modal alignment even when forgetting appears successful. Sources: `paper:8b9400...` and `paper:12ae781...`.

- **Multimodal jailbreaks are becoming temporal and agentic.** The reconciled evidence reports that video-driven prompting can outperform image-based attacks against system-level safety instructions. ARGUS addresses indirect multimodal prompt injection, including malicious content encountered by an agent during planning rather than supplied directly by the user. Sources: video-driven jailbreak evidence (`paper_abstract:a9577a...`; associated transcript evidence) and ARGUS (`speech_transcript:yt-organizer-channels-20260917-caption_kEumXk-Xfb4:segment:00017`).

- **Defenses are moving from scalar refusal thresholds to representation-space intervention.** *Principled Steering via Null-space Projection* separates safety steering from utility-bearing directions; SafeLogo uses micro-regional adversarial training; the energy-guided defense acts at test time; and the robustness-geometry paper jointly targets loss curvature and feature-manifold alignment. Sources: `paper:379e21...`, `paper:d6c450...`, `paper:a1489f...`, and `paper:7edb67...`.

- **Physical and embodied attacks invalidate purely digital threat models.** The indoor-lighting attack studies black-box environmental manipulation of vision-and-language navigation. A separate workshop contribution demonstrates view-specific hidden content against 3D Gaussian Splatting, and ADT3 addresses stealthy attacks on point clouds. Sources: *Shedding Light on VLN Robustness* (`paper:0532ed...`), SPAR-3D talk segment (`event_media_caption:yt-organizer-channels-20260917-caption:TMYRyenVdtg:segment:00052`), and ADT3 talk evidence (`event_media_caption:2EN2lWkd4Os:segment:00001`).

- **Robustness evaluation is broadening beyond imperceptible perturbations.** PureProof asks whether targeted black-box attacks survive diffusion transformations; MAC aggregates augmented views with corruption-aware weighting; and a formal-verification talk addresses large-amplitude perturbations in a runway-classification example. Sources: `paper:73687f...`, `paper_abstract:8d02e3...`, and `event_media_caption:2B403Y4YPQg:segment:00009`.

- **Open-world reliability is being modeled at multiple semantic scales.** UNI-OOD unifies object- and image-level detection through cross-context attentive vision-language modeling. *Mind the Way You Select Negative Texts* identifies negative-text selection and distance consistency as central to VLM-based OOD detection. Sources: `paper:3a9b3f...` and `paper:aaef09...`.

- **Provenance is becoming attribution-oriented rather than merely authenticity-oriented.** SWIFT attributes generated video using few-shot, training-free sliding-window reconstruction; CSF fingerprints fine-tuned text-to-image models through black-box compositional semantics; NSGuard and Echoes of Ownership seek durable copyright evidence. Sources: `paper:6a2a67...`, `paper_abstract:e1a8d8...`, `paper_abstract:cvf_findings_cvf_5ddd...`, and `paper_abstract:30a62c...`.

- **Watermark robustness remains an arms race.** Null-space and optical watermarking seek persistence through model adaptation or capture, but RAVEN and PECCVAI identify removal routes through novel-view synthesis and visual paraphrasing. No evidence in the supplied excerpts establishes a watermark that is simultaneously imperceptible, durable across these transformations, and resistant to an adaptive attacker.

- **Trustworthy explanation is shifting toward intervention and mechanism.** Attention-imbalance rectification targets object hallucinations inside LVLM attention dynamics; adaptive causal reasoning is proposed for medical VLMs; and Faithful Concept Traces uses sparse representations to decompose decisions. These approaches treat explanations as properties to validate against model behavior, rather than fluent rationales to accept at face value. Sources: `proceedings_paper:cvf_findings:cvf_c518...`, `proceedings_paper:cvf_findings:cvf_b4ad...`, and `event_media_caption:yt-organizer-channels-20260917-caption:qn0L2Im6OwA:segment:00081`.

## Detailed Analysis

### Unlearning Has Shifted From Forgetting Scores to Adversarial Non-Recoverability

The unlearning papers expose a mismatch between what many algorithms optimize and what privacy, copyright, or safety policies actually require. A conventional evaluation can ask whether a model stops returning a target concept under a known prompt, whether target-class accuracy falls, and whether retained-task accuracy remains acceptable. A security-oriented evaluation instead asks whether the concept can be recovered through paraphrases, alternative modalities, latent optimization, feature probing, or downstream adaptation. The latter standard is much harder and is the one increasingly reflected in this corpus.

SALMUBench makes an important conceptual move by evaluating *sensitive associations* in contrastively trained multimodal encoders. In systems such as CLIP, the unwanted information may not be a self-contained class; it can be a relation between a person, attribute, visual pattern, or textual descriptor. Removing one embedding association without disturbing semantically adjacent associations is therefore a localized representation-editing problem. The benchmark’s reported failure modes—failure to forget and over-generalized forgetting—show why ordinary retain/forget averages are insufficient. A model may appear compliant while preserving the association under nearby prompts, or may achieve stronger deletion by suppressing an overly broad semantic neighborhood.

*Unlearning without Forgetting* extends this problem to large-scale open-vocabulary detectors. Such detectors inherit cross-modal knowledge from web-scale pretraining, and their categories are not confined to a closed classifier head. The proposed response is geometrically constrained unlearning intended to modify the target concept while reducing interference with retained concepts. SineProject attacks the same preservation problem from the perspective of vision-language alignment: forgetting unsafe or private information should not destabilize the alignment that supports benign multimodal behavior. SafetyBPO, in the text-to-image setting, uses bidirectional preference optimization to suppress harmful content while preserving semantic fidelity. Collectively, these methods indicate that selective deletion is becoming a constrained representation-engineering task rather than simple negative fine-tuning.

The strongest challenge comes from recovery-oriented evaluation. TINA reportedly uses text-free latent-noise inversion to regenerate forbidden visual content from an erased diffusion model. Because the recovery does not depend on the original prohibited text route, it suggests that the intervention may have disconnected the prompt from the concept without removing the generative capacity itself. RUB formalizes the same concern as a benchmark for residual knowledge under adversarial recovery. pH-Strips provides a fast diagnostic baseline, useful precisely because complex unlearning methods can look persuasive without being compared against simple controls.

The field-level interpretation should remain disciplined. The available excerpts do not establish that all unlearning methods merely obscure knowledge, nor do they expose comparable numerical results across SALMUBench, RUB, TINA, and the open-vocabulary detector work. They do establish that “the model no longer answers the original query” is not a defensible certificate of deletion. Future claims need separate measurements for ordinary accessibility, adversarial recoverability, downstream relearning, retained utility, and semantic collateral damage.

### The Threat Surface Now Includes Time, Context, the Physical World, and the Model Supply Chain

The security literature in the pack no longer treats a single perturbed image as the canonical adversarial object. Temporal media can distribute an instruction across frames or exploit aggregation behavior. Agentic systems can ingest hostile content from websites, comments, tools, or observations. Embodied systems can be attacked by modifying illumination rather than pixels. Model components, prompts, and adaptation pipelines can carry backdoors. This expansion matters because a defense validated against one input channel may not even observe the decisive signal in another.

The reconciliation identifies video-driven prompting as materially more effective than image-based attacks against multimodal safety instructions. The likely security significance is not simply that video provides more pixels. Temporal inputs create more opportunities to fragment, repeat, stage, or contextually disguise an instruction, and safety layers may evaluate frames or clips differently from the core model. TEAR, described in the transcript evidence as temporal-aware automated red teaming for text-to-video models, reinforces the need for sequence-level attack generation and evaluation rather than framewise moderation.

Agentic indirect prompt injection changes the trust boundary more fundamentally. ARGUS addresses attacks in which malicious instructions are embedded in environmental content encountered by an agent, such as web material used during planning. The system must distinguish user intent and system policy from untrusted observations even when all three are represented in a shared multimodal context. A static refusal classifier at the final output is too late if the injected content has already altered tool selection or planning. Effective defenses therefore need provenance-aware context separation, instruction hierarchy enforcement, and monitoring of intermediate actions.

Embodied attacks show that “natural-looking” is not synonymous with benign. *Shedding Light on VLN Robustness* presents a black-box indoor-lighting attack on vision-and-language navigation agents. Illumination is a physically meaningful environmental variable, not merely an additive pixel norm. An attacker who can alter lighting may shift perception repeatedly along a navigation trajectory while preserving plausible scene appearance. The work is important because it challenges evaluations that assume independent, static observations and fixed sensor conditions.

The 3D evidence broadens the problem again. A SPAR-3D talk describes black-box, viewpoint-specific adversarial content in 3D Gaussian Splatting: hidden content is exposed only from selected views. ADT3 similarly emphasizes stealth and data quality in point-cloud attacks. These examples imply that safety inspection from a small set of canonical camera positions cannot certify a 3D asset. The source pack, however, contains more attack demonstrations than mature 3D defenses, so it would be premature to claim a settled methodology for secure neural rendering.

Backdoors complete the threat model by moving the attack upstream. BadVLM targets efficient and resilient LVLM backdoors; VIPER targets dynamic visual-prompt architectures through “functional fusion”; the backdooring talk discusses triggers such as patches or logos and highlights consequences in medical diagnosis. These attacks cannot be addressed solely through input purification because the malicious behavior is encoded in the model or adaptation component. They require supply-chain controls, model-difference analysis, trigger discovery, and evaluation after fine-tuning or prompt-module replacement.

### Robustness Methods Are Becoming Structural, but Their Guarantees Remain Threat-Model Bound

Several papers attempt to make defenses less dependent on detecting a specific attack signature. *Principled Steering via Null-space Projection for Jailbreak Defense in Vision-Language Models* uses null-space projection to steer behavior while minimizing interference with capabilities that should be retained. The underlying idea is attractive: if safety-relevant intervention directions can be separated from utility-bearing directions, the system may avoid the excessive refusals or general capability loss associated with blunt steering. The unresolved issue is whether the estimated null space remains stable across models, tasks, and adaptive attackers.

SafeLogo takes a more localized approach, converting logo regions into defensive surfaces through micro-regional adversarial training. This is an example of proactive environmental defense: a recurring visual element is trained to resist or counter jailbreak behavior. It also exposes a deployment tension. A localized shield may be useful where the defender controls branded assets, but it does not by itself secure arbitrary visual inputs, and an adaptive attacker can potentially crop, replace, obscure, or transform the defended region.

*The Geometry of Robustness* addresses the familiar three-way trade-off among in-distribution performance, out-of-distribution behavior, and adversarial robustness. Its method jointly optimizes loss-landscape curvature and feature-manifold alignment during VLM fine-tuning. This reflects a broader mechanistic hypothesis: robust models should not only classify perturbed examples correctly, but also occupy flatter optimization regions and preserve a coherent representation geometry. The source excerpts do not provide the numerical ablations needed to determine how much each component contributes or whether the improvement persists across attack families.

Test-time methods provide another layer. The energy-guided defense is framed as a provable test-time mechanism for LVLM robustness. MAC uses multiple augmented views and corruption-aware soft weighting so that CLIP can adapt its counterattack or correction to the observed input. ATAC and CLIPure, surfaced through paper matching, represent related augmentation and latent-purification directions. Test-time defenses are operationally appealing because they do not require full retraining, but they must be evaluated against adaptive attacks that differentiate through, approximate, or exploit the inference procedure. Their latency and query costs are also deployment variables that are not quantified in the supplied excerpts.

PureProof directly studies transformation-resistant attack practicality. Its black-box targeted examples are designed to remain effective through diffusion processing, challenging the assumption that generative purification automatically removes adversarial structure. RevINN, from a different security angle, uses an invertible network to create reversible adversarial examples that protect image data while retaining authorized usability. Together, these works show that transformations can serve either side: defenders may use them for purification or access control, while attackers optimize for persistence through those same transformations.

Formal verification remains the strongest form of claim but the narrowest in scope. One talk describes verification against large-amplitude perturbations using a safety-critical runway classifier and an open-source verification pipeline. This is significant because empirical attack testing cannot prove the absence of a counterexample. Yet certification only applies to the formalized model, input set, perturbation family, and property. The conference evidence therefore supports a layered strategy: formal guarantees where the operational property can be bounded, adversarial testing for realistic but non-formalizable transformations, and runtime monitoring for residual uncertainty.

### OOD Detection and Hallucination Control Are Converging on Representation Diagnostics

Open-world safety requires systems to identify inputs outside their competence, but the relevant “unknown” may occur at different scales. An image can be globally out of distribution while containing familiar objects, or it can be globally familiar while containing an anomalous object or region. UNI-OOD addresses this split through cross-context attentive vision-language modeling that unifies image-level and object-level OOD detection. The method’s significance is architectural: regional evidence and whole-image context are treated jointly rather than through independent detectors.

*Mind the Way You Select Negative Texts* focuses on a less visible but consequential design choice in VLM-based OOD systems: the negative textual concepts used to define “unknown.” Poor negatives can produce inconsistent distances in the joint embedding space, making OOD scores sensitive to prompt engineering rather than actual novelty. Pursuing distance consistency treats the textual reference set as part of the detector’s statistical specification. This is a reminder that language supervision does not eliminate calibration problems; it relocates some of them into prompt and semantic-space construction.

The “invisible gorilla effect” described in the reconciled transcript evidence presents a more fundamental concern: OOD systems can miss artifacts that are perceptually dissimilar because those artifacts align with high-variance latent directions. If so, semantic dissimilarity and embedding-space detectability may diverge. That failure mode should influence benchmark design. Evaluations need not only near-versus-far OOD categories, but also adversarially selected samples that exploit representation anisotropy and high-variance directions.

Hallucination mitigation is moving toward internal causal hypotheses rather than output-only filtering. *Mitigating Object Hallucinations in LVLMs via Attention Imbalance Rectification* attributes at least part of object hallucination to imbalanced attention and intervenes on that mechanism. *When Models Learn to Ask Why* applies adaptive causal reasoning to medical VLMs, where a fluent but unsupported diagnostic rationale is particularly dangerous. *A Causal Marriage between VLM and IRM* connects vision-language modeling with invariant risk minimization, seeking more stable reasoning under distribution shifts.

These works are directionally aligned with Faithful Concept Traces, which uses sparse autoencoders and concept-level traces to decompose model decisions. The key standard is not whether an explanation sounds plausible, but whether it is faithful under intervention: changing a purportedly causal feature should predictably change the decision, and irrelevant features should not. The source pack’s criticism of post-hoc heatmaps and its interest in B-cos-style inherently interpretable models and circuit tracing indicate a mechanistic turn. Still, neither a chain of thought nor an attention map should be treated as proof of causal faithfulness without intervention-based validation.

### Provenance Is Becoming a Layered Attribution System, Not a Binary Fake Detector

Generated-media security has traditionally emphasized classifying an artifact as real or fake. The conference evidence suggests a richer operational target: determine whether content is synthetic, identify the generating family or model, preserve evidence of ownership, and maintain that evidence after compression, editing, adaptation, or rendering into new views.

SWIFT addresses generated-video attribution through sliding-window reconstruction in a few-shot, training-free setting. Sliding windows are a natural response to temporal heterogeneity: different parts of a video may preserve generator-specific evidence with different strength, and long clips cannot always be treated as a single stationary sample. The few-shot and training-free framing also targets a realistic constraint—new generators appear faster than large attribution datasets can be collected. The supplied material does not expose the generator set, compression regimes, or numerical attribution results, so its practical coverage still requires direct-paper verification.

CSF takes black-box attribution to the model level. It uses compositional semantic fingerprinting to identify or detect potentially infringing fine-tuned text-to-image models through query access. This is distinct from artifact forensics: rather than asking whether one output is synthetic, it probes whether a model exhibits a behaviorally distinctive semantic signature. Such methods are relevant when weights are unavailable, but their evidentiary strength depends on fingerprint uniqueness, stability after fine-tuning, query efficiency, and resistance to deliberate obfuscation.

NSGuard and Echoes of Ownership embed ownership signals more proactively. NSGuard places robust watermarking signals in a parameter null space so that they can survive customized-generation fine-tuning. Echoes of Ownership uses adversarial-guided dual injection to create verifiable ownership triggers in multimodal large language models. NOWA similarly explores null-space optical watermarking for capture fingerprinting, while Anti-I2V and the synthetic-voice protection talk use adversarial perturbations to prevent unauthorized downstream generation or cloning. These methods invert the usual defensive chronology: they modify protected data or models before abuse occurs rather than attempting to recognize misuse afterward.

The counterevidence is equally important. RAVEN reports watermark erasure through novel-view synthesis, and PECCVAI is explicitly motivated by brittleness under visual paraphrasing. Model- or asset-level watermarks may also face adaptive fine-tuning, cropping, re-rendering, compression, or ensemble removal. The correct field-level interpretation is therefore an arms race, not a solved provenance layer. Durable provenance will likely require multiple partially independent signals—content credentials, model fingerprints, robust embedded marks, generation logs, and forensic detectors—rather than dependence on one invisible watermark.

Reactive forensics remains necessary, particularly where no proactive mark exists. The DGM4+ challenge emphasizes global scene inconsistency and common-sense reasoning rather than only local pixel artifacts. *Pixels Don’t Lie (But Your Detector Might)* focuses on whether deepfake explanations are grounded in visual evidence, bootstrapping an MLLM judge for reasoning supervision. *Decoupling Bias, Aligning Distributions* makes fairness an explicit objective in deepfake detection. These strands address three distinct failure modes: artifact detectors may not generalize to new generators, language explanations may rationalize unsupported decisions, and aggregate detection quality may conceal demographic disparities.

### High-Stakes Trust Requires Human-System Design, Not Only Better Model Scores

The medical, driving, navigation, and biometric evidence makes clear that trust is a system property. *When Models Learn to Ask Why* targets causal diagnostic reasoning; *OmniDrive-R1* uses reinforcement-driven, interleaved multimodal chain-of-thought for autonomous driving; AURA combines a vision-language agent with a human operator for real-world urban navigation. In each case, model output affects a sequence of decisions rather than a single classification.

AURA’s shared-autonomy framing is especially relevant to safety engineering. Human operation can create fatigue and reduced efficiency, while full autonomy leaves the model without a capable fallback when uncertainty rises. Shared autonomy attempts to allocate control dynamically. The key research question is not merely whether the agent improves average navigation, but whether it recognizes when to defer, communicates uncertainty in time for intervention, and avoids producing automation bias through confident but unreliable recommendations.

The biometric talk offers a parallel warning. Synthetic iris images, face morphs, and other presentation attacks have to be evaluated through operating curves rather than a single accuracy number because security depends on the acceptable balance between attack acceptance and legitimate-user rejection. The source summary mentions ROC analysis but does not include operating points or subgroup results. Product decisions should therefore avoid translating conference-level “high accuracy” claims into deployment readiness without threshold-specific evaluation.

Human-facing warnings also require behavioral validation. The reconciled T-Lens evidence describes a warning-label paradox, implying that labels can change user behavior in unintended ways. Trust interfaces should consequently be tested as interventions: whether users understand them, whether they become habituated, whether warnings increase indiscriminate distrust, and whether they improve decisions under realistic time pressure. Mechanistic model trust and human factors are complementary; neither compensates automatically for failure in the other.

## Slide Brief

1. **The Illusion of Erasure**
- Unlearning often blocks ordinary access without proving deletion.
- Anchor evidence: SALMUBench, TINA latent-noise inversion, RUB, pH-Strips.
- Visual seed: “suppressed route” versus “removed knowledge” diagram.

2. **The Threat Surface Escaped the Image**
- Progression: image perturbation → video jailbreak → indirect agent injection → lighting/3D/viewpoint attacks → model backdoors.
- Anchor evidence: video-driven jailbreaks, ARGUS, indoor-lighting VLN attack, SPAR-3D evidence, BadVLM/VIPER.
- Message: static input filters cover only one part of the attack chain.

3. **Defense Is Moving Into Representation Geometry**
- Null-space steering, micro-regional adversarial training, curvature/manifold alignment, multi-view test-time correction, energy guidance, formal verification.
- Message: structural methods are promising, but every guarantee remains tied to a threat model.

4. **Provenance Is a Stack, Not a Watermark**
- Attribution: SWIFT and CSF.
- Ownership: NSGuard, Echoes of Ownership, NOWA.
- Counterpressure: RAVEN and visual-paraphrasing attacks.
- Message: combine credentials, fingerprints, watermarks, logs, and forensic detection.

5. **From Plausible Explanations to Mechanistic Trust**
- Attention rectification, causal medical reasoning, invariant reasoning, and faithful concept traces.
- Message: explanations should be tested through intervention and decision impact, not judged by fluency.

## References And Sources

### Core papers and artifacts

- **SWIFT: Sliding Window Reconstruction for Few-Shot Training-Free Generated Video Attribution**
Extraction ID: `paper:6a2a675aee10c3879538359cff4130695db1f62330127c980335bddc7f32ada4`
Path: `storage/download-corpus/artifacts/paper_pdf/6a2a675aee10c3879538359cff4130695db1f62330127c980335bddc7f32ada4.pdf`

- **SALMUBench: A Benchmark for Sensitive Association-Level Multimodal Unlearning**
Extraction ID: `paper:5f85fbb91637a1f02fa64a0b140b9f6a51e7275657fd34b732eb5cc28f0a4b56`
Path: `storage/download-corpus/artifacts/paper_pdf/5f85fbb91637a1f02fa64a0b140b9f6a51e7275657fd34b732eb5cc28f0a4b56.pdf`
Project resource: `http://cvc-mmu.github.io/salmubench`

- **Unlearning without Forgetting: Securely Removing Targeted Concepts from Large-Scale Vision-Language Open-Vocabulary Detectors**
Extraction ID: `paper:8b9400fc500b2fd792ed52d33d2d7442ac505fe1478a0eaa99339c349e98f68d`
Path: `storage/download-corpus/artifacts/paper_pdf/8b9400fc500b2fd792ed52d33d2d7442ac505fe1478a0eaa99339c349e98f68d.pdf`

- **SineProject: Machine Unlearning for Stable Vision-Language Alignment**
Extraction ID: `paper:12ae7814f45e6c26eaa13f7f296307ff81d7eec9ae6e63c5435ea19aa9a0d25a`
Path: `storage/download-corpus/artifacts/paper_pdf/12ae7814f45e6c26eaa13f7f296307ff81d7eec9ae6e63c5435ea19aa9a0d25a.pdf`

- **pH-Strips for Selective Forgetting: A Blunt but Fast Diagnostic Baseline for Machine Unlearning**
Extraction ID: `paper:7a3d68b15b20f63b882f7ca198c59327c8dc333245505355ef6a06b287602113`
Path: `storage/download-corpus/artifacts/paper_pdf/7a3d68b15b20f63b882f7ca198c59327c8dc333245505355ef6a06b287602113.pdf`

- **UNI-OOD: Unified Object- and Image-level Out-of-Distribution Detection via Cross-Context Attentive Vision-Language Modeling**
Extraction ID: `paper:3a9b3f18c49ea36aae971eb4eb207d1a1ba71e8db8c2c81b0743faf8a9361f33`
Path: `storage/download-corpus/artifacts/paper_pdf/3a9b3f18c49ea36aae971eb4eb207d1a1ba71e8db8c2c81b0743faf8a9361f33.pdf`

- **Mind the Way You Select Negative Texts: Pursuing the Distance Consistency in OOD Detection with VLMs**
Extraction ID: `paper:aaef09c6d7c3c295a5407e9cfb0d9ab04b1ee7481b12f5b9ffab11677f982a7a`
Path: `storage/download-corpus/artifacts/paper_pdf/aaef09c6d7c3c295a5407e9cfb0d9ab04b1ee7481b12f5b9ffab11677f982a7a.pdf`

- **Principled Steering via Null-space Projection for Jailbreak Defense in Vision-Language Models**
Extraction ID: `paper:379e21a014df63b3aaf006e28ff5f1aaab8d2a58e381bd7fb568110af3fd4adc`
Path: `storage/download-corpus/artifacts/paper_pdf/379e21a014df63b3aaf006e28ff5f1aaab8d2a58e381bd7fb568110af3fd4adc.pdf`

- **SafeLogo: Turning Your Logos into Jailbreak Shields via Micro-Regional Adversarial Training**
Extraction ID: `paper:d6c45086a174c3b6837220f437f1fa1bad67151c4da9b1a4b2df20afeb148187`
Path: `storage/download-corpus/artifacts/paper_pdf/d6c45086a174c3b6837220f437f1fa1bad67151c4da9b1a4b2df20afeb148187.pdf`

- **The Geometry of Robustness: Optimizing Loss Landscape Curvature and Feature Manifold Alignment for Robust Finetuning of Vision-Language Models**
Extraction ID: `paper:7edb677e3fc5f2fd767fcb02c5c86babdeaee6e0627399bed09face4534f15bd`
Path: `storage/download-corpus/artifacts/paper_pdf/7edb677e3fc5f2fd767fcb02c5c86babdeaee6e0627399bed09face4534f15bd.pdf`

- **A Provable Energy-Guided Test-Time Defense Boosting Adversarial Robustness of Large Vision-Language Models**
Extraction ID: `paper:a1489f946e90e45c82118685833018b0674c48fd0fc2e63444a28b58d2c2caac`
Path: `storage/download-corpus/artifacts/paper_pdf/a1489f946e90e45c82118685833018b0674c48fd0fc2e63444a28b58d2c2caac.pdf`

- **PureProof: Diffusion-Resistant Black-box Targeted Attack on Large Vision-Language Models**
Extraction ID: `paper:73687f9b888db1c51386b467860ab0979d650318c4e00c9ad6ba89393651932e`
Path: `storage/download-corpus/artifacts/paper_pdf/73687f9b888db1c51386b467860ab0979d650318c4e00c9ad6ba89393651932e.pdf`

- **Shedding Light on VLN Robustness: A Black-box Framework for Indoor Lighting-based Adversarial Attack**
Extraction ID: `paper:0532ed1ecbe390ded9c3680fbe2866a14f3c4a582992955c78ab643fc4dc9a8a`
Path: `storage/download-corpus/artifacts/paper_pdf/0532ed1ecbe390ded9c3680fbe2866a14f3c4a582992955c78ab643fc4dc9a8a.pdf`

- **Mitigating Object Hallucinations in LVLMs via Attention Imbalance Rectification**
Extraction ID: `proceedings_paper:cvf_findings:cvf_c518569a4822f050b357`
Path: `storage/papers/proceedings/cvf_findings/cvf_c518569a4822f050b357.pdf`

- **When Models Learn to Ask Why: Adaptive Causal Reasoning for Trustworthy Medical Vision-Language Models**
Extraction ID: `proceedings_paper:cvf_findings:cvf_b4ad901cd2e0ae7a2fab`
Path: `storage/papers/proceedings/cvf_findings/cvf_b4ad901cd2e0ae7a2fab.pdf`

- **OmniDrive-R1: Reinforcement-driven Interleaved Multi-modal Chain-of-Thought for Trustworthy Vision-Language Autonomous Driving**
Extraction ID: `proceedings_paper:cvf_findings:cvf_867b284f76f86707276e`
Path: `storage/papers/proceedings/cvf_findings/cvf_867b284f76f86707276e.pdf`

- **Pixels Don’t Lie (But Your Detector Might): Bootstrapping MLLM-as-a-Judge for Trustworthy Deepfake Detection and Reasoning Supervision**
Extraction ID: `paper:d0ae0d853c80fff31a117b1b990ef108bb54c1fadc7416e65acdfb9e9e56c4de`
Path: `storage/download-corpus/artifacts/paper_pdf/d0ae0d853c80fff31a117b1b990ef108bb54c1fadc7416e65acdfb9e9e56c4de.pdf`

- **Decoupling Bias, Aligning Distributions: Synergistic Fairness Optimization for Deepfake Detection**
Extraction ID: `paper:7609eeec426e7d63e2755886d8cf40998eb20378c595c7ca836368c352f3a7e0`
Path: `storage/download-corpus/artifacts/paper_pdf/7609eeec426e7d63e2755886d8cf40998eb20378c595c7ca836368c352f3a7e0.pdf`

- **AURA: Multi-modal Shared Autonomy for Urban Navigation**
Extraction ID: `paper:32b93b6bdce12515d8d0c5a479e2c463af7c2a0803bae38aa200725f913cca85`
Path: `storage/download-corpus/artifacts/paper_pdf/32b93b6bdce12515d8d0c5a479e2c463af7c2a0803bae38aa200725f913cca85.pdf`
Project resource: `https://vail-ucla.github.io/aura/`

### Full-read paper and transcript evidence

- **CSF: Black-box Fingerprinting via Compositional Semantics for Text-to-Image Models**
Paper ID: `paper:e1a8d8035d8b221ea623d0fbc3d82ec5573d3096591c8ab0829d159d46c76436`
Unit ID: `paper_abstract:e1a8d8035d8b221ea623d0fbc3d82ec5573d3096591c8ab0829d159d46c76436`
Path: `storage/corpus/paper-text/cvpr2026-main-paper-e1a8d8035d8b221ea623d0fbc3d82ec5573d3096591c8ab0829d159d46c76436-1887c9e37950.txt`

- **NSGuard: Null-Space Guided Robust Watermarking for Data Copyright Protection in Customized Generation**
Paper ID: `proceedings_paper:cvf_findings:cvf_5ddd30081add33a7ab08`
Unit ID: `paper_abstract:cvf_findings_cvf_5ddd30081add33a7ab08`
Path: `storage/papers/proceedings/cvf_findings/text/proceedings-cvf_findings-cvf_5ddd30081add33a7ab08-84a66b50fd2b.txt`

- **Echoes of Ownership: Adversarial-Guided Dual Injection for Copyright Protection in MLLMs**
Paper ID: `paper:30a62c6df44e279a93983f7f5a0c551abc793c17e1aa4deb11f7536aceb29c06`
Unit ID: `paper_abstract:30a62c6df44e279a93983f7f5a0c551abc793c17e1aa4deb11f7536aceb29c06`
Path: `storage/corpus/paper-text/cvpr2026-main-paper-30a62c6df44e279a93983f7f5a0c551abc793c17e1aa4deb11f7536aceb29c06-4fe5301e2d78.txt`

- **RUB: Evaluating Residual Knowledge in Unlearned Models**
Paper ID: `workshop_paper:openaccess.thecvf.com/CVPR2026_workshops/MUV:cvf_a6d19e20050503944f7b`
Unit ID: `paper_abstract:openaccess.thecvf.com_CVPR2026_workshops_MUV_cvf_a6d19e20050503944f7b`
Path: `storage/workshops/papers/openaccess-thecvf-com_cvpr2026_workshops_muv/text/cvpr2026-workshop-openaccess-thecvf-com_cvpr2026_workshops_muv-cvf_a6d19e20050503944f7b-18c3b3ed4173.txt`

- **Faithful Concept Traces for Explaining Neural Network Decisions**
Unit ID: `event_media_caption:yt-organizer-channels-20260917-caption:qn0L2Im6OwA:segment:00081`
Path: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/qn0L2Im6OwA.json`

- **Realistic Simulation as a Lens to Discover Computer Vision Vulnerabilities**
Unit ID: `event_media_caption:yt-organizer-channels-20260917-caption:TMYRyenVdtg:segment:00052`
Workshop: SPAR-3D
Path: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/TMYRyenVdtg.json`

- **Proactive Protection Against Synthetic Voice Cloning**
Unit ID: `event_media_caption:5BlpfZ1MVBE:segment:00043`
Workshop: Synthetic & Adversarial ForEnsics
Path: `storage/download-corpus/event-media/captions/5BlpfZ1MVBE.en.vtt`

- **DGM4+ Global Scene Inconsistency Detection Challenge Overview**
Unit ID: `event_media_caption:r7-caption-recovery:DFr8UZkH29A:segment:00075`
Path: `storage/transcription-ocr/cvpr2026/r7-caption-recovery/captions/DFr8UZkH29A.en.vtt`

### Research and validation records

- Research ID: `cvpr2026-live-production:06_trustworthy_secure_vision:e1e3a6eabcf3`
- Query plan: `analysis/provenance/query_plans/06_trustworthy_secure_vision.json`
- Topic reconciliation: `analysis/topic_reconciliations/06_trustworthy_secure_vision.md`
- Paper summary: `analysis/exhaustive_summaries/06_trustworthy_secure_vision__papers.md`
- Transcript summary: `analysis/exhaustive_summaries/06_trustworthy_secure_vision__transcripts.md`
- Reference ledger: `analysis/topic_reference_ledgers/06_trustworthy_secure_vision.json`
- Full-read topic extraction: `storage/extractions/cvpr2026-live-production/llm-full-read/by-topic/06_trustworthy_secure_vision.json`
- Full-read receipt: `storage/workflow-runs/cvpr2026-live-production/14A-llm-full-read-extraction-receipt.json`
- Receipt SHA-256: `10aa2c415ddb5560e8745043c48e00cd2d6e9ec01a1e13607c342776850c2765`
- Topic extraction SHA-256: `317fcee694641a22fd537d0d69e2ab4e9781cbd8271db0040678438da4bae241`

## Cross-References

Related analysis documents visible in the source pack include:

- `analysis/deep_dive_topics/06_trustworthy_secure_vision__dd01_are_current_concept_erasure__global.md`
- `analysis/deep_dive_topics/06_trustworthy_secure_vision__dd01_are_current_concept_erasure__heuristic.md`
- `analysis/deep_dive_topics/06_trustworthy_secure_vision__dd02_how_are_multimodal_jailbrea__global.md`
- `analysis/deep_dive_topics/06_trustworthy_secure_vision__dd02_how_are_multimodal_jailbrea__heuristic.md`
- `analysis/deep_dive_topics/06_trustworthy_secure_vision__dd03_is_the_field_shifting_from__global.md`
- `analysis/deep_dive_topics/06_trustworthy_secure_vision__dd03_is_the_field_shifting_from__heuristic.md`
- `analysis/deep_dive_topics/06_trustworthy_secure_vision__dd04_are_inherently_interpretabl__global.md`
- `analysis/deep_dive_topics/06_trustworthy_secure_vision__dd04_are_inherently_interpretabl__heuristic.md`
- `analysis/deep_dive_topics/06_trustworthy_secure_vision__dd05_how_do_human_behavioral_rea__global.md`
- `analysis/deep_dive_topics/06_trustworthy_secure_vision__dd05_how_do_human_behavioral_rea__heuristic.md`

Adjacent conference themes and workshops visible in the evidence include:

- Machine unlearning and residual-knowledge evaluation.
- Synthetic-media forensics, deepfake detection, and misinformation.
- Explainable AI for computer vision and mechanistic interpretability.
- Security, privacy, and adversarial robustness in 3D generative vision.
- Biometric identity and presentation-attack detection.
- Vision-language navigation, autonomous driving, and shared autonomy.
- Copyright protection, model fingerprinting, and robust watermarking.

## Recommendations

1. **Center the final deck on assurance failure modes rather than a catalog of methods.** The most coherent narrative is: suppressed knowledge can be recovered; static filters miss temporal and agentic attacks; watermarks can be removed; and plausible explanations may be unfaithful.

2. **Use TINA, SALMUBench, and RUB together.** SALMUBench supplies the association-level benchmark, TINA supplies a concrete recovery mechanism, and RUB supplies an adversarial residual-knowledge framing. This trio is stronger than presenting any one unlearning paper as representative of the field.

3. **Separate empirical robustness, certified robustness, and operational safety.** Do not place adversarial-training results, test-time defenses, and formal verification claims on a single undifferentiated leaderboard. Each supports a different assurance statement.

4. **Require adaptive evaluation for product adoption.** Test unlearning against latent recovery and downstream relearning; test watermarking against paraphrasing, re-rendering, fine-tuning, and novel views; test jailbreak defenses against temporal and indirect injection; test purification against attacks optimized through the purifier.

5. **Build provenance as a redundant stack.** Combine content credentials or signed generation logs with model fingerprints, robust embedded marks, and artifact-level forensic detection. No supplied source justifies relying on one provenance mechanism.

6. **Treat OOD detection as a deployment control, not a dashboard metric.** Product evaluation should connect OOD scores to abstention, escalation, or human takeover. Include object-level anomalies, representation-anisotropy failures, and physical environmental shifts.

7. **Demand intervention-based evidence for explanations.** Chains of thought, attention maps, and natural-language deepfake rationales should not be labeled faithful unless causal perturbations or mechanistic traces support them.

8. **Add a dedicated agentic-security evaluation lane.** It should isolate system instructions, user instructions, retrieved content, visual observations, and tool outputs; record which source changed the plan; and evaluate containment before irreversible actions.

9. **Follow up with the full papers before publishing quantitative comparisons.** The supplied excerpts establish methods and qualitative findings but do not expose enough tables, datasets, operating points, or ablations to support a numerical conference-wide ranking.

## Questions For Further Investigation

- What exact attack budgets, model families, and recovery criteria are used by TINA and RUB, and how do they compare with SALMUBench’s association-level measures?

- Can any current unlearning method resist both text-free latent inversion and rapid downstream relearning while preserving neighboring concepts and cross-modal alignment?

- How much of the reported advantage of video-driven jailbreaks comes from temporal composition, repeated exposure, clip preprocessing, or weaker video-specific safety training?

- Do null-space steering methods remain effective when attackers optimize against the projection itself, and how stable are their safety and utility subspaces across tasks?

- Are test-time defenses such as energy guidance and multi-view correction evaluated under fully adaptive attacks that account for augmentation, purification, or scoring?

- What properties are actually certified by the formal-verification pipeline, and how closely do its perturbation sets match the runway classifier’s operational environment?

- How do SWIFT and CSF behave under compression, editing, generator ensembles, model distillation, and deliberate fingerprint obfuscation?

- Can NSGuard, NOWA, or dual-injection ownership methods survive the novel-view and visual-paraphrasing attacks highlighted by RAVEN and PECCVAI without unacceptable perceptual cost?

- Which OOD benchmarks expose the reported “invisible gorilla” failure, and can distance-consistent negative texts or cross-context attention mitigate it?

- Do attention-imbalance rectification and causal reasoning reduce unsupported outputs under intervention, or primarily improve conventional hallucination and reasoning benchmarks?

- What standardized benchmark should cover indirect prompt injection across retrieved web content, images, video, tools, and long-horizon agent actions?

- The paper-matching artifact reuses some identifiers across multiple matched titles. Which matched-paper entries are true primary matches, and which are bibliographic references or matching artifacts requiring manual verification?

- Quantitative results, subgroup operating points, attack budgets, latency costs, and ablations are absent from the supplied excerpts for many papers. These should be extracted directly from the local PDFs before making deployment or comparative-performance claims.
