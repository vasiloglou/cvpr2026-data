## Answer

Current Video Language Models (VLMs) exhibit severe "temporal blindness," failing to reason about dynamics even when spatial recognition is high. This is evidenced by a **0% accuracy** on purely temporal pattern recognition tasks (TimeLens) and sharp performance drops on event attributes like speed and force (TimeBlind).

New benchmarks disentangle genuine spatio-temporal reasoning from shortcuts through three primary mechanisms:
1.  **Minimal-Pair Isolation:** TimeBlind isolates temporal structure by varying only dynamic attributes (e.g., speed) while keeping static content constant, revealing that models rely on spatial priors rather than temporal logic.
2.  **Multi-Evidence Enforcement:** HERBench structurally enforces the need for $k \ge 3$ distinct, non-redundant visual cues, using the "Minimum Required Frame-Set" (MRFS) metric to prove that models often answer correctly using only a single salient frame or language priors.
3.  **Counterfactual Filtering:** VLM Reality Check and Real-3DQA use causal counterfactuals and "blind" text-only baselines to filter out questions solvable by language priors alone, ensuring that high scores reflect genuine visual-spatial-temporal grounding.

## Evidence

### TimeLens: The 0% Temporal Blindness Diagnostic

**Summary:** TimeLens reveals that state-of-the-art VLMs (including GPT-4 and Gemini) are completely blind to purely temporal patterns, achieving 0% accuracy compared to 98% for humans. The root cause is identified as frame-based sampling rather than continuous stream processing.

**Source Details:**
- Presentation: "Time Blindness: Why Video-Language Models Can’t See What Humans Can?"
- Presentation ID: 3wANeXAIy4U
- Timestamp: 1.32-118.67s
- Type: [LOCAL]

**Verbatim Quote:**
> "So, we evaluated top-tier video language models including closed-source models like GPT-4 and Gemini and a lot of open-source models. And we discovered that they are completely blind to purely temporal patterns. While human evaluators can easily recognize these patterns with 98% accuracy, every single state-of-the-art model that we tested scored exactly 0%. So, to understand this failure, we have to look at how today's video language models are built. So, currently V VLMs do not truly watch a video as a continuous stream. Instead, they sample individual frames..."

### TimeBlind: Fragility in Temporal Attributes

**Summary:** TimeBlind demonstrates that while models can recognize isolated events, they fail to characterize event properties (speed, force). Performance drops significantly on these attributes, and increasing input frames or test-time reasoning yields negligible gains, confirming "time-blindness."

**Source Details:**
- Presentation: "TimeBlind: A Spatio-Temporal Compositionality Benchmark for Video LLMs"
- Presentation ID: bQweUa7Ug3
- Timestamp: N/A (Paper Abstract/Intro)
- Type: [LOCAL]

**Verbatim Quote:**
> "GPT-5 demonstrate reasonable proficiency in recognizing isolated events (achieving 49.2% and 58.3% I-Acc, respectively), their performance degrades sharply on event attributes—such as Speed (slowly vs. rapidly), and Force (forcefully vs. gently)—dropping to 36.7% and 32.3% I-Acc. Moreover, extensive ablation studies demonstrate that model performance remains poor even with increased input frames or test-time reasoning, as GPT-5 gains only 3.3% I-Acc, indicating models remain “time-blind” and fragile in temporal reasoning."

### HERBench: Disentangling Shortcuts via Multi-Evidence Integration

**Summary:** HERBench exposes that high benchmark scores (70-90%) are misleading because models exploit shortcuts like single-frame salience or text leakage. The benchmark enforces multi-evidence integration ($k \ge 3$ cues) to diagnose true temporal reasoning capabilities.

**Source Details:**
- Presentation: "HERBench: A Benchmark for Multi-Evidence Integration in Video Question Answering"
- Presentation ID: qzftmmWwTsc
- Timestamp: 0.00-0.00s
- Type: [LOCAL]

**Verbatim Quote:**
> "Video LLMs look like they're crushing video understanding. They score 70 to nearly 90% on benchmarks such as MVBench, NextQA, and TemporalBench. But there's a catch. When researchers audit these benchmarks, they find that models aren't really doing temporal reasoning. They are exploiting shortcuts. A single salient frame is often enough to answer the question. The question text alone leaks the answer. Common object-action priors do the rest. So the headline numbers are misleading."

