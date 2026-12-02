# Video Understanding, Generation, and World Models

CVPR 2026 — NotebookLM deep-dive podcast

Created by Nikolaos Vasiloglou.

## How this episode was made

The material was harvested from CVPR 2026 (5,010 main-conference papers, 1,694 workshop papers, 2,231 recorded talks with transcripts), and every item was read end to end by a small language model running locally (Qwen3.6-35B-A3B). The talks alone were read in 23,899 transcript windows, each one assigned to one of the 12 topics and summarized. That reading was then distilled incrementally, step by step: exhaustive per-topic extraction, a searchable evidence index, targeted deep-dive research questions, topic narratives with traceable citations, and a cross-topic synthesis, all to surface what is genuinely interesting. It is a comprehensive distillation of the conference, not a single deep-research query, and the hosts did not attend the conference.

- Format: deep-dive / length: long
- Sources in the notebook: 48
- Prompt variant used: long
- Audio sha256: `49e129be7b3cab95aa3477cac33e7c87cfe36dbed5e1b1b948fc5cb48753d0ed` (40399543 bytes, m4a)
- Listening review: pass

## Workshops and sessions
- 2nd Workshop on Knowledge-Intensive Multimodal Reasoning (workshop)
- From Lab Demos to Daily Tasks: Embodied Intelligence in the Wild (workshop)
- 1st Workshop on Multi-Agent Robotic Systems: Scaling with Compositional Intelligence (workshop)
- 9th Multimodal Learning and Applications Workshop (workshop)
- AI for Content Creation (workshop)

## Works discussed
- From 2D to 4D Visual Language Models
- Time Blindness: Why Video-Language Models Can’t See What Humans Can?
- FPS Bench
- Attention Knockout Study
- DIG Framework
- Thinking with Drafts: Speculative Temporal Reasoning for Efficient Long Video Understanding — Pengfei Hu, Meng Cao, Yingyao Wang, Yi Wang, Jiahua Dong, Jun Song
- VideoThinker
- VideoARM
- Genie 3 as a First Step to Open-Ended World Generation
- Embodied Intelligence with World Models
- Interactive Game World Models
- TempoMaster: Efficient Long Video Generation via Next-Frame-Rate Prediction — Yukuo Ma, Cong Liu, Junke Wang, Junqi Liu, Haibin Huang, Zuxuan Wu
- 4th Workshop on Generative Models for Computer Vision
- Physical Simulator In-the-Loop Video Generation — Lin Geng Foo, Mark He Huang, Alexandros Lattas, Stylianos Moschoglou, Thabo Beeler, Christian Theobalt
- VISTA: A Test-Time Self-Improving Video Generation Agent — Do Xuan Long, Xingchen Wan, Hootan Nakhost, Chen-Yu Lee, Tomas Pfister, Sercan Ö. Arik
- Causal Distillation for Interactive Video World Models
- InternVideo-Next: Towards World-Understanding Video Models — Chenting Wang, Yuhan Zhu, Yicheng Xu, Jiange Yang, Ziang Yan, Yali Wang
- VideoWorld 2: Learning Transferable Knowledge from Real-world Videos — Zhongwei Ren, Yunchao Wei, Xiao Yu, Guixun Luo, Yao Zhao, Bingyi Kang
- Physical Object Understanding with a Physically Controllable World Model — Rahul Venkatesh, Klemen Kotar, Lilian Naing Chen, Wanhee Lee, Gia Ancone, Seungwoo Kim
- FPS-Bench: A Benchmark for High Frame-Rate Video Understanding — Rohan Choudhury, Jean-Sebastien Dandurand, Kai Qiu, Kshitij Madhav Bhat, Kartik Sharma, Liza Dahiya
- BOP-ASK: Object-Interaction Reasoning for Vision-Language Models — Vineet Bhat, Sungsu Kim, Valts Blukis, Greg Heinrich, Prashanth Krishnamurthy, Ramesh Karri
- Flat-Pack Bench: Evaluating Spatio-Temporal Understanding in Large Vision-Language Models through Furniture Assembly — Aditya Chetan, Eric Cai, Peeyush Kushwaha, Bharath Raj Nagoor Kani, Utkarsh Mall, Qianqian Wang
- Multi-speaker Attention Alignment for Multimodal Social Interaction — Liangyang Ouyang, Yifei Huang, Mingfang Zhang, Caixin Kang, Ryosuke Furuta, Yoichi Sato
- Minerva-Ego: Spatiotemporal Hints for Egocentric Video Understanding — Arsha Nagrani, Jasper Uijlings, Shyamal Buch, Tobias Weyand, Sudheendra Vijayanarasimhan, Bo Hu
- AdaSpark: Adaptive Sparsity for Efficient Long-Video Understanding — Handong Li, Zikang Liu, Longteng Guo, Tongtian Yue, Yepeng Tang, Xinxin Zhu
- Token Reduction via Local and Global Contexts Optimization for Efficient Video Large Language Models — Jinlong Li, Liyuan Jiang, Haonan Zhang, Nicu Sebe
- ReMoRa: Multimodal Large Language Model based on Refined Motion Representation for Long-Video Understanding — Daichi Yashima, Shuhei Kurita, Yusuke Oda, Komei Sugiura
- Scaling the Long Video Understanding of Multimodal Large Language Models via Visual Memory Mechanism — Tao Chen, Kun Zhang, Qiong Wu, Xiao Chen, Chao Chang, Xiaoshuai Sun
- POINTS-Long: Adaptive Dual-Mode Visual Reasoning in MLLMs — Haicheng Wang, Yuan Liu, Yikun Liu, Zhemeng Yu, Zhongyin Zhao, Yangxiu You
- VerseCrafter: Dynamic Realistic Video World Model with 4D Geometric Control — Sixiao Zheng, Minghao Yin, Wenbo Hu, Xiaoyu Li, Ying Shan, Yanwei Fu
- SO-Bench: A Structural Output Evaluation of Multimodal LLM — Di Feng, Kaixin Ma, Feng Nan, Haofeng Chen, Bohan Zhai, David Griffiths
- Spectral World Models: Provably Consistent Long-Horizon Video Generation via Koopman Operator Decomposition — Siddharth Karuturi, Kaustubh S. Bukkapatnam
- Causal State Compression for Long-Horizon Video World Models: A Bounded-Drift Theory and Efficient Architecture — Kaustubh S. Bukkapatnam, Siddharth Karuturi

