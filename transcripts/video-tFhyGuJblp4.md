# Multi-Hierarchical Contrastive Spectral Fusion for Multi-View Clustering

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38719

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, I'm Bingtai. In this work, we address the key limitation of existing multi-view contrastive clustering methods: they ignore the underlying geometric structure of data. We propose MCSF, which integrates deep
Spectral embedding within novel multi-hierarchical contrasting loss. Our method achieves state-of-the-art results on eight benchmarks.
Current night view contrasting plasma methods only improve positive samples together at the instance or cluster level. They do not explicitly preserve the local geometric structure. As shown left, this leads to fragmented clusters.
Our key idea is to add spectral regularization that keeps locally similar samples close in the embedding space, resulting in cluster-friendly representations shown on the right. MCSS
has three main parts. First, each view has an encoder-decoder for reconstruction. Second, we compute a similarity graph from the latent space and then produce an orthogonal spectral embedding. Then P builds a differential
Charles' key decomposition said we build a constant pi averaging, then we apply a multi hierarchical contrast loss with three complementary terms. We as p preserve local structure inside its view, vc a and c sr.
The final clusters came from cleanings on P. The key novelty is how to make spectrum embedding end -to-end trainable. We build a similarity graph on latent features, then we produce a probability matrix which is transformed into orthogonal matrix P via clustering.
To key segmentation, this P approximates the spectral embedding. The spectral loss pushes senior samples to have nearby embeddings. Because Charles T is differentiateable, we can backpropagation through it. No need for...
auxiliary assignments that works like private work. Our material laws have three levels: VSP preserves the local structure within each view by contrastive positive and negative pairs defined by fused KNN graph.
We see air align these screws in padding the common conscience representation. c s r directly make the conscience itself compact and separate. The combination ensures that conscience representation inherits both geometric information and the semantic alignment for all views.
We compare MCSS with many state-of-the-art methods on eight datasets. The tables show a subset. MCSS achieves the best results everywhere, notably on core 20 and wide we obtain more than 10% absolute improvements over the second best.
Emulation studies confirm that both spectral and contrast losses are essential. Our visualizations show that constant specialization has a much cleaner structure and better synchronization than individual views of baseline methods.
Please research our paper for more details. I'm happy to take questions. This is the code on the GitHub. Thank you.
