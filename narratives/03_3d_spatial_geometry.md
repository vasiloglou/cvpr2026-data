# 3D Reconstruction, Geometry, and Spatial Intelligence
Status: deep-narrative-v1

## Executive Summary

The conference evidence indicates a structural transition in 3D vision: reconstruction is moving from a pipeline dominated by structure-from-motion, camera calibration, and per-scene optimization toward feed-forward models that predict pose, depth, geometry, and renderable primitives jointly. Systems such as **CUPID**, **CARVE**, **TokenGS**, and the conference-discussed **VGGT** and **D4RT** exemplify this direction. Their advantage is not merely lower latency; they change reconstruction from a bespoke optimization procedure into a reusable learned capability. Yet the source synthesis also identifies a persistent fidelity gap. Feed-forward systems remain vulnerable to high-frequency detail loss, weak outlier rejection, and failures on large or unbounded scenes, making hybrid learned-and-optimized pipelines more credible than a wholesale abandonment of geometric refinement.

At the representation level, **3D Gaussian Splatting (3DGS)** has become the field’s main experimental substrate, but its role is expanding far beyond static novel-view synthesis. The selected work uses Gaussian representations for online reconstruction, active view planning, open-vocabulary semantics, dynamic scenes, articulated objects, adverse illumination, and embodied simulation. At the same time, papers such as **GauSDF** and **Hermite Radial Basis Function for Surface Reconstruction via Differentiable Rendering** expose a central weakness: excellent rendering does not guarantee an accurate surface, particularly around thin structures, discontinuities, and sharp geometry. The field is therefore adding signed-distance information, surface-oriented primitives, part structure, temporal lifespans, and explicit planning rather than treating unconstrained Gaussians as a complete geometric solution.

A second, more consequential finding is that semantic breadth should not be confused with spatial intelligence. **GeoGuide**, **ExtrinSplat**, **SemLT3D**, and **GeoSAM2** show productive ways to transfer open-vocabulary or image-derived semantics into 3D while preserving geometric organization. However, the diagnostic evidence summarized around **ViewDiag**, **Real-3DQA**, and **Beyond Recognition** finds that contemporary vision-language models can remain insensitive to changed visual evidence, depend on linguistic or 2D shortcuts, and fail allocentric reasoning or perspective taking. In other words, labeling arbitrary objects in a reconstructed scene is progressing faster than metric reasoning about where those objects are, how viewpoints transform, and how the scene can be acted upon.

The practical frontier is consequently shifting from photorealistic reconstruction to trustworthy spatial systems. Dynamic methods such as **MoVieS**, **SharpTimeGS**, **MSCD-GS**, **Part²GS**, and **Particulate** address time, motion, and articulation; **OnlineX** and **PlanGS** connect reconstruction to continual acquisition and view planning; and **RF4D**, the Giraffe talk, low-light methods, polarization priors, and evidential radiance fields address conditions in which RGB-only assumptions fail. The field-level implication is that future differentiation will come less from another isolated rendering gain and more from combining geometric fidelity, temporal persistence, semantic grounding, uncertainty, sensing robustness, and downstream task validity in a single system.

## Key Findings

- **Feed-forward reconstruction is becoming the default research direction, but not yet a complete replacement for geometric optimization.** **CUPID** jointly models canonical objects and camera poses through a two-stage flow-based design; **CARVE** targets single-frame accuracy and cross-frame consistency; and **TokenGS** decouples Gaussian prediction from individual pixels using learned tokens. The reconciliation nevertheless identifies high-frequency detail, outlier rejection, and unbounded-scene scale as unresolved limitations.
Sources: `paper:7546dd0c3d47c66f4119f2b59ff10b6b243e21319ead5f374d832eb3172572d8`, `paper_abstract:655c013e229c3e56b6ed1e380621db0db989848ed157ab544c422eb61b359701`, `paper_abstract:d64738868cd8ea31d194c47495d4cc3e5c783947a4c267b416d41fc114770c09`.

- **Camera pose remains part of the reconstruction problem rather than a solved preprocessing step.** **CUPID** estimates pose from generated coarse structure and 2D–3D correspondences, while the **Energy GS** talk describes image-energy-guided pose alignment with redesigned gradient flow for RGB-only Gaussian reconstruction. This convergence suggests that learned reconstruction systems still need explicit mechanisms for geometric alignment.
Sources: **CUPID**; `event_media_caption:yt-organizer-channels-20260917-caption:HGlyA8DCPKU:segment:00003`.

- **The field is separating rendering quality from geometric quality.** **GauSDF** embeds signed-distance information into Gaussian surfels to address thin and sharp structures, while the Hermite radial-basis-function work reconstructs surfaces through differentiable rendering. These approaches respond directly to the fact that a representation optimized for photometric synthesis may not yield a stable or metrically useful surface.
Sources: `proceedings_paper:cvf_findings:cvf_645669f669465f43db13`, `paper:ff6c9d1aecac2f029c3fc1d1d156c874530983dbec003913e775ef281e77c3de`.

- **3DGS is evolving into an online and active representation.** **OnlineX** applies active-to-stable state evolution to online reconstruction and understanding, while **PlanGS** combines Gaussian reconstruction with real-time view planning. The representation is therefore becoming part of an acquisition loop rather than merely the output of one.
Sources: `proceedings_paper:cvf_findings:cvf_68a1d5950e7c52956341`, `proceedings_paper:cvf_findings:cvf_8ca907197109cc17c3d6`.

