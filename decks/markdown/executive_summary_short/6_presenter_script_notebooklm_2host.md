# NotebookLM Script: CVPR 2026 Executive Readout

### [SLIDE 0] CVPR 2026 Executive Readout
**DIALOGUE:**
- **Iapetus:** CVPR 2026 Executive Readout is a leadership readout, not a leaderboard tour. It turns the strongest conference-wide signals into decisions. This is CVPR 2026 Executive Readout, framed as the short executive readout rather than a survey of every paper. The job of the deck is to compress the conference into decisions a technical leadership team can actually act on. We will keep the main thread simple: which lessons changed the operating model, which evidence backs them, and what should change next.
- **Erinome:** The source trail matters here because the executive claim has to stay auditable.

---

### [SLIDE 1] What this executive readout draws on
**DIALOGUE:**
- **Iapetus:** Here is the whole conference in one view: twelve topics grouped into four arcs, each line naming the finding that topic turned on. The arcs run: Fluent models that fail to see, Grounding in geometry and world state, Agents acting in the real world and Earning trust beyond scale. The grouping is not decorative: it is the order the argument runs in, and each arc sets up the one after it. Reading them in order is the fastest way to see the shape of the short executive readout before any single claim arrives. Under every topic sits a one-line finding rather than a description, so the index is already an argument and not a table of contents. The readout opens on fluent models that fail to see and closes on earning trust beyond scale, which is the move from what the field established to what it now has to operationalize. None of these topics stands alone; the throughlines that matter show up in three or four of them at once, which is why the synthesis is organized this way rather than topic by topic. Every topic here has its own full presentation and its own analysis report, and the closing slide links all of them. If a later claim in this deck matters to your roadmap, this index is where you find which deep dive to open first. Nothing on this slide is a summary of a paper; each line is the conclusion the whole topic converged on, drawn from its full analysis rather than a single result.
- **Erinome:** The source trail matters here because the executive claim has to stay auditable.

---

### [SLIDE 2] VLMs fail at seeing before thinking
**DIALOGUE:**
- **Iapetus:** Tight transcript paraphrase from Multimodal Foundation Models and Vision-Language Systems: The corpus splits VLM errors into perception failures and reasoning failures, and finds visual signal strong in early decoder layers that fades later as input-independent keys and prior-driven tokens dominate. Paper signal: Anchored in Bad Seeing or Bad Thinking, Why does it still suck? What, and Structural Graph Probing of Vision–Language Models. Decision implication: Fund perception fixes before bigger reasoners. The central lesson is that frontier progress now depends on how models, tools, memory, verifiers, evaluation, and governance work together. The corpus splits VLM errors into perception failures and reasoning failures, and finds visual signal strong in early decoder layers that fades later as input-independent keys and prior-driven tokens dominate. VLMs fail at seeing before thinking. Evidence: The corpus splits VLM errors into perception failures and reasoning failures, and finds visual signal strong in early decoder layers that fades later as input-independent keys and prior-driven tokens dominate. Decision: Fund perception fixes before bigger reasoners.
- **Erinome:** The source trail matters here because the executive claim has to stay auditable.

---

### [SLIDE 3] Fund perception fixes before bigger reasoners
**DIALOGUE:**
- **Iapetus:** Tight transcript paraphrase from Multimodal Foundation Models and Vision-Language Systems: When a VLM underperforms, first diagnose whether the visual evidence survives into later layers, using probes and perception-level rewards, before scaling chain-of-thought or RL. Paper signal: RLVR can lead to process hallucinations if rewards only check final answers without verifying intermediate visual perception. Decision implication: Fund perception fixes before bigger reasoners. When a VLM underperforms, first diagnose whether the visual evidence survives into later layers, using probes and perception-level rewards, before scaling chain-of-thought or RL. The release standard should be to fund perception fixes before bigger reasoners. Evidence: When a VLM underperforms, first diagnose whether the visual evidence survives into later layers, using probes and perception-level rewards, before scaling chain-of-thought or RL. Decision: Fund perception fixes before bigger reasoners.
- **Erinome:** The source trail matters here because the executive claim has to stay auditable.

---

