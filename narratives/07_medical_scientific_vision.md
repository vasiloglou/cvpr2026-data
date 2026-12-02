# Medical, Biomedical, and Scientific Vision
Status: deep-narrative-v1

## Executive Summary

Medical and scientific vision at CVPR 2026 is undergoing a consequential shift from accuracy-centric model development toward safety-, grounding-, and workflow-centric evaluation. The strongest evidence in the source pack is not that medical vision-language models have crossed a deployment threshold, but the opposite: the reconciled Clinical Safety Index evaluation placed every tested model in a risky region, with no model classified as safe and a reported maximum score of 34/100. The central failure is a grounding–sycophancy tradeoff. Models that resist unsupported visual conclusions may become overly deferential to erroneous textual prompts, while models that resist prompt-induced agreement may hallucinate findings. This makes conventional aggregate accuracy an inadequate proxy for clinical reliability.

The technical response is diversification rather than convergence on a single foundation-model recipe. Causal medical VLMs, anatomy-grounded report generators, conformal uncertainty adaptation, retrieval-guided continual learning, concept bottlenecks, numerical encodings, and explicit out-of-distribution mechanisms all target different parts of the reliability problem. The clearest quantitative result in the pack comes from the work reconciled as MedCausalX: adaptive causal reasoning reportedly improves accuracy to 81.2% while reducing hallucination from 47.1% to 36.4%—a 10.7-point absolute reduction. This result supports the broader conference-level interpretation that longer or more fluent chain-of-thought is not sufficient; medical reasoning needs explicit grounding, causal structure, calibration, and mechanisms for handling conflicting evidence.

Medical segmentation is advancing along a parallel path. Instead of treating annotation scarcity as the only problem, the new work addresses class imbalance, noisy prompts, source-free domain shift, and heterogeneous anatomy. Divide, Conquer, and Aggregate uses asymmetric expert decoders for class-imbalanced semi-supervised segmentation; Simple-ViLMedSAM couples vision-language representations with SAM and simple textual prompts; SegMoTE introduces token-level expert routing; and saliency-guided prompt distillation targets clinically realistic prompt noise. Collectively, these papers recast adaptation as selective specialization: foundation models provide reusable priors, but clinical performance depends on routing, prompt interpretation, and domain-aware correction.

Beyond clinical imaging, scientific vision is moving from observation to simulation and intervention. COSMIC links microscopy and transcriptomics in both directions; flow-matching models predict morphology after cellular perturbation; TRIDENT is framed as an “AI Virtual Cell” spanning perturbation, RNA, and morphology; and programmable-biology work applies generative models to target-conditioned molecular design. Computational pathology, laboratory automation, astrophysical forecasting, and physics-informed reconstruction broaden the theme further. The unifying change is that vision is becoming part of an experimental system—not merely a classifier of existing images. That expansion raises the standard of evidence: scientific validity now depends on intervention fidelity, physical consistency, reproducibility, and prospective utility, not just held-out recognition scores.

## Key Findings

- **Current medical VLMs remain below a credible deployment threshold.** The reconciled Clinical Safety Index combines grounding, autonomy, and calibration through a geometric mean; no evaluated model reached the safe region, and the maximum reported score was 34/100. The associated grounding–sycophancy tradeoff shows why low hallucination alone does not establish safety. Source: reconciled CSI evidence, including `speech_transcript:yt-organizer-channels-20260917-caption_QSHQpBqMH5Y:segment:00001`.

- **Explicit causal reasoning produces one of the strongest reported reliability gains.** *When Models Learn to Ask Why: Adaptive Causal Reasoning for Trustworthy Medical Vision-Language Models*, reconciled under the MedCausalX name, reports 81.2% accuracy and a hallucination reduction from 47.1% to 36.4%. Source: `proceedings_paper:cvf_findings:cvf_b4ad901cd2e0ae7a2fab`.

- **Clinical grounding is becoming a multi-task problem.** CURE combines report generation with anatomy grounding and factual consistency; MEDIC-AD targets lesion localization, longitudinal symptom tracking, and visual explanation; *Vision-Language Models Encode Clinical Guidelines for Concept-Based Medical Reasoning* uses a concept-based framework to connect predictions to guideline-relevant concepts.

- **Segmentation research is shifting from generic adaptation to structured specialization.** *Divide, Conquer, and Aggregate* uses asymmetric expert decoders for class imbalance; *Simple-ViLMedSAM* integrates CLIP-like vision-language representations with SAM and an Implicit Pos-Prompter; SegMoTE uses token-level mixtures of experts; saliency-guided prompt distillation addresses noisy prompts.

