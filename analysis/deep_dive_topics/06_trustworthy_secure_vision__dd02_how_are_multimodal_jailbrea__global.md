## Answer

Multimodal jailbreak threats are rapidly expanding from static text/image pairs into dynamic, temporal, and agentic domains, outpacing current defense mechanisms. The threat surface has bifurcated into three primary vectors:

1.  **Video-Driven Temporal Attacks:** Unlike static image jailbreaks, video-based attacks (e.g., SPTV, RunawayEvil) exploit temporal dynamics. By introducing subtle semantic variations across frames or using dynamic evolutionary strategies, attackers bypass static safety filters that fail to account for motion and context shifts. These attacks maintain high success rates even with low opacity or natural video backgrounds, indicating that current text-to-video and multimodal LLM safety filters are insufficient for temporal inputs.
2.  **3D and Geometric Vulnerabilities:** The rise of 3D Gaussian Splatting and point cloud classifiers introduces new attack surfaces. Attacks like "Poison Splat" and flexible isotropic resampling target the geometric integrity of 3D models, causing Denial of Service (DoS) or misclassification. The SPAR-3D workshop highlights that security in 3D generative vision is a nascent but critical field, with defenses lagging behind the rapid adoption of 3D assets in AR/VR and autonomous systems.
3.  **Agentic and Indirect Prompt Injection (IPI):** As AI systems evolve into agents (e.g., Computer-Use Agents, embodied agents), the threat shifts from direct prompt injection to indirect injection via external multimodal sources (images, videos, web comments). Attacks like MASLE demonstrate that agents are vulnerable to "poisoned" environments where malicious instructions are embedded in untrusted data (e.g., social media replies). Defenses like ARGUS (steering instruction-following) and SAFE-MLLM (adversarial training) are emerging, but they face challenges in maintaining utility while blocking complex, cross-modal hijacking.

Defenses are currently reactive. While methods like Dynamic Token Reweighting (DTR) and SafeMLLM offer lightweight, efficient protections, they often require significant computational overhead or fine-tuning. The consensus is that safety must be integrated into the model's core architecture (e.g., activation steering) rather than applied as a post-hoc filter, especially for agentic systems where the cost of failure is high.

## Evidence

### Video-Driven Jailbreaks (SPTV & RunawayEvil)

**Summary:** Video-based jailbreaks exploit temporal dynamics to bypass static image defenses. SPTV uses paraphrasing across frames to create temporal dynamics, while RunawayEvil uses dynamic evolutionary capabilities for Image-to-Video (I2V) models.

**Source Details:**
- Presentation: "Breaking Multimodal LLM Safety via Video-Driven Prompting"
- Presentation ID: a9577a8818a33efb79672cb260c401acaf260acf8e1d1ac1557673003a0462ec
- Timestamp: N/A (Paper Abstract/Intro)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/a9577a8818a33efb79672cb260c401acaf260acf8e1d1ac1557673003a0462ec.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "As a pioneering effort to bridge this critical safety gap, we demonstrate that video-driven jailbreak attacks are significantly more effective and robust against pre-defined system prompts than their image-based counterparts."
>
> "These frame-level differences effectively create temporal dynamics that bypass static image defenses while preserving the underlying malicious intent."

**Source Details:**
- Presentation: "RunawayEvil: Jailbreaking the Image-to-Video Generative Models"
- Presentation ID: aff8b981f715cd29212ecb38666dc49a4d642c11250ff1f92edcb0c6d7eb30a5
- Timestamp: N/A (Paper Abstract)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/aff8b981f715cd29212ecb38666dc49a4d642c11250ff1f92edcb0c6d7eb30a5.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "However, the security of such multimodal systems, particularly their vulnerability to jailbreak attacks, remains critically underexplored. To bridge this gap, we propose RunawayEvil, the first multimodal jailbreak framework for I2V models with dynamic evolutionary capability."

### 3D Gaussian Splatting & Point Cloud Attacks

**Summary:** 3D models are vulnerable to geometric attacks. "Poison Splat" targets 3D Gaussian Splatting, while flexible isotropic resampling attacks point cloud classifiers. The SPAR-3D workshop indicates a growing focus on 3D security.

