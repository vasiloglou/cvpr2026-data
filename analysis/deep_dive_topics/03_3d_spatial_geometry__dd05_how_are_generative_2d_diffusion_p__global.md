## Answer

Generative 2D diffusion priors and non-optical sensor modalities (Event, mmWave Radar, Thermal) are extending 3D reconstruction into sparse-view and extreme conditions through two distinct but converging strategies: **geometric grounding** and **hallucination mitigation**.

1.  **Non-Optical Sensing for Extreme Conditions:** Conventional RGB/LiDAR systems fail in adverse weather (heavy snow, fog) and low light. New multimodal frameworks (e.g., DSERT-RoLL, RF4D, RaGS) fuse Event cameras, 4D Radar, and Thermal sensors to maintain spatial consistency where optical sensors degrade. Event cameras provide high-dynamic-range temporal data, while mmWave Radar offers privacy-preserving, weather-robust geometric cues.
2.  **Diffusion Priors for Sparse-View Reconstruction:** In sparse-view settings, diffusion models generate plausible novel views to fill geometric gaps. However, this introduces "hallucinations" (geometrically inconsistent details). New methods (HAD) introduce pixel-wise hallucination score maps to filter generative artifacts before they corrupt the 3D Gaussian Splatting (3DGS) or NeRF models.
3.  **Risk Control:** The primary risk is **geometric hallucination** in generative priors and **sensor bias** in non-optical modalities. Control mechanisms include:
*   **HAD (Hallucination-Aware Diffusion):** Uses a neural network to predict reliability scores for diffusion-refined views, preventing hallucinated pixels from entering the 3D model.
*   **Target-Free Calibration (LiREC-Net):** Ensures precise alignment between heterogeneous sensors (LiDAR, RGB, Event) without manual calibration targets, reducing alignment bias.
*   **Privacy-Preserving Radar (M4Human):** Replaces visual appearance with mmWave radar data, mitigating privacy risks and illumination bias in human mesh reconstruction.

## Evidence

### HAD: Hallucination-Aware Diffusion Priors for 3D Reconstruction

**Summary:** A method to mitigate hallucinations in diffusion-augmented 3D reconstruction. It uses a neural network to predict pixel-wise hallucination scores for diffusion-refined novel views, ensuring only reliable regions update the 3D Gaussian Splatting (3DGS) model.

**Source Details:**
- Presentation: "HAD: Hallucination-Aware Diffusion Priors for 3D Reconstruction"
- Presentation ID: Ku99nwTk5cQ
- Timestamp: 0.00-296.00s
- Type: [LOCAL]

**Verbatim Quote:**
> "In this work, we present HAD, hallucination-aware diffusion priors for 3D reconstruction. HAD tackles the hallucination issue in diffusion-augmented 3D reconstruction. Previous diffusion-augmented reconstruction methods usually start from a sparse-view 3DGS model, render novel views, and then use a diffusion prior to refine these renderings. However, diffusion models may generate hallucinated content, which can subsequently be introduced into 3DGS. So in this work, we ask a simple question: Can we use a neural network to detect which pixels are hallucinated? Given a diffusion-refined novel view and the original training views, our network predicts a pixel-wise hallucination score map. This score tells us which regions are reliable and which regions are likely hallucinated."

### DSERT-RoLL: Robust Multi-Modal Perception for Diverse Driving Conditions

**Summary:** A framework fusing Stereo Event-RGB-Thermal Cameras, 4D Radar, and Dual-LiDAR. It addresses the failure of conventional RGB/LiDAR in adverse weather (heavy rain, snow, fog) by leveraging complementary sensor strengths: Event cameras for high dynamic range/rapid motion, Thermal for low light, and 4D Radar for spatial consistency in snow.

**Source Details:**
- Presentation: "DSERT-RoLL: Robust Multi-Modal Perception for Diverse Driving Conditions with Stereo Event-RGB-Thermal Cameras, 4D Radar, and Dual-LiDAR"
- Presentation ID: 34x7aAPVoLY
- Timestamp: 2.80-122.79s
- Type: [LOCAL]

