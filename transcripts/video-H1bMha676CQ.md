# Faster-GS: Analyzing and Improving Gaussian Splatting Optimization

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/36550

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello. In our paper, we present a plug-and-play 3D Gaussian splatting method that trains up to five times faster than current implementations and requires significantly less GPU memory. To achieve this, we surveyed recent papers to identify the most effective performance optimizations. In our new framework, we combine these and add additional improvements to increase cache coherence and further integrate multiple low-level optimizations. On the popular Mip-NeRF 360 dataset, our method reduces training time by more than 75% and GPU memory usage by 30%, all while keeping the same output quality and number of primitives as in the original Gaussian splatting implementation. We also significantly outperform other recent baselines. Additionally, we extend our approach to support dynamic scene reconstruction where we also observe major performance improvements. Thanks for watching.
