# β-CLIP: Text-Conditioned Contrastive Learning for Multi-Granular Vision-Language Alignment

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39608

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

CLIP is a powerful zero-shot vision-text model. CLIP is pretrained on pairs of images and short/course text data. LLMs can now generate detailed text for images, so there is renewed interest in aligning images with fine-grained detailed text.

Align hierarchical text with text-conditioned visual features to maximize dense alignment. Through text-conditioning, the hierarchy extracts dense supervision across granularities, directing attention to fine-grained visual features.

Both CE and BCE benefit the hierarchy, but behave differently. CE's softmax sharpens fine-grained discrimination. BCE's sigmoid favors long-text retrieval.

K-6 (caption + 5 sentences) enhances localized peaks for holistic scenes but shows less precise localization for granular details. K-36 (>30 phrases) yields spatially precise, high-contrast activations for semantic features.
