# OctoNav: Towards Generalist Embodied Navigation

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37671

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone. This is Gao Chen. Today I will introduce our work, OctoNav, towards generalist embodied navigation.

Embodied navigation enables agents to move in unseen environments towards specific goals. Existing research is fragmented into specialized tasks, such as point nav, object nav, image nav, instance image nav, and VLN, each with different inputs, objectives, and benchmarks. This separation limits generalizations, as agents trained for one task cannot handle another.

In this work, we move towards generalist navigation, where agents follow free-form, multimodal, and multi-capability instructions. This paradigm unifies multiple modalities and navigation capabilities, instead of treating them as isolated tasks.

In this paper, we introduce the large-scale OctoNav-Bench, which contains diverse instruction-trajectory pairs and the TBA-CoT dataset across numerous scenes. Based on the OctoNav-Bench, we further devise a VLA-based method, termed OctoNav-R1. On the right, we demonstrate the performance comparisons on OctoNav-Bench. The OctoNav-R1 outperforms previous methods in all capabilities. We also present a robot demo in the real world, which is driven by the OctoNav-R1, showing its preliminary sim-to-real generalization.

The construction pipeline includes four stages. For the instruction generation, we generate diverse instructions where sampled capabilities are involved and specific elements are denoted via placeholders. For the trajectory generation and instruction instantiation, we extract elements along the trajectory and instantiate the instruction by grounding placeholder with corresponding elements. For the instruction extension, we extend instruction with their variants. For the quality check, we apply automatic and manual checks.

The pipeline for building the TBA-CoT dataset is shown in the figure. We further annotate reasoning steps behind each action. At each time step, we extract the current view, historical view, and reference images, then use Qwen-VL to generate textual descriptions. Finally, we combine these descriptions with the ground-truth action and feed them into DeepSeek-R1 to generate detailed reasoning trees for the actions.

A compare OctoNav-Bench with previous benchmarks. Unlike previous datasets, OctoNav-Bench unifies multiple navigation tasks with free-form instruction that combine multimodal inputs and mixed capabilities. OctoBench is also the first benchmark to provide thinking-before-action annotations.

Overall, OctoNav-R1 is built upon LLaVA-Video, which specific design that enables end-to-end multimodal instruction following and action generation. As shown in this figure, we introduce a hybrid training paradigm, a multi-stage reinforcement fine-tuning framework. In stage one, supervised fine-tuning is performed on OctoNav-Bench through two phases: Action-SFT, which trains the model on instruction-trajectory pairs, and TBA-SFT, which uses TBA-CoT data to equip the model with the thinking-before-action reasoning. In stage two, we propose Nav-GRPO with customized rewards to further improve reasoning ability. Finally, stage three applies online RL in simulation for active learning.

The main comparisons demonstrate our model boosts the performance in terms of the key metric on the dataset. We also conduct some visualizations of the method to give more insights about our proposed methods. Ablations show the performance is gradually improved with the continuous addition of proposed modules. Thanks for watching.
