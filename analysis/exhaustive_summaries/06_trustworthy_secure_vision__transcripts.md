# Trust, Safety, Security, Provenance, and Adversarial Robustness - transcripts

## Summary

The research landscape in trustworthy and secure vision is undergoing a massive paradigm shift from reactive forensics to proactive defense, driven by the expanding attack surfaces of generative AI, 3D representations, and agentic systems. Traditional deepfake detection is being outpaced by sophisticated generative models and 'agentic fraud,' prompting a pivot toward cryptographic provenance (C2PA), robust latent watermarking (e.g., WaterFlow, Rel-Zero), and proactive adversarial perturbations (e.g., AntiFake, Anti-I2V) that protect data agency before upload. Simultaneously, novel vulnerabilities are being exposed in emerging modalities, including computation-cost attacks on 3D Gaussian Splatting ('Poison Splat'), spatially consistent 3D adversarial objects blinding autonomous vehicles (SABER), and temporal video dynamics bypassing text-based safety filters. To build inherently resilient systems, the community is advancing mechanistic interpretability (Sparse Autoencoders, B-cos networks) over noisy post-hoc heatmaps, utilizing causal inference to decouple spurious correlations in high-stakes medical AI, and formalizing machine unlearning via neural collapse to surgically erase concepts without catastrophic forgetting. Ultimately, securing visual intelligence now requires a holistic integration of cryptographic tracking, geometric subspace debiasing, and human-behavioral awareness to combat the complex realities of multimodal misinformation.

## Narrative

As multimodal foundation models and generative AI blur the line between authentic and synthetic media, the computer vision community is aggressively pivoting from reactive patching to proactive, structural security. The traditional cat-and-mouse game of deepfake detection is failing in production environments due to severe domain mismatch and the rise of 'agentic fraud'—orchestrated AI agents that iteratively probe verification systems. In response, a new paradigm of 'Data Agency' has emerged. Researchers are armoring source data with adversarial perturbations before release, effectively neutralizing unauthorized voice cloning, 3D reconstruction, and image-to-video animation. Concurrently, media provenance is being fortified through cryptographic standards like C2PA and diffusion-native watermarks designed to survive complex generative resampling.

However, the threat landscape is expanding rapidly into 3D and temporal domains. Autonomous driving systems are being blinded by spatially consistent 3D adversarial meshes, while 3D Gaussian Splatting models face resource-exhaustion attacks ('Poison Splat') and view-specific camouflage. Furthermore, text-based safety guardrails in Vision-Language Models (VLMs) are easily bypassed by temporal video jailbreaks and structural semantic manipulations. To counter these deep-seated vulnerabilities, the field is embracing intrinsic model alignment. Machine unlearning techniques now leverage neural collapse to surgically excise malicious or copyrighted concepts from open-weight models. Meanwhile, the push for Explainable AI (XAI) is abandoning noisy post-hoc heatmaps in favor of mechanistic interpretability and inherently interpretable architectures, exposing critical blind spots like the 'invisible gorilla effect' in out-of-distribution detection. Ultimately, securing the next generation of AI requires intertwining robust cryptographic provenance, mathematically grounded unlearning, and a deep understanding of human cognitive biases in the face of digital deception.

## Key Points

- Proactive Data Agency: Defenses are shifting from passive detection to proactive protection, empowering users to inject imperceptible adversarial perturbations (Anti-I2V, AntiFake) to prevent unauthorized image-to-video generation and voice cloning.
- Expansion of Threat Vectors: Adversarial attacks now target 3D representations (Poison Splat DoS attacks, SABER physical objects), temporal video dynamics (SPTV jailbreaks), and agentic AI systems (MASLE indirect prompt injections).
- Evolution of Provenance: The fragility of traditional watermarks against diffusion-based regeneration attacks is driving the adoption of cryptographic metadata (C2PA) and robust, temporally-aware watermarking (WaterFlow, Speedmark).
- Machine Unlearning Maturation: Concept erasure is moving beyond naive fine-tuning to mathematically guaranteed subspace projections and neural collapse (POUR, CAC), allowing precise removal of copyrighted or unsafe data without degrading model utility.
- Inherently Interpretable AI: Dissatisfaction with unfaithful post-hoc heatmaps is accelerating the adoption of inherently interpretable architectures (B-cos, ProtoNets) and mechanistic interpretability (Sparse Autoencoders) to decode VLM reasoning.
- Causal Debiasing and Spurious Features: Medical and safety-critical AI systems are leveraging structural causal models (e.g., the DARK framework) to ignore non-pathological confounders (like surgical implants or hospital tags) and rely on true anatomical evidence.
- Human-Centric Misinformation Mitigation: Behavioral studies reveal that traditional warning labels can paradoxically amplify the sharing of misinformation, necessitating multi-agent, evidence-grounded reasoning systems (RW-POST) and predictive behavioral modeling (T-Lens).

## Tensions Or Contrasts

