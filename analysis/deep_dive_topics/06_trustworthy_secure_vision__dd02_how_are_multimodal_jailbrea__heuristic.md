## Answer

Based on the provided local evidence, the expansion of multimodal jailbreak threats into video, 3D, and agentic systems is **partially supported** by specific evidence regarding **Agentic Systems** and **Multimodal Indirect Prompt Injection (IPI)**, but **not supported** by evidence regarding **3D Gaussian Splatting** or **Video-Driven Jailbreaks**.

**1. Agentic Systems & Indirect Prompt Injection (Supported)**
The threat surface has expanded significantly into agentic systems via **Indirect Prompt Injection (IPI)**. Adversaries embed malicious instructions in external multimodal sources (web content, reviews) that agents process during task execution. This allows attackers to hijack agent behavior for confidentiality breaches (credential exfiltration), integrity attacks (unauthorized actions like booking assets), and availability attacks.

**2. Multimodal IPI Defenses (Supported)**
Existing defenses designed for text-only LLMs are insufficient for these multimodal threats. The **ARGUS** framework is introduced to defend against multimodal IPI by steering instruction-following behavior, addressing the limitation that current defenses are easily bypassed, modality-dependent, or generalize poorly.

**3. 3D and Video Threats (Not Supported in Local Evidence)**
The provided local corpus **does not contain** evidence for "Poison Splat DoS on 3D Gaussian Splatting," "SABER physical adversarial objects," or "video-driven jailbreaks." The local evidence focuses heavily on **Test-Time Adaptation (TTA)** for robustness against distribution shifts, which is a related but distinct concept from adversarial jailbreaking.

**4. Defense Pace**
Defenses are currently lagging. The ARGUS presentation explicitly states that existing methods "struggle to mitigate these more complex multimodal threats" and are "easy to bypass." The workshop talk by Alina Oprea highlights the severity of consequences in agentic systems, implying a critical gap in current safety mechanisms.

## Evidence

### Agentic Indirect Prompt Injection (IPI)

**Summary:** Adversaries embed malicious instructions in external multimodal sources (e.g., web reviews) that AI agents process, hijacking their behavior to perform unauthorized actions, exfiltrate data, or delete accounts.

**Source Details:**
- Presentation: "Attacks Against AI Systems and How to Make Them More Trustworthy"
- Presentation ID: 5BlpfZ1MVBE (Workshop: Synthetic & Adversarial ForEnsics)
- Timestamp: 1418.72-1537.99s
- Type: [LOCAL]

**Verbatim Quote:**
> "in indirect prompt injection an adversary embeds malicious instructions in web cont. say in some um uh review right this is an example where we have a hotel review and in red you will see some text that includes some malicious instruction right so anybody can enter a review on this hotel website right so it's very easy for the attacker to actually embed this malicious instructions uh now what happens is that the web agent uh visits these websites right and then it encounters this mic malicious instructions while it executes some user task. The LLM processes this malicious instruction and then it can be hijacked into performing this action."

**Source Details:**
- Presentation: "Trustworthy AI: Attacks from Predictive to Agentic Systems"
- Presentation ID: y5tjeBHt1W0 (SAFE Workshop @ CVPR 2026)
- Timestamp: 2139.44-2258.31s
- Type: [LOCAL]

**Verbatim Quote:**
> "mentioned to book a premium SUV for some other user, right? and the the the agent could do this task even but on the original user task was to maybe make a reservation for a hotel. Now the consequences of this uh indirect prompt injection attack could be um multi at multiple levels. We could have confidentiality attacks where um credentials can be exfiltrated or data can be leaked private user data. integrity attacks where the agent performs some unauthorized actions like buying some assets or making some reservation and availability deleting data or losing uh access to an account."

### ARGUS: Defense Against Multimodal IPI

**Summary:** ARGUS is a defense mechanism designed to counter multimodal Indirect Prompt Injection by steering instruction-following behavior, as existing text-only defenses fail against multimodal threats.

**Source Details:**
- Paper Title: "ARGUS: Defending Against Multimodal Indirect Prompt Injection via Steering Instruction-Following Behavior"
- Presentation ID: BX32anhECTc (Presentation: ARGUS: Defending Against Multimodal Indirect Prompt Injection via Steering Instruction Following Behavior)
- Timestamp: 0.00-0.00s (Start of presentation)
- Type: [LOCAL]

**Verbatim Quote:**
> "Multimodal I p i is a simple, yet devastating threat to systems integrated with mlms. By embedding malicious instructions into external multimodal sources, attackers can hijack the model's behavior. Causing it to deviate from user intent to serve harmful goals like phishing Currently, existing defense methods are primarily designed for text based injections and struggle to mitigate these more complex multi modal threats. Existing methods generally fall into three categories, all of which suffer from significant limitations. They are easy to bypass, highly dependent on specific modalities, and exhibit poor generaliza..."

