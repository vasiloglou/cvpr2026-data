# Structured Presenter Script (NotebookLM two-host, engaging draft)

### [SLIDE 1] sl_01_data-ecosystems-generalization-and-learnin
**DIALOGUE:**
- **Iapetus:** Here's the question I want us to sit with today: if you had one dial to turn to make a vision model smarter, would you reach for 'more data'?
- **Erinome:** Most people would. And that instinct is exactly what this year's corpus is pushing back on. The frame is 'Data Ecosystems, Generalization, and Learning Beyond Scale.'
- **Iapetus:** Beyond scale. So more isn't the whole story anymore.
- **Erinome:** Right. Three ideas anchor it. First, data is a control loop, not a fixed pile you collect once. Second, a sample can look totally realistic and still be useless as training data. And third, adapting a model after you've deployed it needs guardrails and geometry — not blind updates.
- **Iapetus:** And I'm guessing none of that is hand-waving.
- **Erinome:** Every claim traces to a named paper, talk, or person. That's the deal — intuition first, receipts always.

### [SLIDE 2] s-events
**DIALOGUE:**
- **Iapetus:** Okay, before we dive — give me the lay of the land. Who's on stage?
- **Erinome:** A few talks set the tone. Jia Deng's keynote, 'Training AI Without Collecting Data,' argues we should treat data almost like code. And two talks — 'Secrets in the Embeddings' and the cheekily named 'All Your Embedding Are Belong to Us' — are both about what unlabeled data can quietly tell you.
- **Iapetus:** Love that title. What else?
- **Erinome:** One talk asks a pointed one: 'Are Remote Sensing Foundation Models Ready for Science?' Spoiler — the answer bites.
- **Iapetus:** And the papers everyone keeps citing?
- **Erinome:** Names to hold onto: AcTTA on test-time adaptation, a federated learning paper using orthogonal transformations, Beyond Objects on synthetic data, ChimeraLoRA, and a point-cloud Bayesian adaptation method. That's our map.

### [SLIDE 3] sl_02_scale-is-not-the-only-knob-data-as-a-contr
**DIALOGUE:**
- **Iapetus:** So for years the recipe was basically: more data, bigger model, better results. What changed?
- **Erinome:** Jia Deng's talk reframes it. Think of data not as a photo album you scrape from the web, but as code you can write, optimize, and verify. He wants a genuine 'science of data' — figuring out which ingredients actually make models generalize.
- **Iapetus:** Why does 'writing' the data matter?
- **Erinome:** Because a procedural source — like a simulator — exposes causal knobs. You control the scene geometry, the materials, the camera angle. A scraped dataset hides all that. So you can deliberately break a shortcut instead of praying the web happens to contain the right counterexample.
- **Iapetus:** That sounds almost too good. Where's the catch?
- **Erinome:** Here it is: programmability only helps if your generator actually spans the real distribution's important factors. Otherwise you're just manufacturing a tidier, more systematic bias.
- **Iapetus:** So 'beyond scale' doesn't mean size stopped mattering.
- **Erinome:** It means the return on scale now depends on how the data is built — the thread we follow through curation, adaptation, and institutions.

### [SLIDE 4] sl_03_selection-and-label-verification-become-pa
**DIALOGUE:**
- **Iapetus:** If data's the control surface, what's the first lever we actually pull?
- **Erinome:** Selection. The talk 'Secrets in the Embeddings' develops core-set selection — picking a small, representative slice of a huge unlabeled pool so you keep good coverage but pay for far fewer labels.
- **Iapetus:** How do you pick 'representative' without knowing the labels yet?
- **Erinome:** You use the geometry of the embedding space — where images land in the model's internal map. Instead of labeling random photos, you choose the ones that best span that space. Acquisition goes from a guess to a principled decision.
- **Iapetus:** Okay, and the second lever?
- **Erinome:** Trusting machine-made labels. The talk 'All Your Embedding Are Belong to Us' presents a benchmark and a method, TTN/TTND, that evaluates and prunes auto-labels — labels a model produced, not a human — before they reach training. It improved object detection.
- **Iapetus:** So unchecked pseudo-labels are the danger.
- **Erinome:** Once a vision-language model writes your supervision, label validation has to become part of the training system — or errors quietly bake in everywhere.

