# Structured Presenter Script (NotebookLM two-host, engaging draft)

### [SLIDE 1] sl_01_multimodal-foundation-models-and-vision-la
**DIALOGUE:**
- **Iapetus:** So here's the question I want to hold onto for the whole talk: when a machine looks at a photo and answers a question about it, is it actually seeing — or just talking?
- **Erinome:** That's the perfect frame, because that's exactly the tension this whole corpus circles around. Today we're on multimodal foundation models and vision-language systems — big phrase, simple idea: models that take in pictures and words together.
- **Iapetus:** And there's a lot of them now. Where do we even start?
- **Erinome:** Three moves. First, how these models actually work today. Then native multimodal designs and what they call the unification tax. And finally the grounding gap — bad seeing versus bad thinking.
- **Iapetus:** Bad seeing versus bad thinking. I already like that.
- **Erinome:** And everything we say is anchored in named papers and talks from the conference — no hand-waving. Let's get into it.

### [SLIDE 2] s-events
**DIALOGUE:**
- **Iapetus:** Okay, give me the lay of the land. Who's talking, what should I be excited about?
- **Erinome:** A few anchors. The talk 'Benchmarking Frontier Vision Language Models for Computational Imaging Tasks' sets our foundation. Then there's a session called 'Latest Trends in Unified Multimodal Models' for the merging story.
- **Iapetus:** And the fun-sounding one?
- **Erinome:** That'd be Ranjay Krishna's 'Why does it still suck? What is going on inside a vision-language model?' Plus 'Bad Seeing or Bad Thinking,' which names our central diagnosis.
- **Iapetus:** What about the papers people keep citing?
- **Erinome:** Things like 'Concept-Aware Batch Sampling,' 'Codebook Anchored Visual Adaptation,' a two-stage entropy reinforcement-learning approach, UniVBench for video evaluation, and a delightful one probing whether models perceive or just recall — using classic optical illusions.
- **Iapetus:** Illusions. We're definitely coming back to that.

### [SLIDE 3] sl_02_how-a-vision-language-model-aligns-images
**DIALOGUE:**
- **Iapetus:** So the most basic thing first: how does a model even relate a picture to a sentence? They're totally different kinds of stuff.
- **Erinome:** Right. The benchmarking talk on frontier vision-language models for computational imaging explains the foundational trick — CLIP-style contrastive pre-training. CLIP stands for Contrastive Language-Image Pre-training.
- **Iapetus:** Break that down for me.
- **Erinome:** You run images through an image encoder and captions through a text encoder — each spits out a vector, a list of numbers. Training pulls an image's vector toward its true caption's vector and pushes it away from every other caption in the batch.
- **Iapetus:** Ah — like a party where everyone's told to stand next to their actual partner and away from everyone else's. Eventually the room's geography tells you who belongs together.
- **Erinome:** And once both live in one shared space, a lot becomes geometry: search and zero-shot recognition come down to 'which text vector is nearest this image?' Captioning builds on that same space too.
- **Iapetus:** So the whole game rides on that space being well-arranged.
- **Erinome:** That's why alignment quality is the gate. Good space, and every downstream task has something solid to build on. Bad space, no clever prompting saves you.

### [SLIDE 4] sl_03_the-standard-recipe-vision-as-a-compressed
**DIALOGUE:**
- **Iapetus:** Okay, so how do we go from that aligned space to a system that actually answers questions in sentences?
- **Erinome:** The standard recipe, and it's beautifully simple. Take a strong image encoder, add a small adapter that maps its features into a language model's token space, then train the decoder to condition on those visual tokens.
- **Iapetus:** Adapter meaning... a translator?
- **Erinome:** A little translator, yes — it reshapes image features so the language model can read them as if they were words. The win is modularity: scale the vision side and the language side independently.
- **Iapetus:** So what's the catch?
- **Erinome:** It hides an asymmetry, at least as we read this design. Language stays the main engine; vision enters only as a compressed prompt. The image gets squeezed through that projection, so fine spatial detail can vanish before reasoning even begins.
- **Iapetus:** Like handing someone a two-line summary of a movie and asking them to critique the cinematography.
- **Erinome:** Perfect. The picture is treated as context you hand over, not data the model computes over. That gap sets up the whole rest of the talk.

