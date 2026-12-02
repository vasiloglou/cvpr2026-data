# First Logit Boosting: Visual Grounding Method to Mitigate Object Hallucination in Large Vision-Language Models

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37744

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello, my name is Ji-ho. In this video, I will present our work, First Logit Boosting: Visual Grounding Method to Mitigate Object Hallucination in Large Vision-Language Models.

Large Vision-Language Models, or LVLMs, have shown strong performance on multimodal tasks. However, they still suffer from object hallucination, where the model generates objects that are not actually present in the image. This is a critical issue because it reduces the trustworthiness of LVLMs.

Several approaches have been proposed to mitigate object hallucination. Among these methods, training-free decoding methods are practical because they do not require retraining or external models. A representative example is Contrastive Decoding, which contrasts the original response with a hallucinated response from a part of the input. However, this CD method still has two major limitations. First, they often fail to handle long-term decay, where visual grounding becomes weaker as generation progress. Most LVLMs adopt RoPE, which encodes tokens based on their relative positions. This can cause long-term decay, which Contrastive Decoding cannot effectively handle. Second, Contrastive Decoding method usually requires two-fold passes at each decoding step, which significantly increase inference time.

To solve these limitations, we utilize the first token logit. Our key motivation is simple. The first generated token is produced closest to the visual tokens. Therefore, its logit distribution contains the most visual grounded information than those of later tokens. And we found that the first token logit has two useful effects. The first one is the direct visual grounding effect. The first token logit tends to assign higher scores to visually grounded objects than to hallucinated objects. Therefore, reusing this logit can serve as a persistent visual anchor throughout generation. The second one is the implicit visual referencing effect, which we call the "the" effect. We observe that generation starting with "the" tend to produce more visually grounded noun phrase. This phenomenon suggests that linguistic initialization can implicitly enhance visual grounding.

Based on these observations, we propose First Logit Boosting, or FLB. FLB stores the logit distribution from the first decoding step and adds it during later decoding steps with increasing weight. With an adaptive plausibility constraint, we prevent the selection of implausible tokens caused by boosting.

In the experiments, we evaluate FLB on AMBER and CHAIR, two standard benchmarks for object hallucination in LVLMs. And we test two LVLM backbones, LLaVA-1.5 and InstructBLIP, and compare FLB with vanilla decoding and three Contrastive Decoding baselines: VCD, ICD, and M3ID.

The main experiment result shows that FLB outperforms previous CD methods on various benchmarks and models. Importantly, FLB does not harm sentence quality. The average sentence length remains similar to the baseline, and GPT-4V-based evaluation shows that FLB improves both accuracy and detailedness of generated sentence. Also, FLB can effectively mitigate long-term decay, unlike other previous CD methods. Another advantage is efficiency. Unlike Contrastive Decoding methods, FLB does not require an additional forward pass. Therefore, its inference speed remains close to the baseline, while Contrastive Decoding methods are almost twice as slow.

In addition, we further validate the "the" effect using statistical and entropy analysis. The statistical analysis shows that generation starting with "the" tend to have lower hallucination rates. And the entropy analysis also shows that logit distributions boosted with "the" have lower entropy, which is relate to more stable and grounded generation.

To conclude, FLB is a simple and training-free decoding method that reduces object hallucination by preserving early visual grounding through two effects. It achieves consistent improvements across different LVLMs and benchmarks, while keeping the inference cost close to vanilla decoding.

And please read our paper for more details on the formulation, implementation, and additional experiment results. Thank you.
