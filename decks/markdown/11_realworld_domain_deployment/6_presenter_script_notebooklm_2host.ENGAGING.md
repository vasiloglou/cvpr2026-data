# Structured Presenter Script (NotebookLM two-host, engaging draft)

### [SLIDE 1] sl_01_real-world-vision-driving-remote-sensing-a
**DIALOGUE:**
- **Iapetus:** So here's my honest question going in: what does it actually mean for computer vision to work in the real world?
- **Erinome:** That's the whole frame. This talk pulls CVPR 2026 together around three verticals — driving, remote sensing, and industrial systems — and asks exactly that.
- **Iapetus:** Three very different worlds, though. Cars, satellites, factories.
- **Erinome:** Different worlds, one recurring lesson. Real vision moves past neat lab tests, driving's hardest problem turns out to be evaluation rather than perception, and simulation only helps if it keeps the geometry honest.
- **Iapetus:** And I'm guessing none of that is hand-waving.
- **Erinome:** Right — the claims we make trace to named papers, talks, and people from the corpus. So let's take the tour.

### [SLIDE 2] s-events
**DIALOGUE:**
- **Iapetus:** Okay, give me the lay of the land. Who are we going to hear from?
- **Erinome:** A few standouts. World-Lens takes on full-spectrum evaluation of driving world models. Sim-Scale is about learning to drive from real-world simulation at scale.
- **Iapetus:** And on the deployment side?
- **Erinome:** A talk on foundation models for autonomous driving, plus the 4th Workshop on Maritime Computer Vision — yes, boats get computer vision too.
- **Iapetus:** What about the papers everyone keeps citing?
- **Erinome:** URScenes for unstructured roads, TruckDrive for long highways, DocSeeker for long documents, CausalVAD for causal driving, and DLWM for Gaussian-centric pretraining.
- **Iapetus:** That's a buffet. Let's start eating.

### [SLIDE 3] sl_02_closed-set-benchmarks-assume-the-world-sto
**DIALOGUE:**
- **Iapetus:** So what's a closed-set benchmark? That phrase keeps coming up.
- **Erinome:** It's a test with a fixed guest list. A model gets graded on a known set of categories, captured with one kind of sensor, usually in clean conditions.
- **Iapetus:** Like a spelling bee where you get the exact word list in advance.
- **Erinome:** And the tutorial introduction frames the deeper problem: the field is moving from AV 1.0 — separate modules each trained on its own — to AV 2.0, integrated learned systems. Those siloed pipelines created data bottlenecks.
- **Iapetus:** Because the real road never sends you the word list.
- **Erinome:** Right. And it gets concrete with URScenes, from Runsen Liu and colleagues — the first multi-scenario dataset for unstructured roads, collected in open-pit mines to stress-test dust, fog, and snow.
- **Iapetus:** Conditions curated urban datasets basically never have.
- **Erinome:** And the lesson lands: deployment doesn't just lower your score. It changes which failures actually matter.

### [SLIDE 4] sl_03_scale-and-range-break-perception-built-for
**DIALOGUE:**
- **Iapetus:** Okay, hit me with a number that reframes this.
- **Erinome:** TruckDrive — from Filippo Ghilotti, Mario Bijelic, Felix Heide and colleagues — a highway autonomy dataset with 165,000 annotated frames, benchmarking detection out to 1,000 meters in 2D and 400 meters in 3D.
- **Iapetus:** A full kilometer? Most driving benchmarks care about, what, tens of meters?
- **Erinome:** And at highway speed, a truck has to plan around objects that are still just a handful of barely resolvable pixels.
- **Iapetus:** So a short-range detector could ace its test and still be dangerous on a highway.
- **Erinome:** That's the reframing. The real question stops being fine-grained classification up close and becomes metric consistency at extreme range.
- **Iapetus:** So new operational domains need new ground truth.
- **Erinome:** Right — TruckDrive and URScenes together say you can't audit reliability on benchmarks that never sampled the conditions you'll actually face.

