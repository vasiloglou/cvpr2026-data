# Latent Chain-of-Thought World Modeling for End-to-End Driving

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37762

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

This video presents a RC drive latent chain of salt water modeling for end -to-end autonomous driving.
Vision language action models for driving needs to reason before they act. The natural choice is text chain of thought, like Nvidia's Upper Mile. But text has fundamental limits. Here's a failure. A model says the light is green, no vehicles in my lane, and we should accelerate. But a car is about to merge in. And the trajectory drives straight into a collision.
question. Three problems show up here. First, it has geometry, metric ambiguity, and action alignment gap, and it spends too many tokens. We need reasoning that's spatially grounded and action aligned for driving.
Our key insight is that instead of reasoning through text, reason through a world model in latent space. The agent propose an action, ask the world model what happens next, and then proposes another action, all as latent tokens. This brings three benefits: precise geometric grounding, native action space alignment, and compact latent simulation.
Let me talk through it. Multiple camera images first pass through a VIT encoder, ego history becomes the ego tokens and as input to the model. When the model sees a beginning reason token, it predicts LVM0. This is a compact latent state encoding where every agent is right now. The model proposes a first action, turn trajectory tokens converting one second of driving.
Then the world model predicts the next latent state, where the other agents go, and how they react to the ego agent's behavior. The model proposes another action in the next step, and the world model predicts again. This continues for k steps until end reason token. We can also branch out, explore a parallel future from a different first action. Here, k is a depth and b is a branch.
Finally, the model decodes the trajectory 64 action tokens covering 6.4 seconds of driving. These final actions attend to each reasoning trace, every branch, every step. The model imagines possible futures then commits to a plan.
Here's a complete architecture. Images come in, the model reasons through the world model in latent space, the trajectory decoder outputs final actions. Here we want to highlight three things. One, this is a single model, the world model lives inside the same VOA parameters. Two, reasoning and acting share one vocabulary, there's no modality gap. Three,
We don't need human reasoning annotations like text reasoning does. Training has three stages: stage zero, we have standard VOA pre-training on driving data.
Stitch One is a SFT co-start. We use a frozen-based model to sample diverse action proposals, compute the resulting world states from auto-enabled binding boxes, and pair them into reasoning traces. We can supervise the model with teacher forcing.
Stage 2 Arts RIO, we use GRPO, we sample multiple reasoning traces, score them by driving quality and reinforce the better ones. SFT teaches the format, RIO teaches how to do reasoning.
The results on the physical AI AV dataset our full model cuts collision rate from 2.2 to 0.8% over a 60% reduction compared to the non-reasoning baseline. We achieve comparable performance to AR1, which is a text chain of sort reasoning model that has 10 times larger annotated data. Compare stage one to stage two.
We have, stage one has recent traces but hasn't learned to use them, stage two adds RLL and collision jobs from 1.6 to 0.8. Finally, inference time scaling. We found that more reasoning tokens during inference consistently improve driving performance. This is the same computer for performance trade-off as chain of thought in LLMs and allow for embodied driving.
To summarize, LC drive is grounded efficient and scalable way of thinking in latent space for sentient driving. Thanks for watching.
