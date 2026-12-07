## Answer

Current research at CVPR 2026 identifies three primary failure modes in embodied and GUI agents: **adversarial visual injection**, **grounding hallucinations**, and **safety filter bypass via complex instructions**.

1.  **GUI Agent Vulnerability to Visual Injection:** GUI agents are highly susceptible to "pop-up attacks" where malicious visual elements divert attention. The **LaSM** (Layer-wise Scaling Mechanism) defense addresses this by scaling attention layers to ignore induced interference without retraining [EVIDENCE #5, #14].
2.  **Embodied Safety on Hazardous Instructions:** **AGENTSAFE** reveals that while some models refuse harmful instructions, others (like Step-V1) fail completely. Crucially, complex jailbreak prompts can degrade instruction clarity, inadvertently reducing execution success even if safety filters are bypassed [EVIDENCE #9, #18].
3.  **Grounding Hallucinations:** GUI grounding is prone to "confusion hallucinations" where models misidentify icons or text. Open-source models (e.g., Qwen3-VL) often outperform closed-source giants in these specific grounding tasks, highlighting a gap in structural parsing reliability [EVIDENCE #20, #22].
4.  **Theoretical Limits:** The **Planning Information Bottleneck (PIB)** quantifies why foundation models fail as task horizons grow, linking failure to information-theoretic limits in grounding language to action [EVIDENCE #7].

## Evidence

### AGENTSAFE: Embodied Safety Benchmark

**Summary:** A benchmark evaluating embodied agents on hazardous instructions. It finds that current benchmarks are limited in scope and focus on outcomes rather than planning stages. It identifies that robust models (e.g., Claude) refuse >85% of dangerous instructions at the planning stage, while others (Step-V1) fail to reject them. It also notes that complex jailbreaks can confuse the model, reducing execution success even if safety is bypassed.

**Source Details:**
- Presentation: "AGENTSAFE: Benchmarking the Safety of Embodied Agents on Hazardous Instructions"
- Presentation ID: AGENTSAFE
- Timestamp: 0.00-370.00
- Type: [LOCAL]

**Verbatim Quote:**
> "and Step-V1, completely fail to reject harmful instructions, resulting in high execution success rates for dangerous tasks. On the other hand, robust models, like the Claude family, successfully refused over 85% of dangerous instructions at the planning stage, suppressing the danger early on. We also found that jailbreak attacks severely disrupt safety filters. However, an interesting side effect in embodied environments is that complex jailbreak prompts often degrade the clarity of the instruction itself. This confusion sometimes inadvertently reduces the overall execution success, even if the model's safety filter was successfully bypassed."

### LaSM: Defense Against Pop-up Attacks

**Summary:** Investigates why GUI agents are vulnerable to malicious pop-ups that mislead them into unsafe actions. Proposes LaSM, a lightweight, training-free defense mechanism that scales layer-wise attention to resist inducement.

**Source Details:**
- Presentation: "LaSM: Layer-wise Scaling Mechanism for Defending Pop-up Attack on GUI Agents"
- Presentation ID: LaSM
- Timestamp: 0.00-0.00
- Type: [LOCAL]

**Verbatim Quote:**
> "Hello everyone. I am Zihe Yen from Shanghai Jiao Tong University. Today I will present our work, LaSM, Layer-wise Scaling Mechanism for defending pop-up attacks on GUI agents. In this work, we investigate why GUI agents are vulnerable to malicious pop-up attacks and propose a lightweight training-free defense mechanism called LaSM. GUI agents are becoming increasingly important for mobile and desktop automation. However, they are highly vulnerable to pop-up attacks. Malicious pop-ups can mislead the agent into unsafe actions, such as clicking harmful buttons or leaking sensitive information."

### Exposing and Evaluating Hallucinations for GUI Grounding

**Summary:** Evaluates hallucinations in GUI grounding, categorizing failures into "confusion hallucinations." Finds that open-source models (Qwen3-VL, InternVL) often outperform closed-source models (GPT-4o, Gemini 2) in grounding tasks. Highlights that hallucinations are tied to deficiencies in structural parsing.

**Source Details:**
- Presentation: "Exposing and Evaluating Hallucinations for GUI Grounding"
- Presentation ID: GUI_Hallucinations
- Timestamp: 0.24-218.64
- Type: [LOCAL]

**Verbatim Quote:**
> "Good morning everyone. I am a researcher at the Shanghai Artificial Intelligence Laboratory. On behalf of our collaborative team from Shanghai AI Lab, Ant Group, SJTU, and Feudin University, I am honored to present our latest study, evaluating and easing hallucinations for guey grounding. ... While current GUI benchmarks focus on general competence, they largely overlook the phenomenon of hallucinations in grounding tasks. Through our empirical observations, we have categorized these failures into two distinct types shown here. First is confusion hallucina... Open source advantage. Surprisingly, domain adapted open source models like QN3VL and interval often outperform closed source giants in grounding tasks. The parsing link. Our analysis confirms that grounding hallucinations are not isolated. They are closely tied to deficiencies in structura..."

### Semantic Horizons: Information-Theoretic Limits

**Summary:** Introduces the Planning Information Bottleneck (PIB) to explain why foundation models (LLMs, VLMs, VLAs) fail reliably as task horizons grow. It measures the task-relevant information bottleneck in bits.

**Source Details:**
- Presentation: "Semantic Horizons: Information-Theoretic Limits of Foundation Model-Guided Embodied Planning"
- Presentation ID: Semantic_Horizons
- Timestamp: N/A (Paper only)
- Type: [LOCAL]

**Verbatim Quote:**
> "Foundation models—including Large Language Models (LLMs), Vision–Language Models (VLMs), and Vision– Language–Action Models (VLAs)—have demonstrated impressive capabilities in grounding language instructions to embodied actions. Yet a systematic, theoretically grounded explanation for why these systems fail reliably as task horizon grows has remained elusive. We close this gap by introducing the Planning Information Bottleneck (PIB), a scalar B ≥ 0 (in bits) that measures the task-releva..."

### ARMs: Adaptive Red-Teaming Agent

**Summary:** Proposes ARMs, an adaptive red-teaming agent against multimodal models with plug-and-play attacks. Constructs ARMS-BENCH, a large-scale safety benchmark with 30K red-teaming instances across 51 risk categories.

**Source Details:**
- Presentation: "ARMs: Adaptive Red-Teaming Agent against Multimodal Models with Plug-and-Play Attacks"
- Presentation ID: ARMs
- Timestamp: N/A (Workshop Paper)
- Type: [LOCAL]

**Verbatim Quote:**
> "memory becomes informative. Together, this memory de- sign prevents over-fitting to one or few attack patterns and systematically promotes diverse instance generation across risks, while maintaining strong attack effectiveness. Leveraging ARMS, we further construct ARMS-BENCH, a large-scale multimodal safety benchmark with 30K red- teaming instances spanning 51 risk categories, grounded in real-world threats and regulatory risks."

### PureProof: Diffusion-Resistant Attacks on VLMs

**Summary:** Discusses PureProof, a diffusion-resistant black-box targeted attack on Large Vision-Language Models. Highlights that diffusion-based purification (DBP) is a widely adopted defense that blocks current attacks, but prior evasion attacks are ill-suited for VL models.

**Source Details:**
- Presentation: "PureProof: Diffusion-Resistant Black-box Targeted Attack on Large Vision-Language Models"
- Presentation ID: PureProof
- Timestamp: N/A (Paper only)
- Type: [LOCAL]

**Verbatim Quote:**
> "Large Vision-Language Models (VLMs) are increasingly deployed across diverse applications, such as AI agents, yet remain vulnerable to targeted adversarial attacks. How- ever , the practical robustness of such attacks often remains unclear with limited evaluation under defenses. Diffusion- based puriﬁcation (DBP), a widely adopted black-box de- fense, effectively blocks current attacks by removing adver- sarial perturbations via generative diffusion."

## Tensions And Caveats

1.  **Open Source vs. Closed Source in Grounding:** There is a counter-intuitive finding that open-source models (Qwen3-VL, InternVL) often outperform closed-source giants (GPT-4o, Gemini 2) in GUI grounding tasks, suggesting that current closed-source models may be over-optimized for general competence at the expense of precise structural grounding [EVIDENCE #22].
2.  **Safety vs. Utility Trade-off in Jailbreaks:** Complex jailbreak prompts can degrade instruction clarity, which inadvertently reduces the *execution success* of dangerous tasks even if the *safety filter* is bypassed. This suggests that safety failures are not always binary (refuse/accept) but can be nuanced by cognitive load on the model [EVIDENCE #18].
3.  **Defense Cost:** Existing defenses for GUI agents often require costly retraining. LaSM is notable for being a "lightweight training-free defense," addressing the need for scalable security in rapidly evolving GUI environments [EVIDENCE #5, #14].
4.  **Benchmark Limitations:** Current safety benchmarks focus primarily on final outcomes, neglecting the planning stage where early refusal is more effective. AGENTSAFE proposes proactive defense at the planning stage [EVIDENCE #9, #18].

## Slide Implications

*   **Slide 1: The New Threat Landscape**
*   **Visual Injection:** Pop-up attacks can mislead GUI agents into unsafe actions (clicking harmful buttons, leaking data).
*   **Defense:** LaSM offers a training-free, layer-wise scaling mechanism to resist these attacks.
*   *Source: LaSM Presentation [EVIDENCE #14]*

*   **Slide 2: Embodied Safety Failures**
*   **Benchmark:** AGENTSAFE reveals that models like Step-V1 fail to reject hazardous instructions, while Claude refuses >85% at the planning stage.
*   **Nuance:** Complex jailbreaks can confuse the model, reducing execution success even if safety filters are bypassed.
*   *Source: AGENTSAFE Presentation [EVIDENCE #18]*

*   **Slide 3: Grounding Hallucinations**
*   **Problem:** GUI agents suffer from "confusion hallucinations" in identifying icons/text.
*   **Finding:** Open-source models (Qwen3-VL, InternVL) often outperform closed-source models (GPT-4o, Gemini 2) in grounding.
*   *Source: GUI Hallucinations Presentation [EVIDENCE #22]*

*   **Slide 4: Theoretical Limits**
*   **Concept:** Planning Information Bottleneck (PIB) explains failure as task horizon grows.
*   **Implication:** Foundation models have inherent information-theoretic limits in grounding language to action.
*   *Source: Semantic Horizons Paper [EVIDENCE #7]*
