# Render-to-Adapt: Unsupervised Personal Adaptation for Gaze Estimation

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38904

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone. My name is Yang Shi Gei and today I will be presenting our work Render to Adapt Unsupervised Personal Adaptation for Gaze Estimation. Our team consists of myself Jung Liu and Feng Liu. We are from the State Key Laboratory of VR Technology and Systems, School of CSE, Beihang University.
Most current methods use unsupervised domain adaptation to handle cross-domain gaze estimation. However, UDA is designed for population-level alignment. As shown in our feature space visualization, this forces the model toward the population mean, severely harming the performance of outlier individuals who actually need adaptation the most.
To address real-world deployment scenarios like consumer electronics, we advocate a shift from UDA to a more practical paradigm: unsupervised personal adaptation (UPA). The goal is to calibrate a model using just a few unlabeled images from a single user, but without labels, how do we find a supervision signal?
Our core insight lies in render cycle consistency. With recent advances in high fidelity, differentiable rendering, we hypothesize that if the model's initial gaze prediction is correct, the iris position in the newly rendered image should match the original image, this consistency serves as our label-free supervision signal.
Here is the overview of the R2A framework. We first pre-train a multitask estimator. Then we use the renderer to generate diverse facial images to fine -tune the iris prediction head. Finally, we execute the core adaptation loop, which we will detail next. Moving to the experiments, our R2A method sets a new state of the art.
Under the cross dataset UPA setting, R2A significantly outperforms existing UDA mechanisms. Notably, on some tasks, our unsupervised method even narrows the gap to, or slightly surpasses, the supervised fine-tuning bounds.
To conclude, we highlight a necessary paradigm shift to unsupervised personal adaptation. By utilizing render cycle consistency, R_ two a_ provides a fast and robust label free calibration solution for real world applications. Thank you for your attention. I am now open to questions.