- **Domain shift is being treated as an operational condition rather than an edge case.** Tell2Adapt addresses source-free unsupervised adaptation, while LATA applies label-free transductive adaptation to conformal uncertainty under domain shift and class imbalance. The supplied extracts establish the methods’ scope but do not provide enough benchmark detail for comparative ranking.

- **Medical video now has dedicated reasoning and optimization machinery.** SurgCoT supplies a chain-of-thought benchmark for surgical spatiotemporal reasoning, while MedGRPO applies multi-task reinforcement learning to heterogeneous medical video. A retained-object surgical challenge additionally illustrates how annotation policy and clinical reasoning become part of benchmark construction.

- **Three-dimensional reporting is entering the VLM agenda.** *Vision-Language Models for Automated 3D PET/CT Report Generation* extends report generation to volumetric oncology imaging, a setting where complete spatial coverage and lesion-level grounding are materially harder than single-image captioning.

- **Fairness, OOD detection, and quantitative reasoning are moving into model design.** Hyperbolic relational prompts target intersectional fairness; distance-consistent negative-text selection targets VLM OOD detection; RNED introduces rotary number encoding and decoding for clinical quantities such as lesion size; CC-VQA addresses conflict between visual evidence and external knowledge.

- **Computational pathology is confronting both biological structure and technical nuisance variation.** TopoSlot captures local morphology and global spatial organization in whole-slide images; language-mediated robust embedding generation targets histopathology batch effects; MDCS-MoAME combines pathological images and genomic profiles for survival prediction.

- **Biomedical vision is becoming generative and intervention-aware.** COSMIC learns mappings between microscopy and transcriptomics; workshop evidence describes flow-matching prediction of perturbation-induced morphology; TRIDENT models a perturbation-to-RNA-to-morphology pathway. These efforts move evaluation from recognition toward counterfactual and interventional fidelity.

- **Scientific vision increasingly closes the loop with experimentation.** Lab OS is presented as an AI/XR co-scientist for physical laboratories, while programmable-biology work uses generative models for target-conditioned proteins and drugs. The field-level opportunity is substantial, but laboratory validation remains the decisive standard.

## Detailed Analysis

### Safety evaluation exposes a structural VLM failure, not a marginal calibration issue

The most important development is the emergence of safety evaluation that separates several behaviors normally collapsed into one accuracy number. The Clinical Safety Index described in the reconciled evidence combines grounding, autonomy, and calibration using a geometric mean. This construction is significant: because a geometric mean penalizes a severe weakness in any constituent dimension, a model cannot compensate for poor visual grounding merely by being confident or linguistically consistent.

The resulting assessment is severe. No evaluated model reached the safe region, and the maximum reported CSI was 34/100. The associated analysis identifies a grounding–sycophancy tradeoff: some models reduce hallucination by following the prompt too readily, including when the prompt contains a false premise; others resist that influence but produce unsupported visual claims. The source pack uses Qwen3-VL and IDEFICS2 as contrasting examples of these failure profiles. The implication is that “agreement with the clinician” and “independence from the clinician” can both be unsafe if they are not conditioned on actual image evidence.

This reframes medical VLM evaluation. Standard visual question answering and report-generation metrics usually reward correspondence to a reference answer. They do not necessarily test whether the model changes its conclusion when a prompt becomes misleading, whether its explanation identifies decision-relevant anatomy, or whether confidence remains valid after scanner or population shift. The CSI framework therefore points toward adversarial prompt tests, visual-evidence ablations, calibration under domain shift, and explicit abstention as essential benchmark components.

The limitation is that the source pack does not expose the complete model cohort, case mix, confidence intervals, or clinical threshold-setting procedure for CSI. The 34/100 maximum is slide-worthy, but it should not be presented as a universal estimate of all medical VLM safety. It is better interpreted as decisive evidence that the evaluated generation of systems fails a multidimensional safety test—and that conventional leaderboards are not sufficient to certify clinical readiness.

### Causal, anatomical, and concept-based reasoning are replacing unconstrained explanation

The strongest corrective strategy is to constrain reasoning around medically meaningful structure. *When Models Learn to Ask Why: Adaptive Causal Reasoning for Trustworthy Medical Vision-Language Models* addresses a basic weakness of medical chain-of-thought: a fluent rationale can reproduce correlations without identifying whether an observed feature is causally related to pathology. The reconciled MedCausalX results report 81.2% accuracy and a reduction in hallucination from 47.1% to 36.4%. That is a 10.7-point absolute reduction, or approximately 23% relative to the original hallucination rate.

