# Dual-Prototype-Guided Multi-task Learning for Unsupervised Anomaly Detection and Classification

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38573

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, and thank you for being here. It is my great honor to present our latest research, PGSFD, Dual-Prototype Guided Multi-Task Learning for Unsupervised Anomaly Detection and Classification. This work explores a new paradigm for anomaly perception in industrial and medical imaging. Our core philosophy is to break through current bottlenecks by shifting from implicit feature sharing to explicit feature disentanglement.

Currently, this field faces two major bottlenecks. First is local visual ambiguity. Normal and defective local patches look almost identical, causing traditional to-stage methods to lose global semantic context.

Second is multi-task feature conflict. If we force localization and classification into one shared network, they play a tug-of-war. Localization needs low-level details, while classification needs high-level abstraction. They fundamentally interfere with each other.

To solve this, we introduce the PGSFD framework, shifting the paradigm from implicit sharing to explicit feature decoupling.

Built on the DINOv2 backbone, our framework relies on three core modules: DPRM, Dual-Prototype Representation, DGI, Differential Gating, and GRO, Geometric Regularization. Together, they enable true single-engine, dual-branch synergy.

Let's start with DPRM. We construct two sets of prototypes, normal and abnormal, by introducing a repulsive force between them. We establish strict boundaries in the feature space. We forcefully pull normal backgrounds and anomaly defect apart, curing semantic entanglement at its root.

Next is DGI, or Differential Gating Interaction. Think of it as a noise-canceling headphone. We take the normal priors extracted by the localization branch and filter them out as background noise. We only pass the pure, anomalous differential signals to the classifier, drastically sharpening its sensitivity.

Finally, GRO is our optimization strategy. To prevent the end-to-end training from collapsing, we introduce prototype separation and task consistency losses. This completely eliminates gradient conflicts at the optimization level.

Looking at our TSNE plots, the results speak for themselves. Before decoupling, on the left, features are hopelessly tangled. After decoupling, on the right, normal samples tightly cluster together, while anomaly categories are pushed far away, forming clean, non-interfering clusters.

On the authoritative MVTec-AD dataset, PGSFD achieves a massive breakthrough. Our pixel-level localization accuracy hits 95.6%, and image-level classification reaches 61.6%, vastly outperforming existing methods. As our heatmaps show, we suppress normal backgrounds exceptionally cleanly.

Beyond industrial use, PGSFD excels in extremely low-contrast medical brain tumor imaging, achieving an accuracy of 84.3%. This proves that our dual-prototype mechanism is highly versatile and requires no domain-specific pre-training.

Our ablation study confirms that every module is indispensable. Notably, adding the DGI module triggers a qualitative leap in classification performance, proving the absolute necessity of cross-task, differential guidance.

In conclusion, PGSFD is the first to fundamentally cure multi-task conflicts through dual-prototype collaboration, truly making 1+1 greater than 2 for anomaly detection and classification. Thank you for your time.
