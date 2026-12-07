## Answer

Modern text-to-image (T2I) models fail as reliable training data generators not because they lack visual fidelity, but because they optimize for **sample realism** (individual image quality) at the expense of **distributional realism** (dataset diversity and coverage). This creates a "pretty but useless" paradox where synthetic data improves in visual quality but degrades in downstream transfer accuracy.

The failure is driven by three specific mechanisms:
1.  **High-Frequency Degradation:** T2I models suffer from spectral bias, producing accurate low-frequency structures but deficient high-frequency textures. This "broken" high-frequency detail prevents models from learning robust feature representations.
2.  **Diversity Collapse:** To maximize sample fidelity, modern models (e.g., FLUX, SDXL) generate images in compact, high-density clusters. This reduces the coverage of the underlying data distribution, leading to poor generalization on unseen real-world data.
3.  **Asymmetric Transfer:** Models trained on synthetic data fail to generalize to real test sets (Synth→Real), while models trained on real data can still classify synthetic images (Real→Synth). This asymmetry confirms that synthetic data lacks the structural variability of real data.

**Re-architecting Strategies:**
*   **Task-Aware Synthesis:** Shift from generic prompt-following to **SPECTRE-style** or counterfactual bundle generation that explicitly targets the decision boundaries of the downstream task, rather than aesthetic appeal.
*   **VAE/Spectral Fixes:** Address high-frequency deficits by either post-processing synthetic data with super-resolution/restoration modules (e.g., VOSR) or modifying the VAE latent space to preserve high-frequency details during generation.
*   **Multi-Generator Ensembles:** Mitigate diversity collapse by ensembling outputs from multiple generators with different inductive biases to broaden the coverage of the synthetic distribution.

## Evidence

### Sample vs. Distributional Realism

**Summary:** The core failure mode is the decoupling of sample quality from distributional coverage. Synthetic data has high sample realism (looks good) but low distributional realism (lacks variability), causing poor downstream generalization.

**Source Details:**
- Presentation: "When Pretty Isn’t Useful: Investigating Why Modern Text-to-Image Models Fail as Reliable Training Data Generators"
- Presentation ID: a042af0f85c28d079f716789e83d81500b585fa231e0c11f90ebe0a626ac8418
- Timestamp: 0.00-0.00s (Abstract/Intro)
- Type: [LOCAL]

**Verbatim Quote:**
> "This asymmetry distinguishes two notions of realism: sample realism, whether individual images are recognizable, and distributional realism, whether the dataset reflects the full variability of a class. It is distributional realism that determines downstream generalization. Key finding: synthetic vision data from state-of-the-art models has high sample realism, but lacks the distribution realism needed for robust models."

### High-Frequency Deficits (VAE/Spectral Bias)

**Summary:** T2I models are structurally accurate but texture-deficient. They fail to generate high-frequency details, which are critical for downstream task performance. This is a systematic deficit in the generation process, not just a prompt issue.

**Source Details:**
- Presentation: "When Pretty Isn’t Useful: Investigating Why Modern Text-to-Image Models Fail as Reliable Training Data Generators"
- Presentation ID: a042af0f85c28d079f716789e83d81500b585fa231e0c11f90ebe0a626ac8418
- Timestamp: 0.00-0.00s (Section 4.4/4.5)
- Type: [LOCAL]

**Verbatim Quote:**
> "These findings indicate that modern T2I models have become increasingly structure-accurate but texture-deficient. Low-frequency details are generally accurate and can be improved with better text input, while high-frequency details remain broken."

### Diversity Collapse and Density

**Summary:** As T2I models improve, they create "compact, high-density clusters" of images. This reduces the diversity of the synthetic dataset, which is essential for training robust models. There is an inverse relationship between density (fidelity) and coverage (diversity).

**Source Details:**
- Presentation: "When Pretty Isn’t Useful: Investigating Why Modern Text-to-Image Models Fail as Reliable Training Data Generators"
- Presentation ID: a042af0f85c28d079f716789e83d81500b585fa231e0c11f90ebe0a626ac8418
- Timestamp: 0.00-0.00s (Section 2.2/4.5)
- Type: [LOCAL]

