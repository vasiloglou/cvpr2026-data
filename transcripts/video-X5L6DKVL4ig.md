# Attribution-Guided Model Rectification of Unreliable Neural Network Behaviors

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38432

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi everyone. I'm Peiru from the University of Melbourne. Today, I will present our recent work, Attribution-Guided Model Rectification of Unreliable Neural Network Behaviors.

Neural networks may rely on non-robust cues when making decisions. And for example, a backdoor trigger can cause target misclassification, a spurious patches can create a shortcut correction, and an irrelevant artifact can leak into the model's decisions. Once such unreliable behavior is found, existing correction methods usually require manual data cleaning, model retraining, or fine-tuning. This produces are expensive and may also degrade model accuracy.

This motivates our question, can we directly rectify unreliable behavior in a deployed model using only a small number of linked samples?

In our work, we explore this possibility of using model editing to correct model's behavior. And for a convolutional layer mapping input features to output feature, we can view this convolutional layer as an associative memory. Considering a set of key-value pairs, convolutional layer can uniquely map the input feature to output feature through model weights.

And in addition, each location of input feature can be viewed as an semantic concept. Thus, the convolutional layer can map a key of concept to its activations. Rectify model editing aims to edit this concept by associating a key with a new value, and it can be formed as a latest squares problem that creates a new key-value associate memories and preserves established key-value associations. In our work, we use this editing mechanism for rectification. The goal is not to inject new knowledge, but to redirect corrupted features towards the clean decision pathway.

Now, I explain why rectification is different from standard editing. Standard editing may disturb existing mappings and often needs many clean samples. Here, we use a corrupted input and its clean counterpart. The corrupted input gives the unreliable cue, and the clean input gives the behavior we want to recover. So the edit simply redirects the corrupted pathway to the clean decision pathway. However, layer selection is still matters. The best layer to edit can vary across unreliable behaviors, which motivates our dynamic localization method.

Therefore, we propose a dynamic model editing framework enabling dynamic adjustment of the layer during the editing process. Given a clean input sample and the corrupted sample, the two models use predictions through two distinctive pathway. The prediction change is then attributed to features in different internal layers. Then we will map the attribution to focus on the editable information to identify a layer responsible for the model's unreliable behavior.

After locating this layer, require model editing is applied to correct its key-value association. Enabling the remapping of the key from the corrupted sample to the value derived from the clean sample. Thus, we can correct the model unreliable behavior to align the behavior on clean sample.

And given a clean sample, the benign model can correctly classify this image and attribute the prediction. However, this model will misclassify the sample attached with the backdoor trigger as the poison label. Our method can effectively correct model's behavior to restore the prediction and attributions.

For quantitative results, we first study the efficacy in defending neurotrodens. Specifically, we start the trade-off between correction strengths, sample size, and accuracy degradation. And we can observe that our approach demonstrates excellent performance with the requirement of only a single clean sample.

We also evaluate our method on feature leakage using BlockMNIST. In this dataset, each digital image contains an additional uninformative non-block. A reliable model should focus on the digital region, but the benign model assigns predictive evidence to the non-block. And after rectification, the attribution shifts back to the digital region.

And moreover, we also conduct experiments on the real-world scenarios of skin analysis using the ISIC dataset. In this dataset, the original samples are partially cluted with the spurious patches, and the model trained on this dataset will cause it incorrectly rely on those colored patches to make predictions. And the evaluation results show that our method can also effectively mitigate this spurious correlation on this real-world application.

And there are some attribution maps for visual inspection.

Thank you for listening.
