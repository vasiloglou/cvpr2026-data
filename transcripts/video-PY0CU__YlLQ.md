# TC-Padé: Trajectory-Consistent Padé Approximation for Diffusion Acceleration

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39633

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

The practical goal is accelerating generation in the practical industry-standard low-step regime, 20 to 30 steps, without retraining.

Existing caching methods, for example, DeepCache, TaylorSeer, fail significantly when the step count drops to 20 to 30 steps. This is due to increased timestep intervals, where fewer steps mean larger gaps between evaluations. Exponential decay of similarity, where cached raw features become misaligned, causing severe trajectory drift. And limitations of polynomials, where Taylor expansion-based methods like TaylorSeer suffer from error accumulation outside local neighborhoods, which is the finite radius of convergence.

Instead of predicting raw features x_t, TC-Padé predicts the residual between layers, where R_t equals x_t minus x_t prime. Residuals exhibit significantly higher temporal similarity across timesteps compared to raw absolute features. We use three historical full-activation residuals to predict the current residual. The final feature is reconstructed as x_t prime equals x_t plus 1 plus R_padé_t.

Experimental results for generation quality and speed. For text-to-image, Flux.1-dev, 20 steps, we achieve 2.88x speedup with minimal FID loss, 24.14 versus 22.38. Outperforms ToCA, A-DIT, TC-Padé, and TaylorSeer in PSNR, SSIM, and LPIPS. For text-to-video, Gen-2, 1-1.3B, 20 steps, we achieve 1.72x speedup on VBench-2.0. Best practical efficiency-quality trade-off. Class-conditional image, DIT-XL/2, 1.46x speedup with superior FID and inception score over reuse-based baselines.

In conclusion, we identified the failure of polynomial prediction methods in practical, low-step diffusion regimes. We proposed TC-Padé, utilizing Padé approximation on residuals to faithfully capture non-linear, phase-dependent dynamics. We introduced adaptive TSI and step-aware strategies to maintain trajectory consistency.