- **Dynamic reconstruction is shifting from unconstrained deformation toward structured time and articulation.** **SharpTimeGS** modulates Gaussian lifespans for sharper, more stable dynamic reconstruction; **MoVieS** predicts pixel-aligned dynamic Gaussians in a feed-forward system whose title reports one-second reconstruction; **Part²GS** makes articulated parts explicit; and **Particulate** infers revolute and prismatic structure from a static mesh in a single feed-forward pass.
Sources: `paper:dbd282166bbe9c0ee9ee2db711e35e1b01d71967089bfcf4227bb0c045470dc3`, `paper:499cdc931b8a37a4fcc1911a6bfa256d396f459c0f5832fa72937ebe444b8583`, `paper:352c139ad88004233b48d9ec1d62c97f739a3983023dd10162268ce7cf5a915b`, `paper:1706fd5cf06a4deb9594f17706a2082c0bfab87745a850e95d53e41c428e6d3f`.

- **Open-vocabulary semantics increasingly depends on restoring geometry lost during 2D-to-3D transfer.** **GeoGuide** introduces hierarchical geometric guidance to correct inconsistencies in 2D-to-3D distillation; **ExtrinSplat** decouples semantic learning from scene geometry; and **SemLT3D** uses semantic alignment and expert distillation for long-tailed camera-only 3D detection.
Sources: `paper:f74c5ed12224c21f5c3286c99b446919d08b74aeb1768f21d9c88d99eb63495b`, `paper:c05a21f1f38fcd2421f709b0b2512fdbc6a95e57842388903dd9afa839850719`, `paper:283312251a6396154ff001d807fb3f853b0efb903c096a9c6ceaa216a55b06a4`.

- **Open-vocabulary recognition is not evidence of genuine 3D metric reasoning.** The source reconciliation reports that **ViewDiag**, **Real-3DQA**, and **Beyond Recognition** expose evidence insensitivity, linguistic shortcuts, egocentric bias, and failures in viewpoint reasoning. Aggregate multimodal benchmark performance can therefore overstate spatial competence.

- **Robust reconstruction increasingly requires sensors and appearance models beyond conventional RGB.** **RF4D** uses radar-derived neural fields for outdoor dynamic scenes under adverse conditions; the **Giraffe** talk aligns a radar signed-distance representation with vision-derived depth; and **Disco-GS**, **L²DGS**, polarization-guided reconstruction, and physically inspired HDR splatting separately challenge assumptions of stable, well-lit, achromatic capture.
Sources: `paper:211f679bb784d58956fd1890c6ff8b6a50d5031f7999c6d915c629a09602cc32`, `event_media_caption:yt-organizer-channels-20260917-caption:iNh4LRrXfsc:segment:00065`, `paper:ccda5f567ea4daf5b732703478ff584e39fd05230936d3c877b6f2d725b64129`, `paper:58861c97e10acfe32da820084a205ae82a964773b805c198df7e692bc1f1538e`.

- **Uncertainty is becoming a first-class requirement for deployment.** **Evidential Neural Radiance Fields** explicitly targets the separation of uncertainty sources rather than returning only a photometrically plausible reconstruction. This is essential when reconstructed geometry feeds navigation, inspection, or safety-critical decisions.
Source: `paper:f2dd861ba6a46d2a7aca15ec4ed78070832f2d7b22fe84892873ef952836b10a`.

## Detailed Analysis

### Feed-Forward Reconstruction Is Recasting Geometry as a Learned Prior

Classical reconstruction separates feature matching, camera estimation, triangulation, dense correspondence, and surface recovery. The emerging architecture learns several of these operations jointly. **CUPID: Generative 3D Reconstruction via Joint Object and Pose Modeling** is illustrative: instead of assuming a known camera, its two-stage flow-based model first generates coarse 3D structure and 2D–3D correspondences, then uses those correspondences to estimate pose. Its important contribution is conceptual as much as architectural. Object shape and viewpoint are treated as coupled latent variables, so pose uncertainty is incorporated into the generative reconstruction process rather than delegated to external calibration.

The broader evidence reinforces this coupling. **CARVE**, summarized in the full-read extraction as a feed-forward model for 3D visual geometry estimation, uses architectural and loss-design changes to improve both single-frame accuracy and cross-frame consistency. **SPE-MVS** combines spatial position encoding with monocular depth priors to strengthen multi-view stereo in difficult regions. **TokenGS** moves feed-forward Gaussian prediction away from a rigid one-pixel-to-one-primitive relationship by introducing learned tokens, allowing the representation to be regularized at a level better aligned with scene structure. The **Energy GS** talk reaches a similar conclusion from the optimization side: RGB-only Gaussian reconstruction still benefits from a redesigned pose-gradient path and image-energy-guided alignment.

The reported result across these systems is rapid inference and more integrated pose-and-geometry estimation. The conference synthesis treats **VGGT** and **D4RT** as prominent signals of this shift, and one conference-summary transcript identifies D4RT as a best-paper highlight. The local evidence, however, does not include the corresponding full paper records or quantitative tables for those systems. The defensible claim is therefore directional: feed-forward global pose, depth, and dynamic reconstruction have become central, not that they have universally surpassed optimized geometry pipelines.

The benchmark interpretation is equally important. The reconciliation identifies large-scale, unbounded settings such as **LaMAR** as stress cases where purely feed-forward models remain weak. The failure modes are not only mean reconstruction error; they include outlier sensitivity, poor recovery of high-frequency detail, and difficulty maintaining global consistency beyond the training distribution. These limitations favor a hybrid architecture: a feed-forward model supplies initialization, priors, or provisional geometry, followed by selective bundle adjustment, surface refinement, or local Gaussian optimization. For product systems, the likely replacement is therefore not “transformer instead of geometry,” but “transformer as the new front end to geometry.”

