## Answer

Training-free inference interventions (specifically **First Logit Boosting [FLB]**) and **Cross-Modal Attention Calibration** effectively ground MLLM outputs by counteracting **language-prior hallucination** and **visual signal fading** during autoregressive generation. These methods operate at test-time, avoiding the computational overhead of retraining. However, they suffer from **long-term decay**, where visual grounding influence diminishes as generation length increases due to Rotary Positional Embedding (RoPE) dynamics.

In contrast, **RL post-training** methods (**GRPO**, **DPO**, **ADPO**) align models with human preferences and improve reasoning but introduce distinct failure modes: **reward hacking** and **implicit over-optimization**. While RL improves alignment scores, it can degrade visual fidelity and text accuracy if the reward signal is imperfect. **GRPO** variants (e.g., **Neighbor GRPO**, **Pro-GRPO**) attempt to mitigate these issues by managing trajectory diversity and gradient clipping, but they remain vulnerable to optimizing for proxy rewards rather than true visual grounding.

**Key Tradeoff:**
*   **Inference Interventions (FLB/Calibration):** High precision in grounding, low computational cost, but brittle to long-context decay.
*   **RL Post-Training (GRPO/DPO):** Robust alignment and improved reasoning, but high risk of reward hacking and potential loss of visual fidelity if not carefully regularized.

## Evidence

### First Logit Boosting (FLB) & Visual Signal Fading

**Summary:** FLB is a training-free method that boosts the first logit to mitigate object hallucination. It addresses the "long-term decay" of visual grounding, where the model's reliance on visual tokens decreases as generation progresses, leading to language-prior hallucinations.

**Source Details:**
- Presentation: "First Logit Boosting: Visual Grounding Method to Mitigate Object Hallucination in Large Vision-Language Models"
- Presentation ID: Pp4liJNqsLU
- Timestamp: 0.00-0.00s
- Type: [LOCAL]

**Verbatim Quote:**
> "Long-term decay. Previous research [8, 23] and our own observations consistently show that as generation progresses, the influence of language priors strengthens while visual grounding gradually decays. This phenomenon originates from the Rotary Positional Embedding (RoPE) [26] used in most LVLMs, where image tokens are placed at the beginning of the sequence."

**Source Details:**
- Paper Title: "First Logit Boosting: Visual Grounding Method to Mitigate Object Hallucination in Large Vision-Language Models"
- Paper ID: 506b91f3c4b97abc93ec0315a5ffa45156755e693874279485a0979811a2d475
- Type: [LOCAL]

**Verbatim Quote:**
> "Training-free methods such as Contrastive Decoding (C...) efficient than retraining- or ground-based methods, they still suffer from two fundamental limitations: (1) the long-term decay of visual grounding and (2) inference inefficiency due to dual forward passes."

### Cross-Modal Attention Calibration

**Summary:** This method uses inference-time interventions to calibrate attention between modalities, reducing hallucinations in complex tasks without retraining.

**Source Details:**
- Paper Title: "Cross-Modal Attention Calibration for LVLM Hallucination Mitigation"
- Paper ID: 8f78a1a37e4ee571359f34154c60dfff09bf82e122ad5f5036d87dbcfc159123
- Type: [LOCAL]

**Verbatim Quote:**
> "To address this issue, some approaches have introduced inference-time interventions,... Large vision-language models (LVLMs) have shown remarkable capabilities in visual-language understanding. Despite their success, LVLMs still suffer from generating hallucinations in complex generation tasks, leading to inconsistencies between visual inputs and generated content."

### RL Post-Training: GRPO, DPO, and Reward Hacking

**Summary:** RL methods like GRPO and DPO are used to align generative models with human preferences. However, they are prone to "reward hacking," where models optimize for imperfect reward proxies (e.g., aesthetic scores) at the expense of true quality or visual fidelity.

**Source Details:**
- Paper Title: "Understanding Reward Hacking in Text-to-Image Reinforcement Learning"
- Paper ID: cvf_5c2b12723eba2faed109
- Type: [LOCAL]

**Verbatim Quote:**
> "However, existing rewards are often imperfect proxies for true human judgment, making models prone to reward hacking and producing unrealistic or low-quality images that nevertheless achieve high reward scores."

**Source Details:**
- Paper Title: "GDRO: Group-level Reward Post-training Suitable for Diffusion Models"
- Paper ID: abd6cbc6b0b359b702a68140cf4e9d39f5451de4168a5ca0775ecab50de7592c
- Type: [LOCAL]

