## Answer

New evaluation suites are exposing that current VLM benchmarks overestimate capability by allowing models to rely on **language shortcuts** and **distributional biases** rather than true visual grounding. Specifically:

1.  **VisualOverload** reveals that models fail in "really dense scenes" where global understanding shortcuts fail, requiring simple, knowledge-free vision tasks in overloaded contexts [7].
2.  **AVA-Bench** shifts from holistic VQA to **Atomic Visual Abilities (AVAs)**, arguing that standard LLM-based VQA protocols mask specific visual limitations by allowing language heads to compensate for weak visual features [2, 5].
3.  **Think 360°** introduces **width-centric reasoning** as a missing axis, contrasting with traditional "depth" benchmarks. It exposes that models fail to branch, prune, and backtrack in solution spaces, a capability not measured by standard depth-oriented benchmarks [11, 13, 14].
4.  **Dynamic/Temporal Protocols** (e.g., **TimeBlind**, **TRM-VLA**) highlight that static benchmarks ignore spatio-temporal compositionality and the need for memory across time, revealing brittle temporal understanding in MLLMs [9, 23].

These suites replace holistic VQA with **atomic metrics** (AVA-Bench), **width-centric reasoning** (Think 360°), and **spatio-temporal compositionality** (TimeBlind) to measure true perception rather than language-driven accuracy.

## Evidence

### VisualOverload: Dense Scenes and Global Shortcuts

**Summary:** VisualOverload challenges the assumption that state-of-the-art VLMs have solved basic visual understanding. It uses densely populated scenes to break global understanding shortcuts, requiring models to perform simple, knowledge-free vision tasks.

**Source Details:**
- Presentation: "VisualOverload: Probing Visual Understanding of VLMs in Really Dense Scenes"
- Presentation ID: visualoverload_dense_scenes
- Timestamp: N/A (Paper only)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/a36399d3f3a4cd6191d77b68a6b4f1d8668af18e08c937aed80ed014bc9dc208.pdf`

**Verbatim Quote:**
> "Unlike prior VQA datasets that typically focus on near global image understanding, VisualOverload challenges models to perform simple, knowledge-free vision tasks in densely populated (or, overloaded) scenes."

**Source Type:** [LOCAL]

### AVA-Bench: Atomic Visual Abilities vs. Holistic VQA

**Summary:** AVA-Bench argues that the common protocol of pairing Vision Foundation Models (VFMs) with LLMs for broad VQA evaluation masks specific visual limitations. It proposes evaluating "Atomic Visual Abilities" to reveal strengths and weaknesses that holistic benchmarks hide.

**Source Details:**
- Presentation: "AVA-Bench: Atomic Visual Ability Benchmark for Vision Foundation Models"
- Presentation ID: ava_bench_atomic
- Timestamp: 0.88-120.63s
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/c7eb0fd71587c1f88f069c15a26e7716dba8bed4b7672be94e768be17839bddc.pdf`

**Verbatim Quote:**
> "A common approach pairs VFMs with large language models (LLMs) as general-purpose heads, followed by evaluation on broad Visual Question Answering (VQA) benchmarks. However, this protocol has two k..." [2]
> "Different user often needs to apply VFMs on various downstream task. For examples, industrial engi..." [16]

**Source Type:** [LOCAL]

### Think 360°: Width-Centric Reasoning

**Summary:** Think 360° identifies "reasoning width" as a missing axis in current benchmarks, which focus almost exclusively on "reasoning depth" (longer chains of thought). It exposes that models fail to branch, prune, and backtrack, which are essential for true problem-solving.

