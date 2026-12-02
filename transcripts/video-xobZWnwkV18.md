# Accelerating Diffusion via Hybrid Data-Pipeline Parallelism Based on Conditional Guidance Scheduling

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37325

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone. I'm Uisoo Jung from KAIST. Today, I will present our CVPR 2026 paper, Accelerating Diffusion via Hybrid Data-Pipeline Parallelism based on Conditional Guidance Scheduling. This is joint work with my colleagues at the KAIST Data Mining Lab.

Diffusion models have become the backbone of image and video generation, but their long inference latency remains a key bottleneck, motivating extensive acceleration research. Among these directions, multi-GPU distributed inference has emerged as a promising direction for accelerating generation. So, there are two representative approaches: DistriFusion, which uses patch-based data parallelism combined with tensor parallelism, and AsyncDiff, which uses pipeline parallelism via asynchronous denoising. They will be our main baselines throughout the talk.

However, these methods face clear limitations. Multi-GPU distributed inference is training-free and powerful, but existing methods still suffer from several issues. First, patch-based data parallelism degrades output quality due to artifacts at patch connection boundaries. Second, pipeline parallelism suffers from error accumulation caused by heavy asynchronous communication. As shown in the figure, these limit speedups to slow on two GPUs.

Here is our key insight in one sentence. The conditional and unconditional CFG passes form a natural, artifact-free data split for data parallelism, and when combined with pipeline parallelism in the interval where their discrepancy is minimum, they constitute a hybrid parallelism that achieves a beyond-linear 2.3 times speedup on two GPUs. So, the rest of the talk explains why this works.

Let's start with the analysis behind it. Classifier-free guidance predicts two noises at every step: a conditional noise and an unconditional noise. We exploit the gap between them to decide when parallelism is safe. So, we define the denoising discrepancy as the relative MAE between the two. Relative MAE at time T equals the expected L1 distance between epsilon C and epsilon U, divided by the expected L1 distance of epsilon U. Intuitively, it measures how much the conditional path diverges from the unconditional one at each step. When we measure this over 5,000 MS-COCO prompts, the curve consistently forms a U-shape, which naturally splits denoising into three stages. So, we define the boundaries tau 1 and tau 2 are set automatically by the discrepancy itself.

Based on this analysis, our hybrid parallelism works as follows. The noise latent XT is fed into two branches, the conditional and unconditional passes, and we apply different strategies across the three stages. In the warm-up stage, each branch learns independently with only ordinal communication, as called condition-based partitioning. In the parallelism stage, adaptive parallelism switching kicks in, where the two branches learn in parallel with conditional exchange for maximum acceleration. Finally, in the fully-connecting stage, we merge them again with condition-based partitioning for final refinement.

For the switching points, tau 1 is selected as the first step where the discrepancy slope becomes near zero, and tau 2 is set tau 1 plus K steps, where K controls the speed-quality tradeoff. This method can be dynamically and automatically select the switching point to preserve the quality and maximize the acceleration. We also provide the detailed algorithm in right side.

The framework also naturally extends to more than two GPUs. Through the extension, framework can scale gracefully to four and eight GPUs.

Now to the results. On two GPUs, our achieves a 2.31 times speedup on SDXL and 2.07 times on SD3, outperforming both DistriFusion and AsyncDiff while preserving quality. Also, gain scales to 3.41 times on SDXL and 3.5 times on SD3 with four GPUs, conforming generality across both U-Net and Diffusion Transformer architectures. Qualitatively, our preserves global coherence and fine details closer to the original.

For sensitivity analysis, the parameter K controls the speed-quality tradeoff. Smaller K preserves fidelity, larger K boosts speed. We find K equals 5 sit on the Pareto frontier, dominating both prior methods. For high resolution scalability, our method maintains the best acceleration across resolution on H200 GPUs. It achieve high acceleration at various high resolution, consistently outperforming the baselines.

To summarize, our method is a hybrid parallelism combining condition-based partitioning and adaptive pipeline parallelism. The contribution is a unified training-free parallelism paradigm that generalizes across U-Net, Diffusion Transformer, and high-resolution settings with minimal communication cost. Code is available at the GitHub link and the QR code shown. Thank you for listening.
