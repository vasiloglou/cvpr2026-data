# Planning in 8 Tokens: A Compact Discrete Tokenizer for Latent World Model

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38105

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

The common issue is high rollout latency. Recent world models are largely motivated by the video generative model, which mainly focus on the realistic and aesthetic generation. Many latent tokens are required to capture the details, leading to high generation cost and increased latency. Such cost make decision-time planning with world model infeasible. Navigation world model taking up to 3 minutes per episode on RTX 6000 Ada.

To achieve this, we build our encoder compact around a frozen pretrained vision encoder DINOv3 which already abstracts away low-level visual details in favor of semantic understanding.

The latent tokens capture modular scene elements.
