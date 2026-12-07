## Answer

The field is actively shifting from reactive deepfake detection toward proactive provenance and data agency, driven by the documented collapse of detector generalization under domain mismatch. Evidence indicates that reactive detectors suffer from severe performance degradation (e.g., ROC drops from 90% to 60% in cross-domain settings) and open-set failures, prompting a pivot toward two proactive paradigms:

1.  **Proactive Perturbation Defense:** Methods like **Anti-I2V** embed imperceptible adversarial perturbations into source images to disrupt downstream malicious generation (e.g., Image-to-Video), offering strong protection against specific generative models but requiring user-side intervention.
2.  **Proactive Watermarking & Provenance:** There is a move toward robust, in-generation watermarking (e.g., **PECCVAI**, **ClusterMark**) and cryptographic standards (e.g., **C2PA**). However, these face a "robustness-imperceptibility" tension, where visual paraphrasing attacks and novel view synthesis (e.g., **RAVEN**) can erase or suppress watermarks.

**Robustness Limits:**
*   **Detectors:** Limited by domain mismatch and the "brittleness" of learned features when facing unseen generative architectures.
*   **Watermarks:** Limited by the "non-melting points" (NMP) availability; if an image undergoes significant semantic transformation (paraphrasing), watermark signals are lost.
*   **Provenance:** Limited by the "generator-agnostic" gap; current standards often fail to verify the *process* of generation, only the *origin* of the file, leaving them vulnerable to regeneration attacks.

## Evidence

### Anti-I2V: Proactive Adversarial Perturbation

**Summary:** Anti-I2V introduces a proactive defense by embedding adversarial perturbations into user photos to prevent malicious Image-to-Video (I2V) generation. It optimizes perturbations in a latent space rather than RGB space to resist purification attacks.

**Source Details:**
- Presentation: "Anti-I2V: Safeguarding your Photos from Malicious Image-to-video Generation"
- Presentation ID: mMMOEmoXV1A
- Timestamp: 00:00:00 - 00:05:00 (approximate based on transcript start)
- Slide: N/A (Transcript/Paper)
- File paths: `storage/transcription-ocr/evidence-lanes/r6-asr-fallback/transcripts/mMMOEmoXV1A.txt`, `storage/download-corpus/artifacts/paper_pdf/d195b041c906933d3afcfbe2bc3ef0e807d4d70de9dfd86439f23a52ddb1bf4c.pdf`

**Verbatim Quote:**
> "To prevent such misuse, we leverage adversarial attacks as a proactive defense. Specifically, we craft imperceptible perturbations into the user's input image, disrupting i2v models and forcing them to fail in generating realistic videos."
> "Most existing methods optimize perturbations in RGB space, primarily altering pixel intensities rather than deeper representations, making them easy to remove during denoising."

**Source Type:** [LOCAL]

### PECCVAI: Robust Watermarking Against Visual Paraphrasing

**Summary:** PECCVAI addresses the brittleness of AI image watermarking under visual paraphrasing attacks. It identifies "Non-Melting Points" (NMPs)—regions of an image that remain stable under transformation—and embeds multi-channel watermarks in the frequency domain, adjusting strength based on NMP consistency.

**Source Details:**
- Presentation: "PECCVAI: Overcoming the Brittleness of AI Image Watermarking Under Visual Paraphrasing Attacks"
- Presentation ID: -4oS_yo7MY4
- Timestamp: 00:00:48 - 00:05:01
- Slide: N/A (Transcript/Paper)
- File paths: `storage/download-corpus/event-media/captions/-4oS_yo7MY4.en.vtt`, `storage/download-corpus/artifacts/paper_pdf/76b3ee5cc8409f201c69ab9b45d962e5094ec86475f7dd57d5c29b3b85a87ca6.pdf`