### [SLIDE 4] Beautiful pixels still break on reasoning
**DIALOGUE:**
- **Iapetus:** Tight transcript paraphrase from Generative Models for Images, Video, and Visual Content: Factuality matters shows image generation and editing fail on structured visuals even when outputs look perceptually excellent. Paper signal: Anchored in Factuality matters, Hint2Gen, and Learning to Generate via Understanding. Decision implication: Measure correctness, not aesthetics. Factuality matters shows image generation and editing fail on structured visuals even when outputs look perceptually excellent. Beautiful pixels still break on reasoning. Evidence: Factuality matters shows image generation and editing fail on structured visuals even when outputs look perceptually excellent. Decision: Measure correctness, not aesthetics. The lesson on this slide is Beautiful pixels still break on reasoning. In the short executive readout, this is a short spine because it changes how a leadership team should allocate attention, budget, and review time. The evidence anchor is Generative Models for Images, Video, and Visual Content.
- **Erinome:** The source trail matters here because the executive claim has to stay auditable.

---

### [SLIDE 5] Measure correctness, not aesthetics
**DIALOGUE:**
- **Iapetus:** Tight transcript paraphrase from Generative Models for Images, Video, and Visual Content: Stop using aesthetic scores or ImageNet-style FID as release gates for generative products. Paper signal: Generative models can be applied to climate emulation using spatiotemporal pyramid flow matching to simulate Earth's changing climate. Decision implication: Measure correctness, not aesthetics. Stop using aesthetic scores or ImageNet-style FID as release gates for generative products. Leaders should measure correctness, not aesthetics. Evidence: Stop using aesthetic scores or ImageNet-style FID as release gates for generative products. Decision: Measure correctness, not aesthetics. The lesson on this slide is Measure correctness, not aesthetics. In the short executive readout, this is a short spine because it changes how a leadership team should allocate attention, budget, and review time. The evidence anchor is Generative Models for Images, Video, and Visual Content.
- **Erinome:** The source trail matters here because the executive claim has to stay auditable.

---

### [SLIDE 6] One-pass geometry arrives; surfaces and metrics lag
**DIALOGUE:**
- **Iapetus:** Tight transcript paraphrase from 3D Reconstruction, Geometry, and Spatial Intelligence: CUPID treats object shape and camera pose as coupled latents: it generates coarse structure and correspondences, then solves pose. Paper signal: Anchored in CUPID, TokenGS, and Hermite Radial Basis Function for Surface. Decision implication: Adopt feed-forward, but gate on geometry. CUPID treats object shape and camera pose as coupled latents: it generates coarse structure and correspondences, then solves pose. One-pass geometry arrives; surfaces and metrics lag. Evidence: CUPID treats object shape and camera pose as coupled latents: it generates coarse structure and correspondences, then solves pose. Decision: Adopt feed-forward, but gate on geometry. The lesson on this slide is One-pass geometry arrives; surfaces and metrics lag. In the short executive readout, this is a short spine because it changes how a leadership team should allocate attention, budget, and review time.
- **Erinome:** The source trail matters here because the executive claim has to stay auditable.

---

### [SLIDE 7] Adopt feed-forward, but gate on geometry
**DIALOGUE:**
- **Iapetus:** Tight transcript paraphrase from 3D Reconstruction, Geometry, and Spatial Intelligence: Adopt feed-forward reconstruction front ends to replace staged SfM, but do not ship them until they pass three gates: surface-accuracy checks on thin. Paper signal: Recent advancements in 3D spatial geometry highlight a massive paradigm shift toward feed-forward 3D Gaussian Splatting (3DGS), physics-grounded 4D dynamic scene. Decision implication: Adopt feed-forward, but gate on geometry. Adopt feed-forward reconstruction front ends to replace staged SfM, but do not ship them until they pass three gates: surface-accuracy checks on thin. The release standard should be to adopt feed-forward, but gate on geometry. Evidence: Adopt feed-forward reconstruction front ends to replace staged SfM, but do not ship them until they pass three gates: surface-accuracy checks on thin. Decision: Adopt feed-forward, but gate on geometry.
- **Erinome:** The source trail matters here because the executive claim has to stay auditable.

---

