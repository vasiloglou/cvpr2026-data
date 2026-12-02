# UniRefiner: Teaching Pre-trained ViTs to Self-Dispose Dross via Contrastive Register

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39216

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone. I will present UniRefiner, a post-hoc framework that makes pre-trained ViTs more spatially reliable for dense prediction without changing their architectures.

Large pre-trained ViTs have strong semantics, but their token maps can be spatially unreliable. Using the same input image, we visualize several ViT backbones. Across models, many tokens do not align with local clues, such as object bodies or contours.

The issue is not that the entire feature map is useless. Regular and spurious tokens coexist within the same map. Here, regular tokens follow the object, location, and contour. Spurious tokens are misaligned with their corresponding local visual evidence. This motivates a token-level refinement. Preserve the regular tokens and remove or redirect the spurious ones.

Previous works define artifacts as high-norm activation. We define a spurious token broadly: any token that fails to encode location-aligned semantics. Based on this definition, UniRefiner teaches pre-trained ViTs to self-dispose of these spurious tokens through a universal post-hoc refinement process.

Before the method, let us first look at the refinement dynamics. After UniRefiner, the spatial structure becomes much cleaner across different ViTs. This shows that the problem is widespread, but also that it can be rapidly refined.

So, how does UniRefiner work? There are two key steps. First, we explicitly identify diverse spurious tokens. Second, we redirect their signals into contrastive registers, so image tokens can preserve regular, location-aligned semantics.

We identify three types of spurious tokens, and each type has a different diagnostic cue. The first type is fixed pattern tokens. We sample an unrelated reference image and compare source tokens with reference tokens. If a source token remains highly similar to some token from an unrelated image, it is unlikely to represent local visual content. It behaves like a fixed template shared across images, so we mark it as a fixed pattern token.

The second type is global proxy tokens. We use a composite image to reveal them. We concatenate the source and reference images and extract features from this shared context. If a source region token becomes highly similar to tokens from the reference region inside the composite feature map, but remains dissimilar to the standalone reference feature map, it's likely using global scene context as a proxy and ignoring its own local evidence.

The third type is attention hijackey tokens. This case cannot be diagnosed by feature similarity alone because the failure comes from self-attention. Attention hijackey tokens show an imbalanced one-way information flow. They read from dominant tokens as queries, but are rarely read by others as keys or values. As a result, they absorb external semantics while losing their own local identity. We therefore detect them by tracing asymmetric attention flow across layers.

Given this diagnosis, we introduce contrastive registers. Standard registers only add extra learnable slots without telling the model what to absorb. UniRefiner assigns explicit roles. Image tokens preserve regular semantics, while register tokens absorb detected spurious signals.

This slide shows the training pipeline of UniRefiner. On the student side, we insert Gaussian noise boundaries as register slots and fine-tune the ViT with LoRA. The output contains image tokens and register tokens. On the teacher side, the frozen ViT provides noisy token-level supervision. Its output is a mixture of regular tokens and spurious tokens. Therefore, our first operation is to split this mixture with the spurious token detector. The first filtering operation is similarity matching. We compare source region tokens with semantically unrelated regions. If a source token is highly similar to an unrelated semantic region, it is unlikely to be a reliable local descriptor. The second filtering operation is attention flow analysis. Attention hijackey tokens read information from dominant tokens as queries, but are rarely read by other tokens as keys. We merge these two filters to obtain the spurious mask and treat the remaining teacher tokens as regular tokens. Then, UniRefiner assigns two roles. Student image tokens are aligned with regular teacher tokens, so they preserve location-aligned semantics. Student register tokens are aligned with detected spurious tokens, so unwanted signals are redirected into the register region. A uniformity term further separates image and register tokens, preventing spurious signals from leaking back into the image region.

UniRefiner consistently improves segmentation and depth across different backbones, making large-scale VLMs surpassing the vision-specialized models.

UniRefiner also improves vision-language dense prediction, where both localization and language alignment matter, suggesting that it does not destroy vision-language knowledge, but makes it more spatially usable.

Beyond standard benchmarks, we find an interesting application. Large-scale pre-trained VLMs already contain rich world knowledge. However, before refinement, this knowledge is often trapped in coarse or noisy token maps because many spatial tokens are corrupted by spurious signals. After UniRefiner, the same model can directly perform zero-shot, fine-grained localization. For example, refined EVA-CLIP can highlight cargos in remote sensing scenes, recognize Optimus Prime, and localize cartoon characters. This suggests that the application potential of existing vision-language models has been underestimated. Once their spatial tokens are refined, their learned world knowledge can become dense, localized, and directly useful.

To summarize, spurious tokens in large vision transformers are diverse and abundant. UniRefiner detects them and redirects their signals into contrastive registers. As a result, large pre-trained VLMs become strong dense predictors without architecture changes.

Thank you for watching. Please visit our project page for the paper, code, and more visualizations.