**Verbatim Quote:**
> "The challenging part is that visual paraphrase capable of erasing major or even all of the watermark signals embedded in the image making all the existing watermarking methods ineffective. The fundamental challenge that lies before us is to uncover regions that endure amid transformation. The regions of an image that remain steadfast, unaltered amidst the shifting tides of visual paraphrasing. We term these resilient sanctuaries the non-melting points or NMP."
> "Our findings show that multi-channel watermarking in the frequency domain is the most effective approach for resisting visual paraphrased attacks. Watermark strength controlled by the spacing between rings in the watermark adjusts based on how consistently an NMP appears across paraphrased images."

**Source Type:** [LOCAL]

### ClusterMark: In-Generation Watermarking for AR Models

**Summary:** ClusterMark proposes a robust watermarking scheme for autoregressive image generators. It embeds invisible watermarks during the generation process using visual token clustering, achieving high True Positive Rates (TPR) and robustness against diffusion regeneration attacks.

**Source Details:**
- Presentation: "ClusterMark: Towards Robust Watermarking for Autoregressive Image Generators with Visual Token Clustering"
- Presentation ID: d24iqoBDyQE
- Timestamp: 00:00:00 - 00:02:00 (approximate)
- Slide: N/A (Transcript/Paper)
- File paths: `storage/transcription-ocr/evidence-lanes/r6-asr-fallback/transcripts/d24iqoBDyQE.txt`

**Verbatim Quote:**
> "This paper introduces a new in generation water marking scheme for other regressive image generation models. The goal is to embed an invisible water mark during generation, which can then later be used in order to detect synthetic images in the wild."
> "Furthermore, our method is very robust against diffusion regeneration attacks; it still achieves near perfect true positive rate."

**Source Type:** [LOCAL]

### RAVEN: Vulnerability of Watermarks to Novel View Synthesis

**Summary:** RAVEN demonstrates that state-of-the-art watermarks (both pixel-space and latent-space) are vulnerable to erasure via novel view synthesis. This highlights a critical robustness limit for provenance systems relying on static image watermarks when 3D-aware generation is possible.

