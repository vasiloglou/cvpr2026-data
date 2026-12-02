# Poster Session 4 & Exhibit Hall w/ Coffee Break [4:45-6:45]

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37599

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi everyone. I'm Shijia Yang. Today I'm presenting CaptionQA, is your caption as useful as the image itself, accepted at CVPR 2026. This is joint work with Yuno, and collaborators from UT Austin, Stanford, AMD, and Northwestern.

Image captions are widely used as substitutes for visual contents in document automation, e-commerce recommendations, privacy preserving retrieval, and embody AI pipelines. But current benchmarks mostly only evaluate models on QA on image tasks. They don't tell us whether a generated caption can actually replace the image for downstream use. This raises a fundamental question, can a caption answer the same questions as the image itself?

CaptionQA answers this with a simple three-step protocol. First, a multimodal LLM generates a caption for an image. Second, a text-only LLM answers multiple choice questions using only that caption, no image access. Third, we score how many questions the caption enables the LLM to answer correctly. Here is the stats of CaptionQA, averaging over 50 questions per image, far denser than existing benchmarks.

We cover four specialized domains, natural images with objects and scenes, documents including forms, charts, and tables, e-commerce product pages with attributes and branding, and embody AI with perception and spatial reasoning from robotic datasets. Together, these span 25 top-level and 69 subcategories.

Each domain has a two-level taxonomy designed by human experts with model assistance. Our benchmark is the first benchmark explicitly defined the specific domain needs. The diagram shows the full structure from high-level categories like perception and attributes down to specific subcategories. This enables fine-grained diagnostic analysis of where caption fail.

Benchmark involves four stages. First, we generate over 100k candidate questions using GPT-5, 4O and 4 Mini. Second, we deduplicate using semantic embeddings. Third, we filter out questions answerable without visual grounding by testing a text-only model. Finally, dual model validation with GPT-5 and Gemini 2.5 Pro plus human refinement produces the final benchmark, reducing human annotation effort by over 90%.

For the QA judge, we evaluated four LLMs across faithfulness, efficiency, performance, and stability. We selected Qwen 2.5 72B. It runs at 21 queries per second with only 0.02% accuracy variance, completing the full benchmarks in 25 minutes on a single AMD MI325 GPU. This makes large-scale evaluation practical.

Here's our key finding. The bar chart shows QA on caption accuracy in dark colors versus QA on image in light colors. Every model shows a substantial gap, up to 32.4 of utility loss when going from image to caption. Critically, models that score nearly identical on image QA benchmarks can diverge dramatically in caption utility. For example, Claude Sonnet 3.5 and Llama 1 Vision differ by only 1% on image QA, but by over 17% on caption utility.

We tested four caption prompts of increasing complexity. Short captions are catastrophically insufficient. The simple prompt just describes this image in detail, captures 99% of the benefit at reasonable lengths. Longer prompts add almost nothing, and surprisingly, taxonomy-hinted prompts actually hurt performance by 10.8%. Models imitate the structure format literally instead of grounding their descriptions visually.

We identify two distinct bottleneck types. Document and e-commerce domains show verbalization bottleneck. The information is in the image, but the caption doesn't express it. Longer prompts help here. Embody AI shows an information bottleneck. The required spatial details are genuinely missing regardless of caption length. Our recommendation, use simple prompts for near-optimal results.

Our benchmark is highly robust. Model ranking stabilizes with just 20 to 40 images, only 10 to 20% of the dataset. Spearman correlation exceeds 0.95 with full rankings using only 10% of images. And our scoring designs favors precision, saying cannot answer is better than giving a wrong answer.

To summarize our four contributions. First, the first utility-oriented caption evaluation benchmark spanning four domains. Second, a deterministic, reproducible evaluation protocol. Third, the finding that models identical on image QA diverge up to 22% on caption utility, and simple prompts achieve 99% of optimal. Fourth, an open-source extensible pipeline for community adoption.
