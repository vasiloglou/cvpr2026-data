# ReHyAt: Recurrent Hybrid Attention for Video Diffusion Transformers

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38538

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi. In this presentation, I'll be covering our CVPR 26 paper, ReHyAt, Recurrent Hybrid Attention for Video Diffusion Transformers, which is a joint work with Amir Habibian at Qualcomm AI Research, Amsterdam.

The ITs have emerged as a dominant architecture for video diffusion models. However, the quadratic complexity of self-attention remains a major bottleneck. For example, in Wan 2.1 1.3 billion, at a modest 480p resolution, around 76% of the total compute is spent on self-attention, and this fraction becomes even more dominant at higher resolutions and longer video length.

Linear attention has been proposed as a more scalable alternative, reducing complexity to linear by decomposing the similarity function into separate projections, which enables pre-computation of key terms.

In particular, an appealing property is that causal linear attention can be reformulated as an RNN, resulting in constant memory usage regardless of a sequence length. However, prior work has consistently shown that linear attention lacks sufficient expressiveness, leading to noticeable quality degradation.

In this work, we build on hybrid attention models such as attention surgery, which already improve efficiency by combining linear and softmax attention. However, these models still suffer from quadratic memory and compute growth, and importantly, cannot be converted into an RNN. Our goal is therefore to efficiently turn a pre-trained state-of-the-art video diffusion model into a true RNN. We achieve this by defining a temporally structured causal hybrid attention, where within a local temporal chunk, we use softmax for expressiveness, and for longer range past dependencies, we use linear attention for efficiency. As a result, we obtain a device-friendly RNN formulation that is linearly scaling with the sequence length and strong empirical performance reaching VBench score of 84 with minimal training cost.

Now let's dive into further methodological details. For a given chunk T, we define a hybrid linear softmax attention as follows. Dependencies within the current chunk of TC frames are modeled using a more expressive but costlier softmax attention, while dependencies to past tokens are captured using linear attention, and future dependencies are removed to enforce causality. To enable information flow across chunks, we introduce a temporal overlap of TO frames between the consecutive chunks. Notably, this overlap is applied to the key and value representations, while the query remains restricted to the current chunk size of TC.

We then derive an equivalent RNN formulation, which is used after training during inference. As a result, the compute per step is bounded by TC plus TO, which is significantly smaller than the full sequence length.

After processing each chunk, we update the state variables S and Z, which computationally summarize the past information and enable efficient attention along the frames.

We parameterize phi as a D-layer MLP with a degree P polynomial extension. This design improves the expressiveness of linear attention, overcoming the limited rank induced by the standard non-learnable ELU plus one mapping. The polynomial formulation further enables better approximation of the exponential kernel, capturing its large dynamic range more effectively. Let me now summarize the overall pipeline of our method. First, we perform a block-wise distillation where we transfer the behavior of the full bidirectional softmax attention teacher into our causal recurrent hybrid attention in order to learn the phi feature mappings. Next, we apply a lightweight end-to-end fine-tuning, which helps recover any remaining quality gaps after distillation. Finally, we formulate the model into a chunk-wise RNN at inference time, enabling efficient processing with constant memory and linear compute complexity.

Now moving on to the quantitative results. First, in terms of quality versus compute trade-off, ReHyAt consistently improves efficiency while maintaining high quality compared to the Wan 2.1 baseline model. Across benchmarks, including VBench and VBench 2, our method performs strongly against both the original model and the other state-of-the-art efficient video diffusion methods. We also conducted a human preference study showing that the perceptual quality remains pretty competitive.

Here we analyze the key design components. First, we study the effect of chunk size and chunk overlap, controlling the number of latent frames generated at each step and the amount of context that is shared between chunks from both the computational and the resulting model quality perspectives. Here we observe that a chunk size of two or three and an overlap of one is sufficient to obtain competitive results. Next, we evaluate the impact of causal distillation, showing no effective quality loss while enforcing the causality. Finally, we compare against existing token merging methods, readily applied on the same baseline model, and we observe that our approach provides a significantly higher quality.

A key advantage of ReHyAt is its scaling behavior. We observe that the compute burden scales much more favorably as compared to the standard attention, as well as the hybrid model proposed in attention surgery. Importantly, we also validate this with on-device measurements on Snapdragon 8 Gen 4. The results show that ReHyAt significantly reduces memory read and improves latency scaling with video length, making it highly suitable for mobile deployments.

Finally, here are some qualitative examples generated with our proposed method. These samples demonstrate that we can obtain high visual fidelity and temporal consistency while substantially improving the efficiency and scalability. Thank you very much for your attention.
