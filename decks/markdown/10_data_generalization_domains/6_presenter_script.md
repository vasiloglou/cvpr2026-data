# Structured Presenter Script

### [SLIDE 1] sl_01_data-ecosystems-generalization-and-learnin
**SAY:**
> Data Ecosystems, Generalization, and Learning Beyond Scale. Data Ecosystems, Generalization, and Learning Beyond Scale: the field frame and its anchor evidence. Computer Vision for the Built World is the source to keep in mind here.

### [SLIDE 2] s-events
**SAY:**
> What this talk draws on. Prepared by Nikolaos Vasiloglou. Training AI Without Collecting Data is the source to keep in mind here.

### [SLIDE 3] sl_02_scale-is-not-the-only-knob-data-as-a-contr
**SAY:**
> Scale Is Not the Only Knob: Data as a Control Surface. Scale Is Not the Only Knob: Data as a Control Surface: Contrast between a static collect-train-test pipeline and a closed-loop where data is procedurally generated, optimized, and verified. Computer Vision for the Built World is the source to keep in mind here.

### [SLIDE 4] sl_03_selection-and-label-verification-become-pa
**SAY:**
> Selection and Label Verification Become Part of the Algorithm. Selection and Label Verification Become Part of the Algorithm: A curation loop showing unlabeled pool feeding core-set selection and auto-label pruning before training. Secrets in the Embeddings: What Unlabeled Data Can Tell Us is the source to keep in mind here.

### [SLIDE 5] sl_04_the-rl-vs-sft-gap-is-partly-a-data-filteri
**SAY:**
> The RL vs SFT Gap Is Partly a Data-Filtering Effect. The RL vs SFT Gap Is Partly a Data-Filtering Effect: A difficulty distribution showing RL's implicit emphasis on medium-difficulty samples versus SFT's uniform use, mapped to OOD generalization. Why Does RL Generalize Better Than SFT? A Data-Centric Perspective on VLM Post-Training is the source to keep in mind here.

### [SLIDE 6] sl_05_deciding-what-to-learn-from-filtering-the
**SAY:**
> Deciding What to Learn From: Filtering the Unlabeled Pool. Deciding What to Learn From: Filtering the Unlabeled Pool: Comparison of acquisition strategies across consistency, filtering behavior, and access requirements, converging on data-composition control. Cleaning the Pool: Progressive Filtering of Unlabeled Pools in Deep Active Learning is the source to keep in mind here.

### [SLIDE 7] sl_06_sample-realism-is-not-distributional-reali
**SAY:**
> Sample Realism Is Not Distributional Realism. Sample Realism Is Not Distributional Realism: Two-column contrast of naive few-shot generator fine-tuning (overfitting, lost diversity, detail-versus-diversity tension) against the Beyond Objects and ChimeraLoRA fixes, judged by downstream real-domain accuracy. Beyond Objects: Contextual Synthetic Data Generation for Fine-Grained Classification is the source to keep in mind here.

### [SLIDE 8] sl_07_task-aware-synthesis-condition-on-context
**SAY:**
> Task-Aware Synthesis: Condition on Context and Tail Modes. Task-Aware Synthesis: Condition on Context and Tail Modes: Pipeline showing object-only prompting producing collapsed modes versus context-conditioned and multi-head LoRA generation producing broader mode coverage. Beyond Objects: Contextual Synthetic Data Generation for Fine-Grained Classification is the source to keep in mind here.

### [SLIDE 9] sl_08_distillation-done-right-keep-the-rare-mode
**SAY:**
> Distillation Done Right: Keep the Rare Modes. Distillation Done Right: Keep the Rare Modes: Comparison of flat centroid distillation versus hierarchical and grid-based distillation on rare-mode retention and compression under fixed budget. ManifoldGD: Training-Free Hierarchical Manifold Guidance for Diffusion-Based Dataset Distillation is the source to keep in mind here.