### Gaussian Splatting Is Splitting into Appearance, Surface, and Systems Representations

3DGS succeeded because it offers an unusually attractive combination of differentiability, real-time rendering, and direct optimization from images. The selected papers show that this success has also exposed a representational ambiguity. A collection of anisotropic translucent primitives can reproduce images without defining a clean, watertight, or metrically accurate surface. This distinction matters little for view interpolation but becomes decisive for collision checking, measurement, robotics, simulation, and asset editing.

**GauSDF: Signed Distance Embedded Gaussian Surfels for 3D Reconstruction** directly addresses this gap by embedding signed-distance information in surface-oriented Gaussian primitives. Its motivating failure cases—thin or sharp structures—are precisely where volumetric or loosely constrained splats can look correct from training views while producing unstable geometry. **Hermite Radial Basis Function for Surface Reconstruction via Differentiable Rendering** pursues a related objective through an implicit surface basis. Together, these papers indicate that future systems may retain splatting as a renderer while using an SDF, mesh, radial-basis surface, or other explicit geometric substrate as the authoritative scene model.

Other papers reorganize the Gaussian representation for scale and control. **FilterGS** introduces traversal-free parallel filtering and adaptive shrinking for large-scale level-of-detail rendering, addressing redundancy and rendering cost. **TokenGS** imposes a learned latent structure upstream of the Gaussian set. **FACT-GS** targets texture and high-frequency appearance through frequency-aligned, complexity-aware reparameterization. These approaches optimize different objectives—surface fidelity, primitive efficiency, or texture recovery—and should not be collapsed into a single “better 3DGS” category. They show the representation differentiating into specialized layers.

**OnlineX** and **PlanGS** extend that specialization to system behavior. OnlineX frames reconstruction as state evolution from active to stable components, responding to the fact that an online map must be revised as evidence arrives. PlanGS couples reconstruction with real-time planning, making viewpoint selection part of the reconstruction algorithm. The resulting system is no longer passive: it can reason about which observation should reduce uncertainty or improve coverage next.

The benchmark implication is that PSNR-like novel-view quality alone is increasingly insufficient, although the supplied extracts do not preserve score tables. Geometry-oriented methods need evaluation on thin structures, sharp boundaries, completeness, and surface accuracy. Large-scale methods need memory, latency, level-of-detail stability, and update-cost measurements. Active systems need reconstruction quality as a function of observation budget or trajectory. Without this separation, a photometrically strong Gaussian model can appear superior while being less useful for the spatial tasks that motivate reconstruction.

### Dynamic 4D Reconstruction Is Becoming Structured Rather than Merely Deformable

Dynamic reconstruction compounds every static ambiguity: camera motion and object motion interact, temporal sampling is sparse, motion blur corrupts observations, and topology or visibility can change over time. Early dynamic neural rendering often addressed these issues with unconstrained deformation fields. The selected work instead introduces more explicit temporal and object structure.

**SharpTimeGS** uses lifespan modulation to control when Gaussian primitives are active. This is a meaningful design choice because not every primitive should persist throughout a sequence; forcing universal temporal support can smear motion or destabilize dynamic geometry. **MSCD-GS** separates static and dynamic Gaussian motion models to address motion blur in monocular input. **MoVieS** represents dynamic scenes with pixel-aligned Gaussian primitives and explicitly models temporal variation in a feed-forward reconstruction system; its title makes the strong latency claim of dynamic view synthesis “in one second.” The extract supports that title-level claim but does not include benchmark conditions or a comparative latency table, so it should not be generalized across hardware or scene classes without checking the paper.

Articulation introduces a stronger prior than generic motion. **Part²GS** makes object parts central to Gaussian modeling, while **Particulate** predicts articulated structures—including revolute and prismatic axes—from static 3D meshes in one feed-forward pass. These methods move from “what changed between frames?” toward “which parts exist, how are they connected, and what motion is permitted?” That distinction is essential for manipulation and simulation because a visually plausible deformation field does not provide a usable kinematic model.

The source reconciliation also highlights physics-constrained work such as **PersistGS**, **AeroDGS**, and **Phys4D** as a field-level direction. The thesis is that object permanence and physical plausibility can regularize dynamic scenes where visual evidence is incomplete. However, the local source pack does not contain complete primary records for all of these systems, and it explicitly notes that claims about SPARK or URDF generation are not sufficiently supported by local evidence. Physics-aware reconstruction should therefore be described as an emerging trajectory rather than a solved path to simulation-ready assets.

Evaluation in this area must distinguish dynamic view synthesis, temporal sharpness, trajectory consistency, part segmentation, joint-axis accuracy, and physical validity. **Smoke SVD**, presented as single-view volumetric smoke reconstruction for physical-AI applications, further demonstrates that rigid or articulated benchmarks do not cover all important dynamics. Fluids and participating media require volumetric and potentially physical evaluation. The overarching result is that “4D reconstruction” is fragmenting into several tasks, and a method’s success on novel-view video does not establish correct motion, articulation, or downstream physical behavior.

### Semantic 3D Is Advancing Faster than Metric Spatial Reasoning

The open-vocabulary papers demonstrate a recurring technical problem: semantics are often extracted in 2D and then projected or distilled into 3D, but 2D features are not automatically consistent across views or along surfaces. **GeoGuide** addresses this with hierarchical geometric guidance intended to preserve spatial structure during open-vocabulary 3D semantic segmentation. The supplied matching evidence specifically characterizes the method as correcting 2D-to-3D distillation inconsistencies through geometric priors.

