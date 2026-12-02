# PA-Attack: Guiding Gray-Box Attacks on LVLM Vision Encoders with Prototypes and Attention

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37222

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Welcome to our paper sharing. I am He Fei Mei from City University of Hong Kong. Today I will present our work, PAO attack guiding gray box attacks on LVLM vision encoders with prototypes and attention. Most LVLMs are built from two parts, a vision encoder and a natural language model.
The video encoder is often shared, such as clip, with the L_L_M_ may change. So the video encoder is a good attack target. It has three advantages. First is common across different L_V_O_M_s. Second is much smaller than the L_M_ Third, all downstream tasks depend on its video features. So attacking it can generalize across tasks.
This is why we rate encoder attacks such as VE attacks are efficient and practical. But here the key question is how can we make encoder attacks stronger and more general across tasks. This slide show our motivation. Existing grey box attacks usually push adversarial features away from clean features.
But this direction is not stable. The attack may focus only a few tokens or only a few visual attributes. As a result, the adversarial image may for one task, but still keep important attributes for another task. We also observe strong token redundancy.
Preserving high attention tokens keeps better more uh modal uh performance preserving random tokens. This means attention can help us with uh tell us which visual tokens are important.
Finally, we found that the fattest prototype gives the strongest attack guidance. This observation motivate PA attack. We use prototypes to provide a general attack direction and use attention to focus on important tokens. This is the framework of PA attack.
We built a a feature memory from a guidance data set using the frozen visual encoder, then we use P_C_A_ and K_Means to obtain visual prototypes. For each clean image we select the most dissimilar prototype during the oper optem optimization.
The Oh. "adversarial features" is pushed away from the clean feature and also guided towards this prototype. This gives the attack a stable and general direction. And second, we use the attention from the class token to patch token to estimate token importance. Important token receive higher weights in the loss.
So the perturbation focus on critical visual information instead of wasting efforts on redundant tokens. Third, we uh we found attention changes during the attack.
So in the first stage, we compute attention from the clean image. After several attack steps, we recompute attention from the uh from the intermediate adversarial image and continue the second stage. This allows PA attack to adapt to the involving attention pattern. The algorithm of the of the left summarizes the whole process.
As a table on the right shows the main results, it can be seen that PA attack outperforms previous grey box attacks acrossing caption, a VQA and hallucination evaluation. Uh it also works on new newer L_V_O_M_s such as Q_func_ three-VO and Interval-VO two. And uh remains effective with auto distribution guidance cla data sets.
And this result shows that PA attack is strong, efficient and uh generalizable. Thank you for your listening.