### [SLIDE 5] sl_04_where-the-recipe-bites-back-encoder-tuning
**DIALOGUE:**
- **Iapetus:** If vision's just a compressed prompt, then tuning the encoder to match the language model must be everything.
- **Erinome:** It's a huge lever, and here's the finding that surprised me: you don't need the full inference language model in the loop to tune it.
- **Iapetus:** Wait, how do you tune it against something that isn't there?
- **Erinome:** The 'Codebook Anchored Visual Adaptation' work by Jason Wu, Tianchen Zhao and colleagues fine-tunes the vision encoder against a surrogate language model — a stand-in that's orders of magnitude smaller — and keeps the language capabilities while slashing cost.
- **Iapetus:** So the expensive alignment step gets done with a cheap understudy. What's the second lever?
- **Erinome:** What you feed the contrastive objective. 'Concept-Aware Batch Sampling,' from Adhiraj Ghosh, Vishaal Udandarao and colleagues, shows that for CLIP and SigLIP — SigLIP being a sigmoid-loss variant — deliberately choosing which pairs go in each batch improves what the shared space learns.
- **Iapetus:** So the ceiling isn't raw scale.
- **Erinome:** It's the structure of alignment — which pairs you contrast, and how cheaply you tune. Smarter, not just bigger.

### [SLIDE 6] sl_05_why-this-foundation-frames-the-rest-of-the
**DIALOGUE:**
- **Iapetus:** Let me try to pull these together. A vision-language model is basically... an alignment machine?
- **Erinome:** That's exactly the through-line. The computational-imaging benchmarking talk gives us contrastive pre-training as the aligner. Jason Wu and colleagues show the encoder can be tuned efficiently with a small surrogate. Adhiraj Ghosh and colleagues show batch sampling shapes what CLIP and SigLIP encode.
- **Iapetus:** So alignment isn't a dictionary you look words up in.
- **Erinome:** No — it's a geometry you build. Like arranging a library: it's not that the books exist, it's how you shelve them so related things sit close.
- **Iapetus:** And a badly shelved library, you can't find anything no matter how you search.
- **Erinome:** Right. And here's why this matters for what's coming: the compressed-prompt design is exactly what later work pushes against.
- **Iapetus:** Because detail dies before reasoning starts.
- **Erinome:** So people reach for native multimodal architectures — with the caution that a more unified interface doesn't automatically keep the discriminative detail these contrastive foundations were built to capture.

### [SLIDE 7] sl_06_native-multimodal-models-removing-the-enco
**DIALOGUE:**
- **Iapetus:** So what if we just... got rid of the middleman? No separate encoder, no adapter?
- **Erinome:** That's exactly the pitch of native multimodal models. The 'Latest Trends in Unified Multimodal Models' talk describes a family called TUNA that removes the external visual encoder entirely.
- **Iapetus:** So what goes into the model instead?
- **Erinome:** Direct pixel embeddings — the raw image, turned into numbers the model reads natively. Image and text share one autoregressive stream instead of being bolted together.
- **Iapetus:** Autoregressive meaning it predicts one piece at a time, in sequence?
- **Erinome:** Exactly — one shared sequence for both modalities. And the UVU paper, whose name is a Vision-Language Unified autoregressive paradigm, adds pixel-level supervision during pre-training so fine detail is preserved inside the model.
- **Iapetus:** What's the shared belief driving all this?
- **Erinome:** That lossy projection into a language-centric stream caps spatial reasoning — and that understanding and generation should train each other, not live apart.

### [SLIDE 8] sl_07_the-unification-tax-shared-token-spaces-lo
**DIALOGUE:**
- **Iapetus:** Merging everything sounds elegant. Is there a catch?
- **Erinome:** There's a bill. When these unified models adopt generation-oriented visual tokenizers, VQA accuracy can suffer.
- **Iapetus:** Hold on — tokenizer, VQA, slow down.
- **Erinome:** VQA is visual-question-answering, a standard accuracy measure. A tokenizer chops the image into discrete pieces. A generation-oriented one is built to redraw pixels for image output.
- **Iapetus:** So it's optimized to paint the picture back.
- **Erinome:** Right — and a tokenizer that's great at reproducing texture doesn't necessarily keep the semantic distinctions you need to answer questions about the image. That's the unification tax.
- **Iapetus:** That's the part that gets me — you get prettier output but a dumber reader.
- **Erinome:** The UVU abstract says it plainly: unification is dominant, but current unification often loses visual capability. Treat it as a hypothesis to test — demand cross-task evidence, not just a compact architecture.

