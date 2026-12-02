# STAvatar: Soft Binding and Temporal Density Control for Monocular 3D Head Avatars Reconstruction

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/36794

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

We propose a soft binding framework and a temporal adaptive density control strategy to reconstruct high-fidelity 3D head avatars from monocular videos. Our method captures more expressive details and faithfully reconstructs regions that are frequently occluded.

Motivation: A, hard binding forces Gaussians to remain relatively static within the triangle coordinate frames, thereby limiting their ability to capture fine-grained details. B, transiently visible regions, such as mouth interiors, often exhibit low average positional gradients, which impedes effective Gaussian densification. Though, positional gradient only reflects geometric inconsistencies and often loses texture details, which hinders the addition of Gaussians in high-frequency regions.

A, input preparation. In addition to a fixed identity reference image and its UV position map, we further rasterize the vertex offsets between reference mesh and control mesh to obtain a UV displacement map as input. B, UV adaptive soft binding framework. We construct a dual-branch network to predict a feature offset map in UV space, from which an offset is sampled for each Gaussian. This offset is added to the coarsely estimated parameters to get final parameters. The final images are then rendered using Gaussian splatting. Clip, fused perceptual error criterion. We first construct a perceptual error map by combining app one map and app two map to bias in the map. Then we estimate the 2D projection of each Gaussian using the recorded attributes, based on which the fused perceptual error is computed.

FTC clusters video frames according to flame parameters into structurally coherent groups, ensuring that transiently visible regions remain consistently observable within each cluster. By applying ADC within these clusters, FTC enables more targeted densification and allocates additional Gaussians to frequently occluded regions, such as mouth interiors and eyelids.

Self-reenactment results.

Cross-reenactment results.

Comparison of self-reenactment.

Comparison of cross-reenactment.

Ablation study.

Visualization of UV adaptive sampling's points.

Comparison of Gaussian primitive counts within the mouth interior between the vanilla training strategies and FTC.

Comparison of PSNR performance across different methods during training.

Thank you for watching.
