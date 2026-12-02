# VAD-GS: Visibility-Aware Densification for 3D Gaussian Splatting in Dynamic Urban Scenes

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39121

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

In this video, we are delighted to introduce VOD -GS, visibility aware densification for 3D Gaussian splatting in dynamic urban scenes. Unlike object-centric settings, vehicle-mounted sensors are constrained by the driving trajectory. Existing GS methods achieve high-quality novel view synthesis with dense training views.
and well -initialized point clouds. However, their performance drops under large viewpoint changes. Since photometric-based optimization fails to recover accurate geometry, especially in dynamic urban scenes where both ego and surrounding vehicles are moving. To address this challenge, our framework is designed as follows.
First, we analyze structural completeness for each static and dynamic instance in the reference image through voxel-based visibility reasoning. Our method generates a voxel distance map and a voxel index map for each view. These maps are rasterized with Z-buffering, enabling natural occlusion handling and precise pixel-to-voxel mapping. Each voxel corresponds to multiple observed views.
We select the most diverse supporting views that covers the object with strong stereo cues. These views are transformed into the object's local coordinate frame, enabling MVS reconstruction whether the object is static or in motion. The recovered geometry is then used as a prior for further optimization.
Extensive experiments on the Waymo and NuScenes datasets demonstrate that (i) VAD-GS outperforms state-of-the-art 3DGS approaches, and significantly enhances the reconstructed geometry for both static and dynamic objects; compared with the baseline results, the normal maps produced by Verdi -GS exhibit flatter and more continuous road and wall surfaces.
While the depth maps show higher geometric consistency with fewer fragmented structures. For scene components that are poorly initialized, such as the traffic sign in the yellow circle, which is too high to be captured by LIDAR, our method successfully reconstructs the geometry with minimal floating artifacts and avoids erroneously projecting white text onto the foliage behind the sign.
Thank you for watching.
