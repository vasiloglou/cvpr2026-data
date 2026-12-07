# Real-World Vision: Driving, Remote Sensing, and Industrial Verticals - papers

## Summary

The CVPR 2026 submissions across real-world vision domains—encompassing autonomous driving, remote sensing, space exploration, and industrial/agricultural verticals—highlight a massive shift toward foundation models, multimodal fusion, and generative simulation. In autonomous driving, End-to-End (E2E) Vision-Language-Action (VLA) models and world models dominate, but researchers are actively addressing their 'optimistic bias,' causal confusion, and unfaithful reasoning by integrating explicit safety constraints, counterfactual synthesis, and physically grounded composite severity metrics. 3D Gaussian Splatting has emerged as the de facto standard for dynamic scene reconstruction and closed-loop simulation, while V2X cooperative perception is advancing to balance bandwidth with feature correlation. In remote sensing and space, Geospatial Foundation Models (GeoFMs) are unifying heterogeneous data (SAR, optical, text) for all-weather perception, while strict SWaP-C constraints are driving innovations in onboard edge processing using neuromorphic hardware and event cameras. Meanwhile, industrial and agricultural inspection is rapidly adopting zero-shot and few-shot anomaly detection paradigms, leveraging frozen foundation models (e.g., DINOv3) and physics-grounded synthetic data to overcome severe data scarcity.

## Narrative

The deployment of computer vision in real-world domains is undergoing a structural transformation driven by foundation models and generative AI, yet it faces strict safety, reliability, and computational constraints. In autonomous driving, the field is grappling with the limitations of purely data-driven End-to-End (E2E) Vision-Language-Action (VLA) models. Researchers have identified that world models trained solely on safe expert data exhibit an 'optimistic bias,' hallucinating safe futures for unsafe plans, while VLMs often generate plausible but unfaithful rationales that do not match physical reality. To combat this, novel frameworks are introducing impartial world models trained on counterfactual collision data, causal interventions, and explicit physics-informed reward structures. Concurrently, simulation and evaluation are being revolutionized. 3D Gaussian Splatting is heavily leveraged to create scalable, editable digital twins of urban environments, while evaluation frameworks are moving beyond binary collision metrics toward composite severity analysis to uncover hidden safety illusions. Furthermore, perception is expanding beyond the single vehicle via Vehicle-to-Everything (V2X) cooperative systems, which require careful covariance-aware feature fusion to avoid inflating false alarm rates while managing bandwidth.

In the aerospace and remote sensing verticals, the challenge is defined by extreme environments, data heterogeneity, and transmission latency. The sheer volume of Earth Observation (EO) data has catalyzed the development of Geospatial Foundation Models (GeoFMs) that bridge the modality gap between optical imagery, text, and Synthetic Aperture Radar (SAR) to enable all-weather, cloud-penetrating perception. To enable autonomous spacecraft rendezvous and real-time Earth observation, researchers are pushing AI to the edge. Innovations include pairing event cameras with neuromorphic hardware for low-power pose estimation and deploying lightweight convolutional networks on FPGAs for onboard processing.

Industrial and agricultural verticals are characterized by extreme data scarcity for anomalous events, such as manufacturing defects or crop diseases. Consequently, there is a massive surge in zero-shot and few-shot anomaly detection frameworks. Instead of training bespoke models, researchers are utilizing frozen foundation models like DINOv3 and CLIP, applying techniques like subspace modeling and dynamic prompt synthesis to detect subtle defects. Across all these domains, the 'sim-to-real' gap remains a formidable barrier. The community is heavily leveraging physics-grounded synthetic data and generative AI to synthesize rare, safety-critical events, though evidence shows that synthetic-only training fails in domains like space without rigorous physics grounding or real-data augmentation.

## Key Points