### [SLIDE 8] 3D pretraining beats more robot data
**DIALOGUE:**
- **Iapetus:** Tight transcript paraphrase from Embodied AI, Robotics, and Vision-Language-Action Agents: SPEAR-1 pretrains a VLM on 3D spatial understanding before training the downstream VLA, and reaches state-of-the-art manipulation with about 20x less robot data. Paper signal: Anchored in SPEAR-1, Abstract 3D Perception for Spatial Intelligence, and Learning to See and Act. Decision implication: Buy geometry before buying more demos. SPEAR-1 pretrains a VLM on 3D spatial understanding before training the downstream VLA, and reaches state-of-the-art manipulation with about 20x less robot data. 3D pretraining beats more robot data. Evidence: SPEAR-1 pretrains a VLM on 3D spatial understanding before training the downstream VLA, and reaches state-of-the-art manipulation with about 20x less robot data. Decision: Buy geometry before buying more demos.
- **Erinome:** The source trail matters here because the executive claim has to stay auditable.

---

### [SLIDE 9] Buy geometry before buying more demos
**DIALOGUE:**
- **Iapetus:** Tight transcript paraphrase from Embodied AI, Robotics, and Vision-Language-Action Agents: Before funding larger teleoperation campaigns, put budget into 3D spatial pretraining and geometry-aware perception, since SPEAR-1 shows those reduce robot data needs by an order of magnitude. Paper signal: 2D Semantics vs. 3D Geometry: 2D VLMs offer rich semantic understanding but fail at precise spatial reasoning, whereas 3D representations (like point clouds and 3DGS) provide. Decision implication: Buy geometry before buying more demos. Before funding larger teleoperation campaigns, put budget into 3D spatial pretraining and geometry-aware perception, since SPEAR-1 shows those reduce robot data needs by an order of magnitude. Buy geometry before buying more demos. Evidence: Before funding larger teleoperation campaigns, put budget into 3D spatial pretraining and geometry-aware perception, since SPEAR-1 shows those reduce robot data needs by an order of magnitude. Decision: Buy geometry before buying more demos.
- **Erinome:** The source trail matters here because the executive claim has to stay auditable.

---

### [SLIDE 10] Understanding, generation, prediction converge on latent state
**DIALOGUE:**
- **Iapetus:** Tight transcript paraphrase from Video Understanding, Generation, and World Models: InternVideo-Next casts understanding as latent world modeling: an Encoder–Predictor–Decoder pipeline whose predictor learns state, rather than relying on caption supervision or pixel reconstruction. Paper signal: Anchored in InternVideo-Next, VideoWorld 2, and VerseCrafter. Decision implication: Invest in state, gate on temporal evidence. InternVideo-Next casts understanding as latent world modeling: an Encoder–Predictor–Decoder pipeline whose predictor learns state, rather than relying on caption supervision or pixel reconstruction. Understanding, generation, prediction converge on latent state. Evidence: InternVideo-Next casts understanding as latent world modeling: an Encoder–Predictor–Decoder pipeline whose predictor learns state, rather than relying on caption supervision or pixel reconstruction. Decision: Invest in state, gate on temporal evidence. The lesson on this slide is Understanding, generation, prediction converge on latent state.
- **Erinome:** The source trail matters here because the executive claim has to stay auditable.

---

### [SLIDE 11] Invest in state, gate on temporal evidence
**DIALOGUE:**
- **Iapetus:** Tight transcript paraphrase from Video Understanding, Generation, and World Models: Prioritize video architectures with explicit latent-state predictors or action channels over bigger frame encoders. Paper signal: To combat temporal drift and exposure bias in long-horizon autoregressive video generation, novel approaches are leveraging backwards aggregation, causal state compression. Decision implication: Invest in state, gate on temporal evidence. Prioritize video architectures with explicit latent-state predictors or action channels over bigger frame encoders. Invest in state, gate on temporal evidence. Evidence: Prioritize video architectures with explicit latent-state predictors or action channels over bigger frame encoders. Decision: Invest in state, gate on temporal evidence. The lesson on this slide is Invest in state, gate on temporal evidence. In the short executive readout, this is a short spine because it changes how a leadership team should allocate attention, budget, and review time.
- **Erinome:** The source trail matters here because the executive claim has to stay auditable.

---

### [SLIDE 12] Durable defenses act on representations, not outputs
**DIALOGUE:**
- **Iapetus:** Tight transcript paraphrase from Trust, Safety, Security, Provenance, and Adversarial Robustness: SALMUBench separates suppressing an access route from actually removing sensitive associations. Paper signal: Anchored in SALMUBench, A provably optimal method for unlearning, and Principled Steering via Null-space Projection for. Decision implication: Budget for geometry and redundancy, not filters. SALMUBench separates suppressing an access route from actually removing sensitive associations. Durable defenses act on representations, not outputs. Evidence: SALMUBench separates suppressing an access route from actually removing sensitive associations. Decision: Budget for geometry and redundancy, not filters. The lesson on this slide is Durable defenses act on representations, not outputs. In the short executive readout, this is a short spine because it changes how a leadership team should allocate attention, budget, and review time. The evidence anchor is Trust, Safety, Security, Provenance, and Adversarial Robustness.
- **Erinome:** The source trail matters here because the executive claim has to stay auditable.

