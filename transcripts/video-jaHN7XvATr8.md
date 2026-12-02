# Dynamic Token Reweighting for Robust Vision-Language Models

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37027

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, my name is Tianju Zhang. Today I'm going to present our paper, Dynamic Token Reweighting for Robust Vision Language Models. Our work is built on the idea of stereo features with last token activations for large language models. There are quite a few known steerable directions such as sentiment, truthfulness and refusal.
Finding a direction from last token activations start by building contrastive prompt sets such as harmful text versus benign texts, and then we run the model and extract the last token activation of each set, and then we compute the average activations within each set. To find a direction, we compute the difference between the two.
difference between the mean of each set. Once we have this steering direction we can steer the model behavior. For example if we want to encourage a behavior such as sentiment a positive sentiment we can add into that direction.
Or, if we would like to discourage certain behavior, such as we want the model to be less refusal, we can ablate into that direction. Our work extend this idea into vision language models. More specifically, we would like to defend vision language models against multi-modal jailbreak attacks.
Those type of gibberish attacks different from text-based gibberish attacks have two parts: images and text inputs. When looking at image or text input individually they might seem benign on their own however when we combine them together they form a harmful instruction and that's
essentially how those jailbreak attacks are trying to trick the model into responding to their harmful requests. Building on this idea, we started our exploratory study and we found out that in addition to the refusal direction between the harmful and harmless texts
By adding an image to the multimodal input, we are essentially moving the overall activations or embeddings of the multimodal input into a different direction which is essentially perpendicular to the refuser direction. In other words, adding an image to the input for
Pull the embeddings into different directions, hence move it out of the refusal zone, then consequently making the model answering those harmful request again. With that finding, we propose our method called dynamic token reweighting.
To start with, we still pre-compute the refusal direction with harmful versus harmless text prompts. Then we add a scaling vector alpha to each of the visual tokens. We then optimize this alpha with a loss function. This loss function comprises two terms.
a safety term which push the activations back towards the refusal direction and a utility term which essentially preserve the benign performance of the model. The high-level idea of this lost term is that we would like to move the overall activations
along theRefusalDirection and then push the activations back into the RefusalZone while making the overall activations stable or move minimally in other directions other than the RefusalDirection. By adding this ReweightedAlpha, we can successfully make the model
refuse those jailbreak queries while inducing minimal change in activations when facing benign queries. Here's our result for attack robustness. As we can see here,
Our method consistently outperform or matches the baselines across different jailbreak benchmarks such as Haze, MN face safety bench and jailbreak V. And here's also the benign performance results as we can see here.
Our method maximally retain the benign task performance, achieving the best safety utility trade-off among all other defenses in different benign behaviors such as OCR, math, and spatial awareness, etc. Thank you for listening. Please feel free to contact me for any questions.
