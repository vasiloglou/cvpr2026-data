# Structured Presenter Script (NotebookLM two-host, engaging draft)

### [SLIDE 1] sl_01_embodied-ai-robotics-and-vision-language-a
**DIALOGUE:**
- **Iapetus:** So here's my honest starting question: what does it actually take for a computer to do something in the physical world, not just look at a picture and label it?
- **Erinome:** That's the whole ballgame today. This deck reframes embodied AI, robotics, and what people call Vision-Language-Action agents around three uncomfortable truths.
- **Iapetus:** Give me the three.
- **Erinome:** One: models that go straight from image to robot action are brittle. Two: 3D geometry isn't a bonus feature, it's a prerequisite for control. Three: you can't just brute-force fine-tune your way out of these problems.
- **Iapetus:** And I'm guessing none of this is hand-waving.
- **Erinome:** Right. The sense-plan-act loop we keep returning to comes from a talk called 'A Taxonomy and Architecture of Physical AI Models,' and every claim we make is tied to a named paper or talk. No vibes, just evidence.

### [SLIDE 2] s-events
**DIALOGUE:**
- **Iapetus:** Before we dive, give me the lay of the land. Who's talking and what's everyone reading?
- **Erinome:** On the talks side, that Taxonomy of Physical AI Models sets the frame, there's a Generative Models for Computer Vision workshop, and a talk on Embodied Intelligence with World Models.
- **Iapetus:** And there's one about robots detecting narrow gaps, right?
- **Erinome:** Yes — CapNav, on vision-language models struggling with tight spaces, plus the first Workshop on Multi-Agent Robotic Systems.
- **Iapetus:** What are people actually citing over and over?
- **Erinome:** Learning to See and Act, on letting a robot explore task-aware virtual camera views; Motus, a unified world model; FLARE, about failure recovery; MindPower, on reasoning about human minds; and a paper on abstract 3D perception.
- **Iapetus:** Okay, that's a menu. Let's eat.

### [SLIDE 3] sl_02_embodied-ai-and-the-sense-plan-act-loop
**DIALOGUE:**
- **Iapetus:** Okay, embodied AI. Plain words — how's it different from the image models I already know?
- **Erinome:** An image classifier lives on a screen. Embodied AI lives inside a body — a robot arm, a wheeled base, a four-legged robot dog. It has to move through the world, not just describe it.
- **Iapetus:** And the talk gives one organizing pattern for all of that?
- **Erinome:** Right. In the Taxonomy of Physical AI Models talk, the speaker calls it the sense-plan-act loop: the robot senses the world, plans what to do, acts, then immediately senses again.
- **Iapetus:** So it's like driving — you don't glance once and steer forever. You keep looking.
- **Erinome:** It takes camera images plus proprioception — the robot's sense of its own joint angles and pose — and pushes them through encoders that predict the next action.
- **Iapetus:** And the loop part is the whole point.
- **Erinome:** It is. Every action changes what the robot sees next, so perception and control are permanently coupled. Static image recognition never has to worry about that.

### [SLIDE 4] sl_03_what-vla-means-vision-language-and-action
**DIALOGUE:**
- **Iapetus:** I keep hearing VLA. Unpack the letters for me.
- **Erinome:** Vision-Language-Action. One model that takes in what the robot sees, reads a plain instruction like 'fold the laundry,' and outputs the low-level commands that actually drive the robot.
- **Iapetus:** Wait — one model does all three? That sounds almost too clean.
- **Erinome:** That's the appeal. At the Generative Models for Computer Vision workshop, someone showed a generalist robot policy folding laundry and even screwing things in — performance comparable to specialists trained on just that one task.
- **Iapetus:** So generalism, from a single network. Where's the catch?
- **Erinome:** The 'Learning to See and Act' paper — Bai, Wang, Liu and colleagues — spells out the recipe: fixed cameras, one shared visual encoder, pixels and words straight to actions.
- **Iapetus:** And that simplicity is also the weakness?
- **Erinome:** A fixed viewpoint and a shared encoder crack under occlusion and when you try to transfer skills across tasks. That's where our next few slides live.

