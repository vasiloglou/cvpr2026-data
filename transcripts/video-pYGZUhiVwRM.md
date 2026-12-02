# FG-Portrait: 3D Flow Guided Editable Portrait Animation

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37400

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, I'm Yating Xu. I'm glad to present our CVPR 2026 work, FG Portrait 3D Flow Guided Editable Portrait Animation.
Given the source and driving portraits with different facial motion, the goal of portrait animation is to generate a new image which retains the same human identity in the background as source portrait and follows the same head pose and expression as the driving image. It has many useful business scenarios such as creating digital human avatar or the recent best take application in the smartphone.
However, it is a challenging task how to transfer the motion from a driving to the source portrait. Current diffusion-based approaches condition only on the driving motion, such as driving landmarks, which fail to capture source to driving correspondences. Consequently, they yield suboptimal motion transfer.
Although flow estimation provides an alternative, predicting dense correspondences from 2D inputs is ill-posed and often yields inaccurate animation. Therefore, we introduce 3D flows aligning frame and geometry-driven motion correspondences directly computed from parametric 3D hand models.
This is our framework overview. We introduce 3D flows as the new motion correspondences. To utilize 3D flows for 2D animation task, we introduce 3D flow encoding with depth-guided sampling as a new motion condition. We further support user-specified editing for expression and head pose in the inference stage.
The 3D flows describe per point 3D displacement between the driving and source motion based on flame models. We estimate source and target flame models, then for each target point we use surface field to locate the corresponding source point. The 3D flows are then computed as the 3D displacement vectors between the target and paired source points.
As shown in the right side of the figure, the green and red dots represent target and source points. The flows visualized by the black lines connecting source and target points correctly reflects the movement from the target back to the source head.
To utilize 3D flows for the 2D portrait animation task, we propose 3D flow encoding by querying potential 3D flows for each pixel and then stacking them as the motion condition for the diffusion model. We further introduce depth-guided sampling to query 3D flows at the rendered depth locations so that the 3D flows reflect the 2D pixel movement.
We conduct experiments on VFHQ and FHQ datasets where OE achieves state-of-art performance on motion transfer and source identity preservation. The qualitative results also suggest superior animation of our model on diverse animation subjects. We also support user specified editing on expression and head pose during testing.
By changing pose and expression parameters, we can generate diverse outputs. Finally, we show our video animation results. Compared to baselines, we can more accurately follow the driving motion and maintain source person identity.
