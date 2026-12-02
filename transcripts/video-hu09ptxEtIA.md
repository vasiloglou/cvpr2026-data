# NeuroFlow: Toward Unified Visual Encoding and Decoding from Neural Activity

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37330

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi guys, today I'll introduce Neural FLow, our CVPR 2026 paper, to where unified visual coding and decoding from neural activity. I'm a first year PhD student at the University of Hong Kong, and this work was done during my internship at the Shanghai AI Lab. Let's get started.
Here's the pipeline of how visual perception transforms into brain activity measured by fMRI, which is a non-invasive neuroimaging technique and has emerged as a promising modality for visual encoding and decoding from the human brain.
Visual encoding and decoding models serve as fundamental tools for understanding the neural mechanism of human perception. Typically, visual encoding models that predict brain activity from visual stimuli and decoding models that reconstruct visual perception from brain activity are treated as distinct tasks.
Requiring separate models and training procedures, this separation is inefficient and fails to model the consistency between encoding and decoding process. To address this limitation, we propose NeuralFlow, the first unified framework that jointly models visual encoding and decoding from neural activity within a single flow model.
To facilitate future development of bidirectional visual-brain computer interface, previous work attempts to connect visual encoding and decoding, but still struggle with learning two independent networks to bridge the visual and neural domains between pixel-voxel spaces.
When lantern spaces This challenges motivate a key research question, how can we unify visual encoding and decoding within a single flow model? First, a shared lantern space should be optimized in a common lantern space that supports mutual interaction. And second,
The encoding and decoding serve as complementary process that should ensure synthetic neural signal can be transformed back into coherent image in the reverse direction. Well, one technical question is that conditional diffusion models are powerful but fundamentally one way and remains a gap between training and inference phases.
To address this issue, we propose cross-modal frame matching to build a bidirectional transport between neural and visual distributions without any guidance. Here's the architecture overview. In stage one, Neural VAE introduce probability learning to model neural viability.
and concentrates the learning space with visual semantics for consistent image to FMI synthesis. In stage two, the cross-modal front matching unifies encoding and decoding process by learning a time-dependent reverse flow between empirical visual and neural latent distributions.
And finally, encoding and decoding are performed within a single model at inference, where reversing the temporal direction naturally transitions between the two processes. Neural flow is evaluated on visual encoding and decoding tasks.
The writing qualitative visualizations and quantitative results compare with state-of-the-art methods. Here's the qualitative visualization comparison on the left side. Neural flow achieves superior decoding quality in semantic fidelity and visual structure.
And on the right side, neurofrost suppresses irrelevant cortical activity while enhancing category -specific regions like FFA for faces, EPA for bodies, and OPA, PPA for places, capturing consistent...
Activation patterns underlie neuro-variability across trials to support image synthesis consistent with visual stimuli. As a unified model, NeuroFlow achieves superior or comparable performance compared with decoding methods.
and surpasses all encoding methods significantly, demonstrating strong consistency between encoding and decoding. And Neural achieves strong parameter efficiency using only 25% of the parameter of the decoding model, MyEye2.
Why matching or even exceeding its performance across several matches? And the empirical visualization shows that removing key objective leads to degrade visual fidelity and semantic coherence. An encoding trajectory
Reviews a suppression of early visual responses and a transition toward functional regions like FFA and EBA regions. Decoding trajectory evolves from an initial structure sketch not Gaussian noise to a realistic and high fidelity image.
And finally the brain functional analysis. It shows that categories selected fMRI activation and voices-wise evaluation derived from raw and synthetic fMRI compute on the whole test set, showing that neural first suppresses early visual activity and emphasize higher order functional regions.
Finally, neural from Mars imagine stepped toward unified visual encoding and decoding from neural activity, providing mechanistic insights that inform future bidirectional visual brain -computer interface. That's all. Thanks for listening.
I'm the presenter and the first author of this paper. Thank you.