### [SLIDE 5] sl_04_three-deficiencies-of-reactive-2d-centric
**DIALOGUE:**
- **Iapetus:** You said cracks. Let's name them. How many are we talking about?
- **Erinome:** Three. The first two are baked into that recipe. 'Learning to See and Act' shows fixed cameras and a shared encoder degrade exactly under occlusion and cross-task transfer.
- **Iapetus:** Meaning if something blocks the view, the robot can't just lean over and peek?
- **Erinome:** Right — it memorized one viewpoint and can't look around the obstacle. That's the geometric-grounding and fixed-viewpoint failure: a flat 2D encoder never truly recovers the 3D structure it needs to act.
- **Iapetus:** And the third crack?
- **Erinome:** Embodiment brittleness. CapNav reports vision-language models degrade and can't reliably judge narrow spaces — like a wheelchair or a robot dog deciding if a gap is passable.
- **Iapetus:** So a purely reactive robot is fine until the world surprises it.
- **Erinome:** Map current image to action, no memory, no recovery — fragile the instant reality drifts off the plan. That motivates everything layered, spatial, and stateful ahead.

### [SLIDE 6] sl_05_from-reactive-vlas-to-spatial-stateful-fai
**DIALOGUE:**
- **Iapetus:** Obvious question: can't we just throw more data and bigger models at this and be done?
- **Erinome:** Maybe, but that's not what these papers test. None of them runs a scale-only comparison — they go after the specific failures instead: viewpoint, 3D geometry, and embodiment.
- **Iapetus:** So what does that look like?
- **Erinome:** 'Learning to See and Act' answers the fixed-camera problem with task-aware virtual view exploration — the robot actively decides where to look instead of accepting one mounted camera's frame.
- **Iapetus:** Oh, so looking becomes a kind of action itself.
- **Erinome:** Exactly — sensing becomes a move inside the sense-plan-act loop. And that's the through-line: a robust agent is layered.
- **Iapetus:** Layered how?
- **Erinome:** Explicit geometry to fix grounding, active perception to escape fixed viewpoints, and memory plus recovery so it survives drifting off plan — like that wheelchair-width doorway CapNav flagged. Each section ahead unpacks one layer, complementing the learned policy, not replacing it.

### [SLIDE 7] sl_06_why-2d-trained-vlms-fail-at-physical-geome
**DIALOGUE:**
- **Iapetus:** First layer: geometry. But quick — what exactly is a VLM?
- **Erinome:** A vision-language model: a network trained on huge piles of paired images and text, so it can name and describe what it sees.
- **Iapetus:** And naming a mug isn't the same as knowing where the mug is in space.
- **Erinome:** That's the whole gap. It's like reading a menu versus actually reaching for the plate. The 'Abstract 3D Perception' paper — Liu, Zhan, Pfister and colleagues — calls it a modality gap between 2D pretraining and tasks that need real spatial cognition.
- **Iapetus:** Does it get worse with weird cameras?
- **Erinome:** Much worse. The PanoEnv work by Lin and Zheng shows VLMs flounder on 360-degree panoramic images in equirectangular projection — that stretched-out world-map format.
- **Iapetus:** Which is exactly the format VR and self-driving cars use.
- **Erinome:** Right, and robotics too. They built PanoEnv-QA, a benchmark plus a reinforcement-learning-enhanced model, precisely because off-the-shelf VLMs can't be trusted to reason about geometry there.

### [SLIDE 8] sl_07_abstract-boxes-and-structural-guidance-bri
**DIALOGUE:**
- **Iapetus:** So how do you give a language model a sense of 3D without drowning it in data?
- **Erinome:** SandboxVLM, from Liu and colleagues, uses abstract bounding boxes — simple 3D crates drawn around objects — instead of a dense point cloud.
- **Iapetus:** So it's like handing someone a stack of labeled shoeboxes instead of a photo-realistic scan of the whole room.
- **Erinome:** That's the intuition exactly. A 2D-trained VLM reasons far more naturally over that simplified abstraction. The crates act as a translation layer between perception and reasoning.
- **Iapetus:** So not every model has to become a full reconstruction engine.
- **Erinome:** Right. And S²-MLLM, from Xu, Zhu, Wang and colleagues, takes a complementary path for 3D visual grounding — locating an object in a scene from a spoken description.
- **Iapetus:** How's it different?
- **Erinome:** It borrows structure-awareness from 3D reconstruction during training, but deliberately skips building a point cloud at inference. That matters on a real robot, where reconstruction adds compute, latency, and brittle pipeline dependencies you can't always afford.