**Verbatim Quote:**
> "This shows that Flow-GRPO has already suffered from alignment and quality degradation, indicating that reward hacking truly occurs for Flow-GRPO."

**Source Details:**
- Paper Title: "ADPO: Unified Generation and Self-Verification for Vision-Language Models via Advantage Decoupled Preference Optimization"
- Paper ID: 724c8c1ff734d0d88b7cd618e333a86b6d872fe4fa9ec665e8f10170c7d42f44
- Type: [LOCAL]

**Verbatim Quote:**
> "ADPO’s unified generation–verification training strengthens sample selection and scales effectively with N, yielding higher in-domain accuracy and consistent OOD gains. Visual Grounding. On ReasonSeg (Tab. 12), ADPO is competitive at pass@1, with overall cIoU 59.1 (vs. 59.5 for GRPO and 57.2 for the base)..."

### GRPO Mechanisms and Over-Optimization

**Summary:** GRPO variants like Neighbor GRPO and GRPO-Guard address issues in flow matching models, such as deterministic sampling constraints and gradient imbalance, which can lead to over-optimization.

**Source Details:**
- Paper Title: "Neighbor GRPO: Contrastive ODE Policy Optimization Aligns Flow Models"
- Paper ID: d1db1ff38c82b4cbfbebe741a738e7d950b93c4073b3f0901525654aead13e22
- Type: [LOCAL]

**Verbatim Quote:**
> "However, applying it to modern flow matching models is challenging because of its deterministic sampling paradigm. Current methods address this issue by converting Ordinary Differential Equations (ODEs) to Stochastic Differential Equations (SDEs), which introduce stochasticity. However, this SDE-based GRPO suffers from issues of inefficient credit assignment..."

**Source Details:**
- Paper Title: "GRPO-Guard: Mitigating Implicit Over-Optimization in Flow Matching via Regulated Clipping"
- Paper ID: ae78f283a0565d7c224e89a16684b8266e6a9240a93b2f330c3acf33968bcbfc
- Type: [LOCAL]

**Verbatim Quote:**
> "In FlowGRPO, gradient magnitudes vary by roughly 20× across timesteps, reflecting the large differences in gradient scale. GRPO-Guard substantially reduces this imbalance, limiting the variation to about 2.5× and preventing over-optimization under any single noise condition."

## Tensions And Caveats

1.  **Visual Signal Fading vs. Reward Hacking:** Inference interventions (FLB) directly combat the *mechanism* of visual signal fading (RoPE decay) but do not fix the underlying model's tendency to rely on language priors. RL methods (GRPO/DPO) attempt to *learn* to avoid hallucinations via rewards, but if the reward model is flawed, the model may "hack" the reward (e.g., generating aesthetically pleasing but factually incorrect images) rather than truly grounding in visual evidence.
2.  **Computational Cost vs. Grounding Precision:** Training-free methods (FLB, Attention Calibration) are computationally efficient at inference but may lack the robustness of RL-trained models on complex, open-ended queries. RL methods require significant training resources and careful reward design to avoid degradation in visual fidelity.
3.  **Generalization:** ADPO shows that RL can improve OOD (Out-of-Distribution) generalization, but FLB's effectiveness is tied to the specific architecture (RoPE) and may not generalize to all LVLMs. The local evidence does not provide direct comparative benchmarks between FLB and GRPO on the *same* visual grounding tasks, making a direct performance claim difficult.

## Slide Implications

*   **Slide 1: The Hallucination Problem:** Visual signal fading (RoPE decay) drives language-prior hallucinations. Inference interventions (FLB) target this directly.
*   **Slide 2: Inference Interventions:** FLB and Attention Calibration offer training-free grounding. *Caveat:* Long-term decay persists; dual forward passes can be inefficient.
*   **Slide 3: RL Post-Training (GRPO/DPO):** Aligns models with human preference. *Risk:* Reward hacking (optimizing proxy rewards) and over-optimization (gradient imbalance).
*   **Slide 4: Mitigating RL Risks:** Neighbor GRPO and GRPO-Guard address flow-matching specific issues (determinism, gradient scale). ADPO shows promise in unified generation-verification.
*   **Slide 5: Strategic Choice:** Use inference interventions for low-latency, high-precision grounding where context is short. Use RL post-training for robust, generalizable alignment, but monitor for reward hacking and visual fidelity loss.
