# DeX-Portrait: Disentangled and Expressive Portrait Animation via Explicit and Latent Motion Representations

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/36826

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

We introduce DexPortrait, a novel approach capable of generating expressive portrait animation driven by disentangled pose and expression signals. As shown in the video, our model supports the combined control of facial expressions and head poses from different sources. DexPortrait represents pose as an explicit global transformation and expression as an implicit latent code. First, we design a motion trainer to learn pose and expression encoders for precise, disentangled driving signals. Then we inject pose transformation into the diffusion model via a dual branch conditioning mechanism and expression latent via cross attention. Finally, we design a progressive hybrid classifier free guidance for faithful identity consistency. Upcoming experimental results will show our model outperforms baselines.
