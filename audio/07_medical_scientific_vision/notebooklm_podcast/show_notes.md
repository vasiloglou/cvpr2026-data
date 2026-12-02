# Medical, Biomedical, and Scientific Vision

CVPR 2026 — NotebookLM deep-dive podcast

Created by Nikolaos Vasiloglou.

## How this episode was made

The material was harvested from CVPR 2026 (5,010 main-conference papers, 1,694 workshop papers, 2,231 recorded talks with transcripts), and every item was read end to end by a small language model running locally (Qwen3.6-35B-A3B). The talks alone were read in 23,899 transcript windows, each one assigned to one of the 12 topics and summarized. That reading was then distilled incrementally, step by step: exhaustive per-topic extraction, a searchable evidence index, targeted deep-dive research questions, topic narratives with traceable citations, and a cross-topic synthesis, all to surface what is genuinely interesting. It is a comprehensive distillation of the conference, not a single deep-research query, and the hosts did not attend the conference.

- Format: deep-dive / length: long
- Sources in the notebook: 47
- Prompt variant used: long
- Audio sha256: `bc6076739c97f7f3e1a23071ade77ae67c11f570435b623a75c5c7ef9a7891bc` (98956355 bytes, m4a)
- Listening review: pass

## Workshops and sessions
- Multimodal Foundation Models for Biomedicine: Challenges and Opportunities (workshop)
- CV4Science: Using Computer Vision for the Sciences (workshop)
- The 7th International Workshop and CVML Challenge on Agriculture-Vision: Challenges & Opportunities for Computer Vision in Agriculture (workshop)