- End-to-End autonomous driving is transitioning to VLA and world models, with a critical focus on mitigating 'optimistic bias,' causal confusion, and unfaithful reasoning through counterfactual training and explicit safety constraints.
- Autonomous driving simulation is evolving via 3D Gaussian Splatting for photorealistic 4D scene reconstruction and a shift from binary collision metrics to physically grounded composite severity analysis.
- V2X cooperative perception is advancing through covariance-aware feature fusion to balance perception quality with communication bandwidth constraints.
- Remote sensing is advancing through Geospatial Foundation Models (GeoFMs) that align highly heterogeneous modalities (SAR, optical, text) into unified latent spaces for all-weather perception and geo-localization.
- Space and Earth observation missions are increasingly adopting onboard AI processing using FPGAs, neuromorphic chips, and event cameras to reduce downlink latency and operate under strict SWaP-C constraints.
- Industrial and agricultural anomaly detection is shifting toward training-free, zero-shot, and few-shot methods that utilize frozen vision foundation models (e.g., DINOv3) to combat extreme data scarcity.
- Physics-grounded synthetic data and generative augmentation (e.g., diffusion models) are critical for addressing the sim-to-real gap in long-tail driving scenarios, industrial inspection, and orbital environments.

## Tensions Or Contrasts

- End-to-End VLA Models vs. Explicit Safety Constraints: While E2E models offer unified optimization, they lack interpretability and safety guarantees, driving a trend to re-inject explicit physics, kinematics, and control barrier functions into neural planners.
- Heavy Foundation Models vs. Edge Constraints: The tension between the massive computational requirements of state-of-the-art foundation models and the strict Size, Weight, Power, and Cost (SWaP-C) constraints of edge deployment in space, UAVs, and agricultural robots.
- Simulated/Generative Data vs. Real-World Physics: While synthetic data generation is scaling up to cover long-tail events, models still struggle with the sim-to-real domain gap, particularly regarding sensor noise, geometric fidelity, and physical grounding.
- V2X Perception Accuracy vs. Bandwidth Overhead: The trade-off in cooperative perception between maximizing accuracy through dense feature sharing and minimizing communication bandwidth and false alarm rates.
- Prompting vs. Fine-Tuning in Specialized Domains: In remote sensing, evidence suggests that even minimal supervised fine-tuning drastically outperforms extensive prompt engineering for adapting generic VLMs to specialized spectral data.

## Open Questions

- How can the reasoning faithfulness and instruction robustness of Vision-Language Models be guaranteed when deployed in safety-critical autonomous driving systems?
- What are the most effective strategies for bridging the sim-to-real gap in extraterrestrial and orbital environments where real-world training data is virtually non-existent?
- Can Geospatial Foundation Models achieve true modality invariance across highly heterogeneous sensors (e.g., SAR, LiDAR, Optical, Thermal) without catastrophic forgetting?
- How can industrial anomaly detection models be made robust to the ambiguity of 'normal' samples, where minor cosmetic flaws must be distinguished from functional defects?
- What are the optimal strategies for deploying massive foundation models on resource-constrained edge devices while maintaining reasoning capabilities?

## Analysis Feed

### What To Emphasize

- The critical shift from reactive to proactive/anticipatory planning in autonomous driving using world models, and the need to mitigate their optimistic bias.
- The rapid adoption of 3D Gaussian Splatting for both perception and simulation in real-world environments.
- The shift from binary metrics to physically grounded severity and uncertainty calibration in autonomous driving simulation.
- The integration of SAR, optical, and text modalities to create robust, all-weather remote sensing foundation models.
- The critical role of onboard edge computing (FPGAs, neuromorphic chips, event cameras) in enabling autonomous space and remote sensing missions.
- The increasing reliance on training-free, zero-shot, and few-shot adaptation of foundation models for industrial and agricultural inspection.

### Representative Examples

- AD-R1 and CausalVAD for addressing bias and causal confusion in E2E driving.
- HorizonForge and R3D2 for 3D Gaussian Splatting in driving simulation.
- WorldLens and Composite Severity Analysis for evaluating the physical and behavioral fidelity of driving simulators.
- GeoComm and CorrFuse for optimizing bandwidth and feature correlation in V2X cooperative perception.
- OlmoEarth, TESSERA, GLUE-Link, and SAR-TEXT as prime examples of Geospatial Foundation Models and SAR-text alignment.
- SubspaceAD and RadioCore for training-free industrial anomaly detection.
- RareCrafter and RiskMV-DPO for using generative models to synthesize rare driving scenarios.