The result matters because it suggests that reliability gains are not merely a consequence of generating more intermediate text. Adaptive causal reasoning changes what evidence the model is asked to represent and interrogate. Related workshop evidence on DARC and the CEXcon dataset targets confounders such as surgical clips in chest radiographs. Such artifacts can be highly predictive in retrospective data while being clinically incidental. Counterfactual or confounder-aware training is intended to force the model to distinguish actual disease evidence from acquisition or treatment correlates.

Other papers operationalize structure differently. CURE uses curriculum-guided multi-task training to connect report generation, anatomical grounding, and factual consistency. MEDIC-AD moves beyond a single diagnosis toward lesion detection, longitudinal symptom tracking, and visual explainability. *Vision-Language Models Encode Clinical Guidelines for Concept-Based Medical Reasoning* uses concept bottlenecks to expose intermediate clinical concepts and examine their relationship to guidelines. RNED addresses another underappreciated weakness—numerical prediction—through dedicated number encoding and decoding rather than assuming ordinary language tokens will support reliable lesion measurement or quantitative estimation.

These approaches should not be conflated. Causal reasoning addresses confounding; anatomy grounding addresses spatial attribution; concept bottlenecks address interpretability and guideline alignment; numerical encodings address quantitative representation. A clinically credible system may need all four. Moreover, none automatically establishes that a generated rationale is faithful to the model’s actual computation. Future benchmarks need intervention-based tests—for example, masking a cited lesion or changing a confounder—to determine whether the explanation tracks the decision mechanism.

### Foundation-model segmentation is becoming an expert-routing and prompt-reliability problem

The segmentation papers show that medical adaptation is no longer framed simply as fine-tuning a generic encoder on a small labeled dataset. *Divide, Conquer, and Aggregate: Asymmetric Experts for Class-Imbalanced Semi-Supervised Medical Image Segmentation* starts from the observation that methods developed on few-class datasets degrade in imbalanced multi-organ settings. Its response is to divide the problem among asymmetric expert decoders and aggregate their outputs. The architectural premise is that rare and common structures should not be forced through identical optimization dynamics.

*Simple-ViLMedSAM* takes a complementary route. It integrates vision-language representations with SAM, uses simple text prompts, and introduces an Implicit Pos-Prompter to obtain positive spatial guidance. The full-read summary identifies both zero-shot and few-shot operation as target settings. Here, language is not merely an output modality: it becomes a mechanism for specifying anatomical or pathological targets without requiring a manual point or box for every case.

SegMoTE introduces token-level mixture-of-experts adaptation, allowing different image tokens to be routed through specialized components. Saliency-guided prompt distillation addresses a different clinical reality: prompts are often imprecise, inconsistent, or noisy. Instead of evaluating SAM-style systems only with clean synthetic boxes and points, it distills more robust guidance using saliency. Tell2Adapt extends the adaptation problem to source-free unsupervised domain adaptation, where the original source data cannot be revisited—an important constraint when privacy, governance, or data retention rules prevent centralized retraining.

These methods collectively argue for modular specialization around a shared foundation model. The advantage is efficiency: task-, region-, or class-specific expertise can be added without retraining an entire model. The risk is fragmentation. Expert routing can fail silently on rare anatomies; language prompts can introduce semantic ambiguity; source-free adaptation can reinforce incorrect pseudo-labels; and prompt robustness on one degradation pattern does not imply robustness to a new scanner or protocol.

The selected extracts do not provide enough common benchmark results to declare a winner among these methods. Follow-up comparison should normalize annotation budget, organ-frequency distribution, prompt corruption, external-site testing, and inference cost. Dice or IoU on a single internal dataset would not resolve the actual clinical question.

### Medical video and volumetric imaging require temporal and spatial completeness

Medical video exposes failure modes that static-image VLMs can avoid. In surgical footage, the model must identify instruments and anatomy while tracking events, phase transitions, and causal sequences across time. SurgCoT responds by constructing a chain-of-thought benchmark specifically for spatiotemporal surgical reasoning. Its significance is less the use of chain-of-thought itself than the creation of a benchmark in which the intermediate sequence can be inspected against evolving visual evidence.

MedGRPO approaches the same domain as an optimization problem. It applies multi-task reinforcement learning to heterogeneous medical video, where spatial precision, temporal reasoning, and clinical semantics must be learned jointly. The retained-object surgical data-science challenge in the transcript evidence provides a useful practical counterpoint: benchmark validity depends on how uncertain events are annotated, how clinical context is represented, and whether the ground truth reflects what is visually observable rather than what was discovered later in the workflow.

