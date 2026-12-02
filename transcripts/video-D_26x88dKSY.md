# Efﬁcient and Training-Free Single-Image Diffusion Models

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38208

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi, I'm Haojun, presenting efficient and training-free single image diffusion models. Single image generative models produce diverse images from a single image. Previous methods achieve these by training a CNN, taking hours. We build on the insight that the denoising diffusion objective in fact has a closed-form solution, a weighted average over the dataset. Applied to small image patches, this is tractable. No neural network, no training. To generate an image by denoising, we extract patches from the noisy image, denoise each in closed form, stitch them back, and repeat over time steps. We go coarse-to-fine, each scale is conditioned on the previous. From a single input, we generate diverse samples, megapixel in under one second, even gigapixel images in minutes. We also support retargeting, symmetrization, tiling, structure analogy, and text stylization, all training-free. Find us at our poster, project page, and code link here. Thanks.
