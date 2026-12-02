# Structured Presenter Script

### [SLIDE 1] sl_01_medical-biomedical-and-scientific-vision
**SAY:**
> Medical, Biomedical, and Scientific Vision. Medical, Biomedical, and Scientific Vision: the field frame and its anchor evidence. Medic: Towards Medical Vision Language Models Clinical Intelligence is the source to keep in mind here.

### [SLIDE 2] s-events
**SAY:**
> What this talk draws on. Prepared by Nikolaos Vasiloglou. Medic: Towards Medical Vision Language Models Clinical Intelligence is the source to keep in mind here.

### [SLIDE 3] sl_02_accuracy-is-not-safety-in-medical-vision
**SAY:**
> Accuracy is not safety in medical vision. Accuracy is not safety in medical vision: Two axes contrasting aggregate accuracy against clinical safety, showing a high-accuracy model that still lands in an unsafe region. Medic: Towards Medical Vision Language Models Clinical Intelligence is the source to keep in mind here.

### [SLIDE 4] sl_03_hallucination-confident-findings-that-are
**SAY:**
> Hallucination: confident findings that are not there. Hallucination: confident findings that are not there: Report generation pipeline with and without anatomic grounding, highlighting where fabricated findings are suppressed. CURE: Curriculum Guided Multitask Training for Reliable Anatomic Grounded Report Generation is the source to keep in mind here.

### [SLIDE 5] sl_04_fairness-the-same-model-can-fail-unequally
**SAY:**
> Fairness: the same model can fail unequally. Fairness: the same model can fail unequally: Per-subgroup performance grid exposing gaps that an aggregate score hides, with intersectional cells highlighted. Hyperbolic Relational Prompts for Intersectional Fairness in Medical VLMs is the source to keep in mind here.

### [SLIDE 6] sl_05_grounding-hallucination-fairness-one-safet
**SAY:**
> Grounding, hallucination, fairness: one safety agenda. Grounding, hallucination, fairness: one safety agenda: A triangle uniting grounding, hallucination, and fairness as three constraints that jointly define clinical trustworthiness beyond accuracy. Medic: Towards Medical Vision Language Models Clinical Intelligence is the source to keep in mind here.

### [SLIDE 7] sl_06_why-longer-chain-of-thought-is-not-the-fix
**SAY:**
> Why longer chain-of-thought is not the fix for medical reasoning. Why longer chain-of-thought is not the fix for medical reasoning: Two axes: reasoning length vs. reasoning structure, showing that structure, not length, correlates with reliable visual generalization. Revisiting the Necessity of Lengthy Chain-of-Thought in Vision-centric Reasoning Generalization is the source to keep in mind here.

### [SLIDE 8] sl_07_counterfactual-reasoning-removes-confounde
**SAY:**
> Counterfactual reasoning removes confounders like pacemakers. Counterfactual reasoning removes confounders like pacemakers: DARC pipeline showing a chest X-ray, confounder identification, counterfactual intervention, and dual adjustment producing a debiased prediction. DARC: Dual Adjustment Reasoning with Counterfactuals for Trustworthy Chest X-ray Classification is the source to keep in mind here.

### [SLIDE 9] sl_08_causal-prompt-learning-improves-generaliza
**SAY:**
> Causal prompt learning improves generalization to unseen classes. Causal prompt learning improves generalization to unseen classes: BiomedCCPL architecture contrasting standard conditional prompts with causal conditional prompts feeding a frozen biomedical VLM. BiomedCCPL: Causal Conditional Prompt Learning for Biomedical Vision-Language Models is the source to keep in mind here.

### [SLIDE 10] sl_09_quantitative-structure-encoding-numbers-in
**SAY:**
> Quantitative structure: encoding numbers instead of narrating them. Quantitative structure: encoding numbers instead of narrating them: Comparison of token-based number handling versus RNED rotary numeric encoding across quantitative medical tasks. RNED: Rotary Number Encoding and Decoding for Medical VLMs is the source to keep in mind here.

