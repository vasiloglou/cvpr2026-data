# Eliminate Distance Differences Induced by Backdoor Attacks: Layer-Selective Training and Clipping to Mask Backdoor Model

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39430

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone. We are very pleased to share our paper, Eliminate Distance Differences Induced by Backdoor Attacks, Layer Selective Training and Clipping to Mask Backdoor Models. First, is the background section. This slide presents the key issue of our work. Federated Learning enables privacy-preserving distributed training, where clients collaboratively train a model without sharing raw data. However, federated learning is vulnerable to stealthy and high-impact backdoor attacks. In such attacks, the global model can still perform well on clean samples, but misclassify triggered samples into the attacker's target label. Existing distance-based defenses try to detect compromised models by measuring the distance between client updates and normal model updates. If the malicious update shows a clear distance bias, it can be detected in time. Now, the key question is, can attackers suppress this distance bias while still maintaining a high attack success rate?

This slide explains our motivation. We first observe that backdoor attacks usually introduce clear distance discrepancies between the backdoor model and the clean model. As shown in the main figure, after the attack begins, the malicious clients show noticeable distance changes, which makes them detectable by existing distance-based defenses. However, this also motivates a stronger and more covert attack. If attackers can eliminate these distance discrepancies, the backdoor model may become very close to the clean model in parameter space. As shown in the green box, our method suppresses the distance bias, making malicious and benign updates almost indistinguishable. In this case, existing defense mechanisms may fail to detect the attack, even though the model can still maintain strong backdoor behavior.

Next is the method section. This slide presents the main idea of our method. Our key observation is that, in a federated learning model, not all neural network layers contribute equally to backdoor attacks. If the attacker poisons the entire model, it will introduce a significant distance difference, making the malicious update easier to detect. Therefore, our strategy is to make the attack more selective and stealthy. First, we identify the sensitive layers that are more related to the backdoor behavior. Second, we limit the poisoning scope to only these important layers. Third, we constrain the update magnitude to reduce abnormal distance changes. Finally, we prune normal layers to further remove unnecessary deviations.

We propose LaySelFL, a layer selective federated backdoor attack method, comprising three steps: sensitive layer identification, targeted training and constrained training, and targeted clipping. For sensitive layer identification, we calculate the parameter differences between the clean model and the backdoor model for each layer during the training process, using the clean model as a reference. Then calculate the average difference between each layer of the clean model and the backdoor model, serving as a dynamic score. And calculate the difference for each layer of the convergence model, serving as a comparison score. Finally, the comprehensive dynamic score and comparative score are combined to serve as the final score, and the Top-K algorithm is utilized to select the sensitive layer.

Although poisoning only sensitive layers can reduce the distance discrepancy, some difference from the clean model still remains. Therefore, we further refine the training process. First, we use alternating training to reduce the number of layers affected by the backdoor attack. Second, we apply targeted training, where only selected sensitive layers are updated, while other normal layers are kept unchanged. This helps localize the backdoor effect. Third, we introduce constrained training. As shown in the loss function, besides the normal training loss, we add a regularization term to constrain the selected layers from deviating too much from the clean model.

In targeted clipping part, by pruning the updates of the standard layers, we conceal the distance discrepancy of the backdoor attack layer, thereby rendering the overall backdoor model indistinguishable from a clean model.

This is the whole algorithm. Next is the experimental results section. These are experiment settings.

These are the results of the overall comparative experiments. LaySelFL significantly enhanced the stealth of backdoor attacks while maintaining robust attack performance. Powered by LaySelFL, overall attack effectiveness improved by 25%. Out of a total of 60 cases, 15 successfully bypassed existing defense mechanisms.

We tested the effectiveness of different modules. The ASR of the Sleep+CT module is lower than that of Sleep+CT+TC, validating the effectiveness of the TC module. Although the Sleep+TC module achieved a higher ASR, it resulted in significant distance discrepancies that led to detection.

We examine the attack performance of LaySelFL under different numbers of sensitive layers. As the number of sensitive layers increases, the ASR shows an upward trend. This is because expanding the number of attack-involved layers amplifies the influence of the trigger across the model.

We evaluate the performance of LaySelFL with varying numbers of adversaries. As the number of attackers increases, the ASR of LaySelFL exhibits an increasing trend.

The figure shows the sensitive scores with a BadNet backdoor attack on CIFAR-10. In ResNet-18, the convolutional layers exhibit markedly higher sensitivity scores. In EfficientNet, the weight layers within the feature extraction blocks exhibit higher sensitivity scores.

We examine the effectiveness of LaySelFL with varying degrees of data distribution. As the degree of non-IID decreases, the ASR of LaySelFL increases accordingly.

That's all. Thank you.
