# PyramidalWan: On Making Pretrained Video Model Pyramidal for Efficient Inference

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37214

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone. Today I would like to present our CVPR paper titled Pyramidal Wan on making pre-trained video model pyramidal for efficient inference.

Video diffusion models have recently achieved very strong generative quality, but their inference cost is extremely high due to repeated high-resolution denoising. While pyramidal diffusion has been proposed as a way to improve efficiency, these methods require training models from scratch and typically underperform pre-trained systems. In this work, we introduce Pyramidal Wan, where we convert a pre-trained video DiT into a pyramidal model that significantly reduces computation while maintaining quality.

Standard video diffusion models operate at full resolution throughout the denoising process. This means that the number of tokens stays high at every step, which makes inference very expensive. Pyramidal flow addresses this by changing resolution across stages, but these models are trained from scratch and typically underperform pre-trained systems. So the main missing piece is how to combine pyramidal efficiency with pre-trained model quality.

To expand a bit more on pyramidal diffusion, the key insight comes from the spectral structure of natural signals. Under noise, high-frequency components disappear quickly and the signal becomes dominated by coarse structure. This means that early denoising steps do not require high resolution. So instead of using a fixed resolution across all steps, we can adapt resolution based on the noise levels.

These leads to pyramidal diffusion. We split the diffusion process into multiple stages, each operating at different resolution. At high noise levels, we generate coarse structure at low resolution, and as the signal becomes cleaner, we progressively increase the resolution to refine details.

Our main contribution is enabling pyramidal diffusion to pre-trained standard video DiT models. We convert a pre-trained Wan model into a pyramidal one using lightweight fine-tuning without degrading quality. We also extend step distillation to this setting and provide more general formulation of resolution transitions compared to the previous work.

Now let's dive into more details about pyramidal fine-tuning. At each stage, we construct noisy inputs by interpolating between two boundary conditions. The cleaner boundary comes from the current stage, while the noisier boundary comes from an upsampled version of the next stage. This construction ensures that diffusion trajectories remain consistent across resolutions.

We fine-tune the model using a flow matching objective, where the network predicts the derivative of the signal with respect to the noise level. This keeps the model consistent with the original diffusion dynamics. We also include a distillation loss that aligns the pyramidal model with the pre-trained model, which is key for preserving quality.

To further reduce inference cost, we apply distribution matching distillation. The student predicts the clean signal in one step, and we re-noise it to match the teacher's behavior. We study two settings: using the original model as a teacher, and using a pyramidal teacher, which is more challenging due to multi-resolution consistency.

As an alternative to DMD, we also explore adversarial distillation. Here, instead of predicting the fully clean signal, the student predicts a partially denoised sample at the same stage. This corresponds to taking a single step along the diffusion trajectory. A discriminator then enforces that these intermediate predictions are realistic.

As a result, we get substantial efficiency gains, both in terms of flops and latency. For example, pyramidal step distilled model is around 89x more efficient than the baseline model, and 1.75x more efficient than the step distilled baseline model with two steps in terms of flops. Also around 44x faster than the baseline model and also around 1.75x more efficient than the step distilled baseline model with two steps in terms of latency. While efficiency is improved, quality is largely preserved as shown by VBench scores and user study. In both, the pyramidal step distilled model is competitive with other non-pyramidal variants of the baseline model.

To conclude, our main contribution is showing that a pre-trained video diffusion model can be converted into a pyramidal one using lightweight fine-tuning without losing quality. We also conduct a systematic study of step distillation methods in the pyramidal setting, including distribution matching distillation with both original and pyramidal teachers, as well as adversarial distillation. Finally, we provide a more general formulation of resolution transitions based on orthogonal transforms. Please refer to our paper for more details. Thank you.