### [SLIDE 5] sl_04_the-rl-vs-sft-gap-is-partly-a-data-filteri
**DIALOGUE:**
- **Iapetus:** Quick aside — every teacher knows this one: the worksheet that's all easy problems bores the strong kids, and the one that's all impossibly hard just crushes everyone. The learning happens in the middle band.
- **Erinome:** That instinct turns out to explain a genuine research puzzle. People assumed reinforcement learning generalizes better than plain supervised fine-tuning because the optimizer is smarter.
- **Iapetus:** Wait — supervised fine-tuning, reinforcement learning, translate those for me.
- **Erinome:** Supervised fine-tuning, SFT, means the model imitates answer demonstrations. Reinforcement learning, RL, means you reward it for getting outcomes right. And the paper 'Why Does RL Generalize Better Than SFT?' by Aojun Lu and colleagues says much of the advantage isn't the optimizer.
- **Iapetus:** Then what is it?
- **Erinome:** An implicit data filter. RL naturally leans on medium-difficulty examples — your worksheet's middle band — where the signal is richest. And they show a data-centric SFT recipe that curates for difficulty can reproduce much of the gain.
- **Iapetus:** So a win we credited to the algorithm was largely about which data got the gradients.
- **Erinome:** One caveat — difficulty is model-relative and drifts during training, so a fixed curriculum won't perfectly match an adaptive process.

### [SLIDE 6] sl_05_deciding-what-to-learn-from-filtering-the
**DIALOGUE:**
- **Iapetus:** So this 'what to learn from' idea keeps coming up. Where next?
- **Erinome:** Active learning — where a model repeatedly asks, 'which unlabeled examples are worth a human's time?' 'Cleaning the Pool,' by Denis Huseljic and colleagues, notices something annoying: any single strategy for choosing is inconsistent. Works great here, flops there.
- **Iapetus:** Like a fishing spot that's amazing one week and dead the next.
- **Erinome:** That's it. Their method, Refine, is an ensemble that progressively filters uninformative examples out of the pool. Instead of betting everything on one heuristic, it converges on a cleaner set of candidates.
- **Iapetus:** And selection has to survive the real world too, right? Not every system lets you peek inside.
- **Erinome:** Exactly — that's 'Portable Active Learning.' PAL picks informative samples using only a model's normal inference outputs. It's black-box: no access to internals required.
- **Iapetus:** So string it together: generation, core-sets, difficulty, pool filtering...
- **Erinome:** ...all of it is engineering generalization by controlling data composition. That's why scale alone stopped explaining progress.

### [SLIDE 7] sl_06_sample-realism-is-not-distributional-reali
**DIALOGUE:**
- **Iapetus:** Okay, new section. Give me the one distinction that matters here.
- **Erinome:** Sample realism versus distributional realism. A diffusion model — a generator that turns noise into images — can render a bird so crisp you'd swear it's a photo. But a classifier trained on those images can gain far less than you'd expect on real photos.
- **Iapetus:** Wait, why? If each image looks perfect, what's missing?
- **Erinome:** The range. Fine-tune the generator on a handful of real examples and it overfits — it nails each picture but misses the spread.
- **Iapetus:** So gorgeous individually, narrow collectively.
- **Erinome:** Right. William Yang, Xindi Wu, Olga Russakovsky and colleagues tackle that in Beyond Objects: describe each real image by background and pose, condition on those during fine-tuning, then marginalize them out when generating. And ChimeraLoRA names a second tension — an adapter trained on one image keeps fine detail but little diversity, a class-wide one is diverse but loses detail — so it combines both.
- **Iapetus:** So what's the test?
- **Erinome:** Downstream classification accuracy on real data. Judge synthetic data by that, not by how pretty the pictures are.