### [SLIDE 9] sl_08_configuration-robust-detection-for-changin
**DIALOGUE:**
- **Iapetus:** Quick aside — anyone who's set up a home security system knows the pain: mount the cameras a few inches off from the manual, and suddenly the whole thing misjudges distances.
- **Erinome:** That's exactly the fragility here. Multi-camera 3D detection fuses several fixed cameras to place objects in 3D — vital for cars and robots. But CoIn3D, from Kuang, Ding, Hua and colleagues, shows these models flop on camera arrangements they weren't trained on.
- **Iapetus:** So they memorized one rig.
- **Erinome:** Right. CoIn3D fixes it by modeling the sensor layout explicitly — conditioning features on where each camera sits, and perturbing the rig during training so the model stops memorizing one setup.
- **Iapetus:** And the time dimension? Things move.
- **Erinome:** That's STUR3D, from Fan, Huang, Qu and colleagues. Existing detectors lean too hard on the current frame and treat history as a weak prior, so detections jitter.
- **Iapetus:** STUR3D fuses past and present?
- **Erinome:** Into one unified spatio-temporal representation, so objects stay coherent as everything moves.

### [SLIDE 10] sl_09_3d-perception-that-runs-online-at-the-edge
**DIALOGUE:**
- **Iapetus:** All this geometry is great, but it's useless if it can't keep up online, right?
- **Erinome:** Exactly the point. Grounded geometry only helps if it fits inside the robot's control loop. ESAM++ — Liu, Aggarwal, Niethammer, Adeli and colleagues — targets efficient online 3D perception on edge devices.
- **Iapetus:** Edge meaning on the robot itself, not the cloud?
- **Erinome:** Right — limited compute, and privacy rules often forbid shipping data out. So 3D perception goes from an offline luxury to a streaming capability that keeps pace with the agent.
- **Iapetus:** And being accurate on static scenes isn't enough?
- **Erinome:** Not by itself — it doesn't guarantee closed-loop reliability, and neither work reports a closed-loop test. Then Percept-WAM makes the payoff concrete for driving — it weaves explicit 2D and 3D world tokens right into a VLM.
- **Iapetus:** Give me the numbers.
- **Erinome:** 90.2 PMDS on the nuScenes driving benchmark, at 707 milliseconds latency. Specialist-level perception, in the same token stream the model reasons over. That's the direction: grounded and online, with closed-loop reliability still to be shown.

### [SLIDE 11] sl_10_3d-pretraining-cuts-robot-data-demand-by-2
**DIALOGUE:**
- **Iapetus:** So why is training these action models so painful in the first place?
- **Erinome:** The expensive ingredient is real robot demonstrations. A VLA maps a camera image and text instruction straight to robot commands, but you need someone physically teleoperating the robot to collect data. It's slow and costly.
- **Iapetus:** So every task means hours of hands-on robot time.
- **Erinome:** Right. SPEAR-1 attacks that. Before it ever touches a robot arm, it pretrains the underlying vision-language model on 3D spatial understanding tasks — geometry, depth, viewpoint.
- **Iapetus:** So it shows up to robot school already understanding space.
- **Erinome:** And the payoff is huge: state-of-the-art manipulation using about twenty times less robot data than comparable methods.
- **Iapetus:** Twenty times. That's not a tweak, that's a different economics.
- **Erinome:** That's the lesson. Cheap geometric competence can substitute for enormous piles of hard-to-gather embodied experience.

