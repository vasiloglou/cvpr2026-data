# Structured Presenter Script

### [SLIDE 1] sl_01_multimodal-foundation-models-and-vision-la
**SAY:**
> Multimodal Foundation Models and Vision-Language Systems. Multimodal Foundation Models and Vision-Language Systems: the field frame and its anchor evidence. Benchmarking Frontier Vision Language Models for Computational Imaging Tasks is the source to keep in mind here.

### [SLIDE 2] s-events
**SAY:**
> What this talk draws on. Prepared by Nikolaos Vasiloglou. Benchmarking Frontier Vision Language Models for Computational Imaging Tasks is the source to keep in mind here.

### [SLIDE 3] sl_02_how-a-vision-language-model-aligns-images
**SAY:**
> How a Vision-Language Model Aligns Images and Text. How a Vision-Language Model Aligns Images and Text: Two encoders feeding a shared embedding space where contrastive loss aligns matched image-text pairs and separates mismatches. Benchmarking Frontier Vision Language Models for Computational Imaging Tasks is the source to keep in mind here.

### [SLIDE 4] sl_03_the-standard-recipe-vision-as-a-compressed
**SAY:**
> The Standard Recipe: Vision as a Compressed Prompt. The Standard Recipe: Vision as a Compressed Prompt: Encoder-plus-LLM pipeline showing the image compressed through an adapter into the LLM token stream, highlighting the language-primary asymmetry. Benchmarking Frontier Vision Language Models for Computational Imaging Tasks is the source to keep in mind here.

### [SLIDE 5] sl_04_where-the-recipe-bites-back-encoder-tuning
**SAY:**
> Where the Recipe Bites Back: Encoder Tuning and Sampling. Where the Recipe Bites Back: Encoder Tuning and Sampling: Two levers on the encoder-plus-LLM recipe — surrogate-LM encoder tuning for cost, and concept-aware batch sampling for alignment quality. Decoupling Vision and Language: Codebook Anchored Visual Adaptation is the source to keep in mind here.

### [SLIDE 6] sl_05_why-this-foundation-frames-the-rest-of-the
**SAY:**
> Why This Foundation Frames the Rest of the Talk. Why This Foundation Frames the Rest of the Talk: Summary matrix linking the three foundational levers to the downstream tension between compressed-prompt and native-multimodal designs. Benchmarking Frontier Vision Language Models for Computational Imaging Tasks is the source to keep in mind here.

### [SLIDE 7] sl_06_native-multimodal-models-removing-the-enco
**SAY:**
> Native Multimodal Models: Removing the Encoder Bottleneck. Native Multimodal Models: Removing the Encoder Bottleneck: Contrast between the modular encoder+adapter recipe and native pixel-embedding unified architectures. Part 3: Latest Trends in Unified Multimodal Models is the source to keep in mind here.

### [SLIDE 8] sl_07_the-unification-tax-shared-token-spaces-lo
**SAY:**
> The Unification Tax: Shared Token Spaces Lose Visual Detail. The Unification Tax: Shared Token Spaces Lose Visual Detail: Bar chart showing VQA-style accuracy dropping when generation-oriented visual tokenizers are added to unified models. Part 3: Latest Trends in Unified Multimodal Models is the source to keep in mind here.

### [SLIDE 9] sl_08_encoder-free-can-win-pixel-embeddings-matc
**SAY:**
> Encoder-Free Can Win: Pixel Embeddings Can Match Encoders. Encoder-Free Can Win: Pixel Embeddings Can Match Encoders: Matrix comparing encoder-based versus encoder-free unified models across capability, bottleneck, and transfer. event_media_caption is the source to keep in mind here.

### [SLIDE 10] sl_09_preserving-visual-structure-reconstruction
**SAY:**
> Preserving Visual Structure: Reconstruction and Latent Reasoning. Preserving Visual Structure: Reconstruction and Latent Reasoning: Pipeline showing latent-space reconstruction and latent visual reasoning as remedies against visual homogenization. Unleashing the Intrinsic Visual Representation Capability of Multimodal Large Language Models is the source to keep in mind here.

### [SLIDE 11] sl_10_bad-seeing-vs-bad-thinking-diagnosing-the
**SAY:**
> Bad Seeing vs Bad Thinking: Diagnosing the Failure. Bad Seeing vs Bad Thinking: Diagnosing the Failure: Two-axis map splitting VLM failures into perception failures (bad seeing) and reasoning failures (bad thinking), with reward on perception as the fix. Bad Seeing or Bad Thinking: Rewarding Perception for Vision Language Models is the source to keep in mind here.

### [SLIDE 12] sl_11_why-signals-fade-language-priors-override
**SAY:**
> Why Signals Fade: Language Priors Override the Image. Why Signals Fade: Language Priors Override the Image: Decoder layer stack showing visual signal strong early, fading in later layers as input-independent keys and prior-driven tokens take over. event_media_caption is the source to keep in mind here.

### [SLIDE 13] sl_12_probing-perception-reading-behavior-from-n
**SAY:**
> Probing Perception: Reading Behavior from Neuron Topology. Probing Perception: Reading Behavior from Neuron Topology: Contrast between linear probing on flat activations and structural graph probing on neuron topology, with predictive power for hallucination. Structural Graph Probing of Vision–Language Models is the source to keep in mind here.

