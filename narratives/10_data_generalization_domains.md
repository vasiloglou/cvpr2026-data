# Data Ecosystems, Generalization, and Learning Beyond Scale
Status: deep-narrative-v1

## Executive Summary

The conference evidence signals a shift from scale as the primary explanation for progress toward a systems view of generalization. In this view, a model’s behavior outside its training distribution is determined not simply by how much data it saw, but by how examples were generated, selected, labeled, balanced, aligned across modalities, and updated after deployment. Data is becoming an active control surface: it can be procedurally generated, filtered by difficulty, distilled into representative subsets, retrieved at inference time, or distributed across privacy-constrained institutions. “Learning beyond scale” therefore does not mean that model or corpus size no longer matters. It means that raw scale is an insufficient design principle once deployment introduces semantic novelty, geographic or temporal shift, long-tailed classes, non-IID clients, and evolving tasks.

Synthetic data makes this transition especially visible. The reconciled evidence distinguishes sample realism from distributional realism: a generator can produce individually convincing images while still omitting the variation, context, frequency structure, or hard negatives needed for transfer to real data. The resulting failure is not an argument against synthesis itself. It is an argument against generic synthesis optimized mainly for appearance. *Beyond Objects: Contextual Synthetic Data Generation for Fine-Grained Classification* instead conditions generation on class-agnostic contextual attributes, while *ChimeraLoRA* targets scarce and tail-class regions through multi-head LoRA-guided generation. Together with Jia Deng’s “data as programmable code” framing, these works reposition synthetic data as a task-designed intervention rather than a cheap substitute for scraped corpora.

Generalization is also moving from a one-time training objective to a post-deployment process. Test-time adaptation, source-free domain adaptation, continual learning, retrieval-based adaptation, and uncertainty-aware prompt tuning all attempt to repair a model under shift without restoring the original training pipeline. Yet the evidence also shows why naive adaptation is unsafe. Entropy minimization can reinforce confident mistakes; few-shot tuning can deepen attention sinks or fall into a “discriminability trap”; and open-set continual adaptation can collapse when domain shift and semantic novelty occur together. The emerging response is to impose structure on adaptation through reliability filtering, evidential uncertainty, domain-compensation prompts, Neural Collapse-inspired geometry, orthogonal subspaces, Bayesian distribution modeling, or retrieval of relevant demonstrations.

Finally, the data ecosystem is becoming institutional as well as algorithmic. Federated learning, black-box foundation models, medical benchmarks, remote-sensing models, and multimodal tabular systems must generalize across organizations that cannot freely pool data or expose model internals. Orthogonal transformations, parameter-efficient experts, differentially private optimization, and covariate-guided adapter fusion illustrate a broader principle: privacy, ownership, heterogeneity, and continual change are no longer external constraints on generalization. They are part of the learning problem itself. The practical consequence is that evaluation must expand beyond average in-distribution accuracy to cover distribution shift, open-set behavior, calibration, forgetting, privacy leakage, and downstream utility.

## Key Findings

- **Data quality is becoming an optimization variable rather than a preprocessing concern.** Jia Deng’s “Training AI Without Collecting Data” frames data as programmable code, while Jason Corso’s work on core-set selection and auto-label pruning treats example selection and label verification as explicit components of the learning algorithm.

- **The relevant unit of synthetic-data quality is the generated distribution, not the attractiveness of individual samples.** The topic deep dives identify high-frequency degradation, diversity collapse, and asymmetric real-to-synthetic versus synthetic-to-real transfer as recurring failure mechanisms. *Beyond Objects: Contextual Synthetic Data Generation for Fine-Grained Classification* provides the counterpoint: contextual, task-aware conditioning can make synthesis useful for fine-grained recognition.

- **Post-training gains attributed to reinforcement learning may partly be data-selection gains.** *Why Does RL Generalize Better Than SFT? A Data-Centric Perspective on VLM Post-Training* attributes the observed gap to RL’s implicit filtering toward medium-difficulty examples and proposes data-centric supervised fine-tuning to reproduce that selection effect explicitly.

- **Adaptation under shift increasingly depends on deciding what not to learn from.** *Dual Strategies for Test-Time Adaptation* selects test samples using reliability and entropy; *Reliable Test-time Adaptation Via Evidential Uncertainty Modeling in Vision-Language Models* models uncertainty during test-time prompt tuning; and DOCO separates in-distribution from unknown samples before applying domain compensation in open-set continual adaptation.

- **Representation geometry is emerging as a stability mechanism.** Neural Collapse-inspired constraints, orthogonal subspaces, and related geometric priors are used to resist feature collapse and catastrophic forgetting. However, the evidence also indicates that geometry alone is insufficient when domain and semantic shifts are antagonistic; explicit open-set handling remains necessary.

- **OOD detection is being reframed as a failure of semantic and relational structure, not only confidence calibration.** *Mind the Way You Select Negative Texts* targets inconsistency between textual negatives and visual distances, while *Mitigating Simplicity Bias in OOD Detection through Object Co-occurrence Analysis* uses co-occurrence structure to counter detectors that rely on overly simple cues.

- **Foundation models are increasingly used as priors rather than as models to fine-tune wholesale.** This pattern appears in source-free object detection, source-free unsupervised adaptation, point-cloud adaptation, generalizable knowledge distillation, and retrieval-based adaptation for vision-language-action models.

- **Distributed learning requires alignment, not merely parameter averaging.** *Generalized and Personalized Federated Learning with Black-Box Foundation Models via Orthogonal Transformations* aligns black-box representations while protecting both client data and server intellectual property. SCOPE uses parameter-efficient experts for federated domain generalization, and *DP-FedAdamW* addresses optimization under differential privacy.

- **Domain-specific datasets are becoming executable specifications of generalization.** *Gastric-X* organizes multimodal, multi-phase gastric-cancer analysis; *OctoMed* studies data recipes for unseen clinical tasks; and the remote-sensing evidence explicitly evaluates temporal, geographic, and sensor shift rather than assuming that foundation-model pretraining guarantees scientific robustness.