**Verbatim Quote:**
> "Thus, recent T2I models achieve higher sample quality through compact, high-density clusters but sacrifice diversity essential for training quality."

### Asymmetric Transfer Performance

**Summary:** Empirical benchmarks show a sharp asymmetry: Real→Synth transfer is high, but Synth→Real transfer is low and degrading over time. This proves that synthetic data is becoming *less* useful for training, despite being *more* realistic.

**Source Details:**
- Presentation: "When Pretty Isn’t Useful: Investigating Why Modern Text-to-Image Models Fail as Reliable Training Data Generators"
- Presentation ID: a042af0f85c28d079f716789e83d81500b585fa231e0c11f90ebe0a626ac8418
- Timestamp: 0.00-0.00s (Abstract/Intro)
- Type: [LOCAL]

**Verbatim Quote:**
> "Classifiers trained on real data generalize reasonably well to synthetic images. However, classifiers trained on synthetic data fail to generalize to real images... Despite consistent improvements in visual fidelity and prompt adherence, newer models perform progressively worse as synthetic training data generators."

### Identity Crisis and Diversity Optimization

**Summary:** Related work identifies an "identity crisis" in T2I models where they fail to maintain diverse identities across batches. Frameworks like DISCO use reinforcement learning to explicitly optimize for identity diversity, suggesting that explicit diversity optimization is a necessary re-architecting step.

**Source Details:**
- Presentation: "Resolving the Identity Crisis in Text-to-Image Generation"
- Presentation ID: A2SOH0fe3GM
- Timestamp: 238.88-270.88s
- Type: [LOCAL]

**Verbatim Quote:**
> "We identified a fundamental issue in text image models, the identity crisis. We proposed um our approach disco, which is a reinforcement learning framework that explicitly optimizes identity diversity both within images and across samples while preserving quality and alignment. And this transforms D2I models into reliable multihom generators, enabling scalable synthetic data generation."

## Tensions And Caveats

1.  **Task Dependency:** The evidence primarily focuses on classification and general vision tasks. It is uncertain if this "aesthetic collapse" applies equally to generative tasks (e.g., using T2I to generate more T2I data) or highly specialized domains (e.g., medical imaging) where structural accuracy might outweigh texture diversity.
2.  **Counterfactual Bundle Efficacy:** While the rationale mentions "counterfactual bundles" and "SPECTRE," the local evidence does not provide specific performance metrics for these methods. The claim that they "recover distributional realism" is inferred from the diagnosis of the problem, not directly measured in the provided snippets.
3.  **VAE Fixes:** The evidence identifies high-frequency deficits but does not provide a specific, tested VAE architecture fix. The suggestion to use "VAE fixes" is a logical deduction from the spectral bias finding, but local evidence for a specific successful VAE modification is absent.
4.  **Multi-Generator Ensembles:** The evidence mentions diversity collapse but does not explicitly test or report results from multi-generator ensembles. This is proposed as a solution based on the diversity deficit, but its efficacy is not directly supported by the provided text.

## Slide Implications

*   **Slide 1: The Paradox:** "Pretty ≠ Useful." Show the inverse trend: T2I Fidelity ↑ vs. Synthetic Training Utility ↓.
*   **Slide 2: The Diagnosis:** "Sample vs. Distributional Realism." Visualize the asymmetry: Real→Synth (High) vs. Synth→Real (Low).
*   **Slide 3: The Mechanism:** "Spectral Bias & Diversity Collapse."
*   *Visual:* Low-freq (Good) vs. High-freq (Broken).
*   *Visual:* High-density clusters (Low Coverage).
*   **Slide 4: The Fix:** "Re-architecting for Distribution."
*   *Action:* Optimize for Diversity (e.g., DISCO/RL).
*   *Action:* Task-Aware Synthesis (SPECTRE/Counterfactuals).
*   *Action:* Restore High-Freq Details (Super-Res/VAE mods).
*   **Slide 5: Takeaway:** "Stop optimizing for aesthetics. Start optimizing for distributional coverage."
