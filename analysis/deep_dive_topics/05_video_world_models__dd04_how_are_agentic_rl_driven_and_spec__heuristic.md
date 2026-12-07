## Answer

Agentic, RL-driven, and speculative frameworks are replacing uniform frame sampling by shifting from **passive compression** to **active, query-aware reasoning**. This transition addresses the inefficiency of processing dense visual tokens in long-form and streaming video through three primary mechanisms:

1.  **Agentic Tool Use & Hierarchical Memory:** Models like **VideoThinker** and **VideoARM** replace static sampling with LLM-guided tool use. VideoThinker converts video to captions and uses an agentic LLM to generate multi-step tool-use sequences (e.g., interval-based captioning) to retrieve only relevant evidence [EVIDENCE #10, #25]. VideoARM adopts an adaptive agentic paradigm that autonomously plans and adapts to long-form video without pre-built indexes [EVIDENCE #10].
2.  **RL-Driven Reasoning & Tree Search:** **TreeReasoner** reinforces tool-augmented reasoning via Reinforcement Learning (RL), refining temporal reasoning and cross-frame consistency through a tree-of-videos structure [EVIDENCE #27]. This RL stage is shown to consistently improve performance over Supervised Fine-Tuning (SFT) alone [EVIDENCE #27].
3.  **Adaptive & Streaming Token Compression:** For streaming and ultra-low retention, **STC** (Streaming Token Compression) operates causally, caching key frame features and pruning redundant tokens during encoding without global context [EVIDENCE #12, #32]. **CoSeLECT** uses a dual-signal strategy (relevance and visual continuity) to adaptively allocate frame tokens [EVIDENCE #28]. **ForestPrune** utilizes spatial-temporal forest modeling to achieve high-ratio compression while preserving semantic integrity [EVIDENCE #9, #24].

These frameworks collectively move toward a "think before you look" paradigm, where computational resources are allocated dynamically based on query relevance and temporal redundancy rather than fixed intervals.

## Evidence

### VideoThinker: Agentic Tool Reasoning

**Summary:** VideoThinker is an agentic VideoLLM trained on synthetic tool-interaction trajectories. It converts videos to captions and uses an LLM to generate multi-step tool-use sequences (e.g., querying specific time intervals) for long-video reasoning.

**Source Details:**
- Presentation: "VideoThinker: Building Agentic VideoLLMs with LLM-Guided Tool Reasoning"
- Presentation ID: cvf_7f3b978f999be1bbf195
- Timestamp: N/A (Paper text)
- Slide: N/A
- File paths: storage/papers/proceedings/cvf_findings/cvf_7f3b978f999be1bbf195.pdf

**Verbatim Quote:**
> "Motivated by these insights, we propose VideoThinker, an agentic VideoLLM trained entirely on synthetic tool-interaction trajectories. The core idea is to first convert videos into rich textual captions and then leverage a powerful agentic LLM to generate multi-step tool-use sequences within this caption space."

### VideoARM: Agentic Reasoning over Hierarchical Memory

**Summary:** VideoARM introduces an adaptive agentic reasoning paradigm for long-form video understanding, avoiding handcrafted pipelines and pre-built database indexes.

**Source Details:**
- Presentation: "VideoARM: Agentic Reasoning over Hierarchical Memory for Long-Form Video Understanding"
- Presentation ID: xDweOTnhAyQ
- Timestamp: 0.00-0.00s
- Slide: N/A
- File paths: storage/transcription-ocr/evidence-lanes/yt-site-backlog-20260917-gemini/transcripts/xDweOTnhAyQ.json

**Verbatim Quote:**
> "Hello everyone. Today, I'm going to introduce our CVPR 2026 work, VideoARM, a gentic reasoning over hierarchical memory for long-form video understanding... In contrast, our VideoARM adopts an adaptive agentic reasoning paradigm w..."

### TreeReasoner: RL-Driven Tree-of-Videos

**Summary:** TreeReasoner uses Reinforcement Learning to reinforce tool-augmented tree-of-videos reasoning, improving temporal reasoning and cross-frame consistency.

**Source Details:**
- Presentation: "TreeReasoner: Reinforcing Tool-Augmented Tree-of-Videos Reasoning"
- Presentation ID: 59PrehaK6T
- Timestamp: N/A (Workshop Paper)
- Slide: N/A
- File paths: storage/workshops/papers/thecvf-com_cvpr_2026_workshop_viscale/59PrehaK6T.pdf

**Verbatim Quote:**
> "Both SFT and RL are compatible with the proposed TreeReasoner framework... incorporating the RL stage consistently improves performance across various base models and benchmarks. These results indicate that TreeReasoner’s RL process effectively refines temporal reasoning and cross-frame consistency..."

### STC: Streaming Token Compression

**Summary:** STC is a plug-and-play hierarchical acceleration framework for streaming video that operates causally, exploiting temporal redundancy during encoding without relying on global context.

**Source Details:**
- Presentation: "Accelerating Streaming Video Large Language Models via Hierarchical Token Compression"
- Presentation ID: 09b3154440926cdce693ffd3b476564bb1672cddb487023572e77b257282b630
- Timestamp: N/A (Paper text)
- Slide: N/A
- File paths: storage/download-corpus/artifacts/paper_pdf/09b3154440926cdce693ffd3b476564bb1672cddb487023572e77b257282b630.pdf

**Verbatim Quote:**
> "Streaming video understanding demands compression methods that operate causally, exploiting temporal redundancy during encoding while adapting to incrementally arriving frames, without relying on global context or future instructions. Based on the above analysis, we propose Streaming Token Compression (STC)..."

### CoSeLECT: Adaptive Frame Selection

**Summary:** CoSeLECT adaptively allocates limited frame tokens to the most informative and contextually important parts of a video using a dual-signal strategy of relevance and visual continuity.

**Source Details:**
- Presentation: "CoSeLECT: Adaptive Frame Selection for Video-Language Understanding"
- Presentation ID: KeyLHsSS1N
- Timestamp: N/A (Workshop Paper)
- Slide: N/A
- File paths: storage/workshops/papers/thecvf-com_cvpr_2026_workshop_vidllms/KeyLHsSS1N.pdf

**Verbatim Quote:**
> "This dual-signal strategy allows us to adaptively allocate limited frame tokens to the most informative and contextually important parts of a video."

### ForestPrune: Spatial-Temporal Forest Modeling

**Summary:** ForestPrune achieves high-ratio visual token compression for video MLLMs by revealing spatial and temporal modeling as the critical ingredient for evaluating video redundancy.

**Source Details:**
- Presentation: "ForestPrune: High-ratio Visual Token Compression for Video Multimodal Large Language Models Via Spatial-Temporal Forest Modeling"
- Presentation ID: cvf_48e45622cfb1f522bd0d
- Timestamp: N/A (Findings Paper)
- Slide: N/A
- File paths: storage/papers/proceedings/cvf_findings/cvf_48e45622cfb1f522bd0d.pdf

**Verbatim Quote:**
> "We reveal the critical ingredient for effective video token compression, i.e., the spatial and temporal modeling for continuous video content."

## Tensions And Caveats

1.  **Training-Free vs. Learned Compression:** There is a tension between training-free methods (e.g., **EarlyTom**, **ForestPrune**, **BiGain**) which offer plug-and-play flexibility, and learned/RL-driven methods (e.g., **TreeReasoner**, **VideoThinker**) which require synthetic data or RL fine-tuning but offer superior reasoning accuracy [EVIDENCE #17, #24, #27, #29].
2.  **Streaming Causality:** Most token compression methods (e.g., **OmniZip**, **Unified Spatiotemporal**) assume global context or offline processing. **STC** explicitly addresses the gap for *streaming* scenarios by requiring causal, incremental processing, which is a significant constraint not met by many existing high-ratio compressors [EVIDENCE #12, #20, #23].
3.  **Audio-Video Redundancy:** In omnimodal settings, audio and video have distinct temporal scales. **OmniZip** highlights that joint compression is underexplored and sensitive to the coexistence of redundancy and complementarity between modalities, whereas most video-only methods ignore this [EVIDENCE #1, #20].
4.  **Reasoning vs. Perception:** **VideoThinker** notes that existing benchmarks mix perception and reasoning. Its causal debiasing optimization aims to prevent "perceptual shortcuts," suggesting that high accuracy on standard benchmarks may not reflect true reasoning capabilities [EVIDENCE #11, #30].

## Slide Implications

*   **Slide 1: The Shift from Sampling to Agentic Reasoning**
*   *Key Point:* Uniform sampling is being replaced by "Think Before You Look" paradigms.
*   *Evidence:* VideoThinker uses LLM-guided tool reasoning to query specific intervals; VideoARM uses adaptive agentic planning.
*   *Visual:* Diagram comparing "Uniform Frame Sampling" vs. "Agentic Tool-Use Loop."

*   **Slide 2: RL-Driven Temporal Reasoning**
*   *Key Point:* Reinforcement Learning stabilizes cross-frame consistency in complex reasoning.
*   *Evidence:* TreeReasoner shows RL consistently outperforms SFT in refining temporal reasoning.
*   *Visual:* Performance comparison chart (SFT vs. RL) from TreeReasoner.

*   **Slide 3: Efficient Streaming & Low-Retention**
*   *Key Point:* Real-time deployment requires causal, hierarchical compression.
*   *Evidence:* STC caches key frames and prunes redundancies causally; CoSeLECT adaptively allocates tokens based on relevance.
*   *Visual:* Architecture of STC showing "Causal Encoding" and "Key Frame Caching."

*   **Slide 4: Challenges in Omnimodal & High-Ratio Compression**
*   *Key Point:* Balancing audio-video redundancy and maintaining semantic integrity at low token counts.
*   *Evidence:* OmniZip highlights audio-video scale mismatches; ForestPrune emphasizes spatial-temporal modeling for high-ratio compression.
*   *Visual:* Comparison of token retention ratios vs. accuracy for ForestPrune vs. baselines.
