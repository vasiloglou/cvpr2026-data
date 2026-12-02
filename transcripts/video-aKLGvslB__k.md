# AutoCut: End-to-end advertisement video editing based on multimodal discretization and controllable generation

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38841

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Welcome everyone. Today, we will present AutoCut, an end-to-end system for automatically editing short-form advertisement videos. This work is a collaboration between Tsinghua University and Kuaishou Technology, and it has been accepted by CVPR 2026. The key idea is to unify video, audio, and text with discrete multimodal tokens so that the system can generate coherent advertisement videos with much less manual effort.

Short-form videos have become one of the most important formats for digital advertising. However, producing these ads is still costly and labor-intensive because editors need to separately select footage, arrange clips, write scripts, and choose background music. Existing AI tools are often fragmented and modality-specific, which makes the whole workflow inefficient. Therefore, our goal is to build a scalable and unified editing pipeline that reduces production time while improving video coherence.

This slide shows the overall framework of AutoCut. Video frames are encoded by a ResNet-50 visual encoder, while audio segments are encoded by a PANNs audio encoder. Then, RQ-VAE converts these continuous video and audio features into discrete tokens. Together with text tokens, these multimodal tokens form a shared token space, allowing the language model to reason jointly over video, audio, and text.

AutoCut uses a two-stage training strategy. In the first stage, we perform multimodal alignment on about 700,000 advertisement samples. The Qwen2-8B backbone is frozen, and only the newly added multimodal embeddings are trained to align video, audio, and text tokens. In the second stage, we conduct supervised fine-tuning on about 100,000 curated samples. Through this stage, AutoCut learns four editing tasks: video selection, video sorting, script generation, and background music selection.

This slide shows how we construct the SFT dataset. We first filter raw advertisement videos using temporal constraints, such as clip number, clip duration, and video duration. We also use Qwen2.5-5L-32B to evaluate visual-script relevance and keep videos where most clips are well-aligned with the script. After filtering, the remaining high-quality samples are reorganized into four task formats: selection, sorting, script generation, and BGM selection.

We evaluate AutoCut across video, script, audio, and human perception. CSA and CRA measure clip selection and ordering. VSC, SQ, and WCD measure visual-script alignment, script quality, and timing consistency. MSS evaluates background music matching, while human evaluation reflects the final perceived quality of the advertisement. This table compares AutoCut with several text-only and multimodal baselines across video, script, and audio tasks. AutoCut achieves strong results in clip selection and visual-script alignment and shows clear advantages in clip ordering, script quality, timing consistency, and background music matching. Overall, the results show that AutoCut provides a more balanced solution for end-to-end advertisement video editing.

This case shows an advertisement for wireless earbuds. Given the product information and candidate clips, AutoCut selects relevant shots and arranges them according to the product selling points. For example, design-related sentences are matched with close-up shots of the earbuds and charging case, while functional claims such as instant pairing and customizable EQ are matched with phone interaction clips. As a result, each script sentence is aligned with a suitable visual segment and timestamp.

To conclude, AutoCut provides a unified end-to-end pipeline for advertisement video editing. Its key idea is to convert video, audio, and text into a shared discrete token space, enabling controllable multimodal reasoning. With task-oriented training data, AutoCut achieves balanced performance across editing tasks and offers a practical solution for scalable advertisement video production.
