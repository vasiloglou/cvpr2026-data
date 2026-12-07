## Answer

Aesthetic sample realism in text-to-image (T2I) generators fails to deliver downstream training utility because it optimizes for **sample realism** (individual image recognizability) at the expense of **distributional realism** (full class variability). Modern high-fidelity models exhibit "mode collapse," converging on a limited set of high-probability visual interpretations to ensure aesthetic appeal, which introduces generator-specific spectral biases and limits feature diversity. Consequently, classifiers trained on synthetic data fail to generalize to real images, despite high visual fidelity.

Re-architecting for distributional realism requires three key shifts:
1.  **Task-Aware Synthesis (Counterfactual Bundles):** Moving beyond generating isolated samples to generating matched interventions (Counterfactual Synthetic Bundles) that preserve labels and factor metadata. This exploits relationships among samples to teach invariances rather than just providing labeled data.
2.  **Multi-Generator Ensembles (PolyGen):** Using multiple architecturally distinct generators to marginalize out generator-specific artifacts. By forcing the model to learn features consistent across disjoint manifolds, the system isolates the semantic signal from spurious correlations.
3.  **Addressing Spectral Bias in Representation:** While primarily an INR issue, the underlying problem is the inability to capture high-frequency details due to spectral bias in standard MLPs. Solutions include spatially-adaptive sinusoidal networks (SASNet) or frequency-aware encodings (FLAIR) to recover fine details that standard low-frequency-biased models suppress.

## Evidence

### Sample vs. Distributional Realism

**Summary:** State-of-the-art T2I models show high sample realism but low distributional realism, leading to poor generalization to real-world data.

**Source Details:**
- Presentation: "When Pretty Isn’t Useful: Investigating Why Modern Text-to-Image Models Fail as Reliable Training Data Generators"
- Presentation ID: Lm3M9wVkOK4
- Timestamp: 0.00-0.00s
- Type: [LOCAL]

**Verbatim Quote:**
> "Classifiers trained on real data generalize reasonably well to synthetic images. However, classifiers trained on synthetic data fail to generalize to real images. This asymmetry distinguishes two notions of realism: sample realism, whether individual images are recognizable, and distributional realism, whether the dataset reflects the full variability of a class. It is distributional realism that determines downstream generalization. Key finding: synthetic vision data from state-of-the-art models has high sample realism, but lacks the distribution realism needed for robust models."

### Aesthetic Collapse and Mode Collapse

**Summary:** High-fidelity generators suffer from mode collapse, prioritizing aesthetic appeal over intra-concept diversity, which harms downstream task performance.

**Source Details:**
- Presentation: "Narrowing the Performance Gap in Synthetic VLM Pre-training via Multi-Generator Ensembles"
- Presentation ID: W0zf8znqyz
- Slide: 7 (implied by context of "region" and "Recognizability")
- Type: [LOCAL]

**Verbatim Quote:**
> "In contrast, modern distilled models like SDXL-Turbo and SANA-1.6B exhibit significantly higher Recognizability but at a noticeable cost to intra-concept Diversity. This phenomenon is representative of “mode collapse” in high-fidelity generators, where the model converges on a limited set of high-probability visual interpretations to ensure aesthetic appeal."

### Counterfactual Synthetic Bundles (CSBs)

**Summary:** Synthetic data's main advantage is generating matched interventions on the same scene, not just individual sample utility. CSBs expand anchor scenes into one-factor interventions to teach invariances.

**Source Details:**
- Presentation: "Beyond Photorealism: Counterfactual Synthetic Bundles for Invariant Sim-to-Real Vision"
- Presentation ID: oIgrW4lK39
- Slide: 0-1
- Type: [LOCAL]

**Verbatim Quote:**
> "We argue that its main advantage is different: synthetic engines can generate matched interventions on the same scene while preserving labels and factor metadata. We introduce Counterfactual Synthetic Bundles(CSBs), which expand each anchor scene into a small set of one-factor interventions... Our formulation differs from prior synthetic-data work in two important ways. First, our objective is not to improve the utility of individual generated samples, but to exploit relationships among generated samples."

### Multi-Generator Ensembles (PolyGen)

**Summary:** Single generators introduce specific spectral biases. Multi-generator ensembles force the model to learn generator-invariant features, improving downstream performance.

**Source Details:**
- Presentation: "Narrowing the Performance Gap in Synthetic VLM Pre-training via Multi-Generator Ensembles"
- Presentation ID: W0zf8znqyz
- Slide: 1, 10
- Type: [LOCAL]

**Verbatim Quote:**
> "Our approach is grounded in the Generator-Invariance Hypothesis: by training on images sampled from multiple architecturally distinct generators, we force the model to learn representations that are invariant to generator-specific artifacts, effectively marginalizing out spurious correlations and isolating the semantic signal as the learning objective."

