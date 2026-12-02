# Structured Presenter Script (NotebookLM two-host, engaging draft)

### [SLIDE 1] sl_01_efficient-scalable-on-device-and-test-time
**DIALOGUE:**
- **Iapetus:** Okay, big framing question to start: for years, when someone said they wanted an efficient model, what did they actually mean?
- **Erinome:** Almost always: make it smaller. Fewer parameters, lower precision, a leaner architecture. And that's exactly the assumption this whole deck is going to poke at.
- **Iapetus:** Poke at how?
- **Erinome:** The CVPR 2026 corpus reframes efficiency around three ideas — moving from smaller models to smarter compute allocation, admitting that token pruning works but importance has limits, and this crossroads of whether you delete evidence or just defer interaction.
- **Iapetus:** So it's less 'shrink the thing' and more 'spend effort only where it's needed.'
- **Erinome:** And everything we claim today comes from named papers, talks, and people — no hand-waving.

### [SLIDE 2] s-events
**DIALOGUE:**
- **Iapetus:** Before we dig in, give me the lay of the land. What are the headline talks?
- **Erinome:** A really fun spread. There's 'Blend-Skip,' about early-exit object detection running onboard nano-drones — literally efficiency on a flying chip. And 'Agentic Visual Intelligence on the Edge,' which is about smart perception running right on your device.
- **Iapetus:** Ooh, and I saw something about test-time training?
- **Erinome:** Right, 'ViT3' — test-time training with convolutional inner models hitting linear complexity. Plus 'Points-Long,' a dual-mode token trick that boosts throughput, and a Qualcomm session on deploying models on real hardware.
- **Iapetus:** And the papers everyone keeps citing?
- **Erinome:** TransPrune, iSHIFT, HAWK, VISion On Request, and the cluster-aware upcycling paper for Mixture-of-Experts. Those names will recur — think of them as our recurring cast.

### [SLIDE 3] sl_02_from-static-compression-to-conditional-com
**DIALOGUE:**
- **Iapetus:** So here's the core idea. Old efficiency was like buying a smaller car so every trip burns less fuel — even the trip to the mailbox.
- **Erinome:** That's the picture. Same reduced model for every input, whether the task is trivial or brutally hard. The new question flips it: which computation does this particular input actually need?
- **Iapetus:** So keep the full car, but don't fire the engine for the mailbox run.
- **Erinome:** And it helps to organize this new thinking around three control levers. First, admission control — reduce what even enters an expensive stage, like pruning visual tokens or skipping frames.
- **Iapetus:** That's the bouncer at the door.
- **Erinome:** Nice. Second, interaction control — keep everything but restrict which parts talk to each other. Third, adaptation control — restrict which parameters update after deployment.
- **Iapetus:** And do we have a concrete example of lever one?
- **Erinome:** TransPrune, from Ao Li, Gustavo Carneiro and colleagues — a training-free policy that picks which visual tokens to keep, and cuts inference cost by more than half without retraining.

### [SLIDE 4] sl_03_prune-visual-tokens-where-they-cost-the-mo
**DIALOGUE:**
- **Iapetus:** Let me anchor this in a number. How much of the cost is even the image?
- **Erinome:** In a large vision-language model — a system that takes in images and text together — a single image can become hundreds or thousands of tokens before one word of text is generated. That visual workload often dominates the whole inference bill.
- **Iapetus:** Wait, tokens for an image? I thought tokens were words.
- **Erinome:** Good catch. The model chops the image into patches and turns each patch into a vector — that vector is a visual token, sitting right alongside the text ones.
- **Iapetus:** And TransPrune decides which of those to throw out?
- **Erinome:** Exactly, using two signals. Transition variation — how much a token's representation changes as it moves through the network — and instruction-guided attention, weighting tokens by relevance to the actual question.
- **Iapetus:** So the headline?
- **Erinome:** More than fifty percent fewer TFLOPs — the raw arithmetic — with task performance held. The caveat: deep in the network those signals can get noisy, which sets up our next warning.