### Risks Or Caveats

- VLM-driven autonomous systems may generate plausible but unfaithful rationales that do not match physical reality, posing severe safety risks.
- Over-reliance on synthetic data or generic VLMs may lead to hallucinated safety in autonomous driving or missed defects in industrial inspection.
- Relying solely on synthetic data for domain adaptation (e.g., in space environments) often fails to generalize to real-world imagery without careful physics grounding.
- Post-training quantization for edge deployment can cause 'quantization drift,' severely degrading the subtle feature statistics needed for micro-defect detection.
- Standard evaluation metrics (like binary collision rates) often fail to capture the true robustness and physical tail-risks of models in safety-critical scenarios.

## Notable Evidence

- World models used in autonomous driving RL exhibit an 'optimistic bias,' failing to predict the consequences of erroneous actions unless trained with counterfactual collision data. (`proceedings_paper:cvf_findings:cvf_fb8ee5e723c4fdf12d0b`)
- End-to-end driving models suffer from causal confusion, exploiting dataset biases as shortcuts, which can be mitigated via causal intervention. (`paper:e3c394bf3ba76e114b5b4783e27effe0d718ea7a029cb9b8c94b5ccec5ddc326`)
- 3D Gaussian Splatting enables high-fidelity, controllable simulation and dynamic scene reconstruction for autonomous driving, allowing for realistic 3D asset insertion. (`paper:87507461d553a337e88a0cbf910e4f1bbb5626a234dacee2f0a7cec75bf4ab40, proceedings_paper:cvf_findings:cvf_9bf384389a4094abb171, proceedings_paper:cvf_findings:cvf_30a9732f44f3c1193d45`)
- Binary collision metrics in autonomous driving simulations create a 'safety illusion,' necessitating physically grounded composite severity analysis. (`paper_abstract:thecvf.com_CVPR_2026_Workshop_SAD_agV9SBQcRk`)
- Assuming statistical independence in V2X cooperative perception feature fusion inflates the false alarm rate by more than 2x, necessitating covariance-aware fusion. (`paper_abstract:thecvf.com_CVPR_2026_Workshop_DriveX_Non-Archival_Track_GE2pT9oGjZ`)
- Vision-Language-Action (VLA) models in autonomous driving exhibit significant unfaithfulness, with reasoning fidelity matching scene reality less than half the time. (`paper_abstract:thecvf.com_CVPR_2026_Workshop_DriveX_Non-Archival_Track_wt1JyvfdPt`)
- Training-free and zero-shot methods using frozen foundation models (like DINOv2/v3) achieve state-of-the-art performance in industrial anomaly detection without requiring normal-sample training. (`paper:db1f3e7d2d50c89c3680499f04086b245d6a9afa5d0bd74c19b81372fee0f616, workshop_paper:openaccess.thecvf.com/CVPR2026_workshops/VISION26:cvf_a678ba9b438402b2ba33, workshop_paper:openaccess.thecvf.com/CVPR2026_workshops/VAND:cvf_24d76b909c90f762b90d`)
- Fusing SAR and optical imagery significantly improves remote sensing segmentation and enables effective cloud removal and time-series reconstruction. (`paper:54f4e815a9ef06e39af14f418ece306df4e50e073ce8546762d76027dd996af3, workshop_paper:openaccess.thecvf.com/CVPR2026_workshops/MORSE:cvf_56e3f47f7071da0149c8`)
- Event cameras coupled with neuromorphic processors enable real-time, low-power 6-DoF spacecraft pose estimation under extreme orbital lighting conditions. (`paper_abstract:thecvf.com_CVPR_2026_Workshop_AI4Space_7HjNpm74a5, paper_abstract:thecvf.com_CVPR_2026_Workshop_AI4Space_PKxT4xUzcj`)
- Synthetic-only training for spacecraft computer vision fails to transfer to real imagery unless augmented with real data or strictly physics-grounded rendering. (`paper_abstract:thecvf.com_CVPR_2026_Workshop_SynData4CV_CklXJ7AiAb`)
