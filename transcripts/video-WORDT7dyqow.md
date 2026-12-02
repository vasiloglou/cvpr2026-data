# AntiStyler: Defending Object Detection Models Against Adversarial Patch Attacks Using Style Removal

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/40065

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Welcome. My name is Idan, and today I will present our work titled AntiStyler: Defending Object Detection Models Against Adversarial Patch Attacks Using Style Removal. This work was done in collaboration between Ben-Gurion University and Fujitsu Research, and in this talk, I will first explain the problem of adversarial patch attacks in object detection, then introduce the intuition behind our method, AntiStyler, and finally present the experimental results. If you would like to access the paper or demo afterwards, feel free to scan the QR code shown on the slide.

Before discussing attacks and defenses, let's briefly review object detection. Object detection models receive an image as input and perform two tasks. First, localizing objects in the image using bounding boxes, and second, classifying the detected objects. These models are widely used in autonomous driving, surveillance systems, retail analytics, and many other real-world applications.

Like many deep learning systems, object detectors are vulnerable to adversarial attacks. In this work, we focus specifically on adversarial patch attacks. The idea is simple: an attacker places a carefully optimized patch into the scene, and this patch causes the detector to make incorrect predictions. For example, as shown here, the detector originally detected the giraffe correctly, but after inserting the adversarial patch, the prediction changes completely. These attacks are especially dangerous because the patch can be placed in the real world and can affect safety-critical systems.

Recent work has observed that adversarial and benign images can be viewed as being drawn from slightly different distributions. Because of this distribution gap, reconstruction-based methods often struggle to properly reconstruct adversarial regions. Therefore, we can use this observation to identify suspicious regions and then mask them.

To motivate our approach, we first briefly explain neural style transfer. Style transfer combines two images, a content image and a style image, where the output image preserves the semantic structure of the content image while adopting visual characteristics from the style image, such as textures, colors, and patterns.

Style transfer is usually optimized using two objectives. The first is the content loss, which preserves the spatial structure and objects in the image, and the second is a style loss, which compares Gram matrices between the generated image and the style image. Gram matrices capture correlations between feature channels, meaning they mainly represent texture and style information rather than spatial structure.

Interestingly, previous work has mathematically shown that style transfer can be interpreted as a form of domain adaptation. More specifically, style transfer minimizes the discrepancy between two distributions using a second-order polynomial kernel of metric called maximum mean discrepancy, or MMD. This connection between style transfer and distributions became a key motivation for our method.

We started by analyzing the Gram matrices induced by adversarial regions compared to benign ones. What we observed was very interesting. Adversarial patches consistently produced Gram matrices with much larger magnitude than those of benign regions. This suggests that adversarial patch introduce abnormal texture statistics into the image.

Next, we asked ourselves, what kind of style naturally produces similarly large Gram matrix magnitudes? We found that randomly sampled noise images create very similar behavior, and even more interestingly, when maximizing the style loss relative to the random noise, the effect on benign regions was very small, while adversarial regions became significantly flattened.

Based on this intuition, we designed a custom style transfer-inspired model. However, unlike standard style transfer, our goal was not to move the image closer to the noisy style, but instead, push the image away from that style. In other words, we perform style removal rather than style transfer. This process surpasses the abnormal texture statistics introduced by adversarial patches while preserving the original image content.

This slide summarizes the full AntiStyler pipeline. First, the input image is processed through our style removal model. Next, we compute pixel-wise differences between the original image and the processed image. Regions that change significantly are likely to correspond to adversarial patches, while regions that had almost no effect are likely to be benign ones. Finally, these suspected regions are masked before the image is passed to the object detector.

Here we can visually compare the effect of AntiStyler on attacked images. On the top table, we can see the effect on a single-patch attack, meaning only one patch attack per image, and on the bottom table, we can see the effect of multiple patches in an image. As we can see, in both cases, AntiStyler mainly modifies the adversarial regions while preserving most of benign image content. This selective behavior is especially important when we want to improve robustness without damaging clean image performance.

For our evaluation, we tested AntiStyler on both digital and physical datasets. Specifically, we used COCO and INRIA for digital attacks, and Superstore and APRICOT for physical ones. We also evaluated AntiStyler against a set of adversarial attacks, including D-Patch, Google Patch, MPGD, T-SEA, printable patches, and naturalistic patches. This diversity was important to demonstrate that our method generalizes across different attack types.

Here we represent the empirical results on the COCO datasets. Overall, AntiStyler consistently improves robustness against adversarial patches, and importantly, the method maintains its strong performance on benign images while recovering a significant portion of the lost detection accuracy under attack.

Here we can see a similar trend on the INRIA datasets. Again, AntiStyler substantially improves robustness across different attack methods, and these results demonstrate that the method generalizes well across datasets and attack scenarios.

In conclusion, first, we shown that adversarial patches introduce abnormal texture statistics that differ from benign image regions. Second, using this intuition, AntiStyler removes abnormal style characteristics using a style removal process. And finally, our method is fully attack-agnostic. It does not require any training, no attack on the attack on the attack detector, and no prior information about the attack. Despite all of this, it still operates in real-time and significantly improves robustness while maintaining clean image accuracy.

Thank you very much for listening. If you would like to access the paper or demo afterwards, feel free to scan the QR code shown on the slide. I will be very happy to meet you in CVPR and answer any questions on the paper. Goodbye.
