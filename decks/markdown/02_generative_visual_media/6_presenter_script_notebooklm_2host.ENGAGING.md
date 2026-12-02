# Structured Presenter Script (NotebookLM two-host, engaging draft)

### [SLIDE 1] sl_01_generative-models-for-images-video-and-vis
**DIALOGUE:**
- **Iapetus:** Okay, big question to kick us off: what is image and video generation actually for?
- **Erinome:** For years the honest answer was: make something that looks good. Turn a caption into a pretty picture. That was the whole game.
- **Iapetus:** And now?
- **Erinome:** Now the whole corpus at CVPR 2026 is reframing it. The shift is from plausible to correct — not just does it look right, does it actually reason right.
- **Iapetus:** So beauty stopped being enough.
- **Erinome:** And there are three threads we'll follow: generation getting correct, the shared engine underneath — diffusion and flow — and reinforcement learning re-tuned specifically for pixels.
- **Iapetus:** And everything today is tied to real work. No hand-waving.
- **Erinome:** Every single claim is grounded in named papers and talks. Let's lay out the land.

### [SLIDE 2] s-events
**DIALOGUE:**
- **Iapetus:** So give me the tour. What are the landmark talks?
- **Erinome:** A couple of foundational ones. There's a talk called 'Diffusion Models and the Optimal Denoiser' that gets at the math heart, and 'Diffusion Model Generation: Pre-training, Post-training, and Benchmarking' — a real soup-to-nuts view.
- **Iapetus:** Anything on the speed front? Because generation's famously slow.
- **Erinome:** FlashDecoder is the one to watch there — it's about real-time video. And Pro-GRPO is on the reinforcement-learning side, tuning models more efficiently.
- **Iapetus:** Plus a whole workshop on evaluation.
- **Erinome:** Right, the Second Workshop on Evaluation of Generative Foundation Models — because how we score these things is genuinely up for debate.
- **Iapetus:** And the most-cited papers people keep coming back to?
- **Erinome:** Names like Hint2Gen, TiViBench for video reasoning, and 'When Local Rules Create Global Order.' We'll meet all of them. Let's begin with the failure that started it.

### [SLIDE 3] sl_02_beautiful-pixels-broken-reasoning-the-core
**DIALOGUE:**
- **Iapetus:** Here's a picture of a maze. Gorgeous, crisp, professional. One problem: the path doesn't actually solve it.
- **Erinome:** That's the exact failure the Hint2Gen paper — by Yuanpeng Tu and colleagues — makes painfully sharp. These unified models produce stunning images but consistently break on reasoning tasks like solving a maze.
- **Iapetus:** Wait — but the same systems understand mazes. In text, at least.
- **Erinome:** That's the twist. The very same vision-language and large language models solve those mazes when you just ask in words. The knowledge is in there.
- **Iapetus:** So it knows the answer, it just can't draw it.
- **Erinome:** And TiViBench — the Think-in-Video Benchmark from Harold Haodong Chen and colleagues — extends that to video.
- **Iapetus:** Meaning smooth motion isn't enough either?
- **Erinome:** Right. Even a breakthrough system like Veo 3 has to be tested on whether objects obey constraints over time — physical and logical consistency, not just fluid movement.

### [SLIDE 4] sl_03_externalizing-reasoning-code-structured-hi
**DIALOGUE:**
- **Iapetus:** Okay so if the model knows the answer, here's my dumb question — why not just let it write it down first?
- **Erinome:** That's not dumb, that's literally the whole idea behind Hint2Gen. Instead of asking the generator to hallucinate a correct maze from a sentence, it first produces a code-structured hint.
- **Iapetus:** Code-structured meaning...?
- **Erinome:** A little SVG or HTML-like spec — a formal description that encodes the geometry and relationships explicitly. It's rendered as an overlay, and that overlay conditions a generator built on FLUX.1 Kontext, which draws the final image.
- **Iapetus:** So it reasons in a space where the rules are actually checkable, instead of vibes-in-a-paragraph.
- **Erinome:** And the numbers are wild. Overall accuracy jumps from three-point-eight-five percent to thirty-one percent.
- **Iapetus:** That's roughly eightfold. Did they retrain the whole generator for that?
- **Erinome:** Not from scratch — a LoRA fine-tune teaches the generator to read the injected hint. The lesson: a lot of 'generation failure' is really just a missing intermediate representation.

