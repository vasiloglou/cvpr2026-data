# Learning to Identify Out-of-Distribution Objects for 3D LiDAR Anomaly Segmentation

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39046

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

LIDO, a novel approach for 3D LiDAR Anomaly Segmentation. We directly model the feature space, distinguishing between known and unknown classes, without using anomalies in training. A new set of mixed real-synthetic Out-of-Distribution LiDAR datasets based on popular autonomous driving benchmarks to mitigate domain gaps. Strong results among various autonomous driving benchmarks with different LiDAR sensor configurations. Real-time efficiency. The Semantic Head generates the semantic predictions and build per-class prototypes for inlier classes. It is optimized with: Weighted Cross-Entropy Loss, Lovasz Loss, Prototype-based Loss. The Contrastive Head follows the objectsphere loss principle, considering anomalies all points whose feature vectors have norm below a certain threshold.