### Spectral Bias in Implicit Neural Representations (INRs)

**Summary:** Standard MLPs in INRs suffer from spectral bias, learning low-frequency components first and failing to capture high-frequency details (fine text, edges). This is a fundamental architectural limitation affecting data representation.

**Source Details:**
- Presentation: "FLAIR: Frequency- and Locality-Aware Implicit Neural Representations"
- Presentation ID: cvf_ac05b85350fa4fb030ef
- Slide: 1, 4
- Type: [LOCAL]

**Verbatim Quote:**
> "Standard MLPs with ReLU activations [1] exhibit a strong bias towards learning low-frequency content due to the non-periodic nature of ReLU, limiting their ability to capture fine details, a phenomenon known as spectral bias [40]."

### Spatially-Adaptive Frequency Control (SASNet)

**Summary:** To mitigate spectral bias, SASNet introduces spatially-adaptive masks to modulate SIREN activations, allowing for localized frequency control and better recovery of fine details.

**Source Details:**
- Presentation: "SASNet: Spatially-Adaptive Sinusoidal Networks for INRs"
- Presentation ID: 05bd38efc3628f8294088fa15c48f5f8ae6076cd933c523d9a90e2c193099a79
- Slide: 1
- Type: [LOCAL]

**Verbatim Quote:**
> "To address these issues, we propose SASNet (Spatially-Adaptive Sinusoidal Neural Network), an architecture that introduces robust and localized frequency control by making SIREN activations spatially dependent. SASNet adopts a frozen frequency embedding layer... to provide explicit control over the network’s spectral support."

## Tensions And Caveats

1.  **Sample Realism vs. Utility:** There is a direct tension between visual fidelity (sample realism) and training utility. As T2I models improve in aesthetic quality, their utility as training data often decreases due to reduced distributional diversity [Evidence #7, #10].
2.  **Spectral Bias is Pervasive:** Spectral bias is not limited to INRs; it affects diffusion models and standard CNNs. Diffusion models, for instance, may exhibit "smoothing" effects that interpolate between training samples, further reducing high-frequency variance [Evidence #11, #28].
3.  **Evaluation Metrics:** Current metrics often focus on real-synthetic domain gaps or recognizability. There is a need for "bundle-native" metrics that measure whether synthetic interventions teach the invariances needed for real-world transfer, rather than just visual similarity [Evidence #3, #4].
4.  **Computational Cost:** Multi-generator ensembles and spatially-adaptive networks (like SASNet) increase computational complexity. SASNet requires high-resolution grids for fine details, increasing memory and computation costs [Evidence #13].

## Slide Implications

*   **Slide 1: The Failure of Aesthetic Realism**
*   *Key Point:* High sample realism $\neq$ High distributional realism.
*   *Evidence:* Classifiers trained on synthetic data fail to generalize to real images [Evidence #7].
*   *Visual:* Asymmetry graph (Real $\to$ Synthetic: Good; Synthetic $\to$ Real: Poor).

*   **Slide 2: Root Cause: Mode Collapse & Spectral Bias**
*   *Key Point:* High-fidelity generators collapse to a few high-probability modes, suppressing high-frequency diversity.
*   *Evidence:* SDXL-Turbo/SANA-1.6B show high recognizability but low intra-concept diversity [Evidence #10].
*   *Visual:* Comparison of diverse real-world class variations vs. collapsed synthetic modes.

*   **Slide 3: Solution 1: Task-Aware Synthesis (CSBs)**
*   *Key Point:* Generate matched interventions, not just samples.
*   *Evidence:* Counterfactual Synthetic Bundles (CSBs) teach invariances by preserving labels across one-factor interventions [Evidence #2, #3].
*   *Visual:* Diagram of an anchor scene expanded into a bundle of interventions.

*   **Slide 4: Solution 2: Multi-Generator Ensembles (PolyGen)**
*   *Key Point:* Marginalize generator-specific artifacts by training on multiple distinct generators.
*   *Evidence:* Generator-Invariance Hypothesis: forcing consistency across disjoint manifolds isolates semantic signal [Evidence #10, #20].
*   *Visual:* Performance improvement in the "upper-right quadrant" (high diversity, high recognizability) via ensemble.

*   **Slide 5: Underlying Architecture: Fixing Spectral Bias**
*   *Key Point:* Standard MLPs/INRs suffer from spectral bias, failing to capture high-frequency details.
*   *Evidence:* FLAIR and SASNet introduce frequency-aware encodings and spatially-adaptive masks to recover fine details [Evidence #1, #13].
*   *Visual:* Comparison of blurred low-frequency reconstruction vs. sharp high-frequency recovery with SASNet/FLAIR.
