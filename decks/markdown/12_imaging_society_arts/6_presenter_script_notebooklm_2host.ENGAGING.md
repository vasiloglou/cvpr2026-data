# Structured Presenter Script (NotebookLM two-host, engaging draft)

### [SLIDE 1] sl_01_computational-imaging-physical-modeling-an
**DIALOGUE:**
- **Iapetus:** So when someone says 'computational imaging,' I picture a camera with extra software glued on. Is that the frame we're working with today?
- **Erinome:** That's exactly the frame this year's work retires. Think of it more like a hearing aid designed together with the ear it lives in, rather than a speaker you turn up afterward.
- **Iapetus:** Okay, so the lens and the code are one thing now.
- **Erinome:** Right. Three big moves organize everything ahead. First, the camera and the algorithm are a single designed system. Second, extreme sensing lets us capture far more, but it leans hard on assumptions about what real scenes look like.
- **Iapetus:** And assumptions can go wrong.
- **Erinome:** Which is the third move: physics has to guard reconstruction from hallucinating detail that was never there. And everything we say is anchored to specific papers and talks.

### [SLIDE 2] s-events
**DIALOGUE:**
- **Iapetus:** Before we dive, give me the lay of the land. What's headlining?
- **Erinome:** A few talks I'd flag. 'Spectrum from Defocus' turns lens blur into a color code. 'MetaSpectra+' shrinks spectral capture onto a flat chip. A benchmarking talk stress-tests whether big vision-language models can actually solve imaging problems.
- **Iapetus:** And the rendering side?
- **Erinome:** Two anchors there: a survey of physics-based differentiable and inverse rendering, and Ravi Ramamoorthi on appearance understanding and generation.
- **Iapetus:** What are people citing most?
- **Erinome:** The mobile multispectral color-correction paper keeps coming up, plus inter-photon-limited videography, a watermarking-under-attack paper called PECCAVI, an unlearning benchmark, and optical convolution for chip lithography. Wide spread — sensors to safety.
- **Iapetus:** Sensors to safety. I like that arc.

### [SLIDE 3] sl_02_the-old-pipeline-capture-first-correct-lat
**DIALOGUE:**
- **Iapetus:** Let's start with the old way. What's actually wrong with capture-then-fix?
- **Erinome:** Picture a two-stage assembly line. A fixed lens forms an image, and only afterward does software sharpen, denoise, and color-correct it.
- **Iapetus:** Sounds reasonable. Where does it break?
- **Erinome:** An ordinary sensor collapses the entire rainbow of wavelengths into just three numbers per pixel — red, green, blue. Spectral detail that could identify a material is gone before software ever gets its hands on the file.
- **Iapetus:** So no cleverness downstream can recover what was never recorded. Like transcribing a symphony after someone kept only three notes.
- **Erinome:** The paper 'Leveraging Multispectral Sensors for Color Correction in Mobile Cameras,' by Cogo, Buzzelli, Bianco, Vazquez-Corral, and Schettini, pairs the phone's RGB camera with a low-resolution multispectral sensor — many narrow color bands instead of three.
- **Iapetus:** So the extra bands help pin down the lighting instead of leaving it to a guess.
- **Erinome:** Right. The added spectral cues constrain the color problem, and in their evaluation on rendered RGB and multispectral image pairs, those cues improve the end-to-end color correction.

### [SLIDE 4] sl_03_encode-information-in-the-blur-then-invert
**DIALOGUE:**
- **Iapetus:** Here's my provocation: what if blur — the thing every photographer hates — is actually useful information?
- **Erinome:** That's precisely the flip in 'Spectrum from Defocus: Fast Spectral Imaging with a Chromatic Focal Stack.' Blur stops being the enemy and becomes the carrier.
- **Iapetus:** Carrier of what, though?
- **Erinome:** Of wavelength. Different colors of light focus at slightly different distances — that's chromatic aberration, the flaw lens designers usually fight. So each color leaves its own signature amount of blur across a stack of images taken at different focus settings.
- **Iapetus:** So a focal stack is a bunch of shots at different focus points.
- **Erinome:** Right. Then a physics-based algorithm reads that wavelength-dependent blur backward to recover a full spectrum at each pixel — enough to tell apart two things that merely look the same color.
- **Iapetus:** And no exotic hardware.
- **Erinome:** None. Simple optics whose imperfection was redesigned into a deliberate spectral code, with the algorithm built hand-in-hand with it.

