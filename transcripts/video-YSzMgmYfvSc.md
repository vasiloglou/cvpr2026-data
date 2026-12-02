# From Few-way to Many-way: Rethinking Few-shot Fine-grained Image Classification

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38448

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi everyone. It's great to be here presenting our work, From Few-Way to Many-Way: Rethinking Few-Shot Fine-Grained Image Classification.

Few-shot fine-grained image classification aims to recognize novel fine-grained categories from only a few labeled samples. However, existing few-shot fine-grained image classification methods are limited to classifying a small number of novel classes and have not yet considered scenarios with a larger number of novel categories.

Therefore, we introduce the Class Discriminative Index to quantify class behavior.

Then, they formulate the learning objective as minimizing a CDI-based bound over novel classes and further connect this objective to the empirical CDI computed on source training samples.

And we find that reducing the empirical CDI alone is insufficient in the many-way setting. Performance is also influenced by two additional factors: finite sample corrections, arising from the limited number of samples per class, and the class-level convergence term, which is induced by the discrepancy between episodic training classes and the global class distribution.

To reduce the finite sample correction terms, it is essential to obtain richer features via extraction. Meanwhile, to lower empirical CDI, the extracted representations should increase inter-class separation and reduce intra-class variance among fine-grained categories. Therefore, we design a multi-representational feature extraction network in which feature streams collaboratively enhance each other.

To further reduce the class-level uniform convergence term, the feature space should be optimized over as many source classes as possible, so that the learned feature extraction network captures the global class distribution while maintaining sufficient separation between all classes. Besides, the optimization should guide both inter-class and intra-class similarity relationships, thereby further reducing empirical CDI.

Therefore, we design our intra-inter loss that performs episodic optimization across few training classes and global optimization across all training classes.

Extensive experiments demonstrate that our method consistently and significantly outperformed existing methods on the both conventional few-way and the new many-way settings.

For more detailed experimental analysis, please refer to our paper.

We also have a related paper on few-shot fine-grained image classification published in IEEE Transactions on Image Processing.

Thanks for watching.