### [SLIDE 10] sl_09_curation-and-feedback-when-imagined-or-cor
**SAY:**
> Curation and Feedback: When Imagined or Corrupted Data Helps. Curation and Feedback: When Imagined or Corrupted Data Helps: Closed feedback loop where downstream error drives synthetic generation, alongside a boxed counterpoint where corrupted inputs outperform clean training. Benchmarking and Improving Learning Through Imagination is the source to keep in mind here.

### [SLIDE 11] sl_10_distribution-shift-why-deployed-models-qui
**SAY:**
> Distribution Shift: Why Deployed Models Quietly Break. Distribution Shift: Why Deployed Models Quietly Break: A trained model meets a shifted test stream; TTA loop updates parameters online from unlabeled inputs while the task label space stays fixed. AcTTA: Rethinking Test-Time Adaptation via Dynamic Activation is the source to keep in mind here.

### [SLIDE 12] sl_11_the-self-inflicted-error-confident-but-wro
**SAY:**
> The Self-Inflicted Error: Confident but Wrong Updates. The Self-Inflicted Error: Confident but Wrong Updates: Two unlabeled update rules side by side: entropy minimization sharpens the model's own predictions, including confident wrong ones; BayesMM keeps class-wise text and visual Gaussians combined by Bayesian model averaging. No head-to-head result is claimed. AcTTA: Rethinking Test-Time Adaptation via Dynamic Activation is the source to keep in mind here.

### [SLIDE 13] sl_12_gates-deciding-what-not-to-learn-from-at-t
**SAY:**
> Gates: Deciding What Not To Learn From at Test Time. Gates: Deciding What Not To Learn From at Test Time: Test stream passes through a reliability gate; in-distribution samples receive domain-compensation updates, unknowns are routed to rejection. Back to Source: Open-Set Continual Test-Time Adaptation via Domain Compensation is the source to keep in mind here.

### [SLIDE 14] sl_13_geometry-when-sharper-features-make-you-mo
**SAY:**
> Geometry: When Sharper Features Make You More Fragile. Geometry: When Sharper Features Make You More Fragile: Two separately attributed findings: Yi et al. show adaptation exacerbates the attention sink and mitigate it; Zhang et al. identify a discriminability trap in VLM fine-tuning and propose improved cross-modal alignment. Addressing Exacerbated Attention Sink for Source-Free Cross-Domain Few-Shot Learning is the source to keep in mind here.

### [SLIDE 15] sl_14_foundation-models-as-priors-the-least-inva
**SAY:**
> Foundation Models as Priors: The Least-Invasive Repair. Foundation Models as Priors: The Least-Invasive Repair: A frozen foundation-model prior injects object-focused structure into a source-free adaptation pipeline spanning small and large domain gaps. Foundation Model Priors Enhance Object Focus in Feature Space for Source-Free Object Detection is the source to keep in mind here.

### [SLIDE 16] sl_15_generalization-has-a-boundary-what-models
**SAY:**
> Generalization Has a Boundary: What Models Should Refuse. Generalization Has a Boundary: What Models Should Refuse: A frozen backbone feeds features into swappable OSR post-processors that emit an accept/refuse decision, contrasted with naive top-class assignment. Advances in Post-Processors for Open Set Recognition is the source to keep in mind here.

### [SLIDE 17] sl_16_ood-via-structure-not-just-confidence-scor
**SAY:**
> OOD via Structure, Not Just Confidence Scores. OOD via Structure, Not Just Confidence Scores: Two OOD failure modes and their structural fixes: inconsistent negative-text geometry vs. distance-consistent selection, and simplicity bias vs. co-occurrence c. Mind the Way You Select Negative Texts: Pursuing the Distance Consistency in OOD Detection with VLMs is the source to keep in mind here.

### [SLIDE 18] sl_17_what-models-should-forget-unlearning-leake
**SAY:**
> What Models Should Forget: Unlearning Leaked Transfer. What Models Should Forget: Unlearning Leaked Transfer: Source model transfers both authorized and source-exclusive knowledge; an adversarial unlearning stage strips the leaked capability before target deployment. ⊘ Source Models Leak What They Shouldn't ↛: Unlearning Zero-Shot Transfer in Domain Adaptation Through Adversarial Optimization is the source to keep in mind here.

