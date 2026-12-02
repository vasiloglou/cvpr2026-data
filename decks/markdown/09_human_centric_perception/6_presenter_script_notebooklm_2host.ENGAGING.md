# Structured Presenter Script (NotebookLM two-host, engaging draft)

### [SLIDE 1] sl_01_human-centric-perception-motion-avatars-be
**DIALOGUE:**
- **Iapetus:** Here's a question to kick us off: what does it actually mean for a machine to understand a human?
- **Erinome:** That's the whole session in one line. And the surprising answer this year is that looking human — generating a person who moves smoothly, talks fluently — is not the same as understanding humans.
- **Iapetus:** So there's a gap between the pretty output and the real comprehension underneath.
- **Erinome:** The field is reorganizing around three ideas: that fluent output can hide a perceptual failure, that motion carries meaning and structure, and that physics is the constraint everyone keeps forgetting.
- **Iapetus:** And every claim we make today is anchored to actual named work, not vibes.
- **Erinome:** Right — real papers, real people. Let's walk the map.

### [SLIDE 2] s-events
**DIALOGUE:**
- **Iapetus:** Okay, before we go deep — give me the lay of the land. What's on the schedule?
- **Erinome:** There's a 3D Reconstruction oral session that gets into using velocity and acceleration — actual temporal dynamics — from a single camera. And a talk on SAM 3D Body, which is robust full-body human mesh recovery, meaning fitting a 3D body model to a person in an image.
- **Iapetus:** And workshops?
- **Erinome:** Several — Interactive Physical AI, Generative AI for XR and Identity, and one on AI-Generated Media and Security. So generation, identity, and trust all get their own rooms.
- **Iapetus:** What about the papers people keep citing?
- **Erinome:** The one everyone points to is Time Blindness — about what video models can't see. Then CVBench on cross-view understanding, MovieRecapsQA for video question answering, Superman unifying skeleton and vision, and a spatial-aware pretraining paper.
- **Iapetus:** Great — that's our itinerary. Let's start walking.

### [SLIDE 3] sl_02_plausible-output-hides-real-perceptual-fai
**DIALOGUE:**
- **Iapetus:** You know the student who writes a gorgeous essay about a book they never opened? Confident, well-structured, totally hollow.
- **Erinome:** That's the exact failure this whole first section is about. A model can produce a completely plausible sentence about a person — and never have actually integrated the evidence that would justify it.
- **Iapetus:** So the sentence sounds right, but the looking never happened.
- **Erinome:** Right. And that's dangerous, because our accuracy numbers reward the plausible sentence. The score looks reassuring while the perception underneath is broken.
- **Iapetus:** Wait — so the real shift is from just recognizing visible people and actions toward what?
- **Erinome:** Toward modeling humans as agents — things that evolve over time, obey physics, and act socially. The Time Blindness paper and Guo, Liu and Yu's CVBench both keep finding the same bug: premature semantic closure. The model commits to a story before it's looked.
- **Iapetus:** Which is why the fix isn't more data — it's better evaluation.
- **Erinome:** Redesigned tests, not raw scale, is the throughline.

### [SLIDE 4] sl_03_time-blindness-models-cannot-see-purely-te
**DIALOGUE:**
- **Iapetus:** Give me the number that makes this real.
- **Erinome:** Zero percent. State-of-the-art models score zero on this test. Humans score above ninety-eight.
- **Iapetus:** Zero? Not 'struggled a bit' — actually nothing?
- **Erinome:** A total collapse. This is Time Blindness, by Ujjwal Upadhyay, Mukul Ranjan, Zhiqiang Shen and Mohamed Elhoseiny. A video-language model is a system that takes video plus text and answers questions.
- **Iapetus:** And what's the test exactly?
- **Erinome:** Their benchmark, SpookyBench, deliberately scrambles each individual frame so it's meaningless on its own. The pattern only exists in how pixels change across time. You have to actually track motion to see it.
- **Iapetus:** So why do the models faceplant so hard?
- **Erinome:** Because they sample a few sparse frames and lean on a strong image encoder. They're basically pooling recognizable stills. Their 'video' skill is appearance recognition wearing a costume — take away the appearance, and there's nothing left.

