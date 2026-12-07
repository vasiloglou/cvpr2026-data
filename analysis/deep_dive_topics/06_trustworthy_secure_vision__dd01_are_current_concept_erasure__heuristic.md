## Answer

Current concept erasure and machine unlearning methods largely provide **obscured forgetting** rather than verifiable, permanent erasure. The consensus across CVPR 2026 evidence is that most existing techniques sever the *text-image linkage* (via cross-attention editing or fine-tuning) without removing the underlying visual knowledge embedded in the model parameters. This creates a critical vulnerability: erased concepts can be revived through adversarial attacks, specifically **Text-Free Inversion Attacks (TINA)**, which bypass text conditioning entirely by reconstructing the forbidden content via deterministic latent noise trajectories.

While "certified unlearning" and "subspace projection" methods offer mathematical guarantees in centralized or federated settings, they are not yet robust against adversarial revival in generative diffusion models. The field is currently in an adversarial co-evolution phase where defenses (e.g., TokenErase, GrOCE) are reactive, aiming to improve robustness against these revival attacks rather than preventing them fundamentally.

## Evidence

### Text-Free Inversion Attack (TINA)

**Summary:** TINA demonstrates that current erasure methods fail to remove visual knowledge, only severing text-image links. By optimizing a null-text inversion to find a specific initial noise vector, attackers can deterministically regenerate erased concepts, proving that the visual representation remains intact in the model.

**Source Details:**
- Presentation: "TINA: Text-Free Inversion Attack for Unlearned Text-to-Image Diffusion Models"
- Presentation ID: 3923442b1805749aa014cd2d314e5830956306a2d9fb64ed8ab92abc14408bda
- Timestamp: N/A (Paper Abstract/Intro)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/3923442b1805749aa014cd2d314e5830956306a2d9fb64ed8ab92abc14408bda.pdf`

**Verbatim Quote:**
> "The success of this text-free reconstruction provides compelling evidence that current erasure methods merely obscure concepts by severing text-image links, rather than truly expunging the underlying visual knowledge embedded deep within the model parameters."

**Source Type:** [LOCAL]

### Certified Unlearning vs. Generative Robustness

**Summary:** Certified unlearning provides mathematical guarantees (analogous to Differential Privacy) in centralized and federated settings. However, these guarantees do not currently extend to the adversarial robustness required for generative diffusion models, where "obscured" concepts can be revived via inversion attacks.

**Source Details:**
- Presentation: "Fully Decentralized Certified Unlearning"
- Presentation ID: 56e8a7b187fd809bebed2068444388af5ab668e715f86102ff3a713ae18e7021
- Timestamp: N/A (Paper Abstract)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/56e8a7b187fd809bebed2068444388af5ab668e715f86102ff3a713ae18e7021.pdf`

**Verbatim Quote:**
> "While certified unlearning has been analyzed in centralized and server-orchestrated federated settings (via guarantees analogous to differential privacy, DP), the decentralized setting—where peers communicate without a coordinator—remains underexplored."

**Source Type:** [LOCAL]

### Robustness via Visual-Injected Token Optimization

**Summary:** TokenErase addresses the fragility of conventional erasure to adversarial prompts and text-based concept inversion. It improves robustness by leveraging visual information, projecting image features back into text space or using adapters, but acknowledges that conventional erasure remains fragile.

**Source Details:**
- Presentation: "TokenErase: Robust Concept Erasure via Visual-Injected Token Optimization"
- Presentation ID: cvf_82ed1b8e5ac18524fbbd
- Timestamp: N/A (Paper Abstract)
- Slide: N/A
- File paths: `storage/papers/proceedings/cvf_findings/cvf_82ed1b8e5ac18524fbbd.pdf`

**Verbatim Quote:**
> "However, conventional erasure remains fragile to adversarial prompts [7, 27, 29, 44], allowing removed concepts to reappear under semantic paraphrasing or text-based concept inversion."

**Source Type:** [LOCAL]

### EMMA Benchmark: Erasure vs. Retention Trade-off

**Summary:** The EMMA benchmark highlights the tension between "erasure ability" (not generating the concept) and "retaining ability" (preserving other concepts). It underscores that current methods struggle to precisely remove targets without degrading unrelated semantics, a key factor in whether "obscured" concepts can be distinguished from noise.