### [SLIDE 5] sl_04_slow-fast-agents-allocate-compute-only-whe
**DIALOGUE:**
- **Iapetus:** Okay, this next result actually made me sit up. A tiny model beating a giant?
- **Erinome:** It did. Meet I-Shift, from Sarthak Mehrotra, Sairam VC Rebbapragada, Mani Bonthu and Vineeth Balasubramanian. It's a GUI agent — a model that operates a graphical interface by looking at the screen and deciding where to click or type.
- **Iapetus:** Like a bot that uses your apps for you.
- **Erinome:** Right. Its trick is adaptive slow-fast reasoning. A cheap fast path handles routine steps, and an expensive slow perception path only kicks in when the task needs precise visual grounding — accurately locating some tiny button on screen.
- **Iapetus:** So it's admission control, but for whole reasoning steps, not tokens.
- **Erinome:** And the number: I-Shift at 2.5 billion parameters matches or beats models with 12 and 27 billion — five to ten times larger.
- **Iapetus:** Because it spends effort only where it's needed.
- **Erinome:** That's the whole thesis in one datapoint. Difficulty-awareness, not raw scale, is what actually delivers usable efficiency.

### [SLIDE 6] sl_05_route-capacity-don-t-just-add-it-cluster-a
**DIALOGUE:**
- **Iapetus:** Here's an analogy I want to test. A Mixture-of-Experts is like a hospital — lots of specialists, but you only see the one you need.
- **Erinome:** That's a clean one. A Mixture-of-Experts, or MoE, holds many specialized sub-networks called experts, and for each input a router activates only a few. So capacity grows without every input paying for all of it.
- **Iapetus:** Conditional computation baked into the architecture itself.
- **Erinome:** Now, upcycling means taking an already-trained dense model and converting it into an MoE instead of training from scratch. But naive sparse upcycling hits routing collapse.
- **Iapetus:** Collapse meaning
- **Erinome:** Precisely — the lazy router dumps everything on a few experts, wasting the specialization. Sanghyeok Chu, Gwangmo Song, Honglak Lee, Bohyung Han and colleagues fix it with cluster-aware upcycling.
- **Iapetus:** How?
- **Erinome:** They initialize experts around natural clusters in the data, so the router has real signal to specialize on. Together with TransPrune's tokens and I-Shift's steps, that completes the picture — conditional computation at every level.

### [SLIDE 7] sl_06_what-visual-tokens-are-and-why-they-domina
**DIALOGUE:**
- **Iapetus:** Let's really nail down these visual tokens, because they keep coming up.
- **Erinome:** Worth it. A vision-language model, or VLM, doesn't read an image directly. It cuts the image into patches, encodes each patch as a vector — a visual token — and runs those through the same transformer as the text tokens.
- **Iapetus:** And there are a lot of them.
- **Erinome:** A single high-res image can produce hundreds or thousands. The visual context dwarfs the text, and it dominates both attention cost and the memory in the key-value cache.
- **Iapetus:** Give me the number that makes it real.
- **Erinome:** HAWK, from Qihui Zhu, Tao Zhang and colleagues — a head-importance-aware pruning method — removes 80.2% of visual tokens while keeping 96.0% of performance.
- **Iapetus:** Eighty percent gone and it barely notices?
- **Erinome:** A 1.34x speedup, and the KV cache shrinks from 668 megabytes to 148. Most visual tokens are just redundant for a given query — dropping them is the single biggest lever in the visual pipeline.

### [SLIDE 8] sl_07_task-structure-makes-token-pruning-far-mor
**DIALOGUE:**
- **Iapetus:** Quick aside — think about how you skim a page yourself. You don't read the margins, the header, the blank half of the sheet. Your eyes jump straight to the paragraph that answers your question.
- **Erinome:** That's actually the perfect intuition for this one. Not all images are equally hard to prune. A document page is structurally sparse — big regions are blank, decorative, or just irrelevant, so an importance score has an obvious signal to latch onto.
- **Iapetus:** So a document is easy mode for pruning.
- **Erinome:** Comparatively, yes. DocPrune, from Joonmyung Choi, Sanghyeok Lee and colleagues, exploits it with three cues at once: background awareness to drop empty regions, question relevance to keep tokens near the answer, and comprehension awareness for tokens the model actually reasons over.
- **Iapetus:** And the payoff?
- **Erinome:** Roughly 3.0x to 3.3x throughput, no extra training, just attached to a model.
- **Iapetus:** So there's no one universal pruning recipe.
- **Erinome:** Right — document QA has a totally different evidence distribution than, say, spatial counting. Pruning works best where the task itself tells you which tokens matter.