### [SLIDE 5] sl_04_single-view-bias-many-cameras-still-one-po
**DIALOGUE:**
- **Iapetus:** Picture a handshake filmed by two cameras: one catches the hands, the other catches where each person is looking.
- **Erinome:** And here's the thing — neither camera alone tells the whole story. You only know who's shaking whose hand once you match the same people across both views.
- **Iapetus:** So human scenes are just... inherently multi-view.
- **Erinome:** That's the premise of CVBench — Cross-View Human Understanding — from Tianchen Guo, Chen Liu and Xin Yu. They pool synchronized multi-camera footage where the right answer demands fusing complementary, often occluded evidence.
- **Iapetus:** And let me guess — models don't fuse.
- **Erinome:** They diagnose a 'single-view bias.' The model confidently answers from one view instead of doing real cross-view fusion — and it's confidently wrong.
- **Iapetus:** So this is Time Blindness, but in space instead of time.
- **Erinome:** More cameras isn't enough. A system has to represent view correspondence, keep identities continuous, and handle when two views disagree — and today's models mostly don't.

### [SLIDE 6] sl_05_the-bottleneck-is-seeing-not-reasoning
**DIALOGUE:**
- **Iapetus:** Here's a provocative one: when a model gets a hard video question wrong, is it bad at thinking — or bad at seeing?
- **Erinome:** Great question, because the intuitive answer is 'thinking,' and this paper says no — it's seeing. This is MovieRecapsQA, from Shaden Shaar, Bradon Thymes, Sirawut Chaixanien, Claire Cardie and Bharath Hariharan.
- **Iapetus:** What's the setup?
- **Erinome:** An open-ended video question-answering benchmark. The model has to combine visual cues from recap frames with the dialogue in the subtitles, across a whole story.
- **Iapetus:** And 'open-ended' matters why?
- **Erinome:** Because answers are free-form, not multiple choice. You can't guess your way to a good score by eliminating options.
- **Iapetus:** So where do failures cluster?
- **Erinome:** In the perception step — extracting the on-screen facts — not in reasoning over facts it already has. Which is the same haunting refrain: if the model never sees the evidence, no amount of eloquent reasoning saves it, and its fluency hides the hole.

### [SLIDE 7] sl_06_specialists-and-generalists-solve-differen
**DIALOGUE:**
- **Iapetus:** Think of a family doctor versus a hand surgeon. The generalist knows a bit of everything; the specialist knows one thing cold.
- **Erinome:** That's exactly the split CrossHOI-Bench probes — from Qinqian Lei, Bo Wang and Robby Tan. HOI is human-object interaction: figuring out who is doing what to which object.
- **Iapetus:** So can a big general vision-language model just do it as well as a purpose-built detector?
- **Erinome:** Not quite either way. The generalist VLMs bring broad semantic coverage — they know lots of concepts. But the specialists still win on precise spatial localization and structured interaction prediction.
- **Iapetus:** So swapping one for the other loses something real.
- **Erinome:** Right, they solve different halves. And there's a fix Yingqian Min, Kun Zhou, Yifan Li and colleagues propose: perception-centric process reward models.
- **Iapetus:** Meaning you reward the looking, not just the final answer?
- **Erinome:** Outcome-only supervision is too coarse to tell where a model went wrong. Reward the perception steps directly, and you push it to actually gather evidence — attacking closure-before-looking head on.

### [SLIDE 8] sl_07_from-monolithic-sequences-to-semantic-moti
**DIALOGUE:**
- **Iapetus:** Say I type 'a person walks forward and waves.' For years, how did a model turn that into motion?
- **Erinome:** Like a black box. It squished your caption into one blended text-motion embedding and decoded that straight into a full 3D skeleton sequence.
- **Iapetus:** One vector for the whole thing? That feels lossy.
- **Erinome:** It is. Junkun Jiang, Ho Yin Au, Jingyu Xiang and Jie Chen argue in LaMoGen — Language to Motion Generation Through LLM-Guided Symbolic Inference — that it struggles with temporally accurate detail, and worse, gives you zero explainability. You can't ask why.
- **Iapetus:** So what do they add?
- **Erinome:** A reasoning step. A large language model first infers a structured representation they call LabanLite — inspired by how dancers describe movement: direction, dynamics. Only then is motion synthesized.
- **Iapetus:** So the structure becomes something I can read and edit, not a hidden number.
- **Erinome:** The honest catch: that vocabulary is a ceiling. If LabanLite can't express a subtle or culturally specific move, the generator can't produce it.