- **Adaptation and unlearning are complementary but opposing requirements.** Most source-free methods seek to retain and transfer useful source knowledge. *Source Models Leak What They Shouldn’t* instead identifies source-exclusive class leakage and uses adversarial optimization to remove capabilities that should not transfer.

## Detailed Analysis

### Data Has Become a Closed-Loop Control System

The strongest unifying interpretation is that the field is replacing a static corpus model with a closed-loop data system. In the static model, practitioners collect a dataset, train once, and interpret test performance as an estimate of generalization. The emerging model continuously measures where the learner fails and then changes the data pathway: generate missing variations, choose a representative core set, reject unreliable pseudo-labels, retrieve demonstrations, reweight examples by difficulty, or adapt only on trustworthy test instances.

The conference talks make this conceptual change explicit. Jia Deng’s “Training AI Without Collecting Data” argues for treating data as programmable code that can be procedurally generated, optimized, and verified. The underlying promise is not merely lower collection cost. A procedural source exposes causal controls—scene geometry, materials, lighting, camera placement, object composition—that are difficult to manipulate in a scraped dataset. This creates the possibility of deliberately breaking shortcuts rather than hoping that additional web data will contain the right counterexamples. The limitation is equally important: procedural controls only improve generalization when the simulator or generator spans the task-relevant factors of the real distribution. Otherwise, programmability simply produces a more systematic synthetic bias.

Jason Corso’s talk “Secrets in the Embeddings: What Unlabeled Data Can Tell Us” addresses the same problem from the selection side. Core-set methods seek a representative subset of a large unlabeled pool, reducing annotation cost while preserving coverage in the learned representation. This replaces random acquisition with geometry-aware acquisition. His “All Your Embedding Are Belong to Us” talk extends the loop to model-generated supervision: the reported TTN/TTND approach evaluates and prunes auto-labels or pseudo-labels before they enter downstream training, with the source summary reporting improvements in downstream object detection. The important result is architectural rather than numerical: once labels are generated by a VLM, label validation becomes part of the training system, not an optional audit.

*Why Does RL Generalize Better Than SFT? A Data-Centric Perspective on VLM Post-Training* reaches a similar conclusion from post-training. Its central claim is that reinforcement learning’s generalization advantage over supervised fine-tuning is partly attributable to implicit sample filtering, particularly the emphasis on medium-difficulty examples. The proposed data-centric SFT strategy attempts to reproduce this benefit through explicit curation. If sustained across benchmarks, this would weaken the assumption that the optimizer alone explains the RL–SFT gap: some of the gain would instead arise from which examples contribute useful gradients at each stage.

There are two limits to this interpretation. First, “difficulty” is model-relative and can change during training; a fixed curriculum may not reproduce an adaptive RL process. Second, core-set coverage, uncertainty, and difficulty are different acquisition signals. A representative example need not be informative, and a high-uncertainty example may be mislabeled or irreducibly ambiguous. A mature data ecosystem therefore needs policy-level evaluation of the entire acquisition loop, including annotation cost, label error, class coverage, and downstream transfer—not only the accuracy of the final model.

### Synthetic Data: From Sample Realism to Distributional Realism

The synthetic-data evidence resolves an apparent contradiction. Deep-dive reports characterize modern text-to-image generation as capable of producing “pretty but useless” training data: high visual fidelity at the sample level can coexist with poor coverage of the real task distribution. Yet several conference papers report useful synthetic augmentation. The distinction is whether generation is generic or task-aware.

The reconciled deep dives identify three mechanisms behind weak synthetic-to-real transfer. First, generative pipelines can alter high-frequency structure through their latent or reconstruction components. A human observer may tolerate these differences, while a recognition system trained only on generated data may use them as shortcuts. Second, generated datasets can be redundant even when individual samples look diverse; prompt variation does not guarantee coverage of the latent factors that determine class boundaries. Third, transfer can be asymmetric: a model trained on real data may recognize synthetic examples, while a model trained on synthetic data does not acquire the variability required for real deployment.

*Beyond Objects: Contextual Synthetic Data Generation for Fine-Grained Classification* addresses this by moving beyond object-only prompting. The method conditions generation on class-agnostic contextual attributes, seeking variation in the environment around the object rather than repeatedly rendering a canonical class prototype. This is particularly relevant to fine-grained recognition, where background, pose, viewpoint, and co-occurring scene elements can either support robust discrimination or create spurious correlations. The paper’s role in the evidence base is therefore not to show that more generated images are always better, but that the conditioning structure determines whether synthesis expands the useful support of the training distribution.

*ChimeraLoRA: Multi-Head LoRA-Guided Synthetic Datasets* attacks a related scarcity problem in specialized and fine-grained domains, especially tail classes. Its multi-head LoRA-guided approach suggests that a single adaptation of the generator may be too narrow: multiple parameter-efficient heads can represent distinct regions or modes of the desired data distribution. This is consistent with the deep-dive recommendation to use multi-generator or multi-component ensembles to counter redundancy and mode collapse.

The field-level implication is that synthetic-data evaluation must become downstream and distributional. Image quality or prompt adherence cannot establish utility. Appropriate evaluation should test class-conditional coverage, context diversity, spectral or frequency mismatch, calibration, and real-domain performance when synthetic examples supply all or part of the training set. The current source pack does not provide the per-dataset tables needed to compare these methods quantitatively, so claims about superiority should remain tied to the authors’ reported task settings rather than generalized to all synthetic augmentation.

### Generalization After Deployment: Reliability, Geometry, and Open Sets

Test-time adaptation reflects the recognition that deployment data cannot always be anticipated during training. In the standard setting described in the conference transcript, the input distribution changes between training and testing, and the system updates online using unlabeled test observations. This creates a difficult control problem: the same data used to diagnose the shift also drives the corrective update.

