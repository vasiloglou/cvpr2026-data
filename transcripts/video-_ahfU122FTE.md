# TWEO: Transformers Without Extreme Outliers Enables FP8 Training And Quantization For Dummies

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/36374

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

The problem is that FP8 hardware is ready, but models are not. Why FP8 matters? Modern accelerators expose native FP8 tensor cores. FP8 can reduce memory bandwidth and improve throughput. But Transformer activations develop values far outside FP8's comfortable range. The failure mode is that extreme activation outliers stretch scaling ranges. Training can overflow or suddenly explode. Post-training quantization faces a harsh clipping-versus-rounding trade-off. The practical cost is that systems keep sensitive modules in BF16/FP32. Quantization becomes per-token, per-channel, or rotation-heavy. The hardware's simplest fast path is left unused. Our goal is to make FP8 training and W8A8 inference work with the simplest implementation path.
