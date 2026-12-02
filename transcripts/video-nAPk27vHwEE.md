# Visual-RRT: Finding Paths toward Visual-Goals via Differentiable Rendering

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/36775

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

We propose Visual-RRT that enables visual-goal motion planning without explicit goal configurations. We unify differentiable-rendering-based exploitation with RRT-style exploration via frontier-guided search and inertial gradient tree expansion. Experiments show Visual-RRT outperforms prior works across simulated and real robots, achieving success rates from 19.3% to 75.2%. We utilize visual gradients as exploitation signals. RRT tree is expanded under visual gradient guidance. Based on this intuition, we propose an inertial-gradient expansion concept for our tree gradient-based exploitation. Inertia of gradients, e.g., moments, is propagated to nodes as the tree grows. This mechanism leverages expansion history during tree growth, enabling effective expansion while avoiding local minima.
