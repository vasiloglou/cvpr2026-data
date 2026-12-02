# CARD: Correlation Aware Restoration with Diffusion

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/36313

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone and welcome to our presentation. My name is Nikina Zakadi and I'm excited to share our work, CARD, Correlation-Aware Restoration with Diffusion, at the CVPR 2026 main track.

Diffusion models have recently become highly successful in computer vision. By learning the distribution of natural images, they provide powerful priors for solving inverse problems such as denoising, deblurring, and super-resolution. Recent diffusion-based restoration methods achieve state-of-the-art performance, but almost all assume independent i.i.d. Gaussian noise.

In real imaging systems, noise is frequently spatially correlated due to sensor readout and imaging pipelines. When correlated noise is modeled as i.i.d. Gaussian noise, the likelihood becomes incorrect, leading to biased posterior inference. This work focuses on correcting this mismatch while preserving the efficiency of diffusion-based solvers.

Existing image restoration methods broadly fall into three categories. Classical methods are training-free, but struggle with correlated sensor noise, while learning-based methods handle realistic noise better, but require retraining. More recently, diffusion-based methods such as DDRM enable efficient restoration using pre-trained generative priors, but still assume i.i.d. Gaussian noise. Our goal is to develop a training-free method that also handles spatially correlated sensor noise.

Before introducing CARD, I want to briefly review DDRM. DDRM combines a pre-trained diffusion model with a degradation operator to solve inverse problems under i.i.d. Gaussian noise. By applying a singular value decomposition to the operator, DDRM transforms the problem into a spectral basis where the components become independent, enabling efficient closed-form diffusion updates. However, under correlated noise, these components are no longer independent and the DDRM formulation breaks down.

CARD enables diffusion-based restoration under spatially correlated noise while remaining fully training-free. The key idea is to estimate the noise covariance matrix and apply a whitening transformation that converts correlated noise into independent Gaussian noise. Both the measurements and forward operator are transformed into this whitened space, after which standard DDRM updates can be applied using the same pre-trained diffusion prior. This allows CARD to correct the likelihood model and efficiently handle correlated noise without retraining.

We begin with a measurement model where the noise covariance sigma captures spatial correlations between pixels. Under correlated noise, the closed-form DDRM updates no longer apply. CARD addresses this through a whitening transformation using the inverse square root of sigma, converting the correlated noise into independent Gaussian noise. Once expressed in this whitened space, the standard DDRM restoration procedure can be applied without modifying the pre-trained diffusion prior.

To evaluate CARD under real-world correlated noise, we collected CIND, a dataset captured using a rolling shutter camera that introduces structured spatial correlations. The dataset contains 100 indoor and outdoor scenes at multiple noise levels, along with dark frames used to estimate the noise covariance matrix and construct the whitening transform using CARD.

This table shows denoising results on ImageNet under correlated Gaussian noise at three noise levels. CARD consistently outperforms existing methods across all settings. As noise increases, methods based on i.i.d. noise assumptions degrade significantly, while CARD remains stable.

We also evaluate CARD on more challenging inverse problems, specifically deblurring and super-resolution under correlated noise. CARD consistently achieves the best visual quality. Deblurring results contain sharper edges and fewer artifacts, while super-resolution reconstructions preserve finer structures and thin boundaries more accurately.

We further evaluate CARD on CIND. CARD consistently achieves the best visual quality. We can see that methods trained under i.i.d. assumptions such as DDRM and DDNM perform poorly. Methods such as APRID that is trained with correlated noise fails to recover fine details as well.

We additionally evaluate CARD under imperfect covariance estimation by perturbing the covariance matrix before whitening. CARD still outperforms DDRM even under 10% perturbation, showing strong robustness to realistic calibration errors.

We also study cross-sensor generalization by applying a covariance estimate from one rolling shutter sensor directly to images captured by another sensor without recalibration. CARD still outperforms DDRM, suggesting that rolling shutter noise correlations transfer well across devices.

In this work, we introduced CARD, a training-free framework that handles spatially correlated noise through covariance-aware whitening while remaining compatible with existing diffusion models. Our experiments show consistent improvements across multiple inverse problems, and future work will explore blind covariance estimation and more complex sensor noise models.

Thank you for your interest in our work. Please feel free to contact us with any