### [SLIDE 9] sl_08_unifying-skeleton-and-vision-for-one-motio
**DIALOGUE:**
- **Iapetus:** Quick aside — this reminds me of how, for years, translation apps had one system for detecting the language and a totally separate one for translating it. Two brittle tools bolted together.
- **Erinome:** That fragmentation is exactly the problem Xinshun Wang, Peiming Li, Ziyi Wang and colleagues name in Superman — Unifying Skeleton and Vision for Human Motion Perception and Generation.
- **Iapetus:** Fragmented how, in motion?
- **Erinome:** Separate specialists for 3D pose estimation, motion prediction, motion in-betweening. And a deeper split: skeleton methods are efficient and structural, vision methods capture appearance and scene context that bare joint coordinates just don't hold.
- **Iapetus:** So Superman fuses those two worlds?
- **Erinome:** Via a vision-guided motion tokenizer — a shared representation. The same model can estimate a skeleton from video, then predict its future motion.
- **Iapetus:** And the win is reuse — perception and generation stop being separate pipelines.
- **Erinome:** Right. The caveat is compression: a tokenizer tuned to fit everything may under-represent fingers, faces, or unusual body poses.

### [SLIDE 10] sl_09_composition-atomic-decomposition-and-part
**DIALOGUE:**
- **Iapetus:** Here's my mental model: instead of memorizing every word in the dictionary, you learn the alphabet and spell new words on the fly.
- **Erinome:** That's precisely the pitch of Open the Motion Door — from Ke Fan, Jiangning Zhang, Ran Yi and colleagues. Because text-to-motion datasets are small and narrow, models don't generalize to descriptions they've never seen.
- **Iapetus:** So their fix is compositional.
- **Erinome:** Break motion into atomic pieces that recompose. A never-before-seen prompt gets covered by recombining known building blocks — spelling new words from a learned alphabet.
- **Iapetus:** Nice. And there's a companion idea?
- **Erinome:** The PARTY framework — KunHo Heo, SuYeon Kim, Yonghyun Gwon, Youngbin Kim and MyeongAh Cho — Part-Guidance for Expressive Text-to-Motion Synthesis.
- **Iapetus:** What tension does it hit?
- **Erinome:** When you push for fine alignment to specific body parts, the whole body's physical coherence breaks. PARTY uses a dual-generation approach — per-limb control while keeping the body plausibly connected. Expressiveness without the puppet falling apart.

### [SLIDE 11] sl_10_from-one-body-to-many-coordinated-multi-pe
**DIALOGUE:**
- **Iapetus:** Two people shaking hands. If I generate each one independently, what goes wrong?
- **Erinome:** Everything about the connection. One reaches out — and the other's timing, orientation, hand shape all have to respond, not just happen to coexist. That's the crux of Interact2Ar.
- **Iapetus:** Whose work is that?
- **Erinome:** Pablo Ruiz-Ponce, Sergio Escalera, José García-Rodríguez, Jiankang Deng and Rolandos Alexandros Potamias. Full-body human-human interaction generation. Two people interacting is not two solo people played side by side.
- **Iapetus:** So it needs both good individual motion and real coordination — and that's been hard because of limited data.
- **Erinome:** Their trick pairs diffusion, for high-fidelity motion, with an autoregressive formulation — generating step by step, each frame conditioned on what already happened.
- **Iapetus:** So timing stays coherent over long sequences.
- **Erinome:** And it closes our arc: one caption, one body — then symbolic and unified representations, then compositional part-control — and now meaning living in the coordination between people, not in any single skeleton.

