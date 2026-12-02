# BiGain: Unified Token Compression for Joint Generation and Classification

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37406

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello, this presentation introduces BiGain, which explores training-free token compression for diffusion models. The setting is joint generation and classification. The same diffusion backbone can be used for sampling images and for diffusion-based classification through class-conditioned denoising scores. The goal is to study inference cost reduction without trading generation quality as the only criteria.

The starting point is the standard denoising diffusion formulation. At time step t, the model receives a noisy sample and predicts the injected noise. The same noise predictor supports iterative generation, and it can also be evaluated under different class conditions. Most token-reduction methods for diffusion are mainly evaluated by synthesis quality, such as visual quality or FID. This work keeps that requirements, but also considers whether classification behavior is preserved. Recognition can depend on edges, textures, small objects, and high-contrast boundaries, which may be affected by compression.

For diffusion classification, all candidate classes share the same sample, time steps, and noises. Each class is scored by the denoising error, and the predicted label is the class with the lowest average error. The reduction should therefore be compatible with repeated class-conditioned evaluations. In this slide, the reduction operator maps unlatent tokens to a shorter sequence for cheaper computation and then restores the output lens expected by the denoising block.

BiGain explores two training-free operators. L-GTM is used for merging smoother regions, and IE-KVD is used for reducing attention cost while keeping queries full-resolution. The point of the framework is practical. It does not change the denoising weights. It explores whether token compression can better preserve the generation-classification trade-off when the same diffusion backbone is used for both purposes.

L-GTM applies a frequency scorer to hidden-state tokens with Laplacian filtering as the default. In each spatial grid, the lowest-frequency token is selected as a destination token, and the remaining tokens form the source token set. Source and destination tokens are then matched by cosine similarity. The selected pairs are merged by equal-weight averaging, and the unmerged step restores the original sequence lens.

IE-KVD reduces attention cost by downsampling only keys and values. Queries tokens remain full-resolution, so the output keeps its original spatial localization. The downsampling operator blends nearest-neighbor sampling with average pooling, controlled by the interpolation-extrapolation factor. The design aims to balancing the low-frequency and high-frequency information for better keeping both the classification ability and generation ability.

The experiments use Stable Diffusion 2.0 and the classic Diffusion Transformer on multiple datasets, including ImageNet-1000, ImageNet-100, Pets, and COCO2017. We use accuracy and the mean average precision as the evaluation metrics for the classification task and FID for the generation task. The experiment results show that our two operators can overall preserve the classification ability better than the baselines, namely token merging for the L-GTM and token downsampling for the IE-KVD, while keeping the generation quality.

In summary, BiGain explores an inference-time compression rule for existing diffusion models when generation quality and classification utility both matters.
