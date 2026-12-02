# Cluster-Aware Neural Collapse Prompt Tuning for Long-Tailed Generalization of Vision-Language Models

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38807

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, today I will introduce our work, class.
Here are aware we will collapse from turn in for long tail the generalization of vision language models. The goal is to adapt it to pretended vision language models such as clip to class imbalanced data sets. We want to improve tile class recognition, but we also want to keep the strong generalization ability of the pretended model.
From turning is efficient because it only learns a small number of prompt tokens. Though the imagine encoder and text encoder remain frozen. However, it also makes it sensitive to class imbalance.
Head class have many symbols, so they dominate the optimization. Tail classes have only a few symbols, so their prototypes are weak and the misclassification is borderless and small. The key question is how can we improve tail class discriminability without damaging the
Semantic structure blended by the pre-trained language model. Recent methods using neural collapse to increase collapse decoration. A common idea is to push all texture prototypes into into
a global EDF structure. So every part of classes has a similar angle. This improves margins, but it also has two problems. First, it can flatten the schematic, then the backflip. This semantically related classes should stay closer than unrelated ones.
Second, ETF controls relative angles but not absolute observations, so different than many coverage to different rotations are method to keep the global semantic structure and apply stronger construction only inside the local semantic neighborhoods.
CPT has two parts: the first part is clustering environment -based structuring. We try to frozen texture features from the pretrained VLM and the clustered one. These clusters capture the semantic structure of the original model. During training, each class keeps its cluster assignment. The second part is density driving is pre-made.
ability of massless without being prone neural networks globally, instead they recognize the geometry inside each cluster. This improves local separation while preserving the global geometric optimization.
Inside each cluster, CPT used the serial logic versus the text-rich ETF separation loss separates textual prototypes within the same cluster.
Cluster seems to increase local clustering margins, which is important for cloud clusters that are close to head clusters. Second, the cluster-wise recoverages both pose image features towards cross-boundary texture prototypes. This reduces intra-class separate and improves text-image alignment.
Third, the rotation stepization allows anchors each learnable texture prototype to its frozen pre-trained prototype. This removes unstable global recognition and improves reproducibility across random set.
We evaluate CPT on 11 image classification datasets. We test based two neural generalization, cross dataset transfer and domain generalization. This slide shows the most imbalanced settings.
is 0 .06. In all three CPT improved average results compared with the best baseline, they gain a larger and in base to new and cross-precise transfer.
L_C_P_T_ also remains strong in domain generalization. The evaluation study confirms that each of the three losses contributes to the final model and that the full objective gives the best result.
To conclude CPT improves long-tailed object recognition for vision language models. The key idea is to use class -aware neural collapse instead of forcing all classes into one global ETF structure. CPT embraces the global semantic geometry and improves separation and inside local semantics.
Computer clusters give a better L class's discriminability, stronger generalization and a more stable training. Thank you.
