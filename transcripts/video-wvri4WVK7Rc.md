# MaskDiME: Adaptive Masked Diffusion for Precise and Efficient Visual Counterfactual Explanations

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/40129

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, I'm Changbo, a PhD student at the Technical University of Denmark. Today, I'm excited to share our paper titled Masked DAM: Adaptive Masked Diffusion for Parises and Efficient Video Counterfactual Explanations. Before introducing Masked DAM, let me briefly explain VCES.
Even an input image, a classifier may predict not smiling. A V_C_E asks what the minimum video changes would make the model predict differently, like not smiling to smiling, instead of only showing where the model looks like a heat map.
V_C_E shows what actually needs to change. So it provides a more intuitive explanations of their models' decision. Now let's look at the motivation. Previous diffusion-based V_C_E methods have two main limitations. For example, then it is computationally
expensive and slow, and its global guidance often causes broad or scattered edits. Faster is faster, but its localization is still limited. So the changes are not focused enough on decision-relevant regions. Therefore, MASK DEM aims to achieve both faster inference and more accurate inference.
under spatially precessed confectionery edits. This slide shows the overall workflow of MASK-DM. We first apply a limited forward noising to the input image. For example, up to time steps 60. Then at each reverse step, we compute classifier gradients to identify decision-relevant regions.
From these greetings, MASKER dampers to adaptive MASKS, one for updating the noisy sample and one for updating the clean estimate. The noisy sample is updated through gradient-guided denoising, while the clean estimate is updated only inside the clean MASK.
This process is repeated from time steps to uh sixty to one, and the final output is a counter-factor image. This slides explains why the adaptive mask is useful. The pixel difference mask from fast and process broad and noisy changes. The fixed mask is more focused, but it can't
Uh adapt as the imagery changed during the noising. In contrast, our adaptive mask is updated at each time step so it can follow the decision-relevant regions more acutely and keep the edits focused. Now let's look at the quantitative results.
On Seller be A, under Seller be A high quality, data sites mask them or choose a strong realism and validity, with the best or near best F_I_D_ and a s split F_I_D_ and a flip rate. Under B_D_D_ data sites and Imagenet ImageNet, it remains highly competitive and assures strong decision consistency.
The efficiency plot also shows that mask dam is much faster than several diffusion-based baselines like a faster dam and dam ACE like that. Overall, mask dam provides a good balance between quality, validity, and efficiency. And this slide shows
Qualitative results across phases. Driving scenes and the internet. The main point is that MaskDAM focuses the changes on decision-relevant regions such as the mouse, the traffic lights, or class-specific animal patterns. So compared with previous methods, the edits
are more localized and easier to interpret. Thank you for watching. If you are interested, you can scan the QR codes to check out the paper, code, and the project page.
