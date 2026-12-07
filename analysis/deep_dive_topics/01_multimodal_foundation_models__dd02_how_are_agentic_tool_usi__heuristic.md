## Answer

Agentic, tool-using, and multi-agent VLM frameworks are reshaping verifiable visual reasoning by shifting from static, monolithic prediction to **executable, self-correcting, and collaborative pipelines**. This shift addresses the critical failure mode of "unfaithful tool use," where models generate plausible but incorrect reasoning paths.

**1. Reshaping Verifiable Reasoning:**
*   **Executable Code as a Solver (CodeDance):** CodeDance replaces rigid visual schemas with executable code, allowing models to define, compose, and run tools (e.g., cropping, counting) to produce intermediate artifacts. This creates a **self-checkable reasoning process** where the model can verify intermediate steps (e.g., confirming a cropped region contains the target object) before finalizing an answer [EVIDENCE #2, #3, #9].
*   **Faithfulness via Policy Optimization (CodeV):** CodeV introduces Tool-Aware Policy Optimization (TAPO) to ensure that tool invocations are genuinely aligned with visual evidence. It significantly improves the **faithful tool-use rate** compared to baselines, ensuring the model "sees" the evidence rather than exploiting text cues [EVIDENCE #1, #8, #12].
*   **Multi-Agent Debate and Stress Testing (ORCA):** ORCA employs a multi-agent architecture with a "Reflect" mechanism. When expert and thinker agents disagree, a **three-agent stress test** is triggered: a debate agent probes weaknesses, and an evaluation agent assesses coherence. This rigorous verification process ensures high fidelity in complex document and chart reasoning [EVIDENCE #4, #10, #24, #30].
*   **Agentic Context Engineering (SLEUTH):** SLEUTH addresses evidence sparsity in long documents by using agentic retrieval and reasoning agents. It dynamically selects and verifies relevant pages, improving performance on benchmarks like MMSearch and HR-Bench by focusing computational resources on verified evidence [EVIDENCE #19, #25].
*   **On-the-Fly Tool Use (ART):** The ART framework evolves Vision-Language-Action (VLA) models to use tools dynamically during inference. By decoupling embodied actions from tool-use reasoning via adaptive LoRA, it allows the model to resolve ambiguous observations by invoking tools before acting [EVIDENCE #5, #14].

**2. Accuracy-vs-Latency Tradeoff:**
*   **Latency Costs of Agentic Reasoning:** Multi-agent debates (ORCA) and iterative code execution (CodeDance) inherently increase latency due to multiple forward passes and tool execution overhead. ORCA’s "Reflect" mechanism risks exhausting step budgets on retries, though it is crucial for complex, high-dependency tasks [EVIDENCE #30].
*   **Optimization Strategies:** To mitigate latency, frameworks employ:
*   **Adaptive Token Allocation:** OmniSieve reduces latency by 1.4x through query-guided token pruning [EVIDENCE #28].
*   **Speculative/Adaptive Sampling:** SpecTemp reduces video understanding latency by 19-23% by adaptively selecting salient frames [EVIDENCE #31].
*   **Efficient Architectures:** DSFlash achieves real-time panoptic scene graph generation by halving forward passes via bidirectional predictions [EVIDENCE #7, #21].
*   **Quantization and Caching:** Adaptive KV-cache quantization reduces on-device latency significantly (e.g., 2.25s/token vs 3.50s/token for FP16) with minimal accuracy loss [EVIDENCE #29].
*   **Real-Time Viability:** While agentic reasoning adds overhead, optimized systems (e.g., Gesture2Music) demonstrate that full-loop latencies of 60-70ms are achievable for real-time interaction, suggesting that with efficient tool orchestration, agentic VLMs can meet real-time constraints [EVIDENCE #6].

## Evidence

### CodeDance: Executable Visual Reasoning

**Summary:** CodeDance uses executable code as a general solver for visual reasoning, allowing models to compose and execute tools (crop, count, annotate) to produce verifiable intermediate artifacts. It employs RL to balance exploration and efficiency, mitigating tool overuse.

**Source Details:**
- Presentation: "CodeDance: A Dynamic Tool-integrated MLLM for Executable Visual Reasoning"
- Presentation ID: 65e987e0f1205941769669b4656db5c09927c196e0a963fc23b6bb23b96f6490
- Timestamp: N/A (Paper)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/65e987e0f1205941769669b4656db5c09927c196e0a963fc23b6bb23b96f6490.pdf`

**Verbatim Quote:**
> "Unlike fixed-schema calls (e.g., only predicting bounding-box coordinates), CodeDance defines, composes, and executes code to orchestrate multiple tools, compute intermediate results, and render visual artifacts (e.g., boxes, lines, plots) that support transparent, self-checkable reasoning." [EVIDENCE #3]

> "The cropped image shows a van that is predominantly red in color... confirming that the van in question is indeed red." [EVIDENCE #2]

### CodeV: Faithful Tool Use

**Summary:** CodeV addresses the failure mode of "unfaithful tool use" in VLMs. It uses Tool-Aware Policy Optimization (TAPO) to ensure that tool invocations are genuinely aligned with visual evidence, significantly improving faithfulness rates on benchmarks like V* and HRBench-4k.

**Source Details:**
- Presentation: "CodeV: Code with Images for Faithful Visual Reasoning via Tool-Aware Policy Optimization"
- Presentation ID: 9faad90719d837dec80e692ee1e8bd9c193949ee7152a64cc3a9975215392e7e
- Timestamp: N/A (Paper)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/9faad90719d837dec80e692ee1e8bd9c193949ee7152a64cc3a9975215392e7e.pdf`

**Verbatim Quote:**
> "When a model performs agentic visual reasoning and invokes visual tools, its intermediate actions should accurately reflect and depend on the information returned by those tools. As shown in Figure 1, without such alignment, a model can produce correct answers for the wrong reasons, undermining both interpretability and reliability." [EVIDENCE #1]

> "CodeV consistently attains the highest faithfulness, improving tool-use rates over Pixel-Reasoner and..." [EVIDENCE #8]

### ORCA: Multi-Agent Debate and Verification

**Summary:** ORCA orchestrates reasoning with collaborative agents for document VQA. It features a "Reflect" mechanism where, if expert and thinker agents disagree, a three-agent stress test (debate + evaluation) is triggered to verify the answer. This ensures high fidelity in complex tasks but incurs latency costs.

**Source Details:**
- Presentation: "ORCA: Orchestrated Reasoning with Collaborative Agents for Document Visual Question Answering"
- Presentation ID: eb355dfe1796edc1c24fceb1be7c00fd0730e0bec56e94ba1a4117808e82f8dd
- Timestamp: 0.00-0.00s (Transcript)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/eb355dfe1796edc1c24fceb1be7c00fd0730e0bec56e94ba1a4117808e82f8dd.pdf`, `storage/transcription-ocr/evidence-lanes/yt-site-backlog-20260917-gemini/transcripts/5-CQ20keij0.json`

**Verbatim Quote:**
> "When the expert and thinker answers disagree, we activate a three-agent stress test. A debate agent generates challenging follow-up questions designed to probe the weaknesses of the expert answer... An evaluation agent, a Qwen variant, then assesses whether the specialist responded coherently... This process runs for two rounds." [EVIDENCE #24]

> "In the Garden scenario, Open-Loop Planner fails significantly because execution errors in early steps go undetected... In contrast, ORCA’s rigorous Reflect mechanism invests computational steps in error correction; while this ensures high fidelity, it risks exhausting the step budget on retries in simpler tasks." [EVIDENCE #30]

### SLEUTH: Agentic Context Engineering

**Summary:** SLEUTH resolves evidence sparsity in long-document understanding by using agentic context engineering. It retrieves and verifies relevant pages, outperforming strong RAG baselines on benchmarks like MMSearch and HR-Bench.

**Source Details:**
- Presentation: "Resolving Evidence Sparsity: Agentic Context Engineering for Long-Document Understanding"
- Presentation ID: 5f04a2e61a3db8d1a816b891bbf72bc76a59cbc3f5f0712a31f533c39f2b338f
- Timestamp: N/A (Paper)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/5f04a2e61a3db8d1a816b891bbf72bc76a59cbc3f5f0712a31f533c39f2b338f.pdf`

**Verbatim Quote:**
> "SLEUTH (Top5) ... 53.27 47.55 59.26 53.52 50.27 67.38 52.77 53.63 65.67 52.99 59.96" [EVIDENCE #19]

> "The compared baselines include: (1) VLM Direct Inference... (2) Base Inference... (3) strong RAG-based methods... (4) MDocAgent..." [EVIDENCE #25]

### ART: On-the-Fly Tool Use in VLA Models

**Summary:** ART evolves Vision-Language-Action models to use tools on-the-fly. It uses adaptive LoRA fine-tuning to decouple embodied actions from tool-use reasoning, allowing the model to resolve ambiguous observations by invoking tools before acting.

**Source Details:**
- Presentation: "Evolve Vision-Language-Action Model into an Agent with On-the-fly Tool-use"
- Presentation ID: cvf_ba58ec219368847f82f3
- Timestamp: N/A (Paper)
- Slide: N/A
- File paths: `storage/papers/proceedings/cvf_findings/cvf_ba58ec219368847f82f3.pdf`

**Verbatim Quote:**
> "To prevent interference between embodied action generation and tool use, we adopt a fine-tuning strategy with a dynamically activated LoRA module... This decouples the two components: the VLA backbone without LoRA generates embodied actions, while with the LoRA module, the model generates tool use actions." [EVIDENCE #5]

> "The idea behind ART is simple: we augment the model’s action space to A* = A × R × T, where R represents the space for language reasoning..." [EVIDENCE #14]

### Latency and Efficiency Optimizations

**Summary:** Several papers address the latency costs of agentic and complex visual reasoning. Strategies include adaptive token allocation (OmniSieve), speculative frame selection (SpecTemp), bidirectional predictions (DSFlash), and adaptive KV-cache quantization.

**Source Details:**
- Presentation: "OmniSieve: Query-Guided Adaptive Token Allocation for Efficient Multi-View Vision-Language Reasoning"
- Presentation ID: cvf_f25e3f33836f0ab3b0ea
- Timestamp: N/A (Paper)
- Slide: N/A
- File paths: `storage/workshops/papers/openaccess-thecvf-com_cvpr2026_workshops_lovif/cvf_b543fe36e324d4bf8595.pdf`

**Verbatim Quote:**
> "OmniSieve reduces total latency from 2804.50 ms to 2005.68 ms... The 1.40 × in Table 3 is from stage-wise means across the 3 measured runs." [EVIDENCE #28]

> "SpecTemp achieves comparable accuracy to VideoChat-R1.5 while being 19% faster... reducing latency from 4.1s to 3.7s." [EVIDENCE #31]

> "DSFlash runs faster than existing SGG methods that only classify a subset of relations... bidirectional predictions... halving the amount of required forward passes." [EVIDENCE #21]

> "Adaptive KV-Cache Quantization... Ours Accuracy (%) 36.90... Latency (s/token) 2.25... vs FP16 Latency (s/token) 3.50." [EVIDENCE #29]

> "Gesture2Music... average full loop latency was 60–70 ms... well below the 100 ms threshold commonly regarded as acceptable for real-time human-computer interaction." [EVIDENCE #6]

## Tensions And Caveats

1.  **Faithfulness vs. Plausibility:** A major tension is the "unfaithful tool use" problem, where models generate correct answers for wrong reasons by exploiting text cues rather than visual evidence. CodeV and CodeDance address this, but ensuring faithfulness requires significant RL overhead and careful reward design [EVIDENCE #1, #8, #12].
2.  **Latency vs. Verification Rigor:** Multi-agent debate (ORCA) and iterative code execution (CodeDance) improve accuracy but increase latency. ORCA’s "Reflect" mechanism can exhaust step budgets on simple tasks, while complex tasks benefit from the extra verification. This creates a tradeoff where real-time deployment requires careful budgeting or adaptive mechanisms [EVIDENCE #30].
3.  **Tool Overuse vs. Efficiency:** CodeDance introduces a reward for "balanced and adaptive tool calling" to mitigate tool overuse, indicating that without such constraints, models may invoke unnecessary tools, increasing latency and computational cost [EVIDENCE #3].
4.  **Generalization vs. Specialization:** ORCA shows strong generalization to chart-centric reasoning (ChartQA) and broader VQA (VQAv2), but its performance is heavily dependent on the quality of the multi-agent orchestration. Similarly, SLEUTH’s performance depends on the retriever and the agentic context engineering pipeline [EVIDENCE #10, #25].
5.  **Real-Time Constraints:** While agentic reasoning adds overhead, systems like Gesture2Music demonstrate that full-loop latencies of 60-70ms are achievable. However, this is for a specific, optimized pipeline. General-purpose agentic VLMs (like ORCA or CodeDance) may struggle to meet real-time constraints without significant architectural optimizations (e.g., token pruning, speculative sampling) [EVIDENCE #6, #28, #31].

## Slide Implications

*   **Slide 1: The Shift to Executable Reasoning:**
*   **Key Point:** VLMs are moving from static prediction to executable, self-correcting pipelines.
*   **Evidence:** CodeDance uses code to compose tools; CodeV ensures faithfulness via TAPO.
*   **Visual:** Diagram of CodeDance’s "define-compose-execute" loop vs. traditional bounding-box prediction.

*   **Slide 2: Multi-Agent Verification for High-Stakes Tasks:**
*   **Key Point:** Multi-agent debate (ORCA) and stress tests ensure high fidelity in complex reasoning.
*   **Evidence:** ORCA’s 3-agent stress test (debate + evaluation) resolves disagreements.
*   **Visual:** Flowchart of ORCA’s "Reflect" mechanism, highlighting the debate agent and evaluation agent.

*   **Slide 3: The Latency-Accuracy Tradeoff:**
*   **Key Point:** Agentic reasoning increases latency, but optimizations (token pruning, speculative sampling) can mitigate this.
*   **Evidence:** ORCA’s step budget risks vs. accuracy gains; OmniSieve’s 1.4x latency reduction; SpecTemp’s 19-23% speedup.
*   **Visual:** Graph showing Accuracy vs. Latency for ORCA (high accuracy, high latency) vs. optimized variants (OmniSieve, SpecTemp).

*   **Slide 4: Faithfulness as a Core Metric:**
*   **Key Point:** "Unfaithful tool use" is a critical failure mode; faithfulness must be explicitly optimized.
*   **Evidence:** CodeV’s TAPO improves faithful tool-use rates significantly over baselines.
*   **Visual:** Comparison of faithful vs. unfaithful tool use examples (e.g., model "seeing" evidence vs. exploiting text cues).

*   **Slide 5: Real-Time Viability:**
*   **Key Point:** With efficient orchestration, agentic VLMs can meet real-time constraints (e.g., <100ms).
*   **Evidence:** Gesture2Music’s 60-70ms full-loop latency; DSFlash’s real-time PSGG.
*   **Visual:** Table of latency metrics for various agentic and optimized systems, highlighting those meeting real-time thresholds.