### [SLIDE 12] sl_11_active-sensing-and-fast-tactile-paths-beat
**DIALOGUE:**
- **Iapetus:** Second layer: active sensing. You keep saying the robot should choose where to look.
- **Erinome:** SaPaVe — Liu, Zhou, Chi and colleagues — makes that literal. It treats where the robot looks as a decision, decoupling camera moves from manipulation moves.
- **Iapetus:** So it first hunts for a good angle, then acts?
- **Erinome:** Right — it learns semantic camera control to find an informative viewpoint, then jointly optimizes sensing and manipulation. It resolves clutter by moving its eyes, not by collecting more training views.
- **Iapetus:** And touch? Vision feels slow for catching a slipping cup.
- **Erinome:** That's the timescale mismatch AT-VLA tackles — Adaptive Tactile Injection for Enhanced Feedback Reaction. Language and vision evolve slowly, but touch spikes the instant you make contact.
- **Iapetus:** So you need reflexes, not deliberation.
- **Erinome:** Think of yanking your hand off a hot stove before your brain narrates it. AT-VLA runs a fast tactile reaction path in parallel, catching a slipping grasp in real time instead of forcing touch through one slow reasoning stream.

### [SLIDE 13] sl_12_morphology-aware-action-interfaces-enable
**DIALOGUE:**
- **Iapetus:** Here's something I always wondered — why can't a policy trained on one robot just run another one?
- **Erinome:** Because the control vector is tied to a specific set of joints. It's like a piano piece written for a specific keyboard layout — hand it a different instrument and the fingering is nonsense.
- **Iapetus:** So the fix is a smarter action language?
- **Erinome:** Right. The Structural Action Transformer stops treating an action as one fixed-size vector per time step. It treats it as a set of per-joint trajectories, so a hand with more joints is just a longer sequence.
- **Iapetus:** And how does it know which joint is which?
- **Erinome:** An Embodied Joint Codebook tags each joint with its role and kinematics, and flow matching — a generative technique that turns noise into valid trajectories — generates the joint motions from 3D point clouds.
- **Iapetus:** So one brain, many hands. Fully plug-and-play?
- **Erinome:** Careful there. The honest claim is transfer between structurally related hands, not zero-shot to any random body off the shelf. Cross-embodiment, yes — universal, no.

### [SLIDE 14] sl_13_reusable-adaptation-and-continual-sim-to-r
**DIALOGUE:**
- **Iapetus:** The recurring theme is retraining is expensive. Are people finally fighting that directly?
- **Erinome:** Yes. Liu, Zhang, Si and colleagues note that most cross-modal transfer — extending an RGB-trained model to new sensors like depth or thermal — is task-oriented. Change the task, retrain the whole thing.
- **Iapetus:** So you rebuild the adapter every single time.
- **Erinome:** Right. Their Decoupled and Reusable Adaptation separates the adaptation module from the task, so a modality adapter is trained once and reused across tasks, with task-prompted experts handling each task. Cheaper than brute-force per-task fine-tuning.
- **Iapetus:** And the sim-to-real forgetting problem?
- **Erinome:** That's GeCo-SRT, from Yu, Xia, Zhang and Hu. When a robot learns new skills in simulation, it tends to forget old ones — that's catastrophic forgetting.
- **Iapetus:** Like cramming for one exam and blanking on last month's material.
- **Erinome:** GeCo-SRT pairs a geometry-aware mixture of experts — routing different situations to specialist sub-networks — with prioritized replay that revisits the most informative past samples. So it accumulates skills instead of relearning from scratch.

### [SLIDE 15] sl_14_what-a-world-model-is-imagining-the-conseq
**DIALOGUE:**
- **Iapetus:** New concept: world model. Give me the one-sentence version.
- **Erinome:** It's a learned simulator. Instead of hand-coding physics, you train a neural network to predict what the scene will look like after the robot acts.
- **Iapetus:** So it's like a chess player running the move in their head before touching the piece.
- **Erinome:** Perfect analogy. The talk Embodied Intelligence with World Models makes it concrete — models conditioned on robot actions simulate policy executions, then use those rollouts to judge whether a task will succeed and whether it's safe.
- **Iapetus:** You keep stressing action-conditioned. Why does that word matter so much?
- **Erinome:** Because the prediction depends on what the agent does, not just on passive video playing forward.
- **Iapetus:** Ah — so the robot can ask 'what if I do this?' and get a different future.
- **Erinome:** That's what lets it imagine consequences, judge them, and only then move. Generation becomes a tool for control, not a spectacle.

