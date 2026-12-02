# PixelRush: Ultra-Fast, Training-Free High-Resolution Image Generation via One-step Diffusion

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37825

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi everyone. Today I'll present PixelRush, our CVPR 2026 work on ultra-fast, training-free high-resolution image generation. The goal is to generate high-quality 4K images from pre-trained diffusion models without high-resolution fine-tuning, and do it in seconds rather than minutes.

Uses want high-resolution images not only for more pixels, but for sharper details and better visual quality. However, pre-trained diffusion models are usually reliable only near their native training resolution. There are three common routes to 4K, and each has a problem. Fine-tuning can improve quality, but high-resolution data is scarce, training is memory-heavy, and the model may become resolution-specific.

Direct inference is a training-free method. We don't need to train with data. The quality is unstable, often causing object repetition and layout drift, and the scalability is limited because the model cannot go to ultra-high resolution beyond 4K.

Training-free patch-based methods are highly flexible and work out of the box, but they are slow, often requiring several minutes to process a single 4K image. Their key advantage lies in scalability. They can generate ultra-high resolution images well beyond 4K without running into GPU memory limitations. For this reason, we adopt patch-based methods as our starting point.

So our goal targets this gap, training-free, high-quality 4K generation and super-fast.

Our contribution is an efficient, practical pipeline that surpasses current SOTA in FID while being 16 to 34 times faster. PixelRush generates a 4K image in just 20 seconds, compared to over 5 minutes with existing methods. Next, I'll present about our design to achieve this result.

First, we need to understand why current patch-based method are very slow. Prior cascade methods take the coarse upsampled latent, perturb it to full Gaussian noise, and then run many denoising steps. This is expensive because it treats refinement almost like generation from scratch.

Our key observation is that the coarse upsampled latent already contains the global structure. It may be blurry, but the layout and low-frequency content are already there. So PixelRush does not noise it all the way to time step T. Instead, we use partial inversion, perturb only to an intermediate time step K, then use a one-step refiner to add missing details. This changes refinement from full generation into detail synthesis. The main idea is, do not destroy the structure you already have.

Once refinement is reduced to detail synthesis, a new challenge arises, ensuring that those details are both seamless and sharp. Boundaries between independently refined patches may misalign, as illustrated in the red box. Moreover, the limited number of refinement steps can lead to oversmoothing, diminishing the original image's texture, as shown in the yellow box.

PixelRush solves this with Gaussian blending. Patch centers carry higher weight, edges lower, so overlaps merge smoothly. At the same time, distilled few-step models risk oversmoothing textures. PixelRush counters this by injecting controlled noise before refinement, giving the model variation to recover sharper details.

Together, Gaussian blending and noise injection ensure that one-step patch refinement delivers both continuity and crispness.

In the main comparison, baselines use standard SDXL with 50 refinement steps, while PixelRush uses SDXL Turbo with one-step refinement. At 4K, prior training-free methods take hundreds of seconds. PixelRush reduces this to about 20 seconds on a single A100, while also achieving the best FID. The key point is that PixelRush enhances both speed and quality. It achieves optimal resolution scalability while delivering a superior speed-quality trade-off compared to current state-of-the-art methods. This demonstrates the broad applicability of our approach.

Qualitatively, PixelRush preserves global structure and produces sharper, more natural details because partial inversion keeps the coarse layout and one-step refinement focuses on missing high-frequency information. Our method could work with different base model like SDXL and Flux, it also have the ability to generate flexible aspect ratio.

To summarize, PixelRush makes training-free 4K generation practical by avoiding redundant full denoising. It keeps the coarse structure, uses one-step refinement for missing details, and fixes patch artifacts with Gaussian blending and noise injection. The takeaway is simple, high-resolution refinement should add details, not regenerate the whole image. Thank you.