### [SLIDE 5] sl_04_metasurfaces-shrinking-the-code-onto-the-c
**DIALOGUE:**
- **Iapetus:** Here's the claim that reframes it: one snapshot, one exposure, doing the job of a scanning spectrometer that'd normally need many.
- **Erinome:** That's the pitch of 'MetaSpectra+: A Compact Broadband Metasurface Camera for Snapshot Hyperspectral+ Imaging.' The key ingredient is a metasurface.
- **Iapetus:** Which is what, exactly?
- **Erinome:** A flat optical element covered in structures far smaller than a wavelength of light. That lets it reshape and encode incoming light in ways a bulky lens simply can't.
- **Iapetus:** So it's the color code from the last idea, but printed onto a chip.
- **Erinome:** Exactly — a two-layer metasurface spreads spectral modulation across multiple optical channels, decoded afterward. And notice the philosophy: it's a hybrid.
- **Iapetus:** Hybrid meaning it doesn't do everything itself.
- **Erinome:** Right. Conventional lenses handle broadband focusing; the nanophotonic layer does only the extra spectral encoding. Co-design in miniature.

### [SLIDE 6] sl_05_optics-as-computation-diffraction-inside-t
**DIALOGUE:**
- **Iapetus:** So far the optics feed the algorithm. This one goes further — the optics become part of the algorithm?
- **Erinome:** All the way. In 'Optical Diffraction-based Convolution for Semiconductor Lithography,' Young-Han Son, Dong-Hee Shin, Deok-Joong Lee, Hyun Jung Lee, and Tae-Eui Kam embed diffraction physics directly inside a neural network.
- **Iapetus:** Diffraction being what happens when light bends and interferes around edges.
- **Erinome:** Exactly — the math of how light spreads and interferes. They put it in as a complex-valued convolution, which tracks light's amplitude and phase, not just brightness.
- **Iapetus:** Why phase? What's it buy you?
- **Erinome:** Because in chip manufacturing, you print a pattern onto silicon through a mask, and light diffracting through that mask distorts the pattern. Modeling phase lets the network optimize the mask to counter the distortion — significantly better results.
- **Iapetus:** And the general lesson?
- **Erinome:** Make the forward optical model differentiable, and the network can reason through it — the same trick behind recovering a spectrum or sharpening a chip.

### [SLIDE 7] sl_06_why-the-camera-and-the-algorithm-are-now-o
**DIALOGUE:**
- **Iapetus:** Let's step back. Four different systems — is there really one pattern under all of them?
- **Erinome:** Unmistakably. 'Spectrum from Defocus' uses cheap chromatic blur as a code. 'MetaSpectra+' shrinks that coding onto a two-layer metasurface. The mobile multispectral work adds spectral channels so color correction has real measurements.
- **Iapetus:** And the lithography work folds diffraction into the network itself.
- **Erinome:** Every case shapes the optics so that computation can extract what matters. The lens is no longer graded on how pretty its raw image looks.
- **Iapetus:** So it's like judging a violin by the recording, not by how it looks on the shelf.
- **Erinome:** Perfect. Graded on how recoverable the target information is after computation. That's the shift from capture-then-correct to jointly designed sensing and inference.
- **Iapetus:** And that power has a price, doesn't it?
- **Erinome:** It does. Stronger recovery means stronger priors — and stronger priors can hallucinate. That tension is where we go next.

### [SLIDE 8] sl_07_when-the-frame-breaks-event-spike-and-phot
**DIALOGUE:**
- **Iapetus:** Try to photograph a spark flying in a dark room. You either freeze the spark or you see the room — never both.
- **Erinome:** That's the single-exposure compromise exactly. One shot can't freeze fast motion and hold a wide brightness range at once.
- **Iapetus:** How do you break that trade?
- **Erinome:** Event and spike cameras report changes at extremely high temporal resolution instead of fixed frames. The paper 'HFR and HDR Video from Multi-Attenuated Spikes Using a Rapidly Rotating SpokeND Filter' shows those high-speed motion cues enable clean video reconstruction and deblurring in exactly the extreme scenes where normal cameras collapse.
- **Iapetus:** HFR and HDR — high frame rate and high dynamic range, that wide brightness span.
- **Erinome:** Right. And there's an even harsher frontier: when only a handful of photons arrive.
- **Iapetus:** Barely any signal at all.
- **Erinome:** In 'Inter-Photon-Limited Videography,' Andrew Xie, Dongyu Du, Sotiris Nousias, David Lindell, and Kiriakos Kutulakos reconstruct video where a conventional sensor would return essentially noise.