## Works discussed
- Medic: Towards Medical Vision Language Models Clinical Intelligence — Bob
- CURE: Curriculum Guided Multitask Training for Reliable Anatomic Grounded Report Generation — Curriculum Guided Multitask Training, Reliable Anatomic Grounded Report
- Hyperbolic Relational Prompts for Intersectional Fairness in Medical VLMs — Jiayu Qian, Zongxian Yang, Guanxing Chen, Pengwei Hu, KC Tan, Yan Wang
- workshop
- Revisiting the Necessity of Lengthy Chain-of-Thought in Vision-centric Reasoning Generalization — Yifan Du, Kun Zhou, Yingqian Min, Yue Ling, Wayne Xin Zhao, Youbin Wu
- DARC: Dual Adjustment Reasoning with Counterfactuals for Trustworthy Chest X-ray Classification — Zhifang Liao, Junhao Li, HaoKang Ding, Yucheng Song
- BiomedCCPL: Causal Conditional Prompt Learning for Biomedical Vision-Language Models — Xueliang Cui, Juncai Zhang, Jiacheng Hou, Dan Lu, Hao Zhang, Ruxin Wang
- RNED: Rotary Number Encoding and Decoding for Medical VLMs — Fengbei Liu, Sunwoo Kwak, Nusrat Nizam, Ilan Richter, Ashley Beecy, Jayant Raikhelkar
- OctoMed: Data Recipes for State-of-the-Art Multimodal Medical Reasoning — Timothy Ossowski, Sheng Zhang, Qianchu Liu, Guanghui Qin, Reuben Tan, Tristan Naumann
- Forging a Dynamic Memory: Retrieval-Guided Continual Learning for Generalist Medical Foundation Models — Zizhi Chen, Yizhen Gao, Minghao Han, Yizhou Liu, Zhaoyu Chen, Dingkang Yang
- Scaling Agentic Reinforcement Learning for Tool-Integrated Reasoning in VLMs — Meng Lu, Ran Xu, Yi Fang, Wenxuan Zhang, Yue Yu, Gaurav Srivastava
- Decoupling Vision and Language: Codebook Anchored Visual Adaptation — Jason Wu, Tianchen Zhao, Chang Liu, Jiarui Cai, Zheng Zhang, Zhuowei Li
- Mind the Way You Select Negative Texts: Pursuing the Distance Consistency in OOD Detection with VLMs — Zhikang Xu, Qianqian Xu, Zitai Wang, Cong Hua, Sicong Li, Zhiyong Yang
- CC-VQA: Conflict- and Correlation-Aware Method for Mitigating Knowledge Conflict in Knowledge-Based Visual Question Answering — Yuyang Hong, Jiaqi Gu, Yujing Lou, Lubin Fan, Qi Yang, Ying Wang
- LLaDA-MedV: Exploring Large Language Diffusion Models for Biomedical Image Understanding — Xuanzhao Dong, Wenhui Zhu, Xiwen Chen, Zhipeng Wang, Peijie Qiu, Shao Tang
- Divide, Conquer, and Aggregate: Asymmetric Experts for Class-Imbalanced Semi-Supervised Medical Image Segmentation — Yajun Liu
- Simple-ViLMedSAM: Simple Text Prompts Meet Vision-Language Models for Medical Image Segmentation — Chengcan Qian, Dong Nie, Geng Chen, Daoqiang Zhang, Xuyun Wen
- Tell2Adapt: A Unified Framework for Source Free Unsupervised Domain Adaptation via Vision Foundation Model — Yulong Shi, Shijie Li, Ziyi Li, Lin Qi
- SurgCoT: Advancing Spatiotemporal Reasoning in Surgical Videos through a Chain-of-Thought Benchmark — Gui Wang, YongSong Zhou, Kaijun Deng, Wooi Ping Cheah, Rong Qu, Jianfeng Ren
- A Surgical Data Science Challenge for Detecting Retained Objects — Professor Lena
- MedGRPO: Multi-Task Reinforcement Learning for Heterogeneous Medical Video Understanding — Yuhao Su, Anwesa Choudhuri, Zhongpai Gao, Benjamin Planche, Van Nguyen Nguyen, Meng Zheng
- Attend Before Attention: Efficient and Scalable Video Understanding via Autoregressive Gazing — Baifeng Shi, Stephanie Fu, Long Lian, Hanrong Ye, David Eigen, Aaron Reite
- VGent: Visual Grounding via Modular Design for Disentangling Reasoning and Prediction — Weitai Kang, Jason Kuen, Mengwei Ren, Zijun Wei, Yan Yan, Kangning Liu
- MLLM-HWSI: A Multimodal Large Language Model for Hierarchical Whole Slide Image Understanding — Basit Alawode, Arif Mahmood, Muaz Khalifa Al Radi, Shahad Albastaki, Asim Khan, Muhammad Bilal
- Act Like a Pathologist: Tissue-Aware Whole Slide Image Reasoning — Wentao Huang, Weimin Lyu, Peiliang Lou, Qingqiao Hu, Xiaoling Hu, Shahira Abousamra
- Multimodal Foundation Models for Biomedicine: Challenges and Opportunities — Maria Brick
- CV4Science: Using Computer Vision for the Sciences — Serena Young Levy
- TRIDENT: A Trimodal Cascade Generative Framework for Drug and RNA-Conditioned Cellular Morphology Synthesis — Rui Peng, Ziru Liu, Lingyuan Ye, Yuxing Lu, Boxin Shi, Jinzhuo Wang
- MicroFM: Physics-guided Flow Matching for Isotropic Microscopy Reconstruction — Xingzu Zhan, Runmin Jiang, Vatsal Gupta, Tanush Swaminathan, Yanwen Wang, Genpei Zhang
- FluoCLIP: Stain-Aware Focus Quality Assessment in Fluorescence Microscopy — Hyejin Park, Jiwon Yoon, Sumin Park, Suree Kim, Sinae Jang, Eunsoo Lee
- Programmable Biology: Generative AI for Molecular Design — Simon Cole
- 2nd Workshop on Knowledge-Intensive Multimodal Reasoning