**ExtrinSplat** takes a complementary route by decoupling geometry from semantics in a 3DGS representation. This separation is valuable because the geometry needed for sharp object boundaries and the semantic features inherited from a vision-language model have different optimization behavior. Binding them too tightly can blur either the scene or its labels. The matched evidence reports VLM-driven text distillation and sharper semantic boundaries, although no numerical benchmark table is included in the selected extract.

**SemLT3D** addresses the long-tailed distribution of camera-only 3D detection through semantic-guided expert distillation and 2D–3D alignment. **GeoSAM2** uses multiview SAM2 masks and backprojection for fine-grained 3D part segmentation. The IPFP talk similarly describes backprojecting depth-constrained image features into 3D during training while retaining LiDAR-only inference. Collectively, these systems show that foundation-model semantics can improve 3D perception, but only after introducing geometric constraints, multiview association, or modality-specific distillation.

This progress must be separated from claims of general spatial intelligence. According to the source reconciliation, **ViewDiag** diagnoses “consistent evidence insensitivity”: models can maintain the same answer even when viewpoint evidence should change it. **Real-3DQA** reduces linguistic priors to test whether answers come from genuine 3D evidence. **Beyond Recognition** focuses on visual perspective taking, where allocentric transformations and viewpoint changes expose egocentric shortcuts. These diagnostic benchmarks challenge the interpretation of high aggregate VLM scores.

The field-level interpretation is that semantic recognition and metric reasoning are diverging. A model may identify a “chair,” associate it with language, and propagate the label through a Gaussian map without understanding distances, occlusions, coordinate transformations, or what another observer can see. Evaluation should therefore include controlled viewpoint interventions, counterfactual scene changes, metric relations, and cross-view consistency—not only category-level question answering. Until such diagnostics become standard, “spatial intelligence” should be reserved for systems that demonstrate geometric evidence sensitivity rather than broad vocabulary.

### Robust Geometry Requires Non-Optical Sensing, Appearance Models, and Uncertainty

Most reconstruction systems still inherit assumptions from curated image datasets: adequate illumination, stable color, modest motion blur, and surfaces that behave approximately diffusely. Several selected papers are valuable because they attack these assumptions directly.

**RF4D: Neural Radar Fields for Novel View Synthesis in Outdoor Dynamic Scenes** uses millimeter-wave radar to address the poor reliability of RGB- or LiDAR-dependent neural fields under adverse weather. The related **Giraffe** talk describes alignment between a radar-derived signed-distance representation and vision-derived depth to resolve occlusions. These systems do not merely add another feature stream; they introduce sensing with different visibility, noise, and resolution properties. Radar may remain informative where optical appearance deteriorates, but it also requires careful spatial alignment and must overcome sparse or biased measurements.

The appearance-focused papers reveal a parallel set of failure modes. **Disco-GS** considers temporally varying colored illumination rather than stable achromatic lighting. **L²DGS** targets dynamic scenes captured in low light. **PolarGuide-GSDR** incorporates polarization priors and deferred reflection for reflective scenes. **Physically Inspired Gaussian Splatting for HDR Novel View Synthesis** addresses multi-exposure inputs and ambient illumination in high-dynamic-range reconstruction. These methods collectively weaken the assumption that observed RGB values correspond consistently to a static scene radiance field.

Their reported contributions imply improved reconstruction or novel-view synthesis in their respective capture regimes, but the source snippets do not preserve numerical comparisons. Cross-paper ranking would also be inappropriate because the methods address different physical perturbations. A better benchmark design would vary illumination, reflectance, exposure, motion, weather, and sensor availability independently, then report both rendering quality and geometric degradation.

Finally, **Evidential Neural Radiance Fields** foregrounds the uncertainty that remains after reconstruction. Its central objective is to distinguish uncertainty sources rather than providing an unqualified point estimate. This matters because adverse weather, sparse coverage, specularity, and generative priors produce qualitatively different reasons for uncertainty. A system used for navigation should not treat a genuinely unseen surface, a reflective ambiguity, and stochastic sensor noise as equivalent. Trustworthy spatial models need calibrated uncertainty attached to geometry and semantics, along with policies for collecting more evidence or declining downstream decisions.

### Reconstruction Is Becoming an Active Subsystem of Embodied Intelligence

The most important product-level shift is from reconstructing scenes for display to reconstructing them for decisions. **PlanGS** closes the loop between map quality and camera planning. **OnlineX** addresses continual state updates. **Wanderland** asks whether video-to-3DGS pipelines provide geometry that is sufficiently grounded and photorealistic for open-world embodied simulation. The question itself is revealing: view synthesis quality is no longer accepted as a proxy for a useful simulator.

**MADrive** applies memory augmentation to driving-scene modeling, responding to the limitation that Gaussian reconstructions remain tied to originally observed trajectories and conditions. **ROHIT**, from the workshop paper on reconstructing objects along hand-interaction timelines, focuses on object poses during egocentric manipulation. The **S2-3DR Challenge** targets structured and semantic urban reconstruction from monocular depth and structure-from-motion inputs, with wireframe representations as an explicit output. These tasks demand topology, persistence, and interaction-relevant structure, not only dense appearance.

The source pack also includes a talk on single-view smoke reconstruction for robotic planning and another on photorealistic head avatars refined from coarse meshes with Gaussian-like shells and transformer feature fusion. These examples show how reconstruction is specializing around downstream constraints: volumetric dynamics for planning, wireframes for urban structure, articulated objects for manipulation, and identity-preserving geometry for avatars.