### [SLIDE 9] sl_08_the-information-horizon-when-importance-ca
**DIALOGUE:**
- **Iapetus:** Provocative question: is a smarter pruning policy always better than dumb luck?
- **Erinome:** You'd assume yes. But deep in the network, that assumption breaks. Yahong Wang, Juncheng Wu and colleagues, in 'When Token Pruning is Worse than Random,' find something they call an information horizon.
- **Iapetus:** An information horizon — meaning?
- **Erinome:** Beyond a certain depth, attention has mixed the visual tokens together so thoroughly that no single token carries locally separable importance anymore. Your fancy ranking can end up no better than random — sometimes worse.
- **Iapetus:** Worse than random?! How does trying to be smart lose to a coin flip?
- **Erinome:** Because attention weights describe internal routing, not causal necessity. So your clever score becomes a noisy estimator whose errors systematically delete useful evidence.
- **Iapetus:** So what's the fix?
- **Erinome:** A discipline shift. Random pruning, uniform sampling, fixed-stride selection — those become mandatory baselines. Any learned selector must justify both its overhead and a genuine win over that random floor.

### [SLIDE 10] sl_09_from-flops-to-measured-latency-and-joint-p
**DIALOGUE:**
- **Iapetus:** Here's my worry: cutting FLOPs sounds like cutting calories. But you can eat fewer calories and still feel slower, right?
- **Erinome:** Great instinct. A method that cuts theoretical multiply-adds doesn't automatically run faster. Irregular token dropping introduces gathers, dynamic shapes, and synchronization that a real runtime handles badly.
- **Iapetus:** So the arithmetic drops but the clock doesn't.
- **Erinome:** That's why Zimeng Wu, Yunhong Wang and colleagues, in 'Collaborative Multi-Mode Pruning for Vision-Language Models,' prune along two axes at once — tokens and parameters.
- **Iapetus:** And they actually time it?
- **Erinome:** On a real RTX 4090 GPU. Measured speedups with accuracy held, not FLOP counts alone.
- **Iapetus:** So the section's rule of thumb?
- **Erinome:** Prune where the signal is reliable, treat random retention as a floor, and confirm savings as wall-clock latency and memory on the target device. Measure efficiency at the level where you claim it — never infer it from an idealized operation count.

### [SLIDE 11] sl_10_delete-evidence-or-defer-interaction
**DIALOGUE:**
- **Iapetus:** So we hit the fork the whole deck's been circling. What's the actual choice?
- **Erinome:** Every efficiency method for vision-language models faces one crossroads: do you throw visual tokens away, or keep them and just be stingier about how often vision and language talk to each other?
- **Iapetus:** And deleting is the aggressive option.
- **Erinome:** It's lossy compression — biggest savings, but it permanently forecloses evidence the model might have needed later. That bites hardest when the relevant image region only becomes clear after several reasoning steps.
- **Iapetus:** Like tossing a document before you realize the answer was in a footnote.
- **Erinome:** VISion On Request — VISOR — from Adrian Bulat, Alberto Baldrati, Ioannis Maniadis Metaxas, Yassine Ouali, and Georgios Tzimiropoulos, takes the opposite bet.
- **Iapetus:** Which is?
- **Erinome:** Keep the complete visual-token set, but dynamically select sparse vision-language interactions, spending that expensive cross-modal coupling only on hard samples. It defers access to evidence rather than eliminating it.

### [SLIDE 12] sl_11_move-selection-upstream-for-long-video
**DIALOGUE:**
- **Iapetus:** Video has to make all of this worse, right?
- **Erinome:** Dramatically. Token counts grow across space and time, redundant frames pile up, and at high resolution the vision encoder itself becomes a dominant cost.
- **Iapetus:** And most pruning happens after encoding — so you've already paid the bill.
- **Erinome:** That's the trap. You paid to look before you decided what mattered. Attend Before Attention, from Baifeng Shi, Stephanie Fu, Long Lian, Hanrong Ye, David Eigen, and Aaron Reite, moves selection upstream.
- **Iapetus:** Upstream how?
- **Erinome:** An autoregressive gazing policy — what the model inspects next depends on what it's already seen. Like your eyes scanning a room, not photographing every square inch.
- **Iapetus:** And the payoff numbers?
- **Erinome:** 4x to 100x token reduction and up to 19x acceleration — on 1,000-frame, 4K video. It beats uniform frame sampling because redundancy in video is so wildly non-uniform.

