# Hyperbolic Busemann Neural Networks

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38369

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi, I'm Zihong Chen. I'm here to present our CVPR paper, Hierarchical Boosted Man Neural Network. So in this work we introduce a new framework by boosted function to build the hierarchical neural network. So the hierarchical space which is a non-negative curved manifolds. It has true power in
in task which have hierarchical structures. So previous work have shown that they can do deep learning things on such space for hierarchical task. So basic thing is to how to do deep learning over this now Euclidean space. We cannot use the Euclidean networks, we should have a book of networks. So so we we use the
We use the ideas from the metric geometry called Boothman function and its level set. So here is the definition. An interesting thing is that the Boothman function generalizes the inner product which is shown here. So in Euclidean space it is reduced to the inner product.
And secondly, we have the corresponding expression for the Busemann function for over hyperbolic space such as Poincaré ball and the Lorentz space. And then this table summarizes how Busemann function generalizes Euclidean series.
So an interesting finding that a Euclidean network there are many layers or basic units are based on the inner product or hyperplane. So which means that we can use the Boosted function and the HoloSphere to do deep learning over hyperbolic space.
So first we focus on the classifier which is called Euclidean Multinomial Logistic Regression or more familiarly it is composed of the fully connected layer and the softmax. And if we write it elementwise we can find the inner product inside the formulation so which means that we can use the Boosman function to replace the inner product and then get the Boosman MLR.
Another interesting thing is that the Euclidean MUR can be interpreted by the point-to-hyperplane distance. And parallelly or similarly, the Busman MUR can be interpreted by the point-to -horosphere distance.
And if we can find the point to hold a fair distance and also the final expression, share the similar expression with the Euclidean things. So here is the two things how our BMR generates the Euclidean MLR.
And the next thing is to do the FC layer. To do the fully connected layer, we find that the right-hand side is just similar as the M_ r. We just need to the f uh solve the left left-hand side. And the left-hand side is equal to the certain point to hyperplane distance. And to do it in the hyperwork space, we only solve need to solve the point hyperplane distance and uh
And it puts the Boostman function in the right -hand side. So this is how we get the harmonic version of Boostman fully connected here. And in the paper we also consider the activation and the biasing.
So these two tables compare our Bose-Mannequin and the Bose-Mannequin with previous hyperbolic variant layers. We find that our layers have several merits such as compact parameters, batch efficiencies or comparable complexities.
And we did experiments on different tasks. So the first set of tasks is to verify our MRR. We compare with the previous hyperbolic MRR on different kind of tasks. The first is image classification, and the second is general sequence learning, and third is graph learning. We can find that our MRR has shown better performance than the previous.
robotic everyone and a second set of experiment up for experimenting for verifying our fully connected year we compare our Bozeman FC the air with previous FC the air also in most of the case of a Bozeman function shown better performing so that's all thanks