---

### [SLIDE 13] Budget for geometry and redundancy, not filters
**DIALOGUE:**
- **Iapetus:** Tight transcript paraphrase from Trust, Safety, Security, Provenance, and Adversarial Robustness: Stop accepting unlearning or jailbreak claims that are backed only by output checks. Paper signal: Can we develop universal, modality-agnostic defenses against jailbreak attacks that do not rely on computationally expensive adversarial training or heuristic safety filters. Decision implication: Budget for geometry and redundancy, not filters. Stop accepting unlearning or jailbreak claims that are backed only by output checks. Budget for geometry and redundancy, not filters. Evidence: Stop accepting unlearning or jailbreak claims that are backed only by output checks. Decision: Budget for geometry and redundancy, not filters. The lesson on this slide is Budget for geometry and redundancy, not filters. In the short executive readout, this is a short spine because it changes how a leadership team should allocate attention, budget, and review time.
- **Erinome:** The source trail matters here because the executive claim has to stay auditable.

---

### [SLIDE 14] Constrained, grounded reasoning beats fluent accuracy
**DIALOGUE:**
- **Iapetus:** Tight transcript paraphrase from Medical, Biomedical, and Scientific Vision: CURE uses curriculum-guided multitask training so report generation is anchored to anatomy, which suppresses fabricated findings. Paper signal: Anchored in CURE, DARC, and Revisiting the Necessity of Lengthy Chain-of-Thought. Decision implication: Ship the system, not the backbone. CURE uses curriculum-guided multitask training so report generation is anchored to anatomy, which suppresses fabricated findings. Constrained, grounded reasoning beats fluent accuracy. Evidence: CURE uses curriculum-guided multitask training so report generation is anchored to anatomy, which suppresses fabricated findings. Decision: Ship the system, not the backbone. The lesson on this slide is Constrained, grounded reasoning beats fluent accuracy. In the short executive readout, this is a short spine because it changes how a leadership team should allocate attention, budget, and review time.
- **Erinome:** The source trail matters here because the executive claim has to stay auditable.

---

### [SLIDE 15] Ship the system, not the backbone
**DIALOGUE:**
- **Iapetus:** Tight transcript paraphrase from Medical, Biomedical, and Scientific Vision: Fund grounding, subgroup-level evaluation, and safeguard modules such as OOD detection and retrieval memory as first-class deliverables. Paper signal: The synthesis of CVPR 2026 evidence on Medical, Biomedical, and Scientific Vision reveals a massive shift towards adapting multimodal foundation models (VLMs) and advanced. Decision implication: Ship the system, not the backbone. Fund grounding, subgroup-level evaluation, and safeguard modules such as OOD detection and retrieval memory as first-class deliverables. Ship the system, not the backbone. Evidence: Fund grounding, subgroup-level evaluation, and safeguard modules such as OOD detection and retrieval memory as first-class deliverables. Decision: Ship the system, not the backbone. The lesson on this slide is Ship the system, not the backbone. In the short executive readout, this is a short spine because it changes how a leadership team should allocate attention, budget, and review time.
- **Erinome:** The source trail matters here because the executive claim has to stay auditable.

---

### [SLIDE 16] Token pruning works until importance signals fail
**DIALOGUE:**
- **Iapetus:** Tight transcript paraphrase from Efficient, Scalable, On-Device, and Test-Time Scaling: TransPrune scores visual tokens by transition variation and instruction-guided attention, and HAWK weights pruning by attention-head importance, dropping low-value tokens before expensive stages. Paper signal: Anchored in TransPrune, A stitch in time saves nine, and VISion On Request. Decision implication: Budget compute by difficulty, audit the signals. TransPrune scores visual tokens by transition variation and instruction-guided attention, and HAWK weights pruning by attention-head importance, dropping low-value tokens before expensive stages. Token pruning works until importance signals fail. Evidence: TransPrune scores visual tokens by transition variation and instruction-guided attention, and HAWK weights pruning by attention-head importance, dropping low-value tokens before expensive stages. Decision: Budget compute by difficulty, audit the signals. The lesson on this slide is Token pruning works until importance signals fail.
- **Erinome:** The source trail matters here because the executive claim has to stay auditable.

