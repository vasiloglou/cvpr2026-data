# Dynamic Exposure Burst Image Restoration

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/36232

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Burst imaging captures multiple frames in rapid succession, then aligns and fuses them into a high quality image. It is especially effective in low light scenes with severe noise. Recent advancements in burst image restoration primarily focus on improving alignment and fusion algorithms.
These methods improve burst restoration by better aligning and fusing features across the input burst frames.
However, one crucial aspect of burst imaging has been largely overlooked-finding the optimal exposure settings, such as iso and exposure time, for burst images. Most methods assume uniform exposure settings, where all burst frames are captured with the same exposure. As a result, the frames have similar noise and blur levels, limiting their complementary information.
In contrast, most nonuniform exposure methods target HDR imaging; for restoration, dual exposure methods capture two frames with short and long exposures and use their complementary information, however, their performance is limited by the fixed number of input frames.
Recently, a method using predefined non uniform exposure sequences has been proposed for denoising, deblurring, and hdr imaging. However, it still relies on fixed exposure settings, regardless of the real time capture condition.
Autoexposure method suggest exposure settings for real time capture, but most focus only on proper brightness. For restoration, this method predicts exposure time using previous based motion metering. However, it assumes a uniform exposure time for all burst frames, and does not consider the downstream restoration algorithm when selecting the exposure.
In summary, previous methods rely on manually designed or uniform exposure settings and do not consider the restoration network. We propose an effective pipeline for burst image restoration. Given the latest preview image, its gained value, and scene motion estimated from two preview images, our pipeline restores a singled in was and deblurred image.
During training, the ANet first takes these inputs and predicts the exposure time for each burst frame. Then, a differentiable burst simulator synthesizes the burst images for the predicted exposure times, and the restoration network reconstructs the final image.
However, training BaeNet is challenging because ground truth exposure times are not available. Finding the optimal exposure times for a scene would require comparing countless burst combinations captured with different exposure settings, which is impractical.
To address this, we introduce a differentiable burst simulator and an effective training strategy for BAU net. Given exposure times, the simulator synthesizes realistic burst images with noise and blur while keeping the entire process differentiable. This allows BAU net to be trained directly with the restoration loss without requiring ground truth exposure times.
At inference time, the burst simulator is removed. The aevnet predicts the exposure times, and a real camera captures burst images accordingly for restoration. On our synthetic test set, deebi are consistently outperforms representative exposure strategies in burst image restoration.
Qualitative results also show that deebi reproduces sharper and clearer images. In the real camera experiment, deebi reproduces a cleaner and sharper image than exposure bracketing, with better no reference image quality scores.
Here we analyze the exposure patterns predicted by BAeNet. BAeNet adjusts exposure times based on motion and preview gain to reduce blur in noise. It also assigns complementary exposures to adjacent burst frames for better restoration. Here is a brief summary of our work.
Thank you for listening. Please follow our project page for more details.
