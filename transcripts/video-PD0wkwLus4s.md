# LongVT: Incentivizing "Thinking with Long Videos" via Native Tool Calling

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38902

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi everyone. I'm Zuhao Yang. Today I'll present LongVT, incentivizing thinking with long videos via native tool calling. Our CVPR 2026 paper from Mi AI, Nanyang Technological University, and our collaborators.

Long-form videos contain sparse, decisive evidence scattered across thousands of frames. Existing video reasoning models rely on text-only chain of thought, which is language-centric and hallucinates when evidence is sparse. Consider asking, which foot did the player use to score the equalizer? A human would first skim globally, jump to crowd reactions and goal celebrations, then zoom in to verify. Current models don't do this. We ask, can we teach large multimodal models to think with long videos by performing human-like visual operations?

Our answer is interleaved multimodal chain of tool thought, or IM-CoTT. The model performs a global skim, hypothesizes a time window, calls a native crop video tool to fetch fine-grained frames, rethinks based on this new evidence, and self-corrects if the initial window was off. Crucially, the crop video tool is not an external module. It's a latent capability of the multimodal model itself, activated through tool-integrated supervision. This lets the model look again before committing to an answer.

To train and evaluate this paradigm, we curate VideoSH, a video segment in a haystack data suite. It contains 228,000 non-tool SFT samples, 19,000 to-logmented IM-CoTT samples, 1.6,000 agentic RL questions, and 15,000 self-distilled RFT traces. The evaluation benchmark contains 652 carefully validated QA pairs over hour-long videos, where the supporting evidence lies in a narrow temporal window.

LongVT is trained in three stages. First, cold-start supervised fine-tuning teaches the model to propose temporal windows, invoke the crop video tool, and integrate retrieved evidence. Without this stage, RL collapses to zero tool use. Second, agentic reinforcement learning with GRPO consolidates the tool use trajectory using a novel joint reward. Third, agentic reinforcement fine-tuning distills the highest quality self-generated rollouts back as supervised data, stabilizing the learned behaviors.

Our key reward design innovation is a joint answer-temporal-grounding reward. R_acc uses LLM-as-judge to score full, partial, or inconsistent answers. R_format ensures schema compliance. R_time is the IOU between predicted and ground truth temporal spans. Critically, we found IOU is much tighter than recall, which lets the policy hack the score by simply inflating spans. We also dropped the tool call bonus. Once cold-start supervision bootstraps tool use, an extrinsic bonus suppresses exploration without lifting accuracy.

LongVT achieves new state-of-the-art among open-source 7B video LLMs. Our best variant, LongVT-7B-RFT, reaches 47.7 average score across four challenging long video benchmarks. On VideoSH-Eval, it scores 42.0, 6 points above the runner-up. On Video-on-ME with subtitle, we improve from 64.3 to 67.0. Remarkably, our open-source 7B model lies within roughly 4 points of proprietary GPT-4o on average.

Three key findings from our ablations. First, fine-grained reasoning data is essential. Removing self-curated IM-CoTT drops VideoSH-Eval score from 34.8 down to 4.1. Second, IOU reward outperforms recall reward by 6 points on Shurds's TA, demonstrating that boundary precision matters. Third, all three training stages contribute. SFT builds tool competence, RL optimizes decisions, RFT stabilizes behaviors. The full pipeline reaches 47.7 versus 44.1 with SFT alone.

To summarize, LongVT enables large multimodal models to actively look again at video evidence, rather than passively consume frames. Our code, data, and model weights are all open source on GitHub. Come find us at our CVPR poster in Denver. Thank you.
