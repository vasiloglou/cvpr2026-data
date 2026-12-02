# Efficient, Scalable, On-Device, and Test-Time Scaling
Status: deep-narrative-v1

## Executive Summary

The conference evidence points to a shift from **static model compression toward conditional, system-aware computation**. Earlier efficiency programs largely asked how to make every invocation of a model cheaper through smaller architectures, lower precision, or fewer parameters. The emerging program asks a different question: *which computation does this input, task, device, or deployment moment actually require?* Token pruning, sparse vision-language interaction, keyframe and patch selection, early exits, dynamic layer routing, test-time adaptation, and hardware-specific kernels all instantiate this change. The common objective is not simply to shrink a model, but to avoid executing unnecessary work while retaining the option to spend more computation on difficult cases.

Vision-language models make this transition especially visible because their visual context can dominate inference cost. **TransPrune**, **DocPrune**, and **Attend Before Attention** reduce visual workload at different points in the pipeline: within the language-model stack, according to document and question relevance, or before expensive vision encoding. **VISion On Request (VISOR)** offers a competing design: retain the visual evidence but sparsify when vision and language are allowed to interact. This distinction matters. Token removal is lossy compression; sparse interaction changes the computational graph without necessarily discarding the underlying visual set. The field is therefore moving from a single “prune more” objective toward a richer decision over *what to preserve, where to sparsify, and when to allocate computation*.

At the same time, the pruning literature is confronting a methodological correction. **When Token Pruning is Worse than Random** reports an “information horizon” in deep VLLM layers, where learned or attention-derived importance measures can cease to discriminate useful tokens and can perform no better—or worse—than random selection. That finding does not invalidate pruning, but it weakens the assumption that increasingly elaborate saliency policies are always superior. It favors layer-aware hybrids: semantic selection where token information is distinguishable, simpler retention policies deeper in the network, or interaction sparsity when irreversible token deletion is too risky.

On-device deployment strengthens this systems interpretation. **CPUBone**, **NuWa**, **NanoSD**, **Seele**, and the conference talks on Snapdragon deployment, mobile image generation, streaming video generation, and nano-drone detection all indicate that FLOP counts are insufficient proxies for usable efficiency. Low-parallelism CPUs, NPUs, memory traffic, operator availability, thermal stability, and sustained frame rate can reverse rankings established on datacenter GPUs. Test-time scaling must consequently be understood in two directions: scaling inference work according to difficulty, and adapting model state after deployment. **ViT³**, **FOZO**, **Test-Time Distillation**, and **AdaBet** suggest that this second direction is becoming computationally plausible, but it also turns inference into a stateful process with new stability, memory, and governance risks.

## Key Findings

- **Dynamic compute allocation is replacing uniform compression as the organizing principle.** Token selection, layer routing, early exits, mixed precision, and test-time adaptation all condition expenditure on the sample, task, or hardware environment rather than applying one fixed reduced model.

- **TransPrune reports more than a 50% reduction in inference TFLOPs while maintaining performance.** Its training-free policy combines token transition variation with instruction-guided attention, treating visual-token pruning as both a representation-dynamics and task-relevance problem.
Source: *TransPrune: Token Transition Pruning for Efficient Large Vision-Language Model*, `paper_abstract:2a4bd7097f671dc14bbdf97a71b4628d878a813b778df0967acd657df5b8bd17`.

- **Deep-layer token importance may become unreliable.** *When Token Pruning is Worse than Random* identifies an “information horizon”; the reconciliation reports that beyond approximately the twentieth layer, existing training-free pruning policies can fail to outperform random pruning. This is an important warning against treating attention or saliency as a universally calibrated importance score.
Source: `paper_abstract:c300cd71b9161322cd49b3f1555e0523dda03808aa6e7a11ad9abb2abf49f926`.

- **Task structure can make pruning substantially more effective.** **DocPrune** exploits background sparsity, question relevance, and comprehension signals in document question answering, with the source reconciliation reporting throughput improvements of approximately **3.0×–3.3×** without additional training.
Source: `paper_abstract:1ecc4fdf9b6531fe8c918025b4338cfac750d1c8eba1971ec0c94c28f761f60d`.

- **Sparse interaction is emerging as an alternative to deleting evidence.** **VISOR** dynamically selects sparse vision-language interactions while preserving the full visual-token set, addressing the information bottleneck introduced by irreversible token reduction.
Source: `paper_abstract:18f8bf3ce5c6de4dd625cd8b6dd47a420abdb746249ebb7be667c28133292f1d`.