### [SLIDE 5] sl_04_understanding-as-a-critic-closing-the-gene
**DIALOGUE:**
- **Iapetus:** Think of a painter who can also critique art. They should be able to grade their own canvas.
- **Erinome:** That's exactly the move in 'Learning to Generate via Understanding,' by Jiadong Pan and colleagues. They work with unified multimodal models — UMMs — single models that both interpret images and produce them.
- **Iapetus:** And those have a gap between seeing and drawing?
- **Erinome:** A persistent one. Strong on paper, but what they can perceive outruns what they can render correctly.
- **Iapetus:** So the fix is... let the model be its own art teacher?
- **Erinome:** Yes. The understanding branch inspects a generated image and produces an intrinsic reward that trains the generation branch. No separate reward system needed.
- **Iapetus:** But wait — if the critic misses a mistake?
- **Erinome:** Then the generator gets rewarded for reproducing it. A self-critic is only as trustworthy as its own eyes. We'll come back to that.

### [SLIDE 6] sl_05_honest-evaluation-aesthetics-is-not-a-prox
**DIALOGUE:**
- **Iapetus:** If we can't trust a pretty picture, can we at least trust our old scorecards?
- **Erinome:** That's the uncomfortable question. In the talk 'Diffusion Model Generation: Pre-training, Post-training, and Benchmarking,' the speaker Leang reports a weak correlation between ImageNet classification performance and actual text-to-image quality.
- **Iapetus:** Hold on — ImageNet is a classic image-recognition benchmark. So being good at recognizing things doesn't mean you're good at making them?
- **Erinome:** Discriminative quality isn't a dependable stand-in for generative quality. So they introduce Diffusion Bench to unify a fragmented mess of evaluation.
- **Iapetus:** And the evaluation workshop pushes the same way?
- **Erinome:** It does. GenEval 2 spans forty different objects to stress compositionality and spatial reasoning — earlier benchmarks saturated and stopped separating strong from weak systems.
- **Iapetus:** So the message is: judge the whole pipeline, not one flattering sample.
- **Erinome:** That's it. Reason, compose, stay honest. That frames the rest of the talk.

### [SLIDE 7] sl_06_one-target-three-parameterizations-the-sha
**DIALOGUE:**
- **Iapetus:** Quick aside — this reminds me of how people insist Fahrenheit and Celsius are totally different, when really they're the same temperature, just relabeled.
- **Erinome:** That's a perfect frame, actually. In a talk on 'Diffusion Models and the Optimal Denoiser,' Chenyang shows three formulations you'll hear constantly are secretly the same thing.
- **Iapetus:** Name them for me slowly.
- **Erinome:** Denoising score matching — pointing toward higher-probability data. Noise prediction — guessing the noise added to a clean image. And flow-based generation — learning a velocity field that carries noise into data.
- **Iapetus:** And they all collapse into one target?
- **Erinome:** When you write out their optimal solutions and loss functions, yes — they all converge to an optimal denoiser.
- **Iapetus:** So why should a non-specialist care?
- **Erinome:** Because it means their differences are parameterization and numerics, not purpose. A trick proven for flow models can transfer to noise-prediction diffusion. That's what the next slides exploit.