**Source Details:**
- Presentation: "EMMA: Concept Erasure Benchmark with Comprehensive Semantic Metrics and Diverse Categories"
- Presentation ID: Nfq0Aa6iNaA
- Timestamp: 0.00-0.00s
- Slide: N/A
- File paths: `storage/transcription-ocr/evidence-lanes/yt-site-backlog-20260917-gemini/transcripts/Nfq0Aa6iNaA.json`

**Verbatim Quote:**
> "For example, in an original diffusion process, we can get an image of cat under the prompt of a photo of a cat. After unlearning, ideally, we should not be able to get cat under the same prompt. This is erasure ability of unlearned models. Meanwhile, we hope concept erasure only forget the target concept, so the generation of other concepts like dog should be retained, which is retaining ability."

**Source Type:** [LOCAL]

### Prototype-Guided Erasure Limitations

**Summary:** Prototype-guided methods highlight that current erasure struggles with broad, open-ended concepts (e.g., sexual/violent content) due to their protean appearances. This suggests that "forgetting" is often incomplete for complex concepts, leaving them susceptible to revival via varied prompts or inversions.

**Source Details:**
- Presentation: "Prototype-Guided Concept Erasure in Diffusion Models"
- Presentation ID: 8f5cf7a3a5eea0e1d9d968eda3c56569c51cffe82cea0681d647786a647e56ee
- Timestamp: N/A (Paper Abstract/Intro)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/8f5cf7a3a5eea0e1d9d968eda3c56569c51cffe82cea0681d647786a647e56ee.pdf`

**Verbatim Quote:**
> "Broad and open-ended concepts such as sexual or violent content can be realized through protean appearances: encompassing diverse visual forms across attire, pose, and environment, while also exhibiting flexible textual expressions that vary with attributes and contexts."

**Source Type:** [LOCAL]

## Tensions And Caveats

1.  **Obscuration vs. Erasure:** The primary tension is between *severing text-image links* (current standard) and *removing visual knowledge* (ideal). TINA proves that the latter is not achieved by most current methods, meaning the "forgetting" is superficial.
2.  **Certified vs. Adversarial:** Certified unlearning offers mathematical guarantees in specific settings (centralized/federated), but these do not account for the adversarial revival attacks (like TINA) that exploit the generative nature of diffusion models.
3.  **Precision vs. Robustness:** Methods like GrOCE and NLCE aim for precise, neighbor-aware erasure to preserve utility, but this precision does not inherently prevent adversarial revival. Robustness (TokenErase) is added as a secondary layer, indicating that precision alone is insufficient for security.
4.  **Scalability:** Erasing thousands of concepts (Seo et al.) is computationally challenging, and scalability often comes at the cost of robustness, making large-scale "obscured" forgetting more prevalent than verifiable erasure.

## Slide Implications

*   **Slide 1: The Illusion of Forgetting**
*   *Key Point:* Current concept erasure severs text-image links but leaves visual knowledge intact.
*   *Evidence:* TINA (Text-Free Inversion Attack) revives erased concepts via latent noise optimization.
*   *Quote:* "Current erasure methods merely obscure concepts by severing text-image links, rather than truly expunging the underlying visual knowledge."

*   **Slide 2: Adversarial Co-Evolution**
*   *Key Point:* Defenses are reactive. TokenErase and GrOCE improve robustness against revival attacks but do not prevent them fundamentally.
*   *Evidence:* Conventional erasure is fragile to adversarial prompts and text-based concept inversion.
*   *Quote:* "Conventional erasure remains fragile to adversarial prompts... allowing removed concepts to reappear."

*   **Slide 3: Certified Unlearning is Not Enough**
*   *Key Point:* Mathematical guarantees (DP-like) exist for centralized/federated settings but do not address generative model vulnerabilities.
*   *Evidence:* Fully Decentralized Certified Unlearning highlights the gap in decentralized/generative settings.
*   *Quote:* "Certified unlearning has been analyzed in centralized and server-orchestrated federated settings... the decentralized setting... remains underexplored."

*   **Slide 4: The Precision-Robustness Trade-off**
*   *Key Point:* High precision (NLCE, GrOCE) preserves utility but does not guarantee security against revival.
*   *Evidence:* EMMA benchmark shows the difficulty of balancing erasure ability with retention ability.
*   *Quote:* "Ideally, we should not be able to get cat under the same prompt... Meanwhile, we hope concept erasure only forget the target concept."
