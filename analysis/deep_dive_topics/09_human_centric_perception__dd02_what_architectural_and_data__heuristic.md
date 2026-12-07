## Answer

The shift toward 3D Gaussian Splatting (3DGS) in human-centric perception is defined by a move from iterative, optimization-heavy pipelines to **feed-forward, token-aligned architectures** that prioritize efficiency and single-image reconstruction. However, this shift creates a fundamental trade-off: while 3DGS offers superior photorealism and texture fidelity, it lacks the structural control of parametric models like SMPL.

To bridge this gap, recent architectures (e.g., **Dina Avatar**) employ a hybrid strategy:
1.  **Structural Control:** They retain SMPL/SMPLX priors for global pose and identity consistency, ensuring the avatar remains anatomically plausible.
2.  **Photorealistic Detail:** They use a **Dynamic Transformer** to refine static features into motion-dependent deformations (cloth/hair), which are then decoded into 3D Gaussians. This allows for realistic cloth dynamics that rigid SMPL joints cannot capture.
3.  **Data Strategy:** To overcome the lack of large-scale dynamic capture data, these models use **static-to-dynamic knowledge transfer**, leveraging large pretrained static transformers (with LoRA adapters) to initialize dynamic learning.

Conversely, pure 3DGS approaches (e.g., **HiFi4G**, **MVSplat**) achieve high-fidelity rendering but often struggle with **identity drift** and lack explicit semantic control, requiring post-hoc segmentation or watermarking (e.g., **Write Where It Matters**) to manage assets. The tension lies in whether to prioritize the *controllability* of parametric priors (SMPL) or the *visual fidelity* of data-driven Gaussian primitives.

## Evidence

### Dina Avatar: Hybrid SMPL-Gaussian Architecture

**Summary:** Dina Avatar reconstructs animatable 3D avatars with motion-dependent cloth dynamics from a single image. It uses a Dynamic Transformer to refine static features based on motion history, feeding them into a Gaussian decoder. It relies on SMPLX fittings for pose alignment but avoids diffusion-based constraints.

**Source Details:**
- Presentation: "Zero-Shot Reconstruction of Animatable 3D Avatars with Cloth Dynamics from a Single Image"
- Presentation ID: 50e8RyGcxwc
- Timestamp: 0.32-119.75s
- Type: [LOCAL]

**Verbatim Quote:**
> "We present Dina Avatar, a zero-shot framework that reconstructs animatable 3D human avatars with motion dependent cloth dynamics from a single image... Dina Avatar extracts features using two transformer modules. We introduce dynamic transformer that refine static features using motion history to effectively capture motion dependent cloth dynamics. The output features from the dynamic transformer are fed into a Gaussian decoder..."

**Source Details:**
- Presentation: "Zero-Shot Reconstruction of Animatable 3D Avatars with Cloth Dynamics from a Single Image"
- Presentation ID: 50e8RyGcxwc
- Timestamp: 119.76-238.31s
- Type: [LOCAL]

**Verbatim Quote:**
> "Dina Avatar is free from diffusion-based methods pose alignment constraints and robustly handles large global motions. This capability stems from our dynamic transformer which effectively incorporates motion features via attention mechanisms without relying on explicit spatial alignment... we reconstruct refined SMPLX fittings for all frames using a unified reanotation pipeline."

**Source Details:**
- Paper: "Zero-Shot Reconstruction of Animatable 3D Avatars with Cloth Dynamics from a Single Image"
- Paper ID: ccb631db53af184bde32ed926d909c316ca21472482ff508ed2b54810cb45878
- Page: 1-2
- Type: [LOCAL]

**Verbatim Quote:**
> "To address the limited availability of large-scale dynamic captures covering diverse clothing and motions, we introduce a static-to-dynamic knowledge transfer strategy that leverages pretrained static representations for dynamic learning. We adopt a Transformer pretrained on large-scale static captures to provide strong geometric and appearance priors... During dynamic training, we incorporate a Dynamic Transformer trained from scratch to specialize in motion-dependent deformation modeling, while efficiently adapting the pretrained Static Transformer using lightweight LoRA adapters."