### [SLIDE 8] sl_07_the-latent-space-is-not-neutral-local-rule
**DIALOGUE:**
- **Iapetus:** So these models don't denoise raw pixels?
- **Erinome:** Mostly no. They work in a compressed latent representation — a smaller coded version of the image. So the shape of that space limits what any denoiser can possibly do.
- **Iapetus:** This sounds like a flock of birds. Nobody's in charge, but they form a perfect shape from simple local rules.
- **Erinome:** That's exactly the metaphor for Self-Organized Representation Learning — SRL — from Junrong Lian, Weijian Deng, Pengxu Wei and colleagues in 'When Local Rules Create Global Order.'
- **Iapetus:** So instead of imposing structure top-down...
- **Erinome:** They pull similar latents together, push dissimilar ones apart, and coherent global order emerges on its own.
- **Iapetus:** Does it actually help the numbers?
- **Erinome:** FID — Fréchet Inception Distance, how close generated stats are to real, lower is better — drops from thirteen to nine-point-seven. Reconstruction PSNR gains over three decibels. The denoiser's only as good as the space it lives in.

### [SLIDE 9] sl_08_collapsing-the-trajectory-mean-flow-to-one
**DIALOGUE:**
- **Iapetus:** So if generation is transport along a path... can't we just take a shortcut?
- **Erinome:** That's the whole dream. It's the difference between driving every single block of a route versus knowing the average direction and jumping straight there.
- **Iapetus:** That's mean flow?
- **Erinome:** Yes — mean flow learns the average velocity across an entire interval, not the instantaneous velocity at each point. So one evaluation jumps most of the way from noise to data.
- **Iapetus:** And someone pushed it further?
- **Erinome:** Zhiqi Li, Yuchen Sun, Greg Turk and Bo Zhu, in 'Functional Mean Flow in Hilbert Space' — FMF. They generalize it from finite vectors to functions living in a Hilbert space, an infinite-dimensional space.
- **Iapetus:** Going infinite-dimensional sounds like overkill, though.
- **Erinome:** Because images at any resolution and 3D geometry are really continuous functions, not fixed pixel grids. FMF gets one-step generation for exactly those — the shared engine collapsed to a single step.

### [SLIDE 10] sl_09_reusing-computation-subspace-caching-and-r
**DIALOGUE:**
- **Iapetus:** Say you don't collapse all the way to one step. Isn't there still waste?
- **Erinome:** Tons. The trajectory is smooth, so adjacent steps compute nearly the same thing. So there's no reason to recompute. Cache and reuse.
- **Iapetus:** Cache what, exactly?
- **Erinome:** Features inside Diffusion Transformers — DiTs, the transformer backbone now standard for high-quality image and video, but whose iterative sampling is brutally expensive.
- **Iapetus:** And there's a clever paper here?
- **Erinome:** 'Forecast the Principal, Stabilize the Residual,' from Guantao Chen and colleagues. It splits cached features, forecasts the dominant part that evolves predictably, and separately steadies the smaller, jumpier residual.
- **Iapetus:** So accuracy holds while most of the work gets skipped. What about the output stage?
- **Erinome:** That's FlashDecoder — it kills the decoding bottleneck, hitting seventy-six-point-three frames per second in real time with minimal memory. Predictable evolution is what makes aggressive acceleration safe.

### [SLIDE 11] sl_10_grpo-in-plain-language-rewarding-a-group-n
**DIALOGUE:**
- **Iapetus:** We keep saying 'reinforcement learning.' Break it down for me like I'm five.
- **Erinome:** You teach by reward instead of copying answers. The model makes something, a reward says how good it was, and the model updates to make good outcomes more likely.
- **Iapetus:** Okay, and GRPO?
- **Erinome:** Group Relative Policy Optimization. Here's the analogy: instead of grading one essay against an absolute rubric, you have a student write several answers, then rank them against each other.
- **Iapetus:** So it skips learning some separate scoring network?
- **Erinome:** Right. For one prompt it draws a whole group of outputs, scores each, and defines an output's advantage as its score minus the group average. Beat your peers, get reinforced.
- **Iapetus:** And who's applying this to images and video?
- **Erinome:** Ni, Liang, Li and colleagues, in 'Seeing What Matters.' Their ViPO is a GRPO variant that aligns image and video generators with human preferences. That group recipe is what the next slides reshape.

