# Domain-Skewed Federated Learning with Feature Decoupling and Calibration

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37230

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Today, I will introduce F2DC, a method for domain-skewed federated learning. In federated learning, clients train one shared model without sharing raw data. But in real development, each client may see a different visual domain, such as photos, sketches, or paintings. The goal of F2DC is to learn a global model that works across these domains by tuning based on local evidence and post-aggregation evidence.

The challenge is that domain-skewed data can make a client rely on a blind and a sketch, while a photo client may rely on color, texture, or lighting. These skew curves make local representations collapse into a kind of specific subspace. The attachment maps also become inconsistent across domains. When the server averages such based domains, and when the server averages such based updates, the global model loses the the ability to generalize.

Our key insight is that the domain-related features are not are not very harmful. They contain the class-relevant style, but they can also contain useful class evidence. For example, a sketch outline is domain-specific, but it still tells us what the object is. So, instead of erasing all based signals, F2DC corrects them and current them and re- and research the semantic information instead of them.

The method has three components. First, the domain feature decoupler, as DFD, separates the feature into domain-robust evidence and the domain-related evidence. Second, the domain feature corrector, as DFC, calibrates the domain-related parts of to recover useful client information. The client's information. Third, the domain-aware aggregation weights clients using both steps, site and domain difference. Important, the decoupler and the corrector stay local, so the communication costs are not increased.

After separation, the model focuses on surface style and more on object semantics. The Grad-CAM examples show that F2DC attains to more complete object regions across different domains. The representation personalization gives the same message. Symbols from the same class form the tiger cluster, while different classes become more separated.

The results are consistent across three benchmarks compared with the FedAvg. The accuracy improvement improves from 81.24 to 87.23 on Digits and from 55.86 to 66.82 on the Office-Caltech and from 66.39 to the 17 66.47 on PACS. The standard deviation across domains also decreases, meaning that the model is more balanced. On PACS, the F2DC keeps the same communication cost of FedAvg.

To summarize, F2DC addresses domain-skewed federated learning by repairing, not discarding, the domain-related features. It decouples the robust and based evidence and corrects the based part to recover semantic information and aggregates the clients in a domain-aware manner. The result is higher accuracy, small domain gaps, and no extra communication cost. The final message is simple: F2DC turns based local evidence into transferable global evidence.