### [SLIDE 5] sl_04_the-same-signal-to-noise-trap-recurs-acros
**DIALOGUE:**
- **Iapetus:** This reminds me of trying to find one sentence in a giant legal contract — the answer is in there, but it's buried under a hundred pages of boilerplate.
- **Erinome:** That's exactly the failure DocSeeker names — from Hao Yan, Yuliang Liu and colleagues. It's a system for long-document understanding, and the problem is signal-to-noise.
- **Iapetus:** Wait, define the players. DocSeeker uses what kind of model?
- **Erinome:** A multimodal large language model — MLLM — one that jointly reads images and text. And these models degrade sharply as documents get longer, because the useful evidence gets drowned out.
- **Iapetus:** So what's the fix?
- **Erinome:** Structured visual reasoning with explicit evidence grounding — force the model to locate and cite the evidence rather than guess.
- **Iapetus:** And that same trap shows up in driving and satellites?
- **Erinome:** That's the through-line. A distant object on the highway, a wide satellite tile — the relevant signal is a tiny fraction. Real vision has to be built on grounding and structure, not just bigger models.

### [SLIDE 6] sl_05_from-module-accuracy-to-verifiable-operati
**DIALOGUE:**
- **Iapetus:** So if the old scoreboard is broken, what are we actually optimizing for now?
- **Erinome:** That's the through-line. Put the pieces together — the AV 1.0 to AV 2.0 story, TruckDrive's 165,000 long-range frames, URScenes' mine-collected dust and fog, DocSeeker's evidence grounding — they all point the same way.
- **Iapetus:** Which is?
- **Erinome:** The closed-set benchmark, with fixed categories and clean short-range inputs, is no longer the right measure of progress.
- **Iapetus:** Because real deployment throws all the hard stuff at you at once.
- **Erinome:** Exactly — unknown categories, extreme range, adverse weather, and overwhelming clutter, simultaneously.
- **Iapetus:** So the new target is...
- **Erinome:** Verifiable, grounded, operationally reliable systems. Datasets that deliberately sample adversity, and models that can justify decisions under low signal-to-noise. That's the shift the rest of the talk builds on.

### [SLIDE 7] sl_06_visual-realism-is-not-a-safety-signal-for
**DIALOGUE:**
- **Iapetus:** First, what even is a driving world model?
- **Erinome:** A learned simulator that generates future sensor observations, so you can test a self-driving policy inside it. And the tempting way to judge one is: do the videos look real?
- **Iapetus:** And I'm guessing that's the trap.
- **Erinome:** Precisely the trap, per the World-Lens work. A clip can look totally convincing while its depth is inconsistent, its agents move implausibly, or the scene evolves in ways that would be catastrophic if a real car trusted it.
- **Iapetus:** So it's like a movie set — gorgeous facade, nothing behind the doors.
- **Erinome:** That's the analogy. So World-Lens runs full-spectrum evaluation: it scores 4D functional reliability, physical plausibility, and behavioral safety.
- **Iapetus:** And 4D means...?
- **Erinome:** Three-dimensional space over time. So the question shifts from 'does this look like a road' to 'is this geometry coherent, and would an agent behave safely in it.' A beauty contest becomes an audit.

### [SLIDE 8] sl_07_binary-collision-counts-hide-the-differenc
**DIALOGUE:**
- **Iapetus:** Give me the concrete failure here.
- **Erinome:** The go-to number in driving simulation is the collision rate — count how many runs end in a crash, lower is better.
- **Iapetus:** Sounds reasonable on the surface.
- **Erinome:** But that binary view drops three things in one bucket: a curb graze, a millimeter of simulation jitter, and a high-speed head-on collision.
- **Iapetus:** Wait — a jitter glitch counts the same as a fatal crash?
- **Erinome:** Same tally mark. So a system can look safe on paper while its rare failures are exactly the deadly ones. Even CausalVAD, which we'll meet next, reports its headline gain as a collision rate — a 75% drop on nuScenes.
- **Iapetus:** That's the part that gets me — the metric hides the danger.
- **Erinome:** Which is why World-Lens pushes severity-aware, functional scoring. A credible stack separates perceptual fidelity, geometric consistency, dynamical plausibility, and closed-loop consequence — so the metric you optimize actually tracks physical risk.