---

### [SLIDE 17] Budget compute by difficulty, audit the signals
**DIALOGUE:**
- **Iapetus:** Tight transcript paraphrase from Efficient, Scalable, On-Device, and Test-Time Scaling: Fund routing and gating infrastructure, including slow-fast paths, expert routing and confidence calibration, over uniformly smaller models. Paper signal: Static vs. Dynamic Compute: Traditional models apply uniform computation across all spatial locations and timesteps, whereas emerging methods advocate for dynamic. Decision implication: Budget compute by difficulty, audit the signals. Fund routing and gating infrastructure, including slow-fast paths, expert routing and confidence calibration, over uniformly smaller models. Budget compute by difficulty, audit the signals. Evidence: Fund routing and gating infrastructure, including slow-fast paths, expert routing and confidence calibration, over uniformly smaller models. Decision: Budget compute by difficulty, audit the signals. The lesson on this slide is Budget compute by difficulty, audit the signals. In the short executive readout, this is a short spine because it changes how a leadership team should allocate attention, budget, and review time.
- **Erinome:** The source trail matters here because the executive claim has to stay auditable.

---

### [SLIDE 18] Fluent models are blind to time
**DIALOGUE:**
- **Iapetus:** Tight transcript paraphrase from Human-Centric Perception: Motion, Avatars, Behavior, and Inclusion: On SpookyBench, where the signal exists only in temporal patterns and is hidden spatially, state-of-the-art VLMs score 0% while humans exceed 98%. Paper signal: Anchored in Time Blindness, Beyond Single-View Sufficiency, and MovieRecapsQA. Decision implication: Benchmark perception, not plausibility, before deployment. On SpookyBench, where the signal exists only in temporal patterns and is hidden spatially, state-of-the-art VLMs score 0% while humans exceed 98%. Fluent models are blind to time. Evidence: On SpookyBench, where the signal exists only in temporal patterns and is hidden spatially, state-of-the-art VLMs score 0% while humans exceed 98%. Decision: Benchmark perception, not plausibility, before deployment. The lesson on this slide is Fluent models are blind to time.
- **Erinome:** The source trail matters here because the executive claim has to stay auditable.

---

### [SLIDE 19] Benchmark perception, not plausibility, before deployment
**DIALOGUE:**
- **Iapetus:** Tight transcript paraphrase from Human-Centric Perception: Motion, Avatars, Behavior, and Inclusion: Gate human-facing video, motion, and robotics systems on temporal (SpookyBench), cross-view (CVBench), and physical-validity tests, because fluent captions and low MPJPE hide failures in exactly the settings that carry risk. Paper signal: Recent advancements in human-centric perception demonstrate a massive shift towards multimodal, physics-aware, and generative modeling of human motion, avatars, behavior. Decision implication: Benchmark perception, not plausibility, before deployment. Gate human-facing video, motion, and robotics systems on temporal (SpookyBench), cross-view (CVBench), and physical-validity tests, because fluent captions and low MPJPE hide failures in exactly the settings that carry risk. The release standard should be to benchmark perception, not plausibility, before deployment. Evidence: Gate human-facing video, motion, and robotics systems on temporal (SpookyBench), cross-view (CVBench), and physical-validity tests, because fluent captions and low MPJPE hide failures in exactly the settings that carry risk. Decision: Benchmark perception, not plausibility, before deployment.
- **Erinome:** The source trail matters here because the executive claim has to stay auditable.

---

### [SLIDE 20] Data curation is now part of the algorithm
**DIALOGUE:**
- **Iapetus:** Tight transcript paraphrase from Data Ecosystems, Generalization, and Learning Beyond Scale: Core-set selection, auto-label pruning, and progressive filtering of unlabeled pools make data composition an explicit control knob. Paper signal: Anchored in Why Does RL Generalize Better Than, Cleaning the Pool, and Are Remote Sensing Foundation Models Ready. Decision implication: Fund curation and gates, not bigger corpora. Core-set selection, auto-label pruning, and progressive filtering of unlabeled pools make data composition an explicit control knob. Data curation is now part of the algorithm. Evidence: Core-set selection, auto-label pruning, and progressive filtering of unlabeled pools make data composition an explicit control knob. Decision: Fund curation and gates, not bigger corpora. The lesson on this slide is Data curation is now part of the algorithm. In the short executive readout, this is a short spine because it changes how a leadership team should allocate attention, budget, and review time.
- **Erinome:** The source trail matters here because the executive claim has to stay auditable.

