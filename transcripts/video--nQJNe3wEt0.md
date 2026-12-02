# FSFSplatter: Geometrically Accurate Reconstruction with Free Sparse-view Images within 2 minutes

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/36446

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

The core claim of this work is an end-to-end initialization and geometry-aware optimization that enables stable sparse-view reconstruction within two minutes. Rather than relying on longer per-scene optimization, FSFSplatter first constructs a geometrically consistent dense Gaussian scene and then constrains refinement with depth, normal, feature, and camera-pose priors. The backbone is a multi-view transformer that jointly predicts cameras, depth, and Gaussians. The design uses a DINOv2-style large model to estimate pose-free reconstruction attributes within a shared forward pass. FSFSplatter significantly reduces CD error. FSFSplatter maintains geometrically robust even relative to methods using default iterations or ground-truth cameras. Without per-scene optimization, surface error still reduces by at least 14.62% on DTU and 21.93% on Replica. FSFSplatter can be interpreted as a synthesis of foundation-model priors and explicit geometry-aware optimization.