Efficiency is also a central constraint. *Attend Before Attention* proposes autoregressive gazing to reduce unnecessary video processing by selecting where to attend before applying expensive attention over all tokens. Although this is not exclusively medical, it is relevant to long procedures and longitudinal studies, where exhaustive frame-token processing can dominate latency and cost. Selective attention, however, creates a safety risk if an early gaze decision discards a brief but clinically decisive event.

The volumetric analogue appears in *Vision-Language Models for Automated 3D PET/CT Report Generation*. PET/CT reporting requires fusion of metabolic and anatomical evidence across an entire volume. A model can produce a plausible narrative while omitting a small distant lesion, confusing physiological uptake with disease, or failing to maintain consistency across slices and modalities. Evaluation must therefore include lesion coverage, cross-modal localization, quantitative fidelity, and report-level correctness—not only text similarity.

SurgCoT, MedGRPO, PET/CT report generation, and MEDIC-AD collectively point toward longitudinal clinical intelligence. Yet they also expand the error surface. Temporal rationales are not automatically faithful, frame selection can obscure omissions, and report fluency can hide incomplete spatial coverage. Deployment-oriented research should preserve auditable links from each claim to the relevant frame, slice, region, and time point.

### Generalist medical models are becoming systems of data, memory, tools, and safeguards

Several papers suggest that the next generalist medical model will be a system rather than a single pretrained network. OctoMed emphasizes data recipes and curation for multimodal medical reasoning. CheXmix proposes unified generative pretraining for medical vision-language models. *Forging a Dynamic Memory* adds retrieval-guided continual learning so a generalist model can acquire new information while limiting catastrophic forgetting. *Scaling Agentic Reinforcement Learning for Tool-Integrated Reasoning in VLMs* extends the model outward to tools rather than assuming all reasoning must reside in fixed parameters.

This system view creates new control points. Retrieval can attach provenance to a claim; tools can perform quantitative analysis or database lookup; continual learning can incorporate new protocols; and generative pretraining can unify tasks. It also creates new failure paths. Retrieved evidence can be stale or mismatched, tool selection can be wrong, and continual updates can alter behavior on previously validated tasks. Clinical governance must consequently move from one-time model validation toward versioned system validation.

The safety-focused papers provide complementary safeguards. Hyperbolic relational prompts model intersectional relations for fairness rather than evaluating demographic attributes only one at a time. InterNeg studies how negative texts should be selected to preserve distance consistency in OOD detection. CC-VQA addresses conflicts between visual and external knowledge. LATA adapts conformal uncertainty predictions under domain shift without relying on labeled target data, while BiomedCCPL uses causal conditional prompt learning to reduce confounding in biomedical VLM adaptation.

The field-level lesson is that scale does not eliminate operational uncertainty. A larger backbone cannot by itself solve stale knowledge, distribution shift, demographic interactions, numerical weakness, or prompt conflict. The stronger architecture is a layered one: curated data, grounded perception, explicit concepts or causes, calibrated uncertainty, retrieval and tools, and a policy for abstention or human review.

### Biomedical and scientific vision is moving from representation learning to executable models of nature

In computational pathology, the core problem is no longer only patch classification. Whole-slide images contain gigapixel-scale morphology whose meaning depends on spatial organization. TopoSlot is described as combining local features with global topological structure for diagnostic and prognostic analysis. MDCS-MoAME integrates whole-slide pathology with genomic profiles for cancer survival prediction using multi-directional scanning, Mamba components, and mixtures of attention and experts. Language-mediated robust embedding generation addresses batch effects—technical variation that can dominate biological signal across staining, preparation, or institutional pipelines.

The biomedical generative work goes further by treating images as one view of an underlying biological state. COSMIC learns to generate transcriptomic data from microscopy images and microscopy from transcriptomics, providing a model of the relationship between cellular morphology and gene expression. Separate workshop evidence describes a flow-matching model that predicts morphology after a perturbation. TRIDENT is reconciled as modeling the complete perturbation-to-RNA-to-morphology pathway and is presented under the “AI Virtual Cell” framing.

This changes what constitutes success. A discriminative model is rewarded for assigning the right label to an existing cell image. A virtual-cell model must predict how the cell changes under an intervention, preserve biological heterogeneity, and generalize to unseen perturbations or combinations. Image-quality metrics such as FID may be useful, but they are not sufficient: a visually plausible generated cell may still express the wrong phenotype or violate a known biological mechanism. Evaluation should include gene-level consistency, perturbation ranking, pathway recovery, out-of-distribution interventions, and prospective wet-lab confirmation.

