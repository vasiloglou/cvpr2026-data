# Attention Surgery: An Efficient Recipe to Linearize Your Video Diffusion Transformer

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/36615

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone. In this presentation, I'll be covering a recent CPR 26 paper, Attention Surgery, an efficient recipe to linearize your video diffusion model.

The ideas are proven as a dominating architecture within the video diffusion models. However, the quadratic complexity of self-attention poses a significant bottleneck. For instance, in Wan 2.1 1.3 billion, at a modest resolution of 480p, roughly 76% of the compute burden is associated with self-attention, while this proportion becomes even more overwhelming with higher resolutions and longer videos. Linear attention has appeared as a more scalable alternative with linear complexity, thanks to a reformulation of the similarity as a dot product of two decoupled projections that results in terms that can be precomputed.

And even nicer property is that it is shown that the causal linear attention can be rewritten as an RNN, where the memory remains constant regardless of the number of tokens. However, unfortunately, many studies have shown that the linear attention is under-expressive.

To mitigate the aforementioned issues, in this work, we present Attention Surgery, offering a lightweight recipe to turn a pre-trained state-of-the-art Softmax attention model into an efficient hybrid model that combines the efficiency of linear attention with expressiveness of Softmax. We show that by introducing learnable kernels for a linear attention branch and a block-wise distillation pre-training followed by a lightweight end-to-end fine-tuning, we can obtain an efficient hybrid model that is competitive to the original model under very modest training compute requirements.

Now let's dive into the proposed hybrid attention model and the distillation process. For a given query token I, we separate the source attention tokens into a smaller uniformly sub-sample set to which we attend with a more accurate but costly Softmax attention, and the rest majority that we attend to with a more scalable linear attention. Once we have the token separation mechanism specified, we define the hybrid attention comprised of Softmax attention terms and linear attention terms. With the hybrid attention defined, we introduce our attention distillation process in which we target learning the phi K and phi Q feature mappings for each block independently, where the teacher is Softmax attention and the student is the hybrid model, either matching their attention affinity matrices or directly matching the attention output values. Now let's look with more details into the learnable mappings, phi K and phi Q.

We define phi as a D-layer MLP with a degree P polynomial formulation. This design targets to first, address the lower transformation rank and expressiveness of the original linear attention that uses non-learnable ELU plus one definition for phi, and second, facilitate approximating the large dynamic range of exponentials with incorporated polynomial formulation.

Here we see in more details how our attention distillation pipeline looks like. For a pair of sample prompt and initial noise, we cache the per-block and per-denoising step trajectories of a teacher model that are used then for a number of iterations to match the corresponding activations in the hybrid student. The obtained gradients are then used to train phi K and phi Q parameters of the target distilled block while all other weights are kept frozen. Note that the distillation process doesn't require any video datasets and rather relies on textual prompts only. After the per-block distillation, we fine-tune the full model with flow matching for a small number of iterations, for example, just 1,000.

Defining a hybrid rate as a uniform sub-sampling ratio of the Softmax tokens, here we see qualitatively how the generated samples look like under a different number of numbers of blocks converted to hybrid attention out of 30, with various hybrid rates right after the block-wise distillation pre-training and before the end-to-end fine-tuning.

We observe that different blocks exhibit non-uniform error residuals due to the hybrid formulation under various hybrid rates. Furthermore, the compute complexity is a non-linear function of the hybrid rate. This illustrates an opportunity to optimize the heterogeneous hybrid architecture with various hybrid rates, given the characterized residual errors and the corresponding cost. So, under a compute budget, we can frame this as a constraint optimization problem that can be solved efficiently as a multi-choice knapsack. As an overview, our proposed recipe comprises of three steps: a layer-wise distillation of Softmax to the student hybrid attention to learn the phi transformations, optimizing a heterogeneous hybrid DIT architecture given the error residuals from step one, and a lightweight end-to-end fine-tuning.

As we observe with quantitative evaluations on VBench, various variants of our model offer a notable reduction in the compute while mainly preserving the generation quality. Also, our method performs quite competitively as compared to the state-of-the-art efficient diffusion models and the underlying Wan model as evaluated on VBench and VBench to benchmarks. Furthermore, a method-blinded human preference study with more than 500 paired comparisons showed that in 70% of the cases, our results are visually equal or better than the baseline Wan model.

Ablation studies demonstrate the effectiveness of our various design choices, including the block-wise distillation pre-training in our training recipe, the heterogeneous hybrid architecture optimization, and explore the space of linear attention phi projection architecture.

We also observe that the proposed hybrid attention has a significantly better scaling behavior as compared to the original Softmax attention and can run much more efficiently on mobile devices as assessed on Snapdragon 8 Gen 4.

And we end up with a set of qualitative video samples generated by our methods.
