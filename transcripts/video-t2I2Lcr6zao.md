# Hyperbolic Defect Feature Synthesis for Few-Shot Defect Classification

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/40073

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

With the increasingly diverse and refined market demands, industrial production is shifting from large scale, single product manufacturing to small batch, multi product manufacturing. Consequently, few shop defect classification has emerged as a critical research focus in intelligent manufacturing, drawing widespread attention from both academia and industry.
Industrial production is undergoing profound changes due to increasingly diverse and refined market demands, gradually accelerating from large scale, single variety production to small scale, multi variety production. Few shot defect classification has therefore emerged as a key area of research in intelligent manufacturing.
Attracting widespread attention from both academic and industrial communities, defect synthesis has emerged as a key strategy in few shot defect classification. By generating diverse training samples via augmentation pipelines, it directly addresses data scarcity and significantly enhances model generalization in real world industrial applications.
Recently remarkable progress has been achieved in both explicit defect image generation and implicit defect feature synthesis approaches. However, existing methods are always conducted in Euclidean space. Constrained by the flatness of Euclidean space, it is difficult to synthesize defect data containing complex structures.
In this paper we attempt to explore defect generation in hyperbolic space and propose a hyperbolic defect feature synthesis method. Our motivation for exploiting hyperbolic space is straightforward considering its advantages in modeling tree like hierarchical relationships.
For example, leather defects include various subcategories, such as glue, fold, and color; more granularly, colored defects further differ in hue, shape, and size. Quantitatively, the leather's defect contains five subcategories, with each category containing between nine and twelve instances.
With a tree depth of three the average branching factor reaches nine point three, indicating its exponential growth characteristic, especially apparent under the influence of synthetic data. Our HIPDFS method mainly contains three components: hyperbolic defect prototypes, defect manifold modelling in hyperbolic space.
At a defect residual adapter and a hierarchical defect contrastive learning module, we first obtain hyperbolic defect prototypes in a few shot settings, and then model the potential defect distribution via a wrapped normal distribution parameterized by these prototypes.
Subsequently a defect residual adapter and a hierarchical defect contrastive learning module are proposed to further optimize real and synthetic defect features in hyperbolic space.
Extensive experiments on the n b tech f s and n t d data sets under the few shot settings demonstrate that the proposed HIP dfs surpasses the Euclidean baseline by a large margin, showing promising prospects for defect synthesis in hyperbolic space.
