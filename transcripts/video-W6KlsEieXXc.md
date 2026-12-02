# Semi-supervised Echocardiography Video Segmentation via Anchor Semantic Awareness and Continuous Pseudo-label Reforging

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37844

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone. I am Yunpeng Fang, and today I will present our work, EchoForge, a semi-supervised framework for echocardiography video segmentation. The key idea is to improve video segmentation under very limited annotations by combining anchor semantic awareness with continuous pseudo-label reforging.

Echocardiography is widely used for cardiac assessment because it is real-time, non-invasive, and cost-effective. Accurate segmentation of the left ventricle is essential for clinical measurements such as ejection fraction. However, this task is difficult due to speckle noise, blurred boundaries, large cardiac motion, and sparse annotations, which are often available only at ED and ES frames.

Existing methods have made progress, but each line has limitations. Frame-based CNN methods ignore temporal dynamics. Optical flow and temporal fusion methods introduce motion cues, but are sensitive to ultrasound noise. Recent large model and memory-based methods have stronger representations, yet they still struggle to fully exploit unlabeled frames in echocardiography videos.

To address these issues, we propose EchoForge. The framework contains two core modules. The first is Anchor Semantic Awareness, or ASA, which includes anchor recalibration and temporal semantic fusion. It enhances noisy features and improves temporal consistency. The second is Continuous Pseudo-label Reforging, or CPR, which refines pseudo-labels for unlabeled frames and provides more reliable semi-supervised supervision.

Here I focus on Anchor Recalibration. Instead of using global attention directly on noisy ultrasound features, ARC learns foreground and background anchors. These anchors are updated with local neighbor features selected by KNN. Then, uncertain patches are recalibrated toward the more reliable anchor, while high-confidence regions are preserved. This helps suppress speckle noise and recover clearer boundaries.

We evaluate EchoForge on two public benchmarks, CAMUS and EchoNet-Dynamic. CAMUS contains 500 patients with two-chamber and four-chamber videos, while EchoNet-Dynamic contains over 10,000 four-chamber videos. For training, we follow the sparse annotation setting and use only ED and ES annotations.

Compared with state-of-the-art methods, EchoForge achieves the best overall performance. On CAMUS-semi, it reaches 94.89 mDice, and on EchoNet-Dynamic, it reaches 93.63 mDice. It also reduces boundary errors and improves the correlation of left estimation, showing that the improvement is meaningful not only for segmentation accuracy but also for clinical measurement.

Efficiency is also important for clinical use. EchoForge runs at 46 FPS, achieving real-time inference while maintaining the highest accuracy. Though regression and Bland-Altman results further demonstrate better agreement between predicted and ground truth functional measurements.

The visual results show the same trend. Green denotes the ground truth, red denotes the prediction, and yellow denotes the overlap. EchoForge produces more complete and stable left ventricular contours, especially in frames with blurred boundaries or strong shape deformation.

The ablation study validates the contribution of each component. Starting from the baseline, adding temporal semantic fusion gives a large improvement. Anchor recalibration further improves the result by suppressing noise. Finally, CPR brings the full model to 94.89 mDice, confirming that pseudo-label reforging is crucial for semi-supervised learning.

We also study the internal design choices. Two anchors provide the best balance between accuracy and speed, and setting K to 16 in KNN gives stable performance. In CPR, both channel attention and the FlameRise strategy improve pseudo-label quality, especially by avoiding noisy supervision at the early training stage.

To conclude, EchoForge addresses three key challenges in echocardiography video segmentation: noise, temporal deformation, and sparse annotations. ASA improves boundary quality and temporal consistency, while CPR provides robust pseudo-label supervision. As a result, EchoForge achieves state-of-the-art accuracy with real-time inference. One limitation is that extremely low-contrast cases with severe acoustic shadowing remain challenging. In the future, we will further enhance the robustness of the model to extreme cases.

That concludes my presentation of EchoForge. Thank you for watching.
