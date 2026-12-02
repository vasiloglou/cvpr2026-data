# Shoe Style-Invariant and Ground-Aware Learning for Dense Foot Contact Estimation

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39209

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Good morning. This is Daniel Seo-jeong from Seoul National University, and I will present my CBPR 2026 paper, Shoe Style Invariant and Ground Aware Learning for Dense Foot Contact Estimation. Humans interact with the world through their feet. Humans usually depend on their feet to move and balance with the surrounding environment.
Nevertheless, no existing method focuses on building effective foot contact estimation model. Our task is to predict from a single RGB image of a foot to predict a dense foot contact estimation.
However, there are several limitations of the previous method. The first limitation is that there is no dedicated foot contact model. All methods such as HOSA, Bistro, and Deco predict dense contact in human body model defined in SMPL and SMPLX.
The second limitation is that there is no large scale and diverse training for foot contact. All methods are trained only for human scene interaction and the number of data sets used for training is very limited.
And inherently for the foot contact, there are two major problems. The first problem is that there are diverse shoe styles. Unlike human hand, human foot is covered in shoes, which possess diverse styles. This makes it challenging to train a model that is generalizable across different shoe styles.
The second problem is that the ground, which is often contacted with the foot, has monotonous appearance. Grounds often have a visually monotonous appearance with minimal variation in color and texture. This makes it difficult to extract informative features with regular image encoders.
So we present FECO, which has a dedicated foot contact model. Our FECO dedicates on predicting dense foot contact from just a single image. The system consists of two folds. The first is shoe style invariant learning and the second is ground aware learning.
Also, we are training our FICO with large-scale dense foot contact data set. FICO is trained on large -scale data set which composes of 10 data sets. FICO is trained on diapers, foot interaction, including foot object interaction, foot ground interaction, and foot body interaction. We propose coffee data set that we manually annotated for joint level foot contact for...
For samples in open pose is the variety and action and MPII data set
And our third method is shoe style content randomization. We utilize such random shoe images from UT Zappas 50k dataset to extract random shoe style. The random shoe style is injected to fecal model to generate shoe style invariant feature.
Then, we also do adversarial training that is conducted to make sure that each feature of a FICO model does not contain any style bias. Our fourth method is ground -aware learning.
Additional to the shoe style invariant learning, ground or learning we supervise with pixel height map and ground normal, which are ground over representations, to learn ground feature that is useful for predicting accurate ground over dance foot contact. The results of our FICO on dance foot contact estimations are as follows.
In the end, FICO consistently outperforms existing methods on dense foot contact estimation with huge gap of improvement in precision by 50%, recall by 20%, F1 score by 41%. To conclude, we propose FICO, the first method trained for dense foot contact estimation on large-scale data set.
which achieves substantial performance gains across diverse contact scenarios. We discovered two inherent problems in dense foot contact estimation and proposed shoe style invariant randomization and ground-aware learning. Thank you for listening to our presentation, and we hope to see you at the CBPR.