Scientific vision also extends beyond biomedicine. The source pack includes physics-informed work on black-hole plasma dynamics and solar reconstruction, compact attenuation modeling with 3D Gaussians for cone-beam CT artifact reduction, and Fluoclip for stain-aware fluorescence-microscopy focus assessment. Lab OS places vision and agents inside the physical laboratory as an XR co-scientist, while the programmable-biology keynote evidence describes diffusion-based molecular generation conditioned on target structures.

The common principle is that the model participates in a scientific loop: observe, infer, propose, simulate, and eventually test. That is a larger ambition than benchmark recognition, but it makes reproducibility and external validation non-negotiable. The most credible scientific-vision systems will be those that expose uncertainty, preserve physical or biological constraints, and generate hypotheses that survive independent experiments.

## Slide Brief

1. **Medical VLMs are not deployment-ready**
- CSI evaluates grounding, autonomy, and calibration.
- No tested model reached “safe”; reported maximum was 34/100.
- Visual: grounding–sycophancy quadrant rather than a conventional accuracy leaderboard.

2. **The field is moving from fluent reasoning to constrained reasoning**
- MedCausalX: hallucination falls from 47.1% to 36.4%; accuracy reaches 81.2%.
- Pair with CURE anatomy grounding, guideline-based concepts, and RNED quantitative reasoning.
- Message: chain-of-thought needs causal, spatial, and numerical anchors.

3. **Medical segmentation becomes modular and expert-driven**
- DCA for class imbalance; Simple-ViLMedSAM for text-prompted segmentation.
- SegMoTE for token-level routing; prompt distillation for noisy clinical inputs.
- Message: the foundation model is the substrate, not the finished clinical system.

4. **From reports to longitudinal and spatiotemporal intelligence**
- SurgCoT and MedGRPO for surgical video.
- MEDIC-AD for lesion tracking; VLMs for 3D PET/CT reporting.
- Message: every generated claim should link to a frame, slice, region, and time.

5. **AI Virtual Cells expand vision from observation to intervention**
- COSMIC connects microscopy and transcriptomics.
- TRIDENT and flow matching model perturbation-induced biological change.
- Extend the story to programmable biology, computational pathology, and Lab OS.

## References And Sources

### Principal papers and artifacts

- **When Models Learn to Ask Why: Adaptive Causal Reasoning for Trustworthy Medical Vision-Language Models**
Extraction ID: `proceedings_paper:cvf_findings:cvf_b4ad901cd2e0ae7a2fab`
Local artifact: `storage/papers/proceedings/cvf_findings/cvf_b4ad901cd2e0ae7a2fab.pdf`

- **Divide, Conquer, and Aggregate: Asymmetric Experts for Class-Imbalanced Semi-Supervised Medical Image Segmentation**
Extraction ID: `paper:a866b2a12f156fbb18ffdd9787640e64aa6f0730519790af7cda77907795fda9`
Local artifact: `storage/download-corpus/artifacts/paper_pdf/a866b2a12f156fbb18ffdd9787640e64aa6f0730519790af7cda77907795fda9.pdf`
Project resource present in source: <https://github.com/PHPJava666/DCA>

- **Simple-ViLMedSAM: Simple Text Prompts Meet Vision-Language Models for Medical Image Segmentation**
Extraction ID: `paper:f281131037326dc38d6cd77aa4f290a122767f9c2cebbdf721aa7eb29b0d0d01`
Local artifact: `storage/download-corpus/artifacts/paper_pdf/f281131037326dc38d6cd77aa4f290a122767f9c2cebbdf721aa7eb29b0d0d01.pdf`

- **SurgCoT: Advancing Spatiotemporal Reasoning in Surgical Videos through a Chain-of-Thought Benchmark**
Extraction ID: `paper:bdf038557b18cf140128d54c053fe8ac0cb46a11503b0e5f62bc0c90775a6eb4`
Local artifact: `storage/download-corpus/artifacts/paper_pdf/bdf038557b18cf140128d54c053fe8ac0cb46a11503b0e5f62bc0c90775a6eb4.pdf`

