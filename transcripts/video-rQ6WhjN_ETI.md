# PTC-Depth: Pose-Refined Monocular Depth Estimation with Temporal Consistency

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38173

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Priors can estimate scale, but monocular geometry alone does not physically constrain it. The same appearance can support multiple metric interpretations. Single-image geometry fixes rays, not absolute distance. Relative depth can be consistent even when metric scale changes. Why it works? It learns strong scene and object priors, often predicts plausible metric scale, and is reliable in training-like environments. Why it is still limited? Scale is inferred from a prior, not directly observed from monocular data, and heavily depends on learned dataset priors. UniDepth flickers across frames, while VDA overestimates the scene scale. Forest RGB is also out-of-distribution. UniDepth loses geometric consistency, and VDA still shows unstable accumulated structure. PTC-Depth maintains a more coherent 3D reconstruction by tracking metric scale over time.