Early adaptation strategies often minimized prediction entropy. The weakness is that low entropy is not equivalent to correctness. A shifted model can be confidently wrong, and adapting to those predictions can amplify error. *Dual Strategies for Test-Time Adaptation* responds by selecting samples according to prediction reliability and entropy rather than updating uniformly. *Reliable Test-time Adaptation Via Evidential Uncertainty Modeling in Vision-Language Models* similarly incorporates evidential uncertainty into test-time prompt tuning. Both methods embody a broader change from “adapt on everything” to “adapt only when the evidence supports an update.”

Open-set conditions raise the stakes. *Back to Source: Open-Set Continual Test-Time Adaptation via Domain Compensation*—DOCO in the reconciled evidence—separates likely in-distribution observations from unknown semantic classes and uses domain-compensation prompts. The paper addresses the case where covariate shift and semantic novelty occur simultaneously. This matters because an adaptation rule designed to align domains may incorrectly pull unknown classes toward known class prototypes, destroying precisely the separation needed for OOD detection.

The geometric line of work seeks more stable update targets. The reconciliation identifies sample-wise extensions of Neural Collapse and orthogonal-subspace methods as ways to preserve class separation and avoid representation collapse without storing exemplars. This approach replaces local confidence maximization with a global hypothesis about feature geometry: within-class variation should contract in a controlled manner, while class means retain structured separation. Low-rank adapters and orthogonal projections make such constraints more tractable for large models.

Source-free cross-domain few-shot learning reveals the limits of this approach. *Addressing Exacerbated Attention Sink for Source-Free Cross-Domain Few-Shot Learning* reports that adaptation can worsen attention concentration, reducing the contribution of informative target tokens or patches. *Mind the Discriminability Trap in Source-Free Cross-domain Few-shot Learning* warns that optimizing immediate target-set separability with very few examples can create brittle features that do not generalize beyond those examples. These papers challenge the assumption that higher support-set discrimination is always desirable.

The evidence supports a layered adaptation architecture: uncertainty or reliability gates determine whether to update; geometric constraints limit how representations can move; and explicit open-set mechanisms prevent unknown semantics from being absorbed into known classes. What remains unclear from the supplied abstracts is how these layers interact under long streams, class imbalance, correlated batches, or repeated shifts. Benchmark protocols should therefore report not only end-point accuracy but adaptation stability, recovery after harmful updates, unknown-class rejection, calibration, and computational cost over time.

### OOD Detection Is Becoming Relational

Out-of-distribution detection has often been reduced to thresholding a confidence or energy score. The conference evidence instead emphasizes failures in the relational structure learned by the representation.

*Mind the Way You Select Negative Texts: Pursuing the Distance Consistency in OOD Detection with VLMs* focuses on negative-text construction. Vision-language OOD detectors frequently compare an image with prompts describing known and negative concepts. The paper argues that poorly selected negative texts can produce an inconsistency between textual relationships and visual feature distances. Its proposed direction—inter-modal distance enhancement—makes the negative set itself part of the detector design. This is important because an apparently broad list of negative prompts may not form a coherent geometric boundary around the in-distribution classes.

*Mitigating Simplicity Bias in OOD Detection through Object Co-occurrence Analysis* targets a different failure mode. A detector may distinguish ID and OOD data using simple local cues while ignoring the relationships among objects that characterize the training distribution. Object co-occurrence analysis introduces compositional evidence: a familiar object in an implausible configuration should not automatically be treated as in-distribution. The matched-paper evidence connects this work to full-spectrum OOD detection, dynamic dictionaries, and the OpenOOD v1.5 benchmark literature, although the supplied source pack does not expose its result table or establish which OpenOOD protocols were run.

The same relational interpretation applies to robustness. *Defending CLIP via Noise-Induced Feature Dynamics for Training-Free, Zero-shot Adversarial Robustness* studies how CLIP features respond under noise to obtain adversarial robustness without retraining. The method treats feature dynamics, rather than a single static embedding, as a robustness signal. This is appealing for deployed foundation models because it preserves zero-shot operation, but the source excerpt does not provide attack suites, perturbation budgets, or numerical comparisons. Those details require full-paper verification before making claims about robustness coverage.

OOD detection also intersects with data governance. *Source Models Leak What They Shouldn’t: Unlearning Zero-Shot Transfer in Domain Adaptation Through Adversarial Optimization* identifies source-exclusive knowledge as a leakage channel in source-free adaptation. Its adversarial unlearning objective runs counter to the usual adaptation goal: instead of maximizing the transfer of prior knowledge, it removes transfer capabilities that violate the intended target scope. This exposes a fundamental design question for foundation-model deployment: generalization is not always a monotonic good. Some capabilities should transfer, some should remain private, and some should be actively forgotten.

### Foundation Models as Priors, Teachers, and Retrieval Substrates

Several papers avoid full foundation-model fine-tuning and instead use pretrained models as structured priors. This is a pragmatic response to missing source data, limited target labels, model-access restrictions, and the cost of updating large backbones.

*Foundation Model Priors Enhance Object Focus in Feature Space for Source-Free Object Detection* uses foundation-model priors to improve object-centric feature organization when the original source data is unavailable. The method’s title and abstract framing indicate that its intervention is not generic feature alignment but enhanced focus on objects, which should reduce adaptation to background or style cues. *Tell2Adapt* similarly uses a vision foundation model within a unified source-free unsupervised domain-adaptation framework. These methods show how external pretrained knowledge can compensate for unavailable source examples, but they also inherit any mismatch or bias embedded in the foundation model.

*Adapting Point Cloud Analysis via Multimodal Bayesian Distribution Learning* extends this strategy to 3D. The paper begins from a documented limitation: large multimodal 3D vision-language models degrade under domain shifts despite broad pretraining. Bayesian distribution learning offers a way to represent uncertainty over cross-modal information rather than forcing a single deterministic alignment. This is particularly relevant in point-cloud settings where sensor characteristics, sampling density, and scene composition can change together.

