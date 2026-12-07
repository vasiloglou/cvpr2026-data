## Answer

Privacy-preserving perception in human tracking is shifting from destructive obfuscation (masking/blurring) to **generative anonymization** and **non-RGB sensing modalities**. This shift addresses the "utility-privacy tradeoff": traditional methods destroy data utility for downstream tasks, while raw RGB data leaks sensitive biometric attributes (identity, gaze, behavioral biometrics).

Key mechanisms reshaping the field include:
1.  **Generative Anonymization:** Using diffusion/generative models to synthesize anonymized versions of sensitive data (event streams, eye images) that preserve structural or functional utility (e.g., gaze direction, motion trajectories) while removing identity cues.
2.  **Non-RGB Modalities:** mmWave radar and event cameras offer inherent privacy benefits by lacking high-fidelity appearance data, though they require new benchmarks and fusion techniques to match RGB utility.
3.  **Cross-Modal Privacy:** Extending privacy-preserving techniques to multi-sensor setups (Visible-Infrared, RGB-Event) to ensure 24/7 surveillance or robust tracking without compromising identity.

## Evidence

### Generative Anonymization in Event Streams

**Summary:** Introduces the first generative anonymization framework for event streams. It addresses the problem where Event-to-Video (E2V) models reconstruct high-fidelity images, exposing identities. Unlike masking/scrambling which corrupts spatio-temporal structure, this method uses generative models to anonymize while preserving utility.

**Source Details:**
- Presentation: "Generative Anonymization in Event Streams" (Workshop Paper)
- Presentation ID: cvf_7ecdbaecb98f89b9b9c3
- Timestamp: N/A (Paper Abstract/Results)
- Slide: N/A
- File paths: `storage/workshops/papers/openaccess-thecvf-com_cvpr2026_workshops_lovif/cvf_7ecdbaecb98f89b9b9c3.pdf`

**Verbatim Quote:**
> "Recent Event-to-Video (E2V) models can reconstruct high-fidelity intensity images from sparse event streams, inadvertently exposing human identities. Current obfuscation methods, such as masking or scrambling, corrupt the spatio-temporal structure, severely degrading data utility for downstream perception tasks. In this paper... we present the first generative anonymization framework for event streams to resolve this utility-privacy trade-off."

**Source Type:** [LOCAL]

### PrivateEyes / Privatize: Gaze-Preserving Anonymization

**Summary:** Addresses the challenge of sharing eye data from wearable devices (HMDs). Raw images expose biometric iris cues, while heavy obfuscation breaks downstream tasks like gaze estimation. The proposed framework synthesizes anonymized yet gaze-consistent eye images.

**Source Details:**
- Presentation: "PrivateEyes: Gaze-Preserving Anonymization for Data Sharing"
- Presentation ID: ee6902b04e2538c12dd59daa41b35f0f46eb61f3e6d96df3f5f90f1a2db22b68
- Timestamp: 0.00-0.00s (Abstract/Intro)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/ee6902b04e2538c12dd59daa41b35f0f46eb61f3e6d96df3f5f90f1a2db22b68.pdf`

**Verbatim Quote:**
> "Eye images captured from wearable devices such as head-mounted displays (HMDs) contain identifiable biometric cues, posing significant challenges for safe data sharing. Existing eye anonymization techniques often degrade downstream performance, particularly gaze estimation while still retaining iris-recognizable features... We propose PrivateEyes, a privacy-preserving framework that synthesizes anonymized yet gaze-consistent eye images."

**Source Type:** [LOCAL]

### M4Human: mmWave Radar for Privacy-Preserving Human Mesh Reconstruction

**Summary:** Proposes a large-scale multimodal mmWave radar benchmark for human mesh reconstruction. It motivates the move beyond cameras to avoid visual exposure of identity and appearance, aiming to advance high-fidelity human modeling from non-visual sensors.

**Source Details:**
- Presentation: "M4Human: A Large-Scale Multimodal mmWave Radar Benchmark for Human Mesh Reconstruction"
- Presentation ID: LGaIk6ax__Q
- Timestamp: 0.00-0.00s
- Slide: N/A
- File paths: `storage/transcription-ocr/evidence-lanes/yt-site-backlog-20260917-gemini/transcripts/LGaIk6ax__Q.json`

**Verbatim Quote:**
> "However, as most existing systems capture our appearance, identity, and surrounding environments using cameras, this creates a privacy concern. Are we becoming more visually exposed? This motivates us to explore human sensing beyond camera sensors. We propose M4Human, a large-scale multimodal mmWave radar benchmark for human mesh reconstruction... M4Human aims to advance privacy-preserving mmWave human sensing from coarse recognition to high-fidelity human modeling and systematic evaluation."

**Source Type:** [LOCAL]

### Privacy-Preserving Visible-Infrared Person Re-Identification (PP-VI-ReID)

**Summary:** Addresses privacy risks in 24-hour surveillance using Visible-Infrared (VI) cameras. Proposes a task that generates anonymized VI images to preserve privacy while enabling high-performance cross-modal retrieval, noting that current frameworks are ill-equipped for this specific cross-modal privacy need.

**Source Details:**
- Presentation: "Towards Cross-Modal Preservation, Consistency and Alignment for Privacy-Preserving Visible-Infrared Person Re-Identification"
- Presentation ID: edd208e75df26a2784a34a9cfca132ca83fc7363bbf2424c590c9cc266578d4b
- Timestamp: N/A (Paper Abstract)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/edd208e75df26a2784a34a9cfca132ca83fc7363bbf2424c590c9cc266578d4b.pdf`