### [SLIDE 13] sl_12_standby-vs-focus-dual-mode-token-compressi
**DIALOGUE:**
- **Iapetus:** So instead of keep-or-delete, is there a middle setting?
- **Erinome:** There is. Points-Long uses dual-mode token compression. Think of your computer: a few apps in the foreground getting full attention, and a bunch minimized in the background, cheaply kept alive.
- **Iapetus:** Foreground and background for tokens.
- **Erinome:** Exactly — a small focus set gets full attention, everything else sits in a low-cost standby state. And crucially, a standby token can be promoted back to focus if later generation reveals it matters.
- **Iapetus:** So nothing's actually thrown out.
- **Erinome:** Right, it's the deferral philosophy pushed into decoding itself. Evidence stays recoverable.
- **Iapetus:** Does that cost you the speed, though?
- **Erinome:** Barely — up to a 6.2x increase in LLM generation throughput. You get most of aggressive pruning's speed while keeping the safety margin high-recall video tasks need.

### [SLIDE 14] sl_13_compress-the-cache-not-the-evidence
**DIALOGUE:**
- **Iapetus:** But keeping everything isn't free either, is it?
- **Erinome:** No — retention costs memory. For long contexts, the key-value cache, which stores past attention state, becomes the binding constraint. Refuse to delete, and you have to make retention affordable somehow.
- **Iapetus:** So the problem moves from the tokens to the memory system.
- **Erinome:** Fatih Ilhan, Gaowen Liu, Ramana Rao Kompella, Selim Furkan Tekin, Tiansheng Huang, and Zachary Yahn tackle it with attention-aware inference optimization.
- **Iapetus:** Give me the mechanism concretely.
- **Erinome:** Multi-head SVD — a low-rank factorization, basically summarizing the stored keys and values compactly — plus attention-aware partial decompression that restores only what a given attention step actually reads.
- **Iapetus:** Like keeping files zipped and only unzipping the one you open.
- **Erinome:** Perfect. Up to 5x memory reduction with no significant performance loss — so you can defer rather than delete, and still fit the device's memory budget.

### [SLIDE 15] sl_14_why-flops-mislead-latency-lives-in-operato
**DIALOGUE:**
- **Iapetus:** This reminds me of the old racing truism people repeat: the fastest car on paper isn't the one that wins — it's the one that finishes without overheating.
- **Erinome:** That's almost exactly the point here. A FLOP count tells you how much arithmetic a network does, but nothing about whether the target chip can actually schedule that arithmetic efficiently.
- **Iapetus:** So the paper spec lies.
- **Erinome:** The Qualcomm deployment talk optimizes and quantizes models for Snapdragon hardware and measures CPU utilization, memory, and frame rate over long runs — showing that long-term stability, not peak speed, is what breaks or makes an edge deployment.
- **Iapetus:** And the image-generation angle?
- **Erinome:** The mobile high-fidelity generation talk wins big speedups by targeting native runtimes like Core ML and ONNX — keeping execution on operators the device supports natively.
- **Iapetus:** What happens if it doesn't?
- **Erinome:** In principle, a leaner model that keeps falling back to CPU because an operator's unsupported can lose to a heavier one that stays on the NPU. That's the kind of ranking flip FLOPs alone can't reveal.

### [SLIDE 16] sl_15_skip-work-before-it-costs-you-admission-co
**DIALOGUE:**
- **Iapetus:** Back to admission control — but now on truly tiny hardware. Give me the vivid case.
- **Erinome:** Blend-Skip is an early-exit object detector built for nano-drones — flying platforms with almost no memory and no room for a full backbone on every frame.
- **Iapetus:** So it can't afford to think about every frame.
- **Erinome:** Right. Its trick is admission control: it detects and skips empty frames, so the expensive detection path never fires when there's nothing to find — more throughput, accuracy held.
- **Iapetus:** So early exit works best when the gate means something real.
- **Erinome:** Exactly — an empty scene, not some arbitrary confidence threshold buried deep in the network. And there's a second one, MVP, from Lee, Ye, Kim and Han.
- **Iapetus:** Attacking what cost?
- **Erinome:** The codec. A unified multi-task path that avoids reconstructing full RGB frames — up to 89% lower latency than a CPU codec pipeline. Not a smaller model; a deleted stage.