### [SLIDE 12] sl_11_the-mpjpe-angle-paradox-low-error-wrong-ph
**DIALOGUE:**
- **Iapetus:** Give me the metric everyone quietly trusts.
- **Erinome:** MPJPE — mean per-joint position error. It measures how far each predicted joint is from the truth, then averages. Low number, good motion — supposedly.
- **Iapetus:** And the twist?
- **Erinome:** The MPJPE-Angle Paradox, from this deck's own synthesis. The two motions on screen are an illustration, not a measured result. You can that average way down while the joint angles are actually wrong, the feet slide across the floor, and the body mesh clips right through objects that should hold it up.
- **Iapetus:** Wait — how does the number stay low if the physics is that broken?
- **Erinome:** Because averaging is forgiving. Lots of small distributed errors keep the mean tiny even when the articulation is anatomically impossible or the weight transfer makes no sense.
- **Iapetus:** So a motion can look smooth, score great, and still fail every test a physicist would run.
- **Erinome:** Exactly — and it echoes the gap the visual-physical alignment work points to for robots: 2D inputs alone aren't enough for actions in a 3D world.

### [SLIDE 13] sl_12_why-2d-perception-cannot-ground-3d-physica
**DIALOGUE:**
- **Iapetus:** Imagine trying to catch a ball with one eye closed. You see it, but you can't judge the depth — and you whiff.
- **Erinome:** That's the gap this slide is about. First, a VLA — Vision-Language-Action model — is a robot system that reads pixels plus a language instruction and outputs an action.
- **Iapetus:** And the problem?
- **Erinome:** Feng, Zhang, Wang, Luo, Yuan, Zheng and colleagues, in Spatial-Aware VLA Pretraining, point out most VLAs rely on 2D visual input — flat images — yet the actions play out in a 3D world of forces, distances, and contact.
- **Iapetus:** So this is the MPJPE paradox again, but for robots.
- **Erinome:** Exactly the embodied version. A policy can produce a visually reasonable action that's spatially or physically wrong, because it never represented 3D geometry in the first place.
- **Iapetus:** What's their fix?
- **Erinome:** Recover physical structure from big collections of human videos and use that as a pretraining signal — so perception is aligned with the physics the agent will actually be constrained by.

### [SLIDE 14] sl_13_visual-physical-alignment-as-the-path-to-v
**DIALOGUE:**
- **Iapetus:** So let me ask the blunt version: is a motion that looks perfect actually good enough?
- **Erinome:** No — and that's the unifying lesson. Visual plausibility and physical validity are two different properties, and only the second makes motion usable by an embodied agent.
- **Iapetus:** So a model can ace the 'looks right' axis and totally flunk the 'physically real' one.
- **Erinome:** Right. Feng, Zhang and colleagues operationalize the fix by aligning what the model sees with the 3D physical structure pulled from human videos — used as pretraining, so language-guided actions are grounded in 3D space, not just 2D appearance.
- **Iapetus:** And for us in the room, what changes?
- **Erinome:** The objective — and this is our recommendation, beyond what that paper tests. Don't just minimize positional error. Also check joint-angle limits, stable foot contact, plausible weight transfer, and no interpenetration.
- **Iapetus:** And visual-physical alignment helps with that?
- **Erinome:** It's one route toward it: it gives the model the 3D spatial grounding that flat images lack.

### [SLIDE 15] sl_14_the-hybrid-avatar-stack-structure-plus-lea
**DIALOGUE:**
- **Iapetus:** Think of building a character: you need a skeleton, then skin and clothes, and then a way to imagine the parts the camera never saw.
- **Erinome:** That's the hybrid avatar stack in one breath. The goal is a digital human you can re-animate into brand-new poses, not just view from one angle.
- **Iapetus:** So walk me through the three ingredients.
- **Erinome:** Parametric body models like SMPL give you a skeleton and articulation prior. 3D Gaussians are collections of learned soft blobs that render fine texture and clothing super efficiently. And diffusion models hallucinate plausible appearance where the input is simply missing.
- **Iapetus:** And the punchline is they're not interchangeable.
- **Erinome:** Complementary, not swappable. Parametric structure keeps the body coherent but suppresses unusual anatomy and clothing. Gaussians and diffusion give stunning realism but can drift or hallucinate under a new pose.
- **Iapetus:** So the strong systems layer them deliberately.
- **Erinome:** Exactly — structure constrains where learned appearance is allowed to get creative.

