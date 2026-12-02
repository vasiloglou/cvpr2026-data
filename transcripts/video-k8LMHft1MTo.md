# 2ndMatch: Finetuning Pruned Diffusion Models via Second-Order Jacobian Matching

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39432

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Their distance can contract or expand along different directions, resulting in different images. But diffusion model already add noise during training, so naive JM does not work. It is a scalar value characterizing the amount of stretching or shrinking about the trajectory of point over the time interval [t0, t0 + t1]. FTLE, sigma t1(x) ~ lambda max, where lambda max is the largest eigenvalue of J transpose J and J = dxt0 + t1 / dxt0.
