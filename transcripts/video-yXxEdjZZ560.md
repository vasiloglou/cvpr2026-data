# Region-Adaptive Sampling for Diffusion Transformers

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39293

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone. Today I will present our work, Region-Adaptive Sampling for Diffusion Transformers, or RAS. Diffusion models generate high-quality images, but inference is slow because they require more sequential denoising steps. Our key idea is simple. Instead of updating the whole image uniformly, we allocate more computation to important regions and less computation to the less important ones.

Here, we visualize the predicted noise during diffusion sampling. We observe that the model gradually focuses on the semantically meaningful regions, such as the main object. These regions contain more details and need more refinement, while many background regions change more slowly. And this motivates our region-adaptive sampling.

To verify this, we match the similarity of focused regions between the adjacent steps using NDCG, and the curve shows consistent high similarity, meaning that the model's focus is temporally stable. Therefore, we can use the previous step to predict which regions should be updated in the current step.

And RAS divides tokens into fast-update regions and slow-update regions. Fast-update tokens are forwarded through the DiT model, while the slow-update token computation and reuse, we reuse the cached noise from the previous steps. And then we merge the newly computed noises and cached noise to form the full prediction, and this reduces the computation while keeping the full latent structure.

And we identify the fast-update regions from the predicted noises. Fast-update regions usually change more rapidly compared with the previous step. So we try both L2 norm and the standard deviation and found that the standard deviation works better. And we also add some techniques like starvation prevention, accumulated error resetting, and the dynamic sampling ratio scheduling to maintain the generation quality.

And this slide shows the sampling frequency of different regions. So RAS naturally updates the main subject and the detailed areas more often, while the background regions are updated less frequently. This shows that RAS performs structured semantic-aware computation allocation, rather than just random token dropping.

And during the experiments, we evaluate RAS on Stable Diffusion 3 and Lumina-Next-T2I, and RAS achieved up to 2.36 times speedup on Stable Diffusion 3 and similar speedup on Lumina-Next-T2I with negligible quality degradation. And also, the human evaluation shows that most users find the generated images comparable to the default dense sampling. In summary, RAS is a training-free acceleration method that exploits regional heterogeneity and the temporal continuity for efficient diffusion transformer generation. And that would be all of my presentation, and thank you for listening.
