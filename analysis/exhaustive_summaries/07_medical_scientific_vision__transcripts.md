# Medical, Biomedical, and Scientific Vision - transcripts

## Summary

The integration of AI into medical, biomedical, and scientific vision is undergoing a profound shift from static, predictive image analysis to generative, causal, and temporally reasoning systems. Multimodal foundation models and Vision-Language Models (VLMs) are advancing toward 'clinical intelligence' but face critical hurdles regarding safety, hallucinations, and out-of-distribution generalization, prompting the development of frameworks like CURE, DARK, and conformal uncertainty metrics (LATA). A major emerging concern is the pediatric AI gap, where adult-trained models catastrophically fail on children's scans due to severe domain shifts. Concurrently, generative AI is revolutionizing programmable biology and drug discovery through models like COSMIC, TRIDENT, and AlphaFold, while computational pathology increasingly fuses with genomics (e.g., MP2Gene) to predict spatial transcriptomics from routine histology. Beyond medicine, 'CV4Science' is expanding rapidly, utilizing physics-informed neural fields, agentic workflows (Lab OS), and advanced 3D reconstruction to tackle complex challenges in astrophysics, climate modeling, and ecology, ultimately striving for models that respect physical laws and ensure real-world reproducibility.

## Narrative

The intersection of computer vision and the sciences is maturing from isolated predictive tasks to holistic, workflow-integrated systems capable of complex reasoning. In the clinical sphere, the deployment of large Vision-Language Models (VLMs) has exposed critical vulnerabilities, particularly regarding clinical hallucinations, retrieval sycophancy, and overconfidence. To combat this, researchers are shifting focus toward safety and trustworthiness. Frameworks like CURE utilize curriculum-guided training to ground radiology reports in anatomical reality, while causal inference models like DARK actively dismantle spurious correlations—such as confusing a pacemaker with a pathology in a chest X-ray. Furthermore, a glaring gap has been identified in pediatric AI: models trained on adult data frequently fail on children due to significant morphological shifts, necessitating specialized benchmarks and federated learning to handle extreme data scarcity.

In the biomedical and biological domains, generative AI is moving biology toward an engineering discipline. Researchers are building 'AI Virtual Cells' using frameworks like COSMIC and TRIDENT, which bridge the gap between transcriptomics and cellular morphology to simulate the effects of drug and genetic perturbations. This is complemented by advances in computational pathology, where models like MP2Gene predict spatial transcriptomics directly from low-cost H&E histology, effectively fusing morphological and molecular data. Simultaneously, generative models are designing novel antibodies and cyclic peptides from scratch, accelerating drug discovery pipelines.

Beyond medicine, 'CV4Science' is demonstrating profound impact across the physical and natural sciences. Computer vision is proving indispensable as a rigorous statistical measurement tool, from tracking bird migration using decades of weather radar data to reconstructing the 3D dynamics of the solar atmosphere and black hole plasma using physics-informed neural fields. To address the pervasive reproducibility crisis in the physical sciences, embodied AI and XR systems like Lab OS are being deployed in laboratories, guiding human researchers through complex protocols and ensuring that AI-generated hypotheses can be digitally verified in messy, real-world environments.

## Key Points

- Medical VLMs are transitioning to 'clinical intelligence' by incorporating temporal reasoning, anatomical grounding, and hallucination mitigation (e.g., CURE, MEDIC).
- Clinical safety and trustworthiness are being rigorously quantified using new metrics like the Clinical Safety Index (CSI) and conformal uncertainty frameworks (LATA).
- Pediatric AI faces severe data scarcity and domain shift challenges, as models trained on adult data frequently misdiagnose children due to developmental and morphological differences.
- Generative AI is driving programmable biology, enabling zero-shot drug-like antibody design and simulating cellular morphology changes from transcriptomic data (COSMIC, TRIDENT).
- Computational pathology is bridging morphology and molecular biology, using hierarchical models to predict spatial gene expression directly from routine H&E slides (MP2Gene, MLLM HWSI).
- Causal inference and counterfactual reasoning (e.g., the DARK framework) are being deployed to decouple true pathological signals from spurious correlations (like surgical clips) in clinical imaging.
- CV4Science is leveraging deep learning for complex physical systems, including 3D solar reconstruction, black hole plasma dynamics, and climate weather emulation, while embodied AI (Lab OS) assists in physical lab reproducibility.

## Tensions Or Contrasts

