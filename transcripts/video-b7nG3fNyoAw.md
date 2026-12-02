# Test-Time Training for LiDAR Semantic Segmentation under Corruption via Geometric Inlier Discrimination

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39043

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

LiDAR semantic segmentation is a fundamental task in autonomous driving, which aims to classify each point in a LiDAR point cloud into predefined semantic categories. However, LiDAR sensors are susceptible to various environmental conditions, such as rain, fog, and snow, which can lead to significant performance degradation. To address this, we propose a novel test-time training approach that leverages the geometric consistency of LiDAR data. Our method introduces a geometric inlier discrimination task as an auxiliary self-supervised objective, which helps the model to distinguish geometry-consistent inliers from synthetic off-manifold outliers. We demonstrate the effectiveness of our proposed method through extensive experiments on the SemanticKITTI-C dataset, showing that it consistently outperforms existing methods under various corruptions.
