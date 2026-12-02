# Trust, Safety, Security, Provenance, and Adversarial Robustness

CVPR 2026 — NotebookLM deep-dive podcast

Created by Nikolaos Vasiloglou.

## How this episode was made

The material was harvested from CVPR 2026 (5,010 main-conference papers, 1,694 workshop papers, 2,231 recorded talks with transcripts), and every item was read end to end by a small language model running locally (Qwen3.6-35B-A3B). The talks alone were read in 23,899 transcript windows, each one assigned to one of the 12 topics and summarized. That reading was then distilled incrementally, step by step: exhaustive per-topic extraction, a searchable evidence index, targeted deep-dive research questions, topic narratives with traceable citations, and a cross-topic synthesis, all to surface what is genuinely interesting. It is a comprehensive distillation of the conference, not a single deep-research query, and the hosts did not attend the conference.

- Format: deep-dive / length: long
- Sources in the notebook: 47
- Prompt variant used: long
- Audio sha256: `52568f1d49dcfbb73a8a04873ecc0796b7ca64cda7631854b5f0ddf58ae829e4` (101828268 bytes, m4a)
- Listening review: pass

## Workshops and sessions
- Synthetic & Adversarial ForEnsics (workshop)
- Generative AI for XR and Identity-based Applications (workshop)
- The 3rd Workshop on New Trends in AI-Generated Media and Security (workshop)
- Foundations and Frontiers of Watermarking: Algorithms, Multimodal Extensions, Benchmarks, and Authenticity Frameworks (tutorial)