### [SLIDE 9] sl_08_diversifying-the-measurement-optical-atten
**DIALOGUE:**
- **Iapetus:** Okay, so if one exposure can't hold everything, what's the fix here?
- **Erinome:** Stop fighting the physics and grab many exposures at once. In the SpokeND-filter work, a rapidly rotating neutral-density pattern sits in front of the spike camera.
- **Iapetus:** Neutral density — that's a filter that just dims light?
- **Erinome:** Right, dims it by known amounts. Because it's a spinning spoke pattern, different parts of the scene get dimmed differently, so bright regions and dark regions are each captured well by some slice of the measurement.
- **Iapetus:** Like sunglasses that are shaded lighter and darker across the lens, so nothing blows out and nothing goes black.
- **Erinome:** Exactly that. Combine those diversified exposures with the spike camera's high-speed motion cues, and you reconstruct video that's simultaneously high-frame-rate and high-dynamic-range.
- **Iapetus:** And this isn't just cranking contrast afterward?
- **Erinome:** No — the dynamic range was physically encoded into the raw spikes by the optics before any algorithm ran.

### [SLIDE 10] sl_09_why-extreme-sensing-leans-hard-on-reconstr
**DIALOGUE:**
- **Iapetus:** If the measurement is that thin — a scatter of photons — how can you possibly reconstruct one true scene?
- **Erinome:** You can't, not from data alone. Many possible scenes explain the same sparse data, so you need a prior — an assumption about what real images look like — to pick one.
- **Iapetus:** So the prior is doing a lot of the work. That sounds risky.
- **Erinome:** A double edge. 'Inter-Photon-Limited Videography' works in exactly that photon-starved regime.
- **Iapetus:** And a wrong prior means a confident wrong answer.
- **Erinome:** Which is why the prior must match the real physics of the sensor. 'Learning Latent Transmission and Glare Maps for Lens Veiling Glare Removal' shows physics-informed models that explicitly account for scattering beat generic data-driven networks.
- **Iapetus:** Even noise has a shape?
- **Erinome:** It does. 'TM-BSN,' the Triangular-Masked Blind-Spot Network from Junyoung Park, Youngjin Oh, and Nam Ik Cho, shows real sRGB noise has a structured 'diamond shape' from ISP demosaicing. A prior blind to that geometry fails on real captures.

### [SLIDE 11] sl_10_modeling-the-whole-imaging-chain-including
**DIALOGUE:**
- **Iapetus:** So the light hitting my algorithm has already been messed with — optics, sensor, and then the camera's own processing?
- **Erinome:** Reshaped at every step. Accurate recovery means modeling that whole chain, including the ISP — the Image Signal Processor, the camera's electronics that turn raw sensor readings into a picture.
- **Iapetus:** And if you ignore the ISP?
- **Erinome:** You bake its quirks into your scene. In 'PPISP,' Isaac Deutsch, Nicolas Moënne-Loccoz, Gavriel State, and Zan Gojcic build a physically plausible ISP model — exposure, vignetting, color correction, response curves — so those device effects get compensated instead of absorbed into a reconstructed 3D scene.
- **Iapetus:** Vignetting being that darkening at the corners of a photo.
- **Erinome:** And the same discipline applies at the front and to noise: the glare-map work models optical scattering explicitly, and TM-BSN targets that diamond-shaped demosaicing noise.
- **Iapetus:** So modeling the physics keeps the prior honest.
- **Erinome:** Honest rather than inventive. That's the whole point.

