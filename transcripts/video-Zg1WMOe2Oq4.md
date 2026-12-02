# Poster Session 2 & Exhibit Hall w/ Coffee Break [4:00-6:00]

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37870

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello and welcome. I'm Hwan Kim, and in this video, I'll present our work, ChimeraLoRA: Multi-Head LoRA-Guided Synthetic Datasets. This is joint work with my collaborators from the Machine Learning Lab at Postech and Naver AI Lab.

Let me begin by motivating our problem. When we train a classifier with balanced and abundant data, the model wants a decision boundary that aligns well with the underlying class structure.

In practice, however, training data is often imbalanced and limited to only a few images per class. In this regime, the learned decision boundary becomes skewed toward the majority, yielding a biased classifier whose predictions are no longer trustworthy.

This is not merely a theoretical concern. Specialized domains such as medical and satellite images often suffer from limited data due to acquisition cost. Likewise, long-tailed distributions are pervasive in space system and object classification, where rare categories are severely underrepresented.

A natural approach is to supplement the missing data using generative models. Pre-trained diffusion models such as Stable Diffusion can synthesize images from a text prompt alone in a zero-shot manner.

Yet, zero-shot generation has well-known weaknesses. Firstly, it suffers from semantic misalignment. The prompt of a photo of a bass may produce a fish instead of a guitar. Second, it incurs distribution shift. Generated handwritten digits look starkly different from real MNIST samples.

To overcome these issues, recent work introduces few-shot guidance by fine-tuning the diffusion model with LoRA adapters on the available few-shot real images. For example, image-wise guidance trains a separate LoRA for each individual image, while class-wise guidance trains a single LoRA over all images of a class. Each strategy, however, has its own limitation.

Specifically, image-wise LoRA achieves high fidelity but offers low diversity. Class-wise LoRA, by contrast, captures broader class priors and offers high diversity but loses fine-grained details. Our goal is to combine the benefits of both post-methods, achieving high fidelity and high diversity simultaneously.

We introduce a multi-head LoRA architecture. We decompose the adapter into a shared LoRA matrix A, which encodes class-level priors, and multiple per-image LoRA matrix B, each capturing image-specific characteristics. To preserve coherent semantics during training, we apply semantic boosting using Grounded SAM to extract object bounding boxes, ensuring the shared adapter focuses on the target object.

At generation time, we compose the shared LoRA A with a mixture of the per-image LoRA Bs, using mixing coefficients sampled from a Dirichlet distribution. This Dirichlet-weighted merging allows us to interpolate smoothly across the few-shot images, producing synthetic samples that are both faithful to the class and rich in variation.

To assess the quality of our synthetic data, we analyze the synthetic-to-real gap from two perspectives. Qualitatively, we visualize real and synthetic images using t-SNE. Our synthetic samples show tight within-class alignment with real images while preserving clear cross-class separation.

Quantitatively, we measure two standard metrics against the few-shot real reference, FID and CLIP score. Here, ChimeraLoRA achieves both the lowest FID and the highest CLIP score among competing methods, implying the lowest synthetic-to-real gap.

In addition, we evaluate downstream classification tasks trained with synthetic images. In the few-shot scenarios, including medical and satellite domains, our method consistently outperforms previous methods. In the long-tail scenarios, we observe the same trend. These robust gains demonstrate the practical utility of our synthetic images for data-scarce settings.

Here are three takeaways. To summarize briefly, we propose ChimeraLoRA, a multi-head LoRA diffusion framework that generates diverse and high-fidelity images for improving few-shot and long-tail classification. For more details, please check out our paper. Thanks for watching.
