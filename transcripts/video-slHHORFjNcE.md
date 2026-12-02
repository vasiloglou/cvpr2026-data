# DFD-HR: Generalizable Deepfake Detection via Hierarchical Routing Learning

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/36871

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi, thanks for stopping by. I'm Jia Mo Sun from Tencent Youtu Lab. Our poster is DFD-HR Generative Defect Detection via Hierarchical Routing Learning. Background motivation. Defect detection aims to protect facial privacy from digital editing.
The classic pain point is that detectors easily overfit to foreground specific artefacts, and therefore generalize poorly to unseen manipulation. Recently, the field has moved to vision-foundation models, with P_F_T, but fewer parameters does not automatically mean better parameters, if the chosen features are sub-optimal.
So we look inside the v f m features, and observe two asymmetric properties. These are summarised in figure one on the poster. One, cross layer asymmetry. Different layers encode different semantic abstractions, and real and fake samples need them asymmetrically.
Real samples converge fast at shadow layers, while fake samples are progressively uncovered at deeper layers. Tube-intra-layer noise. Within the same layer, only some tokens carry foreground cues, many come from background or non-face regions, and behave like spurious tokens.
These are the red regions in figure one A_ These two observations directly motivate our design, root at both the layer level and the token level. Method. Our framework is D_F_D_H_R_ the first hierarchical routing detector for D_F_D_ It has two branches. The original image branch produce a global C_R_S_ query.
The split image branch carries the routing map modules. Inside the last few transformer layers, we activate three routing components sequentially. Module one, E_L_P_ E_L_P_ routes as a layer level. A tiny layer jatch looks as a C_R_S_ token of layer I_
And the Gumbel sigmoid produces a hard zero or one decision. If p equals zero, the samples gives a layer. So easy real samples exit early and hard fake samples flow deeper, exactly matching observation one. Module two.
Tokens selection. T_S_ roots as the token level. A token judge scores every token. We keep the top K. The crucial trick is the supervision. We use a global CRS query as the phase region prior, compute its cosine similarity with every token, and apply a Spiemann rank loss between the token judge scores and the cosine ranks.
This push is a token judge to keep phase-relevant tokens and discard spurious red ones in Fig. one. Module three: Token-level expert routing. Finally, ER turns each routing layer into a mixture of adapt adapters, inserted after attention and M_L_P_ Module four: Multi-scale fusion.
Once the two branches finish routing, AMI-SIF bridge is the two branches, a learnable query token does cross attention over the speech features, and the results is concatenated with the global CRS query for classification. The total loss is just classification and the rank loss. Experiments. We follow defect settings. Our proposed DFDH are outperforming existing methods.
Ablations also confirm that every module helps. Conclusion to wrap up. Fewer parameters is not the same as better parameters. The FDHR answers this with hierarchical routing, early layer pruning as a layer level, token selection and expert routing as a token level.
The result is consistent generalization against across data set manipulations and the backbones. Code, paper and the project page are available. Thanks. Happy to take question.
