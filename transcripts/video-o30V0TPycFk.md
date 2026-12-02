# Rethinking Token Reduction for Large Vision-Language Models

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39815

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone. I am E. Wong from Zhuzhang University. In this video, I will introduce our CVPR 2026 paper, Rethinking Token Reduction for Large Vision Language Models. Large Vision Language Models are very strong at visual understanding, but they usually process thousands of visual tokens for each image.
This leads to high latency and memory cost. Our goal is to reduce visual tokens for multi-turn visual question answering while preserving information that may be needed later in the conversation.
The key challenge is that multi -turn VQA is different from single -turn VQA. In single-turn VQA, the model only answers one question, so token reduction can focus on regions related to that question. In multi-turn VQA, future questions are unknown. A user may first ask about a lighthouse, then ask about the sea, and later ask about the image style.
If we keep tokens only for the first question, important information for later turns may be discarded. Existing methods have clear limitations. Prompt dependent methods, such as Fast v, are biased toward the current prompt.
Prompt agnostic methods can be applied before the dialogue, but they usually rely on heuristic attention scores, which are not reliable enough for unknown future questions. We propose MetaCompreh, a learning-based and prompt-agnostic token compression framework. Our main idea is to view token reduction as a learnable compression mapping.
Both pruning and merging can be described as applying a compression matrix to the visual token sequence. Instead of designing this matrix by hand, we learn it from data. During training, we compare the predictions of the full token model and the compressed token model. The module is trained to minimize their prediction discrepancy with regularization for a compact and stable mapping.
MetaCom Press only uses visual tokens to generate the compression matrix. It does not depend on the text prompt, so the image can be compressed once and reused throughout the dialogue. We also observe that learned retained tokens do not simply follow CLS attention or prompt attention.
High attention is not always high importance, which motivates learning compression directly from data. We evaluate MetaCompress on three multi-turn VQA benchmarks, MTVQA version 2, MDGQA, and SoNVBench, with models including LLaVA 1.5, LAVIN-XT, and intern LMX composer.
At a 90% token reduction rate, MediCompress consistently outperforms strong baselines, including random pruning, uniform sampling, FastFi, and ProMerge. The improvement holds on both LAVEA 1.5 and LVNXT. Across reduction rates from 50% to 95%, MediCompress remains robust.
showing that it is not limited to one compression setting. Metacompress also improves efficiency. With 90 percent token reduction, it greatly reduces time to first token and end-to-end generation time while preserving better accuracy than heuristic methods. Transfer experiments further show that the learned compression strategy generalizes well across data sets.
To summarize, Metacompress is a prompt diagnostic, learning-based token reduction method for multi-turn visual question answering.
It reformulates token reduction as compression mapping, avoids unreliable heuristic attention criteria, and achieves a strong balance between accuracy and efficiency. Thank you for watching. The paper and code are available through the QR codes on the slide.