**Verbatim Quote:**
> "However, these VI-ReID studies [8, 33, 36, 50] focus on retrieval accuracy and largely overlook the critical privacy risks. To address this, we propose the Privacy-Preserving Visible-Infrared Person Re-Identification (PP-VI-ReID) task, which generates anonymized visible-infrared images to preserve privacy while enabling high-performance cross-modal retrieval. Current privacy-preserving frameworks [1, 4, 15, 16, 19, 22, 23, 44, 47, 49] are ill-equipped for this task as their crude, 'one-size-fits-all' anonymization..."

**Source Type:** [LOCAL]

### Privacy-Aware Sensing for Contextual AI (XR/Passive Modalities)

**Summary:** Discusses the need to rethink the sensoring stack for XR and contextual AI. Highlights the use of passive modalities (like mmWave) that are privacy-aware, capturing outcomes of behavior (poses, trajectories) without exposing identity or appearance, contrasting with observational video data.

**Source Details:**
- Presentation: "Generative AI for XR and Identity-based Applications" (Workshop)
- Presentation ID: B9LmP2Jv3-g
- Timestamp: 9562.96-9682.55s
- Slide: N/A
- File paths: `storage/download-corpus/event-media/captions/B9LmP2Jv3-g.en.vtt`

**Verbatim Quote:**
> "So they can capture our poses, trajectories and gaze. But without access to the signals that generate them... it's time that we rethink the sensoring stack and think more about how do we take most of these multimodal observations and take these things that we have learned from computer vision and machine learning and apply the same principles there to sort of get the best of both worlds and also think about more passive modalities where the compute is privacy aware..."

**Source Type:** [LOCAL]

## Tensions And Caveats

1.  **Utility vs. Privacy Tradeoff:**
*   **Destructive vs. Generative:** Traditional masking/scrambling destroys spatio-temporal structure, degrading utility for downstream tasks (e.g., action recognition, pose estimation). Generative methods aim to preserve this structure but introduce complexity and potential artifacts.
*   **Source:** [EVIDENCE #1] (Event Streams), [EVIDENCE #11] (PrivateEyes).
*   **Quote:** "Current obfuscation methods, such as masking or scrambling, corrupt the spatio-temporal structure, severely degrading data utility for downstream perception tasks." [EVIDENCE #1]

2.  **Data Scarcity in Non-RGB Modalities:**
*   While mmWave and event cameras offer privacy benefits, there is a lack of representative, large-scale datasets compared to video-based datasets (e.g., ActivityNet). This hinders model training and generalization.
*   **Source:** [EVIDENCE #13] (M4Human), [EVIDENCE #21] (XR Workshop).
*   **Quote:** "Now all that is great but when we went to train a model for understanding the user's context from the sensor we figured out that we don't have a lot of representative data right you can see in contrast to other video based data sets right so you have like activity net and all these other data sets..." [EVIDENCE #21]

3.  **Cross-Modal Complexity:**
*   Privacy-preserving techniques are often single-modality. Extending them to cross-modal scenarios (Visible-Infrared, RGB-Event) is an open challenge, as "one-size-fits-all" anonymization fails to preserve cross-modal alignment necessary for tasks like Re-ID.
*   **Source:** [EVIDENCE #3], [EVIDENCE #7].
*   **Quote:** "Current privacy-preserving frameworks... are ill-equipped for this task as their crude, 'one-size-fits-all' anonymization..." [EVIDENCE #3]

4.  **Biometric Leakage in Wearables:**
*   Eye data from HMDs contains unique biometric cues (iris, periocular). Anonymizing these without losing gaze utility (critical for interaction modeling) is a specific, high-stakes sub-problem.
*   **Source:** [EVIDENCE #11], [EVIDENCE #19].
*   **Quote:** "Eye images are incredibly valuable but also deeply sensitive. They support gaze estimation, segmentation, interaction modelling and foveated rendering. Yet they also expose biometric iris and periocular cues." [EVIDENCE #19]

## Slide Implications

*   **Slide 1: The Privacy-Utility Dilemma in Human Tracking**
*   *Key Point:* Raw RGB/Vision captures identity but leaks privacy. Traditional anonymization (masking) destroys utility.
*   *Visual:* Comparison of Raw Event Stream vs. Masked (blurry) vs. Generatively Anonymized (structurally intact).
*   *Source:* [EVIDENCE #1], [EVIDENCE #11].

*   **Slide 2: Non-RGB Modalities as Privacy-First Sensors**
*   *Key Point:* mmWave radar and event cameras offer inherent privacy by lacking appearance data.
*   *Example:* M4Human benchmark for mmWave human mesh reconstruction.
*   *Challenge:* Data scarcity compared to video datasets.
*   *Source:* [EVIDENCE #13], [EVIDENCE #21].

*   **Slide 3: Generative Anonymization: The New Standard**
*   *Key Point:* Shift from destructive obfuscation to generative synthesis (Diffusion/VAEs) to preserve utility.
*   *Examples:*
*   Event Streams: Preserving spatio-temporal structure for action recognition.
*   Eye Data (PrivateEyes): Preserving gaze direction while removing iris identity.
*   VI-ReID: Preserving cross-modal alignment for 24/7 surveillance.
*   *Source:* [EVIDENCE #1], [EVIDENCE #3], [EVIDENCE #11].

*   **Slide 4: Future Directions: Privacy-Aware Sensing Stacks**
*   *Key Point:* Rethinking sensor stacks for XR and Contextual AI to include passive, privacy-aware modalities.
*   *Goal:* Capture behavior (pose, trajectory) without capturing identity.
*   *Source:* [EVIDENCE #15], [EVIDENCE #21].