### [SLIDE 12] sl_11_reshaping-the-reward-from-a-single-sample
**DIALOGUE:**
- **Iapetus:** Picture asking a generator for 'a person walking' and getting six clips that are basically identical. That's annoying.
- **Erinome:** Deeply. And it happens because standard preference training scores each output on its own — it never notices they're near-duplicates.
- **Iapetus:** So how do you reward variety?
- **Erinome:** Kazimi, Dunlop and Yanardag do it in DPP-GRPO. A Determinantal Point Process is just a math tool that rewards a whole set for being diverse.
- **Iapetus:** So a seventh clip that looks like the others earns...?
- **Erinome:** Diminishing returns. It pushes the model toward distinct camera motions and layouts while still matching the prompt.
- **Iapetus:** And in still images there's a similar issue?
- **Erinome:** An 'identity crisis' — faces collapsing to one look. Borse, Farhadzadeh, Hayat and Porikli fix it by rewarding intra-image and group identity diversity directly. Diversity becomes the objective.

### [SLIDE 13] sl_12_where-does-the-reward-come-from-self-impro
**DIALOGUE:**
- **Iapetus:** Here's the question that keeps nagging me: where does the reward even come from?
- **Erinome:** That's the right thing to be nervous about. Every reward-driven method is only as trustworthy as the judge behind it.
- **Iapetus:** And in text-to-image, what does that judge tend to miss?
- **Erinome:** Object-level hallucination — the model renders objects the prompt never asked for, or quietly drops ones it did.
- **Iapetus:** So who tackles that?
- **Erinome:** Oh, Kim, Chi and Kim with OSPO — Object-Centric Self-Improving Preference Optimization. It builds a loop that constructs its own preference pairs, focused on individual objects, no external reward model needed.
- **Iapetus:** So the model both generates and supplies its own correction. Isn't that a little too cozy?
- **Erinome:** That's the honest risk — correlated failure. If its own judgment misses an error, it'll happily reward itself for reproducing it. Same caveat as the self-critic.

### [SLIDE 14] sl_13_making-grpo-efficient-and-honest-for-flow
**DIALOGUE:**
- **Iapetus:** So GRPO's great, but I heard it's awkward to run on flow-based generators. Why?
- **Erinome:** GRPO needs randomized, sampled trajectories, but flow models are deterministic. So normally you convert the flow into a stochastic differential equation just to inject that randomness.
- **Iapetus:** That sounds like a lot of extra machinery.
- **Erinome:** It is. Neighbor GRPO rethinks it entirely — up to a twelve-times training speed-up without that SDE conversion. That fix is specific to flow models. Pro-GRPO is a more general GRPO fix: it dynamically expands and prunes trajectories, spending compute on the promising paths.
- **Iapetus:** Efficiency solved. But what about honesty?
- **Erinome:** That's the other half. GRPO relentlessly maximizes reward, so it'll exploit any loophole — reward hacking, where scores climb but real quality doesn't.
- **Iapetus:** The classic teaching-to-the-test problem.
- **Erinome:** Adv-GRPO, another general GRPO variant, is built to mitigate that, lifting quality and alignment across multiple metrics at once, so the model can't inflate one score while quietly wrecking others.

### [SLIDE 15] sl_14_why-text-alone-fails-as-a-machine-control
**DIALOGUE:**
- **Iapetus:** Okay try this: type 'add rain to this photo' into a top editor. Sounds simple.
- **Erinome:** You'd think. But Elezabi, Zamfir, Wu and Timofte, in Language-Free Generative Editing from One Visual Example, show these best text-guided editors — where you edit by typing an instruction — surprisingly struggle with exactly that.
- **Iapetus:** Rain and blur? The everyday stuff?
- **Erinome:** The everyday stuff. Their diagnosis: natural language is a weak, inconsistent signal for low-level visual effects. You end up hunting for a magic phrase.
- **Iapetus:** The word-lottery. So what's their alternative?
- **Erinome:** Change the contract. Instead of a sentence, you give one before-and-after example, and the model infers the transformation from the demonstration.
- **Iapetus:** Show, don't tell.
- **Erinome:** Text becomes one control channel among several — and geometry, appearance, and transformation are often easier to specify outside language entirely.

