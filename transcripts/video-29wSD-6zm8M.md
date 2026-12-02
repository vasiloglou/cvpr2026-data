# The Image as Its Own Reward: Reinforcement Learning with Adversarial Reward for Image Generation

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39882

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi everyone. I am Weijia Mao from Show Lab at the National University of Singapore. Today, I will present Adv-GRPO, a CVPR 2026 main track paper, joint work with Bytedance.

Online reinforcement learning has become the dominant approach for aligning text-to-image models. It relies on pre-trained preference reward models like HPS, PickScore, or OCR that emit a single scalar score. The problem is that these scalar rewards poorly capture human perception, and the generator quickly learns to game them. PickScore pushes over-saturated colors, OCR pushes legible-but-unrealistic text. As you can see on the right, Flow-GRPO trained with these rewards actually loses to the base SD3. SD3 model in both image quality and aesthetics, even though its benchmark reward score went up. This is the classic reward hacking.

Our key idea is Adv-GRPO. We jointly optimize the generator and the reward model using high-quality reference images as positive samples. The reward model becomes a discriminator that distinguishes reference images from generated ones. We trigger an adversarial update only when the generator's average reward exceeds the references, which blocks reward hacking before it can form. Crucially, this regularizes the model as output level through visual feedback, much more reliable than the fragile KL penalties used in the prior work.

This is the full pipeline. The generator G theta stable diffusion 3 is updated within the standard GRPO loss using rewards from the R phi. The reward model R phi is the is a discriminator. Reference images are positives, generated samples are negatives. We train it with a binary classification objective. The two are alternated. When reward signals saturates, meaning the generator is starting to win against the reward, we trigger one adversarial step on the discriminator. This keeps the reward model honest and stops the generator from drifting away from real image distributions. The whole framework is reward agnostic. That flexibility is the next slide.

For preference models, PickScore or HPS, we directly fine-tune them adversarially against the reference images. For rule-based rewards like OCR or the GenEval, which are non-differentiable, we combine them with a CLIP similarity term. And critically, we also use DINO, a visual foundation model as a dense feature reward. More more on that in a moment.

Let's look at the results. On preference and rule-based rewards, Adv-GRPO matches Flow-GRPO on the target benchmark score, PickScore around 22.8, OCR 91%, but in human evaluation, the picture is completely different. Compare with the Flow-GRPO, our method wins 70% in image quality under PickScore reward, 85% in aesthetics under the OCR reward, and the 77% in alignment versus the SD3 base model. Same benchmark number, much better images. That's the headline of this paper.

This visual difference is obvious. Top row is SD3, middle row is Flow-GRPO. Notice the over-saturated colors and the and the wrap textures under PickScore on the left, and the fake-looking text on the right. Bottom row is our method, natural images with the same reward score.

And now the most interesting result is that of any preference model, we just use DINO itself as adversarial reward, global CLS plus patch features as a dense visual signals. And the and the DINO reward, Adv-GRPO comprehensively improves both SD3 and Flow-GRPO, 72% aesthetic win rate against the SD3, 93% quality win rate against the Flow-GRPO trained on PickScore, and and on the benchmark table, every metric, PickScore, OCR, GenEval goes up at the same time. No metric is sacrificed. That is what we mean the image itself becoming the reward.

Finally, an ablation. Because the reward is derived from the reference set, we can simply swap the reference images and steer the SD3 toward any target visual domain. No test prompt required. We demonstrate this on anime and and and sci-fi styles. To our knowledge, this is the first RL framework that does image-driven style customization.

To wrap up, Adv-GRPO mitigates reward hacking on existing rewards, replaces scalar rewards with dense visual signals from DINO, and extends RL to image-driven style customizations. Code, models, and a demo are on our GitHub. Thank you, happy to take any question at the poster.