### [SLIDE 9] sl_08_plausible-explanations-are-not-faithful-ac
**DIALOGUE:**
- **Iapetus:** Okay, what's an end-to-end driving stack, quickly?
- **Erinome:** One learned policy that maps sensors straight to trajectories. And the trouble is training data is full of coincidences — the car ahead usually keeps moving, so brake lights and stopping get tangled together.
- **Iapetus:** So the model learns the coincidence, not the cause.
- **Erinome:** Jiacheng Tang, Zhiyuan Zhou, Zhuolin He and colleagues call that causal confusion. Their CausalVAD applies a causal intervention that subtracts those contextual biases, so the model responds to what actually matters.
- **Iapetus:** Does it pay off in a real number?
- **Erinome:** CausalVAD cuts collision rates by 75% on nuScenes — a widely used real-world driving benchmark.
- **Iapetus:** Seventy-five percent, just from removing spurious correlations?
- **Erinome:** Just from de-confounding. And the message with World-Lens is clear: reliability comes from probing what a system depends on causally, not from trusting a trajectory just because it looks smooth.

### [SLIDE 10] sl_09_evaluation-is-the-bottleneck-functional-ca
**DIALOGUE:**
- **Iapetus:** So if I had to name the single bottleneck in driving right now, what is it?
- **Erinome:** Evaluation. Not representation. World-Lens shows visual realism and binary event counts hide geometric and behavioral failure.
- **Iapetus:** And CausalVAD's angle?
- **Erinome:** That a plausible trajectory can rest on spurious correlations — remove them by intervention and you get that 75% collision-rate drop on nuScenes.
- **Iapetus:** So both say: stop trusting appearance, start probing.
- **Erinome:** Right — the field needs functional and causal probes, not appearance scores and undifferentiated crash counts.
- **Iapetus:** And who grounds that in the actual road?
- **Erinome:** The talk on foundation models for autonomous driving — cooperative perception, real-time digital twins, and sensor fusion at UCLA smart intersections. It tests systems against real-world mess, and sets up the shift to verifiable operational reliability.

### [SLIDE 11] sl_10_why-synthetic-driving-data-usually-fails-g
**DIALOGUE:**
- **Iapetus:** Here's my naive take: if we need more data, just generate photorealistic images, right?
- **Erinome:** That's the intuition, and it's where naive synthetic data fails. A driving policy doesn't care if an image looks pretty to a human.
- **Iapetus:** What does it care about?
- **Erinome:** Whether the scene's geometry, agent dynamics, and sensor formation match what it'll actually see. An image can look plausible to your eye while being statistically wrong for the depth or occupancy the policy relies on.
- **Iapetus:** So it's like a stage backdrop of a canyon — looks convincing, but you'd fall right through it.
- **Erinome:** Perfect analogy. High visual diversity, low decision relevance.
- **Iapetus:** So the good approaches don't just generate freely.
- **Erinome:** Right — as we'll see, they constrain generation with representations that carry geometry explicitly, varying nuisance stuff like weather while keeping the structural invariants intact.

### [SLIDE 12] sl_11_gaussian-anchored-world-models-geometry-as
**DIALOGUE:**
- **Iapetus:** So how do you keep the geometry honest in practice?
- **Erinome:** Sim-Scale — 'Learning to Drive via a Real-World Simulation at Scale' — reconstructs real driving environments using multi-view Gaussian Splatting.
- **Iapetus:** Gaussian Splatting — unpack that.
- **Erinome:** You represent a scene as millions of tiny 3D blobs, Gaussians, fitted to camera images, so you can re-render it from new viewpoints with the geometry preserved.
- **Iapetus:** So because it's a reconstruction of a real place, not a hallucinated video—
- **Erinome:** The training data carries genuine 3D structure. And DLWM, by Yiyao Zhu, Xu Yan and colleagues, makes the same bet on the training side — dual latent world models for holistic Gaussian-centric pre-training.
- **Iapetus:** Meaning the model organizes itself around that Gaussian scene description?
- **Erinome:** Rather than dense bird's-eye grids or sparse queries. They're separate methods, but they share one bet: put geometry at the center so simulation and pretraining stay honest about where things are.

