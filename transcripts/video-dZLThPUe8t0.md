# CARLoS: Retrieval via Concise Assessment Representation of LoRAs at Scale

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/40254

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi everyone, welcome. If you look at open source visual generation today, artists are no longer relying on single foundation models. They are utilizing complex pipelines with dozens of community driven adapters known as LORAs. But as we highlight here, we are facing massive LORA Zoo chaos.
The ecosystem is completely unstructured current discovery relies entirely on broken search meaning sparse misleading or completely absent text metadata provided by creators this forces artists into endless blind trial and error to find the right style and leaves platforms completely in the dark regarding legal risks and copyright infringements
Our goal is simple. Deliver true semantic lower retrieval without using a single byte of metadata or creator descriptions. To achieve this, our method isolates an adapter's true visual behavior by running it through a fixed prompt set.
In the indexing stage, we pass a pool of over 650 Loras through hundreds of diverse prompts across 16 random seeds. By comparing the base SDXL generations to the Lora-modified generations in clip space, we extract a series of clip diff vectors.
We then compress each Lorenz complex visual impact into three simple, concise Carlos metrics. First, direction. A vector representing the core semantic or stylistic shift. Second, strength. A scalar quantifying the magnitude of that change.
Third, consistency. A scalar measuring the pair-wise cosine similarity to gauge how predictable and stable that effect is across different fields and prompts. During retrieval, when a user enters a query like vibrant colors, we append it as suffix.
To our prompt set. To computer a reciprocal target direction in clip space. We first train candidates via cosine similarity to our pre-computed direction signatures, the ones we made here. Then we pass them through a crucial filter by strength and consistency block, this one.
This automatically weeds out adapters that are completely chaotic or so strong that they hijack the user's prompt. The results are stunning. Each image here represents a single neural retrieved by Carlos where the query is in blue. You can see Carlos in action across art styles like pixel art.
cinematic effects such as warm tones and deep semantic shifts like kimono while text-based retrievers like Quantum 3 and E5 often get tripped up by keywords and descriptions, Carlos looks directly at visual execution, consistently delivering results which are diverse
Query adherent and prompt consistent. Quantity activity, our VLM evaluation, conducted upon hundreds of different queries, shows Carlos outperforming all text baselines across models like SIGLIB2 and QUENT2.5. This is strongly backed by our subjective user study, where humans overwhelmingly preferred Carlos across the board.
Now, if we look at our strength and consistency analysis, you can see how our framework successfully maps the entire corpus distribution, allowing us to accurately filter out the red shaded zones, here and here, of prompt hijacking or chaotic models. Finally, we apply this to
to ruling out copyright infringement. Our metrics serve as direct technical proxies for legal frameworks. Strength proxies substantial similarity, while consistency proxies volitional control. This means weak or inconsistent Loras can be safely classified as
A low legal risk providing hosting platforms with a scalable automated screening tool. Everything, our index data set, code and web demo is fully open source. Thank you and I'd be happy to take any questions.