Knowledge distillation provides another pathway. *Generalizable Knowledge Distillation from Vision Foundation Models for Semantic Segmentation* explicitly targets out-of-domain performance rather than merely reproducing the teacher on the source distribution. The distinction is consequential: standard distillation can transfer the teacher’s source-domain shortcuts along with its useful knowledge. A generalizable distillation objective must decide which teacher behaviors remain stable under shift.

*Retrieval-VLA: Training-Free In-Context Adaptation for Vision-Language-Action Models* uses retrieval rather than parameter updates. Relevant demonstrations or experiences are supplied in context to a VLA model, allowing adaptation without gradient-based training. Retrieval reduces the danger of persistent model corruption and can make each adaptation decision inspectable. Its weakness is dependence on the coverage and indexing quality of the retrieval memory: if the needed situation is absent or semantically misretrieved, the model gains no robust adaptation guarantee.

These approaches suggest a hierarchy of intervention. Retrieval is the least invasive and easiest to reverse; prompt or adapter updates modify a narrow interface; distillation creates a deployable student; and full fine-tuning alters the complete model. Product systems should choose the weakest intervention that solves the shift because reversibility, observability, and governance generally decrease as more parameters are changed.

### Federated and Privacy-Constrained Generalization

Federated learning tests the “beyond scale” thesis under institutional heterogeneity. More clients and more local examples do not necessarily improve the global model when client distributions are non-IID, architectures differ, privacy noise distorts updates, or the server model is accessible only through a black-box interface.

*Generalized and Personalized Federated Learning with Black-Box Foundation Models via Orthogonal Transformations* addresses simultaneous generalization and personalization. Its use of orthogonal transformations is significant because such mappings can align representations while preserving geometric relations. The reconciled evidence describes the framework as providing “dual privacy”: client data remain local, while the server’s foundation-model intellectual property is protected by black-box access. The trade-off is that restricted access limits the signals available for optimization and can leave a gap relative to fully white-box collaboration.

SCOPE—*Shared Content Orchestration of Parameter-Efficient Experts for Federated Domain Generalization*—uses a Vision Transformer with mixture-of-experts adapters. Parameter-efficient experts allow the system to retain domain-specific capacity without duplicating or transmitting a full model. Shared-content orchestration then attempts to extract invariant information across clients. The full-read summary reports state-of-the-art results on standard benchmarks, but the supplied source excerpt does not name those benchmarks or provide margins; those claims should be checked against the paper’s tables before publication in a comparative deck.

*DP-FedAdamW: An Efficient Optimizer for Differentially Private Federated Large Models* focuses on the optimization layer. Directly applying AdamW under differential privacy is nontrivial because clipping and injected noise alter the behavior of adaptive moments and decoupled weight decay. The paper’s contribution is therefore relevant to large-model federated fine-tuning, where convergence efficiency must be balanced against a formal privacy mechanism. Any product interpretation still requires the privacy accounting parameters, model sizes, client sampling assumptions, and robustness experiments that are not present in the supplied abstract.

The FED-AID talk contributes a deployment-oriented case: adaptive learning rates for federated pose estimation on edge devices whose local distributions evolve over time. This connects federated optimization with continual adaptation. The model is not merely aggregating non-IID clients at one point in time; it must track changing clients without centralizing raw observations.

At a field level, federated learning is converging with model alignment and modular adaptation. Simple parameter averaging assumes compatible representations and update scales. Orthogonal mappings, spectral or proximal alignment, parameter-efficient experts, and adaptive optimizers instead treat heterogeneity as the central problem. Evaluation should reflect that reality by separating global accuracy, local personalization, unseen-domain performance, communication cost, privacy budget, and client-level failure rates.

### Domain-Specific Ecosystems Turn Benchmarks Into Infrastructure

Medical imaging, remote sensing, geospatial learning, and multimodal tabular modeling demonstrate why generalization cannot be inferred from natural-image pretraining alone.

*Gastric-X: A Multimodal Multi-Phase Benchmark Dataset for Advancing Vision-Language Models in Gastric Cancer Analysis* is organized around multiple modalities and clinical phases. Its importance lies in the benchmark structure: a model must connect heterogeneous evidence across a disease-analysis workflow rather than answer isolated natural-domain visual questions. Such benchmarks can reveal whether a VLM’s apparent multimodal reasoning transfers to specialized terminology, acquisition protocols, and clinical decision contexts.

*OctoMed: Data Recipes for State-of-the-Art Multimodal Medical Reasoning* focuses directly on curation. The abstract treats high-quality, carefully curated data as a determinant of both generalization and robustness to unseen clinical tasks. “Data recipes” are a useful abstraction because medical performance depends on the composition and sequencing of task data, not merely aggregate token or image counts. The supplied evidence supports the direction of the result but does not include the recipe components, ablations, or benchmark-level scores needed to identify which ingredients are causally decisive.

Continual medical learning introduces another layer. The PHAROS workshop paper *Continual Learning in 3D Vision: Mitigating Catastrophic Forgetting and Domain Shift via Deep Latent Adapters and Covariate-Guided Fusion* uses adapters and covariates to combine knowledge across 3D CT domains. A corresponding talk frames the problem as privacy-preserving continual learning across hospitals. Clinical covariates can provide valuable routing information, but they can also encode site identity or demographic differences; their use therefore requires explicit privacy and fairness analysis.

Remote sensing offers a parallel warning. Hannah Ka’s “Are Remote Sensing Foundation Models Ready for Science?” evaluates temporal, geographic, and sensor shifts using an effective-robustness perspective. The central result from the source summary is that strong in-domain foundation-model performance does not eliminate substantial degradation under scientifically relevant shifts. *GeoSANE: Learning Geospatial Representations from Models, Not Data* responds to a fragmented ecosystem in which different foundation models encode different modalities, datasets, and objectives. Its model-centric approach seeks to integrate existing geospatial knowledge without requiring a single pooled dataset.

