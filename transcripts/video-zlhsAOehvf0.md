# Endless World: Real-Time 3D-Aware Long Video Generation

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38750

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, I'm Ke Zhang from Johannes Hopkins University and I'm excited to present Endless World, a real-time framework for 3D aware long video generation. This is a joint work with Jia Chongxu and Wei Xiao and Patel, and each may, in one sentence, we generate videos that stay coherent for minutes in 3D at real-time speed.
So why is this hard? Today's video diffusion models looks good for five seconds, but when go above 30 seconds, they can fail apart. Two issues drive this. The first one is about training inference mismatch. During training, the model can adjust both the new frames and the conditioning frames. The gradient flows through every scene.
But at the inference those conditioning frames are frozen.
So the model has learned to link on edits it can no longer make. The result is motion drift and the errors and the compounds frame after frame. The second issue is geometry. Auto-regressive models have no explicit 3D anchor, so as time goes on, scene flicker, layout shift and there is nothing tying the geometry together across frames.
Here is a concrete example. When the cow is generated purely from noise, it walks in a clean straight line, but when we condition on previous chunk and continue, the trajectory bends. The model is a silently warping motion to match a context it can't actually change. That's exactly the bug we want to fix.
Angler's word has three contributions that together addresses these issues. The first contribution is a conditional autoregressive training strategy. The second one is about 3D global fusion mechanism. The third one is the attention sync.
For the first contribution about detent the past, on the left we can see the standard self -forcing setup. Gradient flows through every frame, including the conditioning ones. On the right is our approach. We still use Carroll attention, but we cut the gradients at the conditioning boundary.
The point is subtle but it matters. If gradient flows through past frames, the optimizer silently edits the conditioning context.
For the contribution to inject 3D globally, existing methods lack any explicit 3D anchor. Our 3D global fusion mixes this in four steps. We extract 3D structural features with VGG-T from the conditioning video. We then fuse them with the text embedding. The fused tokens become cross-attention keys.
So 3D clues can be attended across every frame. Then look at the results, we can see the performance on VBench at long video setting in those words achieve good performance on this matrix. When goes to dimension.
We can compare with stealth forcing and see we exceed the baseline on these dimensions. This is the result I would like to show you. We push both methods to 110 seconds and we can see the angless words achieve better and more natural performance while the stealth forcing
In phase with the character drifts, to summarize, endless words give three things at once, the real time, long video generation, high quality, and we did this by detach gradient conditioning, 3D global fusion, and attention sync. Thank you.
We release the code and the model on our website. Thanks for your listening.
