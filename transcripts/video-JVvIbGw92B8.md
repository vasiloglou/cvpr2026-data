# Fine-Grained Multi Image Object Hallucination Benchmark

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38684

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Here we present fine-grained multi-image object hallucination benchmark. Hello, I'm Chae-yeon and one of the first co-authors. Jun-ki Min will also be presenting.

Multimodal large language models can now reason over multiple images simultaneously. However, object hallucination, where models generate plausible but incorrect descriptions about objects, has not been properly evaluated in this multi-image setting.

So we define this as multi-image object hallucination, and we identify two compounding failure dimensions.

The first dimension is perceptual failure, when models struggle with small or occluded objects within individual images.

And the second dimension is integration failure, a phenomena that models confuse object identities when combining, aggregating, comparing, or retrieving information across images.

As you can see on the right, even the state-of-the-art models such as GPT-4 and Gemini hallucinate in these multi-image scenarios.

So why does multi-image object hallucination matter?

More and more real-world applications rely on multi-image understanding. In these settings, object hallucination can directly threaten safety or trustworthiness. However, no existing benchmark specifically evaluates this.

Here we compare existing benchmarks across five key dimensions.

As you can see, each prior benchmark covers only a subset, which is like either multi-image or hallucination diagnosis. Or their task coverage is limited to simple existence or binary yes or no format.

Current benchmarks do not cover controlled adversarial conditions nor diverse task range.

In contrast, our benchmark is the first to cover all five dimensions.

In our framework, we combine four object-centric tasks and three multi-image reasoning patterns and three adversarial pressures.

And this figure shows the overall structure of our benchmark.

And we'd like to go over benchmark design part. For more detail, please refer to our paper section 3.

First, we define three reasoning patterns which capture how models integrate information across images.

First, the comprehensive pattern requires aggregating across all images. For example, there are some questions like, "Does any image contain a zebra?"

A comparative task identifies differences between images with questions like, "Which image contains more cars?"

Finally, selective pattern requires retrieving one specific image that matches the criteria.

The questions start with the prefix, "In which image..." and blah, blah, blah.

And we also define four object-centric tasks motivated by the perception benchmarks like MME.

Beyond simple existence, we evaluate counting, attribute binding, such as finding a red car, and also the position.

Finally, we introduce three adversarial pressures.

The hard positive examples contain objects that are present but not, but quite hard to detect.

We filter these using bounding box size and clip similarity.

And the hard negative examples contain contextually misleading scenes where the target object is absent, but co-occurring objects suggest its presence.

And we use co-occurrence statistics and clip-based confusion for filtering.

And inspired by visual haystack problem, we also vary the number of input images from two to like eight or 10 to test integration capacity.

Now we'll talk about results and discussion.

Here is the full result table across 25 models. Let me highlight the key takeaways.

The overall average performance across all models were remarkably low at 36%, with even the state-of-the-art model, Gemini Pro, achieving only 64%. Additionally, counting and selection were confirmed to be the most challenging task and reasoning pattern.

As you can see in the figure, most models show their lowest performance on the selection task.

In the comparison across task, existence was the easiest, which highlights the limitations of previous object hallucination benchmarks that only cover existence in their evaluations.

In the comparison across adversarial pressure, increasing the number of images resulted in most dramatic drop in performance.

Through additional analysis, we observed that simply having high accuracy on easy questions does not necessarily mean a model handles hallucination well.

Even models with high accuracy on easy questions showed significant performance degradation under hallucination pressure.

We also conducted an experiment to examine the relationship between multi-image and hallucination.

We compared three settings. First, splitting four images and averaging the performance on individually queried images.

Second, querying a question correct only when the individual images were answered correctly.

Third, performance on multi-image questions directly.

The model's tendencies fell into roughly three patterns.

For commercial models, when all individual questions were answered correctly, the corresponding integrated multi-image questions was also answered correctly in most cases, suggesting that there are no issue arising during the multi-image reasoning process and that most errors stem from perceptual errors on individual images.

In contrast, the gap, the gap between condition B and C was notably large for most open-source models, indicating that the problems occur during multi-image reasoning.

In particular, LLaVA 1.3 showed a severe performance drop as it was not trained on multi-image inputs.

Now let's move on to conclusion.

In conclusion, through the MIOH benchmark, we were the first to define and evaluate object hallucination with fine-grained questions in the multi-image setting.

We confirmed that even powerful multimodal LLMs struggles with object-centric reasoning and analyzed this by decomposing errors into perceptual and cross-image reasoning patterns.

Through this, we demonstrated that multi-image inputs can themselves be a source of hallucination, and by analyzing these issues across various factors, we propose directions for improving multi-image models.
