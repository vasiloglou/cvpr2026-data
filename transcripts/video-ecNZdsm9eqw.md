# Interpretable and Steerable Concept Bottleneck Sparse Autoencoders

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37080

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

The majority of SAE latent neurons are not always useful for downstream tasks. We propose to prune the least interpretable and steerable neurons, and we can simply delete encoder/decoder rows/columns due to the SAE's linear structure. We first establish an SAE baseline, then perform SAE analysis by calculating a neuron interpretability score and a steerability score, and finally perform downstream steering evaluation using LLaVA.
