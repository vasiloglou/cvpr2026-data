## Answer

Physical laws are embedded into neural networks to solve inverse problems and suppress hallucination through three primary mechanisms identified in the local evidence: **differentiable physics kernels**, **hybrid model-data frameworks**, and **physical consistency constraints**.

1.  **Differentiable Physics Kernels (Optical Diffraction):** In semiconductor lithography, the optical diffraction integral is reformulated as a convolution with a physically grounded "Optical Phase (OP) kernel." This kernel is integrated directly into the neural network via **complex convolution layers**, ensuring the network respects the fundamental wave propagation physics rather than learning implicit, potentially hallucinated biases [Evidence #10, #12].
2.  **Hybrid Inverse Rendering (Model-Based + Data-Driven):** To prevent data-driven models from "baking" lighting artifacts (hallucinations) into material estimates, methods like **WildCap** use a hybrid approach. A data-driven network (SwitchLight) provides an initial estimate, which is then refined by a **differentiable rendering** optimization step. This enforces physical consistency between the estimated albedo and the lighting, correcting non-physical decompositions [Evidence #7, #8, #13].
3.  **Physical Consistency Constraints (Radiative Transfer & Geometry):**
*   **Thermal Infrared:** **PhysIR-Splat** explicitly models radiative transfer physics in 3D Gaussian Splatting to handle self-emitted thermal radiation, avoiding the "floating artifacts" that occur when visible-spectrum assumptions are incorrectly applied to thermal data [Evidence #14].
*   **High-Illumination Scenes:** **IR-HGP** addresses the "rendering-geometry disconnect" and "illumination-material coupling" in Gaussian Splatting by using generative priors constrained by physical lighting consistency, preventing non-physical decompositions in high-dynamic-range scenes [Evidence #5, #9].
*   **Global Illumination:** **3D Gaussian Inverse Rendering** uses screen-space ray tracing to approximate global illumination, ensuring physically plausible reflections that rasterization-based Gaussian Splatting alone cannot track [Evidence #22, #23].

These approaches shift the paradigm from purely data-driven "black-box" models to **physics-informed** architectures that constrain the solution space to physically valid solutions, thereby reducing generative hallucination.

## Evidence

### Optical Diffraction-Based Complex Convolution

**Summary:** The optical diffraction integral is reformulated as a convolution with an Optical Phase (OP) kernel, which is then integrated into the neural network using complex convolution to guide the network with diffraction-aware information.

**Source Details:**
- Presentation: "Optical Diffraction-based Convolution for Semiconductor Lithography"
- Presentation ID: [LOCAL - Transcript]
- Timestamp: 119.52s - 238.07s
- Type: [LOCAL]

**Verbatim Quote:**
> "This equation is one of the most fundamental equation in defraction theory which describes how light propagates through the mask to the wafer plane. One important observation is that after a few steps of derivations, this equation can be reformulated as a convolution between the input optical field and a defraction kernel or phase factor... Optical uses this kernel to guide the neural network with defraction aware information. Then we integrate this opel into the neural network using complex convolution."

**Source Details:**
- Paper Title: "Optical Diffraction-based Convolution for Semiconductor Lithography"
- Source Path: `storage/download-corpus/artifacts/paper_pdf/f806b7171638e765292392f397eaea1d5bdd635090c258420a84b9544af72029.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "Building upon the foundation established in Section 3.1, where we demonstrated that the diffraction integral can be expressed as a convolution operation with the OP kernel, we introduce a complex convolution layer that incorporates this physically grounded kernel as a ph..."

### Hybrid Inverse Rendering (WildCap)

**Summary:** A hybrid framework combines data-driven prediction with model-based differentiable rendering to correct artifacts (like shadow baking) and ensure physical consistency between albedo and lighting.

**Source Details:**
- Presentation: "WildCap: Facial Albedo Capture in the Wild via Hybrid Inverse Rendering"
- Presentation ID: [LOCAL - Transcript]
- Timestamp: 0.00s - 0.00s
- Type: [LOCAL]

**Verbatim Quote:**
> "To achieve this, we propose a hybrid inverse rendering framework. Given smartphone captured images, we first apply SwitchLight, a data-driven inverse rendering method, to predict the diffuse albedo image for each view... As SwitchLight is not perfect, there are unavoidable artifacts that appear in the prediction, such as shadow baking. To address this, we further apply a model-based inverse rendering to decompo..."

**Source Details:**
- Paper Title: "WildCap: Facial Albedo Capture in the Wild via Hybrid Inverse Rendering"
- Source Path: `storage/download-corpus/artifacts/paper_pdf/d2333147253b9b6422b3710dc4a3704c190ddd4f6892484e7a7232240b882bfd.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "As data-driven predictions arenot perfect(e.g., they might bake some lighting effects such as shadow), we then treat these predicted diffuse albedo images as real images (but captured under less challenging lighting), and factor them into the lighting andcleandiffuse albedo map via dif- ferentiable rendering. This way, the model-based optimiza- tion becomes more stable, as the data-driven method has already converted potentially complex in-the-wild lighting conditions into simpler and more constrained ones."

### Physically-Aware Gaussian Splatting (IR-HGP & PhysIR-Splat)

**Summary:** IR-HGP addresses the ill-posed nature of inverse rendering in Gaussian Splatting by enforcing physical consistency in high-illumination scenes, while PhysIR-Splat explicitly models radiative transfer for thermal infrared data.

**Source Details:**
- Paper Title: "IR-HGP: Physically-Aware Gaussian Inverse Rendering for High-Illumination Scenes via Generative Priors"
- Source Path: `storage/download-corpus/artifacts/paper_pdf/ed89b5931376eddf63fbd7938e17e1ce6a714ecf53bcc0ba95a7fa3f09036604.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "We identify that these failures stem from three tightly coupled issues: (1) Rendering–geometry disconnect: 3DGS’s unstructured, point-based nature lacks explicit sur- face definitions, making visibility and shadow reasoning unreliable. (2) Illumination–material coupling: estimat- ing material and illumination simultaneously from sparse 2D views is ill-posed, leading to non-physical decompo- sitions. (3) Radiance–optimization conflict: extreme lu- minance variations in highlights cause unstable photomet- ric gradients, while existing heuristic regularization or tone mapping breaks physical consistency..."

**Source Details:**
- Paper Title: "PhysIR-Splat: Physically Consistent Thermal Infrared Radiative Transfer in 3D Gaussian Splatting"
- Source Path: `storage/download-corpus/artifacts/paper_pdf/52473d1fa42203a1b408e1cc268dbdabc58328619df6ca8bbdcd8c31bfc14462.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "TIR imaging measures self-emitted thermal radia- tion driven by object temperature and is largely indepen- dent of external illumination; therefore, simply carrying over visible-spectrum assumptions to TIR-based 3D recon- struction and novel view synthesis (NVS) often results in floating artifacts and blurred edges."

### Global Illumination in Gaussian Splatting

**Summary:** Incorporating global illumination into Gaussian Splatting requires approximating light interactions (like reflections) that rasterization cannot natively track, using techniques like screen-space ray tracing.

**Source Details:**
- Workshop Paper: "3D Gaussian Inverse Rendering with Approximated Global Illumination"
- Source Path: `storage/workshops/papers/thecvf-com_cvpr_2026_workshop_sad/anlmfDmKHx.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "While Gaussian Splatting produces photorealistic results efficiently [5], its rasterization-based approach dif- fers from ray tracing methods - instead of actively explor- ing points in 3D space, it passively receives points that are projected onto the canvas, making it challenging to track reflection paths and compute indirect illumination... Our screen-space ray tracing technique ensures physically plausible reflections..."

## Tensions And Caveats

1.  **Ill-Posed Nature of Inverse Rendering:** The decomposition of lighting and material is inherently ambiguous. As noted in **MVInverse**, "multiple combinations of these properties can produce the same image" [Evidence #6]. Physics-informed models help constrain this space, but they rely on accurate physical assumptions (e.g., distant vs. near-field light sources) which may not hold in all real-world scenes.
2.  **Computational Cost vs. Real-Time Requirements:** Physics-based differentiable rendering and optimization are computationally expensive. **MVInverse** notes that traditional optimization-based methods require "minutes to hours of processing per scene" [Evidence #4]. While feed-forward models offer speed, they often suffer from multi-view inconsistency. The tension lies between the fidelity of physics-based optimization and the efficiency required for real-time applications.
3.  **Limitations of Gaussian Splatting for Physics:** Standard 3D Gaussian Splatting lacks explicit surface definitions, making "visibility and shadow reasoning unreliable" [Evidence #5]. This necessitates hybrid approaches (like IR-HGP or 3D Gaussian Inverse Rendering) that add complexity (e.g., ray tracing, generative priors) to restore physical plausibility, potentially negating the speed benefits of pure Gaussian Splatting.
4.  **Data-Driven Artifacts:** Purely data-driven methods (like SwitchLight) can "bake" lighting effects into albedo predictions, leading to non-physical results [Evidence #8, #13]. Hybrid approaches mitigate this but introduce the complexity of aligning data-driven predictions with model-based optimization.

## Slide Implications

*   **Slide 1: The Physics-Informed Shift:** Move from "Black-Box Data-Driven" to "Physics-Guided Neural Networks."
*   *Key Visual:* Comparison of pure data-driven albedo (with shadow baking) vs. Hybrid Inverse Rendering (clean albedo).
*   *Takeaway:* Physical constraints (diffraction, radiative transfer) act as regularizers against hallucination.
*   **Slide 2: Embedding Physics: Kernels & Differentiable Rendering:**
*   *Key Visual:* Diagram of Optical Diffraction Integral -> OP Kernel -> Complex Convolution Layer.
*   *Takeaway:* Physics equations (e.g., Helmholtz-Kirchhoff) are not just loss functions but are embedded into the network architecture (e.g., complex convolutions).
*   **Slide 3: Solving the Ill-Posed Problem:**
*   *Key Visual:* The "Ambiguity Triangle" (Geometry, Material, Lighting). Show how different methods break the ambiguity (e.g., WildCap uses hybrid optimization; PhysIR-Splat uses thermal physics).
*   *Takeaway:* No single modality solves the inverse problem; hybrid approaches (Data + Physics) are the current state-of-the-art.
*   **Slide 4: Challenges: Speed vs. Fidelity:**
*   *Key Visual:* Trade-off curve: Optimization-based (High Fidelity, Slow) vs. Feed-Forward (Fast, Inconsistent) vs. Hybrid/Approximated (Balanced).
*   *Takeaway:* Real-time physics-informed rendering requires approximations (e.g., screen-space ray tracing in Gaussian Splatting) that balance physical accuracy with computational efficiency.