- **Long-video efficiency increasingly starts before the main transformer.** The autoregressive-gazing method associated with *Attend Before Attention* reportedly reduces visual tokens by **4×–100×**, accelerates multimodal models by up to **19×**, and targets understanding of **1,000-frame, 4K-resolution video**. Its field-level significance is that upstream patch selection can save both vision-encoder and language-model work.
Source: `paper_abstract:4033ba964a30049f652ba275038d749099e3c188ffacf4889358fe2303698342`.

- **Practical edge efficiency is hardware-specific.** **CPUBone** explicitly targets devices with low parallelization capabilities, while **NuWa** derives lightweight class-specific ViTs for constrained devices. Talks on Snapdragon and mobile generation evaluate CPU utilization, memory consumption, frame rate, operator design, and long-duration stability rather than relying solely on theoretical FLOPs.

- **The source-pack summary attributes a nearly 4× inference advantage to an NPU-first mobile-generation implementation over a general-purpose mobile-GPU path.** Because this claim is available through a transcript summary rather than a paper table in the pack, it should be presented as a deployment case study pending validation against the complete talk.
Source unit: `event_media_caption:yt-lost-recordings-20260917-caption:9CW6fEbMEf0:segment:00119`.

- **Test-time scaling and test-time adaptation are related but distinct.** Dynamic routing such as **Vizor** changes the amount of inference work without necessarily changing model state. **ViT³**, **FOZO**, **Test-Time Distillation**, and **AdaBet** instead make post-deployment learning or adaptation cheaper through linear-complexity test-time training, forward-only zeroth-order prompt updates, distillation, or selective layer training.

- **Efficiency evaluation remains fragmented.** The supplied excerpts contain strong claims about TFLOPs, throughput, token reduction, and acceleration, but generally do not expose the complete benchmark matrices, device configurations, batch sizes, quality deltas, or energy measurements needed for direct cross-paper ranking.

## Detailed Analysis

### From Static Compression to Conditional Computation

The central change is architectural rather than merely numerical. Quantization and compact backbones continue to matter, but they are increasingly embedded in a wider control system that decides whether particular tokens, layers, frames, interactions, or updates should be executed. This produces three distinct efficiency levers:

1. **Admission control:** reduce the inputs entering an expensive stage, as in frame skipping, patch selection, keyframe selection, or visual-token pruning.
2. **Interaction control:** preserve representations but restrict which components communicate, as in sparse vision-language interaction or dynamically routed self-attention.
3. **Adaptation control:** restrict which parameters or prompts are updated after deployment, as in selective layer training, forward-only optimization, or test-time distillation.

This taxonomy clarifies why methods with similar FLOP reductions can behave differently. Removing a patch before the vision encoder avoids all downstream processing for that patch, but creates an irreversible observation bottleneck. Pruning inside the language model preserves the full cost of vision encoding but can use later, task-conditioned information. Sparse interaction retains evidence for later use, although storage and some representation-processing costs remain. Selective adaptation can recover performance under distribution shift, but adds optimizer state, repeated forward passes, or persistent model changes.

**TransPrune** occupies the task-conditioned pruning category. Its reported use of token transition variation attempts to infer importance from how token representations evolve, while instruction-guided attention introduces query relevance. The reported reduction of more than half of inference TFLOPs is consequential because it is training-free: it can potentially be attached to an existing LVLM without a new optimization cycle. Its limitation follows from the same design. If transition or attention signals are poorly calibrated in later layers, the pruning policy may spend computation to estimate importance without making a better decision.

**Vizor**, represented in the source pack by a talk summary, takes another route: route self-attention layers according to task difficulty rather than lowering token count. This preserves the input representation while making network depth or layer use conditional. Such routing is closer to test-time compute scaling in language models: easy inputs receive a short path, while difficult inputs retain access to more computation. The missing evidence is a common evaluation protocol that compares routing, token pruning, sparse interaction, and mixed precision at equal quality and on identical hardware.

### Token Pruning Meets Its Information Horizon

Visual-token pruning has become the most visible efficiency technique for VLLMs because visual contexts can contain hundreds or thousands of tokens before text generation starts. Yet token pruning is not simply an implementation optimization. It is a learned or heuristic compression policy that determines which evidence the model will be permitted to use later.

**TransPrune** represents the sophisticated-policy position: estimate importance through representation transition and instruction-conditioned attention. **DocPrune** adds stronger task priors. Documents are structurally sparse; large regions may be blank, decorative, or irrelevant to the question. DocPrune therefore combines background awareness, question relevance, and comprehension awareness. The reported 3.0×–3.3× throughput improvement suggests that domain structure can make token selection more reliable than generic visual saliency. It also shows why “best pruning policy” is unlikely to be task-independent: document QA has a very different evidence distribution from fine-grained recognition, chart reasoning, or spatial counting.

