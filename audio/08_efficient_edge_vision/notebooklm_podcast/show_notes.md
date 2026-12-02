# Efficient, Scalable, On-Device, and Test-Time Scaling

CVPR 2026 — NotebookLM deep-dive podcast

Created by Nikolaos Vasiloglou.

## How this episode was made

The material was harvested from CVPR 2026 (5,010 main-conference papers, 1,694 workshop papers, 2,231 recorded talks with transcripts), and every item was read end to end by a small language model running locally (Qwen3.6-35B-A3B). The talks alone were read in 23,899 transcript windows, each one assigned to one of the 12 topics and summarized. That reading was then distilled incrementally, step by step: exhaustive per-topic extraction, a searchable evidence index, targeted deep-dive research questions, topic narratives with traceable citations, and a cross-topic synthesis, all to surface what is genuinely interesting. It is a comprehensive distillation of the conference, not a single deep-research query, and the hosts did not attend the conference.

- Format: deep-dive / length: long
- Sources in the notebook: 35
- Prompt variant used: long
- Audio sha256: `3d24f94c054656fab2df3a8531a1af4e6ce0ee2be209effd05722f9e9ba34238` (99699259 bytes, m4a)
- Listening review: pass

## Workshops and sessions
- Artificial Intelligence for Space (workshop)
- Safe Artificial Intelligence for All Domains (workshop)
- Generative AI for XR and Identity-based Applications (workshop)
- From Perception to Action: Building Efficient and Deployable Robot Intelligence Pipelines with Open-Source Edge AI Toolkits (tutorial)
- Oral Session 6B: Multimodal Reasoning (oral)

## Works discussed
- TransPrune: Token Transition Pruning for Efficient Large Vision-Language Model — Ao Li, Yuxiang Duan, Jinghui Zhang, Congbo Ma, Yutong Xie, Gustavo Carneiro
- iSHIFT: Lightweight Slow-Fast GUI Agent with Adaptive Perception — Sarthak Mehrotra, Sairam VC Rebbapragada, Mani Bonthu, Vineeth N. Balasubramanian
- Enhancing Mixture-of-Experts Specialization via Cluster-Aware Upcycling — Sanghyeok Chu, Pyunghwan Ahn, Gwangmo Song, Seung Hwan Kim, Honglak Lee, Bohyung Han
- HAWK: Head Importance-Aware Visual Token Pruning in Multimodal Models — Qihui Zhu, Tao Zhang, Yuchen Wang, Shuangwu Chen, Xiaobin Tan, Jian Yang
- DocPrune: Efficient Document Question Answering via Background, Question, and Comprehension-aware Token Pruning — Joonmyung Choi, Sanghyeok Lee, Jongha Kim, Sehyung Kim, Dohwan Ko, Jihyung Kil
- When Token Pruning is Worse than Random: Understanding Visual Token Information in VLLMs — Yahong Wang, Juncheng Wu, Zhangkai Ni, Longzhen Yang, Yihang Liu, Chengmei Yang
- Collaborative Multi-Mode Pruning for Vision-Language Models — Zimeng Wu, Yunhong Wang, Donghao Wang, Jiaxin Chen
- VISion On Request: Enhanced VLLM efficiency with sparse, dynamically selected, vision-language interactions — Adrian Bulat, Alberto Baldrati, Ioannis Maniadis Metaxas, Yassine Ouali, Georgios Tzimiropoulos
- Attend Before Attention: Efficient and Scalable Video Understanding via Autoregressive Gazing — Baifeng Shi, Stephanie Fu, Long Lian, Hanrong Ye, David Eigen, Aaron Reite
- Points-Long
- Attention-aware Inference Optimizations for Large Vision-Language Models with Memory-efficient Decoding — Fatih Ilhan, Gaowen Liu, Ramana Rao Kompella, Selim Furkan Tekin, Tiansheng Huang, Zachary Yahn
- Optimizing and Deploying Models on Qualcomm Hardware
- Mobile High-Fidelity Image Generation and Inference Acceleration — Mobile High, Fidelity Image Generation, Inference Acceleration
- Blend-Skip: Early-Exit Object Detection Onboard Nano-Drones
- Neural-Centric Video Processing Pipeline for Unified Multi-Task Inference — Seyeon Lee, Juncheol Ye, Jaehong Kim, Dongsu Han
- SEELE
- Foundry: Distilling 3D Foundation Models for the Edge — Guillaume Letellier, Siddharth Srivastava, Frederic Jurie, Gaurav Sharma
- Agentic Visual Intelligence on the Edge
- Artificial Intelligence for Space
- MasQuant
- SegQuant: A Semantics-Aware and Generalizable Quantization Framework for Diffusion Models — Generalizable Quantization Framework
- A KL Lens on Quantization: Fast, Forward-Only Sensitivity for Mixed-Precision SSM–Transformer Models — Only Sensitivity
- Vision-Oriented Lightweight Neural Architecture Search with Budget-Adaptive Evaluation — Yi Fan, Yu-Bin Yang
- From Memorization to Creativity: An LLM as a Neural Network Designer — From Memorization, Neural Network Designer
- NanoSD: Edge Efficient Foundation Model for Real Time Image Restoration — Subhajit Sanyal, Srinivas Soumitri Miriyala, Akshay Janardan Bankar, Manjunath Arveti, Sowmya Vajrala, Shreyas Pandith
- 3rd Workshop on Efficient and On-Device Generation (EDGE), CVPR 2026 — Device Generation
- Linking Perception, Confidence and Accuracy in MLLMs — Yuetian Du, Yucheng Wang, Rongyu Zhang, Zhijie Xu, Boyu Yang, Ming Kong
- FOZO: Forward-Only Zeroth-Order Prompt Optimization for Test-Time Adaptation — Xingyu Wang, Tao Wang
- ViT3
- AdaBet: Gradient-free Layer Selection for Efficient Training of Deep Neural Networks — Irene Tenison, Soumyajit Chatterjee, Fahim Kawsar, Mohammad Malekzadeh

