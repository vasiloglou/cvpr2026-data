# Data Leakage Detection and De-duplication in Large Scale Geospatial Image Datasets

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39691

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

I'm Yashwant, and today I'll be presenting our work, Data Leakage Detection and Deduplication in Large-Scale Geospatial Image Datasets.

Deep learning has found significant success in several geospatial tasks such as mapping buildings, roads, and 3D reconstruction of urban areas. While there is an abundance of Earth observation data, curating this raw data to high-quality datasets is crucial for training deep learning models.

Quality issues during curation, such as data leakage and duplication, can severely affect the performance of models trained on such datasets. For example, we can see here that PolyWorld, a recent state-of-the-art building segmentation method, memorizes incorrect annotations when trained on a dataset with train-test leakage. Therefore, it is important to ensure data leakage is avoided during dataset curation.

To mitigate such issues in geospatial datasets, we present an in-depth analysis of three popular geospatial datasets used for building footprint extraction: the Inria Aerial Image Labeling dataset, the SpaceNet 2 Building Detection Challenge dataset, and the AICrowd Mapping Challenge dataset.

In our analysis, we identify severe duplication and data leakage in the AICrowd Mapping Challenge dataset. We observe several validation and test samples were also present in the training split. We will expand upon these issues later in this presentation.

We use a trained and tested perceptual hashing approach in our analysis. An input image is first downsampled by a factor D. The discrete cosine transform of this image is computed and passed through a low-pass filter to remove the high-frequency details. This filtered discrete cosine transform is thresholded by its mean value and flattened to result in a 64-bit binary perceptual hash for a given image.

When computing the perceptual hashes for images in a dataset, we first transform the image to 90, 180, 270-degree rotations, horizontal and vertical flips. Then, we compute and store the perceptual hash for each transformed variant of the image. These are common transformations found in geospatial datasets, and using them allows us to detect both exact and transformed duplicates occurring in the dataset.

In our analysis, we identify the following key findings. The Inria and SpaceNet datasets are free of any duplication and data leakage. However, the AICrowd Mapping Challenge dataset was found to exhibit significant duplication and data leakage between the train and test splits.

These are the quantitative results of the duplication and data leakage in the AICrowd dataset. Nearly 89% of the images in the official train split were duplicates. Nearly 97% of images in the official validation split were also present in the training split. And finally, nearly 96% of images in the official test split were also present in the training split.

We show some qualitative examples where, for some validation split images on the left, some of the duplicates occurring in the train split are shown on the right. We can see each validation image has multiple exact copies in the training split, indicating heavy train-validation leakage.

This train-validation leakage in the AICrowd dataset is especially serious since several recent building footprint extraction literature use the validation split as the de facto test split because the official test split of this dataset does not have public ground truth annotations.

Similarly, we also show examples of exact and transformed duplicates occurring between the official test and train split of this dataset.

These results demonstrate that the original evaluations on the test split for the AICrowd Mapping Challenge could have been contaminated as well, possibly leading to several incorrect benchmark results.

Due to the data leakage in the AICrowd dataset, several building footprint extraction models trained on this dataset exhibit overfitting. To demonstrate this, we further separate the official validation split of the AICrowd dataset into seen and unseen subsets. The seen images are also present in the train split, and unseen images are not present in the training split. Then, we evaluate HiSup, a recent state-of-the-art building footprint extraction method, on both of these subsets using the author-provided pre-trained checkpoints for the AICrowd dataset.

It is clear that HiSup performs significantly worse on the unseen subset than the seen subset. This indicates models trained on the AICrowd dataset are highly likely to memorize seen samples rather than generalizing to novel unseen samples.

We also show some qualitative examples of this overfitting behavior. In the first row, we show some samples from the AICrowd validation split containing incorrect ground truth annotations. It can be seen that both PolyWorld and HiSup seem to memorize the same buildings that are also not present in the ground truth. This shows that the excessive data leakage and duplication in the AICrowd dataset has caused these models to memorize even incorrect train-split annotations rather than generalizing to unseen images.

To summarize, we analyzed three popular building footprint extraction datasets to check for data leakage and duplication. We adopted a perceptual hashing pipeline to detect exact and transformed duplicates in these datasets. In our analysis, we identified severe duplication and data leakage in the AICrowd Mapping Challenge dataset. This has caused several building footprint extraction methods trained on this dataset to overfit to the leaked samples and report inflated benchmark metrics.

Furthermore, more recent benchmark datasets such as the WHU-Mix dataset use the AICrowd dataset as part of their official train, validation, and test splits. Therefore, the issues in this dataset could have further implications for the research community, and hence we believe it is imperative to communicate these results.

Here are the references to the various papers cited in the presentation.

We have prepared an interactive web application showcasing the duplication and data leakage issues with the AICrowd dataset. We invite you to explore the full extent of these issues for yourself at our project website. Thank you.
