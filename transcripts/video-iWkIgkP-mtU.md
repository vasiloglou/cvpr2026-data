# Any2Any 3D Diffusion Models with Knowledge Transfer: A Radiotherapy Planning Study

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/36230

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello, every one: In this poster we present diff k t three d and any to any three d diffusion framework for radiotherapy dose prediction and cross modal generation. The task is to estimate a three dimensional dose distribution from planning inputs such as c t.
Structure masks, body masks, beam plates, and angle plates. Supervised baselines optimize voxel ; wise losses such as m a e, but planning quality also depends on target coverage, organ at risk sparing, and scorecard preferences. Our focus is methodological.
Can pre trained diffusion priors from video, or c t, generation be transferred to three d -dose prediction, and can scorecard guided post training improve preference alignment? Diff k t three d has three components: first, we reuse pre trained diffusion backbones, instead of training a large three d generator from scratch.
The backbone starts with prior knowledge, from video or c t generation, and is then adapted to volumetric dose generation. This improves sample efficiency despite a large domain gap. Second, we formulate the problem as any to any three d generation. The model uses c t, p t v masks.
o a r Masks (Body Masks), Beam Plates (Angle Plates), and Dose as Modalities.--Any modality can be the target, while the others serve as conditions.--We use modality (specific patch embeddings), role embeddings for target and condition tokens, and full self attention across all tokens.
We also use four d rope, where the slot axis separates modalities, and the spatial axes preserve three dimensional anatomy. Third, we add score card n f t, a reinforcement, learning post, training stage. The reward comes from plan (quality score card metrics), including target coverage and organ.
AT RISK PAIR.--An m a e anchor keeps the update close to voxel level fidelity. We evaluate on g d p h memem head, and neck, and lung cases, and test transfer to requite prostate planning cases. On the g d p h memem test set, the final model reaches one point nine three gray m a e.
And a score card of one hundred thirty seven point five five. The Top Challenge Base Line gives two point zero seven gray and one hundred thirty four point eight one. Qualitative results show more consistent dose distributions across diseased sites. The PER.
Structure plot shows that scorecard nft improves multiple structures, not just one end point. The ablations show the same pattern. For training helps, any to any modeling helps and removing roll embeddings, full attention. Modality specific patch embeddings or four d rope reduces performance.
In summary, diff k t three d transfers three d generative priors, organizes heterogeneous planning inputs with modality (aware tokens) and aligns dose generation with scorecard preferences. The takeaway is that these models do not always need to be built from scratch. Pre trained three d generative priors.
Can be adapted and aligned for this task. Thank you.
