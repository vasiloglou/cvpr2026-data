# Structured Presenter Script (NotebookLM two-host, engaging draft)

### [SLIDE 1] sl_01_video-understanding-generation-and-world-m
**DIALOGUE:**
- **Iapetus:** Here's a question I want us to sit with today: what does it actually mean for a machine to understand a video?
- **Erinome:** And the honest answer this year is — not what we used to think. The whole field of video AI is regrouping around three things: understanding what happened, generating new footage, and predicting what comes next.
- **Iapetus:** Three separate jobs, right?
- **Erinome:** That's the twist. They're collapsing into one. The corpus keeps circling three ideas — that video AI is converging on latent state instead of raw frames, that strong video question-answering scores hide real temporal blindness, and that new benchmarks are finally testing interaction and transformation.
- **Iapetus:** And a paper like InternVideo-Next is where this frame gets set?
- **Erinome:** It's the anchor. And everything we say is tied to named work — real papers, real talks, real people from this program.

### [SLIDE 2] s-events
**DIALOGUE:**
- **Iapetus:** So before we go deep — what's the lay of the land? Who's on stage?
- **Erinome:** A great spread. There's the Time Blindness talk, whose SpookyBench benchmark found top vision-language models scoring a flat zero on purely temporal tasks. There's an Attention Knockout study peeking inside these models, and a DIG framework about which frames actually matter.
- **Iapetus:** Zero percent — okay, we have to come back to that.
- **Erinome:** We will. There's also a talk called Thinking with Drafts about efficient long-video reasoning, and a session from Jack Parker Holder framing Genie 3 as a first step toward open-ended world generation.
- **Iapetus:** And the papers people keep citing?
- **Erinome:** InternVideo-Next, VideoWorld 2, a physically controllable world model, FPS-Bench for high-frame-rate video, and BOP-ASK on object interaction. That's our map.

### [SLIDE 3] sl_02_three-video-tasks-one-shared-objective-mod
**DIALOGUE:**
- **Iapetus:** Okay, unpack this 'three jobs becoming one' idea for me.
- **Erinome:** Think of a stage play. The old way, a video model just watched the pixels flicker by, frame after frame. The new way, InternVideo-Next argues, is that the model should track the story underneath — which characters are on stage, where they moved, what caused what.
- **Iapetus:** So less 'what do the frames look like,' more 'what's the state of the scene right now.'
- **Erinome:** State means: which objects persist, how they move, what geometry they occupy, and what's causing what. Understand, generate, predict — all three become 'represent and update that evolving state.'
- **Iapetus:** But a model can make a gorgeous clip without tracking any of that, surely?
- **Erinome:** That's the whole point. Pretty pixels aren't proof of a coherent scene. So this crowd — InternVideo-Next on understanding, and Zhongwei Ren and Yunchao Wei's VideoWorld 2 on transferable knowledge — bets on latent state, not pixel fidelity, as the thing to get right.
- **Iapetus:** The story matters more than the scenery.

### [SLIDE 4] sl_03_understanding-as-latent-world-modeling-int
**DIALOGUE:**
- **Iapetus:** So how does InternVideo-Next actually build a model that tracks state?
- **Erinome:** First their critique. Chenting Wang, Yali Wang and colleagues point out that big video-text pretraining leans on noisy, machine-generated captions. And captions only describe what's nameable — 'a dog runs' — not the physics underneath.
- **Iapetus:** Right, a caption won't tell you the ball is accelerating, or which object is in front.
- **Erinome:** Exactly — motion, 3D geometry, physical cues all get skipped. So they use an Encoder–Predictor–Decoder setup. Three roles: an encoder turns what it sees into features, a predictor forecasts what comes next, and a decoder adapts all that for specific tasks.
- **Iapetus:** And the clever bit is the predictor?
- **Erinome:** The clever bit is treating that predictor as a latent world model. Instead of redrawing every pixel or matching a caption, it anticipates future latent state — so learning pours into the meaningful, dynamic structure rather than getting funneled through language.