### [SLIDE 17] sl_16_co-design-the-operator-not-just-the-model
**DIALOGUE:**
- **Iapetus:** Here's an analogy: sometimes you don't need a faster recipe — you need to rearrange the kitchen.
- **Erinome:** That's exactly co-design. Seele targets real-time 3D Gaussian Splatting — a rendering technique that draws a scene from thousands of small overlapping blobs — running directly on mobile.
- **Iapetus:** Blobs for a whole 3D scene?
- **Erinome:** Yep, thousands of little fuzzy ellipsoids. Seele uses contribution-aware rasterization: figure out which Gaussians actually matter to each pixel, and preprocess the rendering to match the GPU. Up to 6.3x speedup, 39.1% smaller.
- **Iapetus:** Same arithmetic, rearranged kitchen.
- **Erinome:** And Foundry, from Letellier, Srivastava, Jurie and Sharma, distills big 3D foundation models into a student that captures a scene with just 16 super tokens.
- **Iapetus:** Sixteen tokens for a whole scene — what's the catch?
- **Erinome:** You must verify the geometry survives. A tiny token count only helps if downstream quality actually holds on the real device.

### [SLIDE 18] sl_17_prove-it-on-the-target-hardware-from-aipc
**DIALOGUE:**
- **Iapetus:** Alright, the ultimate stress test. What's the most extreme place someone actually ran this stuff?
- **Erinome:** Let me build to it. The demos in the 'Agentic Visual Intelligence on the Edge' talk — forensic search, human pose and gaze estimation, virtual try-on — run live on edge hardware like an AIPC, an AI-capable personal computer, at low latency.
- **Iapetus:** Why does 'live on the device' matter so much?
- **Erinome:** Because running multiple concurrent workloads on the real device exposes memory and scheduling contention a benchmark table on a datacenter GPU simply hides.
- **Iapetus:** Okay, now hit me with the extreme one.
- **Erinome:** The Artificial Intelligence for Space work: a 12-watt, 32-TOPS edge computer running generative AI alongside vision workloads on a nanosatellite in low Earth orbit — with no active cooling.
- **Iapetus:** No fan in orbit. You can't exactly send a technician up.
- **Erinome:** That's the whole argument. No fan, no extra power, no server fallback. Efficiency there means watts, TOPS, thermals, and sustained behavior — things FLOPs can't touch.

### [SLIDE 19] sl_18_precision-as-a-resource-token-aware-and-se
**DIALOGUE:**
- **Iapetus:** New lever: precision. Think of it like image resolution, right? You can save space by using fewer bits.
- **Erinome:** Quantization means representing weights and activations with fewer bits — say 8 instead of 16 — to shrink memory and energy. But naive uniform quantization wrecks accuracy when you push really low.
- **Iapetus:** Because you blur everything equally, even the important stuff.
- **Erinome:** Right. The talk 'One Model, Many Precisions' shows token-aware and truncation-based methods hold accuracy at ultra-low bitwidths far better. And MasQuant, a modality-aware smoothing quantizer, delivers lossless W8A8 with a 2.5x speedup over FP16.
- **Iapetus:** By treating vision and text activations differently?
- **Erinome:** Exactly that. And SegQuant carries the idea into diffusion models — the networks behind image synthesis — assigning bit-width by what a region semantically represents.
- **Iapetus:** So the theme across all three?
- **Erinome:** Precision is a resource to allocate conditionally — not one knob you turn down everywhere.