### [SLIDE 11] sl_10_the-generalist-medical-model-is-a-system-n
**SAY:**
> The generalist medical model is a system, not a backbone. The generalist medical model is a system, not a backbone: Layered stack showing a shared VLM backbone surrounded by data, memory, tools, and safeguard modules feeding a clinical output. OctoMed: Data Recipes for State-of-the-Art Multimodal Medical Reasoning is the source to keep in mind here.

### [SLIDE 12] sl_11_memory-retrieval-guided-continual-learning
**SAY:**
> Memory: retrieval-guided continual learning against forgetting. Memory: retrieval-guided continual learning against forgetting: Pipeline of sequential tasks flowing into a shared model, with multimodal retrieval guiding fine-tuning and dynamic knowledge distillation preserving prior features. Forging a Dynamic Memory: Retrieval-Guided Continual Learning for Generalist Medical Foundation Models is the source to keep in mind here.

### [SLIDE 13] sl_12_tools-and-adapted-vision-thinking-with-ima
**SAY:**
> Tools and adapted vision: thinking with images, not around them. Tools and adapted vision: thinking with images, not around them: Two separate works side by side: VISTA-Gym trains tool calls with agentic RL; codebook-anchored adaptation (CRAFT) fixes the vision encoder; no coupling between them is claimed. Scaling Agentic Reinforcement Learning for Tool-Integrated Reasoning in VLMs is the source to keep in mind here.

### [SLIDE 14] sl_13_safeguards-ood-detection-knowledge-conflic
**SAY:**
> Safeguards: OOD detection, knowledge conflict, and new backbones. Safeguards: OOD detection, knowledge conflict, and new backbones: Matrix of safeguard mechanisms against the failure they catch, plus a backbone-choice axis spanning autoregressive and diffusion models. Mind the Way You Select Negative Texts: Pursuing the Distance Consistency in OOD Detection with VLMs is the source to keep in mind here.

### [SLIDE 15] sl_14_foundation-model-segmentation-is-now-a-spe
**SAY:**
> Foundation-model segmentation is now a specialization problem. Foundation-model segmentation is now a specialization problem: Three segmentation adaptation strategies mapped against the clinical problem each solves and the mechanism it introduces; three separate works, no shared backbone implied. Divide, Conquer, and Aggregate: Asymmetric Experts for Class-Imbalanced Semi-Supervised Medical Image Segmentation is the source to keep in mind here.

### [SLIDE 16] sl_15_asymmetric-experts-for-class-imbalanced-se
**SAY:**
> Asymmetric experts for class-imbalanced semi-supervised segmentation. Asymmetric experts for class-imbalanced semi-supervised segmentation: A unified encoder feeds three asymmetric expert decoders (Head, Medium, Tail); an aggregation decoder fuses their priors, using labeled and unlabeled data. Divide, Conquer, and Aggregate: Asymmetric Experts for Class-Imbalanced Semi-Supervised Medical Image Segmentation is the source to keep in mind here.

### [SLIDE 17] sl_16_text-prompts-and-vision-language-cues-driv
**SAY:**
> Text prompts and vision-language cues drive SAM to anatomy. Text prompts and vision-language cues drive SAM to anatomy: Text prompt and image pass through vision-language encoders; the Implicit Pos-Prompter converts semantics into spatial guidance for SAM's decoder. Simple-ViLMedSAM: Simple Text Prompts Meet Vision-Language Models for Medical Image Segmentation is the source to keep in mind here.

### [SLIDE 18] sl_17_source-free-domain-adaptation-via-a-unifie
**SAY:**
> Source-free domain adaptation via a unified foundation model. Source-free domain adaptation via a unified foundation model: Source-trained model transfers to a target site without source data; Tell2Adapt adapts using only unlabeled target images across many anatomies. Tell2Adapt: A Unified Framework for Source Free Unsupervised Domain Adaptation via Vision Foundation Model is the source to keep in mind here.