### [SLIDE 5] sl_04_decoupling-dynamics-from-appearance-for-tr
**DIALOGUE:**
- **Iapetus:** Now VideoWorld 2 — what's their angle on state?
- **Erinome:** Think of learning to ride a bike, then getting on a completely different bike. The balancing skill transfers even though the bike looks nothing alike. Zhongwei Ren, Yunchao Wei, Yao Zhao and colleagues want that: learn from unlabeled video, then apply the skill in a new environment.
- **Iapetus:** So they separate the 'how to balance' from the 'what the bike looks like'?
- **Erinome:** Their tool is a dynamics-enhanced Latent Dynamics Model — a network that learns compact codes for the change between frames, and deliberately splits action dynamics from visual appearance.
- **Iapetus:** And why does that split matter so much?
- **Erinome:** Because if motion is glued to the specific textures and backgrounds it trained on, it'll reconstruct beautifully and then fall apart somewhere new. Isolate what changed from what it looked like, and you can pull action-relevant knowledge from ordinary human video and reuse it for robotics.
- **Iapetus:** Same state-centric bet as InternVideo-Next, just pointed at action.

### [SLIDE 6] sl_05_physical-state-and-geometry-objects-physic
**DIALOGUE:**
- **Iapetus:** This one goes all the way to physics, right?
- **Erinome:** It does. Rahul Venkatesh, Klemen Kotar and colleagues build a physically controllable world model that learns, from raw video, how regions form objects and what laws govern them. And it uses probabilistic autoregressive modeling — meaning it infers a distribution over object states, not a single guess.
- **Iapetus:** Why does keeping uncertainty around help?
- **Erinome:** Take their Visual Jenga setting — pull a block and predict what happens. If you're only guessing plausible pixels you might blur two blocks together. Keeping uncertainty over identity, contact, and support lets the model preserve which block is which.
- **Iapetus:** And there's a complementary geometry side?
- **Erinome:** The talk From 2D to 4D Visual Language Models. Take ordinary images, lift them into 3D using depth predictors and positional encodings, then answer questions and ground objects in that space.
- **Iapetus:** So geometry is doing double duty — compression and consistency.
- **Erinome:** That's the through-line: anchor the evolving scene in 3D so motion, occlusion, and physical relationships stay coherent.

### [SLIDE 7] sl_06_the-illusion-of-temporal-competence-in-vid
**DIALOGUE:**
- **Iapetus:** Okay, you promised me the zero-percent story. I'm ready.
- **Erinome:** Here it is. The problem: a strong score on a video question-answering benchmark — video-QA, just answering questions about a clip — does not prove the model understands time.
- **Iapetus:** Wait, how do you answer a video question without understanding time?
- **Erinome:** Because tons of questions can be nailed from a single representative frame, or scene context, or plain language priors. The model looks competent while being totally blind to frame order, motion direction, or brief transitions.
- **Iapetus:** So it's reading the room, not the timeline.
- **Erinome:** And SpookyBench, the Spooky Events dataset from the Time Blindness work, makes it brutal: strip away static appearance, ask a purely temporal question, and state-of-the-art vision-language models score zero percent.
- **Iapetus:** Zero. Not low — zero.
- **Erinome:** Which means the earlier scores were riding entirely on spatial cues. Remove the shortcut and the capability just isn't there — it never was measuring temporal reasoning.

### [SLIDE 8] sl_07_high-frame-rate-perception-a-measured-capa
**DIALOGUE:**
- **Iapetus:** So is that a reasoning failure, or something earlier in the pipeline?
- **Erinome:** Earlier — and that's what FPS-Bench, from Rohan Choudhury, Jean-Sebastien Dandurand, Kai Qiu and colleagues, goes after. Frames per second, FPS, is just how many stills you get each second.
- **Iapetus:** And these models don't get many?
- **Erinome:** Right. Video-language models are usually trained on video downsampled to very low FPS, and the popular benchmarks are built for low FPS too. So fast events are never even shown to the model.
- **Iapetus:** It's like trying to judge a hummingbird's wingbeat from one photo.
- **Erinome:** That's the picture. FPS-Bench tests tasks needing about 7 frames per second, and top models land around 30% accuracy — a huge gap versus humans.
- **Iapetus:** So the answer got thrown out before thinking even started.
- **Erinome:** The perception front-end discards the high-frequency evidence before any reasoning happens.

