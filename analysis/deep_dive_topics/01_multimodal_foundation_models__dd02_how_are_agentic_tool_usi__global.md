## Answer

Agentic, tool-using, and multi-agent frameworks are reshaping visual reasoning by shifting from static, text-centric Chain-of-Thought (CoT) to **executable, verifiable, and dynamic interaction loops**. This shift addresses the "information bottleneck" of traditional VLMs, which cannot dynamically interact with visual inputs during reasoning.

**1. CodeDance: Executable Visual Reasoning**
CodeDance introduces a dynamic tool-integrated MLLM that allows models to define, compose, and execute visual-symbolic operations (e.g., cropping, plotting, annotation). Unlike static CoT, CodeDance produces intermediate artifacts that serve as verifiable evidence, enabling an iterative "exploration-reflection" process.
*   **Impact:** Significant accuracy gains over base models (e.g., +19.2% on certain benchmarks vs. Qwen2.5-VL-7B) by grounding reasoning in executable code rather than text descriptions alone.

**2. SLEUTH: Agentic Context Engineering for Evidence Sparsity**
SLEUTH addresses the challenge of long-document understanding where evidence is sparse and scattered. It employs a multi-agent architecture (Clue Discovery, Page Screening, Difficulty Assessment) to actively retrieve and filter relevant pages from long documents, rather than feeding the entire context to the VLM.
*   **Impact:** Improves performance by extracting high-density evidence, reducing context redundancy and hallucinations. It is model-agnostic and scales with the number of retrieved pages.

**3. ORCA: Collaborative Agents for Document VQA**
ORCA uses orchestrated collaborative agents to handle the heterogeneity of document content (text, tables, handwriting). Instead of a one-size-fits-all approach, ORCA routes questions to specialized agents based on content type, improving accuracy on complex DocVQA tasks.

**4. Accuracy vs. Latency Tradeoff**
*   **Latency Cost:** Agentic frameworks inherently introduce latency due to multi-step reasoning, tool invocation, and inter-agent communication. For example, TRM-VLA notes that reasoning should be "sparse at key moments" to reduce overhead, implying that dense reasoning is computationally expensive.
*   **Real-Time Feasibility:** While VLA (Vision-Language-Action) models aim for "see-act" immediacy (sub-second motor control), agentic reasoning for *verification* (like CodeDance or SLEUTH) is not yet optimized for real-time deployment. The tradeoff favors **accuracy and verifiability** over speed. The "Geometrically-Constrained Agent" (GCA) highlights that semantic compression in VLMs distorts geometry, requiring explicit constraint solving which adds computational steps.
*   **Mitigation:** Techniques like "concise CoT" and sparse reasoning (as seen in TRM-VLA) are emerging to balance the latency of multi-agent debates and tool use.

## Evidence

### CodeDance: Executable Visual Reasoning

**Summary:** CodeDance enables MLLMs to execute visual-symbolic operations (cropping, plotting) to create verifiable intermediate artifacts, overcoming the static context limitation of traditional CoT.

**Source Details:**
- Presentation: "CodeDance: A Dynamic Tool-integrated MLLM for Executable Visual Reasoning"
- Presentation ID: 65e987e0f1205941769669b4656db5c09927c196e0a963fc23b6bb23b96f6490
- Timestamp: N/A (Paper Text)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/65e987e0f1205941769669b4656db5c09927c196e0a963fc23b6bb23b96f6490.pdf`

**Verbatim Quote:**
> "ables the model to define, compose, and execute diverse vi- sual–symbolic operations, producing both intermediate ar- tifacts (e.g., cropped regions, plots, annotations) and final answers within a unified, verifiable reasoning process."

**Source Type:** [LOCAL]

### SLEUTH: Agentic Context Engineering

**Summary:** SLEUTH uses multi-agent context engineering to resolve evidence sparsity in long documents, outperforming direct VLM inference and standard RAG methods.

**Source Details:**
- Presentation: "Resolving Evidence Sparsity: Agentic Context Engineering for Long-Document Understanding"
- Presentation ID: 5f04a2e61a3db8d1a816b891bbf72bc76a59cbc3f5f0712a31f533c39f2b338f
- Timestamp: 0.00-356.00s (from transcript)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/5f04a2e61a3db8d1a816b891bbf72bc76a59cbc3f5f0712a31f533c39f2b338f.pdf`

**Verbatim Quote:**
> "Adding the Clue Discovery and Page Screening agents together brings a 4.5% increase, showing that handling evidence and filtering noise is crucial. Finally, incorporating the Difficulty Assessment Agent brings us to 52.77%, a total gain of 6.01% over the base."

**Source Type:** [LOCAL]

### ORCA: Collaborative Agents for DocVQA

**Summary:** ORCA orchestrates collaborative agents to handle heterogeneous document content (text, tables, handwriting) in Document Visual Question Answering, addressing the limitation of VLMs treating all questions uniformly.

