# Unified Number-Free Text-to-Motion Generation Via Flow Matching

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/36841

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

While generative models excel at motion synthesis for a fixed number of agents, scaling them to open ended crowded scenes with a variable number of participants remains a fundamental challenge. We identified three main bottlenecks: first, multi person data sets are limited, but we can leverage abundant single person data as a heterogeneous prior.
Second.--Multi token generation introduces high computational overhead, yet early flow matching steps only process noisy variables, meaning full resolution isn't strictly necessary. Finally, autoregressive generation is highly prone to error accumulation, which requires dynamic context calibration to maintain consistency. Driven by these insights, we propose unified motion flow (UMF).
Our framework features three core designs: first, u m f unifies heterogeneous data sets to enable number free text to motion generation; second, to address computational costs, we introduce p flow, which efficiently generates the motion prior by operating on hierarchical resolutions conditioned on noise levels; third, to prevent error accumulation, we propose s flow, which learns a joint probabilistic path with extra context reconstruction.
and for subsequent reactions.
Moving to our quantitative results on the interhuman benchmark, umf establishes a new state of the art in overall motion fidelity, achieving the absolute lowest f i d of four point seven seven two, surpassing even highly tailored specialist architectures. Additionally, umf yields highly competitive multimodal distance scores and maintains a diversity metric that closely mirrors the ground truth, confirming both the realism and strict text adherence of our generated motions.
Inspirations Our ablations validate three core designs. First, the heterogeneous prior and latent adapter significantly boost motion fidelity. Second, Pyramid Flo's asymmetric step allocation makes inference nearly five times faster with fewer FLOPs. Finally, Semnoz Flo stabilized the multi agent interactions better than Control Net and plain noise free path.
Here we show our visualization results.
In conclusion, u m f provides a robust and scalable solution for number free motion generation. By operating within a unified heterogeneous latent space, it successfully mitigates computational overheads through p flow and effectively alleviates error accumulation via s flow. We believe this framework paves the way for large group interaction generation. Thank you for your time and attention.