### [SLIDE 8] sl_07_task-aware-synthesis-condition-on-context
**DIALOGUE:**
- **Iapetus:** So if pretty-but-narrow is the trap, how do you generate data that's actually broad?
- **Erinome:** Beyond Objects fixes it by dropping object-only prompting. Instead of rendering the same textbook version of a class over and over, it conditions on context — the background, the environment, the scene around the object.
- **Iapetus:** Why does the background matter for telling two similar birds apart?
- **Erinome:** Because in fine-grained recognition — separating near-identical categories — those surrounding cues can be genuine signal or a spurious crutch. Deliberately varying context enlarges the real, useful support of your training set instead of piling up near-duplicates.
- **Iapetus:** And there's a companion tackling scarcity, right?
- **Erinome:** ChimeraLoRA, from Hoyoung Kim, Minwoo Jang and colleagues. A LoRA — low-rank adapter — is a tiny efficient patch on a generator. One patch is too narrow, like a cookie cutter that only makes one shape, so they combine a class-shared adapter with per-image adapters.
- **Iapetus:** So the takeaway on synthetic data...?
- **Erinome:** It's a targeted intervention against redundancy and mode collapse — not a cheap bulk stand-in for real corpora.

### [SLIDE 9] sl_08_distillation-done-right-keep-the-rare-mode
**DIALOGUE:**
- **Iapetus:** Here's a provocative one: if you had to shrink a million-image dataset down to a hundred, what would you throw away?
- **Erinome:** That's exactly distillation — compressing a huge dataset into a tiny representative one you can train on cheaply. And the tempting answer, 'keep the average of each class,' is the trap.
- **Iapetus:** Why a trap? Averages sound safe.
- **Erinome:** Because if you distill toward a single centroid, you keep the common cases and silently delete the rare modes — the weird corners that decide tail behavior. Same distributional trap we've been chasing.
- **Iapetus:** So who keeps the corners?
- **Erinome:** Ayush Roy, Rudrasis Chakraborty, Vishnu Suresh Lokhande and colleagues, in ManifoldGD. It's training-free, diffusion-based, and it uses hierarchical divisive clustering — repeatedly splitting the data along the manifold — so rare modes survive better than flat centroid picking.
- **Iapetus:** And there was a grid-packing angle too?
- **Erinome:** The Grid Distillation work packs a dataset into structured grids and holds downstream performance despite far less data. Shared lesson: a good distilled set is judged by how faithfully it preserves the distribution's shape — including the low-density corners — not by how small or how clean it looks.

### [SLIDE 10] sl_09_curation-and-feedback-when-imagined-or-cor
**DIALOGUE:**
- **Iapetus:** Alright, let's close this data-control loop properly. What ties it together?
- **Erinome:** The Learning Through Imagination framework. Instead of generating one fixed synthetic batch, it uses feedback-driven sampling — it imagines new examples aimed at wherever the model is currently failing — and reports that this synthetic data genuinely complements real data for generalization.
- **Iapetus:** So the generator is chasing the model's weaknesses, not chasing beauty.
- **Erinome:** Exactly — task-aware curation, the closed loop we set up back in the pool-filtering slide, now running live.
- **Iapetus:** You promised me something uncomfortable, though.
- **Erinome:** Here it is. Gengwei Zhang, Jie Peng, Zhen Tan and colleagues study hallucination in reinforcement post-training of multimodal reasoning models, and find that training with corrupted data — sometimes randomly swapping out the input image entirely — can beat clean training on vision-math benchmarks.
- **Iapetus:** Hold on. Scrambled inputs outperform pristine ones? That feels wrong.
- **Erinome:** It should. And that's the point in its sharpest form: per-sample cleanliness isn't what drives learning — the distributional and gradient effect of the data is.

