# Structured Presenter Script (NotebookLM two-host, engaging draft)

### [SLIDE 1] sl_01_trust-safety-security-provenance-and-adver
**DIALOGUE:**
- **Iapetus:** So here's the question I want to sit with before we dive in: what does it actually mean for a vision system to be trustworthy?
- **Erinome:** And the honest answer this whole talk gives is — it's not one thing. It's a cluster: trust, safety, security, provenance, and adversarial robustness. Three ideas hold it together. Deleting knowledge from a model turns out to be much harder than just blocking it. Attacks have escaped the single tampered image. And the smartest defenses are moving down into the geometry of a model's representations. And every claim we make is anchored to a named paper or talk from the CVPR 2026 corpus. We're building on a benchmark called SALMUBench, which studies exactly how sensitive associations survive attempts to erase them.
- **Iapetus:** Okay. Erasure, attacks, and geometry. I'm in.

### [SLIDE 2] s-events
**DIALOGUE:**
- **Iapetus:** Before the deep dive, give me the lay of the land. Who's on stage this year?
- **Erinome:** A few anchors. There's the 3rd Workshop on New Trends in AI-Generated Media and Security, which wrestles with generative models that can't keep a person's identity consistent. And a talk on proactive protection against synthetic voice cloning — defending your voice before someone clones it. Then Polo Chau's talk, Realistic Simulation as a Lens to Discover Computer Vision Vulnerabilities, and two on the interpretability side — Faithful Concept Traces for explaining decisions, and a provably optimal method for unlearning representations.
- **Iapetus:** And the papers everyone keeps citing?
- **Erinome:** SALMUBench for unlearning, Unlearning without Forgetting, pH-Strips, a fast training-free diagnostic baseline for unlearning, UNI-OOD for out-of-distribution detection, and AURA for shared human-machine navigation.
- **Iapetus:** That's the whole arc in one breath — attack, defend, prove, and hand off to a human.

### [SLIDE 3] sl_02_the-illusion-of-erasure-forgetting-is-not
**DIALOGUE:**
- **Iapetus:** Okay, machine unlearning. What is it, plainly?
- **Erinome:** You've got a deployed model, and you need it to forget something specific — a person, a private fact, an unsafe concept — without paying the enormous cost of retraining from scratch. Here's the catch, and it's the heart of SALMUBench from Selvas-Sala, Kang, and Gomez. In a model like CLIP — which learns by pulling matching images and captions together — the dangerous thing isn't a tidy category. It's an association: a learned relation between a face, an attribute, and a caption.
- **Iapetus:** So you can't just delete a box on a shelf.
- **Erinome:** Right, and their benchmark shows both ways it breaks. Either you don't forget enough — the association pops right back under a nearby prompt — or you forget too much and wreck neighboring, harmless concepts.
- **Iapetus:** Like scrubbing one name off a group photo and smearing everyone's faces.
- **Erinome:** That's it. Which is why Qian, Wu, Le, Phung, and Harandi built pH-Strips — a deliberately blunt, fast baseline. 'The model won't answer the old query' is a demo, not a certificate. Real compliance means resisting an adversary who rephrases the question.

### [SLIDE 4] sl_03_deleting-a-concept-without-breaking-everyt
**DIALOGUE:**
- **Iapetus:** So if forgetting has to be surgical, what's the actual surgery problem?
- **Erinome:** Not cutting the wrong thing. Take Wu, Su, Yang, Niu, You, and Luo's Unlearning without Forgetting. They target open-vocabulary detectors — models that recognize categories you describe in free text, not from a fixed list. But those models soaked up tightly coupled image-and-text knowledge from the whole web, and that creates what they call geometric entanglement interference. The direction you'd edit to remove one concept overlaps with directions you need for dozens of others. Garg, Saratchandran, and Lucey hit the same wall in SineProject — they show unlearning methods disrupt the very image-text alignment that makes a multimodal model useful in the first place.
- **Iapetus:** And is there a paper on why the standard approach causes this?
- **Erinome:** Wang, Dai, Huang, Xu, and Xiong's VL-Eraser. They point out most methods work by slowly degrading performance on the bad data, which risks over-forgetting, and propose vacuum distillation to disentangle and delete the unwanted knowledge instead. Together, these reframe deletion as constrained representation engineering: remove the target while protecting the geometry around it.

