# Revisiting Geometric Obfuscation with Dual Convergent Lines for Privacy-Preserving Image Queries in Visual Localization

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38528

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, I'm very pleased to have this opportunity to present our work, revisiting geometric obfuscation with dual convergence lines for privacy preserving image queries in visual localization. I'm Jong-Gon Kim from Hanyang University.
Crowd-based visual localization estimates the client camera pose using a server-side 3D map. Instead of sending the raw image, the client usually sends image queries such as local features. However, these features can still reveal privacy content.
Inversion attacks can reconstruct RGB images from keypoints and descriptors, so hiding the raw image alone is not sufficient. This motivates privacy-preserving image queries via PPIQ, the goal is to keep localization possible from obfuscated queries while making private content harder to recover.
Recent attacks reveal remaining recoverable cues. In geometrically based obfuscation, neighboring obfuscation can reveal key point layouts, which can enable image reconstruction. In segmentation-based representations, segmenting map may still leak scene content. Our method is Dual Convergent Lines, or DCL.
It lets keypoints to dual-converging lines. This design makes keypoints recovery imposed, improves the outlier resilience, and preserves line -based localization. Construction is simple. We extract keypoints, split the image into two regions.
Place two anchors on the center line, and replace each key point with a line to its assigned anchor. Then we remove the original key point positions. The server receives only authenticated lines and descriptors. To see why this helps, first recall the geometric recovery attack.
The attacker chooses a target line showing red, finds a neighboring obfuscation showing green, and estimates the hidden point by minimizing distances to the neighboring lines. Under DCR, recovery has two failure modes. In mode one, the blue point is the true key point and the red line is the target line.
When neighbors share the same anchor, all green lines converge to the anchor. So the attacker objective is minimized at the anchor, not at the troop key point. The recovery point collapses to a long location. Mode 2 appears near the partition boundary.
Again, the blue point is the true key point and red line is the target line. Neighboring lines from the opposite anchor become nearly parallel to the target line. This produces an unstable high variance solution far from the original key point. Here is the recovered key point layout.
Randomized still reveals the original structure, while DCR largely destroys the layout. DCR is still line-based so we can use the L_C_P_ solver. We only avoid the generated samples by rejecting minimal subset from a single anchor, and using lines from both anchors.
DCR shows much larger recovery errors and degraded reconstruction metrics across all datasets. For localization, DCR keeps real-time performance and practical accuracy, although it trades some accuracy for stronger attack resilience.
Prior geometric methods still reveal recognizable seam contact. With DCR, recovered images become largely unrecognizable. DCR revisits geometry obfuscation on the recent recovery attacks. GeoRanker lifting makes keypoints recovery ill-posed through anchor collapse or near parallel instability.
while remaining compatible with line-based localization.