### [SLIDE 20] sl_19_forward-only-sensitivity-for-mixed-precisi
**DIALOGUE:**
- **Iapetus:** Okay, if precision is per-component, who decides which parts can go low-bit?
- **Erinome:** That's the mixed-precision allocation problem, and it's genuinely hard. The EDGE 2026 workshop paper 'A KL Lens on Quantization' proposes a fast, forward-only sensitivity measure.
- **Iapetus:** Forward-only meaning no backprop?
- **Erinome:** Right. It uses Kullback-Leibler divergence — a standard way to measure how much two probability distributions differ — to estimate how much a layer's output shifts under quantization, all in forward passes.
- **Iapetus:** Why does 'no backprop' matter so much?
- **Erinome:** Backprop is expensive and memory-hungry. A forward-only signal ranks sensitivity in a single pass instead of a costly gradient search.
- **Iapetus:** And where does this really pay off?
- **Erinome:** Hybrid SSM-Transformer models — state-space models, which are efficient near-linear sequence layers, mixed with attention. Different components tolerate quantization very differently, so cheap, fast ranking makes allocation practical at deployment scale.

### [SLIDE 21] sl_20_architecture-search-with-budgets-and-llm-d
**DIALOGUE:**
- **Iapetus:** Here's a story people in the field love to tell: the earliest architecture searches reportedly chewed through staggering amounts of compute just to discover a network only a little better than what humans had already hand-designed.
- **Erinome:** And that sting is exactly the problem Yi Fan and Yu-Bin Yang name in 'Vision-Oriented Lightweight Neural Architecture Search.' Neural Architecture Search, or NAS, automates network design, but it's trapped by an accuracy-efficiency tension — fully evaluating every candidate is ruinously expensive.
- **Iapetus:** So how do they cut the bill?
- **Erinome:** Budget-adaptive evaluation — spend more measurement on promising candidates, cut off weak ones early. Search itself becomes conditional resource allocation.
- **Iapetus:** Very on-theme. And there's an LLM twist?
- **Erinome:** The talk 'From Memorization to Creativity' uses a large language model as a closed-loop designer — it proposes executable networks, sees how they run on the real device, and iterates.
- **Iapetus:** So it's designing against measured latency, not proxy FLOPs.
- **Erinome:** Exactly — search becomes a feedback-driven design loop grounded in what actually happens on the chip.

### [SLIDE 22] sl_21_generative-models-at-the-edge-restoration
**DIALOGUE:**
- **Iapetus:** Can we actually run the big generative models on a phone yet?
- **Erinome:** Getting there. Latent diffusion models like Stable Diffusion 1.5 give powerful priors for image restoration, but Subhajit Sanyal, Srinivas Soumitri Miriyala and colleagues note in 'NanoSD' that their full pipelines are too heavy for edge devices.
- **Iapetus:** So NanoSD trims the pipeline?
- **Erinome:** Right — an edge-efficient foundation model for real-time restoration that keeps the prior's quality. And video hits the same wall, where 'Efficient Visual Generation on the Edge Device' shows linear and hybrid attention slashing the quadratic cost of video diffusion.
- **Iapetus:** Quadratic cost — meaning it explodes as the clip gets longer?
- **Erinome:** Attention normally scales with the square of sequence length; linear and hybrid variants make it near-linear, so memory stays flat as the clip grows.
- **Iapetus:** And the streaming session?
- **Erinome:** The '3rd Workshop on Efficient and On-Device Generation' closes the loop with custom operators and hardware-aware kernels — the operator co-design that makes a theoretically efficient generator actually real-time.

### [SLIDE 23] sl_22_two-meanings-of-test-time-scaling-spend-mo
**DIALOGUE:**
- **Iapetus:** 'Test-time scaling' — I keep hearing it mean two totally different things. Which is it?
- **Erinome:** Both, and confusing them causes bad engineering. First is adaptive inference: the parameters never change, but easy inputs take a short path and hard ones get more compute.
- **Iapetus:** So you think harder, but you don't rewire yourself.
- **Erinome:** Du, Wang, Zhang and colleagues show this in CATS — Competence Aware Test-time Scaling — using reinforcement learning to calibrate confidence, then routing only genuinely uncertain problems to expensive reasoning. More on why that works in a moment.
- **Iapetus:** And the second meaning?
- **Erinome:** Test-time learning — the model actually updates itself after deployment to handle data it never trained on. That's a whole different regime.
- **Iapetus:** Why riskier?
- **Erinome:** The instant weights, prompts, or layers change at inference, the system becomes stateful — drift, unbounded memory, per-device state that's hard to audit or roll back. The rest of the section separates these two, and makes the risky one affordable.

