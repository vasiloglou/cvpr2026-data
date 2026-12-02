# Poster Session 2 & Exhibit Hall w/ Coffee Break [4:00-6:00]

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38941

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Good morning, everyone. My name is Xingfeng Li. Today, I will present our work, Anti-degradation Lifelong Multi-view Clustering. We study streaming-view multi-view clustering where different views arrive one by one. The goal is to learn from new views while preserving knowledge learned from previous views. To solve this problem, we propose ALMC.

Multi-view clustering uses complementary information from different views to discover latent clusters. Most existing methods assume that all views are available in advance. However, in real applications, new views may arrive sub-sequentially, and old data may not be stored due to memory, privacy, or computation limits. In this setting, historical prototypes may drift during incremental updates, causing knowledge degradation.

The traditional paradigm continues updates a compact knowledge base. Although this reduces storage cost, the stored prototypes may become biased as new views arrive. These biased prototypes can misguide later learning, so error accumulates over time. Our motivation is to update new view knowledge in a null-space direction so that new knowledge can be learned with less interference to old knowledge.

The ALMC framework contains three main components. First, an auto-encoder extracts the latent feature for each incoming view, and reconstruction loss preserves view-specific information. Second, cross-attention enhances important features and prototypes, while historical prototypes guide new view learning. Third, new view updates are projected into the null-space of previous knowledge. Finally, features from different views are concatenated from clustering.

This slide shows the core anti-degradation mechanism. Given historical prototypes, we construct a null-space projection matrix. Then, the new view prototype is projected into this null-space. The key property is orthogonality. The projected new prototype is orthogonal to the old prototype subspace. Therefore, it has less interference with previous knowledge. An EMA-based update is then used to fuse the old and new prototypes.

The objective function contains two terms. The reconstruction loss preserves view-specific information by reconstructing the input. The knowledge-guided loss encourages feature to align with knowledge prototypes and for clearer clusters. Together, these losses help ALMC learn informative and clustering-friendly representations, while the null-space mechanism helps preserve historical knowledge.

We evaluate ALMC on six benchmark datasets with three common clustering metrics. The compared methods include recent multi-view clustering and streaming-view clustering approaches. In the tables, red indicates the best results, and blue indicates the second-best result. This experiments test whether ALMC can maintain strong performance under different datasets and view streams.

The main results show that ALMC achieves the best performance on most datasets. It obtains the best results on five out of six datasets and remains competitive on NUS. The improvements are especially clear on ALOI-10, OutdoorScene, and ALOI-100. This confirms the effectiveness of preserving old knowledge through null-space projection.

This slide gives an intuitive visualization. As more streaming views are added, ALMC produces clearer and more compact cluster structures. Compared with other methods, ALMC shows better separation among clusters. This indicates that knowledge-guided learning and anti-degradation updating improve the discriminative ability of learned features.

We also test robustness under different view orders and parameter settings. ALMC remains stable when the order of incoming views changes. Its accuracy generally improves as more views are added, showing that the model can benefit from new information. The parameter analysis also shows stable performance within a reasonable range.

In conclusion, this work has three contributions. First, we study knowledge degradation in streaming-view multi-view clustering. Second, we propose ALMC, which preserves historical knowledge while learning new views through null-space projection. Third, theory and experiments demonstrate the anti-degradation ability and strong clustering performance of ALMC. Overall, ALMC enables stable lifelong multi-view clustering without overwriting old knowledge. That concludes my presentation. Thank you very much for your attention. I would be happy to answer any questions.
