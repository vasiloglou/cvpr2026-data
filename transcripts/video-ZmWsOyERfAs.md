# Less is More: Data-Efficient Adaptation for Controllable Text-to-Video Generation

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39312

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi everyone. I'm Shihan Chen. In this video, I will introduce our CVPR 2026 paper, Less is More: Data-Efficient Adaptation for Controllable Text-to-Video Generation. Our method learns physical controls from simple synthetic data, yet generates to high-fidelity real scene generation.

Baseline text-to-video models fail to interpret shutter speed. For example, whether we ask for fast or slow shutter, the output barely changes. The model doesn't understand the physical effect.

Because current models can't learn real physical controls from text alone, existing methods rely on massive curated datasets. For examples, bokeh diffusion requires 15,000 photorealistic scenes.

To overcome this data bottleneck, we use a compact synthetic dataset designed specifically to teach physical control signals. A condition refers to a specific control value, C in -1 to 1. For each physical effect, we generate 30 synthetic scenes, though the datasets can be scaled to any size.

We train two LoRA branches on prompts and conditions. At inference, we keep the condition LoRA and only the deep backbone LoRA, discarding the shallow one that absorbs context bias. This preserves control while keeping the backbone clean.

Here, we validate the Less is More hypothesis with full generation metrics. Synthetic training keeps X-CLIP and VQA close to the baseline, while photorealistic training causes a clear semantic collapse, especially for aperture and shutter. This shows that simple synthetic data preserves the backbone better than visually realistic data.

Next, we compare inference strategies. Decoupled inference keeps semantic scores close to the baseline, while full-LoRA inference introduces additional drift. So the key is not only training on simple synthetic data, but also removing the shallow LoRA weights at inference to keep the backbone clean.

Finally, we show qualitative shutter control results. First, we show shutter control across a variety of motion patterns, each generated at three condition values.

Next, we show aperture control, producing smooth depth-dependent blur changes across different scene layouts.

Finally, we show temperature control, adjusting global color tone consistently from warm to cool across scenes.

Thanks for watching. For more details, please read our paper and visit our open-source code repository.