### [SLIDE 12] sl_11_plausible-pixels-can-hide-invented-structu
**DIALOGUE:**
- **Iapetus:** Here's where I get nervous. A reconstruction that looks perfect — sharp, believable — could be partly made up?
- **Erinome:** That's the danger. Modern reconstruction leans on generative priors — models that have learned what natural images usually look like — to guess plausible content wherever the sensor gives too little.
- **Iapetus:** Which is helpful when you're photon-starved.
- **Erinome:** Enormously. But the same freedom that lets a prior invent a believable surface also lets it invent structure that was never physically there.
- **Iapetus:** So there's a difference between fuzzing the texture and inventing a shape.
- **Erinome:** That's the critical distinction: benign texture error versus structural hallucination. A model can render a razor-sharp edge, a tumor boundary, an inscription stroke — perfectly plausible, and simply not what produced the measurement.
- **Iapetus:** In medicine or heritage, plausible-but-wrong isn't cosmetic.
- **Erinome:** It's a failure. Full stop. That's what the next slides are chasing down.

### [SLIDE 13] sl_12_frontier-vlms-hallucinate-on-low-level-ima
**DIALOGUE:**
- **Iapetus:** Three inverse-problem tasks, big frontier models, and — spoiler — they hallucinate. Which three?
- **Erinome:** The workshop talk Benchmarking Frontier Vision Language Models for Computational Imaging Tasks has these models reconstruct from a lensless camera, from compressive measurements that undersample the scene, and from optics with unknown aberrations.
- **Iapetus:** Wait — vision-language model, what's that?
- **Erinome:** A VLM is a system that jointly understands images and text. Here they're asked to solve genuine low-level inverse problems — recover the actual image behind messy measurements.
- **Iapetus:** And the result?
- **Erinome:** Structural hallucinations, not just benign texture noise. The model knows what an object usually looks like while failing to recover the particular object that generated the data.
- **Iapetus:** So knowing 'a face' isn't the same as recovering this face.
- **Erinome:** Which is why low-level inversion can't be treated like casual generative image editing — the answer has to be pinned to the data, not to the prior's expectations.

### [SLIDE 14] sl_13_unified-quality-and-restoration-models-blu
**DIALOGUE:**
- **Iapetus:** I'd love one tool that judges my photo, tells me what's wrong, and fixes it — all in plain language.
- **Erinome:** That's exactly what UARE offers — a Unified Vision-Language Model for Image Quality Assessment, Restoration, and Enhancement, from Weiqi Li, Xuanyu Zhang, and colleagues. It compares quality, explains defects, and restores or enhances, all conversationally.
- **Iapetus:** Sounds great. Where's the catch?
- **Erinome:** Unification blurs a line — between descriptive judgment and faithful inversion. A model trained to prefer clarity might over-enhance an image whose blur actually encodes physical information.
- **Iapetus:** Like a spellchecker that 'corrects' a rare word that was right on purpose.
- **Erinome:** Perfect analogy. An out-of-focus region or a low-signal spectral band might be real data, and the model smooths it into something prettier.
- **Iapetus:** So what's the safeguard?
- **Erinome:** Transparency. The system should declare whether an operation is measurement-preserving restoration, subjective enhancement, or outright generative editing — so you know which parts to trust.

### [SLIDE 15] sl_14_localized-reliability-flag-where-the-prior
**DIALOGUE:**
- **Iapetus:** So instead of one 'is this fake?' score for the whole image, we want to know which pixels to doubt.
- **Erinome:** Exactly the insight behind KLIP — Localized Distribution Shift Detection via KL-Divergence with Diffusion Priors in Inverse Problems, from Alireza Kheirandish, Jihoon Hong, and Sara Fridovich-Keil.
- **Iapetus:** Why is one global score not enough?
- **Erinome:** Because in a reconstruction only a small patch might violate what the prior expects — one invented stroke in an otherwise faithful image. A single number averages that away.
- **Iapetus:** And KL-divergence — that's the measuring stick?
- **Erinome:** It measures how far one probability distribution sits from another. They estimate it locally, between the measurement-conditioned posterior and the diffusion prior, to flag regions where the reconstruction shifts away from what the prior expects.
- **Iapetus:** So you ship a heat map alongside the image.
- **Erinome:** In the stack we propose, three co-registered outputs: the image, a measurement-consistency map, and a spatial distribution-shift map. KLIP itself supplies the shift flag; the other maps are our framing. Right where the frontier-VLM benchmark caught VLMs inventing structure, that flag tells a human where to look closer — a warning, not a pixel-level certificate.

