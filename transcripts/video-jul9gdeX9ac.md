# SubspaceAD: Training-Free Few-Shot Anomaly Detection via Subspace Modeling

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37842

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi, this is SubspaceAD, a joint work with Erkut Akdag and Igor Bondarev at the Eindhoven University of Technology, where we show that classical PCA on DINOv2 features is enough to beat the recent state-of-the-art in few-shot anomaly detection without any training, prompts, or memory banks.

Industrial anomaly detection has a fundamental data problem. Full-shot methods need hundreds of clean images per category, which is rarely available in practice. At the other extreme, zero-shot methods use text prompts and no normal images at all, but struggle with subtle defects like cracks or contamination that language doesn't describe well.

That leads the few-shot regime, where we have one to four normal images per category as a practically relevant setting, and this is what we target.

Recent few-shot methods fall into three families. Reconstruction-based methods like FastRecon learn to reproduce normal samples and score by the residual, but this requires training. Memory bank methods like PatchCore and AnomalyDINO store patch features and retrieve by k-nearest neighbor, which is fast at this scale but has a growing memory footprint. And VLM-based methods like WinCLIP, PromptAD, and IPAD compare images to text prompts, often relying on prompt tuning or auxiliary data.

So we ask the simple question: with DINOv2 quality features that are known to capture both structural and semantic cues, even on unseen domains, do we still need all of this machinery?

Our answer is no.

SubspaceAD has two stages and no training. In the fitting stage, shown in green, we take k normal images, pass them through a frozen DINOv2 backbone, and average patch tokens across the middle layers. Then we fit a PCA model to those features, and that's it. In the inference stage, shown in red, for any test image, we extract features the same way, project them onto the normal subspace, and measure the reconstruction residual. Larger residuals means the patch doesn't fit the model of normality, and that's our anomaly score.

On to the results. This table shows one-shot and four-shot performance on MVTec AD and VisA against the three strongest baselines. On MVTec AD with a single normal image, we reach 97.1 image AUROC and 97.5 pixel AUROC, which is state-of-the-art across the board. The bigger jump is on VisA, which is considered to be a harder benchmark, and we achieve 93.2 image AUROC, beating AnomalyDINO by 5.8 points, and 95.5 pixel PRO, which is a 3-point gain. These margins also hold at four-shot.

Qualitatively, our anomaly maps are sharper and have fewer false activations than computing methods. You can see this especially on candle, hazelnut, and screw, where our predictions align more closely with the ground truth.

A short ablation on backbone scale leads to three observations. First, within the DINOv2 family, larger backbones consistently improve performance on both datasets. Second, the cost is predictable. ViT-S runs at 36 milliseconds per image on an H100, while ViT-G runs at 127, so pick the trade-off that fits your hardware. And third, across model families, DINOv3-7B does not surpass DINOv2-G in this setting.

One more ablation worth flagging, where we also looked at input resolution ranging from 256 up to 672 pixels. Performance saturates around 448 pixels and stays flat from there on on both datasets. So the method doesn't depend on careful resolution tuning, and we picked 672 for our main results, but anything from 448 upwards gives essentially the same performance.

To wrap up, SubspaceAD is training-free, interpretable, and state-of-the-art across one, two, and four-shot settings on both MVTec AD and VisA. The code and the demo are on the QR code and also in this link. Thank you.