### [SLIDE 9] sl_08_why-uniform-sampling-and-language-shortcut
**DIALOGUE:**
- **Iapetus:** Quick aside — this reminds me of how a doctor can sometimes guess a diagnosis from the intake form before really examining the patient. Usually fine, occasionally dangerous.
- **Erinome:** That's a perfect frame for it. The Attention Knockout study did the equivalent of covering up parts of the exam to see what the model was really using. They selectively disable attention pathways inside the model.
- **Iapetus:** And what did they find it leaning on?
- **Erinome:** Language-guided retrieval in the early layers. The model's answering mostly from the question text and coarse lookup, only lightly glancing at the actual pixels.
- **Iapetus:** So it's the intake form, not the exam.
- **Erinome:** Right. And the DIG framework nails the other half — uniform frame sampling. Grab frames evenly across a clip and most are irrelevant; they pile up as noise and bury the few frames holding the answer.
- **Iapetus:** So the architecture underuses real perception, and the sampling actively hides the evidence.

### [SLIDE 10] sl_09_redesigning-evaluation-and-perception-arou
**DIALOGUE:**
- **Iapetus:** So if that's the disease, what's the two-part cure?
- **Erinome:** Think of it like fixing a driving test. Part one: fix the test itself. SpookyBench, from the Time Blindness work, suppresses static visual shortcuts, so you actually check whether the model tracks change and order.
- **Iapetus:** And raise the difficulty where it counts.
- **Erinome:** Right — FPS-Bench raises the temporal resolution so decisive evidence exists at 7 frames per second, not one per second. If the moment isn't in the footage, no test can measure it.
- **Iapetus:** Part two is fixing the driver?
- **Erinome:** Attention Knockout and DIG argue against uniform sampling and language-only shortcuts, pushing toward query-guided evidence selection — go find and inspect the frames that matter.
- **Iapetus:** So the field should stop equating 'more frames available' with 'event actually observed.'
- **Erinome:** That's the takeaway — report evidence recall and high-FPS robustness right alongside headline accuracy.

### [SLIDE 11] sl_10_beyond-left-of-testing-object-interaction
**DIALOGUE:**
- **Iapetus:** Let's define terms — what's a VLM again?
- **Erinome:** A vision-language model — a system that answers questions about images. Recent ones ace spatial-reasoning benchmarks: 'is the cup left of the plate,' that sort of thing.
- **Iapetus:** And that sounds like real understanding.
- **Erinome:** That's the trap Bhat, Blukis, Heinrich and colleagues flag in BOP-ASK — their Object-interaction Reasoning benchmark. 'Left of' can be answered from coarse layout alone, hiding whether the model knows how the objects could actually be handled.
- **Iapetus:** Ah — knowing where a mug is doesn't mean you know how to grab it.
- **Erinome:** Exactly their example. A robot can't pick up a mug from knowing it's 'behind' a bottle — it needs the grasp configuration. So BOP-ASK probes how to grasp, what actions an object affords, and fine-grained relations between parts.
- **Iapetus:** Testing what you'd actually do with the thing.
- **Erinome:** And that exposes a weakness description-style benchmarks systematically reward around.

### [SLIDE 12] sl_11_evolving-state-assembly-motion-and-multi-s
**DIALOGUE:**
- **Iapetus:** What's a benchmark that forces the model to track change over time, not just recognize a frame?
- **Erinome:** Furniture assembly, believe it or not. Chetan, Mall, Wang and colleagues built Flat-Pack Bench around it. Existing benchmarks lean on coarse stuff like action segmentation and captioning; assembly is different because the parts genuinely evolve step by step, and order matters.
- **Iapetus:** So you can't fake it from one representative frame — you need the whole build-up.
- **Erinome:** Right, you have to track the changing state of the construction. And there's a beautifully different flavor of evolving state: conversation.
- **Iapetus:** Conversation as state? How so?
- **Erinome:** Ouyang, Huang, Zhang and colleagues, in Multi-speaker Attention Alignment for Multimodal Social Interaction. Understanding a chat means tracking who's speaking, to whom, with what gaze and gesture — across several people, shifting turn by turn.
- **Iapetus:** So a multimodal large language model has to keep realigning its attention.
- **Erinome:** An MLLM, yes — another axis of state that changes continuously through a clip.

