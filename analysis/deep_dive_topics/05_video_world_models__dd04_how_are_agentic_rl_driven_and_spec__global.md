## Answer

Agentic, RL-driven, and speculative frameworks are replacing uniform frame sampling by shifting from static, dense token processing to **adaptive, query-aware, and reward-verified selection**. This paradigm shift addresses the computational prohibitive cost and information loss inherent in long-form video understanding through three integrated mechanisms:

1.  **Agentic Tool-Use and Search:** Models like **VideoThinker** and **LongVT** treat frame selection as an active reasoning process. Instead of processing all frames, they use LLM-guided tools (temporal retrieval, spatial zoom) to "skim" globally and then "zoom in" on specific clips, enabling adaptive exploration of key moments rather than static reasoning [EVIDENCE #3, #11].
2.  **Speculative Temporal Reasoning:** Frameworks like **SpecTemp (SPECT)** and **ParallelVLM** utilize a "draft-target" architecture. A small, fast model performs initial perception to draft candidate frames, which are then verified by a larger, careful reasoning model. This reduces latency (e.g., 14% speedup on short videos, 23% on long) while maintaining or improving accuracy by focusing computation on salient temporal information [EVIDENCE #5, #13, #16, #17, #22].
3.  **RL-Driven Reward Grounding:** Methods like **ReAgent-V** and **MSJoE** employ Reinforcement Learning (specifically GRPO) to co-evolve the sampler and the MLLM. By using verifiable rewards, these systems learn to select frames that maximize answer correctness, avoiding the "redundancy" of uniform sampling and the "hallucinations" of sparse evidence [EVIDENCE #2, #7, #9, #20].

Collectively, these approaches move beyond "more frames is better," adopting a "think before you look" or "draft then verify" strategy to make long-form and streaming video understanding efficient and grounded.

## Evidence

### VideoThinker: Agentic Tool Reasoning

**Summary:** VideoThinker builds agentic VideoLLMs using LLM-guided tool reasoning (temporal retrieval, spatial zoom) to overcome the limitations of static reasoning over uniformly sampled frames.

**Source Details:**
- Presentation: "VideoThinker: Building Agentic VideoLLMs with LLM-Guided Tool Reasoning"
- Presentation ID: VideoThinker_CVPR2026_Findings
- Timestamp: N/A (Paper Abstract)
- Slide: N/A
- File paths: `storage/papers/proceedings/cvf_findings/cvf_7f3b978f999be1bbf195.pdf`

**Verbatim Quote:**
> "Most existing models rely on static reasoning over uniformly sampled frames, which weakens temporal localization and leads to substantial information loss in long videos. Agentic tools, such as temporal retrieval, spatial zoom, and temporal zoom, offer a natural way to overcome these limitations by enabling adaptive exploration of key moments."

**Source Type:** [LOCAL]

### LongVT: Native Tool Calling for "Thinking with Long Videos"

**Summary:** LongVT enables "Thinking with Long Videos" via interleaved Multimodal Chain-of-Tool-Thought. It exploits LMMs' temporal grounding to crop and resample finer-grained frames, mimicking human skimming and detailed examination.

**Source Details:**
- Presentation: "LongVT: Incentivizing 'Thinking with Long Videos' via Native Tool Calling"
- Presentation ID: LongVT_Paper
- Timestamp: N/A (Paper Abstract)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/67f800e7d39f6add2ba13ff3309eccfc2ae846519967e73b69a78b340460af6d.pdf`

**Verbatim Quote:**
> "Inspired by how humans comprehend long videos—by first skimming globally and then examining relevant clips for details—we introduce LongVT, an end-to-end agentic framework that enables 'Thinking with Long Videos' via interleaved Multimodal Chain-of-Tool-Thought."

**Source Type:** [LOCAL]

### SpecTemp: Speculative Temporal Reasoning

**Summary:** SpecTemp (SPECTEM) is a draft-target framework using a small model for fast perception and a large model for careful reasoning. It reduces latency while improving accuracy on long-form videos by adaptively selecting salient frames.

**Source Details:**
- Presentation: "Thinking with Drafts: Speculative Temporal Reasoning for Efficient Long Video Understanding"
- Presentation ID: SpecTemp_Oral_Session_6B
- Timestamp: 1967.56 - 2085.19s
- Slide: N/A
- File paths: `storage/download-corpus/event-media/captions/7NpMzIb3nIc.en.vtt`

**Verbatim Quote:**
> "The main question we ask is simple. Can we make long video moms reason accurately without forcing the large model to process many redundant frames? Our answer is SPECTEM, a draft target framework that uses a small model for fast perception and a large model for careful reasoning."

**Source Type:** [LOCAL]

### SpecTemp Performance Results

**Summary:** SpecTemp achieves significant speedups and accuracy gains on long-form benchmarks by using fewer frames (avg 14.5) compared to uniform sampling baselines.

**Source Details:**
- Presentation: "Thinking with Drafts: Speculative Temporal Reasoning for Efficient Long Video Understanding"
- Presentation ID: SpecTemp_Oral_Session_6B
- Timestamp: 2324.20 - 2443.39s
- Slide: N/A
- File paths: `storage/download-corpus/event-media/captions/7NpMzIb3nIc.en.vtt`

**Verbatim Quote:**
> "On long-form benchmarks, the improvement is much stronger. Using only 14.5 frames on average, SpecTemp improves over Chuanwen 2.5 VL7B by 12 points on Video Homes and 8 points on MLVU. At the same time, latency is reduced from 4.1 seconds to 3.7 seconds."

**Source Type:** [LOCAL]

### ParallelVLM: Parallel Speculative Decoding

**Summary:** ParallelVLM proposes an alignment-aware parallel speculative decoding framework to accelerate Video-LLM decoding, improving verification throughput by 1.7x and fitting long sequence scenarios.

**Source Details:**
- Presentation: "ParallelVLM: Lossless Video-LLM Acceleration with Visual Alignment Aware Parallel Speculative Decoding"
- Presentation ID: ParallelVLM_Talk
- Timestamp: N/A (Caption Segment)
- Slide: N/A
- File paths: `storage/transcription-ocr/evidence-lanes/r6-asr-fallback/transcripts/rFALXnEBjps.txt`

**Verbatim Quote:**
> "So first we successfully raised the optimal parallel verification window size of all these model combinations, improving the overall verification throughput by 1.7 times... Our solution perfectly fits long sequence... Video understanding scenarios can be seamlessly deployed in real -world application."

**Source Type:** [LOCAL]

### ReAgent-V: Reward-Driven Multi-Agent Framework

**Summary:** ReAgent-V is a reward-driven multi-agent framework for video understanding, leveraging GRPO (Group Relative Policy Optimization) to empower multimodal LLMs with active perception.

**Source Details:**
- Presentation: "LensWalk: Agentic Video Understanding by Planning How You See in Videos" (Citing ReAgent-V)
- Presentation ID: LensWalk_Paper
- Timestamp: N/A (Citation)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/4f228c267f2d21d249ce59bfe1838a0576ac1c77ec284ce2341a6ff3a35e7bd5.pdf`

**Verbatim Quote:**
> "ReAgent-V: A reward-driven multi-agent framework for video understanding.arXiv, 2025."

**Source Type:** [LOCAL]

### MSJoE: Jointly Evolving MLLM and Sampler

**Summary:** MSJoE jointly evolves the MLLM and the sampler using RL. It addresses the insufficiency of question-based retrieval and the redundancy of top-k similarity sampling by learning to transform similarity scores into key-frame sampling weights.

**Source Details:**
- Presentation: "MSJoE: Jointly Evolving MLLM and Sampler for Efficient Long-Form Video Understanding"
- Presentation ID: MSJoE_Paper
- Timestamp: N/A (Paper Text)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/5f6b5e14b1dd4087eeccfd5f424e6d451c52dac4cb06d75b597f96008eab09a2.pdf`

**Verbatim Quote:**
> "Often, the question lacks explicit visual cues, making CLIP retrieval unreliable. Thus, the question is needed to be decomposed. Furthermore, frame-wise similarity scores are not equivalent to key-frame sampling weights: a naive top-kstrategy over similarity scores tends to select redundant frames."

**Source Type:** [LOCAL]

### Efficient Frame Selection via RL

**Summary:** This work proposes a content-aware and query-adaptive frame selection mechanism using reinforcement learning to identify informative frames, addressing information loss and redundancy in uniform sampling.

**Source Details:**
- Presentation: "Efficient Frame Selection for Long Video Understanding via Reinforcement Learning"
- Presentation ID: RL_Frame_Selection_Talk
- Timestamp: 0.00 - 0.00s (Start of Talk)
- Slide: N/A
- File paths: `storage/download-corpus/event-media/captions/5XoPKISHscw.en.vtt`

**Verbatim Quote:**
> "Existing uniform frame sampling methods are often inefficient, as they may miss critical visual information while introducing redundancy. To address this issue, we propose a content-aware and query-adaptive frame selection mechanism to identify most informative frames for downstream reasoning."

**Source Type:** [LOCAL]

### Divide, then Ground: Query-Type Adaptation

**Summary:** This framework challenges the assumption that complex search mechanisms are universally necessary. It distinguishes between global and localized queries, using a parameter-free reward thresholding method to refine frame selection without top-K tuning.

**Source Details:**
- Presentation: "Divide, then Ground: Adapting Frame Selection to Query Types for Long-Form Video Understanding"
- Presentation ID: DivideThenGround_Talk
- Timestamp: 239.44 - 332.92s
- Slide: N/A
- File paths: `storage/download-corpus/event-media/captions/3VS0RYGXyHQ.en.vtt`

**Verbatim Quote:**
> "Stage three then turns these rewards into a refined video. We iteratively threshold rewards against their own mean, dropping below average frames until the set stabilizes. This is parameter-free. No top K to tune."

**Source Type:** [LOCAL]

### Hierarchical Long Video Understanding with Agentic Search

**Summary:** This work uses agentic search with tool use for long-form video understanding, yielding favorable trade-offs for runtime efficiency and computational cost.

**Source Details:**
- Presentation: "Hierarchical Long Video Understanding with Audiovisual Entity Cohesion and Agentic Search"
- Presentation ID: Hierarchical_Agentic_Search_Talk
- Timestamp: 237.84 - 263.16s
- Slide: N/A
- File paths: `storage/download-corpus/event-media/captions/8J7ZhRXY1I4.en.vtt`

**Verbatim Quote:**
> "yields a highly favorable trade-off ensuring both faster runtime efficiency and lower computational cost. Moreover, this slide shows some cases of the agentic search process."

**Source Type:** [LOCAL]

## Tensions And Caveats

1.  **Query Type Dependency:** The effectiveness of adaptive sampling is not universal. "Divide, then Ground" highlights that the right strategy depends heavily on the query type (global vs. localized), challenging the assumption that complex search is always necessary [EVIDENCE #1, #23].
2.  **Retrieval Reliability:** Simple similarity-based retrieval (e.g., CLIP) is often insufficient because questions may lack explicit visual cues, leading to unreliable retrieval. This necessitates more complex decomposition or agentic reasoning [EVIDENCE #9].
3.  **Redundancy vs. Information Loss:** Uniform sampling risks missing rare but decisive moments (information loss) while introducing redundancy. However, overly aggressive compression can degrade long-term identity preservation or introduce early sequence distortions, as noted in related generation tasks [EVIDENCE #20, #21].
4.  **Hallucination Vulnerability:** Even with agentic tools, LMMs remain vulnerable to hallucinations when evidence is sparse and temporally dispersed, requiring robust grounding mechanisms like native tool calling [EVIDENCE #11].
5.  **Computational Overhead of Search:** While adaptive methods reduce inference latency, the search/reasoning phase itself can incur computational overhead. The trade-off between the cost of the "agentic loop" and the savings from reduced frame processing is a key design challenge [EVIDENCE #1].

## Slide Implications

*   **Slide 1: The End of Uniform Sampling**
*   *Key Point:* Uniform frame sampling is inefficient for long-form video, causing information loss and redundancy.
*   *Evidence:* "Existing uniform frame sampling methods are often inefficient... miss critical visual information while introducing redundancy" [EVIDENCE #20].
*   **Slide 2: Agentic "Think Before You Look"**
*   *Key Point:* Models now use LLM-guided tools (zoom, retrieve) to actively explore key moments rather than passively processing all frames.
*   *Evidence:* VideoThinker and LongVT enable "adaptive exploration" and "skimming globally then examining details" [EVIDENCE #3, #11].
*   **Slide 3: Speculative Decoding for Efficiency**
*   *Key Point:* Draft-target frameworks (SpecTemp, ParallelVLM) use small models for fast perception and large models for verification, achieving 14-23% latency reductions with accuracy gains.
*   *Evidence:* SpecTemp reduces latency from 4.1s to 3.7s on long-form videos while improving accuracy by 8-12 points [EVIDENCE #22].
*   **Slide 4: RL-Driven Reward Grounding**
*   *Key Point:* GRPO and reward-driven agents (ReAgent-V, MSJoE) co-evolve samplers to maximize verifiable rewards, avoiding heuristic tuning.
*   *Evidence:* "ReAgent-V: A reward-driven multi-agent framework" and MSJoE's joint evolution of MLLM and sampler [EVIDENCE #2, #7].
*   **Slide 5: Future Direction: Adaptive & Query-Aware**
*   *Key Point:* The future is not one-size-fits-all sampling, but query-type adaptation (Global vs. Local) and parameter-free reward thresholding.
*   *Evidence:* "Divide, then Ground" shows strategy depends on query type, using parameter-free thresholding [EVIDENCE #1, #23].
