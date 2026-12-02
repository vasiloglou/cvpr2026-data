# KAMP: Knowledge-Anchored Multimodal Pretraining Framework for Medical Image Representation

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38708

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

This work is to improve medical presentation learning by using richer biomedical information such as pathology, genomics, and clinical tests. In many medical AI tasks, especially cancer-related diagnoses, medical images alone provide important visual information, but they may not fully capture the underlying biomedical characteristics of the disease.
To address this limitation, we propose CAMP, a knowledge-anchored multimodal pre -training framework. The core idea of it is to use large language models generated personalized medical knowledge as a semantic anchor. This anchor helps medical image representations align more effectively with other biomedical modalities, which reducing the negative impact.
of modality pairs and cross-modal noise. Let me begin with motivation. Differential biomedical modalities provide complementary information. Medical images such as MRI and CT scans offer organ -level
The lesion level visual evidence, pathology images, provide cellular and tissue level information, and genomics reveals molecular mechanisms behind the disease progression. In principle,
Combining these modalities should help us learn more powerful and clinically meaningful representations. However, in practice, this is very challenging. First, pale and multimodal medical data are difficult to obtain and the pathology and genomic data often require
invasive procedures, specialized equipment and strict privacy protection, as a result only a limited number of patients have complete image pathology genomics data. Second, different modalities have very different statistical properties and semantic
Graduality existing pre-training methods has limitations.
Single modality methods only learn from medical images, so their semantic supervision is limited. Dual modality methods align medical images with another modality such as text, pathology and genomics, but they may suffer when the two modalities provide
common inconsistent signals trigger modality methods use more biomedical information but more modalities may also introduce more noise and unstable alignment
We use a light language model derived personalized textual knowledge as a semantic anchor instead of directly facing all modalities to align the generated knowledge, provide patient-specific diagnostic and help stabilize the alignment between medical images and biomedical evidence.
Now I will introduce the overall framework of CAMP. CAMP is trained in the three stages. The first stage is knowledge supervised aligner pre-training and the second stage is zero RPO based optimization of the knowledge generator where the pre-trained aligner is frozen and used as a reward model. The third stage is aligner...
retrieving with refined knowledge. And this slide shows the main few -shot classification results. We compare the KEMP with several representative baselines. And this slide
Provides a feature space visualization, the purpose of this visualization is to show whether the learned image representations form meaningful clusters. We compare CAMP with strong baseline methods on two data sets.
This visualization provides qualitative evidence that camp improves representation quality. The model learns a more semantically structured feature space. This is important because a well -structured representation space usually leads to better generalization in few -shot downstream tasks.
Thanks.