## Works discussed
- SALMUBench: A Benchmark for Sensitive Association-Level Multimodal Unlearning — Cai Selvas-Sala, Lei Kang, Lluis Gomez
- pH-Strips for Selective Forgetting: A Blunt but Fast Diagnostic Baseline for Machine Unlearning — Chengyao Qian, Jing Wu, Trung Le, Dinh Phung, Mehrtash Harandi
- Unlearning without Forgetting: Securely Removing Targeted Concepts from Large-Scale Vision-Language Open-Vocabulary Detectors — Zhongze Wu, Xiu Su, Feng Yang, Dan Niu, Shan You, Yueyi Luo
- SineProject: Machine Unlearning for Stable Vision-Language Alignment — Arpit Garg, Hemanth Saratchandran, Simon Lucey
- VL-Eraser: Vacuum Distillation for Machine Unlearning in Vision-Language Models — Yili Wang, Lu Dai, Tairan Huang, Yijie Xu, Hui Xiong
- A provably optimal method for unlearning representations via neural collapse
- Breaking Multimodal LLM Safety via Video-Driven Prompting — Dong Wang, Xiangyu He, Xinqi Lyu, Bin Xiao
- Tear: Temporal Aware Automated Red Teaming for Text-to-Video Models — Jiaming He, Guanyu Hou, Hongwei Li, Zhicong Huang, Kangjie Chen, Yi Yu
- Shedding Light on VLN Robustness: A Black-box Framework for Indoor Lighting-based Adversarial Attack — Chenyang Li, Wenbing Tang, Yihao Huang, Sinong Simon Zhan, Ming Hu, Xiaojun Jia
- Realistic Simulation as a Lens to Discover Computer Vision Vulnerabilities
- Good Can Sometimes be Bad: A Unified Attack against 3D Point Cloud Classifier by a Flexible Isotropic Resampling — Linkun Fan, Jiahao Zhang, Juntao Zhang, Lei Zhang, Fazhi He, Daojun Han
- Unleashing Stealthy Backdoor Pandemic by Infecting a Single Diffusion Model — Mohaiminul Al Nahian, Abeer Matar Almalky, Sabbir Ahmed, Abdullah Al Arafat, Mamshad Nayeem Rizve, Adnan Siraj Rakin
- Red-teaming Retrieval-Augmented Diffusion Models via Poisoning Knowledge Bases — Xinqi Lyu, Yihao Liu, Dong Wang, Bin Xiao
- Principled Steering via Null-space Projection for Jailbreak Defense in Vision-Language Models — Xingyu Zhu, Beier Zhu, Shuo Wang, Junfeng Fang, Kesen Zhao, Hanwang Zhang
- SafeLogo: Turning Your Logos into Jailbreak Shields via Micro-Regional Adversarial Training — Zhiyi Duan, Xiaoyue Zhang, Tianxing Man
- The Geometry of Robustness: Optimizing Loss Landscape Curvature and Feature Manifold Alignment for Robust Finetuning of Vision-Language Models — Shivang Chopra, Shaunak Halbe, Chengyue Huang, Brisa Maneechotesuwan, Zsolt Kira
- A Provable Energy-Guided Test-Time Defense Boosting Adversarial Robustness of Large Vision-Language Models — Mujtaba Hussain Mirza, Antonio D'Orazio, Odelia Melamed, Iacopo Masi
- PureProof: Diffusion-Resistant Black-box Targeted Attack on Large Vision-Language Models — Yiming Cao, Dong Wang, Xinqi Lyu, Bin Xiao
- Lipschitz Optimization for Formal Verification of Homographies — Jean-Guillaume Durand, Panagiotis Kouvaros, Maxime Gariel, Alessio Lomuscio
- Transform to Transfer: Boosting Adversarial Attack Transferability on Vision-Language Pre-training Models — Yang Li, Jia-Li Yin, Luojun Lin, Wei Lin
- RAVEN: Erasing Invisible Watermarks via Novel View Synthesis
- PECCVAI: Overcoming the Brittleness of AI Image Watermarking Under Visual Paraphrasing Attacks — Shreyas Dixit, Ashhar Aziz, Shashwat Bajpai, Vasu Sharma, Aman Chadha, Vinija Jain
- SWIFT: Sliding Window Reconstruction for Few-Shot Training-Free Generated Video Attribution — Chao Wang, Zijin Yang, Yaofei Wang, Yuang Qi, Weiming Zhang, Nenghai Yu
- CSF: Black-box Fingerprinting via Compositional Semantics for Text-to-Image Models — Junhoo Lee, Mijin Koo, Nojun Kwak
- NOWA: Null-space Optical Watermark for Invisible Capture Fingerprinting and Tamper Localization — Edwin Vargas, Jhon Lopez, Henry Arguello, Ashok Veeraraghavan
- Echoes of Ownership: Adversarial-Guided Dual Injection for Copyright Protection in MLLMs — Chengwei Xia, Fan Ma, Ruijie Quan, Yunqiu Xu, Kun Zhan, Yi Yang
- UNI-OOD: Unified Object- and Image-level Out-of-Distribution Detection via Cross-Context Attentive Vision-Language Modeling — Yuchuan Li, Azadeh Motamedi, Hyock Ju Kwon, Chul B Park, Il-Min Kim
- Mind the Way You Select Negative Texts: Pursuing the Distance Consistency in OOD Detection with VLMs — Zhikang Xu, Qianqian Xu, Zitai Wang, Cong Hua, Sicong Li, Zhiyong Yang
- The invisible gorilla effect in out-of-distribution detection — Harry Anthony, Ziyun Liang, Hermione Warr, Konstantinos Kamnitsas
- Pixels Don't Lie (But Your Detector Might): Bootstrapping MLLM-as-a-Judge for Trustworthy Deepfake Detection and Reasoning Supervision — Kartik Kuckreja, Parul Gupta, Muhammad Haris Khan, Abhinav Dhall
- Faithful Concept Traces for Explaining Neural Network Decisions
- AURA: Multi-modal Shared Autonomy for Urban Navigation — Yukai Ma, Honglin He, Selina Song, Wayne Wu, Bolei Zhou