The counterpoint is **When Token Pruning is Worse than Random**. Its reported information horizon implies that token-importance signals become less useful in sufficiently deep layers. One interpretation is representational homogenization: after extensive mixing, individual visual tokens may no longer carry locally separable importance. Another is that attention-derived rankings describe internal routing rather than causal necessity. Either way, a complex score can become a noisy estimator whose errors systematically delete useful evidence.

This result supports several design consequences:

- **Prune early only when early signals are reliable.** Early pruning maximizes compute savings but is least informed by high-level reasoning.
- **Use task-conditioned policies where explicit structure exists.** DocPrune’s question and background signals are more interpretable than a generic attention score.
- **Avoid repeated aggressive pruning merely because deeper layers are more expensive.** The information horizon suggests that later-stage ranking may not justify its own complexity.
- **Treat random pruning as a required baseline.** A method that does not beat random selection at the same retention ratio has not demonstrated useful importance estimation.
- **Consider sparse interaction where deletion risk is unacceptable.** VISOR’s approach retains the evidence while reducing how often cross-modal processing occurs.

The practical implication is not that random pruning should become the default everywhere. It is that pruning experiments need stronger controls: random retention, spatially uniform sampling, fixed-stride selection, and simple magnitude or attention baselines. Results should also be reported by pruning location, not just aggregate retention ratio.

### Sparse Interaction Versus Irreversible Compression

**VISion On Request** challenges the premise that efficiency must come from shortening the visual sequence. It sparsifies vision-language interactions and dynamically allocates those interactions according to sample complexity. This is a meaningful architectural separation: the system can retain a complete visual representation while limiting the expensive coupling between modalities.

The distinction matters most for tasks with uncertain evidence locality. In document QA, the question can often identify relevant areas. In open-ended image description or adversarially composed scenes, relevance may only become apparent after several reasoning steps. Early token deletion can prevent recovery; sparse interaction can defer access rather than eliminate it.

The trade-off is that retention is not free. Full visual features still require memory, and depending on where sparsity is introduced, the vision encoder may still process every patch. Sparse operators can also perform poorly if the target runtime lacks efficient support for irregular attention patterns. Thus, a method that reduces theoretical multiply-adds may not lower latency on an NPU or mobile GPU if it introduces gathers, index manipulation, dynamic shapes, or synchronization.

This is where the paper evidence and deployment talks converge. The algorithmic question—delete tokens or sparsify interactions—cannot be settled using FLOPs alone. The correct choice depends on:

- whether the vision encoder or language model dominates latency;
- whether the device efficiently supports sparse execution;
- how much memory is required to retain inactive features;
- whether the task can identify relevance before semantic reasoning;
- and whether worst-case accuracy matters more than mean throughput.

The source pack does not provide a shared benchmark comparing TransPrune, DocPrune, VISOR, and random pruning under a single runtime. Consequently, their reported improvements should be read as demonstrations of different operating points, not as a definitive ranking.

### Long-Video Scaling Moves Selection Upstream

Video intensifies every efficiency problem: the number of visual tokens grows across both space and time, redundant frames are common, and high-resolution processing can make the vision encoder itself a dominant cost. *Attend Before Attention: Efficient and Scalable Video Understanding via Autoregressive Gazing* addresses this by selecting informative visual regions before standard transformer attention. The source reconciliation refers to the method as **AutoGaze** and reports **4×–100× token reduction**, up to **19× acceleration**, and operation on **1,000-frame 4K video**.

The method’s significance is not only the magnitude of the reported reduction. Many VLM acceleration methods reduce tokens only after vision encoding, which leaves the ViT cost largely untouched. Upstream gazing can avoid both vision-encoder and language-model work. This changes the system bottleneck rather than optimizing only the final multimodal stage.

Autoregressive selection also introduces a temporal policy: what the model chooses to inspect next depends on what it has already observed. That can be more efficient than uniform frame sampling because video redundancy is highly nonuniform. It is also more difficult to validate. A selector may work well on videos where salient events persist or have strong visual cues, yet miss brief events, small objects, text, or evidence whose relevance only becomes clear from the question.

The matched-paper context includes **FOCUS: Efficient keyframe selection for long video understanding** and **FlexSelect: Flexible token selection for efficient long video understanding**, but the supplied pack does not provide independent paper records or result tables for those works. They are useful indicators of a broader research cluster, not sufficient evidence for comparative claims.

At the extreme edge, the **Blend-Skip** talk applies admission control at the frame level for nano-drone detection. It skips empty frames to reduce computation and increase throughput while maintaining the task’s reported accuracy. Its success should not be generalized to arbitrary early exit. Empty-scene rejection is a structured gate with a relatively clear negative class; semantic early exits are harder because many deep networks consolidate their decisions in later layers. The stronger lesson is that early exit works best when attached to an operationally meaningful condition, not simply to an intermediate confidence threshold.