### [SLIDE 13] sl_12_grading-the-reasoning-steps-not-just-the-f
**DIALOGUE:**
- **Iapetus:** Here's a provocation: if a model gets the right answer for the wrong reason, should it get full marks?
- **Erinome:** For an agent that has to act — absolutely not. That's the point Nagrani, Uijlings, Buch and colleagues make in Minerva-Ego. These reasoning models are central to egocentric and embodied agents — systems seeing the world from a person's or robot's own viewpoint.
- **Iapetus:** And standard benchmarks only grade the final answer?
- **Erinome:** Just the output, never the intermediate reasoning. So a model can guess right via a shortcut while its whole chain of thought is nonsense — fine for a quiz, dangerous for a robot.
- **Iapetus:** So what does Minerva-Ego do differently?
- **Erinome:** It adds spatiotemporal hints — cues about where and when relevant events happen — and then grades the reasoning steps themselves, not just the endpoint.
- **Iapetus:** And that ties this whole section together.
- **Erinome:** It does — with BOP-ASK's interaction focus, Flat-Pack's evolving state, and the multi-speaker work, evaluation moves from one aggregate score toward measuring interaction, change, and the reasoning process behind every answer.

### [SLIDE 14] sl_13_why-uniform-sampling-fails-long-video
**DIALOGUE:**
- **Iapetus:** Okay, long videos. What's the fundamental bind there?
- **Erinome:** It's like reading a thousand-page book. Read every word and you'll catch every detail but you'll run out of time. Skim evenly and you're fast but you might skip the one paragraph the question hinges on.
- **Iapetus:** So dense means accurate but expensive, sparse means cheap but risky.
- **Erinome:** Dense encoding of every frame preserves short events but makes the token sequences and attention cost explode. Sparse uniform sampling controls cost but can toss the exact moment that matters.
- **Iapetus:** And someone's naming that dilemma head-on?
- **Erinome:** Handong Li, Zikang Liu and colleagues, motivating AdaSpark — Adaptive Sparsity for Efficient Long-Video Understanding. They note existing efficiency tricks either irreversibly throw away fine-grained detail or block long-range modeling.
- **Iapetus:** So the real question isn't 'how many frames can we afford.'
- **Erinome:** Right — it's 'what should the model inspect, at what resolution, and is that evidence enough.' A shift from passive sampling to active, query-conditioned perception.

### [SLIDE 15] sl_14_structured-sparsity-cubes-motion-and-token
**DIALOGUE:**
- **Iapetus:** So how does AdaSpark actually spend its budget wisely?
- **Erinome:** Handong Li, Zikang Liu, Longteng Guo and colleagues chop the video into 3D spatiotemporal cubes — little blocks across space and time — and do context-aware selection inside both the attention and the feed-forward layers. The payoff: up to a 57% cut in floating-point operations while still modeling long-range dependencies.
- **Iapetus:** So it saves compute without the permanent damage of ordinary pruning.
- **Erinome:** Right. And ReMoRa, by Daichi Yashima, Shuhei Kurita, Yusuke Oda and Komei Sugiura, makes the complementary move: replace redundant sequential RGB frames with sparse keyframes plus a 'refined motion representation.'
- **Iapetus:** Encoding appearance and motion at different densities.
- **Erinome:** Exactly, and it scales linearly with sequence length. The token-reduction work of Jinlong Li, Liyuan Jiang, Haonan Zhang and Nicu Sebe sharpens why: pruning only within a frame misses that neighboring frames repeat the same content — so they optimize local and global context together.
- **Iapetus:** So the unifying rule is: appearance persists, sample it sparsely; motion is the thing to capture densely.

### [SLIDE 16] sl_15_memory-and-dual-mode-reasoning-as-the-midd
**DIALOGUE:**
- **Iapetus:** So instead of cramming a whole long video into one window, can the model just... remember?
- **Erinome:** That's the move. Tao Chen, Kun Zhang, Qiong Wu and colleagues add a visual memory mechanism — training-free — that lets a multimodal large language model retain and recall visual info across a long stream. Context can grow without re-encoding everything at full density.
- **Iapetus:** Like keeping notes as you watch instead of re-watching the whole thing each time.
- **Erinome:** It reframes long-video understanding as a memory problem — what to store, what to summarize, what to forget — instead of 'what fixed window can I cram in.'
- **Iapetus:** And POINTS-Long adds a different knob?
- **Erinome:** Right — Haicheng Wang, Yuan Liu, Yikun Liu and colleagues add adaptive dual-mode reasoning. A cheap mode for routine content, a heavier mode when the query needs detail, rather than one uniform token budget everywhere.
- **Iapetus:** So there's a whole middle layer forming — between passive sampling and full-on retrieval agents.
- **Erinome:** That's it: allocate memory and compute dynamically to the parts that matter.