### [SLIDE 19] sl_18_clean-representations-and-traceable-data-a
**SAY:**
> Clean Representations and Traceable Data as Preconditions. Clean Representations and Traceable Data as Preconditions: Two upstream preconditions feeding bounded-behavior mechanisms: denoised semantic representations from MIM, and paraphrase-resistant watermark provenance. Suppressing Non-Semantic Noise in Masked Image Modeling Representations is the source to keep in mind here.

### [SLIDE 20] sl_19_federated-learning-when-averaging-is-not-a
**SAY:**
> Federated Learning: When Averaging Is Not Alignment. Federated Learning: When Averaging Is Not Alignment: Each non-IID client applies its own orthogonal transformation externally to black-box foundation-model embeddings; a shared global classifier carries what is common across clients. Generalized and Personalized Federated Learning with Black-Box Foundation Models via Orthogonal Transformations is the source to keep in mind here.

### [SLIDE 21] sl_20_privacy-reshapes-the-optimizer-not-just-th
**SAY:**
> Privacy Reshapes the Optimizer, Not Just the Data. Privacy Reshapes the Optimizer, Not Just the Data: Pipeline showing how DP clipping and noise injection distort AdamW's adaptive moments, and where DP-FedAdamW intervenes to restore convergence. DP-FedAdamW: An Efficient Optimizer for Differentially Private Federated Large Models is the source to keep in mind here.

### [SLIDE 22] sl_21_test-time-control-without-retraining-acros
**SAY:**
> Test-Time Control Without Retraining Across Clients. Test-Time Control Without Retraining Across Clients: Map of intervention invasiveness in federated VLMs, from reversible test-time prompts to full fine-tuning, positioned against privacy and governance cost. Controllable Federated Prompt Learning at Test Time is the source to keep in mind here.

### [SLIDE 23] sl_22_pretraining-scale-does-not-survive-sensor
**SAY:**
> Pretraining Scale Does Not Survive Sensor Shift. Pretraining Scale Does Not Survive Sensor Shift: Source-labeled comparison table of the talk's reported sensor-shift findings: remote-sensing foundation models lose up to 30% of performance under sensor shift, while random ResNet-50 features are often more robust. The talk reports no per-model accuracies, so no bar chart is drawn. Are Remote Sensing Foundation Models Ready for Science? is the source to keep in mind here.

### [SLIDE 24] sl_23_curation-not-corpus-size-governs-clinical
**SAY:**
> Curated Data Recipes and Structured Clinical Benchmarks. Curated Data Recipes and Structured Clinical Benchmarks: Two-panel contrast of OctoMed's curated training recipes and Gastric-X's structured multi-phase clinical benchmark; no curation-versus-scale comparison is claimed. OctoMed: Data Recipes for State-of-the-Art Multimodal Medical Reasoning is the source to keep in mind here.

### [SLIDE 25] sl_24_composing-models-and-priors-beats-pooling
**SAY:**
> Learning From Existing Models and Extending Priors. Learning From Existing Models and Extending Priors: Two-panel architecture summary of GeoSANE and MultiModalPFN. GeoSANE: Learning Geospatial Representations from Models, Not Data is the source to keep in mind here.

### [SLIDE 26] sl_25_benchmarks-must-encode-shift-privacy-and-c
**SAY:**
> Benchmarks Must Encode Shift, Privacy, and Continual Change. Benchmarks Must Encode Shift, Privacy, and Continual Change: Matrix of three domain sources, each pointing to a shift axis a benchmark should report separately; no head-to-head curation-versus-scale test is claimed. Continual Learning in 3D Vision: Mitigating Catastrophic Forgetting and Domain Shift is the source to keep in mind here.

### [SLIDE 27] s-resources
**SAY:**
> Sources & further reading. Prepared by Nikolaos Vasiloglou.