### [SLIDE 11] sl_10_distribution-shift-why-deployed-models-qui
**DIALOGUE:**
- **Iapetus:** New chapter. So a model ships, works great in the lab, and then... quietly breaks. Why?
- **Erinome:** Covariate shift. Kim, Han, and Hwang, in AcTTA, put it plainly: the inputs change between training and deployment while the task stays the same. Picture a camera model trained on sunny daytime photos suddenly staring into fog or night.
- **Iapetus:** Same job — find the objects — but the world looks different.
- **Erinome:** Right. Their answer is test-time adaptation, TTA: don't ship a frozen model, let it update its own parameters online using only the unlabeled inputs it meets after deployment.
- **Iapetus:** And this isn't some fringe problem for weird models?
- **Erinome:** Not at all. Zhu, Yi, Wang and colleagues, in a paper on adapting point-cloud analysis with multimodal Bayesian distribution learning, show that even big, capable 3D vision-language models degrade noticeably under domain shift.
- **Iapetus:** Okay but there's a nasty circularity lurking here, right?
- **Erinome:** The catch that shapes the whole chapter: the same test data you use to detect the shift is the only data you have to fix it. So a wrong diagnosis becomes a wrong update.

### [SLIDE 12] sl_11_the-self-inflicted-error-confident-but-wro
**DIALOGUE:**
- **Iapetus:** So the model's fixing itself using its own guesses. What could possibly go wrong?
- **Erinome:** A lot. Early TTA leaned on a shortcut: minimize the entropy of the model's predictions — basically, push it to be more confident — assuming confident equals correct.
- **Iapetus:** Which is like a lost driver who just floors it because they feel sure about the wrong turn.
- **Erinome:** Perfect. Under shift, a model can be confident and wrong simultaneously. So sharpening confidence on those cases drives it deeper into error. That's the self-inflicted wound — no guardrails, and unlabeled adaptation degrades you faster than the shift alone.
- **Iapetus:** So how do you build a driver who hedges?
- **Erinome:** Zhu, Yi and colleagues show a different design for 3D point clouds, called BayesMM. Instead of one hard guess, they model each class as a Gaussian distribution — once from text, using semantic prompts, and once from vision, updated online as test samples arrive.
- **Iapetus:** And then it picks one?
- **Erinome:** No — it combines both by Bayesian model averaging, and they report gains over existing test-time adaptation methods on point-cloud benchmarks. It isn't a direct test of the entropy trap, but it's adaptation built on distributions, not a single confident guess.

### [SLIDE 13] sl_12_gates-deciding-what-not-to-learn-from-at-t
**DIALOGUE:**
- **Iapetus:** So hedging helps. But what if a test image is something the model has literally never seen a category for?
- **Erinome:** Then you need a gate. The Back to Source work — Open-Set Continual Test-Time Adaptation via Domain Compensation, DOCO for short — builds one explicitly. 'Open-set' means brand-new classes can show up; 'continual' means the shift keeps changing over time.
- **Iapetus:** And the gate does what, exactly?
- **Erinome:** It first separates likely in-distribution inputs from the unknowns, then only applies its domain-compensation correction to the trusted subset. Think of a bouncer checking IDs before anyone gets to influence the party.
- **Iapetus:** Why not just adapt on everything and let it sort out?
- **Erinome:** Because a rule that blindly pulls every input toward a known class prototype would drag genuine unknowns into known buckets — destroying the very separation you need to reject them.
- **Iapetus:** So the whole shift is: adapt on everything, to adapt only when the evidence supports it.
- **Erinome:** The gate is the safety valve. Covariate shift and semantic novelty arrive together in the real world, so you handle them by triage — not by hoping every prediction is right.