### [SLIDE 17] sl_16_speculative-temporal-reasoning-draft-then
**DIALOGUE:**
- **Iapetus:** Now this one has a clever borrowed trick, doesn't it?
- **Erinome:** It does. Pengfei Hu, Meng Cao, Yingyao Wang and colleagues present SpecTemp — Thinking with Drafts. A smaller, cheap model proposes candidate key frames, and a larger model verifies them.
- **Iapetus:** Which is basically how fast text generation works, right?
- **Erinome:** Exactly — speculative decoding in language models. Cheap computation drafts a plan, expensive computation only checks it. You pay the big-model cost where it matters.
- **Iapetus:** And does it pay off in numbers?
- **Erinome:** It uses about 14.5 frames on average, cuts latency by roughly 14 to 23 percent, and improves accuracy. Smart temporal search beating brute-force dense sampling.
- **Iapetus:** There has to be a catch.
- **Erinome:** The proposal-recall ceiling. If the little drafter never surfaces the decisive interval, the verifier can't recover it. So you have to measure evidence recall, not just speed. POINTS-Long, also on screen, attacks the same budget from another side: it switches between two modes and scales its visual tokens to balance efficiency and accuracy.

### [SLIDE 18] sl_17_from-compression-to-agency-retrieval-drive
**DIALOGUE:**
- **Iapetus:** So the ultimate version is a model that goes hunting for evidence itself?
- **Erinome:** Yes — VideoThinker turns perception into a learned policy. It uses reinforcement learning with group-relative policy optimization, GRPO — a training method that rewards the model relative to a batch of its own sampled answers.
- **Iapetus:** Learning by comparing its own attempts against each other.
- **Erinome:** Right. And it learns sequential key-frame grounding — actively hunting for the right interval instead of answering from one static frame. Better still, that reward signal suppresses those spatial-prior shortcuts we diagnosed earlier.
- **Iapetus:** Nice — the training literally penalizes the cheating behavior.
- **Erinome:** And VideoARM goes full agent: it iteratively observes, thinks, acts, and memorizes across a long video, reporting drastically fewer tokens and better accuracy than methods that just fetch frames and stuff them into context.
- **Iapetus:** So uniform sampling has become a whole spectrum.
- **Erinome:** Structured sparsity, memory, speculative draft-verify, full agentic loops — the model decides what to inspect and stops when the evidence is enough.

### [SLIDE 19] sl_18_from-text-to-video-to-action-to-world-simu
**DIALOGUE:**
- **Iapetus:** Big pivot question: what's the difference between generating a pretty video and having a world model?
- **Erinome:** Huge difference. A world model predicts what a scene will look like after an agent takes an action — not just paints one plausible clip. In the session Genie 3 as a First Step to Open-Ended World Generation, Jack Parker Holder frames the whole transition.
- **Iapetus:** From making videos to simulating environments.
- **Erinome:** Right — generative world models that simulate environment dynamics conditional on agent actions. The long game is training agents inside effectively unlimited simulations, on the path toward AGI.
- **Iapetus:** So photorealism stops being the trophy.
- **Erinome:** Once a model has to respond correctly to actions, the real question becomes whether it maintains and updates a coherent internal state under intervention.
- **Iapetus:** Controllability and long-horizon consistency over looking pretty.
- **Erinome:** Those are the metrics that start to matter.