- **MedGRPO: Multi-Task Reinforcement Learning for Heterogeneous Medical Video Understanding**
Extraction ID: `paper:28e2941c4dca87b2804108d43502c72844c40adffc7c72522e34a97229e1cd93`
Local artifact: `storage/download-corpus/artifacts/paper_pdf/28e2941c4dca87b2804108d43502c72844c40adffc7c72522e34a97229e1cd93.pdf`

- **Vision-Language Models for Automated 3D PET/CT Report Generation**
Extraction ID: `proceedings_paper:cvf_findings:cvf_eeb4d492150851187235`
Local artifact: `storage/papers/proceedings/cvf_findings/cvf_eeb4d492150851187235.pdf`

- **Vision-Language Models Encode Clinical Guidelines for Concept-Based Medical Reasoning**
Extraction ID: `proceedings_paper:cvf_findings:cvf_f356797c131a87b7fbfe`
Local artifact: `storage/papers/proceedings/cvf_findings/cvf_f356797c131a87b7fbfe.pdf`

- **RNED: Rotary Number Encoding and Decoding for Medical VLMs**
Extraction ID: `paper:0c4647e2f4909192d90693d47f85d8836fcd6d6ba25865c9e44b24e7e9358e9e`
Local artifact: `storage/download-corpus/artifacts/paper_pdf/0c4647e2f4909192d90693d47f85d8836fcd6d6ba25865c9e44b24e7e9358e9e.pdf`

- **Forging a Dynamic Memory: Retrieval-Guided Continual Learning for Generalist Medical Foundation Models**
Extraction ID: `paper:0d774308424cd1ccb6d3f59b427146e3fac446cfd7cd5c6ac71dc58846431e7a`
Local artifact: `storage/download-corpus/artifacts/paper_pdf/0d774308424cd1ccb6d3f59b427146e3fac446cfd7cd5c6ac71dc58846431e7a.pdf`

- **OctoMed: Data Recipes for State-of-the-Art Multimodal Medical Reasoning**
Extraction ID: `paper:00e07d782d986ce2f73bce8079fac24e04460b8b898f4d5ec068e62f3050ad38`
Local artifact: `storage/download-corpus/artifacts/paper_pdf/00e07d782d986ce2f73bce8079fac24e04460b8b898f4d5ec068e62f3050ad38.pdf`

- **CheXmix: Unified Generative Pretraining for Vision Language Models in Medical Imaging**
Extraction ID: `proceedings_paper:cvf_findings:cvf_a384652cb76f0dafe7cd`
Local artifact: `storage/papers/proceedings/cvf_findings/cvf_a384652cb76f0dafe7cd.pdf`

- **Hyperbolic Relational Prompts for Intersectional Fairness in Medical VLMs**
Extraction ID: `paper:b43e42afc95b296715e99af5e2b8bc0afdfabc95883b707fd27981de32cd4b32`
Local artifact: `storage/download-corpus/artifacts/paper_pdf/b43e42afc95b296715e99af5e2b8bc0afdfabc95883b707fd27981de32cd4b32.pdf`

- **Mind the Way You Select Negative Texts: Pursuing the Distance Consistency in OOD Detection with VLMs**
Extraction ID: `paper:aaef09c6d7c3c295a5407e9cfb0d9ab04b1ee7481b12f5b9ffab11677f982a7a`
Local artifact: `storage/download-corpus/artifacts/paper_pdf/aaef09c6d7c3c295a5407e9cfb0d9ab04b1ee7481b12f5b9ffab11677f982a7a.pdf`

- **Mitigating Batch Effects in Histopathology via Language-Mediated Robust Embedding Generation**
Extraction ID: `proceedings_paper:cvf_findings:cvf_b7ebb0f07062037f0834`
Local artifact: `storage/papers/proceedings/cvf_findings/cvf_b7ebb0f07062037f0834.pdf`

### Talk and transcript evidence

- **Multimodal Generative Models for Biomedical Discovery**, Serena Young Levy
Extraction ID: `event_media_caption:3yHWeFwZ5NE:segment:00068`
Caption source: `storage/download-corpus/event-media/captions/3yHWeFwZ5NE.en.vtt`

- **Multimodal Generative Modeling of Cellular Complexity**, Maria Brick
Extraction ID: `event_media_caption:-s6XvBVlRUU:segment:00006`
Caption source: `storage/download-corpus/event-media/captions/-s6XvBVlRUU.en.vtt`

- **Programmable Biology: Generative AI for Molecular Design**, Simon Cole
Extraction ID: `event_media_caption:r7-caption-recovery:bG9HsN4cx7w:segment:00012`
Caption source: `storage/transcription-ocr/cvpr2026/r7-caption-recovery/captions/bG9HsN4cx7w.en.vtt`

