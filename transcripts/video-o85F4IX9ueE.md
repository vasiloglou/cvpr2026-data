# Generalizable Sparse-View 3D Reconstruction from Unconstrained Images

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/40056

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

GenWildSplat is a new method for creating 3D scenes from just 2 to 6 phone photos in 3 seconds under any lighting. Prior in-the-wild methods are too slow, taking over 8 hours per scene, and they have poor generalization. They are also lighting-locked, meaning they cannot generalize to new lighting without re-fitting at test time. They are also pose-dependent, meaning COLMAP fails on sparse views. GenWildSplat solves these issues by using an appearance adapter, which is a disentanglement trick. This works because the model never sees the same scene under different lightings during training, yet by reconstructing each input view from its own light code while sharing canonical geometry, a disentangled lighting space emerges. GenWildSplat outperforms state-of-the-art methods on MegaScenes with 6 views, taking only 3 seconds compared to 8 hours for WildGaussians and 2.4 hours for NexusSplat, while also achieving better PSNR and LPIPS scores.
