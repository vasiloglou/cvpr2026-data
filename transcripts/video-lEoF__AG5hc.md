# SpiralDiff: Spiral Diffusion with LoRA for RGB-to-RAW Conversion Across Cameras

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38918

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, I am pleased to present our work Spiral Diff, Spiral Diffusion with Low-Rank for RGB to RAW Conversion Across Cameras.
Raw images are the direct output of camera sensors. Compared with RGB images, they preserve richer and less processed scene information. These properties make raw images valuable for computer vision tasks in challenging imaging conditions. However, collecting raw data size is costly and time-consuming, especially when data are required for a specific camera sensor.
Therefore, RGB to RAW conversion aims to reconstruct plausible RAW images from abandoned RGB inputs, avoiding repeated RAW data extraction. In this work, we focus on two key challenges that are overlooked by existing methods. First, the reconstruction difficulty is inherently signal-dependent and varies with pixel intensity.
Second, effective multi-camera RGB to raw conversion requires a unified model with camera-specific adaptation.
To analyze the filter challenge, we studied the residue magnitude between RGB and raw images, and show in the figure, the residues exhibit a strong dependence on pixel intensity. In low intensity regions, the residues are small and stable, which enables high fidelity recovery. In contrast, high intensity and overexposed regions suffer from large and uncertain residues due to nonlinear tone mapping and value clipping, making accurate prediction more challenging.
This indicates that a globally uniform reconstruction strategy is suboptimal. Based on this observation, we propose a priority, a diffusion-based framework tailored for RGB to raw conversion. The core idea is to introduce a signal-dependent noise-weighting strategy into the diffusion process. So intense iterations receive relatively small populations to preserve fidelity.
When high intensity regions are injected with stronger noise to allow more flexible reconstruction under severe nonlinearity and clipping. However, the windmill effect can vary. Instead of using a static noise level, spectral recombination of noisy injection with the transformation process between raw and RGB. Specifically, the windmill can be interpreted as a noise-free intermediate state between raw and RGB.
As a result, the noise level evolves along with the signal transformation process. To address the second challenge, we introduce Cam Lora, a camera-aware light-weight adaptation module.
Raw images exhibit strong camera-dependent characteristics, and directly training one model on mixed multi -camera data may cause interference between devices. CamNora trains the camera label as a discrete control signal and inserts camera -specific low-rank branches into the denoising network.
In this way, the shared backbone learns the universal features while each lower branch captures camera specific characteristics with only a small number of additional parameters.
The experiments on four benchmark datasets demonstrate the superiority of our method achieves state-of-the-art RGB to RAW conversion quality, and camera RAW improves the unified multi -camera setting. The qualitative results also show that the superiority produces lower reconstruction errors, especially in brighter regions. Finally, the generative RAW images also benefit downstream RAW-based object detection.
It's time for watching.
