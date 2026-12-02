# Seeing Clearly, Reasoning Confidently: Plug-and-Play Remedies for Vision Language Model Blindness

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37752

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi everyone, my name is Chiwu. Today I want to introduce our CPR for seeing clearly, reasoning confidently, plug and play, multi-form, running language model primitives. Our motivation is we observe VRM excel at general visual understanding, but usually they will fail on real or
common objects like bola, stroller, and debris. Existing solutions are usually expensive. They utilize the stronger vision encoders. They conduct the retrieval augmentation for the real objects. The summer is even introducing the full real-time fine-tuning.
These methods don't fully exploit the original training data, and usually they are at the risk characteristic forgetting. So, to answer the question, the first is why do VLM struggle on real objects? First, the VLM retrieval visual information primarily on head class.
For the long tail class or rare class, the visual feature usually is weak. Another is the VLM will pay less attention on the target rare object region. And it is two reasons the VLM will get worse performance on the rare object recognition and reasoning.
So based on these observations, we firstly propose the multi-modal class embedding to enhance the visual feature for the real objects. First, we fuse two sources of prior knowledge. One is the visual feature from vision foundation model like data v3 or sign. Another is we augment this visual image with additional
Text discretizes. By using the LM like GPT Gemini, we introduce adaptive semantic augmentation, the real class will get more diverse text discretization and the common class will get fewer. We optimize the optimal dialect mixing by using cross-modal alignment and use EMA updates for stable.
After getting the class embedding, we use a dual-module enhancement. One is the visual token refinement to enhance the real object visual token instead of the VLM but don't fine-tune the VLM. Another is the text prompt enrichment. We use the class embedding as the
Object-aware detector. We select a top-k detected class as prior knowledge to help the VLM focus on the target object region. The both modules are trained only with 33 mega parameters. The VLM will remain frozen. We test our method on two benchmark.
CUDA-IM and GELPINCH -IM both benchmarks get a better performance than baseline model. And our enhanced baseline model also closed the gap with the fully fine-tuned method like the CUDA-IM. Our method also achieved a largest gain on the real categories like Barrier, Answer, Real-Use categories.
So, why our method achieve better performance on these two benchmarks? The first we notice that our refined model attend more attention on the target object region. Another is we use logit learn to find that our refined model will have more semantic meaning on the target object region.
Besides, our method is very efficient. The adapter is only less than 1% of the total training FLOPs. The inference is just 4 milliseconds per case. So, conclusion, we first identify a critical VRM blender spot that is real object -centric reasoning problem.
We propose a plug-and -play multimodal class bending to enhance the VLM performance. We use a dual-modal enhancement, the visual token refinement and the text hint injection. The significant consistent case are achieved across four VLM and two benchmarks.
Our future work will focus on open vocabulary scaling and lower inference cost. Thank you.
