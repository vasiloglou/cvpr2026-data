# BuildAnyPoint: 3D Building Structured Abstraction from Diverse Point Clouds

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37403

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone. Today I will present our CVPR 2026 work, BuildAnyPoint. The goal is straightforward. From LiDAR, structure from motion, or very sparse and noisy point clouds, we recover structured 3D buildings. The key is not only completing points, but producing compact, editable, artist-style building meshes.

Let us start from two digital twin examples. The LOD model on the left is useful for navigation because it turns buildings into lightweight, queryable city geometry. The example on the right supports simulation, such as estimating urban heat islands and wind fields. Both applications need structured building models, not raw point clouds.

Existing methods insert an intermediate representation, but the raw observation is already difficult, sparse, noisy, and strongly distribution-shifted.

Point2Building is flexible, but loses detail. ArcPro reduces ambiguity with a fixed grammar, but loses flexibility on irregular buildings.

BuildAnyPoint makes the intermediate state explicit. Instead of relying on handcrafted grammar, it first recovers a dense and faithful point distribution, and then uses that distribution to guide mesh generation.

The core insight is that mesh generation is unstable when the input points are incomplete or noisy. If a generative model first recovers a complete and uniform point cloud close to the true surface, the downstream mesh generator has a much more reliable signal to read.

The overall framework is Loca-DIT, a loosely cascaded diffusion transformer. It converts raw input points into a final mesh through two sequential stages, rather than jumping directly from noisy observations to structured output.

The first stage is conditional latent diffusion. Given the input point cloud, the model recovers a more complete intermediate point distribution. A dense latent grid captures global spatial context, while a sparse latent grid refines the surface structure.

The second stage is a decoder-only transformer. It takes the recovered point distribution as conditional point tokens, and then autoregressively generates mesh tokens. This keeps the consistency of sequence-based mesh generation while avoiding overfitting to raw sensor artifacts.

During training, BuildAnyPoint uses several latent spaces with different responsibilities. They are not simply stacked together. They separately handle geometry recovery, sparse refinement, and token alignment, which makes cross-modal transitions more stable.

At inference time, diffusion samples from blank grids and conditional inputs to recover the target point distribution. The transformer then uses point tokens as a prefix and progressively generates mesh tokens. This is why the cascade is loose. Each stage is independent, but the representations remain aligned.

Once the recovered points are available, the model encodes them into point tokens that serve as the conditional prefix for mesh generation. The transformer then predicts the mesh token sequence like a language model. In other words, it sees a clean geometric prior, not raw sensor noise.

We evaluate the same model on three common urban point distributions: LiDAR, structure from motion, and sparse point sampling. The reconstruction pipeline is shared across all three scenarios.

The baselines tend to specialize. City3D is designed around LiDAR-like assumptions and generalizes poorly to structure from motion and sparse inputs. Point2Building can recover some outlines, but complex geometry often leads to inconsistent mesh inference.

BuildAnyPoint first reconstructs stable surface-supporting point clouds, and then generates clean, structured, low-polygon meshes. Quantitatively, it reaches the lowest chamfer distance for structured mesh abstraction, 0.036, with a 0% failure rate.

The intermediate representation is also useful on its own. Although it is designed as a bridge to mesh generation, the recovered point distribution is already a high-quality point completion result.

Compared with established completion baselines such as FoldingNet, PCN, PointTR, and AdaPointTR, our result is more complete and more uniform, and it better matches the ground truth surface structure.

On the LiDAR completion benchmark, BuildAnyPoint leads in F-score, chamfer distance, uniformity, and earth mover's distance.

The ablation study shows why both latent grids matter. Without the coarse dense grid, the model lacks complete spatial priors, and the generated points become chaotic. Without the sparse grid, it only recovers rough shape and can create double surface artifacts.

A traditional solver is not enough. The same generated point cloud still needs the autoregressive transformer to produce a valid structured surface.

In summary, BuildAnyPoint turns heterogeneous urban point clouds into compact, structured 3D buildings.

Thank you. Please visit the project page for the paper, code, data, and additional visual results.
