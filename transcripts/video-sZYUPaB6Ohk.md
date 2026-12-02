# IAG: Input-aware Backdoor Attack on VLM-based Visual Grounding

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38912

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, today I will present my paper accepted by CVPR 2026. The title of the paper is RAG, Input Aware Vector Attack on VOM -based Video Grounding.
We all know that in video grounding, there it is a very important task for vision language models. Vision language models need to know where the objects are and make correct reasonings and then during the downstream tasks. However, the video grounding can be manipulated. If they are manipulated, the bad threats will happen.
Very often, in this paper we will explore this new threat about field grounding, that is the backdoor threat. That is to say that the attacker can control what a VLM would grant and make it grant the specified object, whether the benign users.
Say. And our contributions are the new security threat that is discovered. A multi-target backdoor attack means the attacker can make the virus grant any object they specify.
and an input-aware trigger generator that embeds a noticeable target-specific and semantic information into images and enabling semantic control. Firstly, I will introduce the targets of our proposed attack.
We want to force the VOMs to grant any attacker-specified target. There are three constraints for the attack. The first is effectiveness, whether a trigger is embedded into the benign images. The VOMs will grant the attacker -specified target on the image. And second is stealthiness. That means the backdoor of the VOMs will perform stealthiness.
normal unclean data and certainly it's an unnoticeability the triggers should remain imperceptible to benign users that is to say the benign users could not figure them out and the defenses will not work very well and here are some examples about the attack that is you can see that we will control the
The ramp to ground is the hand movement. Many think that it's not the original target of the benign users. Our proposed pipeline is a text-conditioned U-Net. It is utilized to generate triggers. First, the detector will give a target object on the image and it is embedded.
into the features the features is
Put into the employee wear trigger generator the U-Net together with the benign image, and then a trigger is generated. Then the trigger is added onto the benign image to make a trigger image. Here we use the reconstruction loss to make the trigger image close to benign image, looks like, looks like yeah. And during inference the trigger image is
put into the VM and it makes the VM to grant the attacker specified object. Here we show the UNet architecture of the UNet. You can see that it is a very simple architecture. For training efficiency we can see that it do not cost so much training cost and it is very fast to achieve an attack.
only about 30 yeah and here we show some matrix and our
Attack show you our attack IAG shows the sota performance on several benchmarks RefCOCO, RefCOCO +, RefCOCOG, and Flickr30k and it is in the show you are yeah on the ablation study and and notice ability study our method also performs well and our attack is robust and they're different defenses
Here we show some qualitative performances. You can see that the attacker wants the vehicle to ground the hamburger and the trigger makes the vehicle do this. This is a wine, the narrow path and the girl and the vehicle works well.
Here we show some visualization results. We can see that the attention scores changes after the attack. So the VRM may be manipulated through the attention mechanism. And conclusion is that the paper reveals a new threat towards VRM-based video grounding, and it highlights the need of the safe and secure VRM usage.
