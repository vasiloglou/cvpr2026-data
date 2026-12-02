# Is the Modality Gap a Bug or a Feature? A Robustness Perspective

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37667

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

My name is Rea. I'm from the Hebrew University of Jerusalem, and today I'll talk about a joint work with my co-authors from IBM Research and Huji, titled, "Is the Modality Gap a Bug or a Feature: A Robustness Perspective?"

The modality gap is a phenomenon in the embedding space of multimodal contrastive models. As can be seen in the numerator of the loss, models are trained to align positive data pairs, such as images and their captions. Despite this term, the models learn an embedding space where the modalities lie in completely separate regions of the unit hypersphere. On the right, you can see such an example of the embeddings of CLIP on the MS-COCO dataset. Specific dimensions of the embeddings separate between the text in orange and images in blue. We measure the distance between the two using the gap vector G between the two modality means.

Some explanations have been suggested to the formation of the gap. One of these is the fact that models initialize their embeddings in separate tight clusters, a phenomenon termed the cone effect. Another is that the gap is a way for models to handle information imbalance between images and texts. Jiang et al. suggested that this might be due to dimensionality collapse, when models uses only a subspace of the full embedding space.

In our paper, we prove that a gap forms even when the modalities are initialized in non-tight clusters without dimensionality collapse, as long as they're well-separated at initialization. We prove under mild assumptions that the training dynamics start by shrinking the variance within each cluster in the direction of the gap. This results in an orthogonal gap where the modalities have no variance in the direction of the gap. Later dynamics continue by aligning the modalities with one another, ending when the distance between the each pair is exactly the gap vector G.

We continue to prove that this gap is directly correlated with model robustness. As the gap is increased, models perform less consistently when noise is added to their embedding space. This is illustrated in the image on the right. When adding noise to the text embeddings, turning them from the black dots to the red, the decision boundary between the two is rotated. While this causes the farther image to change its classification from cat to dog, the closer image's classification stays consistent.

Additionally, we prove that under an orthogonal gap, simply closing the gap does not affect clean retrieval performance. Together, closing an orthogonal gap improves robustness without harming performance.

These are the results of orthogonally closing the gap in different settings. We measure robustness as the empirical probability that the model doesn't change retrieved embeddings after adding noise. We now show the effect of closing the gap in various settings. On the left, we show synthetic Gaussian noise added to the embedding space. In the middle, noise derived from quantizing the embedding vectors. And on the right, even input noise when randomly sampling wrong answers in a multiple-choice VQA scenario. Even though in some of these cases theoretical assumptions are not met, robustness consistently improves when the gap is closed.

To conclude, in our paper, we prove that initialization of well-separated clusters together with training dynamics create and maintain an orthogonal gap. We continue to show that in terms of robustness, the gap is indeed a bug, and that closing it can provably improve robustness without harming performance.

Thank you for listening, and feel free to reach out, visit our poster in CVPR, and read our full paper.