## Sources
- 01. Topic report: Efficient, Scalable, On-Device, and Test-Time Scaling (4800 words)
- 02. Talk synthesis: Efficient, Scalable, On-Device, and Test-Time Scaling — talk synthesis (1403 words)
- 03. Editorial spine: Efficient, Scalable, On-Device, and Test-Time Scaling — editorial spine (6416 words)
- 04. Paper: TransPrune: Token Transition Pruning for Efficient Large Vision-Language Model (6523 words)
- 05. Talk: iSHIFT: Lightweight Slow-Fast GUI Agent with Adaptive Perception (891 words)
- 06. Talk: Enhancing Mixture-of-Experts Specialization via Cluster-Aware Upcycling (1058 words)
- 07. Talk: HAWK: Head Importance-Aware Visual Token Pruning in Multimodal Models (765 words)
- 08. Paper: DocPrune: Efficient Document Question Answering via Background, Question, and Comprehension-aware Token Pruning (6417 words)
- 09. Paper: When Token Pruning is Worse than Random: Understanding Visual Token Information in VLLMs (7293 words)
- 10. Talk: Collaborative Multi-Mode Pruning for Vision-Language Models (861 words)
- 11. Paper: VISion On Request: Enhanced VLLM efficiency with sparse, dynamically selected, vision-language interactions (7343 words)
- 12. Paper: Attend Before Attention: Efficient and Scalable Video Understanding via Autoregressive Gazing (9905 words)
- 13. Talk: Points-Long (637 words)
- 14. Talk: Attention-aware Inference Optimizations for Large Vision-Language Models with Memory-efficient Decoding (883 words)
- 15. Talk: Optimizing and Deploying Models on Qualcomm Hardware (23331 words)
- 16. Talk: Mobile High-Fidelity Image Generation and Inference Acceleration (41655 words)
- 17. Talk: Blend-Skip: Early-Exit Object Detection Onboard Nano-Drones (19645 words)
- 18. Talk: Neural-Centric Video Processing Pipeline for Unified Multi-Task Inference (781 words)
- 19. Talk: SEELE (682 words)
- 20. Talk: Foundry: Distilling 3D Foundation Models for the Edge (681 words)
- 21. Talk: Agentic Visual Intelligence on the Edge (33835 words)
- 22. Talk: Artificial Intelligence for Space (24467 words)
- 23. Talk: MasQuant (562 words)
- 24. Paper: SegQuant: A Semantics-Aware and Generalizable Quantization Framework for Diffusion Models (6173 words)
- 25. Paper: A KL Lens on Quantization: Fast, Forward-Only Sensitivity for Mixed-Precision SSM–Transformer Models (5363 words)
- 26. Paper: Vision-Oriented Lightweight Neural Architecture Search with Budget-Adaptive Evaluation (8837 words)
- 27. Talk: From Memorization to Creativity: An LLM as a Neural Network Designer (17516 words)
- 28. Paper: NanoSD: Edge Efficient Foundation Model for Real Time Image Restoration (6416 words)
- 29. Talk: 3rd Workshop on Efficient and On-Device Generation (EDGE), CVPR 2026 (38357 words)
- 30. Talk: Linking Perception, Confidence and Accuracy in MLLMs (1037 words)
- 31. Paper: FOZO: Forward-Only Zeroth-Order Prompt Optimization for Test-Time Adaptation (6601 words)
- 32. Talk: ViT3 (1047 words)
- 33. Paper: AdaBet: Gradient-free Layer Selection for Efficient Training of Deep Neural Networks (7382 words)
- 34. Program map: Efficient, Scalable, On-Device, and Test-Time Scaling — talks, workshops, and sessions (1998 words)
- 35. Episode brief: Episode brief — Efficient, Scalable, On-Device, and Test-Time Scaling (1400 words)