### [SLIDE 5] sl_04_fix-it-at-the-representation-not-the-respo
**DIALOGUE:**
- **Iapetus:** So if suppressing the answer isn't enough — where should the fix actually live?
- **Erinome:** That's the question a CVPR talk on a provably optimal method for unlearning representations takes head-on. Their claim: you can unlearn optimally, without full retraining, by working at the representation level: the model's internal features, not its final output. They lean on something called neural collapse — a phenomenon where a trained network's features for each class squeeze into tight, well-separated clusters. Or you project features into a subspace that just excludes the forgotten concept entirely. Think of a filing cabinet. Blocking the response is putting a sticky note on one drawer saying 'don't open.' Fixing the representation is removing the folder so there's nothing to open.
- **Iapetus:** So the aim is to leave less of a route to re-query or invert?
- **Erinome:** Within the paper's neural-collapse setting and evaluated tasks, yes. It's not a blanket guarantee. And it ties straight to SineProject working on the alignment geometry to keep the edit stable. The through-line of this whole section: trustworthy vision keeps breaking because we intervene at the wrong layer when the knowledge, and the attack surface, live in the representation.

### [SLIDE 6] sl_05_why-trustworthy-vision-keeps-breaking-the
**DIALOGUE:**
- **Iapetus:** Zoom out for me. Are these unlearning papers really separate findings?
- **Erinome:** That's the striking part — they're one finding from several angles. SALMUBench says test associations, not isolated classes. Unlearning without Forgetting exposes geometric entanglement in detectors. And VL-Eraser questions gradual-degradation forgetting.
- **Iapetus:** And the one finding is?
- **Erinome:** An intervention that looks successful under the very test used to build it fails the moment the adversary shifts — a nearby prompt, a different modality, or a latent recovery path.
- **Iapetus:** So the evaluation and the defense were graded on the same easy exam.
- **Erinome:** Exactly the trap. The remedy is to treat deletion and defense as security properties, and push the fix down into the representation, which is where the neural-collapse work puts it.
- **Iapetus:** And how do you grade it honestly?
- **Erinome:** Adaptive evaluation. Measure five things separately: ordinary accessibility, adversarial recoverability, downstream relearning, retained utility, and collateral damage. One averaged forgetting score hides exactly the failure modes an attacker will hunt for.

### [SLIDE 7] sl_06_the-image-was-never-the-whole-attack-surfa
**DIALOGUE:**
- **Iapetus:** Quick aside — for years the classic picture of an AI attack was one photo: a panda image with a sprinkle of invisible noise, and suddenly the model swears it's a gibbon.
- **Erinome:** And that mental model is exactly what breaks once you move to video. Dong Wang, Xiangyu He, Xinqi Lyu, and Bin Xiao show it in Breaking Multimodal LLM Safety via Video-Driven Prompting.
- **Iapetus:** Wait — what does video give an attacker that a still image doesn't?
- **Erinome:** Time. How content is staged, fragmented, and repeated across frames. Attackers ride those temporal dynamics right past text-based guardrails that a single image or prompt would trip.
- **Iapetus:** So each frame is fine, but the story they tell isn't.
- **Erinome:** Precisely the danger. A safety filter can pass every individual frame while the sequence assembles something harmful. Jiaming He, Guanyu Hou, and colleagues, in TEAR — Temporal Aware Automated Red Teaming for Text-to-Video Models. They show textually safe prompts compose into harmful videos, and catching them needs a red-teaming framework that reasons about temporal composition, not one that moderates frames one at a time.

### [SLIDE 8] sl_07_attacks-moved-into-light-geometry-and-view
**DIALOGUE:**
- **Iapetus:** So once a system acts in the real world, does the attacker even need to touch the pixels?
- **Erinome:** No. Chenyang Li, Wenbing Tang, Yihao Huang, and colleagues, in Shedding Light on VLN Robustness, attack Vision-and-Language Navigation agents — robots that follow spoken directions through a building — just by changing the indoor lighting. Illumination is a natural environmental variable, so the scene still looks totally plausible, while the robot's perception gets nudged off course again and again along its route.
- **Iapetus:** And in 3D things get worse?
- **Erinome:** Because inspection depends on where you look from. Polo Chau's Realistic Simulation as a Lens to Discover Computer Vision Vulnerabilities shows that 3D Gaussian Splatting models — a photorealistic way of rendering scenes — can carry adversarial camouflage that only appears from certain angles.
- **Iapetus:** So checking a handful of camera positions certifies nothing.
- **Erinome:** Nothing. And Linkun Fan, Jiahao Zhang, and colleagues push the same stealth into raw geometry with ADT3, attacking 3D point-cloud classifiers using a flexible isotropic resampling that hides the attack while keeping — or even improving — data quality.