### [SLIDE 16] sl_15_differentiable-rendering-turns-images-into
**DIALOGUE:**
- **Iapetus:** Quick aside — there's an old idea in graphics that a good renderer is basically a simulator of physics. For decades the goal was just: make it look real.
- **Erinome:** And the twist now is running that simulator backwards. That's the whole thrust of the talk 'Recent Advances in Physics-Based Differentiable and Inverse Rendering.'
- **Iapetus:** Backwards meaning... from the picture to what made it?
- **Erinome:** Right. Differentiable rendering writes image formation — how light bounces off surfaces to a sensor — as a math function you can run backwards with gradients. So you infer the physical parameters: reflectance, geometry, the things that must have generated the image.
- **Iapetus:** So the renderer becomes an explanation, not just a picture-maker.
- **Erinome:** And Ravi Ramamoorthi's talk on Appearance Understanding and Generation pushes the other direction — rendering as image synthesis 'for computers,' blending physically based ray tracing with neural representations.
- **Iapetus:** The productive middle being both?
- **Erinome:** Keep physically interpretable controls, let neural pieces handle compression and residual effects — you get editability and efficiency.

### [SLIDE 17] sl_16_neural-materials-compress-light-transport
**DIALOGUE:**
- **Iapetus:** Simulating light bouncing around a whole scene sounds brutally expensive.
- **Erinome:** Light transport — the full accounting of how light scatters through a scene — really is. Ravi Ramamoorthi argues in Appearance Understanding and Generation that neural representations can compress it.
- **Iapetus:** Compress how? What does the network actually learn?
- **Erinome:** It learns to reproduce a material's appearance under many lighting and viewing conditions, so you don't store or recompute every physical coefficient. Think of it as a lossy but controllable codec for how surfaces look under light.
- **Iapetus:** A codec — like a JPEG, but for materials.
- **Erinome:** That's the intuition. And the payoff: recovered assets aren't frozen photographs, they're manipulable. Change the lighting, the viewpoint, the material — and re-render consistently.
- **Iapetus:** So this closes the loop with the backwards-renderer idea.
- **Erinome:** It does. Physics anchors realism, neural pieces handle efficiency, and you end up with an editable asset rather than a single corrected image.

### [SLIDE 18] sl_17_factorizing-generative-control-content-sty
**DIALOGUE:**
- **Iapetus:** A good creative tool should have separate knobs — what's depicted versus how it's depicted — not one giant prompt box that mashes everything together.
- **Erinome:** That's exactly the aim of SplitFlux, from Yang, Wang, and colleagues. It learns to decouple image content from image style using only a single input image.
- **Iapetus:** Why is that hard? Don't models do this already?
- **Erinome:** Not cleanly. Older SDXL-based methods struggle to separate them, and the newer Flux model fails to disentangle them well. SplitFlux adapts single-stream Flux blocks with rank-constrained updates so the two factors edit independently.
- **Iapetus:** And the second work here?
- **Erinome:** TextPecker, from Zhu, Liu, and colleagues. Text-to-image models routinely render characters that look locally plausible but are structurally wrong — warped, blurry glyphs. TextPecker rewards the quantified reduction of those structural anomalies.
- **Iapetus:** So it turns 'looks off' into a measurable score.
- **Erinome:** Right. Both share one principle: convert a fuzzy aesthetic goal into constrained factors or measurable errors — so control becomes factorized and testable.

### [SLIDE 19] sl_18_disentangled-priors-extend-from-pixels-to
**DIALOGUE:**
- **Iapetus:** Does this disentangling idea only live in images, or does it travel?
- **Erinome:** It travels — all the way into human motion. Lv, Wang, Wu, and colleagues extend it to text-to-motion generation, which synthesizes realistic 3D human motions from natural-language descriptions.
- **Iapetus:** Like typing 'a person cautiously tiptoes, then breaks into a sprint.'
- **Erinome:** Exactly that. But existing diffusion methods rely on isotropic latent priors — latent spaces with no structured directions — plus only shallow cross-modal supervision, so distinct instructions get muddled together.
- **Iapetus:** So 'tiptoe' and 'sprint' bleed into each other.
- **Erinome:** Right. Their Hierarchical Enhancement of Semantic Priors sharpens the alignment between language meaning and motion, so the semantics stay separable.
- **Iapetus:** And the bigger point for this section?
- **Erinome:** Factorized, evaluable control is a general design pattern — relightable assets, content-versus-style, valid text, faithful motion. The recurring move is replacing entangled black boxes with explicit factors you can inspect and trust.