**Source Details:**
- Presentation: "Beyond Depth: Evaluating the Width-centric Reasoning Capability of MLLMs"
- Presentation ID: think360_width_reasoning
- Timestamp: 0.00-118.80s (Intro), 353.44-385.64s (Conclusion)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/c2995ac6abc0d43caf05aa3473dc1dcb85c14e41bdad3812304e39d42e803af8.pdf`

**Verbatim Quote:**
> "Most reasoning benchmarks ask models to think deeper. We argue that's only half of the story and we'll show that what's really holding modern multimodal LLMs back is their ability to think wider." [14]
> "To sum up, width is the missing axis of reasoning, and Think360 is built to measure it. We hope this benchmark inspires the community to build models that think not only deeper, but also wider." [13]

**Source Type:** [LOCAL]

### Seeing Without Looking: Language Shortcuts in VQA

**Summary:** This work highlights that benchmark accuracy can remain high even when visual input is weakened, due to strong language-side regularities. This suggests that current benchmarks may not effectively measure fine-grained visual grounding.

**Source Details:**
- Presentation: "Seeing without Looking: Do Vision-Language Benchmarks Really Test Vision?"
- Presentation ID: seeing_without_looking
- Timestamp: N/A (Workshop paper only)
- Slide: N/A
- File paths: `storage/workshops/papers/openaccess-thecvf-com_cvpr2026_workshops_grail-v/cvf_a1466450d6ead2b3edb7.pdf`

**Verbatim Quote:**
> "strong language-side regularities that allow models to maintain correct answers even when visual input is weakened [ 11, 25]. This observation points to a deeper measurement problem: benchmark accuracy... may not be an effective metric for assessing fine-grained visual grounding."

**Source Type:** [LOCAL]

### TimeBlind: Spatio-Temporal Compositionality

**Summary:** TimeBlind exposes the brittle grasp of temporal dynamics in MLLMs, which master static semantics but fail at fine-grained spatio-temporal understanding. It categorizes temporal understanding into atomic events, properties, and interdependencies.

**Source Details:**
- Presentation: "TimeBlind: A Spatio-Temporal Compositionality Benchmark for Video LLMs"
- Presentation ID: timeblind_spatiotemporal
- Timestamp: N/A (Paper only)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/724e55ddd1c31d7f3ba0d2afd604cb33996120c4e6bce850d600a41550fe0bec.pdf`

**Verbatim Quote:**
> "Fine-grained spatio-temporal understanding is essential for video reasoning and embodied AI. Yet, while Multimodal Large Language Models (MLLMs) master static semantics, their grasp of temporal dynamics remains brittle."

**Source Type:** [LOCAL]

## Tensions And Caveats

1.  **Metric Fragmentation:** There is a tension between the proliferation of specialized benchmarks (AVA-Bench, Think 360°, VisualOverload, TimeBlind) and the need for consolidated evaluation. As noted in the CV4Science workshop, over a third of papers did not evaluate on top benchmarks, highlighting a lack of consensus [20].
2.  **Language Shortcuts in Recovery:** In embodied AI, closed recovery-action spaces may under-credit semantically reasonable alternative recoveries, while candidate vocabularies can introduce language-and-vocabulary shortcuts, complicating the measurement of true error recovery [8].
3.  **Holistic vs. Atomic Trade-off:** While AVA-Bench advocates for atomic abilities, there is a risk that focusing solely on atomic tasks may miss the compositional nature of real-world vision, which requires integrating these atomic abilities into holistic understanding [2, 5].
4.  **Uncertainty in "Width" Measurement:** The concept of "reasoning width" is novel and its measurement via Think 360° is still being established. It is unclear how widely this metric will be adopted compared to established depth metrics [11, 13].

## Slide Implications

*   **Slide 1: The Illusion of Competence:** Current VLM benchmarks overestimate capability due to language shortcuts. VisualOverload and "Seeing Without Looking" show that models can answer correctly without true visual grounding.
*   **Slide 2: Beyond Depth:** Think 360° introduces "width-centric reasoning" as a critical missing axis. Models fail to branch and backtrack, a limitation not captured by depth-only benchmarks.
*   **Slide 3: Atomic vs. Holistic:** AVA-Bench argues that holistic VQA masks specific visual failures. Atomic Visual Abilities provide a more granular and honest assessment of VFM strengths and weaknesses.
*   **Slide 4: Temporal Brittle:** TimeBlind reveals that MLLMs' temporal understanding is brittle. Static benchmarks fail to capture the need for spatio-temporal compositionality in video reasoning.
*   **Slide 5: Call for Consensus:** The community needs to consolidate benchmarks to enable comparable metrics. The current fragmentation (AVA, Think 360, VisualOverload, etc.) hinders progress.
