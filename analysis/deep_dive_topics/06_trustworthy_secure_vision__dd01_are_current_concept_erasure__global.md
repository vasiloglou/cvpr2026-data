## Answer

Current concept erasure and machine unlearning methods largely provide **obscured forgetting** rather than verifiable erasure. The consensus across CVPR 2026 evidence is that most existing techniques (e.g., UCE, MACE, standard fine-tuning) fail to expunge underlying visual knowledge, instead merely severing text-image links or redirecting semantic mappings. These superficial changes are easily destabilized by adversarial attacks, leading to **concept revival**.

Key findings indicate:
1.  **Text-Free Recovery:** Models can regenerate forbidden content via deterministic latent noise inversion (TINA), proving the visual knowledge remains embedded in parameters despite text-conditioning failure [9].
2.  **Adversarial Revival:** Pruning-based and mapping-based unlearning methods suffer from "concept revival," where concepts resurface after fine-tuning on unrelated data or through specific adversarial prompts [3, 5, 13].
3.  **Superficial Erasure:** Methods like SNCE and low-rank adaptation reduce collateral damage but do not guarantee the nullification of semantic space, often leaving residual leakage [1, 3].
4.  **Defense Gap:** While robust defenses (e.g., AdvUnlearn, TiCo) exist, they focus on mitigating revival rather than achieving certified unlearning, highlighting a critical gap between claimed safety and actual robustness [5, 17].

## Evidence

### Text-Free Inversion Attack (TINA)

**Summary:** Demonstrates that erased text-to-image diffusion models can regenerate forbidden content using deterministic latent noise vectors, bypassing text conditioning entirely. This proves that erasure methods often only sever text-image links, not the visual knowledge itself.

**Source Details:**
- Presentation: "TINA: Text-Free Inversion Attack for Unlearned Text-to-Image Diffusion Models"
- Presentation ID: 3923442b1805749aa014cd2d314e5830956306a2d9fb64ed8ab92abc14408bda
- Timestamp: N/A (Paper excerpt)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/3923442b1805749aa014cd2d314e5830956306a2d9fb64ed8ab92abc14408bda.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "The success of this text-free reconstruction provides compelling evidence that current erasure methods merely obscure concepts by severing text-image links, rather than truly expunging the underlying visual knowledge embedded deep within the model parameters."

### Concept Revival in Mapping-Based Methods

**Summary:** Identifies "concept revival" as a fundamental limitation where previously removed concepts resurface after subsequent fine-tuning. Suggests that methods like UCE and MACE only superficially redirect concepts to surrogate anchors rather than erasing them.

**Source Details:**
- Presentation: "Machine Unlearning in Computer Vision: Survey of Methods from Discriminative to Generative Foundation Models"
- Presentation ID: cvf_7a8720325cfbb4a74f6b
- Timestamp: N/A (Workshop Paper)
- Slide: N/A
- File paths: `storage/workshops/papers/openaccess-thecvf-com_cvpr2026_workshops_muv/cvf_7a8720325cfbb4a74f6b.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "A critical issue is the instability of concept erasure, where previously removed concepts can resurface after subsequent fine-tuning on unrelated data [23]. This “concept revival” suggests that many mapping-based methods, such as UCE and MACE, only superficially redirect target concepts to surrogate anchors rather than fully erasing them from the semantic space [23, 52]."

### Adversarial Recovery in Pruning-Based Unlearning

**Summary:** Empirical results show that pruning-based unlearning for diffusion models is vulnerable to concept recovery. Correct signs in neuron magnitudes can boost revival performance, indicating that pruning does not fully eliminate the concept's representational capacity.

**Source Details:**
- Presentation: "Roots Beneath the Cut: Uncovering the Risk of Concept Recovery in Pruning-Based Unlearning for Diffusion Models"
- Presentation ID: cO_KK2OYQKM
- Timestamp: 0.00-73.00s
- Slide: N/A
- File paths: `storage/transcription-ocr/evidence-lanes/yt-site-backlog-20260917-gemini/transcripts/cO_KK2OYQKM.json`
- Type: [LOCAL]

**Verbatim Quote:**
> "The empirical results are Top-1 classification accuracy computed via pretrained Res-50 on 500 generated images for each class. Correct signs dominate the regeneration capability of erased visual concepts. Neuron Max Magnitudes can greatly boost the revival performance based on the correct signs."

### Robust Unlearning and Defense Mechanisms

**Summary:** Highlights the need for defenses that withstand direct prompt-based reconstruction and indirect semantic resurgence. Frameworks like RACE evaluate resistance, while methods like AdvUnlearn use bi-level optimization to counter adversarial threats.

**Source Details:**
- Presentation: "Machine Unlearning in Computer Vision: Survey of Methods from Discriminative to Generative Foundation Models"
- Presentation ID: cvf_7a8720325cfbb4a74f6b
- Timestamp: N/A (Workshop Paper)
- Slide: N/A
- File paths: `storage/workshops/papers/openaccess-thecvf-com_cvpr2026_workshops_muv/cvf_7a8720325cfbb4a74f6b.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "Frameworks like RACE [36] have been developed to evaluate this resistance through systematic red-teaming, highlighting the critical need for defenses that can withstand both direct prompt-based reconstruction and indirect semantic resurgence."