### [SLIDE 9] sl_08_backdoors-move-the-attack-upstream-into-th
**DIALOGUE:**
- **Iapetus:** We've gone from pixels to light to viewpoint. Can it go even further upstream?
- **Erinome:** All the way to the model and its data pipeline. Mohaiminul Al Nahian, Abeer Matar Almalky, Sabbir Ahmed, and colleagues, in Unleashing Stealthy Backdoor Pandemic by Infecting a Single Diffusion Model, show one open-source diffusion model — the kind people reuse to generate synthetic training data — can be a passive backdoor vector.
- **Iapetus:** Passive meaning... the victim never even sees a malicious input?
- **Erinome:** Right. They just reuse a popular generator to make training images, and classifiers trained on those images can quietly inherit the backdoor. Retrieval systems are just as exposed. Xinqi Lyu, Yihao Liu, Dong Wang, and Bin Xiao present DROP in Red-teaming Retrieval-Augmented Diffusion Models via Poisoning Knowledge Bases. It's a backdoor on retrieval-augmented diffusion — where a model fetches reference material from an external knowledge base before generating. They poison just zero point one two percent of it for a high success rate. And because the malice is in the model or data, not the prompt, input filtering can't touch it — only supply-chain controls, model-difference analysis, and trigger discovery can.

### [SLIDE 10] sl_09_one-expanded-threat-model-five-channels-de
**DIALOGUE:**
- **Iapetus:** Okay, pull all these attacks together for me. Is there one lesson?
- **Erinome:** One, and it's blunt: no single defensive checkpoint sees every attack. The video jailbreaks live in time. The VLN lighting attack lives in the physical world. The Gaussian Splatting camouflage work lives in viewpoint. And the diffusion backdoor lives upstream in the supply chain itself. Four channels, all around one defended system.
- **Iapetus:** It's like guarding a house by only watching the front door while people come through the windows, the roof, and the mail.
- **Erinome:** Exactly why a filter validated against perturbed still images gives false comfort. It was never tested against a backdoored upstream model, a view-specific 3D trigger, or an instruction spread across frames.
- **Iapetus:** So what does real coverage look like?
- **Erinome:** Layered, per-channel assurance: temporal-aware red teaming for video, physical-variable robustness for embodied agents, canonical-plus-adversarial view inspection for 3D, and provenance controls for the supply chain — each tested against an adaptive attacker, not a fixed template.

### [SLIDE 11] sl_10_steering-safety-in-the-null-space-of-capab
**DIALOGUE:**
- **Iapetus:** Let's flip to defense. First, what's a jailbreak in a vision-language model?
- **Erinome:** A vision-language model reads an image and text and produces language. Jailbreaking it means feeding a crafted image that tricks it into producing harmful content it should refuse.
- **Iapetus:** And the usual fix is a filter after the model speaks?
- **Erinome:** That's what Zhu, Wang, Fang, Zhang, and colleagues argue against in Principled Steering via Null-space Projection. Instead they intervene inside the representation — they compute a 'null space,' the set of directions you can push without disturbing the model's useful features, and they steer toward safety only within those directions. Think of turning a dial that changes the mood of a song without touching the melody. Blunt steering wrecks the model — it starts refusing harmless requests. Separating safety from capability lets you correct behavior with almost no collateral loss. Lu, Zeng, Li, Zhuang, and colleagues extend it to agents in Argus, defending against indirect prompt injection — hostile instructions hidden in content an agent reads while planning. But the catch: the guarantee's only as good as the estimated subspace. If an adaptive attacker optimizes against the projection itself, the safe zone may not hold.