### [SLIDE 24] sl_23_routing-hard-cases-confidence-calibration
**DIALOGUE:**
- **Iapetus:** Spending more on hard cases sounds obvious. Where's the catch?
- **Erinome:** Knowing which cases are actually hard. It's like a student who's most confident on the questions they're getting wrong — a multimodal large language model, or MLLM, that's overconfident on wrong answers routes compute exactly where it does no good.
- **Iapetus:** So calibration is the whole ballgame.
- **Erinome:** Du, Wang and colleagues, in 'Linking Perception, Confidence and Accuracy in MLLMs,' treat confidence as a signal to be trained — reinforcement learning aligns stated certainty with actual correctness, so the routing decision itself is trustworthy.
- **Iapetus:** And that scaling slope of 3.65 — remind me what it means?
- **Erinome:** How fast accuracy rises per unit of extra inference budget. 3.65 is steep — each bit of compute buys a big gain because it's aimed at the right problems.
- **Iapetus:** So without good calibration?
- **Erinome:** You get a flat, wasteful slope. The lesson: adaptive inference isn't free geometry — the calibration step is where most of the engineering belongs.

### [SLIDE 25] sl_24_test-time-learning-made-affordable-linear
**DIALOGUE:**
- **Iapetus:** Okay, the riskier regime — updating the model after deployment. Wasn't that just too expensive to ship?
- **Erinome:** It was, and two works crack that open differently. Test-time training, or TTT, updates a small inner model on each incoming input so the network adapts to what it's currently seeing.
- **Iapetus:** Learning on the fly, per input. Sounds pricey.
- **Erinome:** That's why ViT3 uses convolutional inner models to get linear computational complexity for long visual sequences — outperforming standard vision transformers in throughput instead of paying TTT's usual quadratic cost.
- **Iapetus:** And the other barrier?
- **Erinome:** Backpropagation itself, which is often infeasible on tiny devices. Wang and Wang address it in FOZO — Forward-Only Zeroth-Order Prompt Optimization for Test-Time Adaptation.
- **Iapetus:** Test-time adaptation being?
- **Erinome:** Keeping a deployed model working as real-world data drifts. FOZO estimates updates using only forward passes and prompt tweaks — no gradient storage. Trade-off: many extra forward runs, so the win depends on how cheap those are on your chip.

### [SLIDE 26] sl_25_the-risk-ledger-selective-updates-drift-an
**DIALOGUE:**
- **Iapetus:** So even when adaptation is cheap, we still have to decide what to change. That feels like editing live production code.
- **Erinome:** That's a good way to feel the risk. You must decide which parameters to update, and that's a design problem with real stakes. Tenison, Chatterjee, Kawsar and Malekzadeh tackle the cost side in AdaBet.
- **Iapetus:** AdaBet does what, exactly?
- **Erinome:** It selects which layers to train without computing gradients for that selection, cutting memory since only part of the network needs optimizer and activation state.
- **Iapetus:** And the danger of picking wrong?
- **Erinome:** Update too few layers and you miss a real distribution shift; update the wrong ones and you corrupt representations that were working fine.
- **Iapetus:** So there's a governance question the frozen approaches never had.
- **Erinome:** Once ViT3, FOZO, or AdaBet-style updates run in the field: can you roll them back? Is per-user state isolated? How do you catch catastrophic drift? The research shows it's feasible — the missing piece is a shared safety protocol for on-device adaptation.

### [SLIDE 27] s-resources
**DIALOGUE:**
- **Iapetus:** So if I had to keep one thread from all of this?
- **Erinome:** Stop asking how to make the model smaller. Start asking which computation this input actually needs — and then prove the savings on the real device.
- **Iapetus:** Prune where the signal's reliable, defer instead of delete when you can, and never trust FLOPs alone.
- **Erinome:** That's the deck in one breath. The most-cited works are up on screen, and the full list is in the linked analysis report, with the details we skated over.
- **Iapetus:** So go read the ones that made you curious.
- **Erinome:** Please do. Thanks for thinking this through with us — go allocate your compute wisely.
