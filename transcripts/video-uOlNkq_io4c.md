# tttLRM: Test-Time Training for Long Context and Autoregressive 3D Reconstruction

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38483

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi, I am Sean. I am excited to share our CVPR 2026 paper called TKT LRM, Test Time Training for Long Context and Auto-Regressive 3D Reconstruction. This is a joint work of University of Pennsylvania and Adobe Research.
First I would like to give a brief introduction of TTT. Remember that when using attention to generate a new word, we will use the query for all previous words, leading to O(N) complexity for each word. In TTT, we instead use key-value pairs as data to train a fast weight and apply it to the new token so each token only costs O(1).
Our work is based on LAC layers, which is large chunk TTT layers that have large state size and can be able to scale to long context.
Our paper reconstructs 3D representations from a sequence of input images. Prior methods mostly use attention layers, which has quadratic complexity and cannot scaled up and also not support streaming inputs. Latent novel view synthesis models like LVSM has slow rendering speed and lacks controllability and interpretability compared to explicit 3D representations. Our key motivation is to compress inputs into the f***.
to the fast weights of TTT layers and decode to explicit 3D representations when needed. We achieve high resolution, long sequence and online 3D reconstruction in linear complexity.
This is the pipeline of our paper. Given input images and their ray maps, we first project them into tokens and use them to update fast weights. We have another set of tokens from virtual views to query the fast weights and decode into 3D representations. We use LAC blocks so the model has linear complexity and can be scaled to long sequence easily. Here we show our online Gaussian reconstruction from streaming input images.
Here we show our results on feed forward reconstruction of 32 input views, which contains more than half million tokens. We compare our method with optimization-based baselines, and we can surpass them while being much faster.
Thank you for watching. For more details, please refer to our paper and project page.