### [SLIDE 20] sl_19_structure-aware-restoration-reversing-phys
**DIALOGUE:**
- **Iapetus:** Picture an ancient bamboo slip dug out of the ground — warped, twisted, centuries of uneven damage. Can you just flatten it in software?
- **Erinome:** You can't, and that's the challenge Tang, Zhu, Zhou, and Xu take on in Physics-Guided Multistep Deformation Reversal for Ancient Bamboo Slip Restoration. A single image warp won't undo damage that unfolded unevenly over time.
- **Iapetus:** So what's their move?
- **Erinome:** Model the reversal as a multistep process guided by deformation physics — constraining the correction to plausible physical trajectories, rather than letting a network invent a flat page from nothing.
- **Iapetus:** And the second work here does documents?
- **Erinome:** D2Dewarp, from Li, Wu, and Chen — a document-dewarping method that learns a dual-dimension geometric representation. Earlier methods leaned on text-line cues in just the horizontal direction.
- **Iapetus:** Why care about both directions?
- **Erinome:** Because a page can look convincingly flat while glyph shapes are quietly distorted. Honest evaluation is line topology and character recovery — not just visual flatness.

### [SLIDE 21] sl_20_from-reconstructing-the-artifact-to-mediat
**DIALOGUE:**
- **Iapetus:** Here's a question I don't usually hear at a vision conference: once you've restored the artifact, what's it actually for?
- **Erinome:** The 3rd AI for Visual Arts Workshop frames that transition cleanly. Conversational AI in museums moves visitors away from passively absorbing an audio guide toward active, reflective interpretation.
- **Iapetus:** So the restored object isn't the endpoint anymore.
- **Erinome:** Right — it's the thing a visitor now converses about. And the accompanying study, Conversational AI for Art Engagement in Museums, compares a conversational system against a traditional audio guide.
- **Iapetus:** And what did visitors actually get out of it?
- **Erinome:** Gains in engagement, emotional response, and reflection. Visitors get prompted into exploratory observation instead of one-directional listening.
- **Iapetus:** What's the plain difference between the two modes?
- **Erinome:** Explanatory narration tells you what to think. Conversational inquiry asks questions that direct your own looking — a genuinely more interventionist role for the model.

### [SLIDE 22] sl_21_the-mediation-risk-whose-attention-whose-r
**DIALOGUE:**
- **Iapetus:** If a restored slip and a chatty museum guide both feel confident and clean — whose reading are we actually getting?
- **Erinome:** That's the shared danger: silent authority. A deformation-reversal system like the bamboo-slip work can produce a confident output that hides how much was observed versus inferred.
- **Iapetus:** So separating evidence from guesswork isn't a nicety.
- **Erinome:** It's a requirement for cultural trust. Recovered evidence and speculative completion must stay visibly distinct.
- **Iapetus:** And the museum side?
- **Erinome:** The AI for Visual Arts and Conversational AI work show real gains, but a conversational guide necessarily selects what to mention and which details to foreground.
- **Iapetus:** So 'they stayed engaged longer' isn't enough to declare victory.
- **Erinome:** Not remotely. Evaluate diversity of observation, interpretive independence, and whether it quietly privileges the objects easiest for it to name.

### [SLIDE 23] sl_22_shared-lesson-spatial-fidelity-and-diverse
**DIALOGUE:**
- **Iapetus:** It sounds like pathology and heritage restoration secretly have the same headaches.
- **Erinome:** They really do. Shen, Yan, and Zhang's SAR2Net solves cross-stain alignment for whole-slide pathology — matching the same tissue across different chemical stains despite extreme resolution, fragmentation, and nonlinear warping.
- **Iapetus:** That's basically reassembling a torn document across dye jobs.
- **Erinome:** Exactly the heritage registration problem. Their answer: spatially anchored representations with retrieval-guided matching. Correctness is local correspondence in the structures that matter, not global overlap.
- **Iapetus:** And the other work?
- **Erinome:** MUSE, from Xu, Huang, Zhang, Nan, Dong, and Mu — few-shot whole-slide classification when labels are scarce. It injects precise, diverse text semantics from large language models through attention-guided multiple-instance learning.
- **Iapetus:** Where's the catch there?
- **Erinome:** The same as heritage: language descriptions could boost accuracy through dataset shortcuts, not real morphology. So a shortcut test is the natural next check. Evaluation must separate true structure from convenient priors — tumor boundary or inscription stroke.

