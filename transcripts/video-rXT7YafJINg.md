# Reinforcing Structured Chain-of-Thought for Video Understanding

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/36512

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, I'm Peiyao Wang from Stony Brook University. Today I'm happy to present our work as DRL, reinforcing structured COT for video understanding. This work aims to improve video reasoning through structured reinforcement learning without requiring expensive child slot annotations.
Let's first look at the motivation. Current video reasoning methods mainly follow two paradigms. The first is RLONet training, where the model is supervised only by the final answer. This often leads to thinking drift, weak intent programming and unstable reasoning. The second is SFT plus RL.
Although it improves reasoning quality, it requires expensive channels start annotations and may limit generalization through imitation learning. Our goal is to achieve efficient grounded and generalizable video understanding without any authority annotations.
Our contribution are threefold. First, we introduce a structured chael format, consisting of summarizing, thinking and answer, which improves temporal grounding before reasoning. Second, we propose two self -supervised objectives, consistency of visual carnage or CVK and dynamic variety of reasoning.
or DVR to stabilize exploration during reinforcement learning. Third, SDRL achieves state -of-the-art performance across multiple video reasoning benchmarks while producing shorter and more efficient reasoning trajectories.
The key idea of the SDRL is to explicitly separate perception and reasoning. We first generate a summary that captures key events as temporal order in the video. Then the model performance reasoning based on this structured summary. Finally, it produces the answer. This structured process forces the model to understand.
understand what happened before reasoning about why it happened.
To optimize the structure of the reasoning process, we introduce two self-supervised objectives. The first is CV key. Giving multiple sampled response from the same video, CV key minimizes the divergence among their summaries, encourage more consistency and grounded real understanding. The second is DVR.
DPR maximizes token-wise entropy to encourage diverse reasoning paths. Importantly, the diversity stress is dynamically adjusted according to graph accuracy. With model is uncertain, we encourage more exploration. When it becomes confident, we reduce diversity and improve stability.
We further integrate DVK and DVR into a token-wise weighted GRPO objective. Different parts of the structured output receive different weights. Summary tokens are guided by DVK while reasoning tokens are guided by DVR. This allows us to jointly optimize answer correctness.
Structure the format, consistency, and diversity within a single reinforcement learning framework. Here are the main components.
Gotcha achieves results. SDRL achieves state-of -the-art performance on several challenging video reasoning benchmarks including Next GQA, MMDQ, VideoMMU, TempCompas, and MV Bench compared with strong RL -based lines such as VideoRL.
1. TV-GRPO -SDRL consistently improves reasoning performance. The updated study further shows that both C-VK and DVR contribute significantly, and their combination achieves the best overall performance. This example illustrates by
SDRL existing methods fail to correctly identify the next action because they don't follow the model the temporal order of events. SDRL first constructs a structured summary that preserves the complete action sequence. This stronger temporal grounding enables the model to reasoning
correctly and predict the next step.
In another example, video R1 and video RFT generate verbal and low information density descriptions. This description creates longer and less stable reasoning passes. In contrast, SERL extracts concise and highly relevant visual facts. This leads to a shorter reasoning chain, better grounding and
ultimately the correct answer.
To summarize, SDRL introduced structure-driven reinforcement learning for video understanding through a summary think -answer framework. We propose two self-supervised objectives, CV-key and DVR, to improve consistency and diversity during reasoning. Together with token-wise weighted optimization, SDRL achieves
strong performance without requiring any CHAMPAS authentication. Thank you very much for listening.