## Sources
- 01. Topic report: Trust, Safety, Security, Provenance, and Adversarial Robustness (5155 words)
- 02. Talk synthesis: Trust, Safety, Security, Provenance, and Adversarial Robustness — talk synthesis (1314 words)
- 03. Deep dive: Trust, Safety, Security, Provenance, and Adversarial Robustness — dd01 are current concept erasure global (1350 words)
- 04. Deep dive: Trust, Safety, Security, Provenance, and Adversarial Robustness — dd01 are current concept erasure heuristic (1106 words)
- 05. Deep dive: Trust, Safety, Security, Provenance, and Adversarial Robustness — dd02 how are multimodal jailbrea global (1651 words)
- 06. Deep dive: Trust, Safety, Security, Provenance, and Adversarial Robustness — dd02 how are multimodal jailbrea heuristic (1414 words)
- 07. Deep dive: Trust, Safety, Security, Provenance, and Adversarial Robustness — dd03 is the field shifting from global (1549 words)
- 08. Deep dive: Trust, Safety, Security, Provenance, and Adversarial Robustness — dd03 is the field shifting from heuristic (1534 words)
- 09. Deep dive: Trust, Safety, Security, Provenance, and Adversarial Robustness — dd04 are inherently interpretabl global (1248 words)
- 10. Deep dive: Trust, Safety, Security, Provenance, and Adversarial Robustness — dd04 are inherently interpretabl heuristic (1448 words)
- 11. Deep dive: Trust, Safety, Security, Provenance, and Adversarial Robustness — dd05 how do human behavioral rea global (1146 words)
- 12. Deep dive: Trust, Safety, Security, Provenance, and Adversarial Robustness — dd05 how do human behavioral rea heuristic (1115 words)
- 13. Editorial spine: Trust, Safety, Security, Provenance, and Adversarial Robustness — editorial spine (6348 words)
- 14. Paper: SALMUBench: A Benchmark for Sensitive Association-Level Multimodal Unlearning (6388 words)
- 15. Paper: pH-Strips for Selective Forgetting: A Blunt but Fast Diagnostic Baseline for Machine Unlearning (7209 words)
- 16. Paper: Unlearning without Forgetting: Securely Removing Targeted Concepts from Large-Scale Vision-Language Open-Vocabulary Detectors (7353 words)
- 17. Paper: SineProject: Machine Unlearning for Stable Vision-Language Alignment (7574 words)
- 18. Paper: VL-Eraser: Vacuum Distillation for Machine Unlearning in Vision-Language Models (6453 words)
- 19. Talk: A provably optimal method for unlearning representations via neural collapse (977 words)
- 20. Talk: Breaking Multimodal LLM Safety via Video-Driven Prompting (1108 words)
- 21. Talk: Tear: Temporal Aware Automated Red Teaming for Text-to-Video Models (8369 words)
- 22. Paper: Shedding Light on VLN Robustness: A Black-box Framework for Indoor Lighting-based Adversarial Attack (6603 words)
- 23. Talk: Realistic Simulation as a Lens to Discover Computer Vision Vulnerabilities (22170 words)
- 24. Talk: Good Can Sometimes be Bad: A Unified Attack against 3D Point Cloud Classifier by a Flexible Isotropic Resampling (567 words)
- 25. Talk: Unleashing Stealthy Backdoor Pandemic by Infecting a Single Diffusion Model (968 words)
- 26. Talk: Red-teaming Retrieval-Augmented Diffusion Models via Poisoning Knowledge Bases (401 words)
- 27. Paper: Principled Steering via Null-space Projection for Jailbreak Defense in Vision-Language Models (7408 words)
- 28. Paper: SafeLogo: Turning Your Logos into Jailbreak Shields via Micro-Regional Adversarial Training (5855 words)
- 29. Paper: The Geometry of Robustness: Optimizing Loss Landscape Curvature and Feature Manifold Alignment for Robust Finetuning of Vision-Language Models (6436 words)
- 30. Paper: A Provable Energy-Guided Test-Time Defense Boosting Adversarial Robustness of Large Vision-Language Models (9678 words)
- 31. Paper: PureProof: Diffusion-Resistant Black-box Targeted Attack on Large Vision-Language Models (6858 words)
- 32. Talk: Lipschitz Optimization for Formal Verification of Homographies (776 words)
- 33. Paper: Transform to Transfer: Boosting Adversarial Attack Transferability on Vision-Language Pre-training Models (6946 words)
- 34. Paper: RAVEN: Erasing Invisible Watermarks via Novel View Synthesis (7363 words)
- 35. Talk: PECCVAI: Overcoming the Brittleness of AI Image Watermarking Under Visual Paraphrasing Attacks (666 words)
- 36. Paper: SWIFT: Sliding Window Reconstruction for Few-Shot Training-Free Generated Video Attribution (7561 words)
- 37. Paper: CSF: Black-box Fingerprinting via Compositional Semantics for Text-to-Image Models (6707 words)
- 38. Talk: NOWA: Null-space Optical Watermark for Invisible Capture Fingerprinting and Tamper Localization (860 words)
- 39. Paper: Echoes of Ownership: Adversarial-Guided Dual Injection for Copyright Protection in MLLMs (6540 words)
- 40. Paper: UNI-OOD: Unified Object- and Image-level Out-of-Distribution Detection via Cross-Context Attentive Vision-Language Modeling (8383 words)
- 41. Paper: Mind the Way You Select Negative Texts: Pursuing the Distance Consistency in OOD Detection with VLMs (7722 words)
- 42. Talk: The invisible gorilla effect in out-of-distribution detection (5732 words)
- 43. Paper: Pixels Don't Lie (But Your Detector Might): Bootstrapping MLLM-as-a-Judge for Trustworthy Deepfake Detection and Reasoning Supervision (7337 words)
- 44. Talk: Faithful Concept Traces for Explaining Neural Network Decisions (32044 words)
- 45. Paper: AURA: Multi-modal Shared Autonomy for Urban Navigation (8018 words)
- 46. Program map: Trust, Safety, Security, Provenance, and Adversarial Robustness — talks, workshops, and sessions (2173 words)
- 47. Episode brief: Episode brief — Trust, Safety, Security, Provenance, and Adversarial Robustness (1362 words)