### [SLIDE 24] sl_23_watermarks-must-survive-the-paraphrase-not
**DIALOGUE:**
- **Iapetus:** Say I hide a watermark in a generated image. Then someone feeds it through another AI that redraws every pixel but keeps the picture. Is my mark gone?
- **Erinome:** Usually, yes — and that's the whole problem. Dixit, Aziz, Bajpai, Sharma, Chadha, and Jain call that a 'visual paraphrasing attack' in their PECCAVI work.
- **Iapetus:** Paraphrasing — like rewording a sentence so it means the same but shares no words.
- **Erinome:** The content survives, but every pixel is re-synthesized, so a watermark hidden in fragile local details gets destroyed.
- **Iapetus:** So what's their fix?
- **Erinome:** PECCAVI itself — a distortion-free watermarking technique. It embeds an identifiable signal without visibly degrading the image, and it's explicitly designed to survive these automated paraphrase attacks.
- **Iapetus:** And the blunt lesson?
- **Erinome:** A provenance mark a routine regeneration can erase isn't provenance at all. Robustness has to be measured against adaptive attackers, not just cropping or compression.

### [SLIDE 25] sl_24_unlearning-must-forget-associations-not-ju
**DIALOGUE:**
- **Iapetus:** Deleting a photo from a training set feels like it should make the model forget it. But that's not really the hard part, is it?
- **Erinome:** It isn't. Provenance tells us where an image came from; unlearning governs what a deployed model can still reveal. Selvas-Sala, Kang, and Gomez introduce SALMUBench, a benchmark for sensitive association-level multimodal unlearning.
- **Iapetus:** Association-level — meaning the target isn't one image?
- **Erinome:** Right. It's a learned link between a visual concept and a textual one, inside a contrastive encoder like CLIP — the model family that jointly embeds images and text for search and captioning.
- **Iapetus:** So it's less 'shred one photo' and more 'make the model stop knowing this face goes with this name.'
- **Erinome:** Perfect framing. And unlearning for contrastive encoders is underexplored — existing evaluations tend to check only whether individual records were removed.
- **Iapetus:** What's the harder question?
- **Erinome:** Did it genuinely forget the relationship while keeping unrelated skills — and does that hold across paraphrased captions and held-out associations? For medical or restricted archives, that's the standard that protects people.

### [SLIDE 26] sl_25_computational-imaging-as-epistemic-infrast
**DIALOGUE:**
- **Iapetus:** So after all this — is computational imaging just about making better pictures anymore?
- **Erinome:** No. Pulling the talk together: it's become epistemic infrastructure — infrastructure for knowledge itself. These systems don't merely represent the world; they decide what counts as visible, recoverable, and rememberable.
- **Iapetus:** That's a lot of quiet authority.
- **Erinome:** Which is exactly why the trust layer can't be optional metadata bolted on at the end.
- **Iapetus:** And the two governance works converge?
- **Erinome:** On one principle. PECCAVI treats provenance as real only if the watermark survives a visual paraphrase that regenerates the image. The SALMUBench benchmark measures whether a model forgets a targeted association across paraphrased captions, while keeping held-out identities and associations intact.
- **Iapetus:** Both refusing to trust a one-shot check.
- **Erinome:** Exactly. That shared standard is what turns computational imaging from a persuasive image generator into infrastructure we can actually trust.

### [SLIDE 27] s-resources
**DIALOGUE:**
- **Iapetus:** That was a genuinely satisfying arc — from bending a lens's flaws into a code, all the way to whether a model can truly forget.
- **Erinome:** One thread the whole way through: shape the physics so computation can extract truth, then prove that truth survives an adaptive attacker.
- **Iapetus:** For anyone wanting to go deeper, the most-cited talks and papers are on screen.
- **Erinome:** And the full list is in the linked analysis report, with the details we flagged as still needing a check against the primary work.
- **Iapetus:** Thanks for thinking out loud with us.
- **Erinome:** Go read the ones that snagged you. That's where the real fun starts.
