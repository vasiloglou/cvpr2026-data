# RMAE-ProGRess: Advancing Semantic Segmentation in Unstructured Environments

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39750

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone. My name is Manish Purtil. Today I'll be presenting the CVPR 2026 paper on RMAE-ProGReSS, advancing semantic segmentation in non-structured environment. The authors of this paper are myself, Manish Purtil, and Professor Dr. Danda B. Rawat, affiliated with Howard University Center of Excellence in AI ML in the Department of Electrical Engineering and Computer Science.

Semantic segmentation is a critical and challenging computer vision task. The challenge is quite multiplied when there is the unstructured scenes because of the irregular terrain, dense occlusions and ambiguous boundaries. For example, on the right-hand side in this image, we can see the boundaries of the grass, bush, and the tree are quite visually similar. Similarly, this has the critical applications in defense robotics, battlefield scenarios, search and rescue missions, and multi-domain operations. So, given this critical and challenging situations, we need a specialized and accurate semantic segmentation models for unstructured scenes.

In the related work, we can see a lack of standardized benchmark and reproducible baselines in unstructured scenes, limited work that reduces the depth of ViT-based model to carry out the semantic segmentation work, and the standard decoder designs are not tested in unstructured environments. So, the contributions of our work is, we present a reduced MAE encoder, we present a novel ProGReSS decoder, and we conduct the comprehensive benchmarking on the off-road environment datasets, which is Rellis-3D and RUGD. And then we achieve the state-of-the-art results on these datasets.

These are the different off-road environment dataset, Rellis-3D, Rellis-3D-C, which is the coarse-grained variant of the Rellis-3D, RUGD, and the RUGD-Common, which are which contains the 14 classes that are common to Rellis-3D and RUGD. Similarly, we have the evaluation metrics. Most importantly, we used mean intersection over union for the major comparison in our work.

This is the system diagram of our proposed model. First, we have the RMAE encoder, which is the depth-reduced version of the ViT-MAE base model, with depth being reduced from 12 to 8 to 6 to 4 and reduced parameter count. We get the four feature maps from the encoder, which we convert into pyramid structure using feature-to-pyramid module. The feature maps the pyramid feature maps are then passed into the decoder to generate the segmentation output.

Here are the different parts of the ProGReSS decoder, progressive leapwise fusion PLF, which is the top-down fusion of non-contiguous pyramid features that includes the self-fusion at the deepest level, lightweight channel attention with residual, which is the pooling-free 1x1 concatenating per-channel per-pixel with residual only applied at the deepest level. And then we have the bottleneck feature fusion with which aggregates all the four features into one single feature map.

We first conduct the comprehensive benchmarking of the standard state-of-the-art models by training all these models for 160k iterations on Rellis-3D and RUGD datasets. And then we also train our ProGReSS decoder model with with different proposed encoder variants from 4L to ViT base models. And then we we can see that our model has achieved the state-of-the-art performance on the Rellis-3D and RUGD datasets. Similarly, for the RMAE-4L variant of our model, this has achieved the best parameter count as compared to all of these models and a very comparable VRAM uses.

Similarly, on the Rellis-3D-C dataset, our model achieves the best performance in terms of mIoU and also the per-class IoU for four different classes are also the best as compared to other different models. Now we conduct the zero-shot segmentation from the using the model trained on Rellis-3D on the common classes in RUGD. We can see relatively the best performance is seen using our ProGReSS decoder model.

In the ablation studies, as we plug in our ProGReSS decoder to different encoders, we can see as compared to other standard decoders, our model has performed quite well. Except for the ResNet model, but still for the ResNet model as well, the parameter count for our ProGReSS decoder is quite competitive as compared to other different models. Similarly, to check the effectiveness of the decoder components, we can see when no any parts of the decoder are added, then we have some performance. But when we keep on adding one block at a time, then we have increased performance. Similarly, at this point, when all are used, we achieve the best performance of 56.90. And then when again we start removing LCAR and PLF and self-fusion modules, and then we have the reduced performance.

These are the qualitative visualizations. The predicted results of our model are quite comparable with the ground truth as compared to the Swin-base and the DeepLabV3+ models. Especially in these red regions, we can see how our model performs well as compared to these standard models.

In conclusion, we introduced RMAE-ProGReSS for semantic segmentation in unstructured environment. We proposed RMAE encoder and ProGReSS decoder achieving state-of-the-art performance on Rellis-3D, Rellis-3D-C, and RUGD datasets. Our model demonstrated relatively strong robustness under domain shifts and zero-shot transfer.

Thank you. Please feel free to reach out if there are any questions or suggestions.
