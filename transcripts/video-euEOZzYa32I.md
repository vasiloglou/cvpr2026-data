# MoVie: Broaden Your Views with Human Motion for Action Detection

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38230

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, I'm Diyang. Today I will present movie, a framework for frame-wise human action detection. This is joint work with Mahmoud Ali, Xuanlong Yu, Xi Shen, Quan Kong, Giampaolo Franchisca and Francois Bremont. Action detection aims to predict action labels for every frame in an untrimmed video.
This is challenging because videos are long and action may overlap. Real-world scenes include occlusion, lighting changes, background clutter and viewpoint variation. Existing RGB-based methods capture strong visual semantics, but motion dynamics are only implicit. Skeletons provide explicit body movement, but common skeleton features are often coarse and label-driven.
Directly fusing RGB and skeleton features can also cause feature interference. Our movie does not simply add motion as another modality. Instead, it uses structured motion to guide vision, with the composed skeleton motion into primitive level descriptors, and then use these primitives to regularize RGB visual features.
The framework has two main stages. First, Structural Motion Projection, or SMP. It learns fine-grained motion primitives from skeleton sequences. Second, Motion Guided Feature Regularization, or MGFR, aligns these primitives with visual features for frame-wise action detection.
Specifically, SMP represent complex actions as combinations of basic motion units, such as bending, raising an arm or stepping. We project skeleton features onto a motion dictionary and obtain activation magnitudes for each primitive at each time step.
The second step, M_G_F_R, addresses the mismatch between RGB and motion feature spaces. Instead of directly concatenation, it uses an orthogonal projection to align motion primitives with visual features. This allows motion to guide visual dynamics while preserving semantic diversity.
We evaluate movie on Toyota Smart Home Antrim TSU, Shure 8, Multi-Tumus and PKU-MMD. The main task is frame-wise multi-label action detection and we test the method with both I3D and V-Clip visual features. Movie achieves state-of-the-art performance across multiple benchmarks.
This shows that structured motion remains useful even with strong visual backbones. Qualitative results show that movie improves detection under low light, cluttered backgrounds, occlusion, and noisy skeleton estimation.
Movie introduces a motion video framework that uses structure skeleton motion to regularize visual features. SMP provides primitive level motion descriptors and MGFR injects these cues into RGB representations. The results show that structured human motion is an effective physical prior for action detection.
Thank you for your attention.
