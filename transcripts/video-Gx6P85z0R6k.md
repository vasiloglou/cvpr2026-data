# From 2D Alignment to 3D Plausibility: Unifying Heterogeneous 2D Priors and Penetration-Free Diffusion for Occlusion-Robu

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37746

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

We propose an occlusion-resistant two-hand reconstruction method by aligning foundation model priors and a diffusion-based hand interactions, which can accurately recover the 3D hand parameters under complex postures and occlusions. Next, we will provide a detailed introduction to the pipeline of our method. Given a monocular image, we first use a detection model to obtain the cropped hand. During the training phase, vision foundation models process the cropped hand image to produce multiple feature priors, including hand keypoints, segmentation, and depth maps. These auxiliary feature representations are then fitted using a fusion alignment encoder. Next, a transformer encoder is employed to integrate both the image features and the auxiliary information features. The integrated features are subsequently passed through a hand regressor to predict the mano parameters and relative translations. To handle cases where interpenetration occurs between two hands, we apply a two-hand diffusion process to refine the results, leveraging penetration gradient guidance. Finally, we present the visualization results.