## Sources
- 01. Topic report: Medical, Biomedical, and Scientific Vision (4381 words)
- 02. Talk synthesis: Medical, Biomedical, and Scientific Vision — talk synthesis (1221 words)
- 03. Deep dive: Medical, Biomedical, and Scientific Vision — dd01 how are medical vlms being global (1186 words)
- 04. Deep dive: Medical, Biomedical, and Scientific Vision — dd01 how are medical vlms being heuristic (1573 words)
- 05. Deep dive: Medical, Biomedical, and Scientific Vision — dd02 how is causal inference and global (1120 words)
- 06. Deep dive: Medical, Biomedical, and Scientific Vision — dd02 how is causal inference and heuristic (1063 words)
- 07. Deep dive: Medical, Biomedical, and Scientific Vision — dd03 how is computational pathol global (1352 words)
- 08. Deep dive: Medical, Biomedical, and Scientific Vision — dd03 how is computational pathol heuristic (1465 words)
- 09. Deep dive: Medical, Biomedical, and Scientific Vision — dd04 what are the failure modes global (983 words)
- 10. Deep dive: Medical, Biomedical, and Scientific Vision — dd04 what are the failure modes heuristic (1227 words)
- 11. Deep dive: Medical, Biomedical, and Scientific Vision — dd05 how is cv4science using phy global (1348 words)
- 12. Deep dive: Medical, Biomedical, and Scientific Vision — dd05 how is cv4science using phy heuristic (1330 words)
- 13. Editorial spine: Medical, Biomedical, and Scientific Vision — editorial spine (6196 words)
- 14. Talk: Medic: Towards Medical Vision Language Models Clinical Intelligence (19510 words)
- 15. Talk: CURE: Curriculum Guided Multitask Training for Reliable Anatomic Grounded Report Generation (9346 words)
- 16. Paper: Hyperbolic Relational Prompts for Intersectional Fairness in Medical VLMs (6717 words)
- 17. Paper: workshop (7135 words)
- 18. Paper: Revisiting the Necessity of Lengthy Chain-of-Thought in Vision-centric Reasoning Generalization (7824 words)
- 19. Talk: DARC: Dual Adjustment Reasoning with Counterfactuals for Trustworthy Chest X-ray Classification (895 words)
- 20. Paper: BiomedCCPL: Causal Conditional Prompt Learning for Biomedical Vision-Language Models (6803 words)
- 21. Paper: RNED: Rotary Number Encoding and Decoding for Medical VLMs (7398 words)
- 22. Paper: OctoMed: Data Recipes for State-of-the-Art Multimodal Medical Reasoning (7451 words)
- 23. Paper: Forging a Dynamic Memory: Retrieval-Guided Continual Learning for Generalist Medical Foundation Models (9455 words)
- 24. Paper: Scaling Agentic Reinforcement Learning for Tool-Integrated Reasoning in VLMs (9575 words)
- 25. Paper: Decoupling Vision and Language: Codebook Anchored Visual Adaptation (8444 words)
- 26. Paper: Mind the Way You Select Negative Texts: Pursuing the Distance Consistency in OOD Detection with VLMs (7722 words)
- 27. Paper: CC-VQA: Conflict- and Correlation-Aware Method for Mitigating Knowledge Conflict in Knowledge-Based Visual Question Answering (6484 words)
- 28. Paper: LLaDA-MedV: Exploring Large Language Diffusion Models for Biomedical Image Understanding (8419 words)
- 29. Paper: Divide, Conquer, and Aggregate: Asymmetric Experts for Class-Imbalanced Semi-Supervised Medical Image Segmentation (7796 words)
- 30. Paper: Simple-ViLMedSAM: Simple Text Prompts Meet Vision-Language Models for Medical Image Segmentation (7508 words)
- 31. Paper: Tell2Adapt: A Unified Framework for Source Free Unsupervised Domain Adaptation via Vision Foundation Model (6997 words)
- 32. Paper: SurgCoT: Advancing Spatiotemporal Reasoning in Surgical Videos through a Chain-of-Thought Benchmark (6453 words)
- 33. Talk: A Surgical Data Science Challenge for Detecting Retained Objects (31047 words)
- 34. Paper: MedGRPO: Multi-Task Reinforcement Learning for Heterogeneous Medical Video Understanding (8083 words)
- 35. Paper: Attend Before Attention: Efficient and Scalable Video Understanding via Autoregressive Gazing (9905 words)
- 36. Paper: VGent: Visual Grounding via Modular Design for Disentangling Reasoning and Prediction (7341 words)
- 37. Talk: MLLM-HWSI: A Multimodal Large Language Model for Hierarchical Whole Slide Image Understanding (775 words)
- 38. Paper: Act Like a Pathologist: Tissue-Aware Whole Slide Image Reasoning (7030 words)
- 39. Talk: Multimodal Foundation Models for Biomedicine: Challenges and Opportunities (18413 words)
- 40. Talk: CV4Science: Using Computer Vision for the Sciences (25708 words)
- 41. Talk: TRIDENT: A Trimodal Cascade Generative Framework for Drug and RNA-Conditioned Cellular Morphology Synthesis (554 words)
- 42. Talk: MicroFM: Physics-guided Flow Matching for Isotropic Microscopy Reconstruction (804 words)
- 43. Talk: FluoCLIP: Stain-Aware Focus Quality Assessment in Fluorescence Microscopy (686 words)
- 44. Talk: Programmable Biology: Generative AI for Molecular Design (11942 words)
- 45. Talk: 2nd Workshop on Knowledge-Intensive Multimodal Reasoning (16135 words)
- 46. Program map: Medical, Biomedical, and Scientific Vision — talks, workshops, and sessions (2007 words)
- 47. Episode brief: Episode brief — Medical, Biomedical, and Scientific Vision (1451 words)

