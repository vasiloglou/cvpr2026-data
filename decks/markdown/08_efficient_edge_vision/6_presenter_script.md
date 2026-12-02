# Structured Presenter Script

### [SLIDE 1] sl_01_efficient-scalable-on-device-and-test-time
**SAY:**
> Efficient, Scalable, On-Device, and Test-Time Scaling. Efficient, Scalable, On-Device, and Test-Time Scaling: the field frame and its anchor evidence. TransPrune: Token Transition Pruning for Efficient Large Vision-Language Model is the source to keep in mind here.

### [SLIDE 2] s-events
**SAY:**
> What this talk draws on. Prepared by Nikolaos Vasiloglou. TransPrune: Token Transition Pruning for Efficient Large Vision-Language Model is the source to keep in mind here.

### [SLIDE 3] sl_02_from-static-compression-to-conditional-com
**SAY:**
> From static compression to conditional computation. From static compression to conditional computation: Two paradigms side by side: uniform static compression versus conditional computation split into three control levers keyed to difficulty. TransPrune: Token Transition Pruning for Efficient Large Vision-Language Model is the source to keep in mind here.

### [SLIDE 4] sl_03_prune-visual-tokens-where-they-cost-the-mo
**SAY:**
> Prune visual tokens where they cost the most. Prune visual tokens where they cost the most: TransPrune pipeline: visual tokens scored by transition variation and instruction-guided attention, low-value tokens dropped before expensive stages. TransPrune: Token Transition Pruning for Efficient Large Vision-Language Model is the source to keep in mind here.

### [SLIDE 5] sl_04_slow-fast-agents-allocate-compute-only-whe
**SAY:**
> Slow-fast agents: allocate compute only when grounding is hard. Slow-fast agents: allocate compute only when grounding is hard: I-Shift's slow-fast routing compared against larger dense baselines, showing parameter count versus performance under difficulty-conditioned compute. iSHIFT: Lightweight Slow-Fast GUI Agent with Adaptive Perception is the source to keep in mind here.

### [SLIDE 6] sl_05_route-capacity-don-t-just-add-it-cluster-a
**SAY:**
> Route capacity, don't just add it: cluster-aware upcycling. Route capacity, don't just add it: cluster-aware upcycling: Dense model upcycled into an MoE; cluster-aware initialization routes inputs to specialized experts, avoiding the collapse seen with sparse upcycling. Enhancing Mixture-of-Experts Specialization via Cluster-Aware Upcycling is the source to keep in mind here.

### [SLIDE 7] sl_06_what-visual-tokens-are-and-why-they-domina
**SAY:**
> What visual tokens are and why they dominate inference cost. What visual tokens are and why they dominate inference cost: Image split into patches, embedded as visual tokens, fed with text into the transformer, with pruning removing a large fraction before decoding. HAWK: Head Importance-Aware Visual Token Pruning in Multimodal Models is the source to keep in mind here.

### [SLIDE 8] sl_07_task-structure-makes-token-pruning-far-mor
**SAY:**
> Task structure makes token pruning far more effective. Task structure makes token pruning far more effective: DocPrune scoring a document page with three signal channels feeding a token selector that yields a sparse retained set. DocPrune: Efficient Document Question Answering via Background, Question, and Comprehension-aware Token Pruning is the source to keep in mind here.

### [SLIDE 9] sl_08_the-information-horizon-when-importance-ca
**SAY:**
> The information horizon: when importance can fail. The information horizon: when importance can fail: Curve of importance-ranking quality versus layer depth, crossing below the random-selection baseline past the information horizon. When Token Pruning is Worse than Random: Understanding Visual Token Information in VLLMs is the source to keep in mind here.

### [SLIDE 10] sl_09_from-flops-to-measured-latency-and-joint-p
**SAY:**
> From FLOPs to measured latency and joint pruning. From FLOPs to measured latency and joint pruning: Two-axis map of pruning strategies against measured speedup versus accuracy retention, on real hardware. Collaborative Multi-Mode Pruning for Vision-Language Models is the source to keep in mind here.

### [SLIDE 11] sl_10_delete-evidence-or-defer-interaction
**SAY:**
> Delete evidence or defer interaction? Delete evidence or defer interaction?: Two axes: savings magnitude vs. information-loss risk, placing token deletion and sparse interaction at opposite operating points. VISion On Request: Enhanced VLLM efficiency with sparse, dynamically selected, vision-language interactions is the source to keep in mind here.

### [SLIDE 12] sl_11_move-selection-upstream-for-long-video
**SAY:**
> Move selection upstream for long video. Move selection upstream for long video: Pipeline contrasting post-encoder pruning against upstream autoregressive gazing that cuts both ViT and LLM cost. Attend Before Attention: Efficient and Scalable Video Understanding via Autoregressive Gazing is the source to keep in mind here.

### [SLIDE 13] sl_12_standby-vs-focus-dual-mode-token-compressi
**SAY:**
> Standby vs. focus: dual-mode token compression. Standby vs. focus: dual-mode token compression: Two-tier token pool where a small focus set gets full attention and a large standby set is cheaply retained, with promotion between tiers. Points-Long is the source to keep in mind here.