### [SLIDE 12] sl_11_micro-regional-shields-hardening-the-pixel
**DIALOGUE:**
- **Iapetus:** Adversarial training — remind me what that is before we go further.
- **Erinome:** You show a model attack examples during training so it learns to resist them. Powerful, but expensive, and you can't possibly cover every input. Duan, Zhang, and Man, in SafeLogo, do adversarial training on just a tiny region you control — a logo placed in the image. That micro-region actively fights jailbreak prompts wherever it shows up.
- **Iapetus:** Wait — a logo as a defense? Like a security badge baked into the picture?
- **Erinome:** You can't control an arbitrary uploaded image, but you often do control your own branding. So you turn that recurring visual element from decoration into a defensive component.
- **Iapetus:** But surely an attacker just crops the logo out?
- **Erinome:** That's the second recurring lesson of the whole section: a structural defense is bound to the conditions it assumes. Crop it, cover it, replace it, and the shield's gone — and it does nothing for images that never had one. It's targeted assurance, strong within the controlled surface, not a universal guarantee.

### [SLIDE 13] sl_12_the-geometry-of-robustness-curvature-meets
**DIALOGUE:**
- **Iapetus:** When you fine-tune a pretrained model for a new task, you gain accuracy. What's the hidden cost?
- **Erinome:** You quietly lose two things. Out-of-distribution generalization — behaving sensibly on inputs unlike your training data — and adversarial robustness, resisting crafted perturbations.
- **Iapetus:** So it's a three-way tug of war.
- **Erinome:** Exactly how Chopra, Halbe, Huang, Maneechotesuwan, and Kira frame it in The Geometry of Robustness. And they attack it geometrically, optimizing two structural things at once. First, the curvature of the loss landscape — how sharply the error surface bends. Flatter valleys tend to generalize and resist perturbation more gracefully. Second, feature-manifold alignment: keeping the internal representation geometry coherent instead of fracturing.
- **Iapetus:** So a robust model is like a wide, flat valley — nudge the ball and it doesn't roll off a cliff.
- **Erinome:** That's the picture. It's the same structural philosophy as null-space steering, just applied at training time. The honest caveat: the evidence describes the mechanism but not the per-component ablations, so we can't yet say how much curvature versus alignment does the work, or whether it holds against unseen attack families.

### [SLIDE 14] sl_13_test-time-defense-and-the-myth-of-purifica
**DIALOGUE:**
- **Iapetus:** Test-time defense — that's defending at the moment of use, no retraining?
- **Erinome:** Right, and that's the appeal. Mirza, D'Orazio, Melamed, and Masi, in A Provable Energy-Guided Test-Time Defense, use an energy function — a learned score that's low for natural inputs and high for anomalous ones — to pull a suspicious input back toward the benign region before the big model even sees it. Adversarial examples sit in weird, improbable, high-energy pockets. Descending the energy landscape at test time rolls them back downhill to safety — like water finding the valley floor.
- **Iapetus:** But you said transformations cut both ways.
- **Erinome:** They do. Cao, Wang, Lyu, and Xiao's PureProof crafts targeted attacks — black-box, needing only query access, not model internals — that survive even after diffusion-based purification, the standard move of running a noisy input through a generative model to scrub the attack out.
- **Iapetus:** So cleaning the image doesn't automatically clean the attack.
- **Erinome:** That myth is punctured. The section's lesson: any inference-time or purification defense has to be tested against attackers who optimize through the defense itself — otherwise the guarantee only covers the polite, non-adaptive threat.

### [SLIDE 15] sl_14_certification-and-transferability-the-oute
**DIALOGUE:**
- **Iapetus:** Here's what nags me: can you ever prove a system is safe, or only fail to break it?
- **Erinome:** That's the exact fault line. Empirical testing only fails to find an attack — never proves absence. So Durand, Kouvaros, Gariel, and Lomuscio, in Lipschitz Optimization for Formal Verification of Homographies, compute mathematical guarantees using Lipschitz bounds — limits on how fast the output can change as the input changes. They demonstrate it on a safety-critical runway classifier with an open-source pipeline, proving no counterexample exists within a specified input set.
- **Iapetus:** So the power is real. What's the price?
- **Erinome:** Scope. The guarantee holds only for that exact model, perturbation family, and property — nothing beyond. And at the opposite end sits the reason we need it: Li, Yin, Lin, and Lin's Transform to Transfer boosts transferability — attacks crafted on one model that succeed on another the attacker never touched. So the thesis: defend structurally in representation geometry, but say honestly what each guarantee covers — certified where you can bound it, adversarial testing for realistic transforms, monitoring for the rest.