### Text-Image Collaboration for Precise Erasure

**Summary:** Proposes TiCo to address the challenge that text-only erasure fails to cover the full semantic space, allowing adversarial prompts to reactivate concepts. Emphasizes the balance between safety (erasure) and usability (preserving related benign concepts).

**Source Details:**
- Presentation: "Beyond Text Prompts: Precise Concept Erasure through Text–Image Collaboration"
- Presentation ID: qLeN6utZdJQ
- Timestamp: 0.00-0.00s
- Slide: N/A
- File paths: `storage/transcription-ocr/evidence-lanes/yt-site-backlog-20260917-gemini/transcripts/qLeN6utZdJQ.json`
- Type: [LOCAL]

**Verbatim Quote:**
> "First, text-only erasure often fails to cover the full semantic space of a concept, so different or adversarial prompts may reactivate it. Second, image-guided erasure may over-suppress..."

### Contrastive Subnet Erasure (Selective Amnesia)

**Summary:** Introduces Contrastive Subnet Erasure (CAC) for class-level unlearning in vision models. Claims to perform localized edits with minimal weight perturbation, preserving saliency for non-target classes while collapsing target class saliency.

**Source Details:**
- Presentation: "Selective Amnesia using Contrastive Subnet Erasure for Class Level Unlearning in Vision Models"
- Presentation ID: F14NlGe4pNg
- Timestamp: 0.00-0.00s
- Slide: N/A
- File paths: `storage/transcription-ocr/evidence-lanes/yt-site-backlog-20260917-gemini/transcripts/F14NlGe4pNg.json`
- Type: [LOCAL]

**Verbatim Quote:**
> "On the left, the Grad-CAM visualizations show that target class saliency collapses after CAC. In other words, that the model no longer focuses on the forgotten concept, but for non-target classes, the saliency remains preserved. This is because important because it shows that CAC does not does not simply destroy the model's representation."

### EMMA Benchmark for Concept Erasure

**Summary:** Presents EMMA, a benchmark for concept erasure that evaluates both erasure ability (forgetting the target) and retaining ability (preserving other concepts like 'dog' when 'cat' is erased).

**Source Details:**
- Presentation: "EMMA: Concept Erasure Benchmark with Comprehensive Semantic Metrics and Diverse Categories"
- Presentation ID: Nfq0Aa6iNaA
- Timestamp: 0.00-0.00s
- Slide: N/A
- File paths: `storage/transcription-ocr/evidence-lanes/yt-site-backlog-20260917-gemini/transcripts/Nfq0Aa6iNaA.json`
- Type: [LOCAL]

**Verbatim Quote:**
> "For example, in an original diffusion process, we can get an image of cat under the prompt of a photo of a cat. After unlearning, ideally, we should not be able to get cat under the same prompt. This is erasure ability of unlearned models. Meanwhile, we hope concept erasure only forget the target concept, so the generation of other concepts like dog should be retained, which is retaining ability."

## Tensions And Caveats

1.  **Definition of "Unlearning":** There is a tension between *verifiable forgetting* (mathematical nullification of data influence) and *functional suppression* (preventing generation via specific prompts). Current methods largely achieve the latter, which is vulnerable to the former's failure modes (e.g., TINA) [9, 17].
2.  **Utility vs. Security:** Aggressive erasure (e.g., full retraining or heavy pruning) risks collateral damage to related concepts. Methods like TiCo and CAC attempt to balance this, but the "concept revival" phenomenon suggests that even balanced methods may leave residual vulnerabilities [1, 17, 23].
3.  **Evaluation Gap:** The lack of grounded evaluation protocols is a stated limitation. Most benchmarks (like EMMA) test standard prompts, but adversarial red-teaming (RACE) reveals that these models fail under attack, indicating that current metrics overestimate safety [3, 5, 14].
4.  **Methodological Divide:** There is a clear divide between naive fine-tuning (which is unstable and prone to revival) and mathematically grounded subspace projection (which is more robust but complex). The evidence suggests that only the latter approaches (e.g., SNCE, HAC) show promise for stable erasure, but even they are not immune to revival under specific conditions [1, 3, 11].

## Slide Implications

*   **Slide 1: The Illusion of Erasure:** Current unlearning methods often only sever text-image links, not visual knowledge. Evidence: TINA attack regenerates content via latent noise [9].
*   **Slide 2: Concept Revival is Systemic:** "Concept revival" is a fundamental limitation, not an edge case. Mapping-based methods (UCE, MACE) redirect rather than erase, allowing resurfacing after unrelated fine-tuning [3, 5].
*   **Slide 3: Adversarial Vulnerability:** Pruning and mapping-based unlearning are vulnerable to adversarial recovery. Correct neuron signs can boost revival performance [13].
*   **Slide 4: The Defense Gap:** Robust defenses (AdvUnlearn, TiCo) exist but focus on mitigation. Certified unlearning remains elusive. Frameworks like RACE highlight the need for adversarial evaluation [5, 17].
*   **Slide 5: Future Directions:** Move from text-conditioning suppression to subspace projection and hyperbolic alignment. Need for grounded evaluation protocols that include adversarial red-teaming [1, 3, 11].
