# Progressive Supernet Training for Efficient Visual Autoregressive Modeling

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/40006

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Good morning everyone. Today I will present my CPR work, Progressive Super Neural Training for Efficient Visual to Grayscale Modeling. There are proposes a novel generation paradigm that reduces inference steps. It treats images as multi-scale feature maps generating from coarse to fine, and the generation speed is very fast.
However, due to the casual attention mechanism, the KiwiCache builds exponentially with severely limiting practical deployment. To find an efficient solution, we conducted a discovery and experiment.
When we found that when the first skill is only half of the layers, the FRD rises sharply, while the last four skills use only half of the layers, the FRD only grows slightly. And these tokens account for 87 % of all the tokens.
It shows that the early skills are sensitive to depth, while the late skills are robust to depth reduction. The design inside naturally follows use a full network for early skills to protect semantics and use shallow networks for late skills to process most tokens.
We propose a variant with 2D designs. First, we uniformly sample transformer layers from the full model to form nested segments. Second, we split the attention skills into bridge zone and flexible zone. The bridge zone carrying the first six skills that always use the full 30 layers. And the last four skills allows variable depth at runtime.
Then the key constraint is how to change or nested configurations simultaneously. The fixed-arranged training fails because no single ratio balances full model and satellite training. It cannot adapt to different training stages.
I will propose a safe risk progressive strategy in phase one. Salmon sampling ratio is fixed at 20%, giving only enough sufficient gradients to build a solid foundation. In phase two, the ratio increases linearly from 20 to 100%, while for only layers we see decreasing gradients from the flexible zone but we may update it through the bridge zone.
In phase 3, only the 7-8 strength shear layers always receive sufficient gradients, while the four only layers rely solely on regions of gradients, avoiding conflicts.
We strengthen some depth configurations with the depths of 2, 4, 8 and 16, taking depths 16 as an example. The FIBD reaches 2.05, very close to the low VR, and that with 40 % memory reduction and the D2 achieving 3.5 speedup and 80% memory reduction.
In our efficiency, the VRID30 runs out of memory at the batch size of 128, whereas the variant D8 supports batch size of 128, and D2 even supports batch size 256.
In summary, we discover a scale-depth asymmetric tendency, design a variant architecture and develop a progressive training strategy achieving 40 to 80 memory reduction and 1.7 to 3.5 speed up while maintaining competitive generational quality. That's all. Thank you for your attention.
