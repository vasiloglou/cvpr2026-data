# MuCo: Multi-turn Contrastive Learning for Multimodal Embedding Model

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39056

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

The standard InfoNCE loss function is defined on query-target pairs. The effectiveness of this approach depends heavily on the batch size, as more negatives are needed for more negatives. This leads to two main issues. First, the cost issue: more negatives require a larger batch size, which means many extra image forwards. Since image tokens dominate compute, this is expensive. Second, the coverage issue: treating each query-target pair independently ignores the many other valid queries derivable from the same image, meaning the supervision signal is wasted.