### Hardware-Algorithm Co-Design Defines Real On-Device Efficiency

The on-device sources reject the assumption that a model efficient on a high-parallelism GPU will remain efficient on mobile or embedded hardware. **CPUBone: Efficient Vision Backbone Design for Devices with Low Parallelization Capabilities** makes the mismatch explicit in its problem formulation. Architectures optimized for abundant parallel execution can incur poor utilization, excessive synchronization, or unfavorable memory behavior on CPUs and constrained processors.

**NuWa** approaches the problem by deriving lightweight, class-specific Vision Transformers through self-knowledge purification and closed-form optimization. Class specialization can remove capacity irrelevant to a deployment’s label set, trading open-ended generality for a smaller operational model. This is compelling for fixed-function edge applications, but less suitable when class vocabularies change frequently or when open-world detection is required.

**NanoSD** targets real-time image restoration with an edge-efficient diffusion foundation model, while **Seele** accelerates 3D Gaussian Splatting on mobile devices using GPU-oriented preprocessing and contribution-aware rasterization. These works show that edge optimization is not restricted to classification backbones. Generative restoration and neural rendering require optimization across iterative model execution, preprocessing, data movement, and rasterization.

The talks supply the system-level metrics often absent from algorithmic summaries:

- The Snapdragon deployment session examines quantization together with CPU utilization, memory consumption, frame rate, and long-duration stability.
- The streaming-video-generation session emphasizes custom operators and hardware-aware kernel design to reduce latency and memory footprint.
- The mobile high-fidelity generation session uses Core ML and Onyx and reports substantial speedups and improved portability.
- The agentic visual-intelligence session demonstrates forensic search, pose and gaze estimation, and virtual try-on on edge hardware such as an AIPC.

The source-pack summary attributes nearly a 4× inference advantage to an NPU-first implementation over a general-purpose mobile-GPU path. Even pending full transcript verification, the direction is credible: an architecture restricted to NPU-native operators can outperform a theoretically leaner model that repeatedly falls back to CPU or GPU execution. The field-level conclusion is that deployability is a property of the **model-runtime-hardware combination**, not the model graph in isolation.

A rigorous on-device benchmark should therefore report at least latency distribution, peak and sustained memory, power or energy per result, thermal behavior, precision, batch size, operator fallback, and quality. None can be safely reconstructed from FLOPs alone.

### Test-Time Scaling Is Becoming Test-Time Learning

“Test-time scaling” covers two technically different practices. The first is **adaptive inference**, where the model remains fixed but receives more or less compute depending on uncertainty or task difficulty. Dynamic routing, selective attention, extra visual glimpses, and early exits belong here. The second is **test-time learning**, where prompts, parameters, representations, or student models are updated after deployment.

**ViT³: Unlocking Test-Time Training in Vision** addresses the computational burden of the second category through a vision test-time-training architecture with linear computational complexity and parallelizable computation. Its importance is architectural: if adaptation is built into the sequence model rather than bolted onto a conventional transformer, test-time training may become practical at larger visual sequence lengths.

**FOZO: Forward-Only Zeroth-Order Prompt Optimization for Test-Time Adaptation** removes the need for conventional backpropagation through the full model. Forward-only zeroth-order optimization is attractive where gradient storage is unaffordable or automatic differentiation is unavailable. The likely trade-off is evaluation count: zeroth-order methods generally exchange gradient memory for repeated forward evaluations. The supplied excerpt does not expose the paper’s benchmark-specific query counts, latency, or quality results, so those quantities require verification from the PDF.

**AdaBet** selects layers for efficient on-device training without gradient-based selection. Selective updating can sharply reduce memory because only part of the network needs optimizer and activation state. It also makes adaptation policy itself a design problem: updating too few layers may not capture a shift, while updating inappropriate layers can damage previously useful representations.

**Test-Time Distillation for Continual Model Adaptation** addresses continual distribution shift through distillation rather than relying only on conventional self-supervised objectives. Continual adaptation is qualitatively harder than one-shot calibration because the model’s state accumulates across time. Incorrect pseudo-targets can cause drift, and evaluation order becomes part of the benchmark.

These methods should not be conflated with “more inference samples.” Test-time learning creates persistent state and therefore raises additional product questions:

- Can adaptation be rolled back?
- Is state shared across users or isolated per device?
- What data are retained?
- How is catastrophic drift detected?
- What is the energy cost across repeated updates?
- Does adaptation improve the current domain at the expense of prior domains?

The conference evidence establishes computational plausibility, but the source pack does not yet establish a common safety and systems protocol for stateful on-device adaptation.

### Quantization, Architecture Search, and the Limits of Proxy Metrics

