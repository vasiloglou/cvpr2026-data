# Look Before You Fuse: 2D-Guided Cross-Modal Alignment for Robust 3D Detection

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38846

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello, we are the author of um look before you shoot. Um I like to introduce this article in five minutes. First, I d like to introduce the key insight.
Well, mm why I looked closely at the data, I realise that misalignment is not just random across the image, it is highly predictable. The error are most severe at abrupt foreground background boundaries. For example,
The age of a closed vehicle against a distant wall, our key insight is that we can easily identify these critical boundaries using standard two D_ object detectors. This led to our guiding philosophy, looking look before you fuse.
Then I like to introduce our main method. The first is uh the most critical is three modules. Our first module is P_G_D_C_ prior guided depths calibration. Instead of blindly trusting the raw
LIDAR projection. P_G_D_C_ actively uses two D_ detection bounding box bounding boxes as geometric priors. When a two D_ detector spots a car or pedestrian, we isolate the LIDAR points within that box. We then apply a novel local
Localized smoothing operation that looks at both the nearest and the farthest neighbouring points. This specifically targets and corrects in numerous depth values while beautifully preserving the sharp drop-offs at the object edges.
At the same time, we enhance the image features in these regions, paying special attention. But a corrected sparse map is not enough. Um that's why we should introduce the second module, discontinuity-aware geometric fusion.
D_A_G_F. D_A_G_F takes the calibrated depths and compares it to the raw depths to mask out highly unreliable parts. Then it densifies the map block by block. Crucially, it
Explicitly extract to the maximum depth gradient in each block, unlike previous methods that accidentally blur the lines between objects and backgrounds. d a g f explicitly preserve those sharp boundaries, yielding a dense and structure aware geometric representation.
Finally, the S G D M, which is Structure Guidance Depth Modulator, uh this is an efficient gated attention mechanism. It intention it intelligently fuses the cinematic richness of the camera features with the structure procession of our new geometric representation.
This module calculates a confidence score for where each pixel actually belongs in three-d space, outputting a highly accurate depth distribution. Mm finally we project our camera features into the B_ wave space and fuse them with the lidar features.
As the end, I like to introduce our results, which are quite sort of. And uh only add a little latency, uh which can be seen in table three. And table five we can see our method is robust to poor uh two D_ prior. And uh
As a suggestion, we would like to further explore the two D_ prior of uh which is a an important limitation. Uh from P_G_D_C_ we can separate it into two parts, which is depth-align-model and the features-enhanced model.
D_A_M_ F_E_M_ D_A_M_ is robust to two-d pry out which can be seen in table six. But F_E_M_ uh may uh result in decrease in performance when faced with a poor two-d pry out. Uh so I I the suggest uh that if you want to employ this method,
into a real-world into a real car driving in a real-world uh you should consider F_E_M_ and test it uh more frequently, because whole two D_ prior will cause in uh decrease in performance.
