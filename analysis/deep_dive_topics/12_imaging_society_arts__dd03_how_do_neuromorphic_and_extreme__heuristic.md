## Answer

Neuromorphic and extreme sensors (event cameras, spike cameras) enable reconstruction in challenging regimes by decoupling temporal resolution from spatial exposure, though significant cross-modal fusion and calibration challenges remain.

**1. High-Speed and Motion Deblurring via Event Cameras**
Event cameras provide microsecond-level temporal resolution, allowing them to capture motion cues unavailable to frame-based sensors. This enables robust motion deblurring even in low-light or high-speed scenarios where traditional RGB sensors fail due to motion blur.
*   **Mechanism:** Event data is used to guide the deblurring of RGB frames or to reconstruct video directly. Methods like **EVFormer** and **EMP** leverage event streams to align frames or generate pseudo-ground truths in unpaired settings, overcoming the lack of paired blur-sharp datasets.
*   **3D Reconstruction:** **FastEventDGS** and **Nope-SGS** demonstrate that event cameras can drive Deformable Gaussian Splatting and 3DGS from unposed spike streams, bypassing the motion blur inherent in exposure-based cameras.

**2. Spike Cameras for Ultra-High Temporal Resolution**
Spike cameras capture scene dynamics as binary spike streams, offering superior temporal resolution for fast-moving scenes.
*   **Reconstruction Challenges:** The primary challenge is the low spatial resolution and the need to reconstruct high-fidelity video from sparse, binary data. **Spk2VidNet** addresses this with hierarchical recurrent architectures to handle long spike streams.
*   **Defocus Handling:** **DeSpike** is the first end-to-end framework to tackle defocus blur in spike-based imaging, a critical gap for real-world applications like autonomous driving where shallow depth-of-field is common.

**3. Cross-Modal Fusion and Calibration Gaps**
Fusing asynchronous neuromorphic data with synchronous RGB/frame data presents distinct technical hurdles.
*   **Calibration:** Standard checkerboard calibration fails for event cameras due to asynchronous triggering and near-zero event occurrence at corners. **Ryu et al.** propose fiducial tag-based calibration to resolve this.
*   **Fusion Architecture:** **AE2VID** uses aperture modulation to generate dense events, complementing sparse motion-triggered events for better static background reconstruction. **Spatio-Temporal Difference (STGD)** guided methods fuse complementary vision sensors to enhance RGB deblurring, though they must account for event sensor limitations like refractory periods and saturation.

## Evidence

### Event Camera Deblurring and 3D Reconstruction

**Summary:** Event cameras enable motion deblurring and 3D reconstruction by providing high-temporal-resolution motion cues. EVFormer achieved 2nd place in the NTIRE 2026 Event-Based Image Deblurring Challenge. FastEventDGS and Nope-SGS show event cameras can drive Gaussian Splatting without auxiliary frame cameras or precise pose priors.

**Source Details:**
- Presentation: "EVFormer: A Dual-Model Event-Guided Framework for Motion Deblurring"
- Presentation ID: cvf_94335038ff7579da104d
- Timestamp: N/A (Workshop Paper)
- Slide: N/A
- File paths: `storage/workshops/papers/openaccess-thecvf-com_cvpr2026_workshops_ntire/cvf_94335038ff7579da104d.pdf`

**Verbatim Quote:**
> "Our method achieved the 2nd highest PSNR score among all participating teams, trailing the first-place method by a marginal margin of only 0.003 dB."

**Source Type:** [LOCAL]

---

**Source Details:**
- Presentation: "FastEventDGS: Deformable Gaussian Splatting for Fast Dynamic Scenes from a Single Event Camera"
- Presentation ID: d8996a44e320ff289f18c529c40c51bca6343257d83de91064fbf7899506f15a
- Timestamp: N/A
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/d8996a44e320ff289f18c529c40c51bca6343257d83de91064fbf7899506f15a.pdf`

**Verbatim Quote:**
> "While event cameras offer a promising alternative, reconstructing a complete scene from their sparse and noisy output is a significant challenge. Existing event-based methods rely on an auxiliary sensor, such as a frame camera, thereby inducing tedious hardware and calibration challenges..."

**Source Type:** [LOCAL]

---

**Source Details:**
- Presentation: "3D Gaussian Splatting from Unposed Spike Stream"
- Presentation ID: a0aea54178245f3ce92a04ef18161538965f4c765e519e4a485277f8a4a58d92
- Timestamp: N/A
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/a0aea54178245f3ce92a04ef18161538965f4c765e519e4a485277f8a4a58d92.pdf`

**Verbatim Quote:**
> "Exposure-based camera captures discretely with the exposure window, which lead to severe motion blur. Spike camera continuously records the scene with high temporal resolution, but its output is unstable."

**Source Type:** [LOCAL]

### Spike Camera Reconstruction and Defocus

**Summary:** Spike cameras capture ultra-high temporal resolution binary streams. Spk2VidNet uses hierarchical recurrent networks for high-fidelity video reconstruction. DeSpike addresses the previously unexplored issue of defocus blur in spike-based imaging.

**Source Details:**
- Presentation: "Spk2VidNet: A Hierarchical Recurrent Architecture for High-Fidelity Video Reconstruction from Long Spike-Camera Streams"
- Presentation ID: 4172585f84a3e8f17aaec2423bb924ca53ea65dbc76abc8d055778a3d77d86c6
- Timestamp: N/A
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/4172585f84a3e8f17aaec2423bb924ca53ea65dbc76abc8d055778a3d77d86c6.pdf`

**Verbatim Quote:**
> "Spike camera is a neuromorphic vision sensor with ultra-high temporal resolution, capable of capturing fast-moving scenes by firing a stream of binary spikes. However, its relatively low spatial resolution and sparse output pose significant challenges for video reconstruction."

**Source Type:** [LOCAL]

---

**Source Details:**
- Presentation: "Seeing Through Blur: Tackling Defocus in Spike-Based Imaging"
- Presentation ID: db34073b88e52d3ddb71ae38802ab31ffa2fdd59326e4a4a3cb1fa10a3104f26
- Timestamp: N/A
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/db34073b88e52d3ddb71ae38802ab31ffa2fdd59326e4a4a3cb1fa10a3104f26.pdf`