Quantization is also becoming conditional and semantics-aware. The LS-ViT talk describes low-bit post-training quantization for Vision Transformers using a least-squares approximation to Hessian information. The EDGE workshop paper **A KL Lens on Quantization** proposes forward-only sensitivity analysis for mixed-precision hybrid SSM–Transformer models. **SegQuant** makes quantization semantics-aware for diffusion models. Together, these works move beyond uniform bit-width reduction: precision becomes another resource allocated according to sensitivity, semantic role, or architecture component.

**Vision-Oriented Lightweight Neural Architecture Search with Budget-Adaptive Evaluation** attacks a related problem during search. Budget-adaptive evaluation is important because an architecture’s apparent quality depends on how much training or measurement budget it receives. The NAS workshop talk adds a second objective—fairness disparities across genders—showing that efficiency optimization can change subgroup behavior. Architecture type and hyperparameters therefore affect more than aggregate accuracy and latency.

These developments expose the weakness of single-axis evaluation. A low-bit model may reduce storage but incur dequantization overhead. A sparse model may reduce arithmetic but execute irregularly. A class-specific model may be highly efficient but fail when the class set expands. An adaptive model may improve mean latency while worsening tail latency. A continually adapting model may perform well immediately after a shift but become unstable over long streams.

The conference’s strongest field-level message is accordingly methodological: **efficiency must be measured at the level where it is claimed**. Algorithmic efficiency requires controlled compute-quality comparisons; device efficiency requires real hardware; continual adaptation requires stream-order and stability analysis; and scalable multimodal inference requires separating vision-encoder, cross-modal, and autoregressive decoding costs.

## Slide Brief

1. **From Smaller Models to Smarter Compute Allocation**
- Efficiency is shifting from uniform compression to token, layer, interaction, precision, and adaptation policies conditioned on difficulty and hardware.
- Visual: three levers—admission, interaction, adaptation.

2. **Token Pruning’s Information Horizon**
- TransPrune: more than 50% TFLOP reduction while maintaining performance.
- DocPrune: reported 3.0×–3.3× throughput.
- Counterpoint: deep-layer importance policies can perform worse than random.
- Message: complexity is not evidence of better selection.

3. **Delete Evidence or Defer Interaction?**
- Token reduction: largest savings, highest irreversible-information risk.
- VISOR: retain visual tokens, sparsify vision-language interaction.
- AutoGaze: move selection upstream; reported 4×–100× token reduction and up to 19× acceleration.

4. **On-Device Efficiency Is a Systems Property**
- CPUBone, NuWa, NanoSD, and Seele address low parallelism, specialization, generation, and rendering.
- Measure operator support, memory, sustained frame rate, power, and thermal stability—not only FLOPs.
- NPU-first design is a deployment strategy, not a final compiler step.

5. **Test-Time Scaling Becomes Stateful**
- Adaptive inference: route more compute to difficult samples.
- Test-time learning: ViT³, FOZO, Test-Time Distillation, AdaBet.
- Product question: how to gain adaptation without drift, memory growth, or ungoverned per-device state.

## References And Sources

### Research and synthesis records

- Research ID: `cvpr2026-live-production:08_efficient_edge_vision:84cdc6ae33be`
- Query plan: `analysis/provenance/query_plans/08_efficient_edge_vision.json`
- Topic reconciliation:
- `analysis/topic_reconciliations/08_efficient_edge_vision.json`
- `analysis/topic_reconciliations/08_efficient_edge_vision.md`
- Exhaustive summaries:
- `analysis/exhaustive_summaries/08_efficient_edge_vision__papers.md`
- `analysis/exhaustive_summaries/08_efficient_edge_vision__transcripts.md`
- Full-read topic extraction: `storage/extractions/cvpr2026-live-production/llm-full-read/by-topic/08_efficient_edge_vision.json`
- Full-read receipt: `storage/workflow-runs/cvpr2026-live-production/14A-llm-full-read-extraction-receipt.json`
- Reference ledger: `analysis/topic_reference_ledgers/08_efficient_edge_vision.json`
- Paper-matching research:
`<redacted:home_path>/github-repos/neurips-foundation-conf-pipeline-cvpr2026/conferences/cvpr2026/storage/paper-matching/cvpr2026-live-production/08_efficient_edge_vision/paper_gpt_researcher_findings.md`

The full-read record reports complete processing of 23,899 expected units with no failures; 1,640 transcript windows and paper abstracts were assigned to this topic.

### Principal papers

- **TransPrune: Token Transition Pruning for Efficient Large Vision-Language Model**
Extraction ID: `paper:2a4bd7097f671dc14bbdf97a71b4628d878a813b778df0967acd657df5b8bd17`
Artifact: `storage/download-corpus/artifacts/paper_pdf/2a4bd7097f671dc14bbdf97a71b4628d878a813b778df0967acd657df5b8bd17.pdf`