## Steering prompt

```
Create a deep-dive conversation about "Trust, Safety, Security, Provenance, and Adversarial Robustness" at CVPR 2026 for technical leaders and researchers. Define jargon once, in one sentence.

The source titled "Episode brief" is your run sheet for the opening, the segment order, the names to mention, and the close. Follow it closely, but never mention the brief, the notebook, or any source by name on air.

Open in this order, in your own natural words, within the first ninety seconds:
The very first words of the episode are the welcome and the credit in step 1: no cold open, no analogy, metaphor, or story before them.
1. Say this is a deep dive into Trust, Safety, Security, Provenance, and Adversarial Robustness from CVPR 2026, created by Nikolaos Vasiloglou.
2. Explain how the material was made: everything was harvested from CVPR 2026 (5,010 papers, 1,694 workshop papers, 2,231 recorded talks), read end to end by a small language model running locally, and distilled step by step (topic classification, exhaustive extraction, targeted deep-dive research, traceable topic narratives) to surface what is interesting; it is not a single deep-research query.
3. Say plainly that the hosts did not attend CVPR 2026.
4. Hook the listener with the central shift: The conference evidence points to a change in what “trustworthy vision” means. The field is moving beyond isolated detectors and static safety filters toward layered assurance spanning training data, representations, inference-time behavior, generated media, and human oversight.
5. Give a one-sentence roadmap.
Never claim to have attended, walked the halls, sat in sessions, or returned from the conference, and never say the listener sent you papers. Never read titles, headings, or thesis statements aloud as labels.

Then cover, in order:
1. Frame the thesis
2. Unlearning: Erasure Is Harder Than Deletion
3. Attacks Beyond the Single Tampered Image
4. Defenses Move Into the Model's Geometry
5. Provenance: Watermarks, Attribution, and the Redundant Stack
6. Detecting the Unknown: OOD and Grounded Forensics
7. Closing: Human Oversight and System-Level Trust

Attribute every claim: papers with their authors and talks with their speakers, for example SALMUBench: A Benchmark for Sensitive Association-Level Multimodal Unlearning (Cai Selvas-Sala, Lei Kang); pH-Strips for Selective Forgetting: A Blunt but Fast Diagnostic Baseline for Machine Unlearning (Chengyao Qian, Jing Wu); Unlearning without Forgetting: Securely Removing Targeted Concepts from Large-Scale Vision-Language Open-Vocabulary Detectors (Zhongze Wu, Xiu Su); SineProject: Machine Unlearning for Stable Vision-Language Alignment (Arpit Garg, Hemanth Saratchandran); VL-Eraser: Vacuum Distillation for Machine Unlearning in Vision-Language Models (Yili Wang, Lu Dai).
Bring these workshops and sessions into the story where their discussion fits, naming them: Synthetic & Adversarial ForEnsics (workshop); Generative AI for XR and Identity-based Applications (workshop); The 3rd Workshop on New Trends in AI-Generated Media and Security (workshop); Foundations and Frontiers of Watermarking: Algorithms, Multimodal Extensions, Benchmarks, and Authenticity Frameworks (tutorial).
Use every name exactly as given; invent no papers, people, workshops, venues, or numbers, and quote only figures that appear verbatim in the material.

Emphasize:
- Unlearning is increasingly evaluated as a security property, not simply as an optimization objective.
- The main unresolved unlearning problem is “concept revival.”.
- Utility preservation has become inseparable from deletion quality.

Close with what this changes for someone building or funding this work, then credit Nikolaos Vasiloglou again. Aim for about 27 minutes.
```
