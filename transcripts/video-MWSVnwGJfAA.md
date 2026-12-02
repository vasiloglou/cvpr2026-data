# MedLIME: A Distribution-Aligned and Evidence-Supported Framework for Medical Saliency Explanations

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37424

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

So, hello everybody. I am Raghav and today I will be presenting our work MedLIME, a distribution aligned and evidence supported framework for medical saliency explanations, which was accepted at CVPR 2026 as a highlight. And this work was done in collaboration with Xingjian Li and Min Zhu from Carnegie Mellon University.

So, coming to the problem. So, the problem that we are trying to solve is we want to localize abnormalities in medical images, and we are given only the image level labels of whether there are normal or not, and we want to get pixel level information of what is where an abnormal patch lies within the image. And because this is a medical domain, we need to do this in a black box fashion as we don't have access to the model internals. And for such approaches, usually LIME is a very famous framework used as it can do this in a black box manner. But we find that LIME has several shortcomings which we have listed here. So, first of all, it performs off-manifold patching, that is zero or mean masks pushes the image out of the training distribution. It uses predefined algorithms for segmentation which might not extend across domains, that is the unstable superpixel problem. And finally, like clinicians use previous cases to judge new ones, LIME doesn't have any such thing within it.

To overcome these limitations, we propose three innovations on top of LIME, which are generative masking, supervised test-time adaptation, and evidence-based regularization.

So, this is the overall framework of MedLIME with all these stages, and I'll be going through each of them in detail in the next slides.

And also this shows the loss that at the bottom shows the loss that we want to optimize over to get our saliency map for the image using the MedLIME algorithm.

So, first of all, generative masking. So, here the idea is first we partition the image into non-overlapping patches of predefined sizes, and then we pass it through an MAE for reconstruction. So, this ensures that the images before they reach the backbone that we want to explain are within the domain and are more and follow the LIME assumption. So, the image on the bottom right shows how generative masking creates images that are well within the domain. And on the left, we show this through embeddings, so we extract embeddings and perform a t-SNE plot of images with and without generative masking, and the ones with generative masking are seen to be closer to the ground truth image, hence following LIME's proximity assumption.

So, in test-time adaptation, we first freeze the backbone that we want to explain so as to preserve the model's decision boundary, and then we perform geometric processing on the images using Gaussian blur, HSV shift, RGB shift, and we intend to optimize the parameters of these photometric operations, which is done through cross-entropy loss on the augmented images, and this ensures that the images that are augmented this way are well within the model's learned distribution and hence making the saliency explanations more reliable.

The final is the evidence-based regularization. So, here we retrieve the K-nearest neighbors of the image in the feature space and then estimate the LIME map of each of those neighbors, and then we aggregate them using a Nadaraya-Watson loss to get a prior that is that serves as a starting point for our LIME estimation. And also on the right, you can see this ablation plot where it shows that having both the weighted mean and the nearest neighbor helps boost the performance as shown by the blue curve which is on the top.

And for experiments, we follow three set of classifiers that is InceptionV3, ViT, and SwinViT, and baselines we have several gradient-based and CAM-based baselines. Also, we have few LIME-based baselines. And in our datasets, we take medical images imaging datasets, and the metric we use AUPRC for quantifying the accuracy of the localization and also some other metrics for reliability.

And what we find that is MedLIME gives a 20% gain of AUPRC over all baselines and up to 30% over LIME baselines.

And this is the table that shows results across several datasets and several techniques and LIME turns out to be the best on average across all the datasets.

And this is a visual of the results, and we can see that how LIME is able to accurately localize different shapes of abnormalities.

So, on the left, we compare the faithfulness of LIME with other baselines, and on the right, we show that having each of the components in LIME is important for the final optimal performance.

And thanks for listening.