### [SLIDE 20] sl_19_versecrafter-explicit-4d-geometric-control
**DIALOGUE:**
- **Iapetus:** If you want to control a generated scene precisely, why is that so hard?
- **Erinome:** Because video only captures the world as a flat, projected 2D image. Sixiao Zheng, Wenbo Hu, Ying Shan, Yanwei Fu and colleagues, motivating VerseCrafter, point out that makes it really hard to give unified, precise control over both camera and multiple moving objects at once.
- **Iapetus:** Everything's tangled together in the flat picture.
- **Erinome:** Right. Their fix is to represent the scene like a stage set: a static background point cloud, plus each object gets its own 3D Gaussian trajectory. Now background, camera path, and every object's motion are separate steering channels.
- **Iapetus:** Like puppets on independent strings instead of one painted backdrop.
- **Erinome:** Perfect analogy. And the deeper point is geometry as a consistency mechanism.
- **Iapetus:** Meaning?
- **Erinome:** Anchoring generation in explicit 3D forces the frames to agree about shape, depth, and occlusion even when the camera and objects move together — the coherence a downstream planner or editor genuinely needs. The Genie 3 talk on screen pushes the same direction further: world models that simulate how an environment responds to an agent's actions.

### [SLIDE 21] sl_20_action-conditioning-for-robotics-and-inter
**DIALOGUE:**
- **Iapetus:** So where do action-conditioned world models actually earn their keep?
- **Erinome:** Two great examples. In the talk Embodied Intelligence with World Models, the speaker trains world models conditioned on robot actions, so you can run a policy inside the simulator and check safety before touching real hardware.
- **Iapetus:** Rehearse the dangerous stunt in the simulation first.
- **Erinome:** Exactly — if the model faithfully predicts the consequences of a robot's actions, you stress-test behavior without risking costly or unsafe real trials.
- **Iapetus:** And the second example is... games?
- **Erinome:** The Interactive Game World Models talk, and it surfaces a subtle control problem: a truly interactive world needs player actions to change things, while the non-player characters keep their own autonomous behavior.
- **Iapetus:** So you can't just wire both to the same control?
- **Erinome:** No — its Reactive GWM approach decouples NPC autonomy from player control. Collapse the two channels and your interactive world quietly degrades into a passive animation replaying a fixed trajectory.

### [SLIDE 22] sl_21_long-horizon-simulation-meets-efficient-fr
**DIALOGUE:**
- **Iapetus:** If you want to simulate far into the future, generation cost must become brutal.
- **Erinome:** It does — controllable worlds are only useful if you can roll them out far enough, and that turns long-video generation into a hard efficiency problem. TempoMaster, from Yukuo Ma, Junke Wang, Zuxuan Wu and colleagues, tackles it.
- **Iapetus:** What's their central insight?
- **Erinome:** That you don't need to generate every frame at full density to represent what's happening. They compare bidirectional and autoregressive generation and lean on next-frame-rate prediction.
- **Iapetus:** Like a camera that films fast when things move and slows way down when nothing's happening.
- **Erinome:** That's the right picture. Frame-rate-adaptive generation spends expensive computation where dynamics actually change.
- **Iapetus:** And that ties straight back to the world-model story.
- **Erinome:** It does — if an action-conditioned simulator has to roll out long horizons for robot evaluation or gameplay, this keeps the whole thing coherent and tractable instead of paying uniform cost for redundant frames.

### [SLIDE 23] sl_22_photorealism-is-not-physics-the-gravity-fa
**DIALOGUE:**
- **Iapetus:** Here's a story people in animation tell: getting things to look real and getting them to move real are two totally different battles — a beautifully rendered cloth can still fall like it weighs nothing.
- **Erinome:** And that's precisely the argument in a talk at the 4th Workshop on Generative Models for Computer Vision. Today's video generators fail at basic Newtonian mechanics, and they need explicit physical priors before they're useful for robotics or embodied agents.
- **Iapetus:** Give me the tell-tale failure.
- **Erinome:** For example, a falling object might look perfect frame to frame yet accelerate at the wrong rate. Or a ball might pass clean through a wall, or stop dead mid-air — the kind of error you'd expect from a model with no notion of momentum or contact.
- **Iapetus:** So we should score physical plausibility as its own axis, separate from how good it looks.
- **Erinome:** A model can be photorealistic and confidently wrong about the world.
- **Iapetus:** And for a robot planning a grasp, wrong physics is worse than an ugly frame.
- **Erinome:** Much worse — because it produces decisions that fail in reality.

