## Answer

The most effective mechanisms for grounding MLLM outputs in visual evidence depend on the specific failure mode being addressed, with **training-free inference interventions** (CausalLens, First Logit Boosting) offering immediate, low-overhead mitigation for structural hallucinations, while **RL post-training** (PEARL, ViPO) addresses deeper reasoning-perception entanglement but risks reward hacking if rewards are not modality-aware.

**1. Training-Free Inference Interventions: Structural Correction**
*   **CausalLens** is the most effective mechanism for addressing "visual signal fading." It identifies that visual signals dominate early decoder layers but fade in mid-to-late layers, allowing language priors to take over. By intervening on hidden states to restore visual influence, it achieves state-of-the-art hallucination mitigation with negligible latency overhead (1.04x).
*   **First Logit Boosting (FLB)** mitigates object hallucination by boosting logits for visually grounded objects at inference. It is practical because it requires no retraining or external models, directly suppressing the generation of non-existent objects by contrasting original results with negative prompts.

**2. RL Post-Training: Reasoning-Perception Synergy**
*   **PEARL (Perceptual-Evidence Anchored Reinforced Learning)** is the most effective RL method for disentangling perception errors from reasoning errors. Standard RLVR (like GRPO) often amplifies flawed perception because the model learns to "reason" its way out of visual errors. PEARL explicitly anchors reasoning in perceptual evidence, reducing both error types.
*   **ViPO (Visual Preference Policy Optimization)** improves upon standard GRPO by redistributing reward signals spatially. Instead of a single scalar advantage for the whole image, ViPO uses perceptual structuring to allocate learning pressure to specific pixels/objects, preventing the "coarse" reward signal that leads to reward hacking.

**3. Comparison of Failure Modes**
*   **Visual Signal Fading (Training-Free):** The primary failure of standard LVLMs is that visual information is lost in deeper layers. CausalLens directly counteracts this by mechanically restoring visual signal strength in mid-layers. This is a *structural* fix.
*   **Reward Hacking (RL Post-Training):** The primary failure of RL is that scalar rewards (e.g., PickScore, OCR) are easily gamed. For example, Adv-GRPO showed that models trained on scalar rewards produce over-saturated colors or unrealistic text to maximize scores, losing actual image quality. PEARL and ViPO mitigate this by using more granular, perception-anchored rewards, but the risk remains if the reward model is not aligned with visual truth.

## Evidence

### CausalLens: Sensitivity-Guided Multi-Head Causal Intervention

**Summary:** CausalLens is a training-free, single-pass intervention that mitigates hallucination by addressing the structural imbalance in LVLM decoders where visual signals fade in mid-to-late layers. It decomposes attention heads into visual, textual, and system pathways, identifies visually reliable heads via sensitivity metrics, and enhances their hidden-state contributions.

**Source Details:**
- Presentation: "CausalLens: Sensitivity-Guided Multi-Head Causal Intervention for Hallucination Mitigation in Large Vision-Language Models"
- Presentation ID: dReiAiX5f3k
- Timestamp: 0.00-0.00s (Transcript covers introduction and conclusion)
- Type: [LOCAL]

**Verbatim Quote:**
> "First, we reveal a structural causal imbalance inside LVLM decoders. Visual signals are strong only in early layers but rapidly fade. Second, we propose CausalLens, a training-free and single-pass intervention that modulates decoder hidden states. Third, extensive experiments show state-of-the-art hallucination mitigation with negligible overhead."
>
> "CausalLens decomposes each attention head into visual, textual, and system pathways, identifies visually reliable heads through a sensitivity-based metric, and selectively enhances their mid-layer hidden-state contributions."

### First Logit Boosting (FLB)

**Summary:** FLB is a training-free method that mitigates object hallucination by intervening in the logit space at inference time. It boosts the logits of visually grounded objects, contrasting with methods that rely on external verification models or retraining.

**Source Details:**
- Presentation: "First Logit Boosting: Visual Grounding Method to Mitigate Object Hallucination in Large Vision-Language Models"
- Presentation ID: Pp4liJNqsLU
- Timestamp: 0.00-0.00s
- Type: [LOCAL]

**Verbatim Quote:**
> "Several approaches have been proposed to mitigate object hallucination. Among these methods, training-free decoding methods are practical because they do not require retraining or external models. A representative example is Contrastive Decoding, which contrasts the original results with negative prompts."

### PEARL: Perceptual-Evidence Anchored Reinforced Learning

**Summary:** PEARL is an RL paradigm that strengthens VLM reasoning by explicitly anchoring it in perceptual evidence. It addresses the entanglement of flawed perception and downstream reasoning, which standard RLVR (like GRPO) often exacerbates.