The benchmark consequence is that downstream validity should become part of reconstruction evaluation. For embodied systems, relevant tests include navigation success, collision consistency, interaction pose accuracy, replanning under new observations, and sim-to-real transfer—not merely image similarity. The available source excerpts do not contain those complete evaluation suites, so the conference evidence supports a research agenda rather than proof that current reconstructions are already simulation-ready.

## Slide Brief

1. **Feed-Forward 3D Is Replacing the Front Half of SfM**
- CUPID, CARVE, TokenGS, VGGT, and D4RT move pose and geometry estimation into learned inference.
- Core tension: seconds-scale reconstruction versus high-frequency fidelity, outlier rejection, and unbounded-scene consistency.
- Deck visual: learned initialization followed by selective geometric refinement.

2. **3DGS Is Becoming a Systems Layer, Not a Final Geometry**
- Rendering: conventional Gaussian splats.
- Geometry: GauSDF and Hermite-RBF surfaces.
- Systems: FilterGS for scale, OnlineX for updates, PlanGS for active acquisition.
- Message: photorealistic rendering and trustworthy surfaces require different objectives.

3. **Semantic Breadth Is Not Spatial Intelligence**
- GeoGuide and ExtrinSplat improve geometry-aware semantic transfer.
- ViewDiag, Real-3DQA, and perspective-taking diagnostics expose VLM shortcut behavior.
- Message: require evidence-sensitive, allocentric, metric tests before claiming 3D reasoning.

4. **4D Reconstruction Is Moving Toward Structure and Physics**
- SharpTimeGS: temporal lifespans.
- Part²GS and Particulate: parts and joint axes.
- MoVieS and MSCD-GS: fast dynamic reconstruction and motion-aware deblurring.
- Message: visual dynamics are progressing, but simulation-ready kinematics remain incomplete.

5. **Robust Spatial Systems Need More Than RGB**
- RF4D/Giraffe: radar.
- Disco-GS, L²DGS, PolarGuide-GSDR, HDR splatting: difficult appearance conditions.
- Evidential NeRF: explicit uncertainty.
- Message: deployment readiness depends on sensing diversity and calibrated confidence.

## References And Sources

### Analysis and research artifacts

- Research ID: `cvpr2026-live-production:03_3d_spatial_geometry:3867a7c534be`
- Query plan: `analysis/provenance/query_plans/03_3d_spatial_geometry.json`
- Topic reconciliation:
- `analysis/topic_reconciliations/03_3d_spatial_geometry.json`
- `analysis/topic_reconciliations/03_3d_spatial_geometry.md`
- Paper summary: `analysis/exhaustive_summaries/03_3d_spatial_geometry__papers.md`
- Transcript summary: `analysis/exhaustive_summaries/03_3d_spatial_geometry__transcripts.md`
- Topic extraction: `storage/extractions/cvpr2026-live-production/llm-full-read/by-topic/03_3d_spatial_geometry.json`
- Full-read receipt: `storage/workflow-runs/cvpr2026-live-production/14A-llm-full-read-extraction-receipt.json`
- Paper-matching research:
- `<redacted:home_path>/github-repos/neurips-foundation-conf-pipeline-cvpr2026/conferences/cvpr2026/storage/paper-matching/cvpr2026-live-production/03_3d_spatial_geometry/paper_gpt_researcher_findings.md`

### Core paper artifacts

- **CUPID: Generative 3D Reconstruction via Joint Object and Pose Modeling**
- Extraction ID: `paper:7546dd0c3d47c66f4119f2b59ff10b6b243e21319ead5f374d832eb3172572d8`
- Local artifact: `storage/download-corpus/artifacts/paper_pdf/7546dd0c3d47c66f4119f2b59ff10b6b243e21319ead5f374d832eb3172572d8.pdf`
- Project: https://cupid3d.github.io

- **GeoGuide: Hierarchical Geometric Guidance for Open-Vocabulary 3D Semantic Segmentation**
- Extraction ID: `paper:f74c5ed12224c21f5c3286c99b446919d08b74aeb1768f21d9c88d99eb63495b`
- Local artifact: `storage/download-corpus/artifacts/paper_pdf/f74c5ed12224c21f5c3286c99b446919d08b74aeb1768f21d9c88d99eb63495b.pdf`

- **ExtrinSplat: Decoupling Geometry and Semantics for Open-Vocabulary Understanding in 3D Gaussian Splatting**
- Extraction ID: `paper:c05a21f1f38fcd2421f709b0b2512fdbc6a95e57842388903dd9afa839850719`
- Local artifact: `storage/download-corpus/artifacts/paper_pdf/c05a21f1f38fcd2421f709b0b2512fdbc6a95e57842388903dd9afa839850719.pdf`

- **SemLT3D: Semantic-Guided Expert Distillation for Camera-only Long-Tailed 3D Object Detection**
- Extraction ID: `paper:283312251a6396154ff001d807fb3f853b0efb903c096a9c6ceaa216a55b06a4`
- Local artifact: `storage/download-corpus/artifacts/paper_pdf/283312251a6396154ff001d807fb3f853b0efb903c096a9c6ceaa216a55b06a4.pdf`

- **Particulate: Feed-Forward 3D Object Articulation**
- Extraction ID: `paper:1706fd5cf06a4deb9594f17706a2082c0bfab87745a850e95d53e41c428e6d3f`
- Local artifact: `storage/download-corpus/artifacts/paper_pdf/1706fd5cf06a4deb9594f17706a2082c0bfab87745a850e95d53e41c428e6d3f.pdf`
- Project: https://ruiningli.com/particulate

