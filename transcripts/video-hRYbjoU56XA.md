# GLINT: Modeling Scene-Scale Transparency via Gaussian Radiance Transport

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/36452

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

A single alpha value cannot satisfy both photometric and geometric objectives. To represent transparent glass, alpha equals one, transmittance ignored. Alpha blending forces an uninnable compromise between geometry and appearance. The first surface a camera ray hits captures geometry and material attributes via rasterization. Cue one, depth discrepancy. Wherever interface and transmission depths disagree, two surfaces overlap in one pixel, glass. Cue two, low diffuse albedo. Specular dominant regions, complementary to depth cue. Meshes via TSDF fusion from rendered depth maps. Same scene, four methods. Ours obtains coherent glass interface, clean surfaces, while baselines struggle to model transparency.
