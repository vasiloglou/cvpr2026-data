## Answer

Current evidence indicates a strong shift toward **inherently interpretable** architectures—specifically Concept Bottleneck Models (CBMs) and Sparse Autoencoders (SAEs)—to address the **unfaithfulness** of post-hoc methods (like CAMs) in diagnosing VLM hallucinations and spurious correlations. However, this transition is not a simple replacement; it is characterized by significant **mechanistic pitfalls**.

1.  **Rejection of Post-Hoc Faithfulness:** There is consensus that post-hoc explanations fail to reflect the model's actual reasoning, particularly when models rely on spurious background correlations rather than object semantics.
2.  **Adoption of Inherent Mechanisms:** CBMs and SAEs are adopted to force models to ground predictions in human-understandable concepts or monosemantic features, theoretically ensuring that the "diagnosis" of a prediction is the prediction itself.
3.  **Critical Caveat (The "Linearity Problem"):** Recent CVPR 2026 findings reveal that modern VLM-based CBMs often **bypass the concept bottleneck entirely** due to linearities in the encoder/classifier, rendering them no more faithful than opaque models despite their structure.
4.  **Emerging Causal Integration:** To fix these inherent flaws, the field is moving toward **causal debiasing** (Structural Causal Models) and **attention rectification**, suggesting that "inherent interpretability" alone is insufficient without causal intervention to break spurious correlations.

## Evidence

### Concept Bottleneck Models (CBMs) and the Faithfulness Crisis

**Summary:** CBMs aim to make predictions interpretable by forcing them through human-understandable concepts. However, recent work highlights that they suffer from the "linearity problem," where models bypass the concept layer, and "concept leakage," where concepts encode latent correlations rather than true semantic grounding.

**Source Details:**
- Presentation: "Rethinking Concept Bottleneck Models: From Pitfalls to Solutions"
- Presentation ID: [LOCAL - Transcript]
- Timestamp: 0.00-0.00s
- Type: [LOCAL]

**Verbatim Quote:**
> "Hello everyone. We are excited to share our CVPR 2026 paper titled Rethinking Concept Bottleneck Models: From Pitfalls to Solutions. Concept bottleneck models or CBMs aim to make neural network predictions interpretable by forcing predictions to pass through human understandable concepts. Recently, many CBMs have been built using pre-trained vision language models... However, current VLM based CBMs still suffer from several important limitations. First, CBMs may achieve high accuracy even when the selected concept set is largely irrelevant to the data set, suggesting that concepts can still encode latent correlations with class labels. Second, we uncover the linearity problem. When both the concept encoder and classifier are linear..."

**Source Details:**
- Paper Title: "Rethinking Concept Bottleneck Models: From Pitfalls to Solutions"
- Presentation ID: 52c29f2afbb98d12e5855bf4e720ec9e91b82d9fcba68642cc540e091ea1a8f1
- Slide: [Abstract]
- Type: [LOCAL]

**Verbatim Quote:**
> "Concept Bottleneck Models (CBMs) ground predictions in human-understandable concepts but face fundamental limitations: the absence of a metric to pre-evaluate concept relevance, the “linearity problem” causing recent CBMs to bypass the concept bottleneck entirely, an accuracy gap compared to opaque models, and finally the lack of systematic study on the impact..."

### Sparse Autoencoders (SAEs) for Mechanistic Interpretability

**Summary:** SAEs are increasingly used to decompose VLMs into monosemantic features, offering a more granular, mechanistic view of internal representations compared to coarse concept bottlenecks. They are applied to diagnose feature remapping and alignment issues.

**Source Details:**
- Paper Title: "Improved Vision-Language Alignment via Text-Conditioned Image Embeddings using Sparse Autoencoders"
- Presentation ID: Hef6JlXjFS
- Slide: [Workshop Paper]
- Type: [LOCAL]

**Verbatim Quote:**
> "Vision-language models (VLMs)[12, 13, 26, 34, 37, 39] learn a joint aligned embedding space between images and texts... Their embeddings are also used as a bridge between vision and language... Sparse autoencoders learn monosemantic features in vision-language models. In NeurIPS, 2025."

**Source Details:**
- Paper Title: "Beyond Semantics: Disentangling Information Scope in Sparse Autoencoders for CLIP"
- Presentation ID: cvf_fe4a3a7a2c15139204db
- Slide: [Findings 2024]
- Type: [LOCAL]

**Verbatim Quote:**
> "Causal interpretation of sparse autoencoder features in vision. arXiv preprint arXiv:2509.00749, 2025."

### Spurious Correlations and Attention Failures

**Summary:** Evidence confirms that standard attention maps (post-hoc) often highlight background textures rather than objects, leading to fragility. This drives the need for "Concept-Guided Fine-Tuning" to steer models away from these spurious features.

**Source Details:**
- Presentation: "Concept-Guided Fine-Tuning: Steering ViTs away from Spurious Correlations to Improve Robustness"
- Presentation ID: sfIYmfiDz3k
- Timestamp: [ASR Fallback]
- Type: [LOCAL]

**Verbatim Quote:**
> "Hi everyone, my name is Joni, and in this video I'll present our paper Concept Guided Fine Tuning. Let's start with the problem. Despite impressive accuracy on standard benchmarks, modern vision transformers are surprisingly fragile when the world looks a little different from their training data. The root cause is spurious correlations. Models often achieve high accuracy not by understanding objects but by latching onto background textures and contextual cues that happen to co -occur with a class during training. Look at this relevance map for example. The model is supposed to be looking at the bird, but most of its attention is scattered across the background grass."

