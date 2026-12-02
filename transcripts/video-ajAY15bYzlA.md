# From Panel to Pixel: Zoom-In Vision–Language Pretraining from Biomedical Scientific Literature

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37012

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone. I'm Kun Yuan from University of Strasbourg and Technical University of Munich. Today, I will present our work, From Panel to Pixel: Zoom-In Vision-Language Pretraining from Biomedical Scientific Literature. Our goal is to build stronger biomedical vision-language models by extracting richer supervision from scientific figures, especially their multi-panel layouts and localized visual cues.

Biomedical scientific figures are rarely simple single images. They are often multi-panel compositions, accompanied by long captions and visual markers such as arrows, boxes, and zoomed-in regions. However, most existing biomedical vision-language pretraining pipelines treat an entire figure and its caption as just one coarse image-text pair. This ignores the fine-grained correspondences that experts actually use when interpreting scientific images. So, the key question is, can we mine this hidden structure automatically and turn it into better supervision?

To address this, we introduce Panel2Patch. Starting from a scientific figure and its caption, we generate two additional levels of supervision. First, we split multi-panel figures into single-panel images. Second, we crop local regions that are highlighted by visual markers such as arrows or bounding boxes. This transforms one coarse sample into a hierarchy of figure, panel, and region-level vision-language pairs.

Panel2Patch is automatically powered by an LVLM set of mark understanding and grounding ability. The LVLM first identifies panel boundaries and assigns panel labels such as A, B, or C. Then, it uses caption context together with visual markers to localize regions of interest. This gives us structured supervision without relying on expensive manual annotation or domain-specific detectors.

The result is a much richer training corpus. Instead of only learning from a full figure and a long caption, the model now learns from a global figure description, panel-specific descriptions, and region-focused textual supervision. This hierarchy better matches how biomedical experts inspect images. They move from the overall context to panels and then to specific local structures.

On top of this corpus, we design a hierarchical zoom-in pretraining framework. We train a clip-style model across three granularities: figure, panel, and region. The panel representation is the main one used for downstream tasks, but it is refined from both directions. Global figure context provides top-down guidance, while local regions provide bottom-up evidence. This inter-level message passing helps the model learn both broader semantics and fine-grained grounding.

We first evaluate retrieval-based tasks. Panel2Patch achieves the best results on single-panel short-context retrieval and also improves bounding box to text retrieval, which directly tests fine-grained region alignment. These results show that the mined hierarchical supervision improves not only global understanding but also localized biomedical vision-language matching.

A key strength of our approach is data efficiency. Using only around 400,000 training pairs, our model achieves stronger average zero-shot classification performance than prior biomedical vision-language models trained on much larger corpora. This suggests that mining better supervision from existing literature can be as important as simply scaling dataset size.

We also visualize fine-grained retrieval and grounding examples. Compared with prior models, Panel2Patch more accurately matches region crops with the correct biomedical descriptions. These examples demonstrate that our approach captures localized entities such as lesions, tissue structures, and anatomical findings, making it useful for downstream tasks that require precise visual grounding.

To conclude, Panel2Patch converts biomedical scientific literature into hierarchical vision-language supervision at the figure, panel, and region levels. With this richer structure and hierarchical pretraining, we improve retrieval, grounding, and zero-shot classification while using substantially less data. Our results show that better supervision design is a powerful path towards stronger biomedical foundation models. Thank you.
