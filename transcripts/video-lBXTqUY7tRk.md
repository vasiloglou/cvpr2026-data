# HTNav: A Hybrid Navigation Framework with Tiered Structure for Urban Aerial Vision-and-Language Navigation

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/40222

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, today I will introduce topics related to urban aerial photography vision and language navigation. The HTMap system showcased here is, it is a hierarchical hybrid navigation framework selected as a highlight at CBPR 2026. Below is a detailed explanation.
Current navigation methods lack sufficient generalization capability, resulting in low navigation, success rates and significant errors. To address this, we employ a hybrid learning framework, combining imitation learning (IL) and reinforcement learning (RL). The process begins with IL extracting features from historical data to generate approximated
Solutions thereby providing initial parameters and policy priors. Furthermore, the p p o of r_l enhances exploration capabilities, improving the model's performance in unknown environments. In aviation visual language navigation, the existing navigation paths are excessively long.
To address this, we propose dividing the navigation process into macro-level direction control and micro-level action selection through hierarchical decision making, intermediate navigation points, and action decisions are generated similar to route replanning in complex scenarios, which effectively addresses navigation challenges in aviation visual language navigation.
There is an issue of inaccurate map interpretation. To address this, we propose a map representation learning module. This module utilizes landmark maps as its foundation, integrates multi-source map inputs through a residual encoder, and applies spatial channel compression to enhance the efficiency and specificity of map feature utilization. Solve the navigation problem.
On the CityNav dataset, the experimental results of aerial visual language navigation are remarkable. Whether in familiar or unfamiliar scenarios, this navigation method significantly improves the navigation success rate, demonstrating strong versatility and adaptability with broad application prospects.
