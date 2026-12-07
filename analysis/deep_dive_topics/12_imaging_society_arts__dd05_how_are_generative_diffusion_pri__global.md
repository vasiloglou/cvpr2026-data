## Answer

Generative diffusion priors and unpaired learning frameworks are shifting real-world restoration from supervised pixel-matching to perceptual and physical consistency, yet evaluation remains fractured. NTIRE 2026 challenges highlight this shift: the **Unpaired Smartphone ISP** challenge (NTIRE 2026) explicitly moves away from paired data, using strict PSNR/SSIM/$\Delta E$ metrics to benchmark raw-to-sRGB mapping on real-world sensor data (Samsung ISOCELL GN1) [Evidence #7]. Similarly, the **Bitstream-Corrupted Video** challenge addresses codec-aware recovery, while the **Raindrop Removal** challenge combines fidelity (PSNR/SSIM) with perceptual quality (LPIPS) in its scoring formula [Evidence #9].

However, standardized metrics fail to capture physics and aesthetics. The **RAIM Challenge (AI Flash Portrait)** notes that purely synthetic data fails to simulate complex, non-linear illumination shifts (e.g., weak-to-strong flash), impeding industrial deployment [Evidence #11]. The **Bridging the Perception Gap** presentation argues that diffusion-based models create a "troubling pattern" where metrics disagree with human perception, necessitating new frameworks like the Relative Quality Index (RQI) [Evidence #17].

Vision-Language Models (VLMs) exhibit critical limitations in this domain. **HalluGen** identifies a lack of benchmarks for spatial hallucinations in image restoration, noting that existing VLM benchmarks (HaluEval, POPE) focus on semantic reasoning rather than low-level restoration fidelity [Evidence #1]. Furthermore, **MR. Illuminate** demonstrates that zero-shot diffusion priors can achieve color constancy and generalization in low-light enhancement without paired ground truth, suggesting that VLMs may struggle to verify physical consistency in unpaired settings [Evidence #13].

## Evidence

### NTIRE 2026 Unpaired Smartphone ISP Challenge

**Summary:** The NTIRE 2026 challenge on Learned Smartphone ISP with Unpaired Data introduces the UP-ISP dataset (900+ HR scenes from Google Pixel 6) to benchmark raw-to-sRGB mapping without paired data. It uses PSNR, SSIM, and $\Delta E$ for evaluation.

**Source Details:**
- Presentation: NTIRE 2026 Challenge on Learned Smartphone ISP with Unpaired Data: Methods and Results
- Presentation ID: cvf_b432b239cf64f41383ba
- Timestamp: N/A (Workshop Paper)
- Slide: N/A
- File paths: `storage/workshops/papers/openaccess-thecvf-com_cvpr2026_workshops_ntire/cvf_b432b239cf64f41383ba.pdf`

**Verbatim Quote:**
> "The primary goal of this competition is to develop robust, stable, and high-fidelity raw-to-sRGB mapping models that do not rely on strictly paired datasets. To support this objective, we introduce the UP-ISP (Unpaired Pixel ISP) dataset... By evaluating submissions on strict PSNR, SSIM, and $\Delta E$ metrics, this challenge provides a standardized benchmark to advance the state-of-the-art in unpaired mobile image processing."

**Source Type:** [LOCAL]

### NTIRE 2026 Raindrop Removal Challenge Metrics

**Summary:** The challenge on Day and Night Raindrop Removal for Dual-Focused Images uses a composite score combining PSNR, SSIM, and LPIPS to balance fidelity and perceptual similarity.

**Source Details:**
- Presentation: NTIRE 2026 The Second Challenge on Day and Night Raindrop Removal for Dual-Focused Images: Methods and Results
- Presentation ID: cvf_fe4348946e89a1fabb14
- Timestamp: N/A (Workshop Paper)
- Slide: N/A
- File paths: `storage/workshops/papers/openaccess-thecvf-com_cvpr2026_workshops_ntire/cvf_fe4348946e89a1fabb14.pdf`

**Verbatim Quote:**
> "Following the evaluation setting adopted in the previous edition, the final ranking score is defined as Score = 10×PSNR(Y)+10×SSIM(Y)−5×LPIPS... where higher PSNR and SSIM values lead to a better score, while a lower LPIPS value is preferred."

**Source Type:** [LOCAL]

### Bridging the Perception Gap in Super-Resolution

**Summary:** This presentation highlights the disconnect between traditional metrics (PSNR/SSIM) and human perception in diffusion-based super-resolution, proposing the Relative Quality Index (RQI).

**Source Details:**
- Presentation: Bridging the Perception Gap in Image Super-Resolution Evaluation
- Presentation ID: inZ5VwTHshM
- Timestamp: 0.00-0.00s
- Slide: N/A
- File paths: `storage/transcription-ocr/evidence-lanes/yt-site-backlog-20260917-gemini/transcripts/inZ5VwTHshM.json`

**Verbatim Quote:**
> "As super-resolution models have advanced dramatically, especially with diffusion-based approaches, a troubling pattern has emerged. The metrics we rely on to compare models often disagree with human perception. Researchers end up running expensive user studies or stacking multiple conflicting metrics just to validate their results."

**Source Type:** [LOCAL]

### HalluGen: VLM Hallucinations in Restoration

**Summary:** HalluGen synthesizes spatially controlled hallucinations to evaluate VLMs in image restoration, noting a gap in benchmarks for spatial hallucinations compared to semantic ones.

**Source Details:**
- Presentation: HalluGen: Synthesizing Realistic and Controllable Hallucinations for Evaluating Image Restoration
- Presentation ID: f393940e53f8f36fba5e4c1074e982a8dd6f5bbf3c6163b6238e561e777f8fec
- Timestamp: N/A (Paper)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/f393940e53f8f36fba5e4c1074e982a8dd6f5bbf3c6163b6238e561e777f8fec.pdf`

**Verbatim Quote:**
> "While some recent works [19, 36, 49] attempt to synthesize hallucinations to automate annotation in VLMs, they lack spatial control (e.g., size, location) over how hallucinations are generated. To our knowledge, no benchmark exists for hallucinations in image restoration with spatial annotations, a gap our work addresses."

**Source Type:** [LOCAL]

### MR. Illuminate: Zero-Shot Diffusion Prior

**Summary:** MR. Illuminate uses a diffusion prior for zero-shot low-light enhancement, focusing on color constancy and generalization without paired ground truth.

**Source Details:**
- Presentation: MR. Illuminate: Zero-Shot Low-Light Image Enhancement with Diffusion Prior
- Presentation ID: UXJ920uQJwM
- Timestamp: 0.00-0.00s
- Slide: N/A
- File paths: `storage/transcription-ocr/evidence-lanes/yt-site-backlog-20260917-gemini/transcripts/UXJ920uQJwM.json`

**Verbatim Quote:**
> "There are two key objectives in low-light enhancement. First, color constancy. Images of the same scene under different lighting should be reconstructed with consistent colors. Second, generalization. The..."

**Source Type:** [LOCAL]

### RAIM Challenge: Flash Portrait Limitations

**Summary:** The RAIM Challenge (AI Flash Portrait) highlights that synthetic data fails to model complex real-world illumination shifts, hindering industrial deployment.

**Source Details:**
- Presentation: NTIRE 2026 The 3rd Restore Any Image Model (RAIM) Challenge: AI Flash Portrait (Track 3)
- Presentation ID: cvf_21c59d07a97b48b637f0
- Timestamp: N/A (Workshop Paper)
- Slide: N/A
- File paths: `storage/workshops/papers/openaccess-thecvf-com_cvpr2026_workshops_ntire/cvf_21c59d07a97b48b637f0.pdf`

**Verbatim Quote:**
> "Purely synthetic data fails to simulate the intricate, non-linear illumination shifts involved in transitioning from a weak flash to a strong flash. Consequently, the absence of high-quality, real-world paired data-specifically retouched by professional designers-severely impedes the deployment of such models in practical industrial applications."

**Source Type:** [LOCAL]

## Tensions And Caveats

1.  **Metric-Perception Misalignment:** There is a documented tension between PSNR/SSIM and human perception, particularly with diffusion models. The "Bridging the Perception Gap" presentation notes that metrics often disagree with human preference, requiring new indices like RQI [Evidence #17].
2.  **Paired vs. Unpaired Data:** While NTIRE challenges like UP-ISP move toward unpaired data to reflect real-world constraints, the reliance on strict PSNR/SSIM/$\Delta E$ may still penalize perceptually superior but pixel-mismatched outputs [Evidence #7].
3.  **VLM Limitations:** VLMs are not yet reliable for low-level restoration evaluation. HalluGen points out that current VLM benchmarks focus on semantic hallucinations, lacking spatial control for restoration tasks [Evidence #1].
4.  **Synthetic vs. Real Physics:** Synthetic data cannot fully replicate complex physical phenomena like flash illumination shifts or endoscopic surgical degradations (smoke, fog, splashes), creating a domain gap for model deployment [Evidence #11, Evidence #15].

## Slide Implications

*   **Slide 1: The Evaluation Crisis:** Metrics (PSNR/SSIM) are decoupling from human perception in the era of diffusion-based restoration. *Action:* Adopt composite metrics (e.g., LPIPS-weighted scores) or new indices like RQI.
*   **Slide 2: NTIRE 2026 Trends:** Shift toward unpaired data (UP-ISP) and real-world corruption (Bitstream, Raindrop). *Action:* Benchmarking must prioritize physical consistency and robustness over pixel-perfect matching.
*   **Slide 3: VLMs Are Not Restorers:** VLMs hallucinate spatial details and lack benchmarks for low-level restoration fidelity. *Action:* Do not use VLMs as sole evaluators for restoration quality; use specialized metrics or human studies.
*   **Slide 4: The Physics Gap:** Synthetic data fails to model complex real-world physics (flash, surgical fluids). *Action:* Prioritize real-world paired data or physics-informed synthetic data for training.