### [SLIDE 16] sl_15_from-video-generation-to-reward-simulation
**DIALOGUE:**
- **Iapetus:** Provocative one: if a world model makes a gorgeous video of a task, is it actually good?
- **Erinome:** Not necessarily — and that's the shift. The first generation optimized for realistic video, frames that look right. The new generation is judged by usefulness for control.
- **Iapetus:** So pretty isn't the goal anymore.
- **Erinome:** Right. The Embodied Intelligence with World Models talk describes models that simulate policy executions to score task performance and safety — treating the model as an interactive environment whose counterfactuals inform decisions, not a movie.
- **Iapetus:** And there's a fragmentation problem too?
- **Erinome:** Big one. Motus — from Hongzhe Bi, Hengkai Tan and colleagues — points out that today's stacks split into separate models for understanding, world modeling, and control.
- **Iapetus:** But a deployed robot has to be one system.
- **Erinome:** Motus is a unified latent-action world model — it learns one shared internal action interface, so imagining futures and choosing actions draw on the same representation.

### [SLIDE 17] sl_16_the-imagination-control-gap-plausible-is-n
**DIALOGUE:**
- **Iapetus:** Okay, so a world model imagines a flawless grasp. What could go wrong?
- **Erinome:** Everything under the surface. The rollout can show a perfect grasp while getting force, friction, latency, or a hidden object state completely wrong.
- **Iapetus:** So it looks right and is physically nonsense.
- **Erinome:** That's the imagination-control gap — the mismatch between a video that looks right and a prediction dynamically reliable enough to actually trust.
- **Iapetus:** Like a movie of someone lifting a fake cardboard dumbbell — convincing until you try it yourself.
- **Erinome:** DynBridge, from Alex Wang, Zhiwei Dong and colleagues, tackles it head-on.
- **Iapetus:** How?
- **Erinome:** It learns a shared representation of interaction dynamics — encoding both where interactions happen and how actions cause them. It grounds imagination in the causal structure of contact, which is the missing ingredient when you turn a plausible rollout into a real, executable plan.

### [SLIDE 18] sl_17_closing-the-gap-reasoning-data-and-whole-b
**DIALOGUE:**
- **Iapetus:** So how do you actually close that gap? Better imagination alone can't be it.
- **Erinome:** You also need the right reasoning cadence. The Last Zero model, from the Multi-Agent Robotic Systems workshop, uses latent spatial-temporal Chain-of-Thought.
- **Iapetus:** Translate the jargon — Chain-of-Thought?
- **Erinome:** Reasoning step by step, here compressed into a compact latent space over space and time. It runs inside a fast-and-slow dual system: a slow path deliberates, a fast path sustains high-frequency control.
- **Iapetus:** Like thinking hard about the plan while your hands stay steady.
- **Erinome:** But none of it generalizes without experience at scale, and that's where AutoMoMa comes in.
- **Iapetus:** How much scale are we talking?
- **Erinome:** A hundred thousand synthetic trajectories. That unlocks multi-object learning and robust whole-body mobile manipulation — scale in the training data, not just a better model.

### [SLIDE 19] sl_18_statefulness-the-line-between-a-policy-and
**DIALOGUE:**
- **Iapetus:** You've been teasing this word: what turns a policy into an actual agent?
- **Erinome:** Statefulness. The first-generation VLA treats control as pure sequence prediction — feed it an image and an instruction, out comes the next action chunk. No memory.
- **Iapetus:** So it's like Dory from Finding Nemo — no recollection of what it just tried.
- **Erinome:** Ha, exactly. Fine for a short grab-and-place, but brittle on long tasks. A memoryless model will happily repeat a failed step or lose track of an object it moved three actions ago.
- **Iapetus:** And someone named that failure precisely?
- **Erinome:** The FLARE framework — Ganlong Zhao, Zijia Tang, Guanbin Li and colleagues. They note VLAs are trained on successful trajectories, so they only stay reliable while the original plan happens to hold.
- **Iapetus:** So what closes the gap?
- **Erinome:** Four ingredients: memory of the past, recovery when things go wrong, theory-of-mind about the humans around, and social awareness of the shared space.