*MultiModalPFN: Extending Prior-Data Fitted Networks for Multimodal Tabular Learning* addresses a different form of heterogeneity. TabPFN-style models are strong priors for tabular prediction but are not naturally designed to incorporate images and text, even though such mixtures are common in healthcare and industrial applications. Extending prior-data-fitted networks to heterogeneous modalities demonstrates that “data ecosystem” increasingly means a coordinated set of modality-specific encoders, priors, and fusion rules rather than one homogeneous dataset.

These vertical systems make benchmark governance critical. Domain shifts must be defined using real deployment axes—hospital, scanner, geography, season, sensor, or task phase—not just random train/test partitions. Metadata and covariates must be audited for leakage. Performance must be reported by shift type and subgroup. Without these controls, large pretrained models can appear general while exploiting site-specific or acquisition-specific shortcuts.

### Generalization Must Be Bounded by Governance

The evidence collectively argues against treating generalization as an unconditional objective. A system should generalize to legitimate new conditions but abstain on unknown semantics, resist adversarial perturbations, avoid transferring protected source knowledge, and preserve privacy across institutions. These requirements can conflict.

Adaptation versus unlearning is the clearest conflict. Source-free adaptation attempts to recover as much useful source knowledge as possible without source data. Adversarial unlearning removes source-exclusive transfer to prevent leakage. A deployment policy must therefore define an authorized transfer boundary before optimization begins. Otherwise, “better generalization” can mean broader unintended disclosure.

Auto-annotation poses a related problem. VLM-generated labels can increase coverage but may systematically fail on hard or long-tail classes. The reconciliation describes this bias as subspace-structured rather than coordinate-wise: correlated semantic directions can encode the shortcut. TTN-style pruning, dual-level confidence, and geometric debiasing are therefore more plausible than removing individual embedding dimensions. The current evidence, however, focuses on algorithmic and class-level bias. It does not verify the specific geographic representation statistics mentioned in the broader topic rationale, so those statistics should not be used without an additional source audit.

A mature evaluation regime should consequently pair task utility with bounded-behavior tests: calibration and abstention for unknowns; leakage probes for source-exclusive concepts; adversarial testing; subgroup and long-tail analysis; forgetting curves; and privacy accounting. The major conceptual shift is that the data ecosystem must encode not only what a model should learn, but what it should refuse, forget, or leave unchanged.

## Slide Brief

1. **From Scaling Laws to Data Control Loops**
- Data is generated, selected, verified, retrieved, and adapted continuously.
- Visual: static train/test pipeline versus closed-loop data ecosystem.
- Anchor sources: Jia Deng’s “data as code,” core-set selection, RL-versus-SFT data filtering.

2. **Pretty Is Not the Same as Useful**
- Sample realism can coexist with poor distributional realism.
- Failure modes: frequency mismatch, redundancy, and weak synthetic-to-real transfer.
- Counterpoint: contextual generation in *Beyond Objects* and multi-head generation in *ChimeraLoRA*.

3. **Adaptation Needs Gates and Geometry**
- Reliability and uncertainty determine whether to update.
- Geometric priors constrain how features move.
- Open-set compensation prevents unknown classes from being absorbed into known ones.

4. **OOD and Privacy Redefine Generalization**
- Negative-text geometry and object co-occurrence improve OOD reasoning.
- Source-exclusive knowledge may need to be unlearned, not transferred.
- Generalization must be bounded by abstention, leakage, and robustness requirements.

5. **The Data Ecosystem Is Institutional**
- Federated clients, hospitals, sensors, and specialized modalities cannot be treated as one pooled distribution.
- Emphasize orthogonal alignment, parameter-efficient experts, differential privacy, and domain-specific benchmarks such as Gastric-X.

## References And Sources

### Research and synthesis records

- **Research ID:** `cvpr2026-live-production:10_data_generalization_domains:b2564bb420cb`
- **Topic ID:** `10_data_generalization_domains`
- **Query-plan path:** `analysis/provenance/query_plans/10_data_generalization_domains.json`
- **Topic reconciliation:** `analysis/topic_reconciliations/10_data_generalization_domains.md`
- **Reconciliation JSON:** `analysis/topic_reconciliations/10_data_generalization_domains.json`
- **Paper summary:** `analysis/exhaustive_summaries/10_data_generalization_domains__papers.md`
- **Transcript summary:** `analysis/exhaustive_summaries/10_data_generalization_domains__transcripts.md`
- **Reference ledger:** `analysis/topic_reference_ledgers/10_data_generalization_domains.json`
- **Full-read topic extraction:** `storage/extractions/cvpr2026-live-production/llm-full-read/by-topic/10_data_generalization_domains.json`
- **Full-read receipt:** `storage/workflow-runs/cvpr2026-live-production/14A-llm-full-read-extraction-receipt.json`
- **Paper-matching research:** `<redacted:home_path>/github-repos/neurips-foundation-conf-pipeline-cvpr2026/conferences/cvpr2026/storage/paper-matching/cvpr2026-live-production/10_data_generalization_domains/paper_gpt_researcher_findings.md`

### Main paper sources

- **Mind the Way You Select Negative Texts: Pursuing the Distance Consistency in OOD Detection with VLMs**
- Extraction ID: `paper:aaef09c6d7c3c295a5407e9cfb0d9ab04b1ee7481b12f5b9ffab11677f982a7a`
- Path: `storage/download-corpus/artifacts/paper_pdf/aaef09c6d7c3c295a5407e9cfb0d9ab04b1ee7481b12f5b9ffab11677f982a7a.pdf`

- **Mitigating Simplicity Bias in OOD Detection through Object Co-occurrence Analysis**
- Extraction ID: `paper:695c4af325993782d54bbafd3227abf8694607a150da79a5350f9b305a8ce674`
- Path: `storage/download-corpus/artifacts/paper_pdf/695c4af325993782d54bbafd3227abf8694607a150da79a5350f9b305a8ce674.pdf`