### [SLIDE 16] sl_15_why-one-watermark-is-never-enough
**DIALOGUE:**
- **Iapetus:** New chapter: provenance. What does that word even mean here?
- **Erinome:** Proving where a piece of media came from — was it AI-generated, and by which model. The naive fix is an invisible watermark: a hidden signal baked into the pixels that a verifier can read back later.
- **Iapetus:** Sounds tidy. Why wouldn't that just work?
- **Erinome:** Because it's fragile. RAVEN, a work on erasing invisible watermarks through novel view synthesis, re-renders the image from a slightly different simulated viewpoint. The meaning survives — the embedded mark doesn't. And the same brittleness shows against paraphrasing. Dixit, Aziz, Bajpai, and colleagues, in their PECCAVI work, are driven by AI paraphrase attacks — regenerating an image that looks identical but is pixel-wise rewritten, which strips the mark out.
- **Iapetus:** And their answer?
- **Erinome:** PECCAVI, a distortion-free technique built to resist exactly those paraphrase attacks. The lesson isn't that watermarking is useless — it's that any single mark is one transformation away from removal. Provenance has to be redundant by design.

### [SLIDE 17] sl_16_attribution-naming-the-generator-without-t
**DIALOGUE:**
- **Iapetus:** How's attribution different from a watermark?
- **Erinome:** A watermark is a mark you planted in advance. Attribution asks whether the artifact itself already carries evidence of its generator, even when nobody planted anything.
- **Iapetus:** Like recognizing a painter by their brushstrokes, not their signature.
- **Erinome:** Perfect. Chao Wang, Zijin Yang, Yaofei Wang, and colleagues do this for video with SWIFT — sliding-window reconstruction, few-shot and training-free. It does need access to each candidate generator's autoencoder, though, because it reconstructs the clip through it.
- **Iapetus:** Why the sliding window?
- **Erinome:** Because different segments of a video hold generator-specific traces at different strengths. Treat a long clip as one flat sample and you throw evidence away. And training-free matters because new generators appear faster than anyone can build big labeled datasets.
- **Iapetus:** And you can go a level up — name the model itself?
- **Erinome:** That's CSF from Junhoo Lee, Mijin Koo, and Nojun Kwak. It fingerprints text-to-image systems from black-box compositional semantics — probing how a model uniquely composes concepts, through queries alone, no weights. Instead of 'is this one output fake,' it asks 'does this model have a behaviorally unique signature' — and it works when the parameters are hidden behind an API.

### [SLIDE 18] sl_17_ownership-signals-embedding-evidence-befor
**DIALOGUE:**
- **Iapetus:** So far we've reacted after the fact. Can we plant evidence before abuse?
- **Erinome:** That's the proactive turn. Edwin Vargas, Jhon Lopez, Henry Arguello, and Ashok Veeraraghavan present NOWA, a null-space optical watermark embedded at capture time — right in the camera. A null space is the set of directions you can perturb without disturbing the sensor's or model's main behavior — a hiding place that survives downstream edits. And because generative editing destroys traditional fragile marks, NOWA not only fingerprints the source, it localizes where the image was tampered with.
- **Iapetus:** Like invisible ink that also tells you which paragraph got forged.
- **Erinome:** Nicely put. And Chengwei Xia, Fan Ma, Ruijie Quan, and colleagues take the idea into multimodal language models with Echoes of Ownership — adversarial-guided dual injection that optimizes special trigger images.
- **Iapetus:** So a fine-tuned copy of the owner's model answers those images with ownership text, and unrelated models don't?
- **Erinome:** Right. But — and this is the drumbeat of the section — these are still targets for adaptive fine-tuning and re-rendering. Which is why they belong inside a redundant stack, never standing alone.