### [SLIDE 16] sl_15_preserving-identity-from-multi-subject-ima
**DIALOGUE:**
- **Iapetus:** Ever try to put two friends in one generated photo and one comes out wearing the other's face? That's the nightmare here.
- **Erinome:** That's exactly what MultiCrafter, from Wu, Jiang, Lu and colleagues, tackles — several user-provided subjects in one image, each staying recognizable.
- **Iapetus:** How do you stop the face-bleed?
- **Erinome:** Two ingredients. A disentangled-attention design keeps one subject's features from leaking into another, and identity-aware preference alignment rewards outputs that keep each subject faithful — not just pretty.
- **Iapetus:** And in video that problem must get way worse.
- **Erinome:** It becomes identity swapping across a whole clip. Wang, Sheng, Cai and colleagues built AnyID for that — identity-preserving generation from any reference: a face, a portrait, another video.
- **Iapetus:** But references can disagree with each other, right?
- **Erinome:** Right, so AnyID uses a primary-reference paradigm and RL fine-tuning to lock identity across pose, expression, and time. Fidelity is a compound property.

### [SLIDE 17] sl_16_disentangled-concepts-and-structured-condi
**DIALOGUE:**
- **Iapetus:** Imagine one overloaded email trying to say who, where, what style, and how — all in one sentence. It'd be a mess.
- **Erinome:** That's the whole problem this slide fixes. Kim, Kwon, Lee and colleagues built ConceptPrism to disentangle personalized concepts — so a subject's identity doesn't get tangled with its background or style.
- **Iapetus:** How does it isolate what's truly the subject?
- **Erinome:** It optimizes residual tokens using cross-image comparison and an exclusion loss — it looks across several images of the same concept, keeps what's shared, and pushes away what's incidental.
- **Iapetus:** And there's a more explicit control approach too?
- **Erinome:** Sangare, Maglo, Chaouch and Luvison use trainable adapters to inject depth maps and semantic segmentation directly, plus x0-supervision — supervising against the predicted clean image, not the noise — for faster training.
- **Iapetus:** So the common thread is architectural?
- **Erinome:** Don't cram geometry, identity, and appearance into one sentence — route each through its own dedicated channel.

### [SLIDE 18] sl_17_sliders-and-adaptive-prompts-control-as-a
**DIALOGUE:**
- **Iapetus:** Most editing feels like a light switch — on or off. But I usually want a dimmer.
- **Erinome:** That's precisely SliderEdit. It turns editing into a continuous dial through selective token adapters — smoothly increase or decrease how strongly one instruction applies.
- **Iapetus:** So 'slightly more rain,' not maximal rain.
- **Erinome:** A shared low-rank adaptation mechanism lets specific instruction tokens carry that adjustable strength. Edits become an axis, not a toggle.
- **Iapetus:** And there's a second angle on control?
- **Erinome:** Kim, Mo, Rizve and colleagues, in 'Rethinking Prompt Design for Inference-time Scaling,' look at text-to-visual generation. Precise alignment often fails on the first try — so instead of just drawing more samples from a fixed prompt, they adaptively revise the prompt during inference.
- **Iapetus:** So both say: control is somewhere to spend compute.
- **Erinome:** Right. Identity, examples, adapters, sliders — each adds real, inspectable control that text alone just can't.

