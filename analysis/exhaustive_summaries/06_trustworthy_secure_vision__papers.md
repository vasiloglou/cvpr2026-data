# Trust, Safety, Security, Provenance, and Adversarial Robustness - papers

## Summary

The CVPR 2026 corpus on Trust, Safety, Security, Provenance, and Adversarial Robustness highlights a critical shift towards securing multimodal large language models (MLLMs) and generative AI against sophisticated threats. Researchers are heavily focused on adversarial robustness, proposing novel jailbreak attacks (e.g., visual, typographic, and video-driven) and corresponding defenses like activation steering, test-time adaptation, and robust fine-tuning. Deepfake detection and digital provenance have advanced significantly, with a strong emphasis on explainable forensics, robust watermarking (including 3D Gaussian Splatting and diffusion-native methods), and cross-generator generalization. Machine unlearning and concept erasure have emerged as vital tools for removing copyrighted or harmful content from generative models, though new vulnerabilities like concept revival attacks underscore the need for verifiable unlearning. Additionally, the community is actively addressing VLM hallucinations through attention analysis and counterfactual reasoning, while simultaneously tackling demographic biases, fairness, and privacy preservation in both general and safety-critical domains.

## Narrative

The rapid proliferation of generative AI and Multimodal Large Language Models (MLLMs) has fundamentally altered the landscape of computer vision, bringing unprecedented capabilities alongside profound security, safety, and ethical challenges. A major focal point in the CVPR 2026 literature is the adversarial vulnerability of MLLMs. Attackers can exploit the visual modality through typographic prompt injections, video-driven jailbreaks, and semantic slot filling to bypass safety alignments. In response, the community is developing dynamic defenses, such as test-time adversarial correction, activation steering in the null-space, and robust fine-tuning, to neutralize these threats without degrading benign utility.

Concurrently, the threat of hyper-realistic synthetic media has catalyzed advancements in deepfake detection and digital provenance. Moving beyond binary classification, modern forensic frameworks emphasize explainability, utilizing MLLMs to provide grounded, human-understandable reasoning for their verdicts. To proactively protect intellectual property and trace media origins, researchers are innovating robust watermarking techniques that survive severe degradations, extending these protections to novel representations like 3D Gaussian Splatting and autoregressive image generators.

As regulatory and ethical pressures mount, machine unlearning and concept erasure have become critical for removing copyrighted, biased, or harmful content from trained models. However, the discovery of 'concept revival' attacks reveals that erased knowledge often lingers in the weights, prompting the development of more rigorous, geometrically constrained unlearning methods. Similarly, mitigating VLM hallucinations has seen significant progress through mechanistic interpretability—using tools like logit-lenses and attention imbalance rectification to correct faulty reasoning at inference time. Finally, ensuring fairness and privacy remains paramount. New debiasing frameworks target intersectional biases in latent spaces, while privacy-preserving techniques, such as federated unlearning and context-aware image anonymization, strive to protect user data in an increasingly interconnected digital ecosystem.

## Key Points

- VLMs and MLLMs face severe vulnerabilities from visual, typographic, and video-driven jailbreak attacks; defenses increasingly rely on test-time adaptation, activation steering, and robust fine-tuning.
- Deepfake detection methods are shifting towards explainable, multi-modal, and generator-agnostic frameworks, supported by robust watermarking techniques for diffusion models and 3D Gaussian Splatting.
- Techniques for selectively forgetting sensitive, copyrighted, or harmful data in generative models are advancing, alongside benchmarks evaluating the risk of adversarial concept revival.
- Researchers are leveraging logit-lens analysis, attention rectification, and counterfactual decoding to detect and suppress object hallucinations in VLMs without retraining.
- Post-hoc debiasing, sparse embedding modulation, and fairness-aware fine-tuning are being developed to mitigate demographic and intersectional biases in VLMs.
- Innovations in federated learning, visual anonymization (e.g., gaze-preserving eye masking), and differential privacy aim to protect sensitive biometric and personal data.
- The faithfulness and stability of feature attribution and concept bottleneck models are being rigorously benchmarked to ensure transparent and trustworthy decision-making.