### [SLIDE 19] sl_18_provenance-as-a-redundant-stack-not-a-sing
**DIALOGUE:**
- **Iapetus:** Put the provenance pieces together — is this a solved layer yet?
- **Erinome:** Not remotely. It's an arms race. Attribution like SWIFT and CSF gives you a source signal with no planted mark; the proactive marks we just saw embed evidence ahead of abuse.
- **Iapetus:** But we just saw those can be stripped.
- **Erinome:** Right — RAVEN shows novel-view synthesis can erase invisible watermarks while keeping the meaning intact, and PECCAVI exists because visual paraphrasing threatens marks too. So the answer is redundancy.
- **Iapetus:** Redundancy how — belt and suspenders?
- **Erinome:** Because the layers rely on partly independent signals, stacking them makes it less likely that one removal attack defeats them all at once. That reframes the goal from 'find the perfect watermark' to 'compose partially independent signals.'
- **Iapetus:** And you test each one against its own removal attack.
- **Erinome:** Test embedded marks against novel-view synthesis and paraphrasing, test attribution against compression and generator ensembles — and never let one question, 'is the watermark present,' stand in for a full provenance verdict. Nothing in the evidence justifies trusting a single mechanism.

### [SLIDE 20] sl_19_ood-detection-at-two-scales-whole-images-a
**DIALOGUE:**
- **Iapetus:** New idea — out-of-distribution detection. What's the plain version?
- **Erinome:** Recognizing inputs that fall outside what a model was trained to know — the prerequisite for a system to say 'I don't know' instead of confidently guessing.
- **Iapetus:** And the twist in UNI-OOD?
- **Erinome:** Li, Motamedi, Kwon, Park, and Kim point out novelty comes at two scales. An image can be globally strange, or it can be a perfectly ordinary scene that just happens to contain one anomalous object. A normal street photo — but there's a tiger sitting on the sidewalk. Whole image looks fine; one object is wildly off. A detector tuned for global weirdness sails right past it.
- **Iapetus:** So you need both eyes open at once.
- **Erinome:** That's the fix. UNI-OOD is a single vision-language model using cross-context attentive modeling, letting regional evidence about individual objects and whole-image context inform each other, rather than running two separate detectors. Our suggestion for deployment, not part of the paper: score both 'is this whole input off-distribution' and 'is there an anomalous object hiding inside a normal frame' before the model acts.

### [SLIDE 21] sl_20_the-hidden-calibration-traps-in-vision-lan
**DIALOGUE:**
- **Iapetus:** This reminds me of that famous psychology experiment — people counting basketball passes so intently they miss a person in a gorilla suit walking right through the middle.
- **Erinome:** That's the perfect setup, because OOD detection has its own version of that blindness. When a vision-language model does OOD, it compares an image to text prompts — and the negative prompts you pick silently define what 'unknown' even means. Xu, Xu, Wang, Hua, Li, and Yang show in Mind the Way You Select Negative Texts that careless negatives produce inconsistent distances in the embedding space, so the score reflects prompt engineering, not real novelty. Their fix treats the negative set as part of the detector's statistical spec.
- **Iapetus:** And the gorilla part?
- **Erinome:** Anthony, Liang, Warr, and Kamnitsas describe an 'invisible gorilla effect': OOD performance paradoxically improves when anomalies look similar to what the model's watching, meaning perceptually different anomalies can slip through undetected.
- **Iapetus:** So semantically weird and detectably weird aren't the same thing.
- **Erinome:** Exactly, and that's the deployment warning: benchmarks need adversarially chosen samples that probe those blind spots, not just easy near-versus-far cases.

### [SLIDE 22] sl_21_grounded-forensics-reasoning-must-be-tied
**DIALOGUE:**
- **Iapetus:** If a deepfake detector explains itself in fluent English, should I trust the explanation?
- **Erinome:** That's exactly the question Kuckreja, Gupta, Khan, and Dhall raise in Pixels Don't Lie (But Your Detector Might). Their warning: the reasoning is often ungrounded — the words don't correspond to any real artifact in the image.
- **Iapetus:** So a confident-sounding story can dress up a wrong verdict.
- **Erinome:** And worse, standard evaluations only score classification accuracy — they never check whether the explanation is faithful to the evidence at all. They bootstrap an MLLM-as-a-Judge — a multimodal large language model that checks whether the detector's stated reasoning is actually anchored in visible pixels. Explanation becomes a property to validate, not a story to accept.
- **Iapetus:** And this connects back to the OOD slides.
- **Erinome:** It closes the loop, and this part is our proposed policy, not the paper's: when the reasoning is ungrounded or an input scores out-of-distribution, the right move isn't to guess — it's to abstain, escalate to a human, or withhold the verdict rather than emit an unearned decision.