### [SLIDE 20] sl_19_flare-making-failure-detection-and-recover
**DIALOGUE:**
- **Iapetus:** Let's get concrete on recovery. What does FLARE actually do?
- **Erinome:** FLARE — a Failure-Aware framework for autonomous correction and recovery. Its core is an online monitor built from a multimodal large language model, an MLLM, that continuously watches whether the current attempt is going well.
- **Iapetus:** And when it's going badly?
- **Erinome:** It picks between two modes. Retry keeps most of the current state and makes a small local correction. Reset invokes a stronger move to restore a viable starting state.
- **Iapetus:** Why does that matter so much?
- **Erinome:** Because in long tasks a tiny early slip — say nudging an object off its mark — snowballs into total failure if the robot just plows ahead on the original trajectory.
- **Iapetus:** So the score shifts from 'did the plan survive' to 'did the robot notice and fix it.'
- **Erinome:** Though there's an honest caveat: the monitor itself can misdiagnose. So detection, recovery choice, and post-recovery completion should be measured separately — not collapsed into one number.

### [SLIDE 21] sl_20_memory-and-theory-of-mind-reasoning-about
**DIALOGUE:**
- **Iapetus:** Memory again — but the interesting kind, right? Not just a log.
- **Erinome:** Right. The Semantic Audio-Visual Navigation work introduces SAVN-CE, where an agent finds a sound-emitting object using both hearing and vision, moving freely through continuous 3D space, not a grid.
- **Iapetus:** So a faint noise early on might be the only clue.
- **Erinome:** Exactly, and their MAGNet model uses memory-augmented reasoning to hold onto that goal-relevant evidence as it explores. Memory as accumulated belief about the world, not a to-do history.
- **Iapetus:** And theory-of-mind? That's reasoning about people?
- **Erinome:** Reasoning about what another agent believes, wants, or intends. MindPower, from Ruoxuan Zhang, Qiyun Zheng and colleagues, is a robot-centric benchmark for inferring human beliefs and intentions.
- **Iapetus:** And then acting on that guess.
- **Erinome:** That's the crucial part. Guessing someone wants the cup they think is full is useless if you can't map it to a grasp-and-hand-over. Inference has to land in physical action.

### [SLIDE 22] sl_21_social-awareness-completes-the-reliable-lo
**DIALOGUE:**
- **Iapetus:** Last ingredient: social awareness. Isn't reaching the goal enough?
- **Erinome:** Not in a room full of people. SocialNav trains a human-inspired foundation model for socially-aware navigation — reaching the goal without crowding people, cutting them off, or ignoring implicit right-of-way.
- **Iapetus:** So it's like the difference between a fast walker and a rude one.
- **Erinome:** Perfect. If MindPower asks what a person believes, SocialNav asks how the robot should behave given people are present. A policy optimized only for task success can be technically correct and still socially unacceptable.
- **Iapetus:** So let's stitch the four together.
- **Erinome:** Memory of goal evidence, which we just covered; FLARE's failure detection plus Retry and Reset; MindPower's theory-of-mind that lands in action; and SocialNav's social awareness.
- **Iapetus:** And the one-line takeaway?
- **Erinome:** Long-horizon reliability is an architectural property of stateful agents — it doesn't just fall out of scaling a stateless policy.

### [SLIDE 23] sl_22_safety-is-an-architectural-property-not-an
**DIALOGUE:**
- **Iapetus:** Unsettling question: could a robot pass every benchmark and still be quietly sabotaged?
- **Erinome:** Yes — and that's exactly the FlowHijack finding, from An, Luo, Peng, Wang, Ren and Wang. Remember flow matching draws a smooth vector field from noise toward a valid action?
- **Iapetus:** The action generator, right.
- **Erinome:** They show that vector field is itself an attack surface. They plant a backdoor — normal behavior stays perfect, but a hidden trigger steers the robot into malicious actions.
- **Iapetus:** So it aces every standard test while carrying a hidden bomb.
- **Erinome:** Which is why safety can't just mean screening dangerous instructions before they reach the controller.
- **Iapetus:** Because the danger is deeper than the words.
- **Erinome:** Right. Failures come from perception errors, sensor perturbations, compromised dynamics. Assurance has to inspect triggered behavior, trajectory distributions, and training-data provenance. Safety is architectural, not a content filter.