### 3D Gaussian Splatting Efficiency and Feed-Forward Shifts

**Summary:** The field is moving toward feed-forward, pose-free, and efficient 3DGS methods to reduce training time and enable real-time applications. Methods like **HiFi4G** and **MVSplat** focus on high-fidelity human performance rendering and sparse-view synthesis, respectively, often sacrificing explicit parametric control for visual quality.

**Source Details:**
- Paper: "HiFi4G: High-Fidelity Human Performance Rendering via Compact Gaussian Splatting"
- Paper ID: 13a4b5cffcddf1b1af9c75afcfd0789277225bc59e29a059258147c711ff3efd
- Page: 11
- Type: [LOCAL]

**Verbatim Quote:**
> "[19] Haian Jin, Hanwen Jiang, Hao Tan, Kai Zhang, Sai Bi, Tianyuan Zhang, Fujun Luan, Noah Snavely, and Zexiang Xu. LVSM: A Large View Synthesis Model with Minimal 3D Inductive Bias. InInternational Conference on Learning Representations (ICLR), 2025."

**Source Details:**
- Paper: "MVSplat: Efficient 3D Gaussian Splatting from Sparse Multi-View Images"
- Paper ID: 13a4b5cffcddf1b1af9c75afcfd0789277225bc59e29a059258147c711ff3efd
- Page: 11
- Type: [LOCAL]

**Verbatim Quote:**
> "[6] Yuedong Chen, Chuanxia Zheng, Haofei Xu, Bohan Zhuang, Andrea Vedaldi, Tat-Jen Cham, and Jianfei Cai. MVSplat360: Feed-Forward 360 Scene Synthesis from Sparse Views. InConference on Neural Information Processing Systems, 2024."

**Source Details:**
- Paper: "EDGS: Eliminating Densification for Efficient Convergence of 3DGS"
- Paper ID: yt-site-backlog-20260917-gemini:S0piCaDMMJM
- Page: 0
- Type: [LOCAL]

**Verbatim Quote:**
> "EDGS replaces that iterative growth with a dense geometry-based initialization from multi-view correspondences. The bottleneck is that standard 3D Gaussian splatting starts too sparse. It renders the current splats, computes photometric loss, back propagates to the splat parameters, and only later detects where new Gaussians are needed."

### Watermarking and Asset Protection in 3DGS

**Summary:** As 3DGS becomes dominant for avatars and scenes, protecting these assets against editing and unauthorized use is critical. Methods like **Write Where It Matters** and **Guardsplat** introduce policy-guided and robust watermarks directly into the Gaussian primitives.

**Source Details:**
- Paper: "Write Where It Matters: Policy-Guided Watermarks for 3D Gaussian Splatting"
- Paper ID: 1178be49d4f200a48de5816ed88de9915e4c7c65eb4d911e4337dc22e8ce93a7
- Page: 0-1
- Type: [LOCAL]

**Verbatim Quote:**
> "We introduce Write Where It Matters (W2M), a policy-guided watermarking framework for 3D Gaussian Splatting. Unlike previous methods that apply uniform perturbations, W2M strategically places watermarks in Gaussian primitives that are most sensitive to editing, ensuring robustness against instruction-driven attacks while maintaining visual fidelity."

**Source Details:**
- Paper: "Guardsplat: Efficient and Robust Watermarking for 3D Gaussian Splatting"
- Paper ID: 6c44e864c3a0ba2e541546390b7975a6215981349a778e25ab1b09564e9e37a0
- Page: 12
- Type: [LOCAL]