- **Part²GS: Part-aware Modeling of Articulated Objects using 3D Gaussian Splatting**
- Extraction ID: `paper:352c139ad88004233b48d9ec1d62c97f739a3983023dd10162268ce7cf5a915b`
- Local artifact: `storage/download-corpus/artifacts/paper_pdf/352c139ad88004233b48d9ec1d62c97f739a3983023dd10162268ce7cf5a915b.pdf`

- **SharpTimeGS: Sharp and Stable Dynamic Gaussian Splatting via Lifespan Modulation**
- Extraction ID: `paper:dbd282166bbe9c0ee9ee2db711e35e1b01d71967089bfcf4227bb0c045470dc3`
- Local artifact: `storage/download-corpus/artifacts/paper_pdf/dbd282166bbe9c0ee9ee2db711e35e1b01d71967089bfcf4227bb0c045470dc3.pdf`

- **MoVieS: Motion-Aware 4D Dynamic View Synthesis in One Second**
- Extraction ID: `paper:499cdc931b8a37a4fcc1911a6bfa256d396f459c0f5832fa72937ebe444b8583`
- Local artifact: `storage/download-corpus/artifacts/paper_pdf/499cdc931b8a37a4fcc1911a6bfa256d396f459c0f5832fa72937ebe444b8583.pdf`
- Project: https://chenguolin.github.io/projects/MoVieS

- **GauSDF: Signed Distance Embedded Gaussian Surfels for 3D Reconstruction**
- Extraction ID: `proceedings_paper:cvf_findings:cvf_645669f669465f43db13`
- Local artifact: `storage/papers/proceedings/cvf_findings/cvf_645669f669465f43db13.pdf`

- **Hermite Radial Basis Function for Surface Reconstruction via Differentiable Rendering**
- Extraction ID: `paper:ff6c9d1aecac2f029c3fc1d1d156c874530983dbec003913e775ef281e77c3de`
- Local artifact: `storage/download-corpus/artifacts/paper_pdf/ff6c9d1aecac2f029c3fc1d1d156c874530983dbec003913e775ef281e77c3de.pdf`

- **OnlineX: Unified Online 3D Reconstruction and Understanding with Active-to-Stable State Evolution**
- Extraction ID: `proceedings_paper:cvf_findings:cvf_68a1d5950e7c52956341`
- Local artifact: `storage/papers/proceedings/cvf_findings/cvf_68a1d5950e7c52956341.pdf`
- Project: https://xiac20.github.io/OnlineX/

- **PlanGS: Active 3D Gaussian Reconstruction with Real-Time Planning**
- Extraction ID: `proceedings_paper:cvf_findings:cvf_8ca907197109cc17c3d6`
- Local artifact: `storage/papers/proceedings/cvf_findings/cvf_8ca907197109cc17c3d6.pdf`

- **Evidential Neural Radiance Fields**
- Extraction ID: `paper:f2dd861ba6a46d2a7aca15ec4ed78070832f2d7b22fe84892873ef952836b10a`
- Local artifact: `storage/download-corpus/artifacts/paper_pdf/f2dd861ba6a46d2a7aca15ec4ed78070832f2d7b22fe84892873ef952836b10a.pdf`

- **RF4D: Neural Radar Fields for Novel View Synthesis in Outdoor Dynamic Scenes**
- Extraction ID: `paper:211f679bb784d58956fd1890c6ff8b6a50d5031f7999c6d915c629a09602cc32`
- Local artifact: `storage/download-corpus/artifacts/paper_pdf/211f679bb784d58956fd1890c6ff8b6a50d5031f7999c6d915c629a09602cc32.pdf`

- **Wanderland: Geometrically Grounded Simulation for Open-World Embodied AI**
- Extraction ID: `paper:2ebda944ea5b7cd9d3d413d1c49bf1105e34b7713f7e7c434d10366add937aba`
- Local artifact: `storage/download-corpus/artifacts/paper_pdf/2ebda944ea5b7cd9d3d413d1c49bf1105e34b7713f7e7c434d10366add937aba.pdf`
- Project: https://ai4ce.github.io/wanderland/

- **Disco-GS: Gaussian Splatting in Dynamic Color Lighting**
- Extraction ID: `paper:ccda5f567ea4daf5b732703478ff584e39fd05230936d3c877b6f2d725b64129`
- Local artifact: `storage/download-corpus/artifacts/paper_pdf/ccda5f567ea4daf5b732703478ff584e39fd05230936d3c877b6f2d725b64129.pdf`

- **L²DGS: Low-Light Dynamic Gaussian Splatting**
- Extraction ID: `paper:58861c97e10acfe32da820084a205ae82a964773b805c198df7e692bc1f1538e`
- Local artifact: `storage/download-corpus/artifacts/paper_pdf/58861c97e10acfe32da820084a205ae82a964773b805c198df7e692bc1f1538e.pdf`

- **PolarGuide-GSDR: 3D Gaussian Splatting Driven by Polarization Priors and Deferred Reflection for Real-World Reflective Scenes**
- Extraction ID: `paper:365429c7f1229df92ff8faa56587be79b8a3369e8d32334f1bb2463f07f33d2f`
- Local artifact: `storage/download-corpus/artifacts/paper_pdf/365429c7f1229df92ff8faa56587be79b8a3369e8d32334f1bb2463f07f33d2f.pdf`

- **Physically Inspired Gaussian Splatting for HDR Novel View Synthesis**
- Extraction ID: `paper:3f6f7dbfa695d550c7fc9617520b5584d6d774f610c23514a13f3fcc0538d5a5`
- Local artifact: `storage/download-corpus/artifacts/paper_pdf/3f6f7dbfa695d550c7fc9617520b5584d6d774f610c23514a13f3fcc0538d5a5.pdf`

