# DC-Merge: Improving Model Merging with Directional Consistency

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38804

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

So, the first one is the model merging, which is combining many experts into one. Fine-tuning produces many specialized experts, but storing them all is expensive. Data-free model merging, which is the task arithmetic, is defined as the delta W equals W minus W0. The question is, what property must merging actually preserve?

Our key insight is that it's the direction, not the energy. This is a comparison of cross-task transferability before and after balancing the energy distribution. The energy-balanced task vectors strengthen multi-task capabilities. The energy distribution stays high, so each task's capabilities are almost retained, and the model is almost fully retained.

DirSim closely correlates with performance. The perturbation only leads to performance collapse, while the energy perturbation only leads to stable performance. Projecting the DirSim correlates strongly with task-wise performance.

DC-Merge, which is directional-consistent model merging, fixes this with a three-step pipeline.

Scales to vision-language models, MM-MergeBench. LLaVA-1.5-7B as backbone, 8 tasks, Lora fine-tuned, and 4 unseen tasks. We report absolute accuracies. DC-Merge leads on both seen and unseen tasks. Strong generalization capabilities beyond the merged tasks. DC-Merge, compared to other methods, leads all.
