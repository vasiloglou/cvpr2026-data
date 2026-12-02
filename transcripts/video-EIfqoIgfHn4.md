# ERMoE: Eigen-Reparameterized Mixture-of-Experts for Stable Routing and Interpretable Specialization

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38590

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi everyone. I'm Andrew Chen and I'm very delighted to present our ERMoE, Eigen-Reparameterized Mixture-of-Experts for stable routing and inter-protocol specialization.

Okay. Um so what is intuition of of ERMoE? First, we could say that there's a lot of limitation of the traditional sparse MoE, like for example, the for experts, the rich will get richer. Uh when router will choose a bias slightly better expert at the first time and it will choose that expert like rely on that expert from time to time. So the expert will get richer, which is not what we want because we want more experts to see the input tokens and to have a better load balancing. So it's kind of the they don't know the geometric meaning.

So for uh this, we propose the eigen-basis routing. So this is a router with my feature expert alignment in a learned eigen-basis within the eigen-basis score. Okay. Let's get deep into it. So this is the overview of our method. Uh we just put the image into patches and goes to the tokenized and dense layers. Then it goes to the router. In inside the router, we have we compute the eigen-basis score, which we put input tokens reparameterized that to the eigen-basis, also the attention weights of each experts and compute the cosine similarity for uh those two matrices and the score is what we call the eigen-basis score.

So this score could show that the how alignment the input token and the expert weights are. And within that, we kind of doing a refined expert selection technique. It's a refined top-k. It when the eigen-basis score is larger than the threshold, then we could accept the the top-k of those uh ones. So we also have the the losses for the task loss plus uh each orthogonal loss for each expert.

And these are some results on different benchmarks for us. First is for classification result. Uh we trained and test on ImageNet and at the top table show that we uh we achieved the SOTA among all the state-of-art models. And also we did five-shot and 10-shot uh training and and testing. Like we just we added a linear probe, like kind of a linear classifier to the trained weight of the ImageNet and to the five or to the five 10 classes 100 class per 700. And we do the linear probe stuff and just to train for five epochs or 10 epochs for each. And you could say that we're still doing pretty good.

And we have some results for uh image retrieval. Um so we tested on COCO and Flickr30k, these two data set. Although we are not showing so good on the text-to-image results because I think that that's mainly because uh we're not training the text encoder, we're just using our ERMoE as image encoder because our ERMoE was designed for image classification task. Right. But uh from the image-to-text retrieval, we could see that we are uh pretty good uh doing this.

Also, we've done something on brain age prediction. Uh I kind of we trained some specific experts, uh original experts, uh for example, the white matter and gray matter, like uh they have specific experts trained and put that into as an expert in ERMoE and we're using eigen-basis router to uh more aligned each patch, MR patch to uh each specific experts. So from the the results shown on ADNI, we could see that uh our model has achieved the best MAE.

I also analyze the load balancing. Um for example, for expert activities, we we show the expert activation during the training. Uh you could see that uh when the layers go deeper, a orthogonal like better alignment, ERMoE almost the flat line. So meaning most experts see the uh the input token fairly.

Okay. Uh so this is our current work that we propose the novel MoE network, so this release the load balancing problem and could achieve significant performance gain on various benchmarks as we shown before. So in the future, we want to extend our ERMoE to real multi-modal architecture and to a multi-modal task like that. So thank you.