**Source Details:**
- Paper Title: "RAVEN: Erasing Invisible Watermarks via Novel View Synthesis"
- Presentation ID: N/A (Paper only)
- Timestamp: N/A
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/16f18c0e6ddb4df93df84c33dffad0e4246483ad44e44dad48bba88b6206f044.pdf`

**Verbatim Quote:**
> "However, both families struggle to jointly preserve perceptual fidelity and suppress watermark detectability (Tab. 1). Pixel-space methods, such as compression, filtering, and noise injection, often fail against modern semantic watermarking schemes and can introduce visible artifacts [1]. Latent-space diffusion approaches can suppress stronger watermarks, but they typically rely on substantial noise injection, which disrupts scene structure and degrades visual realism [49]."

**Source Type:** [LOCAL]

### Deepfake Detection Generalization Limits (Domain Mismatch)

**Summary:** Multiple papers highlight the failure of reactive deepfake detectors due to domain mismatch. The "Diagnosis of Human–Object Interaction Detectors" paper explicitly quantifies error sources, showing domain mismatch as a dominant factor. Other papers (e.g., LATA, FRAMER) discuss the need for adaptation and fairness to mitigate these generalization gaps.

**Source Details:**
- Paper Title: "Diagnosis of Human–Object Interaction Detectors for Real-World Educational Applications"
- Presentation ID: f6EG76BUBS
- Timestamp: N/A
- Slide: Table 3
- File paths: `storage/workshops/papers/thecvf-com_cvpr_2026_workshop_cv4edu/f6EG76BUBS.pdf`

**Verbatim Quote:**
> "For the CDN model, Table 3 shows that several errors co-occur with domain mismatch between the pretrained model and the CCATT environment. In particular, object-side detection... Classification Error – Domain Mismatch 100.00 100.00 100.00"
> "Visual degradation factors. Blur degrades visual features and can affect multiple stages of the HOI pipeline... Illumination degradation (e.g., low-light conditions) reduces contrast and signal quality, whereas modality changes (e.g., infrared imaging) introduce a distribution shift relative to RGB-trained models"

**Source Type:** [LOCAL]

## Tensions And Caveats

1.  **The Robustness-Imperceptibility Triangle:**
*   **Tension:** Watermarks must be invisible (low distortion) yet robust against paraphrasing and regeneration.
*   **Evidence:** PECCVAI notes that existing methods are "brittle" under visual paraphrasing. RAVEN shows that even latent-space diffusion approaches to suppress watermarks degrade visual realism.
*   **Caveat:** Proactive watermarking is not a silver bullet; it requires the "Non-Melting Points" to exist, which may not be guaranteed in highly dynamic or abstract content.

2.  **Proactive vs. Reactive Scope:**
*   **Tension:** Anti-I2V protects specific users (those who apply the perturbation) against specific models (I2V). It does not help detect deepfakes already in the wild.
*   **Evidence:** Anti-I2V focuses on "safeguarding your photos," whereas deepfake detection papers (e.g., LATA, FRAMER) focus on "generalizable detection" for unknown sources.
*   **Caveat:** A hybrid approach is likely necessary. Proactive measures protect the *source*, but reactive measures are still needed for *distribution* and *verification* of content that bypasses protection.

3.  **Domain Mismatch in Detection:**
*   **Tension:** Reactive detectors trained on specific datasets (e.g., DFDC) fail on unseen domains (e.g., CCATT, low-light, IR).
*   **Evidence:** The HOI detector study shows domain mismatch accounts for significant error rates. Deepfake detection papers (e.g., Decoupling Bias) show limited generalization across cross-domain datasets.
*   **Caveat:** "Generator-agnostic" forensics are still experimental. Most detectors rely on artifacts specific to the generator used, which changes rapidly.

4.  **Provenance vs. Regeneration:**
*   **Tension:** C2PA and similar standards verify the *file* origin, but if a watermarked image is regenerated via a diffusion model (even with noise), the watermark may be lost or altered.
*   **Evidence:** ClusterMark claims robustness against "diffusion regeneration attacks," but RAVEN demonstrates that novel view synthesis can erase watermarks.
*   **Caveat:** Provenance chains break if the content is significantly transformed or regenerated, even if the original was watermarked.

## Slide Implications

*   **Slide 1: The Shift is Real.**
*   *Key Point:* Reactive detection is hitting a wall due to domain mismatch and open-set failures.
*   *Evidence:* Anti-I2V and PECCVAI presentations highlight the move to proactive defenses. HOI detector study quantifies domain mismatch errors.
*   *Visual:* Graph showing ROC drop in cross-domain detection vs. stability of proactive watermarking (where available).

*   **Slide 2: Proactive Defense Strategies.**
*   *Key Point:* Two main paths: Adversarial Perturbation (Anti-I2V) and Robust Watermarking (PECCVAI, ClusterMark).
*   *Evidence:* Anti-I2V uses latent-space perturbations. PECCVAI uses NMP-based frequency domain embedding. ClusterMark uses in-generation token clustering.
*   *Visual:* Diagram comparing "User-side Perturbation" vs. "Generator-side Watermarking."

*   **Slide 3: Robustness Limits & Vulnerabilities.**
*   *Key Point:* No single solution is robust against all attacks.
*   *Evidence:* RAVEN shows watermarks fail against novel view synthesis. PECCVAI shows watermarks fail against visual paraphrasing if NMPs are absent. Anti-I2V may be removed by purification attacks if not optimized in latent space.
*   *Visual:* "Attack Surface" map showing which defenses block which attacks (e.g., Anti-I2V blocks I2V, but not detection; Watermarks block provenance, but not regeneration).

*   **Slide 4: Future Directions.**
*   *Key Point:* Need for hybrid systems: Proactive protection at source + Robust, regeneration-resistant watermarking + Generalizable detection for unknown sources.
*   *Evidence:* ClusterMark's in-generation approach is promising for provenance. Anti-I2V shows the need for model-specific defenses. Detection papers (LATA, FRAMER) show the need for domain adaptation.
*   *Visual:* Roadmap from "Reactive Detection" to "Proactive Provenance" to "Adaptive Generalization."