- **Foundation Model Priors Enhance Object Focus in Feature Space for Source-Free Object Detection**
- Extraction ID: `paper:7ff42c371eb924b2edbc0f4dd4242bd2636c78ce034bfae73a35e2c5bfe10cf7`
- Path: `storage/download-corpus/artifacts/paper_pdf/7ff42c371eb924b2edbc0f4dd4242bd2636c78ce034bfae73a35e2c5bfe10cf7.pdf`

- **Source Models Leak What They Shouldn’t: Unlearning Zero-Shot Transfer in Domain Adaptation Through Adversarial Optimization**
- Extraction ID: `paper:afe11cfcb9e636fa2712c0193e29f854fe41c2c77d408c5d9c8b028cebbb541d`
- Path: `storage/download-corpus/artifacts/paper_pdf/afe11cfcb9e636fa2712c0193e29f854fe41c2c77d408c5d9c8b028cebbb541d.pdf`

- **Beyond Objects: Contextual Synthetic Data Generation for Fine-Grained Classification**
- Extraction ID: `paper:83052243ecd6e1227af1440da55d6f2f65a127904705a131285539d7779b58d0`
- Path: `storage/download-corpus/artifacts/paper_pdf/83052243ecd6e1227af1440da55d6f2f65a127904705a131285539d7779b58d0.pdf`

- **Why Does RL Generalize Better Than SFT? A Data-Centric Perspective on VLM Post-Training**
- Extraction ID: `paper:a02d3764e1caf0f16eaaa0c324ff69b1687cddc2f32db7d0785cc1ad2628a25d`
- Path: `storage/download-corpus/artifacts/paper_pdf/a02d3764e1caf0f16eaaa0c324ff69b1687cddc2f32db7d0785cc1ad2628a25d.pdf`

- **Addressing Exacerbated Attention Sink for Source-Free Cross-Domain Few-Shot Learning**
- Extraction ID: `paper:318d3b282e6ec7ecd2109d8c4300997b4c8ba7f1ea0c58390760b843baa2a5db`
- Path: `storage/download-corpus/artifacts/paper_pdf/318d3b282e6ec7ecd2109d8c4300997b4c8ba7f1ea0c58390760b843baa2a5db.pdf`

- **Mind the Discriminability Trap in Source-Free Cross-domain Few-shot Learning**
- Extraction ID: `paper:309e5bedeba4ac06d8596596a051db8503f630630a91da872e2b95af0e67d879`
- Path: `storage/download-corpus/artifacts/paper_pdf/309e5bedeba4ac06d8596596a051db8503f630630a91da872e2b95af0e67d879.pdf`

- **Adapting Point Cloud Analysis via Multimodal Bayesian Distribution Learning**
- Extraction ID: `paper:7a1c52f27617c55ae248da058d59a844de00bb29d5cae9a24359a0aad2541e4f`
- Path: `storage/download-corpus/artifacts/paper_pdf/7a1c52f27617c55ae248da058d59a844de00bb29d5cae9a24359a0aad2541e4f.pdf`

- **Reliable Test-time Adaptation Via Evidential Uncertainty Modeling in Vision-Language Models**
- Extraction ID: `proceedings_paper:cvf_findings:cvf_2ec0e94fb8ba4bce1e71`
- Path: `storage/papers/proceedings/cvf_findings/cvf_2ec0e94fb8ba4bce1e71.pdf`

- **Retrieval-VLA: Training-Free In-Context Adaptation for Vision-Language-Action Models**
- Extraction ID: `proceedings_paper:cvf_findings:cvf_28b829e3e0c905438f5a`
- Path: `storage/papers/proceedings/cvf_findings/cvf_28b829e3e0c905438f5a.pdf`

- **Defending CLIP via Noise-Induced Feature Dynamics for Training-Free, Zero-shot Adversarial Robustness**
- Extraction ID: `proceedings_paper:cvf_findings:cvf_5d40a0f0f023486989c7`
- Path: `storage/papers/proceedings/cvf_findings/cvf_5d40a0f0f023486989c7.pdf`

- **Generalized and Personalized Federated Learning with Black-Box Foundation Models via Orthogonal Transformations**
- Extraction ID: `paper:280aeb73d43af662e90ee368a14a3da1f4d7659893febfbed1280cb78a45616f`
- Path: `storage/download-corpus/artifacts/paper_pdf/280aeb73d43af662e90ee368a14a3da1f4d7659893febfbed1280cb78a45616f.pdf`

- **DP-FedAdamW: An Efficient Optimizer for Differentially Private Federated Large Models**
- Extraction ID: `paper:4c1be5c40afd631ac00a60f3587614647c19308d4afeafebc7eedfd2235dfde5`
- Path: `storage/download-corpus/artifacts/paper_pdf/4c1be5c40afd631ac00a60f3587614647c19308d4afeafebc7eedfd2235dfde5.pdf`

- **Gastric-X: A Multimodal Multi-Phase Benchmark Dataset for Advancing Vision-Language Models in Gastric Cancer Analysis**
- Extraction ID: `paper:76044a0c1bcfcec5fb6446a5f43fe499f2f9c231aa727946fa39b0584a0a4efe`
- Path: `storage/download-corpus/artifacts/paper_pdf/76044a0c1bcfcec5fb6446a5f43fe499f2f9c231aa727946fa39b0584a0a4efe.pdf`

- **OctoMed: Data Recipes for State-of-the-Art Multimodal Medical Reasoning**
- Extraction ID: `paper:00e07d782d986ce2f73bce8079fac24e04460b8b898f4d5ec068e62f3050ad38`
- Path: `storage/download-corpus/artifacts/paper_pdf/00e07d782d986ce2f73bce8079fac24e04460b8b898f4d5ec068e62f3050ad38.pdf`

- **ChimeraLoRA: Multi-Head LoRA-Guided Synthetic Datasets**
- Extraction ID: `paper:311c3c2920ecdd17844d3188aa75f784634e6e54bc88f365a666613bd7033249`
- Path: `storage/download-corpus/artifacts/paper_pdf/311c3c2920ecdd17844d3188aa75f784634e6e54bc88f365a666613bd7033249.pdf`
- Project resource: `https://cskhy16.github.io/chimeralora`