- The push for massive, general-purpose VLMs versus the strict safety, privacy, and grounding requirements of clinical environments.
- The reliance on purely observational data (leading to spurious correlations) versus the necessity of causal inference and counterfactual reasoning to isolate true pathological signals.
- The assumption that adult-trained foundation models generalize universally versus the clinical reality of severe domain shifts in pediatric and rare-disease populations.
- The gap between digital AI capabilities (in-silico hypothesis generation) and physical experimental verification, highlighting the messy, unstructured nature of real-world laboratories.
- The trade-off between the expressivity of complex 3D/multimodal architectures and the strict computational constraints required for real-time clinical deployment at the edge.

## Open Questions

- How can medical VLMs be effectively trained and aligned in low-data regimes, such as pediatric care and rare diseases, without catastrophic forgetting?
- What are the best methods for integrating highly heterogeneous multi-omics data (gigapixel images, high-dimensional genomic profiles) without losing fine-grained semantic details?
- How can AI systems reliably detect and correct their own reliance on spurious visual evidence or user sycophancy in high-stakes clinical settings?
- In scientific vision, how can models be constrained by physical laws (e.g., thermodynamics, fluid dynamics) without sacrificing the flexibility and performance of deep learning architectures?

## Analysis Feed

### What To Emphasize

- The transition of medical VLMs from descriptive captioning to actionable, temporally-reasoning clinical intelligence.
- The critical focus on pediatric AI and the dangers of applying adult-trained models to children.
- The rapid acceleration of programmable biology, 'AI Virtual Cells', and generative AI for molecular design.
- The expansion of CV4Science into astrophysics, climate modeling, and ecology, emphasizing physics-informed architectures.

### Representative Examples

- CURE and MEDIC for hallucination mitigation and temporal reasoning in VLMs.
- COSMIC and TRIDENT for simulating cellular morphology from transcriptomics.
- DARK for causal debiasing in chest X-rays.
- MP2Gene for predicting spatial gene expression from histology.
- Lab OS for agentic, XR-guided physical lab execution.
- BHCast and physics-informed neural fields for astrophysics reconstruction.

### Risks Or Caveats

- VLMs are highly susceptible to expert pressure (sycophancy) and hallucination, making them dangerous if deployed without strict safety guardrails like the Clinical Safety Index.
- High risk of models learning spurious correlations (e.g., surgical clips mistaken for disease).
- The 'invisible gorilla effect' in OOD detection shows that models can miss unexpected findings in clinical settings.
- The reproducibility crisis in physical sciences limiting the verification of AI-generated hypotheses.

## Notable Evidence

- CURE reduces abnormality hallucinations by 67% relatively on average across six anatomical locations by using curriculum-guided multitask training. (`event_media_caption:yt-organizer-channels-20260917-caption:OlVWN0qhFhs:segment:00004, event_media_caption:yt-organizer-channels-20260917-caption:OlVWN0qhFhs:segment:00005, 00646, 00647`)
- When evaluated on the Clinical Safety Index (CSI), every tested medical VLM landed in the risky zone, indicating current models are not safe for deployment. (`event_media_caption:yt-organizer-channels-20260917-caption:QSHQpBqMH5Y:segment:00001, event_media_caption:yt-organizer-channels-20260917-caption:QSHQpBqMH5Y:segment:00002`)
- Adult-trained medical vision models frequently fail when applied to pediatric patients due to significant morphological and developmental distribution shifts. (`00596, 00604`)
- COSMIC is a cross-modal generative diffusion model linking single-cell transcriptomics and cellular morphology. (`event_media_caption:-s6XvBVlRUU:segment:00004, event_media_caption:-s6XvBVlRUU:segment:00005`)
- The DARK framework uses counterfactual reasoning to debias chest X-ray classification from confounders like pacemakers. (`event_media_caption:8AC2roAq1I8:segment:00000, event_media_caption:8AC2roAq1I8:segment:00003`)
- Spatial transcriptomics can be accurately predicted from routine H&E histology images by modeling high-order multi-cell interactions. (`00685, 00686`)
- Lab OS uses XR smart glasses and multimodal AI to guide humans in physical science labs, addressing the 70% irreproducibility rate in biomedical papers. (`event_media_caption:-s6XvBVlRUU:segment:00057, event_media_caption:-s6XvBVlRUU:segment:00058, event_media_caption:8FIVdGMN67A:segment:00056`)