- **When Token Pruning is Worse than Random: Understanding Visual Token Information in VLLMs**
Extraction ID: `paper:c300cd71b9161322cd49b3f1555e0523dda03808aa6e7a11ad9abb2abf49f926`
Artifact: `storage/download-corpus/artifacts/paper_pdf/c300cd71b9161322cd49b3f1555e0523dda03808aa6e7a11ad9abb2abf49f926.pdf`

- **DocPrune: Efficient Document Question Answering via Background, Question, and Comprehension-aware Token Pruning**
Extraction ID: `paper:1ecc4fdf9b6531fe8c918025b4338cfac750d1c8eba1971ec0c94c28f761f60d`
Artifact: `storage/download-corpus/artifacts/paper_pdf/1ecc4fdf9b6531fe8c918025b4338cfac750d1c8eba1971ec0c94c28f761f60d.pdf`

- **VISion On Request: Enhanced VLLM efficiency with sparse, dynamically selected, vision-language interactions**
Extraction ID: `paper:18f8bf3ce5c6de4dd625cd8b6dd47a420abdb746249ebb7be667c28133292f1d`
Artifact: `storage/download-corpus/artifacts/paper_pdf/18f8bf3ce5c6de4dd625cd8b6dd47a420abdb746249ebb7be667c28133292f1d.pdf`

- **Attend Before Attention: Efficient and Scalable Video Understanding via Autoregressive Gazing**
Extraction ID: `paper:4033ba964a30049f652ba275038d749099e3c188ffacf4889358fe2303698342`
Artifact: `storage/download-corpus/artifacts/paper_pdf/4033ba964a30049f652ba275038d749099e3c188ffacf4889358fe2303698342.pdf`

- **CPUBone: Efficient Vision Backbone Design for Devices with Low Parallelization Capabilities**
Extraction ID: `proceedings_paper:cvf_findings:cvf_5e25192d5b1fd26b6e39`
Artifact: `storage/papers/proceedings/cvf_findings/cvf_5e25192d5b1fd26b6e39.pdf`

- **NuWa: Deriving Lightweight Class-Specific Vision Transformers for Edge Devices**
Paper ID: `paper:6d54bf73b74c7ea9d8b5457f8539861333a708ac7f39a90f6a43cab3055ab682`
Extracted text: `storage/corpus/paper-text/cvpr2026-main-paper-6d54bf73b74c7ea9d8b5457f8539861333a708ac7f39a90f6a43cab3055ab682-9b2a361d5f79.txt`

- **ViT³: Unlocking Test-Time Training in Vision**
Paper ID: `paper:c4549fd70ed235de0c8aba7436d6bb0d0eb7b1447445540148f78233c807c5b2`
Extracted text: `storage/corpus/paper-text/cvpr2026-main-paper-c4549fd70ed235de0c8aba7436d6bb0d0eb7b1447445540148f78233c807c5b2-84a71a09dd49.txt`

- **FOZO: Forward-Only Zeroth-Order Prompt Optimization for Test-Time Adaptation**
Extraction ID: `paper:5e42156721be8d13d8551c4d473f977a270f7cfe5fd523f05d3e52e84c408181`
Artifact: `storage/download-corpus/artifacts/paper_pdf/5e42156721be8d13d8551c4d473f977a270f7cfe5fd523f05d3e52e84c408181.pdf`

- **Test-Time Distillation for Continual Model Adaptation**
Extraction ID: `proceedings_paper:cvf_findings:cvf_13227e5cd6bfedd70d0d`
Artifact: `storage/papers/proceedings/cvf_findings/cvf_13227e5cd6bfedd70d0d.pdf`

- **AdaBet: Gradient-free Layer Selection for Efficient Training of Deep Neural Networks**
Extraction ID: `paper:0d65c7ed222d17996ea21051578f2c4500100310bb82631f7ddb85aae4ffa2b1`
Artifact: `storage/download-corpus/artifacts/paper_pdf/0d65c7ed222d17996ea21051578f2c4500100310bb82631f7ddb85aae4ffa2b1.pdf`

- **NanoSD: Edge Efficient Foundation Model for Real Time Image Restoration**
Extraction ID: `paper:1649bdb523a7a3d5f210cee6b9b86ef66c75f718058b73382541cae1e6f673c2`
Artifact: `storage/download-corpus/artifacts/paper_pdf/1649bdb523a7a3d5f210cee6b9b86ef66c75f718058b73382541cae1e6f673c2.pdf`

- **Vision-Oriented Lightweight Neural Architecture Search with Budget-Adaptive Evaluation**
Extraction ID: `paper:734ace1026e9fef30136daaae4abc4d05db0125964c2487ab5147183986cb651`
Artifact: `storage/download-corpus/artifacts/paper_pdf/734ace1026e9fef30136daaae4abc4d05db0125964c2487ab5147183986cb651.pdf`