- **GeoSANE: Learning Geospatial Representations from Models, Not Data**
- Extraction ID: `paper:723c0f07487ce777ab7300e6eebfa5d5da77455c2c90b6475159915cb1f4f23a`
- Path: `storage/download-corpus/artifacts/paper_pdf/723c0f07487ce777ab7300e6eebfa5d5da77455c2c90b6475159915cb1f4f23a.pdf`

- **MultiModalPFN: Extending Prior-Data Fitted Networks for Multimodal Tabular Learning**
- Extraction ID: `paper:79bfba38fbe30f46f0b0a4927bb0fa4d885a0c0597251d4ce019e8ed41693bc0`
- Path: `storage/download-corpus/artifacts/paper_pdf/79bfba38fbe30f46f0b0a4927bb0fa4d885a0c0597251d4ce019e8ed41693bc0.pdf`

### Supplemental full-read paper records

- **SCOPE: Shared Content Orchestration of Parameter-Efficient Experts for Federated Domain Generalization**
- Unit ID: `paper_abstract:openaccess.thecvf.com_CVPR2026_workshops_FedVision_cvf_752d512447f2554ad5d9`
- Path: `storage/workshops/papers/openaccess-thecvf-com_cvpr2026_workshops_fedvision/text/cvpr2026-workshop-openaccess-thecvf-com_cvpr2026_workshops_fedvision-cvf_752d512447f2554ad5d9-6c2941c85dbb.txt`

- **Dual Strategies for Test-Time Adaptation**
- Unit ID: `paper_abstract:cvf_findings_cvf_0e62869672753d24f394`
- Path: `storage/papers/proceedings/cvf_findings/text/proceedings-cvf_findings-cvf_0e62869672753d24f394-3effab44210a.txt`

- **Back to Source: Open-Set Continual Test-Time Adaptation via Domain Compensation**
- Unit ID: `paper_abstract:711acea104db64501d3675a3529bcac0e72fcac8308417ebbef2d6bb2f92041c`
- Path: `storage/corpus/paper-text/cvpr2026-main-paper-711acea104db64501d3675a3529bcac0e72fcac8308417ebbef2d6bb2f92041c-57c8a29641a6.txt`

- **Generalizable Knowledge Distillation from Vision Foundation Models for Semantic Segmentation**
- Unit ID: `paper_abstract:9223be2ac9ebe8acca230c3f144c0d5695465496459cb47f68674ae9f7de6865`
- Path: `storage/corpus/paper-text/cvpr2026-main-paper-9223be2ac9ebe8acca230c3f144c0d5695465496459cb47f68674ae9f7de6865-cb2db989ddbc.txt`

- **Inside-Out: Measuring Generalization in Vision Transformers Through Inner Workings**
- Unit ID: `paper_abstract:b352b0715ceacda6c77c698c8d5a9cb13f9c2920cd4d8371fdc9b24f94ec9138`
- Path: `storage/corpus/paper-text/cvpr2026-main-paper-b352b0715ceacda6c77c698c8d5a9cb13f9c2920cd4d8371fdc9b24f94ec9138-ebb369a7ef74.txt`

- **Continual Learning in 3D Vision: Mitigating Catastrophic Forgetting and Domain Shift via Deep Latent Adapters and Covariate-Guided Fusion**
- Unit ID: `paper_abstract:openaccess.thecvf.com_CVPR2026_workshops_PHAROS-AIF-MIH_cvf_1aafa6881915816d8d65`
- Path: `storage/workshops/papers/openaccess-thecvf-com_cvpr2026_workshops_pharos-aif-mih/text/cvpr2026-workshop-openaccess-thecvf-com_cvpr2026_workshops_pharos-aif-mih-cvf_1aafa6881915816d8d65-166bea0ca40d.txt`

### Main talk and transcript records

- **Jia Deng, “Training AI Without Collecting Data”**
- Extraction ID: `event_media_caption:yt-organizer-channels-20260917-caption:gTGeGb4OrgE:segment:00031`
- Path: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/gTGeGb4OrgE.json`
- Workshop: *Computer Vision for the Built World*

- **Jason Corso, “Secrets in the Embeddings: What Unlabeled Data Can Tell Us”**
- Extraction ID: `event_media_caption:B8vRPURSsbw:segment:00005`
- Path: `storage/download-corpus/event-media/captions/B8vRPURSsbw.en.vtt`
- Workshop: *The 7th International Workshop and CVML Challenge on Agriculture-Vision*

- **Jason Corso, “All Your Embedding Are Belong to Us”**
- Extraction ID: `event_media_caption:yt-organizer-channels-20260917-caption:pyymKqPwP_U:segment:00039`
- Path: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/pyymKqPwP_U.json`

- **Hannah Ka, “Are Remote Sensing Foundation Models Ready for Science?”**
- Extraction ID: `event_media_caption:3yHWeFwZ5NE:segment:00061`
- Path: `storage/download-corpus/event-media/captions/3yHWeFwZ5NE.en.vtt`
- Workshop: *CV4Science: Using Computer Vision for the Sciences*

- **“Continual Learning in 3D Vision: Mitigating Catastrophic Forgetting and Domain Shift”**
- Extraction ID: `event_media_caption:yt-organizer-channels-20260917-caption:cb96fuPpCsM:segment:00069`
- Path: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/cb96fuPpCsM.json`
- Workshop: *PHAROS AI Factory for Medical Imaging & Healthcare*

- **FED-AID federated pose-estimation transcript**
- Extraction ID: `event_media_caption:r6-asr-fallback:o-HuMUdNha8:segment:00000`
- Path: `storage/transcription-ocr/evidence-lanes/r6-asr-fallback/transcripts/o-HuMUdNha8.txt`

### Web resource from matched-paper research

- **How to Achieve Prototypical Birth and Death for OOD Detection?**
- Paper ID: `cvf_68516db201786a46d9a3`
- Resource: `https://openreview.net/forum?id=cvf_68516db201786a46d9a3`

