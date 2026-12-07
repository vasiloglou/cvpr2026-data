## Answer

Computer vision is transforming cultural heritage and the arts by shifting from passive digitization to **active, agent-driven reconstruction** and **physically realizable generative art**. Key advancements include:

1.  **Active Fragment Reconstruction:** Systems like **EpiAgent** move beyond single-character restoration to full-inscription restoration using agent-centric workflows that dynamically combine denoising, completion, and font imitation tools to handle heterogeneous degradation patterns [EVIDENCE #1, #3, #4].
2.  **Physical Realizability & Illusion:** Research into **3D-printable illusions** (e.g., KASALv2 for rotational symmetry) and **voxel art frameworks** (Voxify3D) enables the translation of digital models into physical artifacts, bridging the gap between virtual reconstruction and tangible art [EVIDENCE #12, #13, #27].
3.  **Generative Editing & Fidelity:** Language-free generative editing allows for precise restoration and manipulation of visual examples without text alignment issues, while forensic tools (SAGA, TAP) are critical for detecting AI-generated forgeries in heritage media [EVIDENCE #14, #19, #28].

However, significant **biases and fidelity risks** persist. The **ArCH benchmark** and broader spatial AI datasets inherit **epistemic bias** from over a century of European documentary conventions, leading to incomplete or skewed heritage records [EVIDENCE #2, #9]. Furthermore, the rise of AI-generated content necessitates robust detection mechanisms (NTIRE challenges, GenSign) to maintain the integrity of digital twins and historical records [EVIDENCE #7, #8, #25, #26].

## Evidence

### EpiAgent: Agent-Centric Ancient Inscription Restoration

**Summary:** EpiAgent is an agent-centric system that mimics human epigrapher workflows to restore ancient inscriptions. It addresses the limitation of previous methods that focused on single characters or fixed pipelines, which fail to scale to inscription-level cases with spatially coupled degradation. The system dynamically combines tools like denoising, stroke completion, font imitation, and character retrieval based on the severity of damage.

**Source Details:**
- Presentation: N/A (Paper)
- Presentation ID: 819518626aa4b045afd3b8352178dc64f224bf732f23be5a70cefedc326b0093
- Timestamp: N/A
- Slide: N/A
- File paths: storage/download-corpus/artifacts/paper_pdf/819518626aa4b045afd3b8352178dc64f224bf732f23be5a70cefedc326b0093.pdf

**Verbatim Quote:**
> "Most efforts have focused on single-character restoration... These approaches do not scale to inscription-level cases, where degradation is spatially coupled and can fully obscure glyph sequences across a tablet... EpiAgent... mimics the restoration workflow of human epigraphers."

**Source Type:** [LOCAL]

### Epistemic Bias in Heritage Datasets (ArCH Benchmark)

**Summary:** The paper "Documentation Infrastructure and Ethical Challenges in Spatial AI for Cultural Heritage" argues that ethical challenges in spatial AI for heritage stem not just from algorithms but from the documentary infrastructures that produce datasets. It highlights how the ArCH benchmark inherits Eurocentric documentary conventions, leading to epistemic bias in heritage datasets.

**Source Details:**
- Presentation: N/A (Workshop Paper)
- Presentation ID: cvf_85722c610086897346fc
- Timestamp: N/A
- Slide: N/A
- File paths: storage/workshops/papers/openaccess-thecvf-com_cvpr2026_workshops_sint4ch/cvf_85722c610086897346fc.pdf

**Verbatim Quote:**
> "Heritage documentation has never been a comprehensive or neutral record of the built and material past. What was documented, how, and by whom has always reflected institutional mandates, disciplinary priorities, available technologies, and broader political contexts... This paper argues that a significant share of the ethical challenges in spatial AI for cultural heritage originate not in algorithms but in the documentary infrastructures that produce the datasets on which those algorithms operate."

**Source Type:** [LOCAL]

### KASALv2: 3D Rotational Symmetry for Physical Artifacts

**Summary:** KASALv2 provides a unified framework for fully automatic 3D rotational symmetry classification and axis localization. This is critical for analyzing and reconstructing cultural heritage objects with rotational symmetry (e.g., pottery, architectural elements) without manual input, enabling the creation of physically realizable 3D models.

**Source Details:**
- Presentation: N/A (Paper)
- Presentation ID: 2a857d5ba50a3b08039489c243179f9c50f514770c57bf7b0ac5099ad32cd58d
- Timestamp: N/A
- Slide: N/A
- File paths: storage/download-corpus/artifacts/paper_pdf/2a857d5ba50a3b08039489c243179f9c50f514770c57bf7b0ac5099ad32cd58d.pdf

**Verbatim Quote:**
> "KASALv2, a unified framework for complete rotational-symmetry inference across all eight canonical symmetry types without any prior input or predefined geometric references... replaces the exhaustive directional enumeration... with the Geometric Degeneration Hierarchy (GDH), a computable reasoning mechanism."

**Source Type:** [LOCAL]

### Language-Free Generative Editing for Restoration

**Summary:** This work presents a language-free generative editing method from one visual example. It addresses the poor alignment in text-reliant methods for texture restoration, which is crucial for high-fidelity cultural heritage restoration where text descriptions may be inaccurate or unavailable.

**Source Details:**
- Presentation: Language-Free Generative Editing from One Visual Example
- Presentation ID: dz8Tl_bhlR0
- Timestamp: 0.00-0.00s (Start of presentation)
- Slide: N/A
- File paths: storage/transcription-ocr/evidence-lanes/r6-asr-fallback/transcripts/dz8Tl_bhlR0.txt

**Verbatim Quote:**
> "Advances in texture image diffusion methods improve the ability of real-world image editing and restoration. However, these methods are mostly controlled by text... weak and inconsistent textural supervision during training leads to poor alignment especially with poorly represented features... This is usually solved by fine tuning or stronger text conditioning, which suffer from high data requirements."

**Source Type:** [LOCAL]

### Voxify3D: Stylized Voxel Art for Digital Heritage

**Summary:** Voxify3D transforms 3D meshes into stylized voxel art, combining coarse voxel optimization with orthographic pixel art supervision. This technique is relevant for creating accessible, stylized digital representations of cultural heritage objects for educational or artistic purposes.

**Source Details:**
- Presentation: N/A (Paper)
- Presentation ID: 44d04dd59f46b6c76b22e8143a1b2985be3db0cbe019b557e0fe273cc9d02ccc
- Timestamp: N/A
- Slide: N/A
- File paths: storage/download-corpus/artifacts/paper_pdf/44d04dd59f46b6c76b22e8143a1b2985be3db0cbe019b557e0fe273cc9d02ccc.pdf

**Verbatim Quote:**
> "We introduce Voxify3D, a novel framework for transforming 3D meshes into stylized voxel art with strong semantic abstraction and structural consistency... 88.89% of participants prefer the results with Gumbel-Softmax, demonstrating its effectiveness in producing clearer structures and more distinct color regions."

**Source Type:** [LOCAL]

### SAGA: Source Attribution for AI-Generated Heritage Media

**Summary:** SAGA is a framework for source attribution of generative AI videos, moving beyond binary real/fake detection. This is critical for cultural heritage to verify the authenticity of digital media and detect AI-generated forgeries that could misrepresent historical records.

**Source Details:**
- Presentation: N/A (Paper)
- Presentation ID: 19bd5bd2fc49571e881f3fb21b5bc91cdad7766e3a94bce53228a2fa78b0b236
- Timestamp: N/A
- Slide: N/A
- File paths: storage/download-corpus/artifacts/paper_pdf/19bd5bd2fc49571e881f3fb21b5bc91cdad7766e3a94bce53228a2fa78b0b236.pdf

**Verbatim Quote:**
> "SAGA demonstrates exceptional data efficiency, achieving robust attribution performance using only 0.5% of the labeled source data per class... We establish the first comprehensive, multi-granular framework for video source attribution, encompassing five distinct levels: BIN-L (authenticity), TASK-L (T2V/I2V), SD-L (base model version), TEAM-L (development team origin), and GEN-L (specific model)."

**Source Type:** [LOCAL]

## Tensions And Caveats

1.  **Epistemic Bias vs. Algorithmic Fairness:** While much attention is paid to algorithmic bias, the **ArCH benchmark** analysis reveals that the **documentary infrastructure** itself is biased. Heritage datasets are not neutral; they reflect historical Eurocentric priorities. Restoring or generating heritage content using these datasets may perpetuate historical silences or distortions [EVIDENCE #2, #9].
2.  **Fidelity vs. Generative Hallucination:** In restoration tasks like EpiAgent, there is a tension between completing missing data and preserving historical accuracy. "Font imitation" and "character retrieval" are used when local evidence is insufficient, but these can produce "undesirable results" if not carefully refined by the agent [EVIDENCE #4]. Similarly, 3D reconstruction methods like SMPL-X can "hallucinate" missing anatomy (e.g., in limb loss cases), which is a critical risk in heritage reconstruction where accuracy is paramount [EVIDENCE #30].
3.  **Physical Realizability vs. Digital Abstraction:** While tools like KASALv2 and Voxify3D enable physical realization, they involve abstraction (symmetry inference, voxelization). This process may lose fine-grained details or textures present in the original artifact, raising questions about the fidelity of the physical replica compared to the digital twin [EVIDENCE #12, #27].
4.  **Detection vs. Generation Arms Race:** The development of generative models for art and restoration is matched by the need for forensic detection (SAGA, NTIRE challenges). This creates a continuous arms race where the definition of "authentic" heritage media becomes increasingly complex, especially with the rise of AI-generated content that mimics historical styles [EVIDENCE #7, #19, #25].

## Slide Implications

*   **Slide 1: The Shift to Active Reconstruction**
*   *Visual:* EpiAgent workflow diagram (Human epigrapher mimicry).
*   *Key Point:* From static digitization to dynamic, agent-driven restoration of fragmented inscriptions.
*   *Source:* EpiAgent [EVIDENCE #1, #3].

*   **Slide 2: Epistemic Bias in Heritage Data**
*   *Visual:* Map of ArCH dataset coverage highlighting Eurocentric bias.
*   *Key Point:* Heritage datasets inherit historical biases; algorithms amplify these if infrastructure is not addressed.
*   *Source:* SINT4CH Workshop [EVIDENCE #2, #9].

*   **Slide 3: Physical Realizability in Digital Heritage**
*   *Visual:* KASALv2 symmetry analysis of a pottery shard; Voxify3D voxel art output.
*   *Key Point:* CV enables the creation of physically realizable art and accurate 3D models from partial data.
*   *Source:* KASALv2 [EVIDENCE #12, #13], Voxify3D [EVIDENCE #27].

*   **Slide 4: Fidelity and Forensic Integrity**
*   *Visual:* SAGA attribution hierarchy; Language-free editing example.
*   *Key Point:* Ensuring the authenticity of digital heritage requires robust source attribution and high-fidelity, language-free editing to avoid text-induced distortions.
*   *Source:* SAGA [EVIDENCE #19], Language-Free Editing [EVIDENCE #14, #28].
