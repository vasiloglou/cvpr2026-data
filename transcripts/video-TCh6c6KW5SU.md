# Learning Mutual View Information Graph for Adaptive Adversarial Collaborative Perception

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37883

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi everyone, welcome to today's presentation at CVPR 2026. My name is Yihang Tao and coming from City University of Hong Kong. The title of today's presentation is Learning Mutual Viewing Information Graph for Adaptive Adversarial Collaborative Perception.

So first I will give a basic background of collaborative perception system. Actually, this is very useful by sharing information across multiple vehicles because it can overcome the occlusion issues and extend the perception range beyond a single vehicle.

However, this collaboration system also creates a security risk. If one CAV, that means connected and autonomous vehicle, is compromised, it can send perturbed feature maps to the victim and cause false or missing objects after fusion. So the same communication that improves perception can also become an attack surface.

This table compares existing attack methods. Previous methods may be effective in some places, but they usually do not optimize both the stealthy timing and the attack region together. Our MVG attack is designed to be more adaptive, more targeted, and more effective across different defenses.

The limitation of existing works are mainly two-fold. First, they do not systematically decide when and where to attack. Second, they do not fully exploit the confidence information already revealed in shared features or occupancy maps exchanged among multiple vehicles.

So before introducing our methodology, we first give a problem formulation. The process is like this. First, each CAV encodes its raw observation into an intermediate feature map, and the ego vehicle will fuse all received features for perception. A malicious CAV adds perturbation to its transmitted feature maps and optimizes the perturbation to maximize the attack under stealth constraints.

So our core idea is to model the vulnerability of collaborative perception with a unified Mutual Viewing Information Graph, or MVIG. We first collect the historical collaboration data from multiple CAVs and convert them into a temporal graph, where each node represents a vehicle's observation state and each edge captures mutual viewing relationships through occupancy consistency and uncertainty. Then we use a neural network called MVIGNet that learns the temporal evolution of these graphs and predicts a fabrication risk map for future frames. Guided by this fabrication risk map, we perform entropy-aware vulnerability search to find attack regions that have both effective and difficult for defenders to verify. After selecting the target region, we optimize the feature perturbation with PGD algorithm. And finally, to support persistent attacks, we propagate and adjust the attack mask across consecutive frames, so the fabricated objects remain temporally consistent while reducing the chance of detection.

Now let me move to the results. In the single-frame setting, MVIG consistently achieves lower defensive success rates than previous baselines. The most significant gain is under CAD, showing that MVIG can better exploit vulnerable regions across different defensive settings.

We also evaluate persistent multi-frame attacks. In this more challenging setting, MVIG remains more effective than BAS and RC, especially against CAD. This shows that temporal vulnerability modeling is important for making attacks both durable and stealthy.

The AUC curves support the same conclusion. Across different thresholds, MVIG is generally harder to separate from benign messages. In other words, the attack stays stealthy over a broad detection range, not only at one operating point.

The ablation study explains why the method works. A larger impact zoom gives MVIG more flexibility to find vulnerable regions, and the continuation threshold helps decide when to stop the attack. Together, these two components improve both attack success and stealthiness.

Here we show qualitative single-frame examples. The predicted risk maps highlight vulnerable regions around the victim, and the spoofing or removal results are placed in plausible positions. This makes the fabricated results look more consistent with naturally uncertain multi-view inputs.

In the multi-frame case, MVIG produces smoother and more stable attack trajectories than other methods. It can also stop early when the future attack probability becomes low, which reduces unnecessary exposure and helps evade temporal detection.

This feature map comparison further illustrates the difference. Basic attacks change a larger area, while MVIG concentrates the perturbation in a much smaller and more targeted region. This makes our attack more stealthy while preserving strong attack performance.

Our current work still has some limitations for the removal attacks, and its effectiveness is bounded by the benign CAVs' joint coverage ratio, which we leave for future work.