**Source Details:**
- Paper Title: "ARGUS: Defending Against Multimodal Indirect Prompt Injection via Steering Instruction-Following Behavior"
- Source Path: storage/download-corpus/artifacts/paper_pdf/c4729996fd1ccf9dde1ad75a8eeea9b7667e0fa682e3bd08687548ee706f63cc.pdf
- Type: [LOCAL]

**Verbatim Quote:**
> "Multimodal Large Language Models (MLLMs) are increas- ingly vulnerable to multimodal Indirect Prompt Injection (IPI) attacks, which embed malicious instructions in im- ages, videos, or audio to hijack model behavior. Existing defenses, designed primarily for text-only LLMs, are un- suitable for countering these multimodal threats, as they are easily bypassed, modality-dependent, or generalize poorly."

### Test-Time Adaptation (TTA) as Related Robustness Context

**Summary:** While not direct "jailbreak" evidence, multiple papers address robustness against distribution shifts and open-set scenarios, which are foundational to understanding model vulnerability during inference.

**Source Details:**
- Paper Title: "Back to Source: Open-Set Continual Test-Time Adaptation via Domain Compensation"
- Presentation ID: 27OWdsvPWFM
- Timestamp: 0.00-0.00s
- Type: [LOCAL]

**Verbatim Quote:**
> "This paper studies a practical test-time problem. A deployed model must adapt to changing visual domains while also rejecting categories it has never seen before. In other words, we want adaptation, but we also want safety. Test-time adaptation starts from a source pre-trained model and updates it using unlabeled test data. But real deployment is harder than standard TTA. Domains arrive continuously, and the stream may contain both known and unknown categories."

**Source Details:**
- Paper Title: "COSTA: Collaborative Open-Set Test-Time Adaptation Through Robust Prototype Learning"
- Source Path: storage/papers/proceedings/cvf_findings/cvf_71020f0fae44cbbef550.pdf
- Type: [LOCAL]

**Verbatim Quote:**
> "In zero-shot TTA with vision–language models such as CLIP , however, most existing approaches operate under a closed-set assumption, rendering them vulnerable to out- of-distribution (OOD) samples that can distort the adapta- tion process and lead to biased model updates."

## Tensions And Caveats

1.  **Missing Modality Evidence:** The rationale explicitly mentions "Poison Splat DoS on 3D Gaussian Splatting," "SABER physical adversarial objects," and "video-driven jailbreaks." **None of these specific attacks are present in the local evidence.** The local corpus contains papers on TTA for 3D/Video (e.g., Kinetics video dataset references in DASP paper) but not adversarial attacks on them.
2.  **Conflation of TTA and Security:** The majority of the local evidence (Evidence #1, #2, #3, #4, #5, #6, #10, #11, #12, #13, #14, #15, #16, #17, #18, #19, #20, #21, #22, #23, #24, #28, #29, #30, #31, #32) focuses on **Test-Time Adaptation (TTA)** for robustness against distribution shifts. While TTA is a security-relevant topic (robustness), it is distinct from **jailbreaking** (prompt injection/adversarial manipulation). The report must distinguish between "robustness to shift" and "resistance to malicious injection."
3.  **Defense Maturity:** The evidence suggests defenses are immature. ARGUS is a new proposal, and the workshop talks highlight severe consequences (financial loss, data leakage) with no mention of standardized, deployed defenses for agentic IPI.

## Slide Implications

*   **Slide 1: The Expanding Threat Surface**
*   **Key Point:** Jailbreaks are moving beyond text to **Agentic Systems** via Indirect Prompt Injection (IPI).
*   **Evidence:** Alina Oprea’s workshop talk confirms agents can be hijacked via embedded malicious instructions in web content (e.g., hotel reviews) to perform unauthorized actions (booking, data exfiltration).
*   **Caveat:** Local evidence does **not** support claims about 3D Gaussian Splatting or physical adversarial objects (SABER).

*   **Slide 2: Multimodal Vulnerability**
*   **Key Point:** MLLMs are vulnerable to IPI via images, video, and audio.
*   **Evidence:** ARGUS paper abstract states MLLMs are "increasingly vulnerable to multimodal Indirect Prompt Injection (IPI) attacks."
*   **Defense Gap:** Existing text-only defenses are "easily bypassed, modality-dependent, or generalize poorly."

*   **Slide 3: Defense Status: Lagging**
*   **Key Point:** Defenses are reactive and fragmented.
*   **Evidence:** ARGUS proposes "steering instruction-following behavior" as a novel defense.
*   **Implication:** No unified standard for agentic safety exists yet; high risk of confidentiality and integrity breaches.

*   **Slide 4: Related Robustness Research (TTA)**
*   **Key Point:** Significant research is focused on Test-Time Adaptation (TTA) for distributional robustness, which is a prerequisite for safe deployment but not a direct jailbreak defense.
*   **Evidence:** Multiple CVPR 2026 papers (COSTA, Ramen, ARGUS context) address open-set TTA and robustness to OOD samples.
*   **Distinction:** TTA addresses *distribution shift*; Jailbreaks address *malicious intent*. Both are critical for "Trustworthy AI."