### [SLIDE 14] sl_13_geometry-when-sharper-features-make-you-mo
**DIALOGUE:**
- **Iapetus:** Provocative question: can making your features sharper and more distinctive actually make the model worse?
- **Erinome:** Yes — and two papers show exactly how. Yi, Zou, Li and Li study adapting a vision-language model like CLIP to a new domain with only a few labeled examples and no access to the original source data.
- **Iapetus:** Tough setting. What breaks?
- **Erinome:** Adaptation worsens the 'attention sink' — the transformer's habit of dumping attention onto a few useless tokens. That starves the informative target patches, so the update mechanism quietly damages the geometry it depends on.
- **Iapetus:** And the second one names the trap directly?
- **Erinome:** Zhang, Zou, Li, Li and Chen call it the 'discriminability trap.' When you aggressively optimize to separate your tiny support set, you get features that look gorgeously discriminative on those few examples but collapse the moment you go beyond them.
- **Iapetus:** So it looks like progress and is actually fragility.
- **Erinome:** Geometry cuts both ways: chasing maximal local separation on scarce data is a self-inflicted error dressed up as a win. And the fixes differ: Yi's team mitigates the attention sink, while Zhang's team improves cross-modal alignment.

### [SLIDE 15] sl_14_foundation-models-as-priors-the-least-inva
**DIALOGUE:**
- **Iapetus:** So if aggressive adaptation damages the geometry, what's the gentle repair?
- **Erinome:** Lean on a trusted external anchor. VCR, Lalla, Dayal and colleagues tackle source-free object detection, where the original data is gone and standard Mean-Teacher self-labeling erodes the detector's grip on objects under shift.
- **Iapetus:** Mean-Teacher — quick gloss?
- **Erinome:** A self-training setup where a slowly-averaged copy of the model labels data for the working copy. Their fix isn't generic feature alignment — it uses a frozen foundation model as a fixed prior to pull the feature space back toward object-centric structure, away from background and style shortcuts.
- **Iapetus:** Like a compass that keeps pointing at 'the object' while everything else drifts.
- **Erinome:** Exactly right. And Shi, Li, Li and Qi apply a similar idea in Tell2Adapt — one framework for medical image segmentation that leans on a vision foundation model to handle shifts of very different sizes, since older methods were built for small, specific gaps.
- **Iapetus:** Any cost to leaning on a prior?
- **Erinome:** A big one: a pretrained prior is lighter and more reversible than retraining, but you inherit its biases — so choose the prior as carefully as the update rule it constrains.

### [SLIDE 16] sl_15_generalization-has-a-boundary-what-models
**DIALOGUE:**
- **Iapetus:** This reminds me of the oldest lesson in medicine: sometimes the wisest move is 'I don't know, let's not guess.'
- **Erinome:** That's the whole spirit here. We've treated generalization as pure good, but a deployed model meets classes it was never trained on — and blindly assigning them a known label is a failure, not a success.
- **Iapetus:** So there's a task for 'knowing you don't know'?
- **Erinome:** Open Set Recognition, OSR — detecting unknown-class inputs so the model can abstain instead of guessing. And the talk 'Advances in Post-Processors for Open Set Recognition' argues you can add this without retraining the network.
- **Iapetus:** Without retraining? How?
- **Erinome:** A post-processor — a lightweight module on top of frozen features. Postmax normalizes the magnitude of deep feature vectors so unfamiliar inputs stand out. Ghost uses extreme value theory — statistics for rare, tail events — to score how far an input sits from the known distribution.
- **Iapetus:** And since both ride on existing features...
- **Erinome:** ...you get refusal behavior essentially for free. It's the least-invasive-repair pattern from last section, now extended to open-set safety.

### [SLIDE 17] sl_16_ood-via-structure-not-just-confidence-scor
**DIALOGUE:**
- **Iapetus:** So refusing is good. But how does the model actually decide something is 'out of distribution'?
- **Erinome:** With a vision-language model — CLIP-style, images and text living in one shared space — you compare an image against text prompts for known and 'negative' concepts. Xu, Xu, Wang and colleagues, in 'Mind the Way You Select Negative Texts,' show that sloppy negatives break the geometry.
- **Iapetus:** Break it how?
- **Erinome:** The textual relationships stop matching the actual visual distances, so the detector's map is incoherent. Their fix, inter-modal distance enhancement, treats the negative set as a designed part of the detector so text and image geometries agree.
- **Iapetus:** And there's a second failure mode?
- **Erinome:** Simplicity bias — the detector grabs the single easiest cue to separate in from out, ignoring richer structure. Dai, Chen and Yu counter it with object co-occurrence analysis: a familiar object in an implausible set of neighbors shouldn't be waved through.
- **Iapetus:** So a rubber duck on a highway should raise a flag.
- **Erinome:** Together they reframe OOD detection as relational, semantic structure — not just how confident one softmax happens to be.

