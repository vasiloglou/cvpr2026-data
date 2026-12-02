# VDOT: Efficient Unified Video Creation via Optimal Transport Distillation

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37793

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, I'm Yutong and today I will present VDOT, a unified video creation framework based on ultimate transport installation. As a key message, we achieve quality comparable to 130 fusion models using only 40 not in steps across more than 18 different video creation tasks within a single model.
Let me start with two cautionaries motivating this work. First, current state-of-the-art weight differentiation models require 50 to 100 in-locating steps, each involving a full forward pass through the 14 billion parameter network, and this makes generation painfully slow, such as minutes per video.
A second, existing approaches are fragmented, separate models for depth to radio, post to radio, imprinting, and so on, and there is no single model that handles diverse radio creation tasks efficiently. And standard...
A KL -based deceleration can accelerate inference, but it suffers from zero forcing and grading class in the fused state region. And our goal with VDOT is to solve both problems simultaneously. And here is our overall framework. VDOT builds on distribution matching deceleration, but introduces two...
about 2K innovations. First, we replace KL divergence with optimal transport distance for score matching. OT imposes geometric constraints that prevent zero forcing and gradient collapse, providing meaningful gradients even when student and teacher distributions have little overlap.
we add a discriminator trained on real radio data. Pure destination inheritance teacher artifacts so the discriminator provides a correction signal and the total loss combines three terms OTD for dramatic regularization, DMD for distributing matching and GAN for real data calibration.
Okay, let me explain why optimal transport was better here. KL divergence measures pointwise density ratios. It ignores space geometry and when the student distribution doesn't overlap with the teachers, which is common in false time generation. Gradients vanish entirely.
Ultimo Transport instead computes a minimum cost of moving mass between distributions. It always provides informative gradients even for disjoint spars and we use entropy regularization so that we lock the missing hole and the OT gradient naturally pairs each fake score sample with a weighted combination of real samples.
And this geometry constraint is what stabilizes view stratification. And this page shows some core relative results, such as depth to video task and post to video task. And here are more core relative results for different creation tasks.
such as a script to video, reference to video, and the virtual try-on tasks. And consider TOD, here are results on our proposed UVC benchmark. And our ablation confirms each component's contribution.
Okay finally to summarize without it's a first framework combining optimal transport installation with unified multitask video creation with just 40 knots in stats which will quality empowers 100 step models across 18 tasks using a single model and we also contribute an automated data pipeline and a basic bench for standardized evaluation
and code and benchmark are publicly available and that's how it's thank you