### [SLIDE 13] sl_12_object-level-real-to-sim-recovering-positi
**DIALOGUE:**
- **Iapetus:** Okay, the background is anchored — but what about the actual objects in the scene?
- **Erinome:** Great instinct. Decision-relevant simulation needs individual objects with correct pose and extent, not just a nice environment.
- **Iapetus:** And that's UniPR?
- **Erinome:** UniPR — 'Unified Object-level Real-to-Sim Perception and Reconstruction from a Single Stereo Pair,' from Chuanrui Zhang, Yingshuang Zou and colleagues. It takes a stereo image pair and, in one forward pass, recovers each object's position, physical scale, and 3D shape in camera coordinates.
- **Iapetus:** One pass — instead of the usual detection, then segmentation, then reconstruction chain?
- **Erinome:** Exactly, that brittle chain collapses into a single step. And the payoff is that it's metrically grounded — real scale, real camera-frame position.
- **Iapetus:** So you could seed a simulator with it and even drive a robot?
- **Erinome:** Right — real-to-sim at the granularity where interaction physics actually matters, not just a good-looking background.

### [SLIDE 14] sl_13_anchored-geometry-pays-off-in-the-long-tai
**DIALOGUE:**
- **Iapetus:** What about the rare cases, beyond the common ones?
- **Erinome:** The long tail — the rare objects real collection barely captures. SemLT3D, from Hao Vo, Khoa Vo and colleagues, tackles that.
- **Iapetus:** What's the trick?
- **Erinome:** Camera-only detectors get dominated by frequent classes, so they distill specialized experts guided by semantics to counter that imbalance for the rare tail categories.
- **Iapetus:** And you said there's a wild real-world proof of render-versus-real?
- **Erinome:** The best evidence comes from off the road entirely — the Blue Ghost Lunar Lander's vision navigation estimated its altitude and position in real time by matching rendered simulated imagery against its live camera feed.
- **Iapetus:** On an actual moon landing? A wrong render would just... fail.
- **Erinome:** Catastrophically. So it only works if rendered geometry is faithful to the real surface — the same principle underlying honest driving simulation, proven where there's no room for a pretty-but-wrong picture.

### [SLIDE 15] sl_14_earth-observation-is-not-internet-imagery
**DIALOGUE:**
- **Iapetus:** We're pivoting to remote sensing — satellites, drones. Can't we just point our best image models at Earth?
- **Erinome:** That's the trap. Foundation models trained on ordinary web photos assume RGB, ground-level viewpoints, and everyday object statistics — none of which hold for Earth observation.
- **Iapetus:** Why not?
- **Erinome:** Because synthetic-aperture radar, optical satellites, and drones each measure the world through totally different physics. It's like handing a portrait photographer an X-ray machine and expecting the same instincts.
- **Iapetus:** So generic multimodal models just don't cut it?
- **Erinome:** Xiao, Cheng, Xu and colleagues, in GeoMMBench and GeoMMAgent, document that they stay boxed in by discipline-specific challenges generic pretraining never covers.
- **Iapetus:** Any concrete failure?
- **Erinome:** Gross, Matha, Fahmy and colleagues' OccuFly shows terrestrial models hit a pronounced domain gap on aerial imagery, missing smaller, rarer categories. And GeoSANE, from Hanna, Falk, Yu and Borth, notes every geospatial model only captures part of the landscape.

