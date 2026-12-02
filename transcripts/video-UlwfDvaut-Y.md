# Multi-Crit: Benchmarking Multimodal Judges on Pluralistic Criteria-Following

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37006

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone. My name is Tianyi Xiong. I'm excited to present our CVPR 2026 highlight paper, Multi-Crit: Benchmarking Multimodal Judges on Pluralistic Criteria Following.

With the rapid development of large multimodal models, a popular trend is to develop LLMs as judges for evaluations. This offers two attractive properties. First, it provides human-aligned evaluation at scale. Second, it can follow user-specified evaluation criteria, making it a flexible interface for diverse evaluation needs.

However, this flexibility has been largely overlooked in existing evaluations. Most multimodal reward benchmarks mainly test whether a judge agrees with human preferences at the overall response level, deciding whether response A or B is better. In real evaluation scenarios, however, two responses may exhibit trade-offs across different criteria. Therefore, the preferred response can change depending on the evaluation criterion. This motivates our central research question.

Can LMM-based judges follow diverse evaluation criteria and recognize trade-offs and conflicts among criterion-level judgments?

To answer this question, we introduce Multi-Crit, the first benchmark designed for pluralistic criterion-level evaluation of multimodal judges. Multi-Crit contains challenging response pairs with subtle quality differences. It also provides criterion-level human annotation that reflect intra-sample preference conflicts. For instance, in the figure on the right, response A has fewer hallucinations and is more concise, whereas response B provides more visual details, include more reflection in the thinking process, and has better logical coherence.

How we build Multi-Crit. Multi-Crit covers two major judgment scenarios. The first is open-ended generation, where responses are free-form and fixed metrics are limited. The second is verifiable reasoning, where we are interested in the quality of the reasoning process. We collect prompt from eight sources, generate candidate responses from both proprietary and open-source models, and then apply filtering to select response pairs with subtle yet meaningful differences.

For both the open-ended and reasoning splits, we define five evaluation criteria. For each response pair and each criterion, we collect judgments from three independent human annotators. We keep a criterion-level label only when all three annotators agree. Finally, we aggregate the judgment for each prompt and response pair and conduct a final verification step. This process ensures that most retained response pairs exhibit clear preference conflicts across criteria.

In total, Multi-Crit contains 425 response pairs, 1,425 criterion-level human judgments, and 782 pair of criteria that shows preference conflicts. Here, we summarize the key statistics.

To systematically evaluate criteria following ability, we introduce three complementary metrics. First, Pluralistic Accuracy. The judge has to get every criterion correct for the same multimodal prompt and response pair. Second, Trade-off Sensitivity, which measures whether the judge notices that a trade-off exists. It only needs to detect at least one pair of criteria with the preferred responses differ. Third, Conflict Matching Rate, a deeper version of trade-off evaluation. When humans flag a conflicting criterion pair, CMR measures whether the judge gets the conflict direction correct and resolves both sides consistently with humans.

Our main experiments are conducted on 25 large multimodal models, including proprietary models, open-source models, and judge models fine-tuned on critic data.

Finding one: Even the strongest proprietary models struggle to maintain consistent pluralistic criteria following. The strongest model, Qwen2.5-72B-Instruct, achieves only 32.78 point in pluralistic accuracy on the open-ended split. This shows that even for frontier models, satisfying all criteria simultaneously remains challenging.

Finding two: Open-source large multimodal models lag behind not only in criterion-level accuracy but also in their ability to recognize trade-offs and preference conflicts. In many cases, they tend to assign the same preference across different criteria.

Finding three: Current fine-tuned judge models, which are trained on critic data that reflect holistic response quality, do tend to improve judgments related to visual grounding. But they generalize poorly to pluralistic criterion-driven evaluation. In other words, holistic preference data does not generalize to more fine-grained criteria.

We further analyze recently popular reasoning fine-tuned models. Across all three metricses, GRPO-based reasoning models does not consistently improve reasoning judgment compared to the base model. Instead, it weakens the model ability to recognize trade-offs.

Finally, we ask, where are the upper bounds of current large multimodal judges? For both open-source and proprietary judge model groups, we plot the best criterion-level judgment accuracy against human inter-annotator agreement. We find that the strongest proprietary models align closely with human annotator agreement. In contrast, open-source models show weaker and less consistent alignment. This suggests that two different challenges. Open-source judges will benefit from scaling high-quality human preference annotation. For proprietary models, the next challenge is to surpass human-level evaluation alignment.

Overall, Multi-Crit serves as a challenging benchmark for exploring the limits of current AI-based multimodal judge systems, paving the way towards more steerable, reliable, and potentially super-human AI feedback. For more details, please refer to our paper and project page. Thanks for listening.