**Verbatim Quote:**
> "While recent methods have addressed motion blur and noise in spike-based reconstruction, defocus blur caused by shallow depth of field or lens adjustment delays remains a critical yet underexplored issue in real-world applications such as autonomous driving."

**Source Type:** [LOCAL]

### Cross-Modal Fusion and Calibration Challenges

**Summary:** Fusing event and RGB data requires handling asynchronous nature and calibration difficulties. Ryu et al. propose fiducial tags for event camera calibration. AE2VID uses aperture modulation to densify event data for better video reconstruction. STGD methods fuse complementary sensors but must handle event sensor limitations like refractory periods.

**Source Details:**
- Presentation: "From Corners to Fiducial Tags: Revisiting Checkerboard Calibration for Event Cameras"
- Presentation ID: 63814021aa4a0fc372d31da3e956793e30c90ee612bc5aca653063ebb908cd8e
- Timestamp: N/A
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/63814021aa4a0fc372d31da3e956793e30c90ee612bc5aca653063ebb908cd8e.pdf`

**Verbatim Quote:**
> "The conventional checkerboard-based calibration for standard cameras faces fundamental limitations when applied to bio-inspired event cameras. Specifically, this stems from two challenges: (i) Events are triggered asynchronously at different timestamps along motion trajectories. If we accumulate them directly on the image plane, it causes temporal misalignment and produces blurred edges."

**Source Type:** [LOCAL]

---

**Source Details:**
- Presentation: "AE2VID: Event-based Video Reconstruction via Aperture Modulation"
- Presentation ID: 7008af42b2669f71e4c0ccf151f23cf89079ff596b89d5840c96cefee9319db2
- Timestamp: 0.88-120.07s (Poster Session 2 & Exhibit Hall w/ Coffee Break)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/7008af42b2669f71e4c0ccf151f23cf89079ff596b89d5840c96cefee9319db2.pdf`

**Verbatim Quote:**
> "In existing methods, event cameras handle the reconstruction problem with motion triggered events which are really sparsely distributed along the moving edges. By contrast, aperture modulation triggered events are dense and provide information across entire scene. Combining this dance events with sports motion events enables better reconstruction of static backgrounds."

**Source Type:** [LOCAL]

---

**Source Details:**
- Presentation: "Spatio-Temporal Difference Guided Motion Deblurring with the Complementary Vision Sensor"
- Presentation ID: 19d2c8ec417a5bf581edb567ea0ff68effbbeb920072bc25140c567007147234
- Timestamp: N/A
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/19d2c8ec417a5bf581edb567ea0ff68effbbeb920072bc25140c567007147234.pdf`

**Verbatim Quote:**
> "However, the use of event cameras for deblurring still faces three main limitations. (1) From the perspective of raw signal quality, event data are prone to false negatives during the refractory period [2, 25, 39], non-constant trigger thresholds [33], and saturation under rapid motion [9], all of which lead to degraded data fidelity."

**Source Type:** [LOCAL]

## Tensions And Caveats

1.  **Data Sparsity vs. Density:** Event cameras provide high temporal resolution but sparse spatial data (motion edges only). **AE2VID** highlights that this sparsity hinders static background reconstruction, necessitating aperture modulation to generate dense events.
2.  **Calibration Incompatibility:** Standard computer vision calibration tools (checkerboards) fail for event cameras due to asynchronous triggering and lack of corner events. New fiducial tag-based methods are required.
3.  **Sensor Limitations:** Event sensors suffer from refractory periods, saturation, and non-constant thresholds, which degrade data fidelity in high-speed or high-contrast scenes.
4.  **Spike Camera Spatial Resolution:** While spike cameras offer superior temporal resolution, their low spatial resolution and binary output make high-fidelity video reconstruction computationally intensive and challenging, requiring complex recurrent architectures.
5.  **Unpaired Data Scarcity:** Most event-based deblurring methods require paired data, which is difficult to obtain. Unpaired methods like **EMP** are emerging but face domain gap challenges.

## Slide Implications

*   **Slide 1: The Rise of Neuromorphic Sensing**
*   *Key Point:* Event and Spike cameras decouple temporal resolution from spatial exposure, enabling reconstruction in photon-limited and high-speed regimes.
*   *Evidence:* EVFormer (NTIRE 2026 2nd place), FastEventDGS, Nope-SGS.

*   **Slide 2: Overcoming Sparsity and Blur**
*   *Key Point:* Motion-triggered events are sparse; aperture modulation (AE2VID) and recurrent networks (Spk2VidNet) densify data for high-fidelity reconstruction.
*   *Evidence:* AE2VID aperture modulation, Spk2VidNet hierarchical recurrents.

*   **Slide 3: Cross-Modal Fusion Challenges**
*   *Key Point:* Fusing asynchronous event data with synchronous RGB requires new calibration (fiducial tags) and handling of sensor artifacts (refractory periods, saturation).
*   *Evidence:* Ryu et al. calibration, STGD limitations.

*   **Slide 4: Future Directions**
*   *Key Point:* Defocus removal in spike cameras (DeSpike) and unposed 3DGS from spike streams (Nope-SGS) represent the next frontier in neuromorphic vision.
*   *Evidence:* DeSpike, Nope-SGS.