- Reactive Detection vs. Proactive Provenance: The community is shifting away from building deepfake detectors (which struggle with open-set generalization) toward embedding cryptographic provenance (C2PA) and adversarial noise directly into media.
- The Watermarking Triangle: Increasing a watermark's payload capacity or robustness against generative regeneration inherently degrades its imperceptibility and the original image quality.
- Post-Hoc Explainability vs. Inherently Interpretable Models: Standard heatmaps are increasingly criticized as unfaithful and noisy, driving a preference for models that are interpretable by design (e.g., B-cos networks) despite potential trade-offs in raw accuracy.
- Utility vs. Forgetting in Machine Unlearning: There is an inherent tension between completely erasing a concept (e.g., copyrighted material) and preserving the model's general utility and semantic structure.
- The Misinformation Warning Paradox: While technologists focus on better detection algorithms, behavioral studies show that flagging content as 'fake' can sometimes increase its virality and sharing propensity among certain demographics.

## Open Questions

- How can proactive data protection mechanisms (like adversarial perturbations) be made robust against adaptive attackers who use advanced signal transformations to purify the data?
- How can mechanistic interpretability techniques, such as Sparse Autoencoders, be effectively scaled to modern VLMs that utilize dynamic resolution and complex token pooling?
- Can we develop robust defenses against physical-world 3D adversarial attacks (like SABER) that do not rely on computationally prohibitive adversarial training?
- How can watermarking and provenance tracking be standardized and enforced across disparate, open-source generative platforms without stifling innovation?
- How can we guarantee certified machine unlearning against adversarial fine-tuning or recovery attacks in open-weight models?

## Analysis Feed

### What To Emphasize

- The transition from passive deepfake detection to proactive defense mechanisms (Data Agency, adversarial perturbations).
- The expansion of adversarial threat models to include agentic systems (prompt injection), 3D generative models (Gaussian Splatting), and temporal video generation.
- The maturation of Explainable AI (XAI) via mechanistic interpretability and the formalization of machine unlearning via geometric subspace manipulation.
- The necessity of causal inference and structural pruning for debiasing models without requiring full retraining.

### Representative Examples

- Poison Splat and SABER as prime examples of emerging 3D vulnerabilities.
- MASLE and Saga demonstrating the attack and defense of agentic AI systems via indirect prompt injections.
- Anti-I2V and AntiFake as pioneers in proactive adversarial data protection.
- WaterFlow and C2PA representing the future of robust media provenance.
- POUR and B-cos networks highlighting the shift toward mathematically grounded unlearning and inherent interpretability.

### Risks Or Caveats

- Safety filters are easily bypassed by cross-modal or temporal attacks (e.g., video-driven jailbreaks) that appear benign in static text or single frames.
- Relying on synthetic data for debiasing or training can introduce 'diversity washing', hallucination risks, or new backdoor vulnerabilities.
- Automated fact-checking systems risk introducing their own biases or hallucinating evidence if not properly calibrated.
- Privacy-preserving transformations (like LDP Slicing) must ensure they do not inadvertently destroy critical semantic information needed for safety-critical downstream tasks.

## Notable Evidence

- 3D Gaussian Splatting systems are vulnerable to computation cost attacks ('Poison Splat') that exploit adaptive density control to cause Denial of Service. (`event_media_caption:0ZLe7QAvfUM:segment:00001, event_media_caption:0ZLe7QAvfUM:segment:00002`)
- Deepfake detectors trained on academic datasets experience a massive performance drop (from 90% to 60% ROC) when deployed in production identity verification due to domain mismatch. (`event_media_caption:3iXaK9G88M8:segment:00050, event_media_caption:3iXaK9G88M8:segment:00051`)
- Proactive adversarial perturbations can prevent malicious image-to-video generation. (`event_media_caption:r6-asr-fallback:mMMOEmoXV1A:segment:00000, event_media_caption:r6-asr-fallback:mMMOEmoXV1A:segment:00001`)
- Autonomous driving BEV detectors can be blinded by non-invasive, spatially consistent 3D adversarial objects placed in the environment. (`event_media_caption:r6-asr-fallback:s5lAEXq0oqI:segment:00000, event_media_caption:r6-asr-fallback:s5lAEXq0oqI:segment:00001`)
- Warning labels on misinformation can paradoxically amplify sharing behavior among certain users. (`event_media_caption:r7-caption-recovery:DFr8UZkH29A:segment:00003, event_media_caption:r7-caption-recovery:DFr8UZkH29A:segment:00007`)
- Out-of-distribution detection performance paradoxically improves when artifacts are visually similar to the model's region of interest, a phenomenon termed the 'invisible gorilla effect'. (`event_media_caption:yt-organizer-channels-20260917-caption:DkVL_twut9M:segment:00001, event_media_caption:yt-organizer-channels-20260917-caption:DkVL_twut9M:segment:00005`)
- Machine unlearning can be achieved optimally at the representation level without full retraining by leveraging neural collapse or subspace projection. (`event_media_caption:yt-site-backlog-20260917-gemini:LqOY_VUAn5g:segment:00000, event_media_caption:yt-site-backlog-20260917-gemini:F14NlGe4pNg:segment:00000, event_media_caption:yt-site-backlog-20260917-gemini:bg3qGpDYDMA:segment:00000`)