### [SLIDE 16] sl_15_reconstructing-sharp-avatars-from-motion-b
**DIALOGUE:**
- **Iapetus:** Picture filming a kid mid-cartwheel. Half your frames are a smear. Most pipelines just toss those.
- **Erinome:** And Muyao Niu, Yifan Zhan, Qingtian Zhu and co-authors say don't. Their paper, Motion-Aware Animatable Gaussian Avatars Deblurring, argues the blur is data, not garbage.
- **Iapetus:** How do you turn a smear back into a sharp person?
- **Erinome:** By building a physics-based blur model right into the reconstruction. They treat a blurred pixel as the known integral of a sharp scene that was moving during the exposure.
- **Iapetus:** So instead of filtering blur away, they model how it formed and invert it.
- **Erinome:** Exactly — that's the methodological shift. And from that degraded input, they recover a sharp, animatable 3D Gaussian avatar.
- **Iapetus:** Which fits the whole section's theme.
- **Erinome:** Right: reconstruct usable humans from the imperfect data we can actually gather, not the pristine data we wish we had.

### [SLIDE 17] sl_16_from-a-single-image-to-a-clothed-dynamical
**DIALOGUE:**
- **Iapetus:** Here's a wild ask: could you make a moving, clothed 3D avatar from one single photo?
- **Erinome:** That's the frontier. Deblurring assumed lots of camera views — this jumps to a single photograph. Joohyun Kwon, Geonhee Sim and Gyeongsik Moon present Dina Avatar.
- **Iapetus:** And no training on that specific person?
- **Erinome:** None — that's what zero-shot means. One image in, an animatable 3D human out, no per-subject training.
- **Iapetus:** But clothes are the tricky part, right? They don't just move with the skin.
- **Erinome:** Its clothing isn't glued on. A dynamic transformer predicts how garments deform as the avatar moves, so cloth behaves plausibly under new poses.
- **Iapetus:** Because painted-on, rigid clothing is the dead giveaway of a cheap avatar.
- **Erinome:** That's the tell. By learning motion-dependent cloth dynamics, it pushes single-image reconstruction toward believable animation — learned priors filling the huge ambiguity of one viewpoint.

### [SLIDE 18] sl_17_discrete-tokens-tame-depth-ambiguity-in-ha
**DIALOGUE:**
- **Iapetus:** Multiple-choice versus a blank fill-in. Multiple choice is way easier — you're picking from a fixed menu.
- **Erinome:** That's the whole idea of TokenHand, from Xinguo He, Yixin Shen and Rahul Chaudhari. And hands are the perfect place to try it, because hands are brutally hard.
- **Iapetus:** Hard why?
- **Erinome:** They self-occlude — fingers hide fingers. And from a single view, many different 3D hand poses project to the exact same 2D image. That's depth ambiguity.
- **Iapetus:** So how does the menu trick help?
- **Erinome:** Instead of regressing continuous 3D coordinates — exact numbers from ambiguous evidence — they classify over a discrete vocabulary of hand tokens. Pick the best option from a learned set.
- **Iapetus:** Easier to learn, more robust.
- **Erinome:** And more efficient. It complements the body and cloth pieces, because articulate, correct hands are exactly what decides whether a reconstructed human holds up under animation.

### [SLIDE 19] sl_18_behavior-lives-in-gaze-not-just-pose
**DIALOGUE:**
- **Iapetus:** Ever watched a soccer photo where the ball is edited out, and you still know where it is — just from where everyone's looking?
- **Erinome:** That's literally the benchmark. Balamurugan, Wu, Eyzaguirre, and Gerstenberg call it Spot The Ball, a test of visual social inference.
- **Iapetus:** Which means what, plainly?
- **Erinome:** The everyday human skill of inferring something you can't see — from subtle behavioral cues: other people's gaze, pose, orientation.
- **Iapetus:** And the answer, the ball, is deliberately invisible.
- **Erinome:** Right. You have to reason backward — treat the other people as informative agents, not just pixels to label. Where are they looking? How are they turned?
- **Iapetus:** So this really breaks from the pose-obsessed pipeline in the rest of the talk.
- **Erinome:** A skeleton tells you a body's configuration. Gaze and orientation tell you what it's attending to and about to do — and Spot The Ball treats recovering that as its own problem, one pose accuracy alone doesn't address.

