# Efficient, Scalable, On-Device, and Test-Time Scaling - papers

## Summary

Recent advancements in efficient, scalable, and on-device vision systems demonstrate a concerted push to overcome the quadratic complexity of attention mechanisms and the prohibitive memory footprints of large foundation models. Key innovations span token pruning and merging strategies that dynamically reduce visual redundancy in Vision-Language Models (VLMs) and Diffusion Transformers (DiTs), often achieving massive FLOP reductions with negligible accuracy loss. Test-time scaling and speculative decoding have emerged as powerful paradigms to accelerate autoregressive and diffusion generation, utilizing techniques like partial verification skipping, latent verifiers, and adaptive compute allocation. Concurrently, post-training quantization (PTQ) and mixed-precision frameworks are pushing models to ultra-low bitwidths (e.g., 4-bit and INT8) while mitigating outlier-induced degradation through modality-aware and gradient-guided bit allocation. For extreme edge and resource-constrained environments, including spaceborne nanosatellites and mobile NPUs, hardware-algorithm co-design, Spiking Neural Networks (SNNs), and hardware-aware Neural Architecture Search (NAS) are enabling real-time, low-power inference. Together, these methods shift the focus from monolithic scaling to dynamic, context-aware, and hardware-aligned efficiency.

## Narrative

The trajectory of computer vision is increasingly defined by the tension between the massive scale of foundation models and the strict constraints of real-world deployment. To bridge this gap, researchers are pioneering a multi-layered approach to efficiency. At the architectural level, the quadratic cost of self-attention is being mitigated through dynamic token pruning, merging, and selection strategies that discard redundant visual information early in the processing pipeline. This is complemented by the rise of linear attention replacements and state-space models (SSMs) that offer subquadratic scaling. During inference, test-time scaling and speculative decoding are transforming how compute is allocated, shifting from static, uniform processing to adaptive, difficulty-aware execution that accelerates generation tasks like video diffusion and autoregressive image synthesis.

For edge and mobile deployment, quantization has advanced beyond simple uniform bit-width reduction. Modern frameworks employ mixed-precision, gradient-guided, and outlier-aware post-training quantization to squeeze models into 4-bit or INT8 formats without catastrophic performance collapse, enabling execution on mobile NPUs and microcontrollers. In extreme environments, such as spaceborne nanosatellites and low-power drones, hardware-algorithm co-design is paramount. Here, Spiking Neural Networks (SNNs) and event-based sensors provide microsecond-level latency at millijoule energy costs. Furthermore, the design of these efficient architectures is increasingly automated via LLM-driven Neural Architecture Search (NAS), which incorporates hardware constraints directly into the optimization loop. Ultimately, the field is moving toward 'elastic' models that can dynamically adjust their depth, width, and token usage to match the available compute budget at runtime.

## Key Points

- Token compression, pruning, and merging (e.g., SCoRe, MeToM, ZOO-Prune) drastically reduce the computational burden of VLMs and DiTs by eliminating spatial and temporal redundancy without retraining.
- Test-time scaling (TTS) and speculative decoding frameworks (e.g., VVS, Flash-BoN, MULO-SD) accelerate generation by dynamically allocating compute, skipping redundant verifications, and operating in latent spaces.
- Advanced quantization techniques, including mixed-precision, fractional bits, and outlier-aware PTQ (e.g., QuantVLA, TWEO, Mix-QSAM3), enable the deployment of massive models on mobile NPUs and edge devices.
- Spiking Neural Networks (SNNs) and neuromorphic computing (e.g., SpikeTrack, EventGuard) offer ultra-low-power alternatives for event-based tracking and optical flow on embedded systems.
- Hardware-aware Neural Architecture Search (NAS) and AutoML frameworks (e.g., NNGPT, EcoNAS) leverage LLMs and deployment-aligned constraints to automatically design efficient, cost-effective vision models.
- Parameter-Efficient Fine-Tuning (PEFT) methods, such as tensorized adaptation and shared LoRA adapters, minimize memory overhead for multi-task learning and on-device adaptation.
- Feature caching and second-order residual predictions (e.g., D2Cache, SVD-Cache) significantly accelerate diffusion model inference by reusing computations across timesteps.

## Tensions Or Contrasts

