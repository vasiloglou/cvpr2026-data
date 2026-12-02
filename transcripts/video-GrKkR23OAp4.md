# Think-Then-Generate: Structural Chain-of-Thought Reasoning for Consistent 3D Generation

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39468

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

The overall framework of our method consists of two main stages: before generation and during generation. Before generation, we propose 3D blueprint CoT, which includes semantic parsing and planning. During generation, we propose cross-view semantic appearance alignment and 3D refine CoT. The correct process of 3D refine CoT is shown here. MLLM 1 and MLLM 2 identify issues in the generated images, and then a voting mechanism is used to select the better image.