---

### [SLIDE 21] Fund curation and gates, not bigger corpora
**DIALOGUE:**
- **Iapetus:** Tight transcript paraphrase from Data Ecosystems, Generalization, and Learning Beyond Scale: Shift budget from raw data acquisition toward selection, verification, and shift-aware evaluation, since a model's in-domain scale gains may vanish under a new sensor or domain. Paper signal: Scale vs. Curation: The tension between relying on massive, unfiltered datasets versus employing sophisticated, compute-aware data pruning and coreset selection to achieve. Decision implication: Fund curation and gates, not bigger corpora. Shift budget from raw data acquisition toward selection, verification, and shift-aware evaluation, since a model's in-domain scale gains may vanish under a new sensor or domain. Leaders should fund curation and gates, not bigger corpora. Evidence: Shift budget from raw data acquisition toward selection, verification, and shift-aware evaluation, since a model's in-domain scale gains may vanish under a new sensor or domain. Decision: Fund curation and gates, not bigger corpora.
- **Erinome:** The source trail matters here because the executive claim has to stay auditable.

---

### [SLIDE 22] Driving evaluation, not perception, is the bottleneck
**DIALOGUE:**
- **Iapetus:** Tight transcript paraphrase from Real-World Vision: Driving, Remote Sensing, and Industrial Verticals: World-Lens evaluates driving world models on visual, geometric, dynamical, and safety axes. Paper signal: Anchored in World-Lens, CausalVAD, and TruckDrive. Decision implication: Fund evaluation and geometry before bigger models. World-Lens evaluates driving world models on visual, geometric, dynamical, and safety axes. Driving evaluation, not perception, is the bottleneck. Evidence: World-Lens evaluates driving world models on visual, geometric, dynamical, and safety axes. Decision: Fund evaluation and geometry before bigger models. The lesson on this slide is Driving evaluation, not perception, is the bottleneck. In the short executive readout, this is a short spine because it changes how a leadership team should allocate attention, budget, and review time. The evidence anchor is Real-World Vision: Driving, Remote Sensing, and Industrial Verticals.
- **Erinome:** The source trail matters here because the executive claim has to stay auditable.

---

### [SLIDE 23] Fund evaluation and geometry before bigger models
**DIALOGUE:**
- **Iapetus:** Tight transcript paraphrase from Real-World Vision: Driving, Remote Sensing, and Industrial Verticals: Treat severity-aware, causal evaluation and geometry-preserving simulation as first-class infrastructure. Paper signal: The CVPR 2026 submissions across real-world vision domains—encompassing autonomous driving, remote sensing, space exploration, and industrial/agricultural verticals—highlight. Decision implication: Fund evaluation and geometry before bigger models. Treat severity-aware, causal evaluation and geometry-preserving simulation as first-class infrastructure. The release standard should be to fund evaluation and geometry before bigger models. Evidence: Treat severity-aware, causal evaluation and geometry-preserving simulation as first-class infrastructure. Decision: Fund evaluation and geometry before bigger models. The lesson on this slide is Fund evaluation and geometry before bigger models. In the short executive readout, this is a short spine because it changes how a leadership team should allocate attention, budget, and review time.
- **Erinome:** The source trail matters here because the executive claim has to stay auditable.

---

### [SLIDE 24] Optics encode, solvers decode, maps flag trust
**DIALOGUE:**
- **Iapetus:** Tight transcript paraphrase from Computational Imaging, Physical Modeling, and Vision for Society & Arts: Spectrum from Defocus uses a chromatic focal stack to turn wavelength into focus-dependent blur, which a physics-based solver inverts into a per-pixel spectrum. Paper signal: Anchored in Spectrum from Defocus, Metaspectral+, and KLIP. Decision implication: Ship reconstructions with provenance, not just pixels. Spectrum from Defocus uses a chromatic focal stack to turn wavelength into focus-dependent blur, which a physics-based solver inverts into a per-pixel spectrum. Optics encode, solvers decode, maps flag trust. Evidence: Spectrum from Defocus uses a chromatic focal stack to turn wavelength into focus-dependent blur, which a physics-based solver inverts into a per-pixel spectrum. Decision: Ship reconstructions with provenance, not just pixels. The lesson on this slide is Optics encode, solvers decode, maps flag trust.
- **Erinome:** The source trail matters here because the executive claim has to stay auditable.