### [SLIDE 14] sl_13_compress-the-cache-not-the-evidence
**SAY:**
> Compress the cache, not the evidence. Compress the cache, not the evidence: KV cache compression pipeline: SVD-compressed key/value store with attention-aware partial decompression feeding decode. Attention-aware Inference Optimizations for Large Vision-Language Models with Memory-efficient Decoding is the source to keep in mind here.

### [SLIDE 15] sl_14_why-flops-mislead-latency-lives-in-operato
**SAY:**
> Why FLOPs mislead: latency lives in operators and memory. Why FLOPs mislead: latency lives in operators and memory: FLOP-optimal model versus system-optimal model across three cost axes that FLOPs ignore: memory traffic, operator fallback, and thermal sustain. Optimizing and Deploying Models on Qualcomm Hardware is the source to keep in mind here.

### [SLIDE 16] sl_15_skip-work-before-it-costs-you-admission-co
**SAY:**
> Skip work before it costs you: admission control at the edge. Skip work before it costs you: admission control at the edge: Two admission-control strategies: frame-level skipping before detection (Blend-Skip) and reconstruction-free video inference (MVP), each removing a stage rather. Blend-Skip: Early-Exit Object Detection Onboard Nano-Drones is the source to keep in mind here.

### [SLIDE 17] sl_16_co-design-the-operator-not-just-the-model
**SAY:**
> Co-design the operator, not just the model: rendering. Co-design the operator, not just the model: rendering: Two hardware-aware co-design paths: Seele's contribution-aware rasterization for mobile 3DGS, and Foundry's distillation of 3D foundation models into a 16-super.

### [SLIDE 18] sl_17_prove-it-on-the-target-hardware-from-aipc
**SAY:**
> Prove it on the target hardware, from AIPC to low Earth orbit. Prove it on the target hardware, from AIPC to low Earth orbit: Deployment-target validation matrix: workloads demonstrated against real hardware envelopes, from AIPC edge demos to a passively-cooled orbital compute platform. Agentic Visual Intelligence on the Edge is the source to keep in mind here.

### [SLIDE 19] sl_18_precision-as-a-resource-token-aware-and-se
**SAY:**
> Precision as a resource: token-aware and semantic quantization. Precision as a resource: token-aware and semantic quantization: Uniform vs. conditional quantization across MLLMs and diffusion models, with accuracy and speedup outcomes. One Model, Many Precisions: Towards Flexible and Adaptive Compression for Edge Vision is the source to keep in mind here.

### [SLIDE 20] sl_19_forward-only-sensitivity-for-mixed-precisi
**SAY:**
> Forward-only sensitivity for mixed-precision hybrid models. Forward-only sensitivity for mixed-precision hybrid models: KL-based forward-only sensitivity scoring assigns per-layer bit-widths across a hybrid SSM-Transformer stack. A KL Lens on Quantization: Fast, Forward-Only Sensitivity for Mixed-Precision SSM–Transformer Models is the source to keep in mind here.

### [SLIDE 21] sl_20_architecture-search-with-budgets-and-llm-d
**SAY:**
> Architecture search with budgets and LLM-driven design loops. Architecture search with budgets and LLM-driven design loops: Two NAS paradigms: budget-adaptive candidate evaluation and LLM-driven closed-loop design with hardware feedback. Vision-Oriented Lightweight Neural Architecture Search with Budget-Adaptive Evaluation is the source to keep in mind here.

### [SLIDE 22] sl_21_generative-models-at-the-edge-restoration
**SAY:**
> Generative models at the edge: restoration, attention, streaming. Generative models at the edge: restoration, attention, streaming: Edge generative stack: NanoSD restoration, linear/hybrid attention for video, and custom-operator streaming pipeline. NanoSD: Edge Efficient Foundation Model for Real Time Image Restoration is the source to keep in mind here.

### [SLIDE 23] sl_22_two-meanings-of-test-time-scaling-spend-mo
**SAY:**
> Two meanings of test-time scaling: spend more vs. adapt state. Two meanings of test-time scaling: spend more vs. adapt state: Two-axis map separating frozen-weight adaptive inference (compute knob) from state-mutating test-time learning (risk knob). Linking Perception, Confidence and Accuracy in MLLMs is the source to keep in mind here.

### [SLIDE 24] sl_23_routing-hard-cases-confidence-calibration
**SAY:**
> Routing hard cases: confidence calibration is the bottleneck. Routing hard cases: confidence calibration is the bottleneck: Pipeline from MLLM perception through confidence calibration to a routing gate that allocates extra reasoning to hard cases. Linking Perception, Confidence and Accuracy in MLLMs is the source to keep in mind here.

### [SLIDE 25] sl_24_test-time-learning-made-affordable-linear
**SAY:**
> Test-time learning made affordable: linear TTT and forward-only. Test-time learning made affordable: linear TTT and forward-only: Comparison of two test-time learning strategies across complexity, update mechanism, and hardware fit. ViT3 is the source to keep in mind here.

### [SLIDE 26] sl_25_the-risk-ledger-selective-updates-drift-an
**SAY:**
> The risk ledger: selective updates, drift, and governance. The risk ledger: selective updates, drift, and governance: Risk ledger mapping selective-update cost savings against drift, representation damage, and governance requirements. AdaBet: Gradient-free Layer Selection for Efficient Training of Deep Neural Networks is the source to keep in mind here.

### [SLIDE 27] s-resources
**SAY:**
> Sources & further reading. Prepared by Nikolaos Vasiloglou.
