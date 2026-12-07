## Answer

Evidence reveals that "temporal blindness" in Video Large Language Models (VLLMs) is not merely a performance gap but a fundamental architectural inability to process pure temporal dynamics when spatial cues are removed. This is most starkly demonstrated by **SpookyBench**, where state-of-the-art models (including Qwen2.5-VL, GPT-4o, and Gemini) achieve **0% accuracy** on tasks encoding information solely in temporal sequences of noise-like frames, despite humans achieving 98% accuracy.

New benchmarks disentangle genuine spatio-temporal reasoning from shortcuts through three primary mechanisms:
1.  **Spatial Obscuration:** SpookyBench removes all spatial information, forcing reliance on temporal patterns. The 0% performance confirms models cannot extract temporal structure from raw frame sequences without explicit spatial anchors.
2.  **Structural Multi-Evidence Enforcement:** **HERBench** requires models to integrate at least three non-overlapping visual cues from distinct segments. It introduces the **Minimum Required Frame-Set (MRFS)** metric, which inversely correlates with shortcut exploitation. Benchmarks like TemporalBench and NextQA cluster in the "low MRFS, high accuracy" corner, indicating models exploit single-cue shortcuts.
3.  **Minimal-Pair Diagnostics:** **TimeBlind** uses paired videos with identical static content but varying temporal dynamics. This design eliminates textual plausibility and static frame biases, revealing that models fail at causal contingency (7.5% accuracy) even when they can detect isolated events.

## Evidence

### SpookyBench: The 0% Temporal Blindness Diagnostic

**Summary:** SpookyBench isolates temporal reasoning by encoding information in sequences of noise-like frames (mirroring biological signaling or covert communication). It demonstrates that VLMs have zero capacity for pure temporal pattern recognition.

**Source Details:**
- Presentation: "Time Blindness: Why Video-Language Models Can't See What Humans Can?"
- Presentation ID: 77b48be0433022709635f349db7fc77edac3a4277770bc2bded325180d6fbf12
- Timestamp: N/A (Paper Abstract/Results)
- Slide: Table 1
- File paths: `storage/download-corpus/artifacts/paper_pdf/77b48be0433022709635f349db7fc77edac3a4277770bc2bded325180d6fbf12.pdf`

