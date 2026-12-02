# Adaptive Video Distillation: Mitigating Oversaturation and Temporal Collapse in Few-Step Generation

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37903

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

I'm Yao Yang from Peking University and Quartial Technology. Today I'm very happy to present our CVPR 2026 paper.
First motivation and problem. Recent video diffusion models have achieved remarkable visual quality. However, there are still extremely expensive diffusion inference. Generating a single video often requires dozens or even hundreds of denoising steps, which make real-world deployment difficult.
Therefore, field step dissipation has become increasingly important. The goal is to compress the sampling process into only a few generation steps, we are preserving visual quality. However, we offset that most exist in
Deflation vessels are originally designed for image rather than videos. When directly applied to video generation, they suffer from two major issues. The first issue is over saturation. The second issue is temporal collapse.
Secondly, method overview. Our framework is shown in the center of the poster. The overall pipeline contains three major components. First, distribution matching desalination. Our method is built upon DMD, which is an effective framework for compressing a multi-step video diffusion teacher into a few-step student generator.
Using DMD, we can significantly accelerate video generation while preserving the overall generation capability of the teacher model. However, when directly applying DMD to the video generation, we observe two major problems. First, the generated video often become over saturated.
Producing unnatural colors and visual artifacts. Secondly, the motion gradually collapse during deceleration, resulting in nearly static videos with weak temporal dynamics. Second, adaptive regression loss.
to mitigate over saturation in DMD via power pulse and adaptive regression loss. The core idea is to dynamically adjust the separation strength according to the reliability of each training sample.
Specifically, we maintain an historical loss catch to estimate the running statistics of regression errors. Then we compute an adaptive weight based on how much the current sample deviates from the historical trend.
Stable and reliable samples receive stronger superheating while unstable sample are automatically down-weighted. This adaptive mechanism effectively suppresses over saturation at the same time it improve special ventility and
Preserved fine -grained visual details. We regularize the magnitude of inter-frame motion using temporal variance. When the motion amplitude becomes too small, the regularization penalty increases significantly, encouraging the model to preserve dynamic motion patterns. Meanwhile, once the motion reaches
A reasonable level we truncated the regularization loss to prevent it from dominating the optimization process and causing visual instability or training collapse. And for domain transfer, another advantage of our framework is that it naturally supports joint desolation and domain transfer.
This means that we can simultaneously perform domain adaptation during distillation simply by incorporating domain-specific data into the real samples using for the regression loss, without causing training instability or collapse.
And for benchmark result, finally we evaluate our methods on BB and BB2. These results demonstrate that our framework enables stable, fast and high quality fused depth video synthesis. Thank you very much for listening.