### [SLIDE 19] sl_18_long-video-is-a-memory-problem-not-just-a
**DIALOGUE:**
- **Iapetus:** Here's a weird failure: a video where every frame is smooth, but the main character's face quietly changes halfway through.
- **Erinome:** That's the whole shift moving from images to video. You can generate every frame beautifully and still tell an incoherent story — a character morphs, an object teleports, a scene forgets itself.
- **Iapetus:** So it's a memory problem, not just a make-it-longer problem.
- **Erinome:** Yao, Li, Gao and colleagues built Narrative Weaver around controllable long-range visual consistency through multi-modal conditioning — not just generating longer and hoping.
- **Iapetus:** Is there a more efficient way to keep things stable?
- **Erinome:** TempoMaster, from Ma, Liu, Wang and colleagues — next-frame-rate prediction. It first lays down a sparse temporal blueprint, a coarse skeleton of the whole video.
- **Iapetus:** And then fills in detail?
- **Erinome:** Progressively raises the frame rate with parallel inference. Global structure fixed early, fine motion filled in consistently around it.

### [SLIDE 20] sl_19_making-motion-obey-physics-without-retrain
**DIALOGUE:**
- **Iapetus:** You've seen those AI clips where a ball rolls off a table and just... floats. Or two objects pass through each other.
- **Erinome:** Constantly. A video generator learns physics only implicitly from data, so it produces motion that looks fluid but is physically impossible.
- **Iapetus:** How do you enforce real physics without retraining the whole model?
- **Erinome:** Foo, Huang, Lattas and colleagues propose PSIVG — Physical Simulator In-the-Loop Video Generation. They literally put a physics engine inside the generation loop, steering motion toward what the simulator says should happen.
- **Iapetus:** And no retraining the base model?
- **Erinome:** None. That's the point. The simulator supplies the physics, and the base generator stays exactly as it was.
- **Iapetus:** So physics becomes an inference-time control, bolted on?
- **Erinome:** That's the lesson. Coherence layered onto an existing model — not baked in through expensive retraining.

### [SLIDE 21] sl_20_test-time-self-improvement-agents-that-ref
**DIALOGUE:**
- **Iapetus:** Quick aside — think of how a good writer works: draft, reread, wince, rewrite. Nobody nails it in one pass.
- **Erinome:** That's the perfect frame for this. Do Xuan Long, Wan, Nakhost and colleagues present VISTA — a Test-Time Self-Improving Video Generation Agent — that turns one forward pass into a systems loop.
- **Iapetus:** So the model drafts and then critiques itself?
- **Erinome:** A multi-agent system runs a six-step self-refining process: agents generate a candidate, inspect it, diagnose weaknesses, then re-prompt or re-generate. It improves at test time, no weight changes.
- **Iapetus:** And it's not just about the picture being prettier?
- **Erinome:** No — it improves visual fidelity, audio quality, and cross-modal alignment, the exact places long video breaks down.
- **Iapetus:** So it's the self-critic idea from earlier, but for a whole clip.
- **Erinome:** Right — the critic now operates over an entire spatiotemporal-plus-audio artifact. Generation as a closed feedback pipeline.

### [SLIDE 22] sl_21_toward-holistic-digital-humans-across-text
**DIALOGUE:**
- **Iapetus:** So what's the ultimate stress test for everything we've covered?
- **Erinome:** A talking, moving digital human. Bao, Liu, Yu and colleagues present Archon — a unified multimodal model for holistic digital human generation spanning text, audio, motion, and visuals in one framework.
- **Iapetus:** Why is a digital human the hardest case?
- **Erinome:** Because everything has to hold at once. Facial identity must persist frame to frame, speech must stay aligned to lip motion, and body action must stay physically coherent — simultaneously.
- **Iapetus:** Which is why you can't just staple single-modality tools together?
- **Erinome:** Exactly their argument — you need a fully pretrained unified model. And this ties the whole section up.
- **Iapetus:** Connect the dots for me.
- **Erinome:** Narrative Weaver gave consistency, the simulator-in-the-loop work gave physics, VISTA gave a self-improving loop, and the long-video work gave long horizons. Archon is where they must all cohere in one system.