### [SLIDE 9] sl_08_encoder-free-can-win-pixel-embeddings-matc
**DIALOGUE:**
- **Iapetus:** So is the verdict: keep the encoder, unification's too costly?
- **Erinome:** Not so fast — the tax isn't the whole story. Later in the same unified-models recording, the Road to Convergence segment reports that encoder-free models can match or even beat encoder-based ones.
- **Iapetus:** Encoder-free meaning they learn to see from scratch, from pixels?
- **Erinome:** End-to-end from pixel embeddings, instead of inheriting a separately pre-trained encoder. And the reason they can win is subtle: a frozen encoder imposes a fixed representational bottleneck.
- **Iapetus:** Oh — so the encoder isn't just a shortcut, it can be a ceiling.
- **Erinome:** It's like inheriting someone else's fixed vocabulary — convenient, but you can never say anything it didn't already have words for.
- **Iapetus:** So when does encoder-free actually pay off?
- **Erinome:** When the shared representation carries more useful visual info than a frozen encoder's output. It fails when a reconstruction-focused tokenizer strips the meaning — which is exactly what UVU's pixel-level supervision fights.

### [SLIDE 10] sl_09_preserving-visual-structure-reconstruction
**DIALOGUE:**
- **Iapetus:** If shared token spaces keep losing detail, can we just force the model to hold onto it?
- **Erinome:** That's one fix. Li, Zhang, Peng, Luo, Hu, Jiang and colleagues, in their work on unleashing the intrinsic visual representation of multimodal LLMs, add a visual reconstruction objective inside the language model's own latent space.
- **Iapetus:** Meaning it has to be able to rebuild the image internally?
- **Erinome:** Right — and that prevents what they call progressive visual homogenization: distinct features gradually blurring together as they pass through the decoder. Picture ten sharp photos slowly melting into the same gray smear.
- **Iapetus:** Yeesh. And the other approach?
- **Erinome:** The Monet paper — Reasoning in Latent Visual Space Beyond Image and Language — does its intermediate reasoning steps in a continuous visual representation, instead of translating each step back into words.
- **Iapetus:** So it thinks in pictures before it flattens things into sentences.
- **Erinome:** Exactly, because spatial info is easier to keep before it's flattened. Both argue real unification means preserving modality-specific structure, not just sharing a stream.

### [SLIDE 11] sl_10_bad-seeing-vs-bad-thinking-diagnosing-the
**DIALOGUE:**
- **Iapetus:** Alright, the big framing. When one of these models gets an answer wrong — we just see a wrong answer, right? We can't tell why.
- **Erinome:** That's the whole problem. The talk 'Bad Seeing or Bad Thinking' says we must split two very different faults.
- **Iapetus:** Which are?
- **Erinome:** Either the model never perceived the relevant detail — bad seeing — or it saw it fine but reasoned as if it hadn't, falling back on what its language half expected. Bad thinking.
- **Iapetus:** Oh, that's like a student who misreads the question versus one who read it right and still botched the math. Same wrong answer, totally different fix.
- **Erinome:** Precisely — and the cures are opposite. That talk proposes rewarding correct perception directly, not just the correct final answer.
- **Iapetus:** So the model can't cheat its way to credit by guessing from language habits.
- **Erinome:** And the insight for this whole section: before you fix perception, you have to diagnose whether the eyes or the reasoning failed.