**Verbatim Quote:**
> "Interestingly, while humans can recognize shapes, text, and patterns in these sequences with over 98% accuracy, state-of-the-art VLMs... achieve 0% accuracy." (Evidence #15)
> "Table 1. Benchmark results comparing model performance on SpookyBench across different prompting strategies along with model size. Human accuracy (98.0%) is the weighted average of accuracy across 3 different categories... 0%±0.0 for Qwen2.5-VL-72B-Instruct, GPT-4o, Gemini 2.5 Pro." (Evidence #16)

**Source Type:** [LOCAL]

### HERBench: MRFS and Shortcut Detection

**Summary:** HERBench introduces the Minimum Required Frame-Set (MRFS) metric to measure how many frames a model *must* aggregate to answer correctly. It reveals that high accuracy on existing benchmarks (like TemporalBench) often correlates with low MRFS, indicating models use single-frame or language shortcuts.

**Source Details:**
- Presentation: "HERBench: A Benchmark for Multi-Evidence Integration in Video Question Answering"
- Presentation ID: qzftmmWwTsc
- Timestamp: 0.00-0.00s
- Slide: N/A (Transcript)
- File paths: `storage/transcription-ocr/evidence-lanes/yt-site-backlog-20260917-gemini/transcripts/qzftmmWwTsc.json`

**Verbatim Quote:**
> "When researchers audit these benchmarks, they find that models aren't really doing temporal reasoning. They are exploiting shortcuts. A single salient frame is often enough to answer the question. The question text alone leaks the answer. Common object-action priors do the rest. So the headline numbers are misleading." (Evidence #5)
> "TemporalBench and NextQA cluster in the low MRFS, high accuracy corner, exactly where a model exploits single-cue shortcuts. HERBench... sits at the high MRFS frontier." (Evidence #1)

**Source Type:** [LOCAL]

### TimeBlind: Minimal-Pairs for Causal Reasoning

**Summary:** TimeBlind diagnoses compositional spatio-temporal understanding by holding visual content constant and varying only temporal dynamics. It exposes failures in causal contingency and event interdependence, which are missed by benchmarks allowing static frame exploitation.

**Source Details:**
- Presentation: "TimeBlind: A Spatio-Temporal Compositionality Benchmark for Video LLMs"
- Presentation ID: bQweUa7Ug3
- Timestamp: N/A (Paper Text)
- Slide: Table 1
- File paths: `storage/workshops/papers/thecvf-com_cvpr_2026_workshop_vidllms/bQweUa7Ug3.pdf`

**Verbatim Quote:**
> "To truly diagnose understanding, an evaluation must hold the visual content constant and vary only the temporal dynamics. To address this, we introduce TimeBlind, a diagnostic benchmark for compositional spatio-temporal understanding... TimeBlind adopts a minimal-pairs design... to eliminate static and linguistic shortcuts." (Evidence #7)
> "These results indicate that while open-source MLLMs may effectively detect isolated events, they lack the necessary logical abilities to reason about precise relationships between multiple events, particularly regarding causality... scores a mere 7.5% in the Causal Contingency sub-category." (Evidence #3)

**Source Type:** [LOCAL]

### Chimera Hallucination: Mis-assembly of Temporal Segments

**Summary:** The "Chimera Hallucination" failure mode occurs when models stitch together spatiotemporally present but causally unrelated segments into a spurious narrative. This highlights that models perceive video as a collection of static frames rather than a continuous event chain.

**Source Details:**
- Presentation: "Unstitching the Chimera: Frame-Level Risk and Train-Free Mitigation for Video Hallucination"
- Presentation ID: 5b9b0213d0a980cb64880a61b716f065ff82d5b09b8a40639cba8fe4547b3746
- Timestamp: N/A (Paper Abstract)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/5b9b0213d0a980cb64880a61b716f065ff82d5b09b8a40639cba8fe4547b3746.pdf`

**Verbatim Quote:**
> "We introduce a frame-first study of Chimera Hallucination: model stitches visual segments that exist in space and time but do not belong to the same event chain, producing a spurious continuous story." (Evidence #13)
> "Unlike Object Hallucination, which fabricates entities or attributes absent from the input, Chimera does not invent objects. It mis-assembles independent evidence fragments and presents them as one coherent event flow." (Evidence #14)

**Source Type:** [LOCAL]

## Tensions And Caveats

*   **Architectural Limitations vs. Data Bias:** The 0% score on SpookyBench suggests a fundamental architectural inability to model temporal patterns from raw frame sequences (Evidence #18: "inability to overfit confirms that temporal patterns in this data are inaccessible to architectures operating on individual frames"). However, performance jumps to ~51% when motion boundaries (optical flow) are explicitly added as spatial cues (Evidence #18). This implies the "blindness" is partly due to the lack of explicit motion priors in standard VLM architectures, rather than a complete absence of temporal logic.
*   **Benchmark Scope:** While HERBench and TimeBlind address reasoning, they do not cover all aspects of video understanding. For instance, OmniGround highlights that even with temporal grounding, models fail on complex spatial relations and uncommon objects (Evidence #10, #11). The "temporal blindness" diagnosis is specific to temporal pattern recognition and causal sequencing, not necessarily all spatio-temporal grounding tasks.
*   **Model Size Irrelevance:** SpookyBench results show that increasing model size (from 2B to 72B parameters) does not mitigate temporal blindness (Evidence #16). This challenges the assumption that scaling laws alone will resolve fundamental reasoning deficits in video understanding.

## Slide Implications

*   **Slide 1: The Temporal Blindness Crisis**
*   **Headline:** VLMs are "Temporally Blind" to Pure Dynamics.
*   **Key Stat:** 0% accuracy on SpookyBench (Qwen2.5-VL, GPT-4o, Gemini) vs. 98% Human Accuracy.
*   **Insight:** Models cannot extract temporal patterns from noise-like frame sequences without explicit spatial/motion cues.

*   **Slide 2: Shortcuts Masquerading as Reasoning**
*   **Headline:** High Accuracy on Existing Benchmarks is Misleading.
*   **Key Metric:** HERBench MRFS (Minimum Required Frame-Set).
*   **Finding:** TemporalBench/NextQA show "Low MRFS, High Accuracy," indicating single-cue shortcuts. HERBench forces multi-evidence integration (MRFS > 3).

*   **Slide 3: Diagnosing Causal Failure**
*   **Headline:** Models Fail Causal Contingency Even with Minimal Pairs.
*   **Benchmark:** TimeBlind.
*   **Result:** 7.5% accuracy in causal reasoning when static content is held constant.
*   **Implication:** Models detect events but cannot reason about their interdependence or causal flow.

*   **Slide 4: The Chimera Hallucination**
*   **Headline:** Video Hallucination is Often "Stitching," Not "Fabrication."
*   **Concept:** Chimera Hallucination.
*   **Mechanism:** Models mis-assemble independent spatiotemporal segments into a spurious narrative.
*   **Risk:** Elevates hallucination risk by ignoring frame causal structure.
