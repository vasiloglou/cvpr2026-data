# RankOOD - Class Ranking-based Out-of-Distribution Detection

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38049

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

A deep neural network classifier naturally induces a rank order across classes for each prediction. Semantically similar classes are closer to the class label, rank zero, and dissimilar classes are pushed away.

There are five main steps.

RankOOD training loss.

RankOOD score.

RankOOD achieves state-of-the-art results in near OOD detection on ImageNet-200, reducing FPR95 by 4.3% over the SOTA.