**Verbatim Quote:**
> "Hello, I'll present our work desert roful robust multimodal perception for diverse driving conditions with stereo events RGB thermal cameras 4G radar and dual rider. This is joint work with Hunich Cho Jong Kong and Yuan Jong from the visual intelligence lab atQaist. Let me begin with the motivation. Autonomous driving relies heavily on perception with conventional RGB and lighter setups to raise severely in adverse conditions such as heavy rain, fog, snow or low light. Novel sensors, event cameras, and thermal cameras, 4D radar can complement RGB and lighter in these scenarios."

### RF4D: Neural Radar Fields for Novel View Synthesis

**Summary:** Uses neural radar fields for novel view synthesis in outdoor dynamic scenes. It addresses the struggle of cameras and LiDAR in adverse weather (e.g., snowy environments where cameras are dominated by white regions and LiDAR is noisy) by leveraging radar data.

**Source Details:**
- Presentation: "RF4D:Neural Radar Fields for Novel View Synthesis in Outdoor Dynamic Scenes"
- Presentation ID: 7md7mRzBX8c
- Timestamp: 0.00-119.27s
- Type: [LOCAL]

**Verbatim Quote:**
> "This video presents RF4D, neural radar fields for novel view synthesis in outdoor dynamic scenes. Dynamic scene reconstruction plays an important role in applications such as robotics, AR, VR, and autonomous driving. ... While existing novel view synthesis methods mainly rely on cameras and lidar sensors, these modalities often struggle under adverse weather conditions. For example, in snowy environments, camera images may become dominated by white regions, while lidar point clouds can become noisy and incomplete. In contra..."

### M4Human: Multimodal mmWave Radar Benchmark

**Summary:** A large-scale benchmark for human mesh reconstruction using mmWave radar. It addresses privacy concerns and vulnerability to adverse illumination/occlusion in visual systems by using mmWave radar, which actively emits electromagnetic waves and is not dependent on visible light.

**Source Details:**
- Presentation: "M4Human: A Large-Scale Multimodal mmWave Radar Benchmark for Human Mesh Reconstruction"
- Presentation ID: LGaIk6ax__Q
- Timestamp: 0.00-0.00s
- Type: [LOCAL]

**Verbatim Quote:**
> "Human sensing is becoming increasingly important in healthcare, smart homes, rehabilitation, and embodied AI. ... However, as most existing systems capture our appearance, identity, and surrounding environments using cameras, this creates a privacy concern. Are we becoming more visually exposed? This motivates us to explore human sensing beyond camera sensors. We propose M4Human, a large-scale multimodal mmWave radar benchmark for human mesh reconstruction. ... Why mmWave radar? mmWave radar complements vision by actively emitting electromagne..."

### LiREC-Net: Target-Free Calibration

**Summary:** A target-free, learning-based calibration network for LiDAR, RGB, and Event sensors. It enables effective fusion by calibrating directly from natural driving scenes, addressing the limitation of existing methods that only handle single-pair (bi-modal) setups.

**Source Details:**
- Paper Title: "LiREC-Net: A Target-Free and Learning-Based Network for LiDAR, RGB, and Event Calibration"
- Paper ID: 2ace0eb0908fab753da1d30e9e224ba446acab9455d8e414c175ea2a3a987b28
- Type: [LOCAL]

**Verbatim Quote:**
> "Advanced autonomous systems rely on multi-sensor fusion for safer and more robust perception. To enable effec- tive fusion, calibrating directly from natural driving scenes (i.e., target-free) with high accuracy is crucial for precise multi-sensor alignment. Existing learning-based calibra- tion methods are typically designed for only a single pair of sensor modalities (i.e., a bi-modal setup). Unlike these methods, we propose LiREC-Net, a target-free, learning- based calibration network that j..."

### RaGS: 3D Gaussian Splatting from 4D Radar