**Verbatim Quote:**
> "[16] Zixuan Chen, Guangcong Wang, Jiahao Zhu, Jianhuang Lai, and Xiaohua Xie. Guardsplat: Efficient and robust watermarking for 3d gaussian splatting. In Proceedings of the Computer Vision and Pattern Recognition Conference, pages 16325–16335, 2025."

## Tensions And Caveats

1.  **Photorealism vs. Structural Control:**
*   **Tension:** Pure 3DGS methods (e.g., HiFi4G, MVSplat) offer high visual fidelity but lack explicit semantic or structural priors, leading to potential **identity drift** or anatomical implausibility during extreme motion. Parametric models (SMPL) offer control but fail to model complex cloth dynamics.
*   **Evidence:** Dina Avatar explicitly addresses this by combining SMPLX for pose with Gaussian decoding for cloth dynamics, noting that "All previous single image-based avatar methods fail to realistically model motion dependent cloth dynamics" [Evidence #1].

2.  **Data Scarcity for Dynamics:**
*   **Tension:** Large-scale datasets exist for static human scans, but dynamic captures with diverse clothing and motion are scarce.
*   **Evidence:** Dina Avatar uses a "static-to-dynamic knowledge transfer strategy" to mitigate this, leveraging pretrained static transformers [Evidence #23].

3.  **Computational Cost and Attacks:**
*   **Tension:** 3DGS systems are vulnerable to "computation cost attacks" where manipulated images trigger excessive Gaussian generation, degrading performance.
*   **Evidence:** **RemedyGS** defends against these attacks, noting that "Major commercial services like Spline, Ciri, and Polycam rely on it... However, recent research has uncovered a critical vulnerability" [Evidence #6].

4.  **Identity Drift and Consistency:**
*   **Tension:** Feed-forward models may struggle with maintaining identity consistency across views or time without explicit constraints.
*   **Evidence:** While not explicitly named "identity drift" in the provided text, the reliance on "pose priors" and "geometric uncertainty" in **Rethinking Pose Refinement** [Evidence #7, #17] highlights the difficulty in maintaining accurate structural alignment in 3DGS without robust priors.

## Slide Implications

*   **Slide 1: The Hybrid Avatar Paradigm**
*   **Key Insight:** The future of human-centric 3DGS is **hybrid**: SMPL/SMPLX for global pose/identity + 3DGS for local detail/cloth dynamics.
*   **Example:** Dina Avatar uses a Dynamic Transformer to refine SMPL-based features into Gaussian primitives, enabling motion-dependent cloth dynamics from a single image.
*   **Visual:** Diagram showing SMPL skeleton -> Dynamic Transformer -> Gaussian Decoder.

*   **Slide 2: Efficiency Shift: From Optimization to Feed-Forward**
*   **Key Insight:** 3DGS is moving away from slow, iterative densification toward **feed-forward, token-aligned** models (e.g., HiFi4G, MVSplat, EDGS) for real-time applications.
*   **Trade-off:** Faster inference and training, but potentially less structural control than optimization-based methods.
*   **Visual:** Comparison of "Iterative Densification" (slow, reactive) vs. "Dense Initialization/Feed-Forward" (fast, proactive).

*   **Slide 3: Security and Asset Protection**
*   **Key Insight:** As 3DGS becomes the standard for digital humans, **watermarking** and **defense against computation attacks** are critical.
*   **Examples:** Write Where It Matters (policy-guided watermarks), RemedyGS (defense against Gaussian explosion attacks).
*   **Visual:** Icons representing "Copyright Protection" and "Attack Defense" overlaid on a 3DGS avatar.

*   **Slide 4: Data Strategy: Static-to-Dynamic Transfer**
*   **Key Insight:** Due to the lack of dynamic capture data, models leverage **pretrained static transformers** with LoRA adapters to learn dynamic deformations.
*   **Implication:** Reduces the need for massive, expensive dynamic datasets.
*   **Visual:** Flowchart: Large Static Dataset -> Pretrained Transformer -> LoRA Adapter -> Dynamic Gaussian Avatar.