- **Medic: Towards Medical Vision Language Models Clinical Intelligence**
Extraction ID: `event_media_caption:yt-organizer-channels-20260917-caption:w53pVA7ubvU:segment:00060`
Transcript source: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/w53pVA7ubvU.json`

- **A Surgical Data Science Challenge for Detecting Retained Objects**
Extraction ID: `event_media_caption:yt-organizer-channels-20260917-caption:TDKMkOUM2e0:segment:00019`
Transcript source: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/TDKMkOUM2e0.json`

- **Fluoclip fluorescence-microscopy focus assessment**
Extraction ID: `event_media_caption:28aVZ3YTohU:segment:00000`
Caption source: `storage/download-corpus/event-media/captions/28aVZ3YTohU.en.vtt`

- **TopoSlot histopathology presentation**
Extraction ID: `event_media_caption:r6-asr-fallback:mHcOtbHK-Xc:segment:00000`
Transcript source: `storage/transcription-ocr/evidence-lanes/r6-asr-fallback/transcripts/mHcOtbHK-Xc.txt`

### Research and synthesis records

- Research ID: `cvpr2026-live-production:07_medical_scientific_vision:490b4ce9608d`
- Query plan: `analysis/provenance/query_plans/07_medical_scientific_vision.json`
- Topic reconciliation:
- `analysis/topic_reconciliations/07_medical_scientific_vision.md`
- `analysis/topic_reconciliations/07_medical_scientific_vision.json`
- Paper summary: `analysis/exhaustive_summaries/07_medical_scientific_vision__papers.md`
- Transcript summary: `analysis/exhaustive_summaries/07_medical_scientific_vision__transcripts.md`
- Full-read topic extraction: `storage/extractions/cvpr2026-live-production/llm-full-read/by-topic/07_medical_scientific_vision.json`
- Full-read receipt: `storage/workflow-runs/cvpr2026-live-production/14A-llm-full-read-extraction-receipt.json`
- Matched-paper research:
`<redacted:home_path>/github-repos/neurips-foundation-conf-pipeline-cvpr2026/conferences/cvpr2026/storage/paper-matching/cvpr2026-live-production/07_medical_scientific_vision/paper_gpt_researcher_findings.md`

Relevant matched background includes *BiomedCLIP*, *PMC-VQA*, *MedCLIP*, *A Generalist Vision–Language Foundation Model for Diverse Biomedical Tasks*, *Medical SAM Adapter*, *Large-Vocabulary Segmentation for Medical Images with Text Prompts*, *Step-CoT*, and *RateScore*. Their supplied matched-paper records contain identifiers but no populated URLs.

## Cross-References

- **Medical VLM deployment and the grounding–sycophancy tradeoff**
- `analysis/deep_dive_topics/07_medical_scientific_vision__dd01_how_are_medical_vlms_being__global.md`
- `analysis/deep_dive_topics/07_medical_scientific_vision__dd01_how_are_medical_vlms_being__heuristic.md`

- **Causal inference, confounding, and trustworthy medical reasoning**
- `analysis/deep_dive_topics/07_medical_scientific_vision__dd02_how_is_causal_inference_and__global.md`
- `analysis/deep_dive_topics/07_medical_scientific_vision__dd02_how_is_causal_inference_and__heuristic.md`

- **Computational pathology and spatial transcriptomics**
- `analysis/deep_dive_topics/07_medical_scientific_vision__dd03_how_is_computational_pathol__global.md`
- `analysis/deep_dive_topics/07_medical_scientific_vision__dd03_how_is_computational_pathol__heuristic.md`

- **Medical-model failure modes, domain shift, and missing modalities**
- `analysis/deep_dive_topics/07_medical_scientific_vision__dd04_what_are_the_failure_modes__global.md`
- `analysis/deep_dive_topics/07_medical_scientific_vision__dd04_what_are_the_failure_modes__heuristic.md`

- **CV4Science, physics-informed vision, and laboratory agents**
- `analysis/deep_dive_topics/07_medical_scientific_vision__dd05_how_is_cv4science_using_phy__global.md`
- `analysis/deep_dive_topics/07_medical_scientific_vision__dd05_how_is_cv4science_using_phy__heuristic.md`

- Related visible workshop themes:
- *Multimodal Foundation Models for Biomedicine: Challenges and Opportunities*
- *CV4Science: Using Computer Vision for the Sciences*
- *Sense of Space: Multi-Sensory Modeling for Embodied Intelligence*
- Programmable biology and molecular design
- Efficient and scalable video understanding
- Agentic reasoning and physical laboratory automation

