# DuoGen: Towards Autonomous Interleaved Multimodal Generation

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38551

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

We present DuoGen, which moves multimodal generation beyond producing only text or a single image, toward autonomous interleaved generation, naturally combining text and visual outputs in one response, and deciding when images are useful.

What is interleaved generation? Many systems support unified generation, but the user must pick the modality. Interleaved generation lets the model itself decide when a visual output helps, for example, an image after each step of a cooking tutorial, organizing modalities into one coherent response.

Why does this matter? Most systems generate one dominant modality per response, but many real tasks need a sequence of text and images. The model must decide what to say, when to generate images, and how to keep them consistent. This cross-modal sequencing is our focus.

Two lines of related work exist. The first models all modalities with next token prediction, but needs expensive joint pre-training. The second uses hybrid architectures with diffusion-based images, but needs alignment between the language model and the visual generator. Two bottlenecks remain, costly pre-training and scarce interleaved data.

Our contributions are threefold. On the model side, we combine a pre-trained multimodal language model with a pre-trained video generation model, avoiding training from scratch. On the data side, we build a data engine converting webpages into interleaved instruction data. And we introduce a benchmark for interleaved generation.

Here is what DuoGen can do. It generates step-by-step visual tutorials with matching images, handles navigation-style tasks turning an input image into sequential instructions, and performs generation and editing across multiple steps.

The core design answers two questions, when to generate an image, and how to keep multiple images consistent. For the first, the language model emits a special generation token that triggers the visual module. For the second, we use a pre-trained video generation model, packing prior and new images as a conditioned video. Text and images are generated in a loop.

This is the architecture. DuoGen has two pre-trained components, a multimodal language model and a diffusion transformer for video generation. The language model generates text, and when a visual output is needed, emits a begin of vision token. This triggers two conditions for the diffusion transformer, previous images as condition frames, and language model hidden states as the text condition. The diffusion transformer then generates the new image. In short, the language model decides when, and the diffusion transformer decides how.

We train DuoGen in three stages. First, fine-tune the language model with next token prediction to learn when to emit the image generation token. Second, align the language model with the diffusion model by training a connector with a flow matching loss. Third, instruction tune the diffusion side on interleaved data to improve quality and alignment.

Our training data has two parts. Large scale alignment data, covering videos, text-to-image, editing, and multi-reference generation, about 7 million examples, aligns the diffusion transformer with the language model hidden states. High quality instruction data from webpages, synthetic images, and robotic videos, around 300,000 examples, targets interleaved generation.

Here is the alignment data composition. We combine task families, text-to-image for semantic alignment, editing and multi-reference generation for using visual context, video dense captioning for language visual correspondences, and interleaved data for the final task. This makes the language model hidden states compatible with the diffusion transformer.

We also use video dense captioning data. Interleaved generation requires understanding how visual content evolves over a sequence, not just one image per sentence. So we sample multiple frames and caption key moments, describing objects, actions, and transitions, giving dense supervision between language and visual sequences.

Next, how we build instruction tuning data. We start from webpages, which naturally contain interleaved text and images but are noisy. Our data engine cleans them in three steps, extract main content and remove ads and boilerplate, summarize text, caption images, and filter low quality pages, then refine the structure and convert it into a user-assistant conversation.

Here is one example from our data engine. A webpage recipe with multiple images becomes a natural user query, how to make current cookies, and the assistant response is an interleaved answer that explains the recipe step-by-step with images at the right moments.

Webpages are rich but challenging. User images vary in quality, style, and consistency. Webpage structure is messy, some pages too long with repeated images, others too short. Raw webpages introduce noise, which is why our data engine filters, reorders, and rewrites before instruction tuning.

We also build high quality synthetic data, since web data quality varies. We define a taxonomy of eight domains and 151 subcategories, write about 1500 seed prompts, and expand them into over 15,000 instructions with OpenAI O3. We add 15,000 food images for cooking tasks. This complements web data with cleaner, more diverse examples.

Here are synthetic data examples. Compared with website data, synthetic data has better visual quality and a more stable, consistent style.

This table summarizes our main results. The left blocks report GPT-5 based evaluation on cooking 200 and how-to 500, the right reports human ELO scores. DuoGen achieves the strongest performance among open source models, especially in image completeness and coherence, and is competitive with commercial systems.

Here are more visualizations of the benchmark results.

Finally, we verify DuoGen preserves standard generation and editing. On GenEval it achieves strong image generation, competitive with recent unified models. On IMG Edit and G Edit N, it performs competitively on editing. DuoGen extends generation to interleaved responses without sacrificing core single image generation and editing.