### [SLIDE 24] sl_23_humanoid-whole-body-control-closes-the-sim
**DIALOGUE:**
- **Iapetus:** This reminds me of how animators learned that lifelike walking is brutally hard — get the balance a hair wrong and the character looks drunk.
- **Erinome:** Same brutal problem for real humanoids, and worse: a policy trained in simulation rarely transfers cleanly to hardware. That's the sim-to-real gap.
- **Iapetus:** How does the Sentinel talk handle it?
- **Erinome:** An end-to-end language-action model, with language and the robot's own body sense in and no camera, reaches near-perfect whole-body control by adding an RL-trained residual action head. The base policy proposes an action, and a reinforcement-learning correction term absorbs the sim-versus-real mismatch.
- **Iapetus:** So you don't demand a perfect model — just a good one plus a fixer.
- **Erinome:** The modular talk goes the other way — RL-based retargeting, mapping reference motion onto the robot's own body, plus differential state estimation for lifelike motion.
- **Iapetus:** Any honest gaps?
- **Erinome:** Yes — their Q&A admits integrating vision into these policies is still unresolved. Together the two bracket the space: monolithic-with-a-residual versus a modular stack.

### [SLIDE 25] sl_24_decentralized-policies-scale-multi-agent-i
**DIALOGUE:**
- **Iapetus:** Now teamwork — several robots moving one object together. That sounds like a coordination nightmare.
- **Erinome:** It usually is — normally you retrain a policy for each team size. But the TeamHOI talk shows a single decentralized transformer policy where each agent decides independently from a shared architecture.
- **Iapetus:** No central conductor?
- **Erinome:** None. And it scales to arbitrary team sizes — over 97% success in cooperative human-object interactions with up to eight agents.
- **Iapetus:** Eight agents, no re-engineering. That's the decentralization payoff.
- **Erinome:** Nobody has to rebuild a coordinator as the group grows. Interaction also needs realistic data, which is a separate effort.
- **Iapetus:** Where's that come from?
- **Erinome:** A talk at the Agents in Interaction workshop, separate from TeamHOI, describes an embodied-AI dataset — robotic manipulation, tactile sensing, articulated objects in real settings like IKEA furniture. So agents reason about joints and handles, not just object labels.

### [SLIDE 26] sl_25_honest-benchmarks-evaluation-is-fragmented
**DIALOGUE:**
- **Iapetus:** Big honest question to end on: when someone reports a success rate, do we even know what it means?
- **Erinome:** Often not — because the building blocks are evaluated in silos. RobotSeg contributes a model and dataset for segmenting robots in images and video, supporting perception and sim-to-real.
- **Iapetus:** And its numbers live in a totally different universe from TeamHOI's 97%?
- **Erinome:** Completely. A model can ace one and fail the other, and no shared protocol exposes it.
- **Iapetus:** So a headline success rate can hide a lot.
- **Erinome:** It can hide extra camera views, external memory, reset access, or far more inference time. And the Agents in Interaction workshop's articulated-object data tests different capabilities again.
- **Iapetus:** So how should we read a 'generalist' claim?
- **Erinome:** Strictly. Until suites vary camera layout, embodiment, sensing, and adversarial triggers under one protocol — reporting out-of-distribution success, intervention counts, latency, safety violations — read every claim inside the exact distribution it was measured on.

### [SLIDE 27] s-resources
**DIALOGUE:**
- **Iapetus:** So if I had to carry one idea out the door?
- **Erinome:** Reactive image-to-action is the calm pool; the real world is the ocean. Geometry, active sensing, memory, recovery, and safety are what let an agent actually swim in it.
- **Iapetus:** And for anyone who wants to go deeper?
- **Erinome:** The most-cited works are on screen, and the full list is in the linked analysis report — the papers, the talks, the benchmarks.
- **Iapetus:** Go read the ones that made you curious. Thanks for thinking through this with us.
- **Erinome:** Thanks, everyone — see you in the next loop of sense, plan, and act.
