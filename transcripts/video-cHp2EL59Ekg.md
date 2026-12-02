# UDAPose: Unsupervised Domain Adaptation for Low-Light Human Pose Estimation

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39459

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi everyone. I'm Haopeng Chen. This talk is about UDAPose, our work on low-light human pose estimation. The goal is simple: make pose models work in real dark scenes without low-light pose labels.

Pose estimation works well when the image is clear. In low-light, the model loses the visual evidence it normally depends on. Annotation is also much harder, because if humans cannot clearly see a knee or wrist, the label is already uncertain. So the question is not just how to brighten an image, it is how to train a pose model when reliable low-light labels are hard to get.

Existing methods usually enhance the image or translate well-lit images into a darker style. Both can help, but both miss something. Real low-light images have complex noise, missing details, and uneven degradation. If synthesis only changes brightness or style, the generated data will not teach the pose model the right failure cases.

UDAPose solves this from two sides. First, we synthesize low-light training images from labeled well-lit images, using only unlabeled low-light reference. Second, we make the pose model less dependent on unreliable image cues. The main insight is that under poor visibility, learned pose priors should play a bigger role.

Here's the framework. The well-lit image gives the pose label, and the unpaired low-light image gives the target low-light characteristics. DHF and LCIM generate labeled low-light training images. DCA then helps the pose model balance image cues and pose priors. At test time, we directly apply the model to real low-light images.

DHF extracts the fine low-light details from the reference image, especially the noise and texture that simple darkening cannot reproduce. The important point is that it keeps both bright and dark high-frequency patterns into synthesis.

After DHF extracts the low-light details, LCIM injects them into the decoder of VAE. The source image keeps the human pose, and LCIM adds realistic low-light appearance. We train LCIM with both image reconstruction loss and a frequency domain loss, so it learns to preserve fine low-light patterns rather than only matching the overall appearance.

DCA is for the pose estimator. Some key points still have useful image evidence, while others are almost invisible. DCA learns how much to trust image cues for each key point. If a joint is hidden, the model can rely more on learned body structure.

On EXLPose test, UDAPose performs best across the low-light settings. The takeaway is that the gain becomes larger when the lighting gets harder, which is exactly where we need the method to help.

This slide checks generalization on real night images and across dataset tests. UDAPose still performs best without fine-tuning on the target dataset. This result matters because it suggests the method is not just overfitting to one benchmark.

Because we do not need low-light pose labels, any labeled well-lit pose dataset can become the source domain. When we use a larger source dataset, low-light performance improves clearly. This means the framework can scale with existing pose datasets instead of requiring new low-light annotation.

The qualitative examples show the same story. In hard and extreme low-light, several baselines produce broken or unnatural skeletons. UDAPose keeps the body structure more stable, even when the person is barely visible.

The main message is that low-light pose estimation needs two things: realistic low-light training data, and a pose model that knows when not to overtrust the image. Together, they improve low-light pose estimation without low-light pose annotations.

Thanks for your listening. The QR code links to the code, and I'm happy to discuss more.