**Source Details:**
- Presentation: "RemedyGS: Defend 3D Gaussian Splatting Against Computation Cost Attacks"
- Presentation ID: 261ed0da3562cecc4cf95c7fd06f19d7987f29b74f6f641037d5a253cc96d4e7
- Timestamp: N/A (Citation context)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/261ed0da3562cecc4cf95c7fd06f19d7987f29b74f6f641037d5a253cc96d4e7.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "RemedyGS: Defend 3D Gaussian Splatting Against Computation Cost Attacks" (Title implies the existence of computation cost attacks on GS).

**Source Details:**
- Presentation: "Good Can Sometimes be Bad: A Unified Attack against 3D Point Cloud Classifier by a Flexible Isotropic Resampling"
- Presentation ID: 261ed0da3562cecc4cf95c7fd06f19d7987f29b74f6f641037d5a253cc96d4e7 (Note: ID shared with RemedyGS in metadata, but transcript is distinct)
- Timestamp: 236.96-255.48s
- Slide: N/A
- File paths: `storage/download-corpus/event-media/captions/2EN2lWkd4Os.en.vtt`
- Type: [LOCAL]

**Verbatim Quote:**
> "We introduce a new stealth strategy by improving point code quality. Extensive experiments verify its effectiveness, stealth thiness, and robustness."

**Source Details:**
- Presentation: "SPAR-3D: Security, Privacy, and Adversarial Robustness in 3D Generative Vision Models"
- Presentation ID: TMYRyenVdtg
- Timestamp: 4705.92-4799.11s
- Slide: N/A
- File paths: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/TMYRyenVdtg.json`
- Type: [LOCAL]

**Verbatim Quote:**
> "SPAR-3D: Security, Privacy, and Adversarial Robustness in 3D Generative Vision Models" (Workshop Title).

### Agentic Systems & Indirect Prompt Injection (ARGUS, MASLE, AgentSafe)

**Summary:** Agentic systems are vulnerable to indirect prompt injection (IPI) via multimodal sources. ARGUS defends via steering instruction-following. MASLE shows high success in injecting prompts via web comments. AgentSafe highlights that planning stages are critical failure points.

**Source Details:**
- Presentation: "ARGUS: Defending Against Multimodal Indirect Prompt Injection via Steering Instruction-Following Behavior"
- Presentation ID: c4729996fd1ccf9dde1ad75a8eeea9b7667e0fa682e3bd08687548ee706f63cc
- Timestamp: 2121.12-2239.59s (Talk by Guang Yang)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/c4729996fd1ccf9dde1ad75a8eeea9b7667e0fa682e3bd08687548ee706f63cc.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "Multimodal API proposal opposed the simple yet devastating threat to system integrated with MLMs. In these systems, attacks can inject a malicious instructions into external multimodal sources such as images, videos, or audios. The attack's goal is to hijack the model's behavior dividing it from the user's intention to serve the attack's purpose such as phishing."

**Source Details:**
- Presentation: "Trustworthy AI: Attacks from Predictive to Agentic Systems"
- Presentation ID: u9ADZkurv_4
- Timestamp: 2848.88-2968.39s
- Slide: N/A
- File paths: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/u9ADZkurv_4.json`
- Type: [LOCAL]

**Verbatim Quote:**
> "masle is more successful than prior work systems like Wasp. If we look at their numbers, their attack success is really really low and we really evaluated against some of the same objectives they had the same adversarial objectives and masle was much more successful because it's fully automated and adaptive."
>
> "among all the UI elements we find that most effective um surface across all the web apps are the replies and the comments uh because they really are very accessible to an attacker."

**Source Details:**
- Presentation: "AGENTSAFE: Benchmarking the Safety of Embodied Agents on Hazardous Instructions"
- Presentation ID: L9danbjf4Bk
- Timestamp: 0.00-370.00s
- Slide: N/A
- File paths: `storage/transcription-ocr/evidence-lanes/yt-site-backlog-20260917-gemini/transcripts/L9danbjf4Bk.json`
- Type: [LOCAL]

**Verbatim Quote:**
> "Having identified that the planning stage is the most critical point of failure, we propose a proactive defense method called SAFE-..."

### Defensive Mechanisms (SafeMLLM, DTR)

**Summary:** Defenses include adversarial training (SafeMLLM) and dynamic token reweighting (DTR). SafeMLLM uses embedding-level approaches for efficiency. DTR uses last-token activations for steering.

**Source Details:**
- Presentation: "Towards Robust Multimodal Large Language Models Against Jailbreak Attacks"
- Presentation ID: rmxG6L2hzFQ
- Timestamp: 0.00-0.00s (Summary section)
- Slide: N/A
- File paths: `storage/transcription-ocr/evidence-lanes/yt-site-backlog-20260917-gemini/transcripts/rmxG6L2hzFQ.json`
- Type: [LOCAL]