### [SLIDE 24] sl_23_simulators-in-the-loop-and-test-time-self
**DIALOGUE:**
- **Iapetus:** So how do you fix bad physics without retraining a giant model from scratch?
- **Erinome:** You bring in a referee at generation time. Lin Geng Foo, Mark He Huang, Alexandros Lattas, Stylianos Moschoglou, Thabo Beeler, and Christian Theobalt do exactly that in Physical Simulator In-the-Loop Video Generation — they run an actual physics simulator during generation.
- **Iapetus:** The simulator polices the motion as it's being made?
- **Erinome:** Right — it's a corrective oracle. Motions that violate gravity or inertia get pulled back toward physically consistent trajectories, and crucially, the base generator never gets retrained.
- **Iapetus:** And there's a version for the reasoning side too?
- **Erinome:** VISTA — a Test-Time Self-Improving Video Generation Agent from Do Xuan Long, Xingchen Wan, Hootan Nakhost, Chen-Yu Lee, Tomas Pfister, and Sercan Arik. A vision-language model critiques each clip against the prompt and drives an optimization loop.
- **Iapetus:** Self-grading, essentially. And it works with no extra training data?
- **Erinome:** No extra data, no learned reward model — big gains in prompt alignment and reasoning. The shared lesson: inject correctness at inference with an external checker, be it a simulator or a critic.

### [SLIDE 25] sl_24_bounded-drift-making-long-horizons-provabl
**DIALOGUE:**
- **Iapetus:** There's a scary failure mode with long simulations, isn't there?
- **Erinome:** The scariest. A world model feeds on its own outputs — like photocopying a photocopy of a photocopy. Small early errors become later inputs and snowball into garbage.
- **Iapetus:** So how do you stop the snowball?
- **Erinome:** Spectral World Models uses Koopman operator decomposition — a classical idea that maps messy nonlinear dynamics into a space where they evolve linearly, and thus predictably. The claimed payoff: error grows linearly instead of exploding exponentially over long rollouts.
- **Iapetus:** Linear drift you can live with. And someone attacks this from theory?
- **Erinome:** Causal State Compression for Long-Horizon Video World Models. It gives a bounded-drift analysis — a formal bound on accumulated error — and introduces Causal Selective State Compression: keep only the state you need to predict the future, not the entire history.
- **Iapetus:** So stability becomes something you can actually prove, not just hope for.
- **Erinome:** That's the shared message — it's an architectural property you can analyze and bound.

### [SLIDE 26] sl_25_closing-the-train-inference-gap-for-deploy
**DIALOGUE:**
- **Iapetus:** Last technical piece — what breaks when you actually deploy one of these?
- **Erinome:** Two things. First, a mismatch: the Causal Distillation for Interactive Video World Models talk points out these generators are trained on clean ground-truth frames, but at inference they must roll out on their own messy outputs.
- **Iapetus:** Trained on the ideal, tested in the wild.
- **Erinome:** Their causal distillation — using tricks like block-wise causal attention — teaches the model to stay competent in the error-perturbed states it'll really face during closed-loop generation.
- **Iapetus:** And the second thing?
- **Erinome:** A contract most demos ignore. SO-Bench — from Di Feng, Kaixin Ma, Feng Nan, Haofeng Chen, Bohan Zhai, and David Griffiths — shows that models in agentic settings must produce outputs matching predefined data schemas, not just semantically correct answers.
- **Iapetus:** SO-Bench tests multimodal models in general, not world models — but the lesson carries: a right answer in a malformed format is hard to use downstream.
- **Erinome:** Completely. Stability, physical fidelity, and output validity together — not aesthetics — are what make a world model deployable.

### [SLIDE 27] s-resources
**DIALOGUE:**
- **Iapetus:** So if someone wants to actually chase these threads down — where do they start?
- **Erinome:** The most-cited works are up on screen — the understanding work, the benchmarks that exposed the temporal blindness, the efficient perception methods, and two world-model works: Genie 3 and Embodied Intelligence with World Models.
- **Iapetus:** And the full list?
- **Erinome:** It's in the linked analysis report. Pick the corner that grabbed you and go deep.
- **Iapetus:** For me it's the zero-percent one — I'll never look at a video-QA score the same way.
- **Erinome:** That's the takeaway to carry out the door: the real representation is the evolving state. Thanks for thinking it through with us.
