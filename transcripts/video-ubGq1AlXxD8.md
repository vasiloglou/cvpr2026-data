# Bootstrapping Multi-view Learning for Test-time Noisy Correspondence

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39447

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone. I'm Haochang Hao. Today I will present our work on BMAR, bootstrapping multi-view learning for test-time noisy correspondence.

Let's start from background. Real-world data often contains multiple views or modalities, such as different visual views or paired image and text. These views provide contemporary information beyond a single view.

Single-view methods cannot fully exploit the search information. Therefore, multi-view learning is important for more complete and robust perception.

However, in open world, views may be misaligned due to calibration, drift, or network delays. This can create global or local mismatches between views. We call this problem test-time noisy correspondence, or TNC. Here, the training data can be clean, but the test views may be noisy.

Existing reliable multi-view methods usually estimate the reliability from clean training data, so they face a train-test task gap when applied to noisy conditions.

Our key idea is to break this gap from two perspectives: data and model. We simulate TNC during training and use the revealed, corrected views as supervision for reliability learning.

We start from a clean multi-view training set, randomly select samples, and replace part of the views with views from other samples, while keeping most views correctly aligned.

The first input signal for our reliability estimator is the view-specific feature.

And the second signal is interview prediction uncertainty. We use normalized entropy to measure whether a view makes a confident or ambiguous prediction.

The third signal is interview prediction discrepancy, measured by average Jeffreys divergence. A larger discrepancy indicates stronger disagreement with other views.

Because the bootstrap corruption is known, we can directly supervise reliability. Clean views should have high weight, and corrupted views should have low weight.

The learned reliability scores are then used to reweight logits, suppressing mismatched views while preserving aligned ones.

We also optimize the standard classification loss on the fused prediction, so reliability learning remains task-oriented.

The final objective combines classification loss and bootstrap supervision loss.

On the feature vector datasets, BMAR consistently achieves the best average performance on the clean, 50% noisy, and 100% noisy settings.

This advantage also holds on larger datasets such as YouTube-Face, showing strong robustness across diverse scenarios.

When testing noisy ratios from 0 to 100%, the performance gap becomes larger as the noise increases, confirming the benefit of learning under bootstrap TNC.

The reliability distribution shows that clean views are assigned scores close to 1, while noisy views are close to 0. The t-SNE visualization also shows that the reliability weighting produces more discriminative and better representations.

The ablation study confirms that each is useful. In particular, on-the-fly resampling and interview discrepancy are key components.

Parameter analysis also shows that BMAR remains stable across a wide range of parameters.

We further construct some RDT, a raw multimodal benchmark with RGB depths and text views. The text descriptions focus on visible objects and spatial relations.

The generated text is concise but informative, with high-frequency terms mainly describing objects and spatial relations.

These cases show that BMAR assigns low weights to misaligned views and high weights to aligned views, effectively resisting TNC in raw multimodal data.

Our code and datasets are available. Thank you for your attention.
