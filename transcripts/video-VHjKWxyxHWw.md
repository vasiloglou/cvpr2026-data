# Block-Sparse Global Attention for Efficient Multi-View Geometry Transformers

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37765

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi everyone. We're presenting Block-Sparse Global Attention for Efficient Multi-View Geometry Transformers, a novel method to reduce the computational bottleneck in large-scale reconstruction with recent transformer-based V4 models. I'm Brian, and this work was done with Christian, Jens, and Bastian at the Computer Vision Group at Art of H Aachen University.

First, a brief recap of VGGT, a recently proposed architecture for V4 3D reconstruction and pose estimation. VGGT receives multiple input images and applies a frame-wise vision transformer to encode them into patches. For each frame, it adds a number of special tokens, including one camera token and four register tokens. These patch and special tokens are then fed into a series of alternating frame-wise and global attention blocks called the aggregator.

After the aggregator, the camera tokens are fed into a lightweight camera head to regress camera poses, and the patch tokens are fed into DPT heads to predict depth maps, point maps, and point tracks. While VGGT performs exceptionally well, the runtime of global attention layers grows quadratically with the number of image patches. For large input scenes, that means more than 90% of the total runtime is spent in global attention blocks. So in this work, we ask, how can we reduce the compute required for global attention in VGGT?

We first observe that the global attention map is highly sparse, a small number of entries show large activations after the attention softmax. This effect is most pronounced in the patch-to-patch attention in the middle layers. The outer layers, on the other hand, show no significant activation.

Motivated by this observation, we were curious about how each layer affects the task performance. To this end, we perform a layer-drop intervention, where we gradually disable global attention layers. We investigated the difference between starting from both sides, from the beginning, the end, or from the middle of the aggregator, and measure how performance changes.

We find that dropping layers from the middle hurts performance the most, indicating that the middle layers are the most important. Layers at the front or the back of the aggregator seem to be less important for task performance.

Based on these findings, we propose to apply an adaptive block-sparse attention mechanism to reduce the compute of global attention without changing model parameters. This mechanism is suitable for the performance-sensitive middle layers because they are sparse. Although the outer layers are not as sparse, they seem to be less important for task performance.

We first group keys and queries into blocks, then for each block, we apply an average pooling to compute a single key and query vector. We then compute the similarity score between pairs of blocks and select blocks based on an adaptive threshold. The resulting block mask is then fed into an off-the-shelf block-sparse attention kernel. This approach is training-free and kernel-agnostic, making it easy to use. The threshold combines top-k selection and CDF thresholding, adapting the block mask to the layer and ensuring we always drop a recent bound of tokens.

Recall that VGGT uses camera and register tokens in addition to the regular patch tokens. We apply sparse attention only to the patch-to-patch regions while keeping all interaction with special tokens fully dense. We find this helpful for preserving performance, especially at high sparsity ratios.

In addition to VGGT, we also apply our method to Pi3 and MapAnything, and evaluate on common benchmarks for pose estimation and point map estimation. We find that as we increase the sparsity ratio, the performance drops as expected, but even at high sparsity ratios, our method retains a competitive performance level.

We also tested on longer sequences to measure the speedup for large input. The performance remains quite stable at all tested sparsity ratios, and we achieve up to three times speedup compared to the original model.

In qualitative results on pose estimation, we see that the overall trajectory remains similar as sparsity increases, only the accuracy in fine details is reduced.

For point map estimation, we observe a similar pattern. The overall structure is preserved with slightly blurred details as sparsity increases.

To summarize, we find that global attention in VGGT and similar models show irregular and highly sparse patterns, especially in the intermediate aggregator layers. These middle layers are most important for task performance. We presented a training-free adaptive block-sparse attention mechanism that exploits these findings to increase end-to-end inference speed by up to three times with competitive task performance.

Thank you for listening, and if you found these insights interesting, feel free to scan the QR code to visit our project page.
