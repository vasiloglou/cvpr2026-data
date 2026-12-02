# FE2E: From Editor to Dense Geometry Estimator

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37555

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone. Today I'm going to introduce my work that has been submitted and accepted to CVPR 2026, FE2E: From Editor to Dense Geometry Estimator. This paper is fully open-sourced at the link below. For those who need it, the code and weights are all in this link, so feel free to take them. This paper actually does a dense geometry estimation task. So-called dense geometry estimation is, to put it simply, still depth estimation, but I also added surface normal estimation on top of it. It's actually estimating the orientation of each surface. Now, we can see here that the current model, whether it's for colors that are relatively vibrant, or for those with low visibility, this is our method name, or for colors that are relatively close and mixed, it can distinguish them quite well, and its zero-shot capability is also very strong. When I submitted the paper, it was already open-sourced. The repository now has 196 stars, the latest is 196 stars. It was also one of the daily papers on Hugging Face at the time. Then, it was also reposted by many self-media outlets like Zhihu and Xiaohongshu. Even a YouTuber reposted our paper and talked about it. This is the pipeline of our entire paper, from editor to dense geometry estimator, that is, from an editor to an estimator. First, it's definitely an editor. There's an image with an editor, right? Then it goes through VAE to get a latent. When we actually do editing, especially with the DiT architecture, it will concatenate a completely noisy or Gaussian noise, and then go through the iterative denoising of DiT, and finally, we discard the reference image area and gradually denoise from the complete noise to get an edited image. For example, this task is to let the puppy be in an environment full of colorful spheres on the ground. The following is our specific method. Before talking about it, let's talk about it specifically. The motivation for this work is still to start from Marigold. If you have seen my explanation of the NIPS paper, or even the explanation of the previous multimedia paper, you can find that my research on dense geometry estimation is always inseparable from generative models. It also has a very close connection with the classic CVPR 2024 best paper candidate, Marigold. Inside Marigold, it turns a stable diffusion model of a text-to-image into a dense estimation model. But when examining this problem, if you think about it deeply, you will feel there is a problem. When we do reasoning, we give text, and it will take it as a condition, and then start from a complete noise to gradually denoise to get the predicted image. But this input, especially stable diffusion, is not image-based. We are predicting a dense depth. We have to put the input image into it, right? If you don't even put the input image, what kind of dense estimation are you doing? So, how does Marigold do it? It sends both the noise and the RGB image into the encoder. Then, in the subsequent U-Net, it changes its first CNN. For example, originally, it should be a 3xHxW image that goes through VAE and becomes a 4x(H/8)x(W/8) latent. Now, it's 8x(H/8)x(W/8), which means one is the latent of the RGB image, and one is the latent of the noise. Then, it changes the first CNN from receiving 4 channels to receiving 8 channels. Of course, doing it this way has been proven to work. But you can easily think that the SD model has never seen such input. So what should we do? Their approach is to fine-tune. Anyway, I'll concatenate it for you, and then you can also get the information of the RGB image. Now you just need to learn from that RGB image and extract these geometric features. Once extracted, you can generate a good dense estimation result. But when I was thinking about this problem, I felt it wasn't very suitable. We actually have such a model now. It naturally accepts an input image. What model? An editing model. This is actually easy to understand. The editing model needs to get an input, and then output it. So, it first needs to learn the understanding of the original image during the training process. So we thought, can we use an editing model to replace its original generator to do a better fine-tuning? So I first explored it. That is, the same architecture, one is Flux, and the other is Step-1-Edit. The architecture of these two models is the same. The training data is Step-1-Edit, which is fine-tuned on the basis of Flux with a few tens of millions. But Flux uses tens of billions of data, so the few tens of millions we added can be ignored. For such a scenario, we observed that after using dense depth to perform classic fine-tuning on it, it has different epochs and different layers. There are many DiT blocks inside, a total of 38 blocks. We visualized the features of different layers. Then we found a very interesting result. In the early stage of training, it has already, especially in the relatively shallow layers, completely understood the structural information of this image. You can clearly see that it has a very obvious pattern and texture. Compared to this, the generative model doesn't work. The generative model just makes a mess. This is actually easy to understand, because the generative model has never seen such a task. For a model that starts from noise, you require it to perceive a new image you added, which is obviously unreasonable, right? Of course, with the fine-tuning process, it goes to the back, and it does work. It can also learn this kind of thing. But after our research, we found that there is still a gap in the structural features it learned. And this kind of gap cannot be learned in the fine-tuning of the dense estimation or surface normal estimation task with small samples in the later days. So this leads to, you can see the loss curve of the fine-tuning on the right. The orange line is the result of our editing model. The blue line is the result of our generative model. There is a clear difference in training performance at the early starting point. To put it simply, it's because the editing model already possesses the ability to extract features from images. We think this point is very critical. Although it sounds very intuitive, because later, including LoRA, E2E inversion, and many other works are done on Marigold, everyone uses generative models, text-to-image generative models. But we found that doing so is sub-optimal. If we switch it to an editing model and then fine-tune it, its efficiency and starting point will be better, and its final result will also be better. This is the core point of our paper. Now let's look back at the pipeline, and you should have some new insights. We simply put it, it's still an X input, but this X input doesn't need to do any design like the generative model, Marigold, because the editing model itself accepts such an input image. Then, depth and surface normal also go through VAE encoder, and they will get the latent of depth and the latent of surface normal. This is what we use for supervision later. After the DiT denoising, the decoding can complete our dense depth and surface normal estimation task, right? Now you can also see that we seem to have many other improvements, right? Let's talk about them one by one. First, because it's already heavy, I'll just say it directly. This innovation point is indeed from the single-step denoising in LoRA and E2E inversion. But I think it is very valuable in Flow-matching. Because in past work, I'll briefly talk about those LoRA papers. After Marigold, everyone found that because diffusion requires 50 steps of iterative denoising, this is very contrary to the basic requirements of dense estimation. You have to be a little faster. You can't say I give an RGB image, and then you take 10 minutes to estimate a result. That would be cold. Especially for automatic driving scenarios, it's even more so. Then what's the use of being accurate? Later, some people found, can we let it generate directly in one step? One-step generation is also a very popular research direction in the generation field. But generating an RGB image is three channels, while depth is only one channel. Its information is far smaller than an RGB image. So at that time, someone explored it, and surprisingly found that it not only works, but the performance is even better. This is the conclusion under the Stable Diffusion framework. But in Flow-matching, it is completely non-existent. We found that in Flow-matching, we can actually explain this single-step denoising more reasonably. The diffusion-based denoising scheme is not particularly consistent with the basic principles of diffusion. You can't explain why it's better in one step, even if the experiment is so. But in Flow-matching, we explained it. How to explain it? There is a paper, Mean Flow by Kaiming He, which should be considered a big name. If you are a student in the generation field, you should know it. It puts forward a very important point. On the left, the black dot is Gaussian noise, and the right red dot is the image we predict. This figure represents that when constructing Flow-matching, we use Rectified Flow, which is constructing a straight line. That is, we can start from any noise and predict any image. So it draws many starting-to-ending points, which also means that every time it trains, it is actually training in a direction. Each epoch might train on one of the lines. But with so many steps of training, it finally converges to the expectation of all these directions. Finally, in Kaiming He's paper, it is mentioned that after we train it, the average speed it actually produces during training is actually a curve. That is, it has different directions at different time steps. This is actually easy to understand, because at this place, you only need to examine the small piece of the average value above, and later you might need to examine the large piece of the average value. That's roughly the principle. For details, you can read this paper. The model we predict is a very, very fine curve. But when we reason, it's impossible to say that we really do an integral like the Flow-matching algorithm. The integral is an infinitesimal delta t. It's unreasonable for you to do an infinitesimal calculation in this model. So our current approach is usually to use discrete points to fit it. The specific approach is, for example, we use 50 steps of denoising, which is still the path of the curve, but our arrows are equivalent to 50 steps of arrows, which is equivalent to one by one coming over. But you can easily think that there is a problem here. That is, in places with large curvature, look at this place, its speed and the actual curve have a little bit of error. In this process, 50 steps, every step has a little small error. Once it accumulates, wow, this error is very large. In the image generation field, actually, some people are studying it. Everyone found that the more sampling steps, the better. For example, if 50 steps don't work, I sample 100 steps, it might generate a slightly better image. But actually, overall, it is still acceptable in the image generation field. Because the image, when we calculate, it's not that we really need to pixel-wise, you must be equal to 255. If you are equal to 254, it's slightly less white, right? Everyone can accept it. But we can't do it here. Our dense estimation, if you have a slight difference, it will immediately be calculated through the GT, which is directly the prediction and GT subtracted. This error, you will immediately reflect it on the result. So this is not feasible here. I thought, now it's a curve. It changes back and forth with time. So what should we do? Simple, we just make it a straight line. We force it to require a straight line from the start to the end. We require its entire speed from t=1 to t=0, in this process, the direction of its speed cannot change. That is, it is independent of speed and time. We also require its size to be independent of time. So it is a speed from start to finish. We found that our original Flow-matching, everyone knows, it predicts the instantaneous speed, right? Now we just change it to a consistent speed. So everyone can see our right side, the right side. The top one is our most primitive Flow-matching calculation formula. For our predicted speed V, this V is X1 minus X0 divided by t, but t is 1 minus 0, so it just cancels out, which is the X1 minus X0 term. The later part is our network prediction. Our network prediction needs to input a few things. First, the current ZX, which is the reference image of the editor. Then, the later one is ZT1, which is the current predicted depth, the current state. The last one is the current time step t. Now we require it to be independent of t. So our approach is just like I said, we actually just cancel the t here. Look, it's cancelled here. It doesn't even do a uniform calculation for t in front. It now becomes such a formula, which means it only has a relationship with ZX and ZY. And it won't appear as ZTY, it will only appear as Z0Y. Because we only have such a starting point now. Then, we also did an operation here. It was originally from complete noise, so we simplified it to zero noise. This zero noise is actually very abstract, but it's actually very simple, that is, every starting point is zero. So you see, look back at this figure. This part is noisy, and this part is directly zero. It's actually just concatenating a zero-zero tensor, it's that simple. Then the last part, this term and this term are also irrelevant, because this term is all zero. So it only has a relationship with ZX. At that time, someone queried me, saying that your thing is actually not a Flow-matching anymore. I think what he said makes sense. It might not be so much like Flow-matching. But I, I, I, here, I'm not exploring whether it is regression or not, etc. These I think are not very important. First, we ensure that it has a process of error accumulation from a starting point. It becomes a process without error accumulation.
Then, our second step, why do we want to simplify the full generation to zero generation?
Because the full generation, the reason it appears is because image generation needs diversification, right?
Image generation needs diversification.
We don't need diversification here, we just need to be as precise as possible.
And the starting point of diversification will lead to high fitting difficulty.
And if we only start from zero now, the network only needs to learn these gray lines, instead of learning these messy, complex lines.
It's actually just that simple.
Then its derivation is even simpler.
The final prediction result is equal to the full generation plus the integral from zero to one.
But we found here that this term has nothing to do with t, so we can take it out, right?
This is the definite integral formula, one minus zero, it's just this thing.
It's directly equal to F theta Z X.
So, the network actually did a so-called single-step shortcut, directly from here, snap, and we get this.
It's just that simple.
Now, if we look back at this pipeline, you should be able to understand this step and the operation of this step.
Oh, of course, we don't need the T here, and we don't need the instruction either.
I've tried it before, instruction for depth estimation, this task, is actually almost useless.
If you are still interested, you can try it yourself, but my conclusion is like this.
The next one is also very interesting.
The field of depth estimation has been worked on since 2015, and now it's 2026, it's been 11 years.
The performance is really being refreshed.
Many performance metrics for depth estimation tasks are now saturated.
Saturated to what extent?
Its accuracy is related to the quantization method of the data.
It's just that exaggerated.
We now, in general, use FP32 quantization for depth estimation, right?
But now, some advanced models don't use FP32, they directly use BF16.
This is a major trend, you can't reverse this major trend.
If you want to keep up with the most cutting-edge things, you have to use BF16, there's no other way.
But BF16 has a problem, its, this is very subtle.
BF16 refers to representing a number using 16 binary bits.
It represents each bit, and the final result is the value of V.
We simply understand that this BF16 data, the further away from zero, the sparser it is, and the closer to zero, the denser it is.
Roughly, it's this kind of feeling.
So, its sparsest point appears in the range of 0.5 to 1.
I need to say something here, why do we only consider the range between -1 and 1?
Because our VAE is between -1 and 1.
And VAE is the precision of BF16, so you first have to transform it into the space between -1 and 1.
For BF16, if it's greater than 1, it's even sparser.
You can understand that for every doubling, the sparsity decreases by half.
The sparsity degree of 1 to 2 is twice that of 0.5 to 1, and then 2 to 4 is even sparser, and 4 to 8 is even sparser, gradually like this.
This is the basic algorithm of BF16.
If you don't believe it, you can verify this formula yourself.
Then we found that in the range of -1 to 1 of VAE, it's very clever, I think, for those who do generation.
It's just right, just right, its smallest range is exactly 1/256 of its precision.
So, 1/256, your image is 0 to 255, so it just perfectly satisfies this thing.
But when we do depth estimation, it's done.
Depth estimation is done.
The precision of 1/256, this is not something everyone can accept.
For example, I don't accept it. Why?
Our original depth is very long.
For example, the KITTI dataset, the most classic one, 0 to 80 meters.
Now, because VAE only accepts -1 to 1, we have to send the depth into the VAE, right?
To perform latent encoding on it, otherwise we can't monitor this image, right?
So, we are equivalent to having to divide 0 to 80 by 40 times to get to between -1 and 1.
Then this is a problem.
This means that our original depth between -1 and 1 has the worst precision of 1/256.
And you are still dividing by 20 times, and its precision is 1/256.
We found that if we divide directly, that is, if we do it directly, at 0.1 meters and 80 meters, in all places, there will be a 16 cm error.
It might have been 0.16 meters originally, but after quantization, it found it was 0 meters.
That is, nothing.
You can't distinguish between 16 cm and 0 cm.
If you calculate it this way, at 0.1 meters, it's directly 1.6 ABSREL.
Then, no matter how good your training is, it's useless, because your precision quantization has already killed you.
Then we also examined some other things.
For example, in the past, many works liked to use inverse to do it.
They said this disparity, this is done by Lotus.
They said disparity is better than depth.
We found that it doesn't work either.
It doesn't work.
It, although it is very good in the near field, it is very, very good.
In the near field of 0.1 meters, there is only a 0.2 mm error.
But in the far field, its error is too large.
80 meters, 80 meters away, you get a 125-meter error.
It's equivalent to you estimating 80 meters, and it outputs 0 meters, it's the same output.
That doesn't fit.
So, we finally confirmed this set of plans, logarithm.
Logarithm is interesting.
It simply means that this is our depth GT, and we add an E-6 to take the log, and then take the log.
Then we get this Dlog.
Then we normalize it to between 0 and 1, and then transform it to between -1 and 1.
We found that in this case, at 80 meters, it's a 1.4-meter error.
And at 0.1 meters, it's a 1.3 mm error.
Their ABSREL is relatively very low, and we can accept it.
We have a visualization map here.
For example, the one we just mentioned, when we directly quantize, if you enlarge this depth map, you can clearly see that it has layers, layers, layers, layers.
These places are clearly supposed to be continuous, but it clearly shows layers here.
And including what we mentioned before, if we take the inverse, the far field starts to show clear layers, and then at a certain distance, it's completely unclear.
This is the two specific problems we just talked about, a very intuitive display.
Yes, this is our second one.
Now let's look back, it's this place.
We only do depth estimation, the normal actually doesn't involve this problem.
But we think this thing is very important, it's very important.
That is to say, BF16 is an inevitable trend in the future, and maybe FP8 will be used later.
You say our depth estimation field, can it always be limited to FP32?
FP32 has such a large training volume.
Our current models are all tens of gigabytes.
Then who will play with FP32 with you?
Right? It's just such a simple logic.
Even if we really want to play with this FP8 in the future, do we have to think about some more interesting strategies to deal with this decline?
These are all afterthoughts, of course.
Then finally, we also simply did a very small acceleration strategy.
We do depth and normal at the same time.
It will discard the reference image part.
It's not appropriate to discard it.
We reuse it.
We monitor depth on the left and normal on the right.
It's just a monitoring thing, I monitor depth on the left and normal on the right, and that's it.
Then we decode it, and both come out.
It's just that simple.
Okay, then the next is the result.
Here, I think one point is worth paying attention to.
This, you see 62.6M is 60 million training data.
And ours is 71K, which can be said to be close to its, how much is this?
We are 70,000, they are 60 million.
It can be said to be close to 1/1000.
In fact, the actual calculation might be 1/800 of the training volume, and we exceeded it, and it's far exceeded.
This, I think, is still quite exaggerated.
Let's look at the quantitative results first, okay?
We'll talk about the qualitative ones later.
You can see, here, we just introduced this.
There is also one, its some datasets' performance is really amazing.
For example, the ETH3D dataset, its GT quality is very, very high.
I personally feel that like NYUv2 and KITTI, these datasets, because their GT is scanned by LiDAR.
NYUv2, anyway, its GT is very, very unsharp.
Its own GT might have some noise.
So your performance can't be improved, it's not necessarily your model's problem.
It's possible that its own GT noise is there.
So I suggest that everyone should stop blindly brushing these relatively old benchmarks.
It's very likely that you can't improve it just because your model is not overfitted to this dataset.
But the ETH3D dataset's quality is very high, you can go and look at its GT map.
It's also scanned by LiDAR, but its points are very dense.
And it's almost a very sharp result.
So, in this dataset, it drops a lot at once, very much.
Before, you could see they were all at 6.4, 6.1, right?
Then, like 5.9, 5.9, it drops to 0.2.
We directly did it, that is, our ABSREL drop, it's not in the 10th place, it's in the decimal place.
It's to this extent.
Our drop amplitude is 10 times larger than others.
From others' 6.1 to 5.9, we directly did 5.9 to 3.8.
So I think the performance of this model is very, very okay.
Now the model is already open-sourced, you can try it yourself, try it yourself.
Including KITTI.
We just mentioned KITTI, it might have noise.
But now, some models generally believe that it is in this, that is, directly training and testing on KITTI, the model, generally believe that KITTI's noise, it can reach the limit, ABSREL reaches the limit, at least it should be around 5.
So 4, 5, so our previous 7.4 is definitely a model problem, not a GT problem.
We directly did it to 6.6.
Yes, this is already very close to the performance result of training directly on KITTI.
Yes, and including average rank, we are also ahead of the previous ones by a large margin.
Yes, now let's look back at this.
Why is our model so strong?
So we have to visualize it and look at it.
In fact, to put it simply, its detail processing is very, very good.
These might be places that previous models couldn't do.
For example, some things, if you don't look carefully, you can't see them with the naked eye.
That is, this, this place, it can estimate it.
Right?
You see this place, it can estimate it very clearly.
Other models are actually already...
This kind of place, it can estimate, you see its this light, we can estimate it like this.
This is actually still very remarkable.
Including, you see this trash can, its trash can has holes, you can't see it, right?
Can't see it, right? We can see it.
It's still quite interesting, right?
Right?
Then, this side, this delivery box is so dark, right?
Then we not only see it, we can even see the rope.
You, you, you can see it with the naked eye, you can see there's a rope there, right?
You have to zoom in to see it, right?
You shrink it and look, you can't see anything.
So I think this model, many times, its depth perception ability is far beyond humans.
Yes.
Then, let's take normal as an example.
Normal is also very obvious, right?
You see this, the light filament inside.
Then, for example, this, this keyboard, right?
Keyboard, we can see the details of the keyboard.
And the folds of the clothes.
Normally, who would estimate such fine clothes folds for you?
Then it's amazing to estimate it like this.
For example, this.
This is also very obvious, right?
Right? That is, its hand, right?
You see this hand, we directly, these texture details are very clear.
This is also why it can work, why it can surpass others.
As long as you see some GT, it has details in these places, and it can clearly distinguish whether the model has enough prediction to be fine enough, our model can win.
Okay, my report this time, the report to everyone, is over here.
Because I am now basically, I have a work out, and then I will tell everyone one.
It is also possible to let everyone quickly understand what I have done in this work through my explanation, and what we can still do in the future.
Right?
