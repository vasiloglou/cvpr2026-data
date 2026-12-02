# TokenTrace: Multi-Concept Attribution through Watermarked Token Recovery

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39210

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi guys, my name is Lee. I'm excited to present the token choice, which is a novel framework for model concept attribution in AI generated images. Our work focused on creating a reliable way to trust and identify specific personalized concepts used by the diffusion model during the generation process.
So the rest of diffusion models have made it easy to personalize image generation with just a few reference images. However, this creates a need for concept attribution, which is essentially the inverse process, like identifying the source concept with a generated image, while existing methods use max visual similarity or standard automarchy, they often fail when the images are...
companies are involved multiple overlapping concepts
So we looked closely at the automark editing model, which uses an invisible secret message added to specific image regions. While effective for localizing the message, it also faces a major challenge, like it cannot extract automarks when the pixels from two different concepts, like chicken and mosaic pattern, overlap completely.
So the limitation is primarily gaps that Falcon tries aims to bridge.
So in order to solve this, we propose the token trust. Instead of watermarking pixels at the very end, we integrate the watermark earlier in its generation pipeline. Like we use a concept encoder to generate a concept secret for each unique prompt token. And this secret is then embedded directly into a latent diffusion model, ensuring the watermark is a foundational part of the concept identity.
And the second phase is attribution process. We use our secret decoder, analyze generated latent to extract the original concept secret that guided by user query prompts. Such process allows us to recover specific watermark tokens and confirm which personalized concepts were used to create the final image.
So the technical heart of our system involves a specialized architecture that uses image and class encoders paired with an attention model to ensure its efficiency and maintains the quality of the original generation, which keeps most of components to be frozen and only choose projection layer and attention mechanism. This allows us to map the unique concept secret.
to a specific embedded space without betraying the entire model.
So when tested on the WikiArt dataset, the token trust showed good performance in head-to -head competition with passive methods like the clip and other proactive methods like the custom mark, all while method token trust achieves higher results, specifically the token trust reached a beta accuracy of 98%.
And an execution accuracy of 91% setting a new sort of false reliability.
So we further evaluated our metrics using the image net dataset to see how it handles the general single concept against token choice outperformed on competing method specifically to maintain a high attribution accuracy of over 90% proving that framework is robust not just for artistic styles but also for a wide range of real world objects and categories
So the ultimate test for the token trust is handling multiple concepts in a single generated image. For example, for a two-customized concept which achieves 94 .15 % accuracy, when improved to 96% when we apply the prompt weighting strategy, even when scaling up to like four general concepts.
Overall combined approach maintained an attribution accuracy of 86.08%, significantly higher than previous data measured. Thank you for your listening.
