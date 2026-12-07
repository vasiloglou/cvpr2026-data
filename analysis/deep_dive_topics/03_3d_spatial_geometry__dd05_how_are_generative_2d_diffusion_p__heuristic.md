## Answer

Generative 2D diffusion priors and novel sensor modalities extend 3D reconstruction in sparse-view and extreme conditions by decoupling geometric fidelity from texture synthesis, while event-based and radar sensors bypass optical limitations.

**1. Generative Priors (FaithFusion, Pantheon360):**
Generative models fill sparse-view gaps by distinguishing between "known" geometry and "unknown" texture. **FaithFusion** uses pixel-wise Expected Information Gain (EIG) to guide diffusion only in under-constrained regions, preventing hallucination in high-confidence areas [EVIDENCE #5, #20, #22]. **Pantheon360** uses latent fusion to ensure global geometric consistency when chaining sparse street-view segments [EVIDENCE #32].

**2. Novel Sensors (E2EGS, Lunar LNEM):**
Non-optical sensors provide data where cameras fail. **E2EGS** achieves pose-free 3D reconstruction from event streams by extracting geometric edge cues, eliminating dependency on pre-trained depth or pose tracking [EVIDENCE #17]. **Lunar LNEM** addresses sparse orbital imagery by using orbit-augmented geometric consistency and shadow modeling to reduce multi-view inconsistency, though it risks overfitting in two-view sites [EVIDENCE #1, #2, #7, #11].

**3. Hallucination & Bias Control:**
Risks are mitigated by enforcing **geometric consistency** as a hard constraint. **FaithFusion** avoids "over-restoration" by restricting diffusion to low-information pixels [EVIDENCE #5]. **CAMEO** aligns multi-view diffusion attention maps with geometric correspondences to prevent structural distortion [EVIDENCE #28]. **ReDirector** uses Rotary Camera Encoding (RoCE) to maintain geometric consistency in long-video retakes [EVIDENCE #9, #10].

## Evidence

### FaithFusion: Harmonizing Reconstruction and Generation

**Summary:** A plug-and-play framework that solves the trade-off between 3D reconstruction (geometry) and generation (texture) using pixel-wise Expected Information Gain (EIG). It guides diffusion to generate only where 3DGS is under-constrained, avoiding hallucination in known regions.

**Source Details:**
- Presentation: "FaithFusion: Harmonizing Reconstruction and Generation via Pixel-wise Information Gain"
- Presentation ID: 90tw3WxLorU
- Timestamp: 0.00-0.00s
- Type: [LOCAL]

**Verbatim Quote:**
> "FaithFusion changes this by using pixel-wise expected information gain as a unified guide. It tells diffusion exactly where to generate and 3DGS exactly where to learn, resulting in state-of-the-art performance with zero overhead."

**Source Details:**
- Presentation: "FaithFusion: Harmonizing Reconstruction and Generation via Pixel-wise Information Gain"
- Presentation ID: 90tw3WxLorU
- Timestamp: 0.00-0.00s
- Type: [LOCAL]

**Verbatim Quote:**
> "Unlike every competing approach, FaithFusion achieves this without relying on any external priors such as LiDAR, HD maps, or 3D bounding boxes, and requires no changes to the underlying 3DGS architecture. Qualitative results clearly demonstrate that FaithFusion preserves the original geometric structure of the scene and seamlessly completes missing regions, completely avoiding the semantic..."

**Source Details:**
- Paper: "FaithFusion: Harmonizing Reconstruction and Generation via Pixel-wise Information Gain"
- Presentation ID: 36a944e1ac49f068958dbc40c266de8d468343dc534b17762b64b80ff87
- Slide: N/A (PDF Page 6)
- Type: [LOCAL]

**Verbatim Quote:**
> "The normalized EIG map is used as a pixel-level weight matrix λ EIG to modulate the image loss, so that 3DGS focuses optimization on the regions with the highest information gain (i.e., the most under-constrained areas)"

### E2EGS: Event-Based 3D Reconstruction

**Summary:** A pose-free 3D reconstruction method using event cameras. It extracts geometric edge cues from event streams to stabilize trajectory estimation and reconstruct scene geometry without external pose tracking or pre-trained depth models.

**Source Details:**
- Presentation: "E2EGS: Event-to-Edge Gaussian Splatting for Pose-Free 3D Reconstruction"
- Presentation ID: 6oWVDy8yygI
- Timestamp: 354.84-414.56s
- Type: [LOCAL]

**Verbatim Quote:**
> "In conclusion, E2EGS establishes a fully pose-free paradigm for event-based 3D reconstruction. By explicitly extracting and utilizing geometric edge cues from event streams, we achieve superior trajectory accuracy and high-quality scene reconstruction, completely eliminating the dependency on pre-trained depth"

### Lunar Neural Elevation Model (LNEM) & Geometric Consistency

**Summary:** Addresses sparse-view reconstruction in lunar imagery using orbit-augmented geometric consistency. It demonstrates that geometric consistency terms reduce error in multi-view scenarios but can cause overfitting in two-view sites.

**Source Details:**
- Paper: "Orbit-Augmented Geometric Consistency for Lunar Neural Elevation Model"
- Presentation ID: SIlCWXhqAv
- Slide: N/A (PDF Page 0)
- Type: [LOCAL]

**Verbatim Quote:**
> "Reconstructing high-resolution lunar digital elevation models (DEMs) from sparse orbital imagery remains challenging due to limited viewpoint diversity and strong illumination variations. We present an extension of the Lunar Neural Elevation Model (LNEM) that incorporates orbit-aware data augmentation and multi-orbit geometric consistency, improving reconstruction robustness under sparse-view conditions."

**Source Details:**
- Paper: "LNEM: Lunar Neural Elevation Model"
- Presentation ID: 532c3e0c18120d7d438ed70866d0379408079ea4b663a30509b2bed8c0cfd512
- Slide: N/A (PDF Page 7)
- Type: [LOCAL]

**Verbatim Quote:**
> "The only exception is Apollo 16, a two-view site where shadow modeling increases RMSE LOLA from 1.970 to 4.630m, suggesting overfitting due to insufficient multi-view constraints."

### CAMEO: Multi-View Diffusion Geometric Alignment

**Summary:** Aligns attention maps in multi-view diffusion models with geometric correspondences to ensure generated views maintain structural consistency with the reference view.

**Source Details:**
- Paper: "Correspondence-Attention Alignment for Multi-View Diffusion Models"
- Presentation ID: be83f221d8670cef5082fcb78148d786abeafdbc91601cc6e4a122c17f87490d
- Slide: N/A (PDF Page 0)
- Type: [LOCAL]

**Verbatim Quote:**
> "Our framework, CAMEO, aligns attention maps of the multi-view diffusion models with geometric correspondence. In experiments, CAMEO produces geomet..."

### Pantheon360: Sparse Street View Synthesis

**Summary:** Uses 3D-aware video diffusion to synthesize continuous navigation videos from sparse street-view data. Latent fusion mitigates geometric inconsistencies between sparse anchor frames.

**Source Details:**
- Paper: "Pantheon360: Taming Digital Twin Generation via 3D-Aware 360deg Video Diffusion"
- Presentation ID: d54c0ffd0851a4d5570b73042be812db52e4effa8072aaae961497005c7102cd
- Slide: N/A (PDF Page 7)
- Type: [LOCAL]

**Verbatim Quote:**
> "Our model’s strong convergence to anchor frames enables sequential chaining: the final frame of one segment serves as the anchor for the next, allowing indefinite trajectory extension with global geometric consistency."

## Tensions And Caveats

1.  **Generative Hallucination vs. Geometric Fidelity:**
*   **Tension:** Diffusion models excel at texture but break geometry; 3DGS preserves geometry but fails at novel views.
*   **Caveat:** FaithFusion mitigates this by restricting generation to "Under-Constrained Regions" (UCR) identified by EIG. However, if the EIG threshold is misconfigured, diffusion may hallucinate structures in high-confidence areas [EVIDENCE #23].
*   **Source:** FaithFusion [EVIDENCE #5, #23].

2.  **Sparse-View Overfitting:**
*   **Tension:** Geometric consistency constraints (e.g., shadow modeling in LNEM) improve multi-view consistency but can overfit when view diversity is extremely low.
*   **Caveat:** In two-view lunar sites (Apollo 16), geometric constraints increased error from 1.97m to 4.63m due to insufficient constraints to regularize the model [EVIDENCE #7, #11].
*   **Source:** Lunar LNEM [EVIDENCE #7, #11].

3.  **Pose Sensitivity in Sparse-View CT:**
*   **Tension:** Splat-based tomography is highly sensitive to pose errors in sparse-view settings.
*   **Caveat:** Mechanical misalignments (rotation/translation perturbations) cause streak artifacts that are more pronounced than in conventional methods, requiring robust perturbation modeling [EVIDENCE #29, #30].
*   **Source:** Revisiting Pose Sensitivity [EVIDENCE #29, #30].

4.  **Event Camera Noise and Edge Extraction:**
*   **Tension:** E2EGS relies on geometric edge cues from events.
*   **Caveat:** While pose-free, the quality of reconstruction is dependent on the "moderate ratio" of edge cues (0.1-0.3). Complex camera motions may still challenge the stability if edge extraction is noisy [EVIDENCE #17].
*   **Source:** E2EGS [EVIDENCE #17].

## Slide Implications

*   **Slide 1: The Generative-Geometric Trade-off**
*   *Visual:* FaithFusion pipeline showing EIG map (red=generate, blue=keep).
*   *Key Point:* "Diffusion only where 3DGS is uncertain."
*   *Source:* FaithFusion [EVIDENCE #5, #22].

*   **Slide 2: Beyond Optical Sensors**
*   *Visual:* E2EGS reconstruction from event stream vs. RGB.
*   *Key Point:* "Pose-free 3DGS from events. No depth prior needed."
*   *Source:* E2EGS [EVIDENCE #17].

*   **Slide 3: Sparse-View Risks**
*   *Visual:* Lunar DEM error maps (Apollo 15 vs. Apollo 16).
*   *Key Point:* "Geometric consistency helps multi-view, hurts two-view (overfitting)."
*   *Source:* Lunar LNEM [EVIDENCE #2, #7].

*   **Slide 4: Hallucination Control**
*   *Visual:* CAMEO attention alignment diagram.
*   *Key Point:* "Align diffusion attention with geometric correspondences to prevent structural drift."
*   *Source:* CAMEO [EVIDENCE #28].