### [SLIDE 18] sl_17_what-models-should-forget-unlearning-leake
**DIALOGUE:**
- **Iapetus:** Here's a question I didn't expect to be asking: can a model generalize too well?
- **Erinome:** In a privacy sense, yes. When you adapt a model from one domain to another — say satellite imagery or medical scans to a new target — you usually want to keep every scrap of useful prior knowledge.
- **Iapetus:** Right, transfer is the whole point.
- **Erinome:** But Devalapally, Jain, Srinivas and Balasubramanian, in 'Source Models Leak What They Shouldn't,' flag a risk: the model quietly retains and can leak source-specific information — even zero-shot ability on classes that were never supposed to transfer into the target scope.
- **Iapetus:** So it smuggles capabilities across the border.
- **Erinome:** Their fix inverts the usual goal: instead of maximizing transfer, they use adversarial optimization — training against the leakage signal — to actively strip out the source-exclusive capabilities that cross the intended line.
- **Iapetus:** So the design lesson for the whole talk?
- **Erinome:** Define an authorized transfer boundary before you optimize. Some knowledge should generalize, some stays private, some must be forgotten — or 'better generalization' quietly means broader unintended disclosure.

### [SLIDE 19] sl_18_clean-representations-and-traceable-data-a
**DIALOGUE:**
- **Iapetus:** So all these safety mechanisms — refusal, structural OOD, unlearning — they all read from the model's representation. What if that foundation itself is rotten?
- **Erinome:** Then every boundary you draw on top is unreliable. It's like drawing property lines on a warped map. Hjelkrem-Tan, Aasan, Chakraborty and colleagues show one source of warping in Masked Image Modeling.
- **Iapetus:** Masked Image Modeling — what's that?
- **Erinome:** A self-supervised trick: hide random image patches and train the model to predict them. Useful, but they find it makes patch representations collapse and encode non-semantic positional noise that literally buries the real semantic content.
- **Iapetus:** So the features detectors depend on get degraded. And the second precondition?
- **Erinome:** Provenance — knowing if an image is AI-generated at all. Dixit, Aziz, Bajpai and colleagues present PECCAVI, a distortion-free watermark built to survive visual-paraphrasing attacks that rewrite an image while keeping its look.
- **Iapetus:** Because naive watermarks just wash out under those attacks.
- **Erinome:** Right. A data ecosystem that can't trace what it should forget or refuse can't enforce any boundary. Clean semantics and durable provenance are the quiet infrastructure underneath all of it.

### [SLIDE 20] sl_19_federated-learning-when-averaging-is-not-a
**DIALOGUE:**
- **Iapetus:** New section, and now we've got many institutions who want a shared model but can't share their data. How?
- **Erinome:** Federated learning. Hospitals, banks, farms each train locally and only send updates back — the raw data never leaves the building. The catch is they're non-IID: their data distributions differ systematically.
- **Iapetus:** And the classic fix is just averaging everyone's weights, right?
- **Erinome:** Right, and that quietly assumes something false — that every client's internal feature space already lines up. Kong, Yeom, Jeon and Kim frame the real challenge: robust generalization and effective personalization at once, in messy heterogeneous settings.
- **Iapetus:** So each client needs its own fit, not one averaged compromise?
- **Erinome:** Exactly. Their method, FedOT, gives each client its own orthogonal transformation — a rotation applied outside the frozen foundation model to its embeddings, preserving all the distances and angles between features — while a shared global classifier carries what's common.
- **Iapetus:** Each client turns the map to fit its own terrain, without stretching it. And privacy?
- **Erinome:** Dual privacy: client data stays local, and the server's foundation model stays a black box, protecting its IP. The honest trade-off is that black-box access limits the optimization signals you can use.

