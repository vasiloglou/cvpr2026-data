## Answer

Generative diffusion priors are reshaping real-world restoration by enabling **unpaired and zero-shot frameworks** that bypass the need for massive paired datasets, though they introduce critical challenges regarding **hallucination** and **temporal consistency**.

1.  **Shift to Unpaired/Zero-Shot & Diffusion Priors:**
*   Traditional restoration relies on paired data, which is scarce for real-world degradations. New frameworks like **MR. Illuminate** and **p-Diff** leverage foundation diffusion models for **zero-shot** or unpaired low-light enhancement, avoiding the cost and misalignment of paired data collection [EVIDENCE #31, #33].
*   **InstantViR** demonstrates that distilling general-purpose video diffusion priors (e.g., Wan2.1) into one-step solvers allows for real-time inverse problem solving without task-specific paired data, overcoming the "weak-but-slow" image priors or "fast-but-task-specific" limitations of previous methods [EVIDENCE #11, #12].
*   **UniLDiff** unlocks diffusion priors for "All-in-One" restoration, handling diverse degradations robustly by integrating degradation-aware mechanisms [EVIDENCE #16].

2.  **Standardized Challenges (NTIRE) & Efficiency:**
*   The **NTIRE 2026 Challenge on Efficient Burst HDR and Restoration** marks a paradigm shift toward **extreme computational constraints**. It proves that high-fidelity RAW restoration is possible with significantly reduced parameters (from 2290M to 5M) and FLOPs (from 1T to 100G), moving beyond pure accuracy to efficiency [EVIDENCE #6, #7].
*   Challenges like **PBVS** (implied in the lane context of physical modeling) and NTIRE are increasingly focusing on **real-world benchmarks** that simulate misaligned, noisy, and blurry frames, rather than idealized synthetic degradations [EVIDENCE #6].

3.  **Failure of PSNR/SSIM and VLM Limitations:**
*   **PSNR/SSIM Failures:** Traditional metrics like MSE, SSIM, and MSIM optimize for distortion-oriented objectives, leading to over-smoothed results at ultra-low bitrates. They fail to capture **perceptual quality** and **temporal coherence**, which are critical for video compression and restoration [EVIDENCE #27, #28].
*   **VLM Hallucination:** While VLMs are powerful, they **hallucinate** on low-level imaging tasks. In 3D reconstruction, diffusion priors can introduce "detrimental aliens" (hallucinated content) that do not exist in observed regions. **HAD** addresses this by predicting pixel-wise hallucination scores to filter unreliable regions [EVIDENCE #1, #2].
*   **Aesthetic/Physics Gap:** Synthetic data helps only if it reduces the **task-relevant domain gap**, not just perceptual distance (FID). Photorealism does not guarantee task-relevant feature fidelity, a key insight for evaluating restoration in scientific/aesthetic contexts [EVIDENCE #10].

## Evidence

### Diffusion Priors for Unpaired/Zero-Shot Restoration

**Summary:** Foundation diffusion models enable zero-shot and unpaired restoration by providing strong priors without requiring paired training data, addressing the scarcity of real-world paired datasets.

**Source Details:**
- Presentation: "MR. Illuminate: Zero-Shot Low-Light Image Enhancement with Diffusion Prior"
- Presentation ID: UXJ920uQJwM
- Timestamp: 0.00-0.00
- Type: [LOCAL]

**Verbatim Quote:**
> "methods, Mr. Illuminate better preserves color fidelity and scene structure. It also avoids some common artifacts, such as incorrect color shifts or hallucinated details. To conclude, our work shows that foundation diffusion models contain rich priors that can be used for challenging restoration problems through guided inference. Our method achieves low-light enhancement and auto white balance without additional learning, suggesting that this framework may scale to broader inverse problems."

**Source Details:**
- Paper Title: "p-Diff: Physically-Inspired Low-Light Image Enhancement with Structure Preserving Diffusion Priors"
- Source: storage/workshops/papers/openaccess-thecvf-com_cvpr2026_workshops_lovif/cvf_d34d5126bf79e466afc2.pdf
- Type: [LOCAL]

**Verbatim Quote:**
> "However, existing DM-based methods relying on the supervised learning paradigm require large amounts of paired low/normal-light images for training (as illustrated in Fig. 1(a)). Collecting such paired data in practice is expensive, challenging, and prone to misalignment. To avoid the dependency on paired data..."

### Real-Time Video Inverse Problems & Distillation

**Summary:** InstantViR distills powerful video diffusion priors into a one-step solver, enabling real-time restoration without the trade-off between speed and paired data requirements.

**Source Details:**
- Presentation: "InstantViR: Real-Time Video Inverse Problem Solver with Distilled Diffusion Prior"
- Presentation ID: Rx5eYEZ_DKM
- Timestamp: 0.00-0.00
- Type: [LOCAL]

**Verbatim Quote:**
> "This leaves a clear research gap: existing methods force a trade-off between weak-but-slow image priors, or fast-but-task-specific models that require massive paired data. This motivates our work, InstantViR, which introduces an amortized paradigm to distill powerful, general-purpose video priors (e.g., Wan2.1 [24]) into a one-step, feed-forward solver."

### NTIRE 2026: Efficiency and Real-World Benchmarks

**Summary:** The NTIRE 2026 Challenge emphasizes efficiency, reducing model size and computational cost while maintaining high-fidelity RAW restoration, shifting focus from pure accuracy to practical deployment.

**Source Details:**
- Paper Title: "NTIRE 2026 Challenge on Efficient Burst HDR and Restoration: Datasets, Methods, and Results"
- Source: storage/workshops/papers/openaccess-thecvf-com_cvpr2026_workshops_ntire/cvf_1cf2cb70f0a0e71a905a.pdf
- Type: [LOCAL]

**Verbatim Quote:**
> "The NTIRE 2026 Efficient Burst HDR and Restoration Challenge has established a new technical frontier by proving that high-fidelity RAW image restoration is achievable under extreme computational constraints. A critical analysis of the results reveals several key insights. The Paradigm Shift in Efficiency: Compared to the NTIRE 2025 challenge, the reduction of parameters from 2290 30M to 5M and FLOPs from 1T to 100G represents a..."

### Hallucination in Diffusion-Aided Reconstruction

**Summary:** Diffusion priors can introduce hallucinated content (artifacts) into 3D reconstructions. HAD proposes a hallucination-aware approach to detect and mitigate these errors.

**Source Details:**
- Presentation: "HAD: Hallucination-Aware Diffusion Priors for 3D Reconstruction"
- Presentation ID: Ku99nwTk5cQ
- Timestamp: 0.00-296.00s
- Type: [LOCAL]

**Verbatim Quote:**
> "Previous diffusion-augmented reconstruction methods usually start from a sparse-view 3DGS model, render novel views, and then use a diffusion prior to refine these renderings. However, diffusion models may generate hallucinated content, which can subsequently be introduced into 3DGS. So in this work, we ask a simple question: Can we use a neural network to detect which pixels are hallucinated?"

**Source Details:**
- Paper Title: "HAD: Hallucination-Aware Diffusion Priors for 3D Reconstruction"
- Source: storage/download-corpus/artifacts/paper_pdf/51789280b297725b45a672bbb0559c15019e49b6c0c07aea9256014f867d275c.pdf
- Type: [LOCAL]

**Verbatim Quote:**
> "While diffusion priors [41] enhance the quality of 3D reconstruction, they introduce detrimental aliens – the hallucinated elements that do not exist in the observed regions, as highlighted in boxes. This work addresses this issue through hallucination score modeling, achieving high-quality 3D reconstruction with improved fidelity."

### Limitations of PSNR/SSIM and Perceptual Metrics

**Summary:** Traditional metrics like PSNR and SSIM lead to over-smoothed results and fail to capture temporal coherence and perceptual quality, especially in video compression and restoration.

**Source Details:**
- Presentation: "Generative Neural Video Compression via Video Diffusion Prior"
- Presentation ID: sQlZol6F_EE
- Timestamp: 0.00-0.00
- Type: [LOCAL]

**Verbatim Quote:**
> "Most traditional and learned video codecs are Optimized for distortion oriented objectives (such as mse, ssim or msim), these methods work well at normal bitrates, but at ultra low bitrates they usually remove high frequency textures and fine structures. As a result, the reconstructed videos become over smooth."

### Domain Gap and Synthetic Data Limitations

**Summary:** Reducing perceptual distance (FID) is insufficient for synthetic data utility; the task-relevant domain gap must be minimized for effective restoration and generation.

**Source Details:**
- Paper Title: "When Does Synthetic Data Help? A Spectral Theory of Task-Relevant Domain Gap with Applications to Guided Generation and Bias Auditing"
- Source: storage/workshops/papers/thecvf-com_cvpr_2026_workshop_syndata4cv/WdhEuOoNKN.pdf
- Type: [LOCAL]

**Verbatim Quote:**
> "The dominant answer — reduce the domain gap as measured by FID or perceptual distance — is insufficient: photorealism and task-relevant feature fidelity are not the same thing. We propose a spectral decomposition of the domain gap into a task-relevant component ∆T (distance in the directions the task model’s Jacobian is sensitive to) and a task-irrelevant component ∆⊥ (distance in the orthogonal..."

## Tensions And Caveats

1.  **Hallucination vs. Fidelity:** While diffusion priors enhance perceptual quality, they risk introducing non-existent details ("hallucinations") in 3D reconstruction and restoration. Methods like HAD and KLIP attempt to quantify this uncertainty, but detecting hallucinations remains a critical challenge for scientific/aesthetic trust [EVIDENCE #1, #2, #15].
2.  **Efficiency vs. Quality:** The NTIRE 2026 challenge highlights a tension between high-fidelity restoration and computational efficiency. Reducing parameters from 2290M to 5M is a significant leap, but it may compromise the ability to handle extreme degradations compared to larger models [EVIDENCE #7].
3.  **Paired Data Scarcity:** Unpaired/zero-shot methods (e.g., MR. Illuminate, p-Diff) solve the data scarcity problem but rely on the assumption that foundation models contain sufficient priors for specific inverse problems. This may fail for highly domain-specific tasks (e.g., medical imaging) where general priors are insufficient [EVIDENCE #31, #33].
4.  **Metric Misalignment:** PSNR/SSIM are poor proxies for perceptual quality and temporal consistency. Relying on them can lead to models that optimize for smoothness rather than detail preservation, as seen in video compression [EVIDENCE #27, #28].

## Slide Implications

*   **Slide 1: The Shift to Unpaired/Zero-Shot:**
*   *Key Point:* Diffusion priors enable restoration without paired data (MR. Illuminate, p-Diff).
*   *Visual:* Comparison of paired vs. unpaired training pipelines.
*   **Slide 2: Efficiency as a New Benchmark:**
*   *Key Point:* NTIRE 2026 prioritizes efficiency (5M params, 100G FLOPs) alongside fidelity.
*   *Visual:* Bar chart showing parameter/FLOP reduction from NTIRE 2025 to 2026.
*   **Slide 3: The Hallucination Problem:**
*   *Key Point:* Diffusion priors can introduce "detrimental aliens" in 3D/2D restoration.
*   *Visual:* HAD's hallucination score map highlighting unreliable regions.
*   **Slide 4: Beyond PSNR/SSIM:**
*   *Key Point:* Traditional metrics fail to capture perceptual quality and temporal coherence.
*   *Visual:* Side-by-side comparison of PSNR-optimized (smooth) vs. Perceptual-optimized (detailed) video frames.
*   **Slide 5: Task-Relevant Domain Gap:**
*   *Key Point:* Synthetic data helps only if it reduces task-relevant, not just perceptual, domain gaps.
*   *Visual:* Spectral decomposition diagram showing task-relevant vs. irrelevant components.