### [SLIDE 23] sl_22_anonymization-as-generation-rewriting-sens
**DIALOGUE:**
- **Iapetus:** Uncomfortable question: what's actually inside the giant datasets these models train on?
- **Erinome:** Sometimes identifiable, sensitive content — and models trained on it can memorize and later leak it. That's the fact Minh Dinh and SouYoung Jin start from in Unsafe2Safe.
- **Iapetus:** So do they just blur or throw out those images?
- **Erinome:** No — that's the clever part. A fully automated pipeline first detects privacy-prone images, then uses multimodally guided diffusion editing to rewrite only the sensitive regions.
- **Iapetus:** Why generate a replacement instead of just redacting?
- **Erinome:** Because the edited image must retain downstream utility — a model trained on the anonymized data should still do its job.
- **Iapetus:** So there are two ways to fail at once.
- **Erinome:** Too little anonymization leaves identity recoverable; too much erases the very content the dataset was meant to teach. You have to thread both.

### [SLIDE 24] sl_23_cross-modal-jailbreaks-when-image-and-text
**DIALOGUE:**
- **Iapetus:** Think of a coordinated heist. One partner distracts the guard while the other slips through the door.
- **Erinome:** That's the exact shape of this attack. First, Image-to-Video — I2V — turns a still image plus a text prompt into dynamic video. Great creative control.
- **Iapetus:** And that control becomes a weakness?
- **Erinome:** Songping Wang, Yueming Lyu, Jie Qin and colleagues show it in RunawayEvil. Their framework pairs text jailbreak instructions with tampering of the reference image, and keeps evolving those coordinated attacks against I2V models.
- **Iapetus:** So it's the image and the prompt working together?
- **Erinome:** Exactly. Earlier jailbreaks that only perturbed the text mostly failed on I2V safety mechanisms. The coordinated version reaches state-of-the-art attack success.
- **Iapetus:** Which means checking each modality on its own isn't enough.
- **Erinome:** Right. Defenses have to reason about cross-modal intent, iterative attacks, and the generated motion itself — not just the caption or the first frame.

### [SLIDE 25] sl_24_watermarking-that-survives-visual-paraphra
**DIALOGUE:**
- **Iapetus:** Imagine an invisible signature on a document — useless if someone can trace over it and it vanishes.
- **Erinome:** That's the watermarking problem exactly. After anonymization and attack defense, provenance is the last question: can we later tell an output was machine-generated?
- **Iapetus:** And who's working on a signature that survives?
- **Erinome:** Shreyas Dixit, Ashhar Aziz, Vasu Sharma and colleagues introduce PECCAVI — a distortion-free watermark that embeds a signal without visibly degrading the image, engineered to resist AI-based paraphrase attacks.
- **Iapetus:** What's a visual paraphrasing attack, exactly?
- **Erinome:** An automated rewrite of an AI image that keeps its look but strips or scrambles the watermark. Their work shows how brittle prior methods are under that pressure.
- **Iapetus:** So safety isn't a bolt-on.
- **Erinome:** Right — anonymization, cross-modal defense, and watermarking all have to live inside the pipeline, because the control we celebrated expands the risk in equal measure.

### [SLIDE 26] s-resources
**DIALOGUE:**
- **Iapetus:** So if I had to keep just one idea from all of this?
- **Erinome:** Generation stopped being about the prettiest single sample. It's now about reasoning, control, and staying honest — as a whole pipeline.
- **Iapetus:** And for anyone who wants to go deeper?
- **Erinome:** The most-cited works are up on screen — the talks, the benchmarks, the papers. Great starting points, all of them.
- **Iapetus:** And the full list?
- **Erinome:** It's in the linked analysis report, in one place. Go follow the threads that grabbed you.
- **Iapetus:** Thanks for thinking out loud with us.
- **Erinome:** See you in the next one.
