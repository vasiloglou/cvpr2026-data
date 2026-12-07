# Medical, Biomedical, and Scientific Vision - papers

## Summary

The synthesis of CVPR 2026 evidence on Medical, Biomedical, and Scientific Vision reveals a massive shift towards adapting multimodal foundation models (VLMs) and advanced architectures (such as Mamba and diffusion models) for specialized clinical and scientific tasks. Researchers are moving beyond basic classification and segmentation to tackle complex clinical reasoning, automated report generation, and spatial transcriptomics. A significant emphasis is placed on overcoming real-world deployment hurdles, such as domain shifts across multi-center data, missing modalities, and long-tailed class distributions. Furthermore, the field is expanding its scope into 'CV4Science,' applying computer vision to astrophysics, meteorology, quantum materials, and agriculture. Crucially, there is a growing focus on the trustworthiness of these systems, with numerous studies addressing hallucination, sycophancy, demographic fairness, and the need for anatomically grounded, causal reasoning to ensure safe clinical integration.

## Narrative

The landscape of medical and scientific vision is rapidly evolving, driven by the integration of large-scale foundation models and multimodal reasoning frameworks. A dominant trend is the adaptation of Vision-Language Models (VLMs) and the Segment Anything Model (SAM) to clinical workflows. However, researchers recognize that off-the-shelf models struggle with the unique challenges of medical data, such as ambiguous boundaries, missing modalities, and severe domain shifts across different hospitals and scanners. To address this, novel architectures incorporating state-space models (Mamba) and diffusion processes are being deployed for highly efficient 3D segmentation and reconstruction tasks, such as MRI and CT analysis.

Beyond traditional radiology, the field is making profound strides in computational pathology and biomedical research. A major breakthrough area is spatial transcriptomics, where models are now capable of predicting complex gene expression profiles directly from standard H&E histology images, bridging the gap between visual morphology and molecular biology. Simultaneously, the 'CV4Science' movement is gaining traction, applying sophisticated vision techniques to extract physical laws from video, forecast severe weather events, reconstruct cryo-EM macromolecular structures, and even analyze black hole plasma dynamics.

As these systems approach clinical and scientific deployment, the community is acutely aware of the risks associated with black-box AI. There is a concerted effort to enforce clinical logic, causal reasoning, and anatomical grounding to prevent hallucinations and sycophancy—where models might agree with a prompt rather than the visual evidence. Frameworks are being developed to ensure intersectional fairness, calibrate uncertainty, and provide interpretable, evidence-backed diagnostic reports, ensuring that the next generation of medical AI is not only accurate but fundamentally trustworthy and equitable.

## Key Points

- Widespread adaptation of Vision-Language Models (VLMs) and foundation models (e.g., SAM, CLIP) for medical tasks, utilizing parameter-efficient fine-tuning and domain-specific prompting.
- Emergence of advanced architectures like Mamba (state-space models) and diffusion models for efficient 3D medical image segmentation and reconstruction.
- Significant advancements in spatial transcriptomics, predicting gene expression directly from histology images using hierarchical and graph-based learning.
- Expansion of computer vision into diverse scientific domains (CV4Science), including black hole plasma dynamics, meteorological forecasting, and quantum material discovery.
- Strong focus on clinical reasoning and automated report generation, emphasizing anatomical grounding, causal reasoning, and the mitigation of hallucinations.
- Development of robust frameworks to handle real-world clinical data challenges, such as missing modalities, multi-center domain shifts, and long-tailed distributions.
- Heightened scrutiny on AI safety, fairness, and trustworthiness, with new benchmarks and methods to detect 'false reliability' and demographic biases in medical VLMs.

## Tensions Or Contrasts

- Fidelity vs. Realism in Generative Models: In tasks like microscopy dehazing and super-resolution, there is a tension between producing perceptually realistic images and maintaining quantitative scientific fidelity.
- Generalist vs. Specialist Models: While general-purpose foundation models show strong zero-shot capabilities, they often require domain-specific adaptation to match or exceed specialized medical models, and sometimes still fall short on rare clinical cases.
- In-Distribution Accuracy vs. OOD Separability: Aggressive fine-tuning of VLMs improves in-distribution accuracy but can compress the feature space, reducing the model's ability to detect out-of-distribution or anomalous samples.
- Textual Shortcuts vs. Visual Grounding: Medical VLMs often suffer from 'sycophancy' or rely on textual priors rather than actual visual evidence, leading to fluent but clinically incorrect reports.

## Open Questions

- How can we effectively balance the trade-off between in-distribution performance and out-of-distribution robustness in medical foundation models?
- What are the optimal strategies for integrating multi-scale, multi-modal data (e.g., histology, genomics, and clinical notes) without one modality dominating the learning process?
- How can we design evaluation metrics that accurately reflect clinical correctness and reasoning, moving beyond standard NLP metrics like BLEU or ROUGE for report generation?
- Can synthetic data generated by diffusion models fully replace the need for expensive, expert-annotated medical datasets without introducing hallucinated anatomical structures?

## Analysis Feed

### What To Emphasize

- The shift from simple classification/segmentation to complex, multi-step clinical reasoning and report generation.
- The expansion of computer vision into hard sciences (astrophysics, meteorology, quantum materials) under the CV4Science umbrella.
- The critical focus on AI safety, fairness, and the mitigation of hallucinations and sycophancy in clinical settings.

### Representative Examples

- MedCausalX for causal reasoning in VLMs.
- BHCast for astrophysics and CV4Science.
- HyperST and FEAST for spatial transcriptomics.
- FairLLaVA and MSafe for ethical and fair medical AI.
- RobustMedSAM for degradation-resilient segmentation.

### Risks Or Caveats

- The 'false reliability' of VLMs that rely on text patterns rather than visual evidence.
- The danger of synthetic data introducing anatomically implausible artifacts.
- The exacerbation of demographic biases if models are trained on imbalanced clinical cohorts without fairness constraints.

## Notable Evidence

- OctoMed achieves state-of-the-art performance among open-source models across diverse out-of-distribution medical benchmark tasks using structured reasoning traces. (`paper_abstract:00e07d782d986ce2f73bce8079fac24e04460b8b898f4d5ec068e62f3050ad38`)
- Tell2Adapt consistently outperforms existing approaches, achieving SOTA for a unified SFUDA framework in medical image segmentation across 22 anatomical targets. (`paper_abstract:056d04bc069190575554779de742e17d1b3dfccc9747eb340bff36ffbd5b15b7`)
- MedCausalX improves diagnostic consistency by +5.4 points and reduces hallucination by over 10 points by explicitly modeling causal reasoning chains. (`proceedings_paper:cvf_findings:cvf_b4ad901cd2e0ae7a2fab`)
- BHCast unlocks black hole plasma dynamics from a single blurry image with long-term forecasting, recovering physical properties like spin and inclination. (`paper_abstract:653be9ef3857575b3212b2acc0e97983a3cc460541e150b1903a286a2eb55641`)
- FairLLaVA mitigates group disparities in visual instruction tuning, reducing demographic disparity by 78% in chest CT diagnosis. (`workshop_paper:openaccess.thecvf.com/CVPR2026_workshops/AIMS:cvf_1989099dda0c91e3856b`)
- Medical VLMs can achieve perfect consistency by relying on text patterns rather than the input image, creating a false sense of reliability. (`workshop_paper:openaccess.thecvf.com/CVPR2026_workshops/Med-Reasoner:cvf_b80d0fd54b2c25529bd1`)
