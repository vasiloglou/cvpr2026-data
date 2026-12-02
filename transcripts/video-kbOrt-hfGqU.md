# No Calibration, No Depth, No Problem: Cross-Sensor View Synthesis with 3D Consistency

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39514

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

I'm showing you from both research. We are presenting the work No Calibration, No Depth, No Problem. Cross Sensor View Synthesis with 3D Consistency. The work has been accepted to CVPR 2026 as a highlight paper. Previous multi-sensor learning work focuses on model architecture and sensor fusion modules, which all assume view-aligned paired images exist.
However, getting those data actually require huge manual efforts in sensor calibration, extrinsic measurements, dense depth acquirements, sensor shutter synchronization, and FOV alignment from multiple raw sensor data capture rigs. The work presents a scalable method to conquer the problem without requiring those manual efforts.
We start from unpaired RGBX images, where X can represent sensors like thermal or near infrared light images. Then, we present a framework that does not require metric depth, pose and intrinsic measurements. Last, applying our method, we can get highly accurate paired RGBX images. The framework follows a match-densify -consolidate style.
We first perform cross-modal image matching like prior work SOFTR to match keypoints across different domains such as RGB and thermal. Then, we use the matched keypoints as the anchor to guide the densification module to densify and refine the pair view creation.
To attain better quality, we conduct multi-level tensor factorization that ensembles the network predictions with a refinement module. Then we propose a self-matching mechanism to look into the patch-level similarity and filter out low-similarity patches and densify them again. Last, since each view is densified on their own.
We build a RGBX 3DGS framework and consolidate the densification in the 3D radiant field. Here we show some results. We use RGB thermal, RGB NIR and RGB normal maps as experiments.
Though no raw sensors capture normal maps, this setting simulates where a secondary attribute video is derived from a source video clip. How can we match this derived video with another view RGB clip?
In this comparison of thermal images, our results show the best quality with the most regularized structures and clear object shapes, compared with other image matching and warping baselines. Looking closer to the RGB and X views, our better X maps can also help to render better RGB images.
On the temporal consistency, our method shows much higher consistency than the pure image generation method, since we have leveraged the magic keypoints as the anchor to ensure the quality. This is the comparison on the near infrared images, where we also showed the best results. And this is the RGB normal map system.
We also show a clear advantage over the baseline. Please refer to our project page for paper and code. Thank you.