## Steering prompt

```
Create a deep-dive conversation about "Medical, Biomedical, and Scientific Vision" at CVPR 2026 for technical leaders and researchers. Define jargon once, in one sentence.

The source titled "Episode brief" is your run sheet for the opening, the segment order, the names to mention, and the close. Follow it closely, but never mention the brief, the notebook, or any source by name on air.

Open in this order, in your own natural words, within the first ninety seconds:
The very first words of the episode are the welcome and the credit in step 1: no cold open, no analogy, metaphor, or story before them.
1. Say this is a deep dive into Medical, Biomedical, and Scientific Vision from CVPR 2026, created by Nikolaos Vasiloglou.
2. Explain how the material was made: everything was harvested from CVPR 2026 (5,010 papers, 1,694 workshop papers, 2,231 recorded talks), read end to end by a small language model running locally, and distilled step by step (topic classification, exhaustive extraction, targeted deep-dive research, traceable topic narratives) to surface what is interesting; it is not a single deep-research query.
3. Say plainly that the hosts did not attend CVPR 2026.
4. Hook the listener with the central shift: Medical and scientific vision at CVPR 2026 is undergoing a consequential shift from accuracy-centric model development toward safety-, grounding-, and workflow-centric evaluation.
5. Give a one-sentence roadmap.
Never claim to have attended, walked the halls, sat in sessions, or returned from the conference, and never say the listener sent you papers. Never read titles, headings, or thesis statements aloud as labels.

Then cover, in order:
1. Why medical vision is a safety problem
2. Reasoning that is causal, not just fluent
3. Building generalist medical VLM systems
4. Segmenting anatomy with experts and prompts
5. Surgical video and gigapixel pathology
6. Vision as an experimental instrument

Attribute every claim: papers with their authors and talks with their speakers, for example Medic: Towards Medical Vision Language Models Clinical Intelligence (Bob); CURE: Curriculum Guided Multitask Training for Reliable Anatomic Grounded Report Generation (Curriculum Guided Multitask Training, Reliable Anatomic Grounded Report); Hyperbolic Relational Prompts for Intersectional Fairness in Medical VLMs (Jiayu Qian, Zongxian Yang); workshop; Revisiting the Necessity of Lengthy Chain-of-Thought in Vision-centric Reasoning Generalization (Yifan Du, Kun Zhou).
Bring these workshops and sessions into the story where their discussion fits, naming them: Multimodal Foundation Models for Biomedicine: Challenges and Opportunities (workshop); CV4Science: Using Computer Vision for the Sciences (workshop); The 7th International Workshop and CVML Challenge on Agriculture-Vision: Challenges & Opportunities for Computer Vision in Agriculture (workshop).
Use every name exactly as given; invent no papers, people, workshops, venues, or numbers, and quote only figures that appear verbatim in the material.

Emphasize:
- Current medical VLMs remain below a credible deployment threshold.
- Explicit causal reasoning produces one of the strongest reported reliability gains.
- Clinical grounding is becoming a multi-task problem.

Close with what this changes for someone building or funding this work, then credit Nikolaos Vasiloglou again. Aim for about 24 minutes.
```