### [SLIDE 21] sl_20_privacy-reshapes-the-optimizer-not-just-th
**DIALOGUE:**
- **Iapetus:** So privacy is about the data, right? Scrub the data, done?
- **Erinome:** That's the assumption this slide demolishes. Differential privacy, DP, formally bounds how much any single training example can change the released model, within a stated privacy budget. It works by clipping each gradient, then adding calibrated random noise.
- **Iapetus:** Okay, and AdamW?
- **Erinome:** The workhorse optimizer for fine-tuning large models. It adapts each parameter's step size from running gradient statistics, with decoupled weight decay for regularization. Now — Liu, Xi, Miao and Liu show in DP-FedAdamW that bolting DP onto AdamW naively breaks it.
- **Iapetus:** Breaks it how?
- **Erinome:** The clipping and noise corrupt precisely the adaptive moment estimates and weight decay that make AdamW fast. Convergence and privacy end up fighting each other.
- **Iapetus:** So privacy isn't a knob you turn at the end.
- **Erinome:** No. When the same signal that drives learning gets clipped and noised, the optimizer has to be co-designed with the privacy mechanism. And the real cost still depends on the privacy budget, model size, and sampling — read the full accounting.

### [SLIDE 22] sl_21_test-time-control-without-retraining-acros
**DIALOGUE:**
- **Iapetus:** So retraining a shared federated model sounds expensive. Is there a lighter touch?
- **Erinome:** The lightest possible. Recall CLIP learns a joint space where images and matching text land close, enabling zero-shot recognition from prompts. Federated Prompt Learning, FPL, keeps that heavy backbone frozen and only learns tiny prompt vectors — clients collaborate through prompts, not by shipping the whole model.
- **Iapetus:** A narrow, cheap interface instead of surgery on the whole network.
- **Erinome:** Zhu, Bai, Guo, Ruan, Yu and Lu, in 'Controllable Federated Prompt Learning at Test Time,' push it further — clients can adjust behavior on the fly at inference, no fresh training round.
- **Iapetus:** Why does 'no retraining' matter so much here?
- **Erinome:** Because in privacy-constrained institutions, every retraining cycle is a governance event — it re-touches the shared pipeline and risks re-exposing sensitive coupling between clients.
- **Iapetus:** So adapting only the prompt is like adjusting the thermostat instead of rewiring the building.
- **Erinome:** Perfect. Reversible, inspectable, confined to a small interface — it handles change at the interface layer, complementing orthogonal alignment and the DP-aware optimizer.

### [SLIDE 23] sl_22_pretraining-scale-does-not-survive-sensor
**DIALOGUE:**
- **Iapetus:** Okay, this is the number that made me sit up. Give it to me.
- **Erinome:** Up to a 30% performance drop. The talk 'Are Remote Sensing Foundation Models Ready for Science?' evaluates satellite foundation models — huge networks pretrained on massive image archives — not on tidy random splits but under the shifts scientists actually face, like a change of satellite sensor.
- **Iapetus:** Thirty percent just from switching sensors. And here's what floors me...
- **Erinome:** ...random, untrained features from a small ResNet-50 backbone — basically a modest off-the-shelf network with no pretraining — are often more robust under shift than the giant foundation models.
- **Iapetus:** So the untrained baseline out-toughs the heavyweight. Does that mean pretraining is worthless?
- **Erinome:** No — it means strong in-domain numbers can mask real fragility the second deployment conditions differ from the training corpus.
- **Iapetus:** So scale clearly isn't the variable that decides robustness.
- **Erinome:** How shift is anticipated, curated, and evaluated is. Which is the whole point of the next stretch.