### [SLIDE 12] sl_11_why-signals-fade-language-priors-override
**DIALOGUE:**
- **Iapetus:** So where does the image evidence actually go? Does it just... evaporate?
- **Erinome:** Kind of. Inside a decoder there's something called an input-independent key — an attention component that fires no matter what image you fed in. A fixed habit, not a response to evidence.
- **Iapetus:** A reflex that ignores what's actually in front of it.
- **Erinome:** Right. A talk at the Workshop on Visual Concepts shows these keys in later layers strongly track hallucination — and just blocking them cuts hallucinations on POPE, a benchmark testing whether a model invents objects that aren't there.
- **Iapetus:** So the picture matters early, then internal priors take over deep in the network.
- **Erinome:** And here's the illusions payoff. Sun, Li, Yuan and colleagues, in 'Do VLMs Perceive or Recall?', alter classic optical illusions — and models still give the memorized textbook answer.
- **Iapetus:** So they're reciting, not looking. That's damning.
- **Erinome:** And 'Breaking the Illusion,' by Jiang, An, Yang and colleagues, pins the mechanism: prior-driven tokens persist even with no visual support — penalize exactly those, and hallucinations drop.

### [SLIDE 13] sl_12_probing-perception-reading-behavior-from-n
**DIALOGUE:**
- **Iapetus:** Quick aside — this reminds me of how neuroscientists spent decades studying the brain neuron by neuron, and eventually realized the interesting story was in the wiring, the connections between them, not the individual cells firing.
- **Erinome:** That's a lovely parallel, because it's basically the leap this next work makes. To act on seeing-versus-thinking, we need to look inside the model — and the classic tool is a linear probe.
- **Iapetus:** Which is?
- **Erinome:** A simple classifier trained on internal activations to check whether some property is represented. But He, Zhuo, Zheng and Wang, in 'Structural Graph Probing,' argue that treats neurons as an unstructured list — throwing away how they're connected.
- **Iapetus:** So they look at the wiring instead.
- **Erinome:** Right — they treat the neuron population as a graph and probe its topology, the pattern of relationships, not just single values.
- **Iapetus:** And it works better?
- **Erinome:** It predicts behavior, including when a model will hallucinate, more accurately than linear probes. A readout of whether perception is functioning — exactly the prerequisite 'bad seeing or bad thinking' demands before any repair.

### [SLIDE 14] sl_13_restoring-perception-latent-tokens-and-dec
**DIALOGUE:**
- **Iapetus:** Okay, we've diagnosed the failure. How do we actually fix it?
- **Erinome:** Two families. The first is architectural. Ranjay Krishna presents Aurora, a VLM that injects latent perception tokens — internal representations carrying spatial evidence like depth maps and bounding boxes — straight into the language generation.
- **Iapetus:** So instead of hoping detail survives the trip into text, it just... keeps it on the table?
- **Erinome:** The reasoning steps can attend to preserved perceptual variables, which strengthens spatial reasoning and grounds the chain-of-thought.
- **Iapetus:** Like a detective keeping the actual evidence photos pinned up, not a paragraph describing them.
- **Erinome:** Perfect. The second family is inference-time, no retraining. 'Breaking the Illusion,' by Jiang, An and colleagues, penalizes exactly those prior-driven tokens the language habit keeps pushing without visual support.
- **Iapetus:** So bad seeing versus bad thinking gets two different tools.
- **Erinome:** Right — bad seeing, restore evidence like Aurora; bad thinking, downweight unsupported priors at decode time. And the structural probe tells you which you're facing.

### [SLIDE 15] sl_14_reinforcement-learning-enters-the-vision-l
**DIALOGUE:**
- **Iapetus:** What if the model could just teach itself to get better — no human labeling the answers?
- **Erinome:** That's literally the pitch of VisPlay, from He, Huang, Li and colleagues. Quick grounding: reinforcement learning, RL, trains a model by rewarding good behavior instead of copying labeled answers.
- **Iapetus:** And VisPlay's twist?
- **Erinome:** Self-evolution. Instead of relying on human-annotated labels, the model generates and refines its own challenges — competence grows from its own play.
- **Iapetus:** Because human annotation is the expensive bottleneck.
- **Erinome:** Exactly the cap on how far RL could scale on multimodal reasoning. The same evidence names Vision-R1, a vision-guided RL method for human-free alignment, in the same shift toward perception-aware, verifiable objectives.
- **Iapetus:** Sounds almost too clean. What's the catch?
- **Erinome:** A correct-answer reward can't see how the answer was reached: a model can collect it while relying on a language shortcut — never actually consulting the pixels. Reward for the wrong reason.

