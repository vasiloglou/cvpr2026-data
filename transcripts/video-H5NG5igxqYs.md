# RAMEN: Resolution-Adjustable Multimodal Encoder for Earth Observation

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39342

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

The RAMEN encoder is a resolution-adjustable multimodal encoder. Earth observation data is highly heterogeneous, meaning sensors differ in bands, spatial resolution, and temporal sampling. Existing foundation models address these aspects in isolation and produce fixed-size representations, limiting their applicability across the diversity of remote sensing tasks. RAMEN is a single encoder that handles bands, spatial, and temporal heterogeneity through three specialized resolution-aware modules. Our resampling module gives practitioners explicit control over spatial resolution at inference, enabling compute/performance tradeoff and high-resolution representations.
