# VIRO: Robust and Efficient Neuro-Symbolic Reasoning with Verification for Referring Expression Comprehension

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38819

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone. My name is Hejin Park and today I will present our work, Robust and Efficient Neuro-Symbolic Reasoning with Verification for Referring Expression Comprehension. This work is done with Junyup Kwon, Suah Kwak, and Jeong-Seok.

Let me first introduce the task. Referring Expression Comprehension, or REC, aims to localize the image region referred to by a natural language query. For example, given the expression, "a person wearing a hat to the left of a car," the model should identify the correct person in the image.

In compositional zero-shot REC, the query often contains multiple semantic components, such as the target object, attributes, and spatial relations. A common pipeline uses an LLM to generate a reasoning plan for it, and an open-vocabulary detector to produce candidate boxes, and then a reasoning module selects the best matching region. However, this pipeline has several important limitations.

The first limitation is noisy perception from open-vocabulary detectors. Although these detectors are powerful, they can produce false-positive candidates. For example, a detector may incorrectly classify unrelated regions as a coat. Once a wrong candidate enters the reasoning process, the error can propagate through later steps, leading to cascading errors.

The second limitation is forced prediction. Many existing methods always return a bounding box, even when no candidate actually satisfies the query. In this example, the query asked for a person to the left of an elephant, but neither candidate is really to the left of the elephant. Still, previous methods may select a high-confidence box, producing a hallucinated output.

The third limitation is redundant per-image planning. In practice settings, such as text-to-image retrieval or robot grounding, we often need to evaluate one query over many images. If the method generates a new LLM or VLM plan for every image, the planning cost grows linearly with the number of images. This becomes computationally expensive.

To address these problems, we propose VIRO, which stands for Verification-Integrated Reasoning Operators. The key idea is simple. Instead of executing a program and always returning a result, VIRO verifies each reasoning step. If an intermediate result is not satisfied, the system can return an empty output, meaning no valid target exists.

VIRO also uses a decoupled architecture. The LLM generates the query-level reasoning plan only once, and this plan can be reused across multiple images. This makes the method scalable to the one-query, many-images setting.

Here is the operator-level verification process. The LLM-generated program may include operators such as finding a person, finding an elephant, and checking whether the person is to the left of the elephant. Before passing each intermediate output to the next operator, VIRO verifies it. And we use uncertainty verification for detected candidates and logical verification for relations. For more details of our verification design, please refer to our paper.

And our design also improves efficiency. Previous methods perform planning separately for each image, so the planning cost of O of N. In contrast, VIRO performs planning once for the query and then applies the same plan to all images. Therefore, the planning cost becomes big O of 1.

For evaluation, we consider both target-present and target-absent cases. For the target-present samples, we measure the True Positive Rate, which reflects standard REC accuracy. For target-absent samples, we measure the True Negative Rate, which evaluates whether the model correctly returns no target.

The first experiment evaluates target-absent reliability. Compared to previous zero-shot compositional reasoning methods, our VIRO method significantly improves no-target reliability. Specifically, VIRO achieves a TNR of 50.2 while maintaining a competitive target-present TPR of 71.9. This shows that VIRO can reduce forced predictions without sacrificing standard REC performance too much.

And the second experiment evaluates efficiency when scaling to many images. In the one-query, one-image setting, VIRO achieves a reasoning time of 0.71 seconds, which is faster than other prior compositional reasoning methods. On the right side, more importantly, in the one-query, N-image settings, VIRO scales much more efficiently because the LLM planning is not repeated for every image.

And this is our conclusions. And thank you for listening. I would be happy to take any questions.
