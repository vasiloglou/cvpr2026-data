# InterPrior: Scaling Generative Control for Physics-Based Human-Object Interactions

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/36439

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Imagine a framework capable of driving a humanoid to interact with the world using only a sparse preview of future goals, much like humans plan with high-level intentions rather than dense instructions. It yields diverse behaviors, transfers across embodiments, and can even be controlled live like a video game. This is InterPrior, a scalable generative motor controller for physics-based human-object interactions, one for all demonstrated capabilities. InterPrior moves by looking briefly into the future, conditioning on a sparse preview of the human or object target, and naturally drives the interaction toward those future configurations.

Beyond single-frame targets, InterPrior can also follow dynamic, time-evolving human or object trajectories.

InterPrior can meet the contact target and completes the interaction, all without any explicit grasp planning.

InterPrior enables natural failure recovery behaviors. When the human is perturbed or begins to fall, it adapts, regains stability, and continues pursuing the task. Object affordances vary widely. Some objects are small, awkwardly shaped or positioned. In this example, the human's initial grasp attempt fails. However, instead of collapsing, InterPrior attempts a regrasp to succeed. These regrasping behaviors are not manually programmed, they naturally arise from the learned prior. Here we show the full regrasp sequence, illustrating how InterPrior handles perturbations and out-of-distribution transitions.

Real human-object interactions are not always linear. Goals change, sometimes unpredictably. To test responsiveness, we randomly perturb the future goal at arbitrary moments. InterPrior immediately adapts the action and transitions smoothly toward the new objective. This capability demonstrates that InterPrior does not overfit to fixed task scripts, it can flexibly replan under shifting intentions.

Given the same target configuration, humans may choose different strategies depending on context, momentum, or subtle environmental cues. Our framework captures this diversity. Even when the task goal is identical, the agent produces multiple valid yet distinct interaction trajectories.

Compared to baseline method, InterPrior maintains stable motion and reliable contact behaviors.

Given InterPrior is trained at scale, it generalizes to previously unseen objects and interaction modes. InterPrior also supports human interactions with multiple objects, without requiring any task-specific training.

Here, we demonstrate sim-to-sim transfer with InterPrior, from Isaac Gym training to MuJoCo inference, highlighting its potential for real-world deployment.

Finally, we showcase interactive control. The user provides high-level directional inputs, much like controlling a video game character, while InterPrior interprets these signals in the physics simulation.