### Causal Debiasing and Structural Interventions

**Summary:** To address the limitations of both post-hoc and inherent methods, recent work integrates Structural Causal Models (SCMs) to disentangle true semantic causes from spurious correlations, enabling counterfactual reasoning and robust debiasing.

**Source Details:**
- Paper Title: "RobustVisRAG: Causality-Aware Vision-Based Retrieval-Augmented Generation under Visual Degradations"
- Presentation ID: bb2ff661af911a168228d6868e4cb4ddc032d062f7e9f24af89e440919746f82
- Slide: [Section 2.3]
- Type: [LOCAL]

**Verbatim Quote:**
> "Causality learning provides a principled framework for understanding the underlying relationships between data attributes and model predictions [17, 49, 49]. In vision research, Structural Causal Models have been used to disentangle true semantic causes from spurious correlations, promoting debiasing and domain generalization [30, 54, 57]. Building on this foundation, causal attention [53] and causal prototype learning [28] further incorporate causal reasoning into neural architectures, enhancing interpretability and robustness in visual understanding."

**Source Details:**
- Paper Title: "When Models Learn to Ask Why: Adaptive Causal Reasoning for Trustworthy Medical Vision-Language Models"
- Presentation ID: cvf_b4ad901cd2e0ae7a2fab
- Slide: [Findings 2026]
- Type: [LOCAL]

**Verbatim Quote:**
> "Structural causal model.We formulate diagnostic reasoning under a structural causal model (SCM): M=⟨V,U,F, P(U)⟩,(2) whereV={A, P, Y},U={X v, Xt, Uc}denotes the ex- ogenous variable... This factorization reflects a clinically motivated reasoning order from anatomical grounding to pathological interpre- tation and finally diagnostic decision."

## Tensions And Caveats

1.  **The "Linearity Problem" in CBMs:**
*   **Tension:** While CBMs are designed to be inherently interpretable, recent CVPR 2026 evidence shows they often **bypass the bottleneck** due to linearities in the encoder and classifier. This means they may not be more faithful than opaque models, challenging the premise that "inherent" equals "faithful."
*   **Source:** "Rethinking Concept Bottleneck Models: From Pitfalls to Solutions" [EVIDENCE #7, #8].

2.  **Geometry and Topology in SAEs:**
*   **Tension:** The interpretability claims of Sparse Autoencoders are sensitive to geometric preprocessing. Persistent homology analyses show that changing the geometry (e.g., L1 vs L2 norms) can reverse conclusions about feature stability, suggesting that SAE interpretability is not yet robust.
*   **Source:** "When Geometry Reverses Topological Conclusions: Evaluating Persistent Homology in Sparse Autoencoders" [EVIDENCE #23, #24].

3.  **Security of Interpretable Models:**
*   **Tension:** CBMs introduce new attack surfaces. Adversarial attacks can target the **concept layer** directly, potentially causing misclassification with minimal perturbation, raising questions about whether interpretability compromises security.
*   **Source:** "When Interpretability Becomes a Liability: Adversarial Attacks on CBM Concept Layers" [EVIDENCE #20].

4.  **CLIP Dependency:**
*   **Tension:** Most modern CBMs rely on CLIP for concept extraction. New work ("CLIP-Free, Label Free...") highlights the need to remove this bottleneck, as CLIP itself may introduce biases or misalignments that propagate into the "interpretable" concepts.
*   **Source:** "CLIP-Free, Label Free, Unsupervised Concept Bottleneck Models" [EVIDENCE #9, #21].

## Slide Implications

*   **Slide 1: The Shift from Post-Hoc to Inherent**
*   *Key Message:* Post-hoc heatmaps (CAMs) are insufficient for diagnosing VLM hallucinations due to unfaithfulness. The field is moving to **inherently interpretable** architectures (CBMs, SAEs).
*   *Evidence:* Attention maps scatter on background grass; models latch onto spurious correlations [EVIDENCE #28].

*   **Slide 2: The Mechanistic Turn: CBMs & SAEs**
*   *Key Message:* CBMs force predictions through human concepts; SAEs decompose models into monosemantic features. Both aim to make the "diagnosis" part of the model's structure.
*   *Evidence:* SAEs learn monosemantic features in VLMs [EVIDENCE #5, #26]; CBMs ground predictions in concepts [EVIDENCE #8].

*   **Slide 3: Critical Failure Modes (The "But...")**
*   *Key Message:* Inherent interpretability is not a silver bullet. CBMs suffer from the **Linearity Problem** (bypassing concepts) and **Concept Leakage** (encoding latent correlations). SAE interpretability is sensitive to geometric choices.
*   *Evidence:* CBMs bypass bottleneck due to linearity [EVIDENCE #7]; SAE conclusions reverse with geometry changes [EVIDENCE #23].

*   **Slide 4: The Next Frontier: Causal Integration**
*   *Key Message:* To fix inherent flaws, the field is integrating **Structural Causal Models (SCMs)** and **Causal Debiasing**. This moves beyond "interpreting" the model to "intervening" on its causal structure to break spurious correlations.
*   *Evidence:* SCMs disentangle true causes from spurious correlations [EVIDENCE #10, #32]; Causal attention enhances robustness [EVIDENCE #10].