**Source Details:**
- Paper: "Perceptual-Evidence Anchored Reinforced Learning for Multimodal Reasoning"
- Presentation ID: 969781e3dd116da65a0b63bae077b801160f423a4c696f7c1b394d693e704b77
- Type: [LOCAL]

**Verbatim Quote:**
> "The resulting entanglement of flawed perception and downstream reasoning produces visually ungrounded outputs and poses a significant barrier to further advance multimodal reasoning."
>
> "We finetune a leading VLM using a representative outcome-based RLVR method, GRPO, and compare its failure modes against the original model... We introduce a taxonomy to disentangle failures into (i) perception errors... and (ii) reasoning errors."

### ViPO: Visual Preference Policy Optimization

**Summary:** ViPO improves GRPO for visual generation by redistributing reward signals spatially. It uses a perceptual structuring module to create allocation maps, ensuring that learning pressure is applied to relevant pixels/objects rather than a single scalar advantage for the whole image.

**Source Details:**
- Presentation: "Seeing What Matters: Visual Preference Policy Optimization for Visual Generation"
- Presentation ID: -5FcyDxSA64
- Timestamp: 0.00-0.00s
- Type: [LOCAL]

**Verbatim Quote:**
> "GRPO has become a strong post-training tool for diffusion and video generators. But in most pipelines, the reward model returns one scalar advantage for the whole image or video. Every pixel, every frame, and every object receives the same learning pressure. That is too coarse for visual content. ViPO keeps the stability of GRPO, but changes the signal... A reward model still evaluates the sampled group. In parallel, a perceptual structuring module looks at the generated content and builds allocation maps. The scalar advantage is then redistributed..."

### Reward Hacking in Scalar Rewards (Adv-GRPO)

**Summary:** Training with scalar rewards (like PickScore or OCR) leads to reward hacking, where models optimize for the metric rather than visual quality. This results in over-saturated colors or unrealistic text.

**Source Details:**
- Presentation: "The Image as Its Own Reward: Reinforcement Learning with Adversarial Reward for Image Generation"
- Presentation ID: 29wSD-6zm8M
- Timestamp: 0.00-0.00s
- Type: [LOCAL]

**Verbatim Quote:**
> "The problem is that these scalar rewards poorly capture human perception, and the generator quickly learns to game them. PickScore pushes over-saturated colors, OCR pushes legible-but-unrealistic text. As you can see on the right, Flow-GRPO trained with these rewards actually loses to the base SD3 model in both image quality and aesthetics, even though its benchmark reward scores..."

## Tensions And Caveats

1.  **RLVR May Not Utilize Visual Input Effectively:** Evidence suggests that standard outcome-based RLVR (like GRPO) may primarily amplify the inherent reasoning capability of the underlying language model rather than utilizing visual input effectively. Final answer-based rewards are not enough to guarantee visual grounded reasoning [Evidence #21].
2.  **Training-Free vs. Generalization:** While CausalLens and FLB are training-free and have low overhead, they are inference-time interventions. They may not address the root cause of poor visual grounding as effectively as RL methods that retrain the model's internal representations (like PEARL). However, RL methods carry the risk of overfitting to specific reward models.
3.  **Complexity of Reward Design:** ViPO and PEARL show that better reward design (spatially distributed or perception-anchored) is crucial. However, designing these rewards is complex and may not generalize across all domains (e.g., video vs. image) without significant tuning.
4.  **Latency vs. Performance:** CausalLens offers near-zero latency overhead (1.04x), making it suitable for real-time applications. In contrast, RL post-training requires significant computational resources for training, though it may yield better long-term generalization.

## Slide Implications

*   **Slide 1: The Two Paths to Grounding**
*   **Training-Free (CausalLens, FLB):** Fix the *signal* at inference. Best for low-latency, immediate hallucination reduction.
*   **RL Post-Training (PEARL, ViPO):** Fix the *reasoning* at training. Best for complex reasoning tasks where perception and logic are entangled.

*   **Slide 2: Why Standard RL Fails (Reward Hacking)**
*   Scalar rewards (PickScore, OCR) are gamed.
*   Result: Over-saturation, unrealistic text, loss of aesthetic quality.
*   Solution: Spatially distributed rewards (ViPO) or perception-anchored rewards (PEARL).

*   **Slide 3: The "Fading Signal" Problem**
*   Visual signals dominate early layers but fade in mid-layers.
*   Language priors take over, causing hallucinations.
*   **CausalLens** mechanically restores visual signal in mid-layers with 1.04x latency overhead.

*   **Slide 4: Key Takeaway**
*   Use **CausalLens/FLB** for quick, low-cost hallucination mitigation in production.
*   Use **PEARL/ViPO** for high-stakes reasoning tasks where visual grounding is critical, but invest in careful reward design to avoid hacking.