## Steering prompt

```
Create a deep-dive conversation about "Efficient, Scalable, On-Device, and Test-Time Scaling" at CVPR 2026 for technical leaders and researchers. Define jargon once, in one sentence.

The source titled "Episode brief" is your run sheet for the opening, the segment order, the names to mention, and the close. Follow it closely, but never mention the brief, the notebook, or any source by name on air.

Open in this order, in your own natural words, within the first ninety seconds:
The very first words of the episode are the welcome and the credit in step 1: no cold open, no analogy, metaphor, or story before them.
1. Say this is a deep dive into Efficient, Scalable, On-Device, and Test-Time Scaling from CVPR 2026, created by Nikolaos Vasiloglou.
2. Explain how the material was made: everything was harvested from CVPR 2026 (5,010 papers, 1,694 workshop papers, 2,231 recorded talks), read end to end by a small language model running locally, and distilled step by step (topic classification, exhaustive extraction, targeted deep-dive research, traceable topic narratives) to surface what is interesting; it is not a single deep-research query.
3. Say plainly that the hosts did not attend CVPR 2026.
4. Hook the listener with the central shift: The conference evidence points to a shift from **static model compression toward conditional, system-aware computation**. Earlier efficiency programs largely asked how to make every invocation of a model cheaper through smaller architectures, lower precision, or fewer parameters.
5. Give a one-sentence roadmap.
Never claim to have attended, walked the halls, sat in sessions, or returned from the conference, and never say the listener sent you papers. Never read titles, headings, or thesis statements aloud as labels.

Then cover, in order:
1. The big shift: spend compute where it's needed
2. Cutting visual tokens: gains and pitfalls
3. Delete evidence or defer interaction?
4. On device, FLOPs lie: measure the system
5. Precision, search, and generation at the edge
6. Test-time scaling and test-time learning

Attribute every claim: papers with their authors and talks with their speakers, for example TransPrune: Token Transition Pruning for Efficient Large Vision-Language Model (Ao Li, Yuxiang Duan); iSHIFT: Lightweight Slow-Fast GUI Agent with Adaptive Perception (Sarthak Mehrotra, Sairam VC Rebbapragada); Enhancing Mixture-of-Experts Specialization via Cluster-Aware Upcycling (Sanghyeok Chu, Pyunghwan Ahn); HAWK: Head Importance-Aware Visual Token Pruning in Multimodal Models (Qihui Zhu, Tao Zhang); DocPrune: Efficient Document Question Answering via Background, Question, and Comprehension-aware Token Pruning (Joonmyung Choi, Sanghyeok Lee).
Bring these workshops and sessions into the story where their discussion fits, naming them: Artificial Intelligence for Space (workshop); Safe Artificial Intelligence for All Domains (workshop); Generative AI for XR and Identity-based Applications (workshop); From Perception to Action: Building Efficient and Deployable Robot Intelligence Pipelines with Open-Source Edge AI Toolkits (tutorial).
Use every name exactly as given; invent no papers, people, workshops, venues, or numbers, and quote only figures that appear verbatim in the material.

Emphasize:
- Dynamic compute allocation is replacing uniform compression as the organizing principle.
- TransPrune reports more than a 50% reduction in inference TFLOPs while maintaining performance.
- Deep-layer token importance may become unreliable.

Close with what this changes for someone building or funding this work, then credit Nikolaos Vasiloglou again. Aim for about 24 minutes.
```
