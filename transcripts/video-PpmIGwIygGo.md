# Training-free, Perceptually Consistent Low-Resolution Previews with High-Resolution Image for Efficient Workflows of Dif

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39735

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello, my name is Hoige Seo from Seoul National University. Today, I will present our work, Training-free, Perceptually Consistent Low-Resolution Previews with High-Resolution Image for Efficient Workflows of Diffusion Models.

In real generative AI workflows, users often generate many images with different prompts or seeds before choosing the one final result. But generating every candidate in high resolution is expensive. So we ask, do we really need to generate all candidates in high resolution? Our goal is to generate low-resolution previews first, and then generate only the selected candidate in high resolution. The key challenge is that the preview must be perceptually consistent with the high-res final high-resolution image.

Our method is based on flow matching models. In these models, generation follows a learned velocity field. For rectified flow, the trajectory is approximately linear between Gaussian noise and the final data sample. This property is important for our method because it lets us reuse a previously computed velocity for efficient correction.

Ideally, if we generate a high-resolution image and then downsample it, the results should match the image obtained from a corresponding low-resolution trajectory. This property is called trajectory compliance. In practice, learned flow matching models do not satisfy this exactly. However, based on prior observations and empirical evidence, we assume that this compliance approximately holds and then focus on reducing the remaining mismatch.

The main issue is whether downsampling and the velocity model commute. In other words, applying the model in high resolution and then downsampling should match applying the model directly to the downsampled latent. We formulate this as a commutator-zero condition. However, as shown in the table, existing models such as Flux and Stable Diffusion do not naturally satisfy this condition. So we propose two training-free components: downsample matrix selection and commutator-zero guidance.

This slide shows our overall framework. We first sample in high resolution for the early steps because early denoising determines the global structure. Then, at a selected time step, we downsample the latent using a carefully selected downsampling matrix. After that, we continue sampling in low resolution while applying commutator-zero guidance. As shown in the example, our method preserves the high-resolution image structure better than the naive downsampling.

The first component is downsample matrix selection. Instead of using a fixed downsampling operation, we construct multiple possible downsampling matrices, then we choose the one with the smallest commutator norm. This gives us a downsampled latent that is more consistent with the original high-resolution trajectory. Importantly, this is training-free and does not require expensive optimization.

The second component is commutator-zero guidance. Even with a good downsampling matrix, errors can accumulate during low-resolution sampling. A direct correction using backpropagation would be too expensive. Instead, we use a fixed-point-like update that moves the low-resolution latent towards the downsampled high-resolution velocity. To keep this efficient, we reuse the high-resolution velocity computed at the downsampling time step. This is justified by the rectified flow property that nearby time steps have similar velocity fields.

We evaluate our method using both quality and consistency metrics. For low-level similarity, we use PSNR and FSIM. For perceptual similarity, we use DreamSim and DiffSim. We also use PIQE for no-reference perceptual image quality. We compare against the three baselines: reduced NFE, direct low-resolution generation, and naive latent downsampling.

Quantitatively, our method achieves about 1.5 times speedup while maintaining better perceptual consistency than baselines. On flux.1-dev, our method achieves the best PIQE, DreamSim, DiffSim, and PSNR among the preview methods. On Stable Diffusion 3.5-Large, our method also gives the best perceptual and low-level similarity scores.

Our method is orthogonal to temporal acceleration methods. Here, we combine our method with Taylor-Seer. Compared to Taylor-Seer alone, our combined method improves image quality and consistency while still achieving about three times speedup.

The qualitative results show the same trend. Reduced step sampling and direct low-resolution generation often change the composition, color, or object size. Naive downsampling is better, but still introduces visible mismatch. Our method produces low-resolution previews that are much closer to the high-resolution reference.

Our formulation is not limited to downsampling. The same commutator-zero idea can be applied to other operations such as translation and warping. With naive manipulation, artifacts or unintended objects can appear. With our guidance, the manipulated results better preserve the original.

We also perform ablation studies. First, downsample matrix selection matters. Choosing the matrix that the smallest commutator performs better than nearest, random, or argmax selection. Second, commutator-zero guidance also matters. Without guidance, both perceptual similarity and PSNR become worse. So, both components are important for the final performance.

We study the correction step size alpha and the number of guidance iterations M. As M increases, performance generally improves, but computation also increases. Also, each M has a reasonable optimal range for alpha.

Finally, we evaluate two assumptions. First, commutator-zero guidance actually reduces the commutator norm. As shown in the histogram, the commutator tends to decrease with guidance. Secondly, we validate the velocity consistency assumption. The cosine similarity with nearby velocity predictions remain high in our guidance range.

Thank you for your watching our presentation. For the code implementation, the full paper, and additional results, please visit our project page via URL or the QR code showing in the slide.