### [SLIDE 16] sl_15_noise-tolerant-rlvr-exploring-before-explo
**DIALOGUE:**
- **Iapetus:** So how do you train with rewards when the rewards themselves might be wrong?
- **Erinome:** First, the term: RLVR means reinforcement learning with verifiable rewards. Correctness gets checked against a ground-truth answer that can be automatically verified — a math result, a bounding box.
- **Iapetus:** But in the multimodal world those checks get messy?
- **Erinome:** Right — the two-stage entropy team observes verification is often noisy: labels can be wrong. Naive RLVR can then overfit to those wrong labels and lose the diversity in its answers.
- **Iapetus:** So what's their fix?
- **Erinome:** Two phases. First keep the output distribution high-entropy — broad, exploratory, many candidate reasoning paths. Then lower entropy to exploit the ones that reliably earn reward.
- **Iapetus:** Ah — like house-hunting. You tour lots of neighborhoods before signing a lease, especially when the reviews are unreliable.
- **Erinome:** Don't commit hard while the signal's shaky. And it sits naturally beside VisPlay's self-made tasks — though neither paper tests the two together.

### [SLIDE 17] sl_16_reflection-and-low-level-cues-thinking-can
**DIALOGUE:**
- **Iapetus:** Here's a naive hope: if a model just thinks longer, harder — won't it get there eventually?
- **Erinome:** That's exactly the blind spot Wu, Wang, Wang and colleagues attack in 'See Further, Think Deeper.' RL-enhanced reasoning lacks low-level visual information.
- **Iapetus:** Low-level meaning...?
- **Erinome:** Fine details — edges, textures, precise positions — that get discarded before reasoning begins. Their method injects those cues back and adds reflection, where the model re-examines the image and its own intermediate conclusions before committing.
- **Iapetus:** So the slogan literally is the mechanism — see further to think deeper.
- **Erinome:** Right. And here's the sharp point: a longer chain of thought is worthless if the visual evidence never survived into the reasoning stage.
- **Iapetus:** You can't reason your way back to a detail perception already threw out. Like proofreading with your glasses off — more effort doesn't help.
- **Erinome:** So the RL goal isn't just longer traces from Vision-R1 or VisPlay — it's making sure the evidence was genuinely captured first.

### [SLIDE 18] sl_17_the-shortcut-tax-verifiable-rewards-narrow
**DIALOGUE:**
- **Iapetus:** So verifiable rewards fix the guessing problem. What could go wrong?
- **Erinome:** There's a tax again. The 'How Do Vision Models Work?' talk reports that training only on verifiable rewards degrades a VLM's open-ended conversation — sharper at checkable answers, worse at flexible dialogue.
- **Iapetus:** It optimizes for the test and forgets how to just talk.
- **Erinome:** Right, so practitioners blend in open-ended data plus an LLM-as-a-judge reward — a language model scoring response quality that no exact answer key can verify.
- **Iapetus:** And there's a second failure?
- **Erinome:** The Beyond Depth benchmark: today's multimodal LLMs, MLLMs, struggle with width-centric reasoning — branching to alternatives, pruning bad hypotheses, forming new ones. Reasoning deeper can't compensate for exploring too narrowly.
- **Iapetus:** Depth without breadth. And on the decoding side?
- **Erinome:** A different lever: Yamaguchi, Nishida and Chijiwa's Rationale-Enhanced Decoding, RED, decouples image and rationale into separate conditional paths at inference time, which improves rationale-grounded reasoning. The message: balance verifiable RL against breadth, grounding, and open-endedness — or you quietly lose general competence.

