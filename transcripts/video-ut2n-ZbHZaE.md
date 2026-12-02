# GFRRN: Explore the Gaps in Single Image Reflection Removal

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37959

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

In this work we identify two long-standing gaps in the field of single image reflection removal resolve them, ultimately achieving results that surpass the SOTA. We will first present several common settings of single image reflection removal. The first setting only outputs an estimate of the transmission layer, such as R_r_w.
The second setting estimates both the transmission layer and the reflection layer, such as a cone. Due to factors such as overexposure, the equal in the second setting no longer holds. Thus the third introduces an unsupervised residual term for correction. Moreover, methods of this setting often use pre trained models for feature extraction.
Building on previous work, we propose a fourth setting, which bridging the semantic gap and training data gap. The right figure shows a visual comparison of the results under different settings. This is the overall architecture of g f r r n, which uses d s i t as the baseline.
Previous work typically uses models trained on classification as feature extractors, which can provide semantic priors, but they are not specifically designed for image reflection removal. To address this, we insert several learnable monoblocks into the swin transformer and jointly train them with the rest of the network, thereby aligning the semantic information.
We validated our viewpoint through c k a analysis. We also performed feature visualization analysis. Next, we discuss the training data gap.
We have conducted statistics on commonly used real-world datasets and found that there is currently a severe lack of high-quality training datasets with reflection labels, while there are already a large number of real training datasets without reflection labels. Synthetic datasets is also a common approach.
Atypical current synthesis method select two images then blend them. Real-world data sets and synthetic data sets use different reflection layer, leading to a gap between the training data. The most direct solution is to uniformly use Blender minus transmission layer as the reflection label.
However, this method still contains a large amount of residual edge information from the transmission layer, which greatly limits the model performance.
To address this issue, we introduce a simple two-dimension low-pass filter as a label generator to remove residual edge information from the transmission layer, thereby providing a stable supervisory signal and ultimately eliminating the training data gap.
Due to factors such as defocus, reflections are typically low-frequency and we use Fourier analysis demonstrate this viewpoint. Therefore, we design gaflb based on aflb. Reflection intensity varies greatly across different regions. Therefore, using the trade off agent attention sa baseline, we design dynamic agent attention.
We compared our method with others on five commonly used public text data sets and surpassed the SOTA results in all cases. This is the visual comparison between the results of competitors and ours. As can be seen, we present clearer transmission layers with minimum residual reflections.
We have also captured a test data set named Gapfree, which is a high quality data set containing reflection labels, and we will continue to update it. Thank you for your attention. If you have any questions, please feel free to contact us via email.