**Summary:** Unleashes 3D Gaussian Splatting from 4D Radar and Monocular Cues for 3D Object Detection. It demonstrates that fusing radar with monocular cues can outperform existing occupancy-based methods (PanoOcc) in detection accuracy.

**Source Details:**
- Presentation: "RaGS: Unleashing 3D Gaussian Splatting from 4D Radar and Monocular Cue for 3D Object Detection"
- Presentation ID: GmRFkgtFnK4
- Timestamp: 0.00-0.00s
- Type: [LOCAL]

**Verbatim Quote:**
> "RaGS: Unleashing 3D Gaussian Splatting from 4D Radar and Monocular Cues for 3D Object Detection. On OmniHD-Scenes DataSet, RaGS beats PanoOcc (CVPR2024), achieves 35.88% mAP (6.71% higer), achieves 43.45% ODS (14.90% higer)."

## Tensions And Caveats

1.  **Generative Hallucination vs. Geometric Consistency:**
*   **Tension:** Diffusion priors can generate plausible but geometrically incorrect details (hallucinations) in sparse-view reconstruction.
*   **Caveat:** Without filtering (like HAD), these hallucinations become embedded in the 3D model, degrading geometric accuracy. The trade-off is between visual fidelity (diffusion) and geometric truth (sensor data).
*   **Source:** HAD Presentation (Ku99nwTk5cQ).

2.  **Sensor Complementarity vs. Fusion Complexity:**
*   **Tension:** No single sensor is reliable in all conditions (e.g., LiDAR degrades in snow, RGB fails in low light).
*   **Caveat:** Fusing heterogeneous modalities (Event, Thermal, Radar, LiDAR) requires precise calibration (LiREC-Net) and complex architecture design (DSERT-RoLL). Misalignment or bias in one modality can corrupt the fused output.
*   **Source:** DSERT-RoLL (34x7aAPVoLY), LiREC-Net (2ace0eb0908fab753da1d30e9e224ba446acab9455d8e414c175ea2a3a987b28).

3.  **Privacy vs. Fidelity:**
*   **Tension:** Visual systems provide high-fidelity appearance but raise privacy concerns.
*   **Caveat:** mmWave radar (M4Human) preserves privacy but may lack the fine-grained texture detail of RGB, requiring advanced reconstruction techniques to achieve high-fidelity human mesh models.
*   **Source:** M4Human (LGaIk6ax__Q).

## Slide Implications

*   **Slide 1: The Failure of Single-Modality Sensing**
*   *Visual:* Comparison of RGB/LiDAR failure in snow/fog vs. Event/Radar robustness.
*   *Key Point:* "Conventional RGB and LiDAR raise severely in adverse conditions such as heavy rain, fog, snow or low light." (DSERT-RoLL)

*   **Slide 2: Generative Priors Require Hallucination Filters**
*   *Visual:* HAD pipeline showing diffusion-refined view -> Hallucination Score Map -> Clean 3DGS update.
*   *Key Point:* "Diffusion models may generate hallucinated content... our network predicts a pixel-wise hallucination score map." (HAD)

*   **Slide 3: Multimodal Fusion is the New Standard for Robustness**
*   *Visual:* DSERT-RoLL sensor stack (Event, RGB, Thermal, 4D Radar, LiDAR) and their complementary failure modes.
*   *Key Point:* "Each has its own failure mode and together they complement one another." (DSERT-RoLL)

*   **Slide 4: Privacy-Preserving Geometry with mmWave Radar**
*   *Visual:* M4Human radar point cloud vs. RGB image, highlighting privacy and illumination independence.
*   *Key Point:* "mmWave radar complements vision by actively emitting electromagnetic... [avoiding] privacy concern." (M4Human)

*   **Slide 5: Calibration is the Bottleneck for Heterogeneous Fusion**
*   *Visual:* LiREC-Net architecture for target-free calibration of LiDAR, RGB, and Event.
*   *Key Point:* "Calibrating directly from natural driving scenes (i.e., target-free) with high accuracy is crucial for precise multi-sensor alignment." (LiREC-Net)
