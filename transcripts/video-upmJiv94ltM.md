# MM-OVSeg: Multimodal Optical–SAR Fusion for Open-Vocabulary Segmentation in Remote Sensing

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38871

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, today I will present our SVPR paper MMOV-SAC.
In conventional segmentation, a model is trained on a fixed label set, so it often fails when new categories appear. Open vocabulary segmentation addresses this by aligning image regions with text features, so the model can segment new categories not seen during training. However, applying OVS to remote sensing is challenging. Most existing models rely on RGB image.
image, and the gel performance will drop sharply under cloudy conditions. SAR image is complimentary because it can penetrate clouds and provides different backscatter information. This leads to our key question: How can we integrate SAR into an OVS framework?
Previous remote sensing OVS models such as GSNet and SEG -SOV are mainly unimodal, they dependent on vision foundation model trained on RGB image, but SAR image have different imaging mechanism. So directly using RGB encoder for SAR is not a idea. Therefore we need an effective image encoder for SAR modality.
Our solution is MMOV-SAC. The key design is to introduce a SAR image encoder through cross-modal destination. CLIP provides use for global visual features and text features, but it's not sufficient for dense local cues. Therefore, we use a Dino-based encoder for SAR which captures stronger local representations and supports both Dino version 1 and version 3.
3. The framework has two stage. In stage one, L_C_M_U_ module trains a Sardino encoder to align SAR features with RGBD no features using paired RGB and SAR images. In stage two, the D_E_F_ module fuse RGB and SAR dense features and combines them with clip uh clipper features.
The output is test-driven segmentation.
For evaluation, we design six settings over three multimodal data sites. These settings cover clear sky and cloudy weather, as well as both indoor domain and cross-domain generalization. Compared with existing OVS models using the VITB16 backbone, MMOV-SAG achieves the best performance on both unseen category and seen categories.
And for the overall performance, MMOVSag achieves the sort of performance with both the VITB 16-bit and the stronger VITL 14-bit. The tabulation study further validates our design removing CMU reduced performance on setting 2 and removing both CMU and DEF cause a further performance drop.
We also compare different SAR encoders. The DINO SAR encoder alone gives the best results. While adding a Calibre SAR encoder reduces performance, this confirms data SAR DINO features are important for OVS.
This visualization result provides similar evidence: compared with unique OVS models, MM/OVS SAC generates more accurate segmentation map under cloudy conditions. In addition,
Scaling the backbone improves accuracy, and the fused features in DEF provides finer spatial localization and stronger alignments with text embeddings for both seen and unseen categories. To conclude, MMOV SAG is a multi-modal optical and SAR framework for open vocabulary segmentation in remote sensing.
It contains two key modules: CMU and DEF. Extensive experiment shows that robust performance across weather and domain conditions. Thank you for watching. Please visit our project page and GitHub link for more details.