### [SLIDE 20] sl_19_emotion-is-a-sparse-asynchronous-multimoda
**DIALOGUE:**
- **Iapetus:** Out of a whole video clip, how many moments actually carry emotion?
- **Erinome:** Almost none. Most frames and most words are affectively blank. That sparsity is obstacle number one that Xu, Pan, Wei and colleagues name in EmoThinker.
- **Iapetus:** This is emotion recognition from face plus voice?
- **Erinome:** Right — Multimodal Emotion Analysis, MEA. And obstacle two is that the cues are asynchronous. A facial flinch and the tremor in the voice rarely land on the same timestamp.
- **Iapetus:** So you can't just throw everything into one blender.
- **Erinome:** Exactly why they do structural token selection first — pick out the small set of visual and acoustic tokens that actually carry signal.
- **Iapetus:** And then?
- **Erinome:** A visual-acoustic chain-of-thought reasons over just those cues, step by step, instead of pooling one embedding. The lesson: emotion recognition is an evidence-selection problem, not whole-clip classification.

### [SLIDE 21] sl_20_generating-behavior-speech-face-and-body-t
**DIALOGUE:**
- **Iapetus:** This reminds me of old badly-dubbed movies — the voice and the lips just don't line up, and your brain screams that something's off, even before you can say why.
- **Erinome:** That uncanny mismatch is exactly what the Interactive Physical AI workshop is trying to prevent. It's the generation counterpart to all the recognition work.
- **Iapetus:** Generating what, together?
- **Erinome:** Speech, facial expression, and body motion — jointly — using parallel diffusion transformers. Diffusion refines noise into structured output; here it runs in parallel across every channel.
- **Iapetus:** Why parallel and why the fuss?
- **Erinome:** The goal is full-bandwidth, low-latency interaction — an agent whose voice, face, and body move together in real time.
- **Iapetus:** So this closes the loop with the recognition slides.
- **Erinome:** Perfectly. The gaze benchmark said read gaze and orientation together; the emotion work said align sparse cues. Generate those channels independently and the avatar reads as uncanny — because humans infer state from coordination, not any single channel.

### [SLIDE 22] sl_21_observed-cue-vs-inferred-state-a-safety-bo
**DIALOGUE:**
- **Iapetus:** Dangerous question: if a car thinks you look stressed, should it change how it drives?
- **Erinome:** That's precisely the tension in E3AD, from Tang, Liao, Nie and colleagues. They argue end-to-end autonomous driving — VLA systems mapping perception straight to driving decisions — ignore the passenger's emotional state, even though comfort and acceptance depend on it.
- **Iapetus:** Sounds reasonable. So where's the danger?
- **Erinome:** A facial expression doesn't uniquely determine an internal state. Treat an emotion label as ground truth in a safety-critical loop, and you can stereotype or misfire.
- **Iapetus:** So an observed cue is not the same as the state behind it.
- **Erinome:** That boundary is why CineBrain is a nice counterpoint. Gao, Liu, Yang, Feng, and Fu build a large audiovisual brain dataset for brain-conditioned video generation — decoding direct brain signals is a very different kind of evidence from reading a face.
- **Iapetus:** So what's the design rule?
- **Erinome:** Expose gaze, prosody, expression as observations, report calibrated uncertainty on any inferred emotion, and allow an 'insufficient evidence' output — never present a guessed inner state as fact.

### [SLIDE 23] sl_22_sign-language-a-litmus-test-for-human-cent
**DIALOGUE:**
- **Iapetus:** If human-centric AI were a decathlon, sign language would be the event that demands you win all ten.
- **Erinome:** Beautifully put — it needs everything at once: precise hand configuration, two-handed coordination, facial grammar, and long-range temporal structure.
- **Iapetus:** And someone's tackling it here?
- **Erinome:** Changzhou Han, Wanlun Ma and colleagues, with BoostSLT. SLT is Sign Language Translation — turning signed video into written text.
- **Iapetus:** What's the trick?
- **Erinome:** A diffusion-based semantic enhancer — a plug-and-play module that iteratively refines a noisy prediction — to repair the compounding errors autoregressive decoders rack up over long signed sequences.
- **Iapetus:** But solving translation isn't the same as serving the community.
- **Erinome:** That's the sharp point. The field is disproportionately built around translation, not Deaf communities' own priorities — linguistic status, access, cultural preservation. Benchmark choice quietly dictates what gets optimized. Inclusion is an objective from the start, not a fairness table stapled on at the end.