### [SLIDE 16] sl_15_sar-and-time-are-not-grayscale-photos-enco
**DIALOGUE:**
- **Iapetus:** You keep saying SAR — spell that out for me.
- **Erinome:** Synthetic-aperture radar. It images the ground by bouncing microwaves off it, so you get all-weather, day-and-night coverage. But its speckle, geometry, and temporal behavior look nothing like a photo.
- **Iapetus:** So treating it like weird grayscale photography is a mistake?
- **Erinome:** Exactly what Zhang, Yang, Ye and colleagues argue in FUSAR-GPT. Their vision-language model embeds spatiotemporal features and uses a two-stage decoupled design, so SAR-specific structure is represented before the language model even tries to interpret it.
- **Iapetus:** And you mentioned time being mishandled too.
- **Erinome:** Choi, Kang, Kim, Oh and Cho, in Time Without Time, turn single images into pseudo-temporal video to jointly super-resolve space and time — treating temporal structure as a first-class signal, not something to composite away.
- **Iapetus:** So the moral is: build dedicated stages, don't just prompt a frozen general model.
- **Erinome:** Right — radar physics and temporal structure both demand their own representation. Prompting can't supply that.

### [SLIDE 17] sl_16_adapt-the-model-don-t-just-adapt-the-promp
**DIALOGUE:**
- **Iapetus:** So if you need specialization, do you retrain everything, or is there a shortcut?
- **Erinome:** Two honest strategies. GeoSANE, from Hanna, Falk, Yu and Borth, goes model-centric — instead of reassembling incompatible pretraining corpora, it learns geospatial representations directly from existing foundation models, treating their weights as the knowledge source.
- **Iapetus:** Useful when the original datasets are locked away.
- **Erinome:** Exactly — but bounded by whether those models hold complementary rather than redundant or conflicting information.
- **Iapetus:** And the other strategy?
- **Erinome:** Adapt at inference. Yang, Wang, Hou and Hu's Test-Time Multi-Prompt Adaptation for open-vocabulary remote-sensing segmentation — OVRSIS, recognizing categories never labeled in training — tunes multiple prompts at test time to sharpen unseen classes.
- **Iapetus:** So which wins?
- **Erinome:** Neither alone. Prompting can select and reweight concepts a model already encodes, but genuine cross-modal capability has to be built into the representation. Adapt the model — don't just prompt it.

### [SLIDE 18] sl_17_expert-level-geospatial-intelligence-needs
**DIALOGUE:**
- **Iapetus:** If specialization is mandatory, how do we even know it worked?
- **Erinome:** You need evaluation that measures it. Xiao, Cheng, Xu and colleagues built GeoMMBench and GeoMMAgent to probe expert-level multimodal intelligence across geoscience and remote sensing.
- **Iapetus:** Why not just use a generic visual question-answering score?
- **Erinome:** Because a strong general VQA score tells you nothing about whether a model reads SAR or resolves a rare land-cover class. Those are the discipline-specific challenges generic benchmarks miss.
- **Iapetus:** And for dense 3D understanding?
- **Erinome:** OccuFly — from Gross, Matha, Fahmy, Song, Cremers and Meeß — evaluates semantic scene completion from the aerial view, and exposes that terrestrial models fail exactly on smaller and rarer categories.
- **Iapetus:** The failures a single accuracy number would just average away.
- **Erinome:** So pair every adaptation method — GeoSANE, test-time prompt tuning — with a domain-native benchmark stressing rare classes, sensor physics, and 3D structure. Then you can prove the domain gap actually shrank.

### [SLIDE 19] sl_18_from-flagging-unknowns-to-naming-them-at-d
**DIALOGUE:**
- **Iapetus:** Quick aside — think of an old field guide to birds. It's great until you spot something not in the book, and then you're just stuck writing 'unknown bird' in the margin.
- **Erinome:** That's precisely the deployment problem. Roads, satellite scenes, warehouses — they all contain objects absent from the training ontology, the fixed category list.
- **Iapetus:** And there's a whole approach for that?
- **Erinome:** Open-World Object Detection — it can flag an unfamiliar object as 'unknown.' But Azeem, Wang, Li and Siddique point out that flagging is where most systems stop, leaving a human to type in the label.
- **Iapetus:** So you're stuck at 'unknown bird' forever.
- **Erinome:** Right. Their Prompt-Free Unknown Label Generation closes the gap — it generates a semantic label for the discovered object, no operator prompt or vocabulary needed at deployment.
- **Iapetus:** Detection and naming as one discovery step.
- **Erinome:** The catch to flag: a generated name can be fluent yet taxonomically wrong or too broad, so naming stability has to be measured, not just localization.