### Full-read paper records

- **Unlocking the Power of Critical Factors for 3D Visual Geometry Estimation** — CARVE
- ID: `paper:655c013e229c3e56b6ed1e380621db0db989848ed157ab544c422eb61b359701`
- Text: `storage/corpus/paper-text/cvpr2026-main-paper-655c013e229c3e56b6ed1e380621db0db989848ed157ab544c422eb61b359701-44c38488397d.txt`

- **SPE-MVS: Spatial Position Encoding Enhanced Multi-View Stereo with Monocular Depth Priors**
- ID: `paper:06110aa35c8423408f135160080e22be0303c6d69d90bccf7c136c66e40df98b`
- Text: `storage/corpus/paper-text/cvpr2026-main-paper-06110aa35c8423408f135160080e22be0303c6d69d90bccf7c136c66e40df98b-9692337b763a.txt`

- **TokenGS: Decoupling 3D Gaussian Prediction from Pixels with Learnable Tokens**
- ID: `paper:d64738868cd8ea31d194c47495d4cc3e5c783947a4c267b416d41fc114770c09`
- Text: `storage/corpus/paper-text/cvpr2026-main-paper-d64738868cd8ea31d194c47495d4cc3e5c783947a4c267b416d41fc114770c09-681029eda11f.txt`

- **FilterGS: Traversal-Free Parallel Filtering and Adaptive Shrinking for Large-Scale LoD 3D Gaussian Splatting**
- ID: `paper:8787e40211f093b0aa1c60513f3c55c66ac5224d9b326c8a699e9c3e5bd79fec`
- Text: `storage/corpus/paper-text/cvpr2026-main-paper-8787e40211f093b0aa1c60513f3c55c66ac5224d9b326c8a699e9c3e5bd79fec-8e3c5c7992b0.txt`

- **MSCD-GS: Motion-Separated Cooperative Deblurring Dynamic Reconstruction via Gaussian Splatting**
- ID: `paper:de7f812259295dfcb7537c2ba113eae37b701d1d3cd11df5b70b00a1d2daccef`
- Text: `storage/corpus/paper-text/cvpr2026-main-paper-de7f812259295dfcb7537c2ba113eae37b701d1d3cd11df5b70b00a1d2daccef-2914ac7326e3.txt`

- **GeoSAM2: Unleashing the Power of SAM2 for 3D Part Segmentation**
- ID: `paper:adb4f19c67ade0bd82e1f22b6e8c77476dddbd09a10872b0e764f3d749aa879c`
- Text: `storage/corpus/paper-text/cvpr2026-main-paper-adb4f19c67ade0bd82e1f22b6e8c77476dddbd09a10872b0e764f3d749aa879c-bfcf6dd7a3e0.txt`

### Selected transcript evidence

- **Energy GS: Image Energy Guided Pose Alignment Gaussian Splatting with Redesigned Pose Gradient Flow**
- Unit: `event_media_caption:yt-organizer-channels-20260917-caption:HGlyA8DCPKU:segment:00003`
- Transcript: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/HGlyA8DCPKU.json`

- **Smoke SVD: Smoke Reconstruction from a Single View**
- Unit: `event_media_caption:2tY78O-CuWY:segment:00028`
- Captions: `storage/download-corpus/event-media/captions/2tY78O-CuWY.en.vtt`

- **S2-3DR Challenge: Structured and Semantic Reconstruction**
- Unit: `event_media_caption:97unJoMc6jw:segment:00068`
- Captions: `storage/download-corpus/event-media/captions/97unJoMc6jw.en.vtt`

- **Giraffe: Millimeter-Wave Neural Radiance Fields**
- Unit: `event_media_caption:yt-organizer-channels-20260917-caption:iNh4LRrXfsc:segment:00065`
- Transcript: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/iNh4LRrXfsc.json`

- Conference trend summary mentioning D4RT:
- Unit: `event_media_caption:yt-cjk-english-20260918-gemini:KyXkcofqBCI:segment:00000`
- Transcript: `storage/transcription-ocr/evidence-lanes/yt-cjk-english-20260918-gemini/transcripts/KyXkcofqBCI.json`

### Additional matched resources

- **UniLat3D: Geometry-Appearance Unified Latents for Single-Stage 3D Generation**
- Matched ID: `cvf_2c85bab4aaad599e7abe`
- Resource: https://openreview.net/forum?id=cvf_2c85bab4aaad599e7abe

- **Indoor Asset Detection in Large Scale 360deg Drone-Captured Imagery via 3D Gaussian Splatting**
- Matched ID: `cvf_3dffcf3c35ad9bea4a3d`
- Resource: https://openreview.net/forum?id=cvf_3dffcf3c35ad9bea4a3d

## Cross-References

- Feed-forward transformer reconstruction:
- `analysis/deep_dive_topics/03_3d_spatial_geometry__dd01_how_are_feed_forward_transformer__global.md`
- `analysis/deep_dive_topics/03_3d_spatial_geometry__dd01_how_are_feed_forward_transformer__heuristic.md`

- VLM metric-spatial reasoning:
- `analysis/deep_dive_topics/03_3d_spatial_geometry__dd02_do_vlms_perform_genuine_3d_metric__global.md`
- `analysis/deep_dive_topics/03_3d_spatial_geometry__dd02_do_vlms_perform_genuine_3d_metric__heuristic.md`