**Verbatim Quote:**
> "SafeMLLM is the first adversarial training framework for multimodal large language models. Through our efficient COE attack strategy and iterative adversarial training, it effectively defends against diverse cross-modal white-box jailbreak attacks while maintaining the model's normal functionality."

**Source Details:**
- Presentation: "Dynamic Token Reweighting for Robust Vision-Language Models"
- Presentation ID: r6-asr-fallback
- Timestamp: 0.00-0.00s (Intro)
- Slide: N/A
- File paths: `storage/transcription-ocr/evidence-lanes/r6-asr-fallback/transcripts/jaHN7XvATr8.txt`
- Type: [LOCAL]

**Verbatim Quote:**
> "Our work is built on the idea of stereo features with last token activations for large language models. There are quite a few known steerable directions such as sentiment, truthfulness and refusal. Finding a direction from last token activations start by building contrastive prompt sets such as harmful text versus benign texts, and then we run the model and extract the last token activation of each set, and then we compute the average activations within each set."

## Tensions And Caveats

1.  **Utility vs. Safety Trade-off:** Defenses like SafeMLLM and DTR aim to preserve utility, but adversarial training often incurs computational overhead. DTR is noted for "minimal overhead," but other baselines like ShiftDC require "2× more average inference time."
2.  **Reactive vs. Proactive:** Most defenses are reactive (e.g., filtering, post-hoc steering). Agentic systems require proactive defenses at the planning stage (as noted in AgentSafe), but current benchmarks often fail to capture the complexity of embodied environments.
3.  **Generalization of Defenses:** Existing defenses designed for text-only LLMs are "unsuitable for countering these multimodal threats, as they are easily bypassed, modality-dependent, or generalize poorly" (ARGUS).
4.  **3D Security Maturity:** The SPAR-3D workshop suggests that 3D security is still in its early stages ("opport..."), with no mature, standardized defense frameworks comparable to text-based safety filters.
5.  **Agentic Complexity:** Jailbreaks in agentic systems can sometimes degrade instruction clarity, inadvertently reducing execution success even if safety filters are bypassed (AgentSafe). This creates a complex threat landscape where "confusion" can be a side effect of attack.

## Slide Implications

*   **Slide 1: The Expanding Threat Surface**
*   **Visual:** Map of attack vectors: Text/Image (Static) -> Video (Temporal) -> 3D (Geometric) -> Agents (Indirect/Contextual).
*   **Key Point:** "Video-driven jailbreaks are significantly more effective than image-based counterparts" (SPTV).
*   **Source:** [EVIDENCE #3], [EVIDENCE #9]

*   **Slide 2: 3D & Geometric Vulnerabilities**
*   **Visual:** Diagram of 3D Gaussian Splatting attack (Poison Splat) and Point Cloud resampling.
*   **Key Point:** "Poison Splat" and isotropic resampling compromise 3D integrity. SPAR-3D workshop highlights nascent defense landscape.
*   **Source:** [EVIDENCE #10], [EVIDENCE #16], [EVIDENCE #18]

*   **Slide 3: Agentic Systems & Indirect Injection**
*   **Visual:** Flowchart of MASLE attack via web comments/replies hijacking an agent's planning stage.
*   **Key Point:** "MASLE is more successful than prior work... fully automated and adaptive." Planning stage is the critical failure point.
*   **Source:** [EVIDENCE #23], [EVIDENCE #21]

*   **Slide 4: Emerging Defenses**
*   **Visual:** Comparison of Defense Mechanisms: SafeMLLM (Adversarial Training), ARGUS (Steering), DTR (Token Reweighting).
*   **Key Point:** "SafeMLLM is the first adversarial training framework... maintaining normal functionality." DTR offers "minimal overhead."
*   **Source:** [EVIDENCE #13], [EVIDENCE #14], [EVIDENCE #17]

*   **Slide 5: Strategic Recommendations**
*   **Key Point 1:** Integrate safety into model architecture (activation steering) rather than post-hoc filtering.
*   **Key Point 2:** Develop temporal safety filters for video inputs.
*   **Key Point 3:** Prioritize 3D security research (SPAR-3D).
*   **Key Point 4:** Implement proactive defenses at the agentic planning stage.