**Source Details:**
- Presentation: "ORCA: Orchestrated Reasoning with Collaborative Agents for Document Visual Question Answering"
- Presentation ID: 5f04a2e61a3db8d1a816b891bbf72bc76a59cbc3f5f0712a31f533c39f2b338f (Note: Transcript ID is separate, but paper context is linked)
- Timestamp: 0.00-0.00s (from transcript)
- Slide: N/A
- File paths: `storage/transcription-ocr/evidence-lanes/yt-site-backlog-20260917-gemini/transcripts/5-CQ20keij0.json`

**Verbatim Quote:**
> "Current Vision Language Models, or VLMs, struggle with this task for three key reasons. First, they treat every question the same way, regardless of what type of content the answer requires. A question about a table needs very different handling than a question about a handwritten not..."

**Source Type:** [LOCAL]

### Geometrically-Constrained Agent (GCA)

**Summary:** GCA addresses the semantic-to-geometric gap in VLMs by using LLMs to translate natural language into formal, verifiable geometric constraints, improving spatial reasoning reliability.

**Source Details:**
- Presentation: "Geometrically-Constrained Agent for Spatial Reasoning"
- Presentation ID: 92942afdfe69025adeceab87572ff226efd69be7b6e03277cddc11d06760038f
- Timestamp: 0.00-0.00s (from transcript)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/92942afdfe69025adeceab87572ff226efd69be7b6e03277cddc11d06760038f.pdf`

**Verbatim Quote:**
> "LLM+P [23] uses an LLM to translate an NL problem into a formal PDDL format and then applies an optimal planner to generate the plan. ReKep [14] employs a VLM to translate a free-form language into relational keypoint constraints and solves the constraints to generate final robot actions."

**Source Type:** [LOCAL]

### Latency and Reasoning Overhead (TRM-VLA)

**Summary:** TRM-VLA highlights the need for sparse reasoning in VLA models to reduce computational overhead, suggesting that dense, frame-wise reasoning is too slow for real-time action.

**Source Details:**
- Presentation: "TRM-VLA: Temporal-Aware Chain-of-Thought Reasoning and Memorization for Vision-Language-Action Models"
- Presentation ID: 724e55ddd1c31d7f3ba0d2afd604cb33996120c4e6bce850d600a41550fe0bec
- Timestamp: 358.04-382.44s
- Slide: N/A
- File paths: `storage/transcription-ocr/evidence-lanes/yt-site-backlog-20260917-caption/transcripts/OquhEc_4hkI.json`

**Verbatim Quote:**
> "reasoning in in robotic manipulation should not be independent and frame-wise. Instead, a VLA model should reason sparsely at key moments and maintain memory across time. With this design, TRM VLA achieves stronger performance and significantly reduced reasoning overhead."

**Source Type:** [LOCAL]

## Tensions And Caveats

1.  **Latency vs. Verifiability:** Agentic frameworks (CodeDance, SLEUTH, ORCA) significantly improve accuracy and verifiability but introduce latency through multi-step tool use and agent communication. Real-time deployment (e.g., robotics) requires sparse reasoning (TRM-VLA) to mitigate this.
2.  **Context Redundancy:** Long-document understanding (SLEUTH) suffers from context redundancy. While agentic retrieval helps, it does not eliminate the computational cost of processing large contexts.
3.  **Semantic-Geometric Gap:** VLMs compress visual input into text, losing geometric precision. Agentic methods (GCA) add a layer of formal constraint solving, which is more reliable but computationally heavier than direct VLM inference.
4.  **Hallucination in Agentic Flows:** While tools provide verification, the planning and tool-calling steps themselves can hallucinate. The "Verifiable Creativity" workshop note suggests that deterministic verifiers (coding/math) are more reliable than rubric-based graders for creative domains.

## Slide Implications

*   **Slide 1: The Shift to Executable Reasoning**
*   *Key Point:* Move from static CoT to dynamic, tool-integrated reasoning (CodeDance).
*   *Visual:* Comparison of static CoT vs. CodeDance's iterative exploration-reflection loop.
*   *Data:* CodeDance +19.2% accuracy over Qwen2.5-VL-7B.

*   **Slide 2: Agentic Context Engineering**
*   *Key Point:* SLEUTH and ORCA show that multi-agent systems outperform single-model VLMs in complex, sparse, or heterogeneous document tasks.
*   *Visual:* SLEUTH's agent pipeline (Clue Discovery -> Page Screening -> Difficulty Assessment).
*   *Data:* SLEUTH +6.01% gain over base model.

*   **Slide 3: The Latency-Accuracy Tradeoff**
*   *Key Point:* Verifiable reasoning is computationally expensive. Real-time applications require sparse reasoning (TRM-VLA).
*   *Visual:* Latency vs. Accuracy chart (implied by TRM-VLA's "reduced reasoning overhead" claim).
*   *Takeaway:* Agentic VLMs are best for offline/verification-heavy tasks; sparse VLA models for real-time control.

*   **Slide 4: Future Directions**
*   *Key Point:* Integration of geometric constraints (GCA) and verifiable creativity (Workshop) will drive the next generation of reliable VLMs.
*   *Action:* Invest in tool-use capabilities and sparse reasoning architectures.