- **SegQuant: A Semantics-Aware and Generalizable Quantization Framework for Diffusion Models**
Paper ID: `paper:e48874822206de9f1f60f8ced47aa81d5617e3ecf8a7a43fad482a28e460e21a`
Extracted text: `storage/corpus/paper-text/cvpr2026-main-paper-e48874822206de9f1f60f8ced47aa81d5617e3ecf8a7a43fad482a28e460e21a-c6e62fab4691.txt`

- **Seele: A Unified Acceleration Framework for Real-Time Gaussian Splatting on Mobile Devices**
Paper ID: `paper:ff9db885386d4641ae24c7c7196c902a592878299e58cee58fa18884beb28bdb`
Extracted text: `storage/corpus/paper-text/cvpr2026-main-paper-ff9db885386d4641ae24c7c7196c902a592878299e58cee58fa18884beb28bdb-4a88fda4e0cb.txt`

- **A KL Lens on Quantization: Fast, Forward-Only Sensitivity for Mixed-Precision SSM–Transformer Models**
Paper ID: `workshop_paper:thecvf.com/CVPR/2026/Workshop/EDGE:sbjLkIbvsW`
Extracted text: `storage/workshops/papers/thecvf-com_cvpr_2026_workshop_edge/text/cvpr2026-workshop-thecvf-com_cvpr_2026_workshop_edge-sbjLkIbvsW-2436b18d8e27.txt`

### Talks and deployment artifacts

- **Blend-Skip: Early-Exit Object Detection Onboard Nano-Drones**
Unit: `event_media_caption:yt-organizer-channels-20260917-caption:ge9SUr72ukQ:segment:00028`
Transcript: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/ge9SUr72ukQ.json`

- **Optimizing and Deploying Models on Qualcomm Hardware**
Unit: `event_media_caption:yt-organizer-channels-20260917-caption:_aIHIzUByGg:segment:00044`
Transcript: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/_aIHIzUByGg.json`

- **Streaming Video Generation: From Pipelines to Operators**
Unit: `event_media_caption:yt-organizer-channels-20260917-caption:UwPxNcEub2Y:segment:00125`
Transcript: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/UwPxNcEub2Y.json`

- **Agentic Visual Intelligence on the Edge**
Unit: `event_media_caption:yt-organizer-channels-20260917-caption:IjwaqrGb670:segment:00100`
Transcript: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/IjwaqrGb670.json`

- **Mobile High-Fidelity Image Generation and Inference Acceleration**
Unit: `event_media_caption:yt-lost-recordings-20260917-caption:9CW6fEbMEf0:segment:00119`
Transcript: `storage/transcription-ocr/evidence-lanes/yt-lost-recordings-20260917-caption/transcripts/9CW6fEbMEf0.json`

- **Vizor efficient visual-language model presentation**
Unit: `event_media_caption:r6-asr-fallback:qTPCkUwDpZM:segment:00000`
Transcript: `storage/transcription-ocr/evidence-lanes/r6-asr-fallback/transcripts/qTPCkUwDpZM.txt`

- **LS-ViT presentation**
Unit: `event_media_caption:yt-site-backlog-20260917-gemini:Mncw5CDm8qA:segment:00000`
Transcript: `storage/transcription-ocr/evidence-lanes/yt-site-backlog-20260917-gemini/transcripts/Mncw5CDm8qA.json`

### Web and project resources

- SALMUBench project resource: `http://cvc-mmu.github.io/salmubench`
- The matching artifact also assigns `https://openreview.net/forum?id=07895c95d05181c0a59e` to both *Fast Segment Anything* and *Faster R-CNN*. Because that mapping is internally conflicting, it was not used for analytical claims in this report.

## Cross-References

- Current-topic paper summary: `analysis/exhaustive_summaries/08_efficient_edge_vision__papers.md`
- Current-topic transcript summary: `analysis/exhaustive_summaries/08_efficient_edge_vision__transcripts.md`
- Current-topic reconciliation: `analysis/topic_reconciliations/08_efficient_edge_vision.md`
- Current-topic reference validation: `analysis/topic_reference_validation/08_efficient_edge_vision.md`

Related conference threads visible in the source pack include:

- **Long-video understanding and keyframe selection**, through *Attend Before Attention*, FOCUS, and FlexSelect.
- **Quantization and efficient generation**, through LS-ViT, SegQuant, NanoSD, the EDGE workshop, and mobile image-generation talks.
- **Continual and test-time adaptation**, through ViT³, FOZO, Test-Time Distillation, and AdaBet.
- **Neural architecture search and responsible efficiency**, through budget-adaptive NAS and the workshop discussion of accuracy–fairness trade-offs.
- **Open-world reliability and OOD detection**, through *Mind the Way You Select Negative Texts* and UNI-OOD.
- **Model unlearning and deployment governance**, through SALMUBench/CLIPErase and *Unlearning without Forgetting*.

