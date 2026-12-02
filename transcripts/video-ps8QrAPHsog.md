# Spectrally Distilled Representations Aligned with Instruction-Augmented LLMs for Satellite Imagery

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/36812

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

The contribution of this work is threefold. First, we introduce Satxt, a spectrum-aware vision-language foundation model for satellite imagery that leverages spectral priors during training while operating exclusively on RGB inputs at inference. Second, we propose spectral representation distillation, a cross-modal unidirectional distillation technique that transfers multispectral priors from a frozen teacher into an RGB student via a lightweight projector. Third, we introduce spectrally grounded alignment with instruction-augmented LLMs, which aligns the distilled visual space with an instruction-augmented LLM using lightweight projectors, keeping both encoders frozen. This approach yields significant performance gains across zero-shot classification, retrieval, linear probe, and open-vocab segmentation tasks, all while using only RGB inputs.