### [SLIDE 14] sl_13_restoring-perception-latent-tokens-and-dec
**SAY:**
> Restoring Perception: Latent Tokens and Decoding Fixes. Restoring Perception: Latent Tokens and Decoding Fixes: Two remediation paths: Aurora injecting latent perception tokens into generation, and decode-time suppression of prior-driven tokens. Why does it still suck? What is going on inside a vision-language model? is the source to keep in mind here.

### [SLIDE 15] sl_14_reinforcement-learning-enters-the-vision-l
**SAY:**
> Reinforcement Learning Enters the Vision-Language Loop. Reinforcement Learning Enters the Vision-Language Loop: RL loop for VLMs showing reward source options and the shortcut risk where reward is earned without using visual evidence. VisPlay: Self-Evolving Vision-Language Models is the source to keep in mind here.

### [SLIDE 16] sl_15_noise-tolerant-rlvr-exploring-before-explo
**SAY:**
> Noise-Tolerant RLVR: Exploring Before Exploiting. Noise-Tolerant RLVR: Exploring Before Exploiting: Two-phase RLVR pipeline transitioning from high-entropy exploration to low-entropy exploitation under noisy rewards. From Exploration to Exploitation: A Two-Stage Entropy RLVR Approach for Noise-Tolerant MLLM Training is the source to keep in mind here.

### [SLIDE 17] sl_16_reflection-and-low-level-cues-thinking-can
**SAY:**
> Reflection and Low-Level Cues: Thinking Cannot Fix Bad Seeing. Reflection and Low-Level Cues: Thinking Cannot Fix Bad Seeing: VLM pipeline contrasting a reasoning-only path with a cue-plus-reflection path that reinjects low-level visual detail. See Further, Think Deeper: Advancing VLM's Reasoning Ability with Low-level Visual Cues and Reflection is the source to keep in mind here.

### [SLIDE 18] sl_17_the-shortcut-tax-verifiable-rewards-narrow
**SAY:**
> The Shortcut Tax: Verifiable Rewards Narrow the Model. The Shortcut Tax: Verifiable Rewards Narrow the Model: Map of verifiable-reward RL gains against losses in open-ended ability and width-centric reasoning, with mitigations plotted. event_media_caption is the source to keep in mind here.

### [SLIDE 19] sl_18_contrastive-alignment-reworked-at-the-rela
**SAY:**
> Contrastive Alignment Reworked at the Relation Level. Contrastive Alignment Reworked at the Relation Level: Four contrastive-alignment methods mapped against which relational assumption of CLIP they repair. FALCON: False-Negative Aware Learning of Contrastive Negatives in Vision-Language Alignment is the source to keep in mind here.

### [SLIDE 20] sl_19_open-vocabulary-from-names-to-descriptions
**SAY:**
> Open Vocabulary: From Names to Descriptions and Rejection. Open Vocabulary: From Names to Descriptions and Rejection: Four axes of open-vocabulary perception: descriptive grounding, bidirectional alignment, OOD rejection geometry, and prior-driven object focus. SRA-Det: Learning Omni-Grained Open-Vocabulary Detection Beyond Category Names is the source to keep in mind here.

### [SLIDE 21] sl_20_alignment-must-survive-editing-unlearning
**SAY:**
> Alignment Must Survive Editing, Unlearning, and Bias Removal. Alignment Must Survive Editing, Unlearning, and Bias Removal: Lifecycle interventions plotted against their risk to cross-modal alignment and the geometric remedy each proposes. SineProject: Machine Unlearning for Stable Vision-Language Alignment is the source to keep in mind here.

### [SLIDE 22] sl_21_omnimodal-applications-expose-temporal-and
**SAY:**
> Omnimodal Applications Expose Temporal and Safety Constraints. Omnimodal Applications Expose Temporal and Safety Constraints: Two omnimodal pipelines — video-to-audio with temporal ranking and driving reasoning — showing where timing and safety constraints enter. Hear What You See: Video-to-Audio Generation with Diffusion Transformer and Semantic-Temporal Alignment-Ranked Direct Preference Optimization is the source to keep in mind here.

### [SLIDE 23] sl_22_why-single-score-vqa-hides-real-multimodal
**SAY:**
> Why Single Scores Hide Real Multimodal Weakness. Why Single Scores Hide Real Multimodal Weakness: Contrast between a single aggregate score that conflates abilities and the trade-offs it hides. UniVBench: Towards Unified Evaluation for Video Foundation Models is the source to keep in mind here.

### [SLIDE 24] sl_23_univbench-understanding-generation-editing
**SAY:**
> UniVBench: Understanding, Generation, Editing, Reconstruction. UniVBench: Understanding, Generation, Editing, Reconstruction: A matrix of video foundation model capabilities evaluated jointly rather than in isolation. UniVBench: Towards Unified Evaluation for Video Foundation Models is the source to keep in mind here.

### [SLIDE 25] sl_24_a-layered-evaluation-contract-for-real-pro
**SAY:**
> A Layered Evaluation Contract for Real Progress. A Layered Evaluation Contract for Real Progress: Four stacked evaluation layers replacing a single VQA score, with UniVBench instantiating the transfer layer. UniVBench: Towards Unified Evaluation for Video Foundation Models is the source to keep in mind here.

### [SLIDE 26] s-resources
**SAY:**
> Sources & further reading. Prepared by Nikolaos Vasiloglou.
