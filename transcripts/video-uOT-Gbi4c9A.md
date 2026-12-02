# SGAD-SLAM: Splatting Gaussians at Adjusted Depth for Better Radiance Fields in RGBD SLAM

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/36878

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi everyone. My name is Pengchong Hu. In this video, I will present our CVPR 2026 paper, SGAD-SLAM, Splatting Gaussians at Adjusted Depth for Better Radiance Fields in RGBD SLAM.

Current 3DGS SLAM methods struggle to balance flexibility and constraint. They are either too slow to converge or produce limited rendering quality. To solve this, our paper proposes a novel 3DGS-based RGBD SLAM framework, which is exceptionally scalable and efficient.

Our motivation is to create a SLAM system that is both scalable and high-fidelity. The key is what we call pixel-aligned adjusted depth. As the animation shows, we don't just place a Gaussian at a fixed depth, we optimize its position along the ray.

Here, we visualize the optimization process during mapping in this slide. By tracking the RGB and depth error maps alongside the learned offset values, we can see exactly how the scene refines itself during mapping.

We have two main contributions. First, we introduce the concept of pixel-aligned Gaussians at an adjusted depth. The visual comparison here shows advantages of pixel-aligned Gaussians at adjusted depth over others in rendering quality.

The second contribution is our geometric tracking pipeline. Instead of relying purely on slow rendering-based optimization, we model local pixel geometry as probability distributions. By rapidly aligning these distributions to the global scene using generalized ICP, we achieve tracking speeds and robustness that are crucial for real-time SLAM systems.

Specifically, our system achieves robust tracking through critical improvements over vanilla GICP. First, we introduce a targeted scale normalization. Our ablation studies clearly demonstrate that tracking sharply degrades if this normalization is removed or if we rely on standard flat-plane normalization. Second, we employ a point-to-surface distance metric, successfully avoiding the errors and drift inherent in noise-sensitive point-to-point measurements.

Next, I will introduce the method part.

Given an RGBD image sequence, we aim to learn a set of pixel-aligned Gaussians to represent the geometry and appearance of the scene, and also estimate the camera poses for each frame in the sequence.

Next, we establish the correspondences between the Gaussian's distribution of current frame T sub I and the distribution for the whole 3D scene T, using the point-to-surface distance as the metric.

Then, we employ generalized ICP for the matching process to align these two distributions. This will be used to estimate camera pose of the current frame.

After tracking this frame, we add some Gaussians from T sub I into T with the estimated pose and get the updated T ready to track the next frame.

Then, we move to the next frame and initialize its corresponding pose.

During the mapping, we first initialize a set of 3D Gaussians on the incoming frame, where each Gaussian is associated to each pixel. We then learn the attributes of each Gaussian, including a depth offset. Here, we visualize the mapping optimization at different iterations.

Following, I will show some visualization results.

We provide visual comparisons of rendered images and depth maps. Additionally, we present error maps, where regions with large rendering errors are highlighted in red. These visualizations demonstrate the superior rendering performance of our method compared to recent state-of-the-art approaches.

Then, we present visual comparisons of camera tracking results on the Replica dataset. We also include error maps of the reconstructed scenes, which clearly demonstrate that our SLAM system achieves superior performance in both reconstruction quality and tracking accuracy.

Finally, we evaluate tracking speed. The results clearly demonstrate that our system outperforms recent state-of-the-art approaches, delivering a superior combination of high-speed processing and robust accuracy.

Here, we evaluate our runtime performance, specifically highlighting our state-of-the-art tracking speed.

That's it. Thanks for your attention. You can find more results from our project page. Thanks.
