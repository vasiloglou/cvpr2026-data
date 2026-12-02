# How Much 3D Do Video Foundation Models Encode?

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/36662

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hey everyone. In this video, I'll present our CVPR 2026 paper, How Much 3D Do Video Foundation Models Encode? This is a joint work with Shang Li, Zhao Yang Liu, and James Ray.

Let's start with the motivation. Videos are continuous 2D presentations of the 3D world, and they are far easier to collect and scale than handcrafted or scanned 3D assets. They are naturally photorealistic, diverse, and abundant, which makes them a very attractive source for learning 3D. But there is a catch. If we just train on in-the-wild videos, there's no explicit signal forcing the models to learn 3D, and there is real ambiguity between ego-motion and scene dynamics. So the question is, does 3D understanding emerge anyway just from large-scale video training?

This paper is the first model-agnostic study of 3D awareness in video foundation models. We study it along four axes: extent, how do video foundation models compare to image models and to specialized 3D experts; factor, what drives 3D awareness; localization, where inside the network does 3D live; and the implication, can these features actually help downstream 3D tasks? And our approach here is pretty simple. We probe the frozen features of various video foundation models to estimate 3D properties.

Specifically, we estimate three scene properties from the frozen video foundation model features: the global 3D points, camera poses, and per-frame depth maps. If a video model encodes 3D, a small probe should be able to read this out directly with no fine-tuning of the base model.

The pipeline has two stages. First, the frozen video foundation model extracts spatial-temporal features from the video. Then, we sample four frames and pass their features through a shallow ViT-style probe. It consists of four alternating attention layers and three readout layers for points, depth, and pose. The base model is never updated. Whatever 3D the probe recovers was already inside the features.

Note there is one caveat here. What if the probe itself is doing all the 3D reasoning? To rule that out, we add a control group using the per-frame DINO features. If the probe itself is doing all the 3D reasoning, then the 3D estimation from the video foundation model should be close to DINO.

On the other hand, we use Fast3R features as an upper bound reference. It's a model explicitly trained for 3D point prediction and poses. That gives us a real 3D representation to compare against.

For data, we train the probe on CO3D-V2, which is a dataset of 10k object-centric videos, and we also have experiments on DL3DV, which consists of 6,000 large-scene videos. We also created a 2.7k ablation set for 3D probing experiments. The ground truth is generated with ViT given its accuracy.

Our baselines span the spectrum. We have WAN2.1, Open-Sora 2.0, and CogVideoX as the representatives of video diffusion models. There's also Aether, which is a video CogVideoX fine-tuned with 3D objectives, and we also include V-JEPA as a self-supervised video encoder, plus our two controls.

On CO3D, the ranking is shown on the right. There are main two takeaways. First, on the extent, strong video diffusion models show great 3D awareness. WAN2.1-14B is close to Fast3R, the 3D expert. Second, all video models beat DINOv2, so temporal reasoning is doing the real work.

On DL3DV, which is the in-the-wild scene dataset, the ranking is similar, but there are two new findings. On extent, WAN2.1-14B actually outperforms Fast3R on this more out-of-the-domain challenging dataset. And on the factor side, 3D fine-tuning isn't actually a free lunch. Aether wins in-domain on CO3D but loses on DL3DV. This means specializing for 3D with limited fine-tuning data might actually hurt generalization.

Our qualitative results align well with the quantitatives, where WAN shows clearly the best results, while DINOv2 fails in reconstructing the scene in many cases.

We also tested the factor of scaling. Here we consider CogVideoX-2B versus 5B and WAN 1.3B versus 14B. The results here are mixed. WAN improves dramatically with scale, but CogVideoX is slightly worse when down- or up-scaling. So the conclusion here is that scaling actually helps within a family, but the training recipe might matter more than the parameter count alone.

And for the localization question, which basically is where does this 3D signal live, we basically did a grid search over the diffusion time steps and layer depth for the generative models. The pattern here is remarkably consistent across the three models we consider, where low-noise time steps combined with mid-layer features gives the strongest 3D awareness. So if you want to extract 3D, that's where to tap in.

Finally, does all of this pay off? We trained a full ViT model on a frozen WAN 2.1-14B feature instead of DINO. It actually beats the standard ViT with DINO with less than 10% of data. Note that like we basically controlled the training data to be the same. So this is basically saying that, you know, when the 3D training data is pretty limited, video features are a strictly better foundation for training these reconstructors.

To wrap up, state-of-the-art video generators are quite 3D aware, sometimes better than the native 3D models, and temporal reasoning is the key. 3D fine-tuning helps in-domain but can hurt out-of-domain, and video priors gives you data-efficient 3D reconstruction. Thank you so much for watching.