### [SLIDE 24] sl_23_curation-not-corpus-size-governs-clinical
**DIALOGUE:**
- **Iapetus:** So what does robustness take somewhere unforgiving like medicine?
- **Erinome:** Curation as a recipe. Ossowski, Zhang, Liu and colleagues, in 'OctoMed,' treat data like cooking — a deliberate composition and sequencing of task examples, not an undifferentiated pile of tokens.
- **Iapetus:** Recipe versus pile. So what do they report?
- **Erinome:** Their central finding: high-quality, carefully curated data is the cornerstone that directly impacts both generalization and robustness to unseen clinical tasks.
- **Iapetus:** And on the evaluation side?
- **Erinome:** Li, Chen, Yin and colleagues built 'Gastric-X,' a multimodal, multi-phase benchmark for gastric cancer analysis. Vision-language models shine on natural images but stumble in medicine, largely for lack of comprehensive structured datasets.
- **Iapetus:** So it forces the model to connect evidence across phases instead of grabbing a shortcut.
- **Erinome:** Exactly — it tests whether apparent multimodal reasoning survives specialized terminology and real acquisition protocols, or just exploits an easy tell.

### [SLIDE 25] sl_24_composing-models-and-priors-beats-pooling
**DIALOGUE:**
- **Iapetus:** Here's a tension: geospatial models are scattered, each trained on different stuff. Do we just pool everything into one mega-dataset?
- **Erinome:** GeoSANE takes a different route. Hanna, Falk, Yu and Borth note each geospatial foundation model is trained on different modalities, datasets, and objectives — so each only captures part of the picture.
- **Iapetus:** Like a room of experts who each know one continent.
- **Erinome:** Nice. GeoSANE learns from those existing models themselves, generating unified representations and even model weights from the knowledge already inside them.
- **Iapetus:** And that pattern shows up beyond geospatial?
- **Erinome:** Kim, Song and Kim's 'MultiModalPFN' extends prior-data fitted networks — models like TabPFN that act as strong learned priors for tabular prediction — to also absorb images and text, the messy mix common in healthcare and marketing.
- **Iapetus:** So a 'data ecosystem' isn't really one big pile at all.
- **Erinome:** Right — both works build on existing pretrained models. Neither compares that against pooling more data, so treat it as a promising pattern, not a proven winner.

### [SLIDE 26] sl_25_benchmarks-must-encode-shift-privacy-and-c
**DIALOGUE:**
- **Iapetus:** Last big idea before we land: if a single average score keeps fooling us, what should a benchmark actually measure?
- **Erinome:** Shift, privacy, and continual change — directly. The talk 'Continual Learning in 3D Vision,' from the PHAROS workshop, proposes a privacy-preserving continual learning framework for 3D medical imaging, built to fight catastrophic forgetting.
- **Iapetus:** Catastrophic forgetting — the model overwrites old knowledge as it learns new stuff?
- **Erinome:** Exactly, plus domain shift as data moves between hospitals. Their point: forgetting and cross-site shift are things a benchmark must measure directly — pretraining scale alone doesn't address a model that must keep learning from new institutions without centralizing their data.
- **Iapetus:** And read against everything today — the 30% sensor drop, OctoMed, Gastric-X, GeoSANE, MultiModalPFN...
- **Erinome:** ...a common thread: each points to shift-aware curation and shift-aware evaluation as what to get right.
- **Iapetus:** So the takeaway on benchmarks?
- **Erinome:** Report performance broken out by hospital, scanner, sensor, geography, and over time — not one number. That reporting is the real generalization infrastructure.

### [SLIDE 27] s-resources
**DIALOGUE:**
- **Iapetus:** Okay, that's the arc — from data as code all the way to benchmarks that finally tell the truth.
- **Erinome:** And if any one thread grabbed you — the RL-as-data-filter idea, the confidently-wrong self-training trap, the leaky transfer — the most-cited works are right here on screen.
- **Iapetus:** We won't read the whole list at you; you've earned a break.
- **Erinome:** The full analysis report has the complete set, with the papers, talks, and people behind every claim we made. Go pull the thread that's yours.
- **Iapetus:** Thanks for thinking out loud with us.
- **Erinome:** See you in the next one.
