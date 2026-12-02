# EgoPoseFormer v2: Accurate Egocentric Human Motion Estimation for AR/VR

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39050

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone. I am Genyu. Today I will present our CVPR 2026 highlight paper, EgoPoseFormer V2: Accurate Egocentric Human Motion Estimation for AR and VR. This is joint work with my collaborators from Meta, KAUST, and the Max Planck Institute.

Our task is to estimate full-body human motion from egocentric headset observations. Given synchronized multi-view frames captured by the headset, the model predicts the wearer's complete 3D body motion. The outside in motion capture shown here is only used as reference ground truth during evaluation and is not available to the model. This enables real-time avatar animation directly from the user's egocentric video stream.

Egocentric pose estimation is challenging because most of the body is only partially visible and many joints are outside the headset's field of view. Sparse fisheye cameras provide limited geometric cues, while self-occlusion makes joints disappear and reappear over time. The model must therefore infer invisible full-body motion while keeping the avatar smooth and stable.

EgoPoseFormer V2 is an end-to-end transformer that maps multi-view egocentric frames to a full 3D body trajectory. It uses a single holistic body query and a coarse-to-fine design. First, the model predicts an initial 3D pose. Then, it projects the coarse keypoints back to the images and uses them as anchors for refined attention. The model also predicts uncertainty and runs at 0.8 milliseconds per frame on GPU.

Our key architectural idea is to use one body-level query instead of one query per joint. This keeps computation constant across different body representations. The query is initialized with identity and headset pose, giving the model body shape and viewpoint information. A causal temporal design also allows online, frame-by-frame inference.

A second key idea is scaling beyond manually labeled data. We use a teacher-student auto-labeling pipeline to convert tens of millions of unlabeled egocentric frames into training supervision. This helps the student adapt to more diverse users, environments, lighting, and motions. For a lightweight MobileNetV4 student, auto-labeling alone reduces wrist MPJPE by 13.1%.

On EgoBody3M, EgoPoseFormer V2 achieves state-of-the-art performance. It reaches 4.02 centimeters MPJPE and 4.99 centimeters wrist MPJPE, improving over prior methods. It also reduces temporal jitter by 51.7% compared with EgoPoseFormer V1. Together with 0.8 millisecond GPU latency, our model is accurate, smooth, and real-time.

Here we compare our prediction with ground truth. Although the model only observes sparse headset views, it recovers plausible full-body motion, including challenging arm and torso movements. The motion is also temporally stable, which is crucial for realistic AR and VR avatars.

To summarize, EgoPoseFormer V2 is a scalable egocentric motion estimator for AR and VR. It combines a holistic body query, coarse-to-fine refinement, and teacher-student auto-labeling. The result is accurate, smooth, and real-time motion estimation from sparse egocentric observations. Thank you for watching. Please visit our project page for the paper, code, and more results.