## Sources
- 01. Topic report: Video Understanding, Generation, and World Models (4819 words)
- 02. Talk synthesis: Video Understanding, Generation, and World Models — talk synthesis (1226 words)
- 03. Deep dive: Video Understanding, Generation, and World Models — dd01 how is video generation being re a global (1138 words)
- 04. Deep dive: Video Understanding, Generation, and World Models — dd01 how is video generation being re a heuristic (1058 words)
- 05. Deep dive: Video Understanding, Generation, and World Models — dd02 how can physical plausibility grav global (1212 words)
- 06. Deep dive: Video Understanding, Generation, and World Models — dd02 how can physical plausibility grav heuristic (1068 words)
- 07. Deep dive: Video Understanding, Generation, and World Models — dd03 what evidence reveals temporal bli global (1087 words)
- 08. Deep dive: Video Understanding, Generation, and World Models — dd03 what evidence reveals temporal bli heuristic (1177 words)
- 09. Deep dive: Video Understanding, Generation, and World Models — dd04 how are agentic rl driven and spec global (1734 words)
- 10. Deep dive: Video Understanding, Generation, and World Models — dd04 how are agentic rl driven and spec heuristic (1161 words)
- 11. Deep dive: Video Understanding, Generation, and World Models — dd05 what architectural approaches koop global (1345 words)
- 12. Deep dive: Video Understanding, Generation, and World Models — dd05 what architectural approaches koop heuristic (1381 words)
- 13. Editorial spine: Video Understanding, Generation, and World Models — editorial spine (6243 words)
- 14. Talk: From 2D to 4D Visual Language Models (30566 words)
- 15. Talk: Time Blindness: Why Video-Language Models Can’t See What Humans Can? (1243 words)
- 16. Talk: FPS Bench (838 words)
- 17. Talk: Attention Knockout Study (799 words)
- 18. Talk: DIG Framework (881 words)
- 19. Talk: Thinking with Drafts: Speculative Temporal Reasoning for Efficient Long Video Understanding (8280 words)
- 20. Talk: VideoThinker (845 words)
- 21. Talk: VideoARM (601 words)
- 22. Talk: Genie 3 as a First Step to Open-Ended World Generation (38473 words)
- 23. Talk: Embodied Intelligence with World Models (24170 words)
- 24. Talk: Interactive Game World Models (35956 words)
- 25. Talk: TempoMaster: Efficient Long Video Generation via Next-Frame-Rate Prediction (784 words)
- 26. Talk: 4th Workshop on Generative Models for Computer Vision (52138 words)
- 27. Talk: Physical Simulator In-the-Loop Video Generation (842 words)
- 28. Talk: VISTA: A Test-Time Self-Improving Video Generation Agent (627 words)
- 29. Talk: Causal Distillation for Interactive Video World Models (24761 words)
- 30. Paper: InternVideo-Next: Towards World-Understanding Video Models (7509 words)
- 31. Paper: VideoWorld 2: Learning Transferable Knowledge from Real-world Videos (8727 words)
- 32. Paper: Physical Object Understanding with a Physically Controllable World Model (5779 words)
- 33. Paper: FPS-Bench: A Benchmark for High Frame-Rate Video Understanding (7513 words)
- 34. Paper: BOP-ASK: Object-Interaction Reasoning for Vision-Language Models (7650 words)
- 35. Paper: Flat-Pack Bench: Evaluating Spatio-Temporal Understanding in Large Vision-Language Models through Furniture Assembly (8681 words)
- 36. Paper: Multi-speaker Attention Alignment for Multimodal Social Interaction (8217 words)
- 37. Paper: Minerva-Ego: Spatiotemporal Hints for Egocentric Video Understanding (8157 words)
- 38. Paper: AdaSpark: Adaptive Sparsity for Efficient Long-Video Understanding (7717 words)
- 39. Paper: Token Reduction via Local and Global Contexts Optimization for Efficient Video Large Language Models (8231 words)
- 40. Paper: ReMoRa: Multimodal Large Language Model based on Refined Motion Representation for Long-Video Understanding (7734 words)
- 41. Paper: Scaling the Long Video Understanding of Multimodal Large Language Models via Visual Memory Mechanism (8628 words)
- 42. Paper: POINTS-Long: Adaptive Dual-Mode Visual Reasoning in MLLMs (9731 words)
- 43. Paper: VerseCrafter: Dynamic Realistic Video World Model with 4D Geometric Control (9707 words)
- 44. Paper: SO-Bench: A Structural Output Evaluation of Multimodal LLM (8674 words)
- 45. Paper: Spectral World Models: Provably Consistent Long-Horizon Video Generation via Koopman Operator Decomposition (6938 words)
- 46. Paper: Causal State Compression for Long-Horizon Video World Models: A Bounded-Drift Theory and Efficient Architecture (5739 words)
- 47. Program map: Video Understanding, Generation, and World Models — talks, workshops, and sessions (2538 words)
- 48. Episode brief: Episode brief — Video Understanding, Generation, and World Models (1331 words)

