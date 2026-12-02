# Towards Open-Vocabulary Industrial Defect Understanding with a Large-Scale Multimodal Dataset

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38309

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, my name is Cai Jingyi. Today I will introduce our paper Towards Open Vocabulary Industrial Defect Understanding with Large Scale Multimodal Data Set. And this page is our abstract.
In this work, we propose a large-scale multi-model industrial defect dataset containing more than one million image text pairs. This dataset supports a wide range of downstream tasks, including classification, segmentation, retrieval, captioning, and generative modeling.
Our core idea can be explained with a simple example. If Van Gogh could paint sunflowers, it means he did not simply see sunflowers, he truly understand their structure, shape and visual characteristics. So the same idea applies to industrial defects. If a model can generate realistic defect image, it suggests that model has learned the appearance, texture and variation patterns of defects. Based on this idea,
We designed a generative model based framework for industrial defect understanding. In this paper, we first build a foundation model and then we hope to distill it to a student model and this student model can only use to detect the defect.
defect and with only 100 to 200 images it can achieve 90% accuracy and we hope to deploy it into the real factory
In this paper, we first introduce our data set. It contains approximately 1 .24 million image text pairs across 63 manufacturing domains, including packaging products, screws, metal components, cement materials, and electronic device. The data also covers 421.
Defects categories such as scratches, dents, crack, losing parts, dents and damaged surface. Finally, in this page, we showed a model architecture and the application results on industrial defect classification of object detection and segmentation.
And we can see the classification can get 96.7 % accuracy, and the object detection and segmentation are very near to SORTA, and we need only less than 5% labeled data required. This is the simple introduction of our paper. Thank you everyone.