### [SLIDE 20] sl_19_teaching-lidar-to-see-anomalies-with-filte
**DIALOGUE:**
- **Iapetus:** How do you teach a car to notice something genuinely new on the road?
- **Erinome:** Picture a fallen cargo item or debris no classifier was ever trained on. Mosco, Fusaro and Pretto treat it as anomaly segmentation on point clouds — LiDAR's 3D dots of the world.
- **Iapetus:** But if it's never seen the anomaly, how does it train?
- **Erinome:** They inject synthetic anomaly objects from ModelNet — a standard library of 3D CAD shapes — into real scans.
- **Iapetus:** Doesn't that risk it just memorizing those specific shapes?
- **Erinome:** That's the clever part — they filter out any ModelNet shapes overlapping with classes already in real LiDAR datasets. So the model learns generic 'this is out-of-distribution,' not a leaked category.
- **Iapetus:** Stronger than random cut-and-paste, then.
- **Erinome:** Much. But keep it honest: synthetic CAD may teach shape discontinuity without reproducing the reflectance, sparsity, occlusion, and motion of real hazards.

### [SLIDE 21] sl_20_weak-supervision-turning-points-and-prompt
**DIALOGUE:**
- **Iapetus:** What's SAM? It's everywhere in segmentation talks.
- **Erinome:** The Segment Anything Model — a promptable foundation segmenter. Point at something, it outlines it. Works beautifully on everyday photos, but degrades on remote sensing because of domain shift and scarce labels.
- **Iapetus:** So how do you adapt it cheaply?
- **Erinome:** Subhani's ReSAM — Refine, Requery, Reinforce — runs a self-prompting loop. Instead of asking a human for dense masks, it starts from cheap point labels and iteratively refines its own prompts, requeries, and reinforces the good ones.
- **Iapetus:** Like a student who checks their own rough answer, tries again, and keeps the version that holds up.
- **Erinome:** Exactly that. And Zhu, Chen and Cheng push the same cheap-adaptation idea with a Dual-level Adapter for prompt-free curvilinear segmentation — thin, connected things like roads, vessels, cracks.
- **Iapetus:** Lightweight add-ons instead of retraining the whole model.
- **Erinome:** Right — the theme is minimum-sufficient supervision: detect cheaply, then convert those detections into labels the downstream task can consume.

### [SLIDE 22] sl_21_grounding-labels-itemized-text-and-spatial
**DIALOGUE:**
- **Iapetus:** Language supervision usually means one caption per image, right?
- **Erinome:** That's the default assumption — but Lyu, Zhao, Banerjee and colleagues note in Learning complete and explainable visual representations from itemized text supervision that domains like medical imaging and remote sensing come with itemized annotations.
- **Iapetus:** Itemized meaning...?
- **Erinome:** Lists of findings or items, not one sentence. Exploiting that structure lets the model build complete, explainable representations — another cheap route from weak list-style labels to per-item supervision.
- **Iapetus:** And grounding also has to know where things are, not just what?
- **Erinome:** Right. Wang, Tian, Le Wang, Qin and Zhou show in Spatial Matters that segmenting a 3D object from a phrase like 'the chair on the left' fails without explicit position guidance.
- **Iapetus:** And across a video?
- **Erinome:** Li, Du, Yin, Zhao and Su revisit two-stage Referring-by-Tracking to follow language-specified objects over time. So once you discover and name an unknown, these keep that label attached to the right object — in space and over time.