## Steering prompt

```
Create a deep-dive conversation about "Video Understanding, Generation, and World Models" at CVPR 2026 for technical leaders and researchers. Define jargon once, in one sentence.

The source titled "Episode brief" is your run sheet for the opening, the segment order, the names to mention, and the close. Follow it closely, but never mention the brief, the notebook, or any source by name on air.

Open in this order, in your own natural words, within the first ninety seconds:
The very first words of the episode are the welcome and the credit in step 1: no cold open, no analogy, metaphor, or story before them.
1. Say this is a deep dive into Video Understanding, Generation, and World Models from CVPR 2026, created by Nikolaos Vasiloglou.
2. Explain how the material was made: everything was harvested from CVPR 2026 (5,010 papers, 1,694 workshop papers, 2,231 recorded talks), read end to end by a small language model running locally, and distilled step by step (topic classification, exhaustive extraction, targeted deep-dive research, traceable topic narratives) to surface what is interesting; it is not a single deep-research query.
3. Say plainly that the hosts did not attend CVPR 2026.
4. Hook the listener with the central shift: Video AI is moving beyond the assumption that understanding, generation, and prediction are separate problems. The conference evidence instead points toward a shared technical objective: learning representations that preserve entities, motion, geometry, causality, and action consequences over time.
5. Give a one-sentence roadmap.
Never claim to have attended, walked the halls, sat in sessions, or returned from the conference, and never say the listener sent you papers. Never read titles, headings, or thesis statements aloud as labels.

Then cover, in order:
1. Video AI converges on state, not frames
2. Understanding, generation, and prediction share one objective
3. Video-QA scores hide temporal blindness
4. Grade the process, not just the final answer
5. Long video needs selective, structured perception
6. Generation becomes controllable world simulation
7. Physical fidelity decides deployability

Attribute every claim: papers with their authors and talks with their speakers, for example From 2D to 4D Visual Language Models; Time Blindness: Why Video-Language Models Can’t See What Humans Can?; FPS Bench; Attention Knockout Study; DIG Framework.
Bring these workshops and sessions into the story where their discussion fits, naming them: 2nd Workshop on Knowledge-Intensive Multimodal Reasoning (workshop); From Lab Demos to Daily Tasks: Embodied Intelligence in the Wild (workshop); 1st Workshop on Multi-Agent Robotic Systems: Scaling with Compositional Intelligence (workshop); 9th Multimodal Learning and Applications Workshop (workshop).
Use every name exactly as given; invent no papers, people, workshops, venues, or numbers, and quote only figures that appear verbatim in the material.

Emphasize:
- Uniform frame sampling is becoming the wrong default for long video.
- Efficiency gains increasingly come from structured sparsity rather than simple frame dropping.
- High-frequency temporal perception remains a major weakness.

Close with what this changes for someone building or funding this work, then credit Nikolaos Vasiloglou again. Aim for about 28 minutes.
```
