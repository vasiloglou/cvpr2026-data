# DPL: Decoupled Prototype Learning for Enhancing Robustness of Vision–Language Transformers to Missing Modalities

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38915

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, I'm Zhicheng. Today I will present our work, DPL, decoupled prototype learning aimed at enhancing the robustness of vision language transformers to missing modalities. In real world scenarios, multimodal models often face incomplete inputs due to sensor failures, data collection limits, or privacy concerns.
While existing pre prompt-based methods adapt representation extraction, their prediction has remained static. Conventional fully connected layers computer class scores the same way regardless of what's missing, leading to corrupted logits and sharp performance drops. This architectural inconsistency prevents models from fully exploiting missing modalities. We introduce decoupled prototype learning, the DPL here.
So here is the DPL framework workflow. DPL has three major components: decoupled prototypes, similarity scoring, and adaptive learning. Okay, our key innovation here is a missing-aware prediction framework that selects tailored prototypes for each modality configuration. We decompose these prototypes into image-specific and text-specific components.
This ensures that when the modality is missing, only the available modality's prototype part contributes to the similarity scoring, aligning the decision boundary with the input. To optimize these prototypes, we use an adaptive arcface margin loss to ensure class separable ability under varying data quality.
Additionally, we introduce the prototype relational contrastive loss, PRC here. PRC ensures that prototypes of the same class remain semantically coherent across different missing scenarios while separating those of different classes. We evaluate the DPO on three major benchmarks.
MMIMDB, the photo 101, the UPMC photo 101 naturally and the heat for means. All right. Did people consistently outperform sort of methods like MMP and DCP? Notably, it works effectively as a standalone head and could integrates seamlessly with existing prompts, achieving consistently performance gains.
DPL also shows superior robustness across different backbones, like Clip and ViLT, even on the severe like 90% modality loss. Here are some sample results to show the backbone compatibility. We take the results based on combining with the MAP.
on the 70% mixed missing on the Heat4Means dataset. In conclusion, DPO provides a missing-aware prediction strategy that complements existing representation learning, is flexible, robust and compatible with various architectures. Check out our code on GitHub, it will be available very soon. Thank you for listening.
