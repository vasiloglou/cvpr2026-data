# Gaussian Mapping for Evolving Scenes

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38817

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

We present Gaussian mapping for evolving scenes - the first online Gaussian splatting framework designed for the long term reconstruction of evolving environments. Traditional online 3DGS reconstruction systems take an RGBD stream as input. They iteratively grow and optimize a global 3D map using photometric losses across key frames. The map is then used for novel view synthesis.
However, real-world scenes may undergo structural changes outside the camera's field of view during the capture. This unobserved dynamic behavior breaks traditional iterative optimization for two reasons. First, it corrupts the existing 3DGS map.
Second, it uses keyframes observing conflicting scene states, which stalls the optimization. To resolve map corruption, we introduce a dynamic scene adaptation mechanism, or DSA, that handles object additions, removals and movements. We model object motion as a combination of removal and addition.
Treating the current frame as ground truth, we detect changes where the rendered depth is closer to the camera and the color deviates significantly from the observation. We segment splats from the high -error 2D area, render them to all co-visible keyframes and use SAM masks to capture complete object silhouettes.
Later, majority voting across key frames allows us to accurately segment all the splats representing the removed object and remove them from the map. On the slide, you can see that even if we detect only part of the bed as disappeared, d s a allows us to detect the whole object and remove it from the map.
For newly added objects, we initialize new splats in the area where the rendered depth exceeds the observed depth. We later on use them in the key frame management system to prevent these structural changes from disrupting the optimization process. We propose a key frame management system, which instead of discarding entire frames and losing valuable data, aggressively masks out only the regions corresponding to newly added or modified objects.
or remove splats within co-visible keyframes. If a keyframe accumulates a masked area that is too large, it is entirely excluded from the optimization. Here is our complete pipeline. Given an RGBD stream, the system identifies keyframes and triggers the dynamic adaptation module to handle newly appeared or removed objects, and update the global map.
Our key frame management system then masks or discards the conflicting key frames, ensuring that only geometrically consistent observations are used to optimize the final 3 d g s map.
Quantitatively, our method significantly outperforms baseline approaches on both input and novel view synthesis, demonstrating superior metrics in both color and depth rendering. Importantly, these performance improvements generalize to real world data sets, where structural changes are much subtler and harder to track. We conclude with a demo video comparing our approach against recent.
three d g s) reconstruction systems. Thank you for your attention.