- Dynamic 4D scene modeling:
- `analysis/deep_dive_topics/03_3d_spatial_geometry__dd03_how_is_4d_dynamic_scene_modeling__global.md`
- `analysis/deep_dive_topics/03_3d_spatial_geometry__dd03_how_is_4d_dynamic_scene_modeling__heuristic.md`

- 3DGS structure and efficiency:
- `analysis/deep_dive_topics/03_3d_spatial_geometry__dd04_what_structural_and_efficiency_in__global.md`
- `analysis/deep_dive_topics/03_3d_spatial_geometry__dd04_what_structural_and_efficiency_in__heuristic.md`

- Generative priors and reconstruction:
- `analysis/deep_dive_topics/03_3d_spatial_geometry__dd05_how_are_generative_2d_diffusion_p__global.md`
- `analysis/deep_dive_topics/03_3d_spatial_geometry__dd05_how_are_generative_2d_diffusion_p__heuristic.md`

- Related conference areas visible in the pack:
- Embodied AI and world models.
- Vision-language models and diagnostic reasoning benchmarks.
- Autonomous-driving scene modeling and camera-only 3D detection.
- Photorealistic 3D head avatars.
- Urban structured and semantic reconstruction.
- Multimodal perception under adverse weather.
- Generative 3D assets and simulation-ready representations.

## Recommendations

1. **Organize follow-up reading around unresolved system trade-offs rather than representation families.**
- For speed versus fidelity: read CUPID, CARVE, TokenGS, and the feed-forward deep dives together.
- For rendering versus geometry: compare baseline 3DGS assumptions with GauSDF and Hermite-RBF reconstruction.
- For semantic recognition versus reasoning: pair GeoGuide and ExtrinSplat with the ViewDiag and Real-3DQA analyses.
- For dynamic assets: compare MoVieS and SharpTimeGS with Part²GS and Particulate.

2. **Make the feed-forward/optimization boundary the central deck argument.**
- Avoid claiming that learned models have already replaced SfM in every operating regime.
- Emphasize a likely hybrid stack: feed-forward initialization, uncertainty-aware observation selection, and selective geometric refinement.

3. **Use separate scorecards for appearance, geometry, semantics, and actionability.**
- Appearance: novel-view quality and difficult illumination.
- Geometry: surface accuracy, completeness, thin structures, and sharp boundaries.
- Semantics: open-vocabulary accuracy and boundary consistency.
- Actionability: planning, articulation, collision behavior, and task success.
- This prevents photorealism from serving as an inappropriate proxy for spatial correctness.

4. **Require diagnostic tests before describing a model as spatially intelligent.**
- Include viewpoint interventions, allocentric reasoning, evidence-changing counterfactuals, and metric relations.
- Report whether answers change appropriately when the visual evidence changes.
- Treat open-vocabulary labeling as semantic capability, not proof of 3D reasoning.

5. **For research or product roadmaps, prioritize uncertainty and active acquisition.**
- Combine evidential reconstruction with PlanGS-style view planning or OnlineX-style map revision.
- Let uncertainty determine where to observe next, when to optimize, and when downstream actions should be blocked.

6. **Treat adverse-condition sensing as architectural rather than optional.**
- Evaluate radar, event, thermal, polarization, and exposure-aware methods where the deployment environment invalidates standard RGB assumptions.
- Budget explicitly for multimodal calibration and sensor-specific bias; additional sensors do not automatically yield consistent geometry.

7. **Do not claim simulation readiness from rendering results alone.**
- Require explicit verification of topology, collision geometry, mass or material assumptions, joint structure, temporal persistence, and downstream simulator behavior.
- The local evidence does not yet justify broad claims of automatic URDF-quality asset generation.

## Questions For Further Investigation

- What are the actual quantitative gaps between feed-forward systems and per-scene optimization on surface accuracy, pose error, high-frequency detail, and outlier robustness? The selected excerpts do not preserve the necessary result tables.

- Which exact paper records and benchmark protocols correspond to the conference-discussed **D4RT**, **VGGT**, and **FSFSplatter** systems? Their prominence is visible in the synthesis, but full primary records are not included in the selected chunks.

- How does feed-forward reconstruction degrade with sequence length, scene extent, repeated texture, moving distractors, or unbounded outdoor geometry? The reconciliation identifies scale limits, but a common stress-test suite is not visible.

- Do surface-oriented Gaussian methods preserve the real-time rendering and optimization advantages that made 3DGS attractive, or do they effectively reintroduce the computational costs of implicit surfaces and meshes?

- How should dynamic methods be compared when one optimizes view synthesis, another temporal sharpness, another joint structure, and another physical plausibility? A unified “4D reconstruction” score risks hiding important differences.

- Can diagnostic benchmarks such as ViewDiag and Real-3DQA be linked to downstream embodied performance, or do they reveal only isolated reasoning deficits?

- How well calibrated are evidential radiance-field uncertainties under distribution shift, reflective surfaces, sparse views, or generated priors? It remains unclear whether estimated confidence predicts actionable geometric error.

- How much do radar and other non-optical sensors improve geometry rather than merely robustness of appearance or detection? Cross-modal alignment errors may offset gains under some conditions.

- What is the measured latency and fidelity cost of large-scale filtering, pruning, and security defenses for 3DGS? Efficiency and robustness claims in the reconciliation require direct verification against primary tables.

- Are physics-constrained Gaussian systems recovering real physical parameters, or using physics mainly as a regularizer for visually plausible trajectories?

- What primary local evidence supports SPARK-style kinematic extraction or automatic URDF generation? The reconciliation explicitly marks this as incomplete.

- Which benchmark should define “simulation ready”: rendering agreement, collision correctness, articulated manipulation success, navigation transfer, or a combination of these outcomes?