## Recommendations

1. **Lead the conference narrative with safety rather than model scale.** The CSI result and grounding–sycophancy tradeoff provide a stronger organizing thesis than another list of medical VLM benchmarks.

2. **Present causal reasoning as one layer of a broader assurance stack.** Pair MedCausalX with anatomy grounding, concept bottlenecks, calibrated uncertainty, OOD detection, quantitative encodings, and abstention. Avoid implying that causal chain-of-thought alone makes a system clinically safe.

3. **Require external-site and adversarial-prompt evaluation for medical VLM claims.** Evaluation should include scanner and institution shifts, misleading textual premises, visual-evidence removal, subgroup intersections, and cases in which the correct behavior is to abstain.

4. **For segmentation, compare adaptation methods under matched operational budgets.** Control annotation volume, class imbalance, prompt quality, external-domain shift, inference latency, and expert-routing overhead. Do not compare methods only through their best reported internal Dice scores.

5. **Make claim-to-evidence traceability a central product requirement.** Reports and answers should link findings to anatomy, slices, frames, and time points. This is especially important for 3D PET/CT, surgical video, and longitudinal symptom tracking.

6. **Treat continual learning and agentic tools as regulated system changes.** Retrieval indexes, tools, prompts, and memory updates should be versioned and revalidated, not treated as implementation details outside the model’s safety case.

7. **Evaluate virtual-cell systems biologically, not just perceptually.** Prioritize perturbation recovery, gene-expression consistency, pathway fidelity, unseen-intervention generalization, and prospective wet-lab validation over image realism alone.

8. **Use computational pathology as a stress test for generalization.** Batch effects, gigapixel context, spatial topology, and multimodal genomic integration expose weaknesses that ordinary image-classification benchmarks often conceal.

9. **Keep unsupported headline metrics out of the deck.** The supplied reconciliation explicitly marks the claimed “FairLLaVA 78% disparity reduction” and “MedCausalX +5.4 consistency” as unverified. They should not be repeated without primary-source confirmation.

10. **Prioritize full-paper review of CURE, LATA, MEDIC-AD, SurgCoT, MedGRPO, TRIDENT, and the CSI benchmark.** These works jointly define the most decision-relevant themes: grounded reporting, calibrated uncertainty, longitudinal intelligence, temporal reasoning, generative biology, and safety evaluation.

## Questions For Further Investigation

- What models, modalities, clinical tasks, and safety thresholds were used in the CSI evaluation, and how stable is the 34/100 maximum across institutions and prompt formulations?

- Does the grounding–sycophancy tradeoff persist when prompts are authored by clinicians rather than generated adversarially, and can calibrated abstention escape the tradeoff?

- Are MedCausalX explanations causally faithful under image interventions, or do they primarily improve answer-level behavior?

- How does DARC perform when confounders are subtle, distributed, or causally entangled with treatment history rather than represented by obvious artifacts such as surgical clips?

- Do CURE and MEDIC-AD retain grounding and factual consistency on external hospitals, longitudinal studies, and rare findings?

- How does LATA’s label-free transductive calibration behave under severe class-prior shift, small target batches, or the arrival of previously unseen diseases?

- Which segmentation strategy—class-specific experts, token-level routing, language prompting, or source-free adaptation—offers the best robustness per labeled case and per unit of compute?

- Are SurgCoT rationales temporally grounded and clinically necessary, or can models obtain benchmark credit through plausible but post hoc explanations?

- How are omissions measured in 3D PET/CT reporting, especially for small, distant, or cross-modally ambiguous lesions?

- Can RNED improve numerical accuracy without degrading linguistic generation or introducing discontinuities around clinically important thresholds?

- Do intersectional-fairness methods generalize to combinations of demographic and clinical attributes absent from training, and are improvements preserved after domain adaptation?

- What biological validation supports COSMIC and TRIDENT beyond image-level similarity? In particular, how well do they predict unseen perturbations and recover pathway-level effects?

- Can pathology batch-effect mitigation remove technical nuisance variation without suppressing genuine site- or population-linked biology?

- What independent laboratory evidence supports Lab OS and programmable-biology workflows, and how are failed experiments represented in training and evaluation?

- Several selected abstracts do not expose numerical benchmark tables in the supplied pack. Full-paper verification is still needed before making comparative performance claims for Tell2Adapt, SegMoTE, CheXmix, OctoMed, PET/CT report generation, and the pathology methods.