---

### [SLIDE 25] Ship reconstructions with provenance, not just pixels
**DIALOGUE:**
- **Iapetus:** Tight transcript paraphrase from Computational Imaging, Physical Modeling, and Vision for Society & Arts: Fund optics and inference as one team, and require every generative reconstruction to ship with a measurement-consistency or KLIP-style shift map. Paper signal: Metasurface optics combined with computational reconstruction can drastically reduce camera form factors while maintaining high telephoto or hyperspectral capabilities. Decision implication: Ship reconstructions with provenance, not just pixels. Fund optics and inference as one team, and require every generative reconstruction to ship with a measurement-consistency or KLIP-style shift map. Ship reconstructions with provenance, not just pixels. Evidence: Fund optics and inference as one team, and require every generative reconstruction to ship with a measurement-consistency or KLIP-style shift map. Decision: Ship reconstructions with provenance, not just pixels. The lesson on this slide is Ship reconstructions with provenance, not just pixels.
- **Erinome:** The source trail matters here because the executive claim has to stay auditable.

---

### [SLIDE 26] Open questions CVPR 2026 surfaced
**DIALOGUE:**
- **Iapetus:** Tight transcript paraphrase from Cross-topic synthesis across the 12 CVPR 2026 topics: The unresolved questions CVPR 2026 leaves on the table for leadership. Paper signal: The landscape of Multimodal Foundation Models (MLLMs) and Vision-Language Models (VLMs) is rapidly advancing, with a massive influx of research focused on mitigating visual. Decision implication: Track these as the open frontier. The unresolved questions CVPR 2026 leaves on the table for leadership. Can models be made to genuinely use temporal and visual evidence, rather than language and spatial shortcuts, without brute-force scale? How do we get calibrated, trustworthy confidence signals that can safely gate actions, compute, and model updates? What evaluation standard replaces single benchmark scores across generation, driving, medicine, and security? The lesson on this slide is Open questions CVPR 2026 surfaced.
- **Erinome:** The source trail matters here because the executive claim has to stay auditable.

---

### [SLIDE 27] What we predict comes next
**DIALOGUE:**
- **Iapetus:** Tight transcript paraphrase from Cross-topic synthesis across the 12 CVPR 2026 topics: Near-term predictions grounded in the conference evidence. Paper signal: What are the optimal architectures for integrating continuous, high-frequency tactile and force feedback into discrete, language-driven VLA models. Decision implication: Plan against these trajectories. The takeaway is to fund the reliability infrastructure, require stack-level safety cases, and treat openness, efficiency, and provenance as governance choices. Near-term predictions grounded in the conference evidence. 3D spatial pretraining and geometry-aware front ends will become standard for robot and driving policies, cutting teleoperation data budgets. Understanding models, simulators, and physics checks will routinely sit in the training and inference loop as critics for generation and reconstruction. Temporal-only, cross-view, sensor-shift, and adaptive red-team suites will become de facto release gates, displacing single-score leaderboards.
- **Erinome:** The source trail matters here because the executive claim has to stay auditable.

---

### [SLIDE 28] Further reading
**DIALOGUE:**
- **Iapetus:** Every claim in this readout traces back to a source. The first twelve links open the topic presentations; the next twelve open the analysis reports behind them. The final reading slide is deliberately a source trail, not another summary slide. It links each topic presentation and each topic analysis report so a reviewer can drill from the executive claim into the underlying deck and then into the report. That matters because executive summaries are useful only when they shorten the path to evidence without replacing the evidence. This slide is the handoff into the twelve deep dives, and the audit map for any claim that deserves more scrutiny. The final reading slide is deliberately a source trail, not another summary slide. It links each topic presentation and each topic analysis report so a reviewer can drill from the executive claim into the underlying deck and then into the report. That matters because executive summaries are useful only when they shorten the path to evidence without replacing the evidence.
- **Erinome:** The source trail matters here because the executive claim has to stay auditable.

---