## Cross-References

Related analysis documents visible in the source pack include:

- `analysis/deep_dive_topics/10_data_generalization_domains__dd01_why_does_aesthetic_sample__global.md`
- `analysis/deep_dive_topics/10_data_generalization_domains__dd01_why_does_aesthetic_sample__heuristic.md`
- `analysis/deep_dive_topics/10_data_generalization_domains__dd02_how_are_data_centric_cura__global.md`
- `analysis/deep_dive_topics/10_data_generalization_domains__dd02_how_are_data_centric_cura__heuristic.md`
- `analysis/deep_dive_topics/10_data_generalization_domains__dd03_can_test_time_adaptation__global.md`
- `analysis/deep_dive_topics/10_data_generalization_domains__dd03_can_test_time_adaptation__heuristic.md`
- `analysis/deep_dive_topics/10_data_generalization_domains__dd04_how_do_vlm_auto_annotatio__global.md`
- `analysis/deep_dive_topics/10_data_generalization_domains__dd04_how_do_vlm_auto_annotatio__heuristic.md`
- `analysis/deep_dive_topics/10_data_generalization_domains__dd05_what_determines_successfu__global.md`
- `analysis/deep_dive_topics/10_data_generalization_domains__dd05_what_determines_successfu__heuristic.md`

Adjacent conference themes and workshops visible in the evidence include:

- Federated vision and federated domain generalization.
- Test-time adaptation and open-set continual adaptation.
- Computer Vision for the Built World.
- CV4Science and remote-sensing foundation models.
- Agriculture-Vision and label-efficient learning.
- PHAROS AI Factory for Medical Imaging & Healthcare.
- Multimodal medical reasoning and clinical data curation.
- Source-free domain adaptation, OOD detection, and adversarial robustness.

## Recommendations

1. **Make the data control loop the primary deck narrative.** Organize generation, curation, auto-labeling, adaptation, and federated alignment as stages of one system rather than as unrelated subfields.

2. **Use synthetic data as a nuanced case study, not a binary success/failure story.** Contrast generic aesthetic generation with contextual and multi-head task-aware synthesis. Avoid claiming that all text-to-image data fails or that one contextual method resolves distributional mismatch generally.

3. **Extract quantitative tables before ranking methods.** Priority papers are *Beyond Objects*, the RL-versus-SFT study, DOCO, DualTTA, the evidential TTA paper, FedOT, SCOPE, *OctoMed*, and *Gastric-X*. The current pack supports mechanisms and author-reported directions but not a numerical meta-analysis.

4. **Build adaptation evaluations around failure containment.** Measure harmful-update frequency, calibration, unknown rejection, recovery, forgetting, and stream-level stability—not just average accuracy after adaptation.

5. **Treat auto-labeling as a governed production subsystem.** Require confidence calibration, hard-class audits, human review for uncertain regions, and downstream validation of pseudo-label utility.

6. **Prefer reversible adaptation where feasible.** Retrieval and modular adapters should be evaluated before full-model updates, particularly in safety-critical or privacy-sensitive deployments.

7. **Separate transfer authorization from transfer capability.** Any source-free or federated product should define which source capabilities may transfer, which must remain private, and which require explicit unlearning.

8. **Expand benchmark design around real shift axes.** For medical and scientific domains, report hospital, scanner, sensor, temporal, geographic, and modality shifts separately. Random splits are inadequate evidence of deployment generalization.

9. **Audit federated systems on multiple objectives.** Global performance should be accompanied by personalization, unseen-client generalization, communication cost, privacy accounting, and worst-client behavior.

10. **Use “beyond scale” carefully.** The defensible message is not that scale is obsolete, but that its returns depend increasingly on data composition, adaptive control, representation geometry, and institutional constraints.

## Questions For Further Investigation

- Which exact datasets, splits, and metrics support the reported improvements for contextual synthesis, DC-SFT, DualTTA, DOCO, FedOT, and SCOPE?

- Does medium-difficulty curation reproduce RL generalization across model families and tasks, or is the effect specific to particular VLM post-training regimes?

- How should distributional realism for synthetic data be measured before expensive downstream training? Can coverage, frequency alignment, and feature-space diversity reliably predict real-domain transfer?

- How robust are test-time adaptation methods to correlated streams, sudden shift reversals, label imbalance, adversarial inputs, and prolonged exposure to unknown classes?

- Can uncertainty gating and geometric constraints be combined without blocking adaptation to genuinely novel but learnable domains?

- What are the computational and memory costs of Neural Collapse-inspired or orthogonal-subspace methods at foundation-model scale?

- How do retrieval-based VLA systems detect when the memory contains no relevant demonstration or when the nearest retrieval is semantically misleading?

- What threat models and privacy budgets are used by FedOT, SCOPE, and DP-FedAdamW? How much performance is lost under black-box access or stronger differential privacy?

- Do source-unlearning methods remove only unauthorized capabilities, or do they damage useful transferable representations and target-domain performance?

- How are demographic, institutional, and geographic biases represented in the medical, remote-sensing, and auto-annotation benchmarks? The local evidence does not verify the geographic statistics mentioned in the broader topic rationale.

- What benchmark protocols can compare adaptation, retrieval, unlearning, and abstention within one deployment-oriented framework?

- The extraction list contains `paper:9724a329fb6ce6f8639e958c5f41cd6a6c2e487450e872893d19bd477613e3cf`, but the supplied source pack does not bind it to a title or artifact path. Its relevance should be resolved before it is cited.

- The reconciliation’s strongest “pretty ≠ useful” claim relies primarily on deep-dive synthesis rather than a fully identified paper record in the supplied ledger. The underlying experiments and paper identity should be verified before using the claim with quantitative specificity.