- Static vs. Dynamic Compute: Traditional models apply uniform computation across all spatial locations and timesteps, whereas emerging methods advocate for dynamic, input-aware resource allocation (e.g., routing more compute to complex regions or difficult timesteps).
- Accuracy vs. Efficiency in Quantization: Aggressive low-bit quantization (e.g., 4-bit) drastically reduces memory but often destroys cross-modal alignment or exacerbates outlier errors, necessitating complex compensation mechanisms like mixed-precision or token-aware adapters.
- Test-Time Scaling vs. Wall-Clock Latency: While test-time scaling improves reasoning and generation quality, the overhead of verification and multi-path sampling can negate practical speedups unless optimized via latent-space verifiers or partial verification skipping.
- Generalization vs. Specialization: Compressing foundation models for edge deployment often sacrifices their zero-shot generalization capabilities, creating a tension between creating a lightweight 'specialist' and maintaining a versatile 'generalist.'

## Open Questions

- How can token pruning and merging techniques be standardized across diverse architectures (e.g., CNNs, ViTs, SSMs) without requiring model-specific tuning?
- What are the theoretical limits of test-time scaling for visual tasks, and how can we ensure that additional compute consistently yields proportional improvements in accuracy or generation fidelity?
- Can ultra-low-bit quantization (e.g., 1-bit or 2-bit) be achieved for multimodal foundation models without relying on expensive quantization-aware retraining?
- How can we seamlessly integrate neuromorphic computing (SNNs) with traditional deep learning accelerators to maximize energy efficiency on commodity edge devices?

## Analysis Feed

### What To Emphasize

- The shift towards dynamic, input-aware computation (token pruning, adaptive depth/width).
- The maturation of post-training quantization for massive VLMs and DiTs.
- The application of test-time scaling and speculative decoding to visual generation.
- The extreme edge deployment of AI (e.g., spaceborne systems, nano-drones, mobile NPUs).

### Representative Examples

- SpikeTrack for SNN efficiency and low-power tracking.
- QuantVLA and TWEO for advanced, outlier-aware quantization.
- VVS and Flash-BoN for speculative decoding and test-time scaling.
- NNGPT and EcoNAS for LLM-driven and hardware-aware Neural Architecture Search.

### Risks Or Caveats

- Token pruning can inadvertently discard critical small-object or high-frequency details if not carefully guided.
- Test-time scaling evaluations often ignore wall-clock overhead, inflating perceived efficiency gains.
- Hardware-specific optimizations may lack portability across different NPU/GPU architectures.

## Notable Evidence

- Spiking neural networks can drastically reduce energy consumption for visual tracking while maintaining state-of-the-art accuracy. (`paper_abstract:035744cfab6521fc656dca79c791484980c579e29285f5f713faaf598271c01e, paper_abstract:5f6097682704da4b77d39c94b0cca779a9ecdf8d8a94567143cc632e4c8ceb59`)
- Elastic edge-cloud speculative decoding can deliver an 88.5% speed improvement over baseline methods. (`paper_abstract:0579e81940bd4d1fc2aba61293afca961eab009e8d6f3729bf7a021d1bbe795a`)
- Communication-efficient multi-GPU parallelism can reduce GPU-GPU communication by up to 87.5% during diffusion model inference. (`paper_abstract:069f4758546f63db2ff81d69ed351bcb4a438579eff178d3569cdf9a784c4de5`)
- Eliminating extreme activation outliers enables full-model FP8 pre-training without architectural changes, increasing training throughput by 36%. (`paper_abstract:6e8927636a51751e597c2ce462e39e7e5b87bd18e3a0c790143e06ee031b8017`)
- Post-training quantization can be successfully applied to Vision-Language-Action models and diffusion transformer action heads, achieving 70% relative memory savings. (`paper_abstract:d09dfe4d63a5bbb920f4cf7e97fd7777c1cbed17735ddb118167d97cd46634c8`)
- Latent verifiers operating on hidden states can reduce joint generation-and-verification time by 63.3% in inference-time scaling. (`paper_abstract:workshop-site_36080_site_3fbb72baf6d1b199671c, paper_abstract:cvf_findings_cvf_900c992e045fb59b58fd`)
- Generative AI and reasoning models can be deployed in-orbit on nanosatellites under strict 12W power envelopes. (`paper_abstract:thecvf.com_CVPR_2026_Workshop_AI4Space_DqW0UVn5hy`)
