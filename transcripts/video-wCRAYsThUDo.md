# GT-SVJ: Generative-Transformer-Based Self-Supervised Video Judge For Efficient Video Reward Modeling

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39856

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone. I'm Shivansh. Today I'll be presenting our work titled GT-SVJ: Generative Transformer-based Self-Supervised Video Judge for Efficient Video Quality Evaluation and Preference Learning. This work explores a new direction for evaluating generated videos and learning reward models that better align with human preferences.

Evaluating video quality is fundamentally difficult because videos are not just a collection of images. A good video must maintain both structural coherence and temporal consistency. Current approaches focus heavily on frame-level quality, but humans care deeply about motion realism, smoothness, etc. Even visually sharp videos can feel unrealistic if the motion dynamics are inconsistent, as you can see in this example.

Traditional evaluation metrics such as PSNR, SSIM fail to capture these temporal properties. More recent methods have used video language models or VLMs to automate evaluation, but then VLMs digest these videos on a frame level that inherently bottlenecks the temporal aspect, and as a result, they often struggle to detect subtle temporal artifacts and motion inconsistencies.

In preference learning, the goal is to align generative models with human judgment. Typically, human annotators compare a pair of videos and indicate which one looks better. A reward model is then trained to imitate these preferences, but collecting large-scale human annotation is extremely expensive and difficult to scale.

Our key idea is to reinterpret video generation models from an energy-based modeling perspective. Energy-based models assign low energy to realistic samples and high energy to unrealistic ones. So the intuition is simple: if a model truly understands temporal structure, then realistic videos should produce smooth, stable, and low-energy trajectories in contrast to unrealistic and temporally inconsistent videos.

Our framework consists of three stages. First, we train a discriminative model using self-supervised contrastive learning. Second, we train an aspect-wise score predictor to estimate properties such as temporal coherence, realism, and color consistency. Finally, we train a preference model module that maps these aspect-wise scores into a single reward value aligned with human preferences. We use CogVideoX as the backbone and adapt it efficiently using LoRA adapters.

The first stage is the most important component of our framework. We train the model to distinguish between real and non-real videos, but instead of relying only on AI-generated videos as negative, we introduce hard negative samples using controlled perturbations. This prevents the model from learning trivial shortcuts and forces it to understand fine-grained spatio-temporal structure.

Here we introduce several perturbation strategies. Frame shuffling disrupts the temporal order. Frame dropping simulates corrupted or low frame rate videos. Patch swapping perturbs object trajectories. Temporal slice swapping breaks long-range temporal consistency, and noisy segment injection introduces localized corruption. These perturbations create challenging negatives that preserve the overall appearance while subtly degrading temporal realism. As a result, the model learns meaningful temporal reasoning instead of superficial artifacts.

After learning discriminative spatio-temporal features, we fine-tune the model using human annotation. The reward model predicts aspect-wise score quality such as realism and temporal coherence. We formulate this as a regression problem using human ratings. This stage teaches the model to align its learned video representation with subjective human judgment. Next, we map the aspect-wise score into a final scalar reward score. This reward is trained using human pairwise human preference through Bradley-Terry objective. The resulting model can compare two videos and determine which one humans are more likely to prefer.

Here we visualize the energy trajectories. As you can see, for the real videos, the energy goes down and remains consistent, whereas for AI-generated videos, although the energy is consistent, the energy tends to increase over time. That means the model is flagging the video as fake.

Here are some results on benchmarks that we evaluated on. So for GenAI-Bench, as you can see, these two videos here, our method correctly classifies the videos, and overall on the benchmark, we do have a superior performance. Similarly for Monte-Bench, this is this particular sample is a failure case for our method, but overall on the benchmark, we do achieve state-of-the-art.

For VideoRewardBench, we perform competitive to VideoReward and we are better than VideoScore and VisionReward.

To summarize, we present GT-SVJ, a self-supervised video judge built from a generative video model. Our key contribution is transforming a video generator into a temporally aware reward model using energy-based contrastive learning. By introducing perturbation-based hard negatives, we learn robust spatio-temporal representation with significantly less human supervision. GT-SVJ achieves strong alignment with human preferences while remaining highly data-efficient. Moving forward, we plan to extend this framework towards multimodal reward modeling, prompt-aware evaluation, and interactive workflow. Thank you very much for your attention.