### [SLIDE 19] sl_18_contrastive-alignment-reworked-at-the-rela
**DIALOGUE:**
- **Iapetus:** Let's go back to the very foundation — pull matched pairs together, push everything else apart. Is that clean binary actually holding up?
- **Erinome:** It's fraying, and here's a vivid case. FALCON — False-Negative Aware Learning of Contrastive Negatives — notes that a supposed negative in a batch is often actually compatible with the anchor. A paraphrase, or an overlapping scene.
- **Iapetus:** So the training shoves apart two things that genuinely belong together?
- **Erinome:** Right, and that fragments the embedding space. CoV-Align takes a different tack — a text-free attention mechanism prioritizing cohesive visual semantics, since captions are too coarse to catch every visual correspondence.
- **Iapetus:** What about beyond just image-and-text pairs?
- **Erinome:** The More, the Merrier, by Stefanos Koutoupis, Michaela Areti Zervou, Konstantinos Kontras and colleagues, expands the relation itself — some dependencies only appear when three or more modalities align jointly, like video, audio, and language being mutually consistent.
- **Iapetus:** And a compositionality angle?
- **Erinome:** C2CLIP, from Hai Pham, David Hoffmann, Ricardo Guerrero and Brais Martinez, splits long captions into concept-centric ones with a second contrastive loss — better compositionality, no hard negatives, no hit to zero-shot classification.

### [SLIDE 20] sl_19_open-vocabulary-from-names-to-descriptions
**DIALOGUE:**
- **Iapetus:** Open-vocabulary detection — that means finding things you didn't train explicit labels for, right?
- **Erinome:** Right — you swap a fixed label set for text embeddings. But Li Yang, Boyu Cai, Wei Liu and colleagues argue in SRA-Det that category names alone miss the granularity users need: subcategories, attributes, materials, parts.
- **Iapetus:** So 'chair' isn't enough — you want 'wooden armrest, worn edge.'
- **Erinome:** Exactly, they call it omni-grained. And Guohui Zhang, Fuming Sun and coauthors push it in Seeing Both Sides for camouflaged objects — one-way text-to-image guidance can't find something that matches its background.
- **Iapetus:** So they let visual evidence flow back the other way?
- **Erinome:** Bidirectional interaction, reshaping the semantics. And reliable systems must also abstain — Zhikang Xu, Qianqian Xu, Zitai Wang and colleagues show negative text prompts define the boundary for in- versus out-of-distribution.
- **Iapetus:** Meaning knowing when something's genuinely new and saying 'I don't know'?
- **Erinome:** Right. And Sairam VCR, Rishabh Lalla, Vineeth Balasubramanian and coauthors show foundation-model priors can recover object focus even under domain shift, with no source data available.

### [SLIDE 21] sl_20_alignment-must-survive-editing-unlearning
**DIALOGUE:**
- **Iapetus:** Here's something I hadn't thought about — alignment isn't finished at training. You have to edit models after they ship.
- **Erinome:** Exactly, and that's risky. Arpit Garg, Hemanth Saratchandran and Simon Lucey introduce SineProject, machine unlearning that removes unsafe or private knowledge without wrecking vision-language alignment.
- **Iapetus:** Why is targeted forgetting so hard?
- **Erinome:** Because a concept is smeared across both modalities and tangled with benign neighbors. Naive forgetting causes broad rejection — you meant to remove one fact and knocked out a dozen good ones.
- **Iapetus:** Like pulling one thread and unraveling half the sweater.
- **Erinome:** Perfect. Dachuan Zhao, Weiyue Li and coauthors add a geometric point in Bias Is a Subspace, Not a Coordinate — demographic bias lives in a whole subspace, so deleting one direction can't erase it.
- **Iapetus:** And continual updating?
- **Erinome:** Zizhi Chen, Yizhen Gao, Dingkang Yang and colleagues give retrieval-guided continual learning for medical foundation models — a dynamic memory absorbing new info while preserving fine detail. The lesson: measure the collateral damage, not just the target.

### [SLIDE 22] sl_21_omnimodal-applications-expose-temporal-and
**DIALOGUE:**
- **Iapetus:** Beyond stills — what breaks when you add time and sound?
- **Erinome:** Timing breaks. Kai Wang, Tao Zhou, Jiayi Lei and coauthors present Hear What You See, generating audio for video with a diffusion transformer and a semantic-temporal alignment-ranked preference method.
- **Iapetus:** Why does timing get its own emphasis?
- **Erinome:** Because generated audio can be semantically right — the correct kind of sound for the scene — yet temporally wrong. Picture a perfectly realistic footstep sound that lands a half-second after the foot hits the ground.
- **Iapetus:** Uncanny. So they rank both which sound belongs and when it should play.
- **Erinome:** Right — and this is where The More, the Merrier matters: video can match text, audio can match text, yet audio and video stay out of sync with each other.
- **Iapetus:** And safety-critical settings?
- **Erinome:** Lingjun Zhang, Yujian Yuan, Xinyuan Chang and colleagues bring progressive multimodal reasoning to driving with MindDriver — where chain-of-thought hits real latency and grounding limits. The message: omnimodal shouldn't mean flattening every signal into one sequence; each carries its own timing.

