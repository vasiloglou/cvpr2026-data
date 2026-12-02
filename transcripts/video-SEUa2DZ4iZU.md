# MonoSAOD: Monocular 3D Object Detection with Sparsely Annotated Label

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/36897

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone. My name is Junyoung Jung from Kyung Hee University. Today, I will introduce our paper, MonoSAOD, Monocular 3D Object Detection with Sparsely Annotated Label.

Monocular 3D object detection aims to estimate 3D bounding boxes from a single RGB image. Compared to LiDAR or multi-view based, it is much more cost-effective because it requires only a camera. However, the task is also very challenging because the model must predict precise 3D information from only 2D visual cues.

In the sparsely annotated setting, only a subset of objects are labeled, while many objects remain unlabeled. This creates ambiguity during training. For example, an unlabeled car may be treated as the background even though it is actually a valid object.

Compared to 2D annotation, 3D annotation requires precise 3D labels. Thus, it takes much longer to annotate than 2D. Because of this, real-world datasets naturally become sparse or inconsistent due to human error.

Existing SAOD methods usually select pseudo-labels using only confidence scores. However, confidence mainly reflects 2D classification or localization certainty and does not guarantee reliable 3D geometry.

We propose MonoSAOD, which effectively trains a monocular 3D detector under sparse annotation. Our method has two main components. The first is Road-Aware Patch Augmentation, and the second is Prototype-Based Filtering. And I'll explain these modules in detail in the following slides.

First, I'll explain RAPA. Under sparse annotation, each labeled object is valuable, so we want to leverage it effectively. A simple copy-paste strategy includes background artifacts around the object, which can make the augmented image unrealistic. To avoid this, RAPA applies segmentation to extract clean object patches and road masks.

Next, we need to place an object patch into the target image in a geometrically consistent way. To prevent the model from learning incorrect geometric cues, we transform the 3D center of the object from the source camera coordinate system to the targets.

Next, RAPA searches for a valid placement by applying horizontal offsets. The object is placed only when the projected 2D box lies mostly on the road region and does not heavily overlap with the existing objects. We also update the object rotation while preserving the observation angle. This means that the object keeps a consistent visual appearance after being moved to a new position. As a result, RAPA creates augmented samples that are not only visually realistic but also geometrically valid.

Now, I'll explain the second module, the PBF. The key idea is that the reliable predictions should have features similar to the previously observed ones. PBF maintains object prototypes initialized from sparse ground truth. For each pseudo-label candidate, we compute the cosine similarity between its ROI features and the stored prototypes.

However, feature similarity alone is not enough for monocular 3D object detection. A prediction can look visually correct but still have a wrong depth estimate. Therefore, PBF also considers depth reliability of a prediction by utilizing the predicted depth uncertainty and converting it into a depth reliability score.

A teacher prediction is accepted as a pseudo-label only if it satisfies both conditions: high prototype similarity and high depth reliability. This allows the model to use higher quality pseudo-labels during training.

After filtering, the selected pseudo-labels are stored in a GT bank. As training progresses, the amount of reliable supervision increases, which alleviates the problem of sparse annotation.

This slide shows the quantitative results on the KITTI validation set under different sparse annotation ratios. Our proposed method consistently outperforms existing sparsely annotated object detection methods. We also evaluate on foggy KITTI, and our method still shows strong improvements.

This slide shows qualitative results on the pseudo-label addition process. The main observation is that our method gradually adds reliable pseudo-labels to previously unlabeled objects. This confirms that PBF can effectively identify useful pseudo-labels while filtering out unreliable predictions.

Thank you for watching, and please come visit us at poster session one.