### [SLIDE 19] sl_18_from-static-frames-to-time-the-surgical-vi
**SAY:**
> From static frames to time: the surgical-video error surface. From static frames to time: the surgical-video error surface: Surgical video pipeline showing frames flowing into spatial detection, temporal tracking, and CoT rationale, each an auditable checkpoint. SurgCoT: Advancing Spatiotemporal Reasoning in Surgical Videos through a Chain-of-Thought Benchmark is the source to keep in mind here.

### [SLIDE 20] sl_19_optimizing-medical-video-jointly-multi-tas
**SAY:**
> Optimizing medical video jointly: multi-task RL at scale. Optimizing medical video jointly: multi-task RL at scale: MedGRPO: supervised fine-tuning on MedVidBench, then balanced multi-dataset RL via cross-dataset reward normalization and a medical LLM caption judge. MedGRPO: Multi-Task Reinforcement Learning for Heterogeneous Medical Video Understanding is the source to keep in mind here.

### [SLIDE 21] sl_20_efficiency-meets-safety-gazing-before-atte
**SAY:**
> Efficiency meets safety: gazing before attending on long video. Efficiency meets safety: gazing before attending on long video: Two separate works side by side; gazing cuts compute on long video, VGent separates reasoning from box prediction in image grounding. Attend Before Attention: Efficient and Scalable Video Understanding via Autoregressive Gazing is the source to keep in mind here.

### [SLIDE 22] sl_21_gigapixel-pathology-hierarchical-decomposi
**SAY:**
> Gigapixel pathology: hierarchical decomposition to tame scale. Gigapixel pathology: hierarchical decomposition to tame scale: Gigapixel WSI decomposed hierarchically into region, patch, cell levels, each aligned to report text and fused into tissue-aware reasoning. MLLM-HWSI: A Multimodal Large Language Model for Hierarchical Whole Slide Image Understanding is the source to keep in mind here.

### [SLIDE 23] sl_22_vision-as-an-experimental-instrument-not-a
**SAY:**
> Vision as an experimental instrument, not a classifier. Vision as an experimental instrument, not a classifier: A closed loop: observe -> infer hidden state -> propose intervention -> simulate outcome -> test in lab, with evidence bar rising at each stage. Multimodal Foundation Models for Biomedicine: Challenges and Opportunities is the source to keep in mind here.

### [SLIDE 24] sl_23_ai-virtual-cells-modeling-perturbation-to
**SAY:**
> AI Virtual Cells: modeling perturbation to RNA to morphology. AI Virtual Cells: modeling perturbation to RNA to morphology: TRIDENT trimodal cascade shown beside two separate works: COSMIC image-transcriptomics generation and flow-matching perturbation prediction. TRIDENT: A Trimodal Cascade Generative Framework for Drug and RNA-Conditioned Cellular Morphology Synthesis is the source to keep in mind here.

### [SLIDE 25] sl_24_physics-guided-reconstruction-and-stain-aw
**SAY:**
> Physics-guided reconstruction and stain-aware imaging. Physics-guided reconstruction and stain-aware imaging: Two separate pipelines: MicroFM restoring anisotropic 3D microscopy via physics-guided flow matching, and FluoCLIP gating focus by stain type. MicroFM: Physics-guided Flow Matching for Isotropic Microscopy Reconstruction is the source to keep in mind here.

### [SLIDE 26] sl_25_closing-the-lab-loop-molecular-design-and
**SAY:**
> Closing the lab loop: molecular design and lab agents. Closing the lab loop: molecular design and lab agents: Axis from in-silico benchmark evidence to prospective wet-lab evidence; molecular design and Lab OS are methods still awaiting prospective validation, not rungs on the ladder. Programmable Biology: Generative AI for Molecular Design is the source to keep in mind here.

### [SLIDE 27] s-resources
**SAY:**
> Sources & further reading. Prepared by Nikolaos Vasiloglou.