### [SLIDE 23] sl_22_faithful-explanations-from-plausible-stori
**DIALOGUE:**
- **Iapetus:** So how do we get explanations we can actually believe?
- **Erinome:** The Faithful Concept Traces talk confronts the problem head-on: a model can produce an explanation that sounds convincing while having nothing to do with why it actually decided.
- **Iapetus:** Like a student who gives a beautiful answer for completely wrong reasons.
- **Erinome:** The method uses sparse autoencoders — a technique that forces the model's internal activity into a small set of human-readable 'concepts' — and decomposes a decision into interpretable, faithful traces rather than a story invented after the fact.
- **Iapetus:** But how do you know a trace is honest and not just plausible?
- **Erinome:** The paper builds the traces into the model itself and scores how consistent the concepts are. A check we'd add on top is faithfulness under intervention. If a trace claims a feature caused the decision, then perturbing that feature should change the decision — and irrelevant features shouldn't. It reframes explanation as a property validated against behavior, not a narrative accepted at face value — the exact discipline the forensics slide demanded of visible evidence.

### [SLIDE 24] sl_23_shared-autonomy-keeping-a-capable-human-in
**DIALOGUE:**
- **Iapetus:** Last big piece — where does the human fit in all this?
- **Erinome:** That's AURA, from Yukai Ma, Honglin He, Selina Song, Wayne Wu, and Bolei Zhou. They tackle long-horizon navigation through complex cities, where making a human steer continuously breeds fatigue, inefficiency, and safety problems.
- **Iapetus:** So neither pure autopilot nor pure human?
- **Erinome:** Right — shared autonomy. The human gives high-level instructions, the AI handles low-level control, and a takeover check hands control back to the human when it flags collision risk or a trajectory that diverges from the instruction.
- **Iapetus:** Picture the everyday version — like a car that mostly drives itself but taps your shoulder at the tricky intersection.
- **Erinome:** Exactly, and the tap is the hard part. The real research question isn't just whether average navigation improves — it's whether those checks fire in time for you to react, and whether you avoid automation bias, our tendency to over-trust confident machines. This is where mechanistic trust meets human oversight: a faithful signal of what the model is doing is what would make the handoff safer.

### [SLIDE 25] sl_24_trust-is-a-system-property-not-a-single-mo
**DIALOGUE:**
- **Iapetus:** So after all this — can we ever put a single number on 'trustworthy'?
- **Erinome:** That's the closing argument, and the answer is no. Bring the last two ideas together: Faithful Concept Traces give model-inherent concept explanations, which our proposed intervention test would validate, and AURA's shared autonomy gives a way to hand control back to a human when a takeover check flags risk.
- **Iapetus:** And each work only covers one half.
- **Erinome:** Right — so this part is our proposal: a faithful, mechanistic account of what the model is doing could also inform when the machine should step back.
- **Iapetus:** So why can't a benchmark score capture it?
- **Erinome:** Because every component we've seen fails in isolation. Suppressed knowledge can be recovered. Static filters miss temporal and agentic attacks. Watermarks get stripped. Plausible explanations turn out unfaithful.
- **Iapetus:** So trust isn't a property of any one part.
- **Erinome:** It's a property of the whole system — grounded explanations plus shared human-machine control — and it has to be engineered and validated as one.

### [SLIDE 26] s-resources
**DIALOGUE:**
- **Iapetus:** That was a lot of ground — attacks in time, in light, in the supply chain, and defenses down in the geometry.
- **Erinome:** And the good news is you don't have to hold it all in your head. The most-cited works are up on screen.
- **Iapetus:** So if one thread grabbed you — say the watermark-stripping work, or the shared-autonomy stuff — start there.
- **Erinome:** And the full list of papers and talks is in the linked analysis report.
- **Iapetus:** Thanks for thinking out loud with us.
- **Erinome:** Go build something trustworthy — and test it against the adversary, not the easy exam.