### [SLIDE 23] sl_22_why-single-score-vqa-hides-real-multimodal
**DIALOGUE:**
- **Iapetus:** Here's a provocative one: if a model scores high on a benchmark, does that actually mean it's good?
- **Erinome:** Not necessarily — and that's the crux. A single accuracy number can't tell you why a model succeeded or failed.
- **Iapetus:** So a high score could be... luck?
- **Erinome:** Or a trade-off in disguise. One number can't show what a gain in one ability cost another — and that matters most for models that claim several abilities at once.
- **Iapetus:** So the headline number can hide what got worse.
- **Erinome:** Right. Wei, Zhang and colleagues, in UniVBench, point out that existing video benchmarks are fragmented, each targeting a single task.
- **Iapetus:** So no single number shows the combined abilities.
- **Erinome:** Right — and if we want to measure real progress, the evaluation itself has to be redesigned to pull those abilities apart.

### [SLIDE 24] sl_23_univbench-understanding-generation-editing
**DIALOGUE:**
- **Iapetus:** So what does a video foundation model actually claim to do?
- **Erinome:** Several things folded into one system: understanding, generation, editing, and instruction following. Watch a clip, describe it, produce new video, edit existing footage, take natural-language commands.
- **Iapetus:** That's a lot of hats for one model.
- **Erinome:** And UniVBench, from Wei and colleagues, points out that existing benchmarks each target a single task, with task-specific metrics. So you can't easily tell if progress on generation quietly degraded understanding.
- **Iapetus:** Like grading a triathlete only on swimming and calling them world-class.
- **Erinome:** Perfect analogy. If a model claims several capabilities, benchmarking one tells you little about the trade-offs between them.
- **Iapetus:** So what does UniVBench actually score?
- **Erinome:** Four core abilities together: understanding, generation, editing, and a new video reconstruction task — how faithfully a model can reproduce video it has seen. Side by side, a gain that costs another ability has a place to show up.

### [SLIDE 25] sl_24_a-layered-evaluation-contract-for-real-pro
**DIALOGUE:**
- **Iapetus:** So if one number is broken, what replaces it?
- **Erinome:** Our proposal: a layered evaluation contract — four stacked layers instead of one aggregate. Think of a building inspection: you check the foundation, then the wiring, then whether the rooms connect, then whether it's actually livable.
- **Iapetus:** Walk me up the floors.
- **Erinome:** Layer one: atomic perception — reading text, counting, localization, motion, temporal order. The prerequisites any reasoner needs. Layer two: evidence-conditioned reasoning — the answer must change when the visual evidence changes.
- **Iapetus:** So it can't just recite regardless of the image.
- **Erinome:** Right. Layer three: cross-capability transfer — UniVBench is the closest existing example, for video. Layer four: system behavior — latency, calibration, abstention, stability after editing.
- **Iapetus:** Judging deployed capability, not demo plausibility.
- **Erinome:** To be clear, the four layers are our synthesis; UniVBench, by Wei and colleagues, covers part of the transfer layer. But once you stop collapsing abilities into one score, you can finally tell whether a model genuinely sees, reasons, and transfers.

### [SLIDE 26] s-resources
**DIALOGUE:**
- **Iapetus:** So if I had to carry one thing out of this room?
- **Erinome:** The whole talk was one question wearing different outfits: is the model seeing, or just talking? Alignment, unification, reinforcement learning, evaluation — all of it circles that.
- **Iapetus:** And every claim we made traces back to a real paper or talk — the most-cited ones are up on screen.
- **Erinome:** The most-cited ones, yes. If a thread grabbed you — the illusions, Aurora's perception tokens, the layered evaluation contract — go straight to the source.
- **Iapetus:** And the full list is in the linked analysis report, right?
- **Erinome:** The full list, with the details we skimmed. Go get lost in it — that's the fun part.
