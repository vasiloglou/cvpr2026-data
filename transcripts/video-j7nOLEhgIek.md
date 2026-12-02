# SHARP: Short-Window Streaming for Accurate and Robust Prediction in Motion Forecasting

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/36177

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Trajectory prediction is a well-studied task. Transformer or GNN-based networks learn agent motion, map topology, and scene relationships.

Benchmarks feature constant time horizons per agent. In practice, scenes evolve gradually. Challenges include predicting from short history and leveraging long-term context when available, consistent predictions across multiple steps, and low latency.

SHARP architecture.

SHARP focuses on context nearby the predicted target position and guides the encoder without requiring refinement iterations or segment-wise decoding.

Evaluation setups: standard versus evolving scenes. Evaluation metrics include minADE, minFDE, and Brier-minFDE.

In practice, multiple agents are relevant per scene, but primary research focuses on single-agent setup. Single-agent evaluation considers only one agent, neglecting consistency across multiple agents. Joint metrics, per world, where each world contains one prediction for each agent. Average SHARP latency in multi-agent: 33ms per scene on an NVIDIA RTX 3090.
