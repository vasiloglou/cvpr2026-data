# MuKV: Multi-Grained KV Cache Compression for Long Streaming Video Question-Answering

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39020

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, my name is Xiao Jun Bing. I'm glad to present our CVPR work MarkV, which is a multi-grained KVCache compression for non-streaming video question answering.
So given a lab radio stream, either a third-person view or a first -person view, streaming VQA aims to answer user questions triggered at any time by assessing the available visual content so far. The task is challenging because the visual token count grows linearly with video length, which will quickly exceed the LLM context window.
So to tackle such challenge, existing approach either extends the context window or store three captions to reduce memory redundancy.
QE catch approach effectively accelerates online LRM inference, but existing approaches stores every frame per second, so this creates massive storage redundancy that will cut both retrieval and QE quality and also influence efficiency.
Although 3D variational attention allows fear to capture fine-grained region details within frames and temporal dynamics across frames, in this paper we follow the KiwiCATS approach because of its higher efficiency, but we additionally address the existing limitations by proposing multi-grained KiwiCATS compression.
and then semi-hierarchical retriever machineism. So here's a system overview of our Markov retriever work. It majorly comprises two modules. The first is on the list of the figure which is
An offline memory to compactly store multi-grid KV with repetitions. The other module is an omni-retriever and a QA module that retrieves the most relevant KV caches for answer decoding.
So for multigrained keyphrase unlike previous efforts which process video at a thin level, we accumulate several frames and process at a segment level. Specifically for each segment we extract three kinds of representations at different granularities such as segment level, frame level and patch level.
Then for each token at a granularity, we obtain two important signals, which are self-attention and frequency. Here self-attention reflects a token's asymmatic importance as it is learned during pre-training, but we find that it has positional bias, which means that we the earlier tokens consistently receive higher scores regardless of the reader count.
contents. Therefore, we additionally introduce a frequent signal as a content-specific importance indicator. The final token importance is jointly determined by the two kinds of signals and the top-k tokens are of higher importance are retained. We set different completion ratios for key weakness at different granularities.
When a question posed, Markovian first cross-modal retrieval to top two KG, KV blocks as each stick granularity in parallel, then it will rank the KV block at the frame level and patch level according to the aggregated top K segment level key representations. So here KG is a granularity specific.
about the methods. Finally, marketing with the next top key GQV block at each granularity to load into LRA along with the question for answer generation.
Our experiments show that with the scenes of offline memory, Markovian reduced influence token by near 30% while significantly improving query accuracy across our benchmarks. The good performance also generalizes to offline non -bidirectional benchmarks and others still on strong backbone such as the QWIN3 VLA.
Our motor vibrations of multi-grain KVCache and dual circular compression show that the three granular representations give the best results. Also, our dual circular compression at a ratio of 2 out of 3 gives the best performance.
Here we summarize some key takeaway messages. First, frequency signal effectively calibrates the positional bias of self -attention and effectively boosts the final results. Second, the benefits of our key-request compression get enhanced as the radio length improves. Third, segment-level key-request attention outperforms free-level and patch-level ones.
Thanks for long reader understanding. Suddenly our method outperformed on counting tasks because our QE compression preserves global semantics but may discard the token-level precision needed for exact counting. So here we summarize the core contributions and thanks for listening. Please read our paper for more details.
Thank you.