### VLM Reality Check: Causal Counterfactuals for Bias Diagnosis

**Summary:** VLM Reality Check introduces causal counterfactuals to diagnose cognitive biases. It highlights that high benchmark scores often reflect dataset correlations rather than genuine visual reasoning, providing a method to filter out language-prior-driven answers.

**Source Details:**
- Presentation: "VLM Reality Check: A Causal Counterfactual Benchmark for Diagnosing Cognitive Biases in Vision-Language Models"
- Presentation ID: cvf_40b7cf9107e9ad9f8a1e
- Timestamp: N/A (Paper Abstract)
- Type: [LOCAL]

**Verbatim Quote:**
> "Vision-Language Models (VLMs) achieve high scores on popular benchmarks, yet these metrics often reﬂect dataset correlations rather than genuine visual reasoning. We in- troduce VLM Reality Check, a causal counterfactual..."

### Real-3DQA: Filtering Language Priors via "Blind" Baselines

**Summary:** Real-3DQA filters out questions solvable by language priors by comparing model performance against a "blind" text-only counterpart. Questions answered correctly by both are removed, ensuring the benchmark measures genuine spatial dependency.

**Source Details:**
- Presentation: "Do 3D Large Language Models Really Understand 3D Spatial Relationships?"
- Presentation ID: site_a11db0a8f6b1c5c8fa4b
- Timestamp: N/A (Paper Abstract/Method)
- Type: [LOCAL]

**Verbatim Quote:**
> "address this, we introduce Real-3DQA, a benchmark that filters out questions solvable by language priors alone... We compare each 3D-LLM’s accuracy to its “blind” counterpart—finetuned on text-only QA pairs without any 3D inputs. Questions answered correctly by both models are considered low in3D dependencyand are removed, as the answer can be inferred without spatial understanding."

## Tensions And Caveats

*   **Sampling Architecture vs. Reasoning:** The 0% score on TimeLens suggests a fundamental architectural limitation (frame sampling) rather than just a training data issue. [LOCAL: 3wANeXAIy4U]
*   **Benchmark Inflation:** There is a significant tension between headline benchmark scores (70-90% on MVBench/NextQA) and actual reasoning capability, as models exploit text leakage and single-frame shortcuts. [LOCAL: qzftmmWwTsc]
*   **Test-Time Scaling Limits:** Increasing input frames or using test-time reasoning does not significantly mitigate temporal blindness (e.g., GPT-5 only gains 3.3% I-Acc on TimeBlind), suggesting that current scaling laws do not automatically confer temporal logic. [LOCAL: bQweUa7Ug3]
*   **Spatial vs. Temporal Prioritization:** Models appear to master static semantics but remain brittle on temporal dynamics, indicating a bias toward spatial features in current MLLM training objectives. [LOCAL: bQweUa7Ug3]

## Slide Implications

*   **Slide 1: The Temporal Blindness Crisis**
*   **Key Stat:** 0% accuracy on purely temporal patterns (TimeLens) vs. 98% Human.
*   **Cause:** Frame-based sampling breaks continuous temporal stream understanding.
*   **Source:** TimeLens Presentation (3wANeXAIy4U).

*   **Slide 2: Deconstructing the Shortcut**
*   **Problem:** High benchmark scores (70-90%) are misleading due to single-frame salience and text leakage.
*   **Solution:** HERBench enforces $k \ge 3$ multi-evidence cues to force genuine temporal integration.
*   **Source:** HERBench Presentation (qzftmmWwTsc).

*   **Slide 3: Diagnostic Rigor**
*   **Method:** Use "Blind" text-only baselines (Real-3DQA) and Causal Counterfactuals (VLM Reality Check) to filter language-prior shortcuts.
*   **Finding:** Models fail on event attributes (Speed/Force) even with increased frames, proving "time-blindness" is structural, not just data-hungry.
*   **Source:** TimeBlind Paper (bQweUa7Ug3), Real-3DQA (site_a11db0a8f6b1c5c8fa4b).