### [SLIDE 24] sl_23_non-rgb-sensing-reduces-exposure-but-is-no
**DIALOGUE:**
- **Iapetus:** Suppose I want privacy, so I ditch the normal camera entirely. Problem solved?
- **Erinome:** Tempting — and that's the route Meiqi Cao, Jiachao Zhang and colleagues explore in Seeing Motion Through Polarity for Event-based Action Recognition.
- **Iapetus:** What's an event camera even record?
- **Erinome:** Not ordinary frames. It reports per-pixel brightness changes with a polarity — a plus or minus for got-brighter or got-darker. Their method builds polarity-aware representations that recognize behavior even in challenging conditions.
- **Iapetus:** And since it never captures a clear face, it feels private.
- **Erinome:** Feels. Here's the catch — and this is our inference; the paper studies action recognition, not privacy: non-RGB does not mean anonymous. Your gait, limb proportions, movement trajectory — even your signing style — can survive in motion data.
- **Iapetus:** So you could still be re-identified.
- **Erinome:** Right — the map on screen is a qualitative sketch, not data, but a sensor swap isn't automatic anonymization. The durable answer is privacy by design: sensor, on-device processing, and retention policy chosen as part of the model spec.

### [SLIDE 25] sl_24_synthetic-data-and-identity-utility-versus
**DIALOGUE:**
- **Iapetus:** If real identity data is locked behind regulation and copyright, can we just make fake data instead?
- **Erinome:** That's the move Xuemei Jia, Jiawei Du and colleagues make in Reinforcement-Guided Synthetic Data Generation for Privacy-Sensitive Identity Recognition.
- **Iapetus:** What's the reinforcement part doing?
- **Erinome:** A reward signal steers the generator toward images actually useful for recognition — not merely realistic-looking. It fights the irony that the settings needing high-fidelity data are exactly where access is most restricted.
- **Iapetus:** And there's related identity work at the workshops?
- **Erinome:** Yes — the Generative AI for XR work shows fusing eye-movement features with periocular embeddings — the region around the eye — beats single-modality authentication on low-frame-rate XR devices. And AI-Generated Media and Security work shows synthetic twin data helping face systems finally tell identical twins apart.
- **Iapetus:** So the privacy win is real but conditional.
- **Erinome:** Right. It only holds if the generator doesn't memorize and leak real identities, and if it fairly covers demographics. So audit synthetic data for utility, membership-inference leakage, re-identification risk, and representational distortion — all at once.

### [SLIDE 26] sl_25_provenance-and-watermarking-as-inclusion-i
**DIALOGUE:**
- **Iapetus:** Think of the watermark on a banknote — the thing that lets anyone check it's genuine without ruining the bill.
- **Erinome:** That's the goal here. Human-centric generation now spits out photoreal avatars, synthetic faces, signed video — so we have to be able to verify what was generated, and by whom. That's provenance.
- **Iapetus:** And someone's building the watermark for it?
- **Erinome:** Shreyas Dixit, Ashhar Aziz and colleagues, with PECCAVI — a distortion-free watermark, meaning it embeds an identifying signal without visibly degrading the image.
- **Iapetus:** What's it defending against?
- **Erinome:** Visual paraphrasing attacks — an adversary passes an AI image through another model to rewrite the pixels and quietly erase a fragile watermark. PECCAVI is built to survive that.
- **Iapetus:** So provenance and privacy are really the same discipline.
- **Erinome:** Two faces of one coin. Just like non-RGB sensing and synthetic data need leakage audits, generative human-content pipelines need watermarking that survives real attacks — trust infrastructure built in from the start, not retrofitted after harm.

### [SLIDE 27] s-resources
**DIALOGUE:**
- **Iapetus:** So if I had to carry one thread out of the room?
- **Erinome:** Fluent output isn't understanding, motion carries structure, and physics is the constraint we can't skip. From Time Blindness all the way to watermarking, it's one story.
- **Iapetus:** And for anyone who wants to go deeper?
- **Erinome:** The most-cited works are on screen, and the full list is in the linked analysis report — go read the papers themselves.
- **Iapetus:** Thanks for thinking out loud with us.
- **Erinome:** See you in the next session.