No separate deep-dive report paths were supplied for this topic.

## Recommendations

1. **Build the main narrative around conditional computation, not a catalog of compression methods.** Organize the deck and follow-up analysis by admission control, interaction control, hardware execution, and adaptation control.

2. **Make the information-horizon result the critical counterweight to pruning enthusiasm.** Verify the approximate layer threshold, tested VLLMs, retention ratios, and benchmark-specific behavior directly from the paper before using “beyond the twentieth layer” as a headline.

3. **Compare efficiency at matched quality and on matched hardware.** For TransPrune, DocPrune, VISOR, and AutoGaze, extract complete tables covering task scores, sequence lengths, batch sizes, latency, memory, and hardware. TFLOP and token-retention figures alone are not directly comparable.

4. **Separate savings by pipeline stage.** Report vision-encoder, cross-modal, prefill, and autoregressive-decoding costs independently. This will make clear why upstream gazing can have a different systems effect from language-model-only pruning.

5. **Use random pruning as a mandatory baseline in internal VLM experiments.** Also include spatially uniform sampling and fixed-stride baselines. A learned selector should justify both its prediction overhead and its accuracy advantage.

6. **Prototype sparse interaction and token deletion as separate product modes.** Token deletion may be appropriate for latency-critical, structured tasks; sparse interaction may be safer for open-ended or high-recall applications.

7. **Adopt a device-native benchmark sheet.** Include median and tail latency, sustained frame rate, peak memory, energy, thermal throttling, operator fallback, compilation success, and quality. Run measurements on the actual target CPU, GPU, and NPU.

8. **Treat test-time adaptation as a state-management feature.** Require rollback, drift detection, per-user isolation, update budgets, and non-regression tests before deploying ViT³-, FOZO-, distillation-, or AdaBet-like adaptation.

9. **Prioritize full-paper review of four anchor works:** *When Token Pruning is Worse than Random*, *VISion On Request*, *Attend Before Attention*, and *ViT³*. Together they cover the core strategic choices: whether to delete evidence, sparsify interaction, move selection upstream, or update at test time.

10. **Keep transcript-only numerical claims visually distinct in the deck.** The NPU-first speedup and other deployment claims should be labeled as talk-reported until device configuration and measurement methodology are confirmed.

## Questions For Further Investigation

- On which VLLM families, tasks, and token-retention ratios does the reported information horizon appear? Is the approximate twentieth-layer threshold architecture-specific?

- Does random pruning remain competitive under tasks requiring OCR, counting, small-object recognition, or precise spatial grounding, or primarily on aggregate multimodal benchmarks?

- How much wall-clock overhead do TransPrune’s transition and instruction-guided scores introduce relative to the FLOPs they eliminate?

- Which named benchmarks support DocPrune’s reported 3.0×–3.3× throughput gains, and what are the corresponding accuracy changes and document-resolution settings?

- For VISOR, how much compute is spent retaining and storing the complete visual-token set? Do sparse interaction patterns execute efficiently on commodity mobile NPUs?

- Are AutoGaze’s reported 4×–100× reductions and 19× acceleration measured end-to-end, or only for selected model stages? What hardware, batch size, video codec, and quality criteria were used?

- How robust is autoregressive gazing to brief events, small text, scene cuts, adversarial distractors, and questions whose relevant evidence appears late?

- Does the nearly 4× NPU-first advantage persist under matched precision, image resolution, generation quality, and thermal conditions? The full talk and implementation configuration require review.

- What is FOZO’s forward-evaluation cost relative to backpropagation-based adaptation, and at what point does repeated zeroth-order evaluation erase its memory advantage?

- How do ViT³ and Test-Time Distillation prevent drift across long, nonstationary streams? Are updates reversible, and are results sensitive to stream order?

- Can AdaBet’s selected layers be determined once per device, or must selection be repeated for each user or distribution shift?

- Which efficiency methods preserve calibration, OOD detection, subgroup fairness, and worst-case recall after pruning or quantization?

- The reconciliation mentions an extreme-edge nanosatellite deployment, but its underlying transcript unit and artifact path are not present in the supplied selected records. Can that source be recovered before the claim is used?

- Can the internally conflicting OpenReview mapping for *Fast Segment Anything* and *Faster R-CNN* be corrected or removed from the matching artifact?

- What common benchmark could compare token deletion, sparse interaction, dynamic depth, quantization, and test-time adaptation under a single quality, energy, and latency budget?