## Tensions Or Contrasts

- Unlearning vs. Concept Revival: While concept erasure methods aim to remove harmful or copyrighted data, adversarial attacks demonstrate that these concepts are often merely obscured and can be revived, highlighting a tension between apparent forgetting and true parameter-space erasure.
- Robustness vs. Clean Accuracy: Adversarial training and robust fine-tuning often degrade a model's performance on clean, benign inputs, creating a persistent trade-off that researchers are trying to balance via test-time adaptation and geometry-aware optimization.
- Watermarking vs. Visual Paraphrasing: Invisible watermarks designed for provenance are highly vulnerable to semantic-preserving viewpoint transformations and visual paraphrasing attacks, sparking an arms race between watermark robustness and removal techniques.
- Explainability vs. Faithfulness: Many visually compelling explainability methods (like standard CAMs) are shown to be unfaithful to the model's actual decision-making process, necessitating new metrics and benchmarks to evaluate true attribution faithfulness.

## Open Questions

- How can machine unlearning be mathematically guaranteed to prevent adversarial concept revival without degrading the generative capabilities of foundation models?
- Can we develop universal, modality-agnostic defenses against jailbreak attacks that do not rely on computationally expensive adversarial training or heuristic safety filters?
- How can digital watermarking be made robust against advanced generative removal attacks, such as visual paraphrasing and view synthesis, while remaining imperceptible?
- What are the most effective mechanisms to decouple demographic biases from task-relevant features in the latent spaces of large vision-language models?
- How can we ensure that the natural-language explanations provided by MLLMs for deepfake detection are truly grounded in visual evidence rather than hallucinated from textual priors?

## Analysis Feed

### What To Emphasize

- The critical shift towards securing MLLMs against multimodal jailbreaks and prompt injections.
- The evolution of deepfake detection towards explainable, generator-agnostic frameworks.
- The arms race in generative watermarking, concept erasure, and adversarial revival attacks.
- The use of mechanistic interpretability to solve hallucinations and biases in vision-language models.

### Representative Examples

- DACO (activation steering for safety)
- RAVEN (view synthesis attack on watermarks)
- TINA (concept revival attack on unlearned models)
- SafeRoPE (RoPE perturbation for safe generation)
- DeepfakeJudge (MLLM-as-a-judge for deepfake reasoning)

### Risks Or Caveats

- Many current safety alignments and unlearning methods provide a false sense of security, as they can be bypassed by novel adversarial prompts or concept revival attacks.
- Explainability maps often lack faithfulness to the model's true reasoning, misleading users about how decisions are made.
- Robust training frequently degrades standard performance, making it difficult to deploy in utility-critical applications.

## Notable Evidence

- Activation steering via sparse autoencoders can provide granular control over MLLM activations to improve safety against malicious queries. (`paper_abstract:0053eb693d3049fa7b8e86e2f128585a07a294cee087801296740b552c5dd079`)
- Invisible watermarks are fundamentally vulnerable to semantic-preserving viewpoint transformations and view synthesis attacks. (`paper_abstract:16f18c0e6ddb4df93df84c33dffad0e4246483ad44e44dad48bba88b6206f044`)
- Current concept erasure methods in diffusion models merely obscure concepts, which can be regenerated using text-free inversion attacks. (`paper_abstract:3923442b1805749aa014cd2d314e5830956306a2d9fb64ed8ab92abc14408bda`)
- Video-driven jailbreak attacks are significantly more effective and robust against pre-defined system prompts than image-based attacks. (`paper_abstract:a9577a8818a33efb79672cb260c401acaf260acf8e1d1ac1557673003a0462ec`)
- Unsafe semantics in rectified-flow transformers can be suppressed by perturbing Rotary Positional Embeddings based on head-wise risk analysis. (`paper_abstract:4128a00aed6cea9671def91978a2fd8b0c6cde12fae2a98b16a034d32e1a4cd1`)
- Many reconstructions deemed successful in Model Inversion attacks are actually false positives that satisfy the conditions of Type I adversarial examples. (`proceedings_paper:cvf_findings:cvf_6351fc80ef967b3c5f8d`)