### [SLIDE 23] sl_22_fusion-helps-only-if-you-test-it-under-sen
**DIALOGUE:**
- **Iapetus:** More sensors is better, obviously. What could go wrong?
- **Erinome:** At the 4th Workshop on Maritime Computer Vision, the challenge summary fuses color, thermal, and LiDAR to detect obstacles under changing light. The case for diversity: when RGB fails at night or in glare, thermal and LiDAR still carry signal.
- **Iapetus:** So more sensors is the answer?
- **Erinome:** Not quite. The real lesson is that adverse-condition validation is inseparable from sensor choice. A benchmark run only in daylight tells you nothing about the moments where fusion is supposed to earn its cost.
- **Iapetus:** And what if a sensor just drops out mid-run?
- **Erinome:** That's the catch — a system tuned on clean, fully-present modalities can degrade unpredictably the moment one stream is dropped or misaligned.
- **Iapetus:** So you have to test missing and corrupted sensors, not just clean fusion.
- **Erinome:** Exactly — because in deployment the failure modes are the correlated cases where multiple sensors go bad together.

### [SLIDE 24] sl_23_real-time-correspondence-noise-breaks-mult
**DIALOGUE:**
- **Iapetus:** Even if the sensors all work, is there a subtler way fusion breaks?
- **Erinome:** Yes, and it's sneaky. He, Peng Hu and colleagues, in Bootstrapping Multi-view Learning for Test-time Noisy Correspondence, name it: multi-view learning fuses complementary views to improve perception, but real systems suffer Test-time Noisy Correspondence — TNC.
- **Iapetus:** TNC being...?
- **Erinome:** Cross-view misalignment from asynchronous sampling and transient network congestion. The views you expected to line up simply don't.
- **Iapetus:** Like a video call where the audio and lips drift out of sync — everything's there, but nothing matches up.
- **Erinome:** Perfect. And crucially, it happens at deployment, after all your training-time correspondence was clean.
- **Iapetus:** So you can't fix it with a better dataset.
- **Erinome:** Right — the misalignment is introduced by the operating environment itself. It's the runtime counterpart to the maritime fusion case: validate only under synchronized inputs, and you overstate real-world reliability.

### [SLIDE 25] sl_25_co-validate-fusion-and-efficiency-or-you-v
**DIALOGUE:**
- **Iapetus:** So can we validate fusion, efficiency, and reliability separately and call it a day?
- **Erinome:** No — that's the closing argument. The degradation problem is general. DocSeeker shows multimodal LLMs drop hard on long documents as a collapsing signal-to-noise ratio dilutes the evidence.
- **Iapetus:** The same dilution that hits long temporal sequences and multi-sensor streams.
- **Erinome:** Exactly the same shape. And Dixit, Aziz and colleagues, in their talk on the brittleness of AI image watermarking, show watermarks break under visual paraphrasing attacks — the problem their PECCAVI technique is built to resist — robustness proven on clean inputs just evaporates under adversarial shifts.
- **Iapetus:** So clean-input scores are basically a mirage.
- **Erinome:** Add DeDelayed, which splits video inference between a local and a remote model to cut latency, plus the fusion results we just saw, and the point is you can't validate fusion, efficiency, and reliability in isolation. A dark scene may need thermal, deeper inference, or both; an easy frame permits aggressive skipping.
- **Iapetus:** So what actually reveals whether the system holds together?
- **Erinome:** A shared protocol coupling sensor degradation, compute budget, and safety-relevant output. Deployment leadership comes from owning that evaluation loop — not from owning the biggest model.

### [SLIDE 26] s-resources
**DIALOGUE:**
- **Iapetus:** So if I had to carry one thing out of this whole tour?
- **Erinome:** Across driving, remote sensing, and industrial vision, the real leverage moved from the model to the evaluation — grounding, geometry, and honest tests under real adversity.
- **Iapetus:** And for anyone who wants to actually go deeper?
- **Erinome:** The most-cited works are on screen — World-Lens, Sim-Scale, CausalVAD, GeoMMBench among them — and the full list is in the linked analysis report.
- **Iapetus:** So pick a thread that hooked you and pull.
- **Erinome:** That's the send-off. Thanks for walking the real world with us.
