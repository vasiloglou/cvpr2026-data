# Revisiting F-measure Optimization in Multi-Label Classification: A Sampling-based Approach

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37539

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi everyone, it's my pleasure to present this work, revisiting F-measure optimization in multilabel classification, a sampling-based approach. Let's start with the task. The input is a D-dimensional feature vector and the label is a Q-dimensional binary vector. Q is the number of labels. Our goal is to learn the classifier that predicts Y.
There are many evaluation matrix for multi-label classification. In this paper, we focus on F-mentioned. It's the harmonic mean of precision and recall. So it works well when the label distribution is imbalanced. One common baseline is binary relevance. It makes label-wise decision by truncating probability as 0.5.
This method works for Hamming accuracy well, but it does not optimize F-measure. A known result on optimal F -measure predictions comes from Demziksky et al. Here the sum of y_j represents the label volume and the lambda_j_tau.
is the contribution score of the j's label when predicting with volume tau. However, applying this theorem brings two main difficulties. The first one is in training, estimating V which has Q -square entries. The second one is in inference.
Even after we estimate matrix B, computing lambda requires a matrix multiplication. Our first contribution speeds up the inference stage. The key observation is that matrix U has a constant school diagonal.
So by extracting these unique values into a long vector, we turn the optimization, we turn the multiplication into a convolution. This reduces complexity from cubic to Q square log Q. The second contribution makes training more stable using a sample than estimates framework.
In the literature, matrix V is estimated directly, first fixing J the sum of Vjk equals 1, which suggests a multinomial distribution. But in practice, MLC data sets are highly imbalanced, making this hard to train. So we take an indirect routine.
Instead of estimating V directly, we estimate the easier distribution. Let's let our sample labels. Then we can use Monte Carlo estimation on these samples to recover V. This essentially avoids training many multinomial estimators.
In experiment, this mapper gives consistent gains across different datasets. Another benefit is that the same model can optimize other matrix like Heming accuracy or subset accuracy. Their optimal prediction rule are shown here. And the required quantities can also be computed by Monte Carlo estimation using the same label samples.
This method constructs contrast with the prior approach which require training a separate model for each metric
