# SparVAR: Exploring Sparsity in Visual AutoRegressive Modeling for Training-Free Acceleration

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37901

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

The VAR model is a very popular autoregressive model for image generation. However, it suffers from high computational costs during the inference process. To address this, we propose SparVAR, which accelerates the inference of VAR models by leveraging the sparsity of the attention mechanism.


Our research reveals three key characteristics of the attention mechanism in VAR models. First, there is a strong attention sink, where early tokens are consistently attended to by subsequent tokens. Second, there is cross-scale activation similarity, meaning that the activation patterns are highly similar across different scales. Third, there is pronounced spatial locality, where the attention is primarily focused on local regions.


Based on these findings, we propose a cross-scale sparse attention mechanism, or CSLA. This method effectively reduces the computational cost by skipping redundant calculations and focusing only on the most important tokens.


Our experimental results demonstrate that SparVAR achieves significant speedups compared to the baseline, while maintaining high image generation quality.
