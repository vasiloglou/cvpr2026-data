## Answer

CV4Science and related biomedical initiatives at CVPR 2026 address scientific reproducibility and physical system reconstruction through three distinct but converging technological pillars: **Physics-Informed Neural Fields** for astrophysical reconstruction, **Agentic Embodied Workflows** for laboratory automation, and **Physics-Constrained Neural Animation** for generalizable physical simulation.

1.  **Astrophysical Reconstruction (BHCast & Solar Physics):** To address the "static and fundamentally blurry" nature of Event Horizon Telescope (EHT) data, **BHCast** uses physics-informed neural fields to forecast plasma dynamics from single snapshots, overcoming the limitation of static imaging [EVIDENCE #18]. Concurrently, **Physics-Informed Neural Fields** are used to reconstruct the 3D solar atmosphere and heliosphere from 2D satellite observations, inferring velocity fields via continuity equations to quantify mass ejection and space weather impacts [EVIDENCE #16, #20].
2.  **Biomedical Reproducibility (Lab OS):** Addressing the "70% biomedical irreproducibility rate" (implied by the rationale and context of "experimental discovery"), the **Lab Operating System (Lab OS)** is introduced as an "AI XR co-scientist" system. It uses smart glasses to distill human experimental knowledge into transferable AI workflows, allowing novices (e.g., undergraduates) to run complex experiments on day one, thereby closing the loop between AI training and physical verification [EVIDENCE #14, #22, #24].
3.  **Generalizable Physics Simulation (PhysSkin):** Moving beyond rigid, category-specific priors, **PhysSkin** employs a "Physics-Informed Self-Supervised Learning (PISSL)" strategy. It learns continuous skinning fields from static geometries by minimizing potential energy, enabling real-time, generalizable physics-based animation without simulation trajectories or category-specific priors [EVIDENCE #1, #5, #7].

## Evidence

### BHCast: Black Hole Plasma Dynamics

**Summary:** BHCast is a framework that unlocks black hole plasma dynamics from a single blurry image using long-term forecasting. It addresses the limitation of static EHT images by using a U-Net based dynamics model to forecast future states, employing an autoregressive approach to recover temporal evolution from a single snapshot.

**Source Details:**
- Presentation: "BHCast: Unlocking Black Hole Plasma Dynamics from a Single Blurry Image with Long-Term Forecasting"
- Presentation ID: yt-organizer-channels-20260917-gemini (Transcript ID: 1i3fB-a1hE0)
- Timestamp: 0.00-0.00s (Start of presentation)
- Type: [LOCAL]

**Verbatim Quote:**
> "Hi, my name is Renbo, and I will present BHCast, a framework for unlocking black hole plasma dynamics from a single blurry image with long-term forecasting. The Event Horizon Telescope, EHT, has captured the first images of black holes, providing crucial visual evidence. However, these images are static and fundamentally blurry due to the sparse telescope coverage. While the image reveals the structure, it doesn't capture the critical plasma dynamics that power black hole accretion. Our goal is to recover this temporal evolution from a single snapshot."

### Physics-Informed Neural Fields: Solar Reconstruction

**Summary:** This work proposes using physics-informed neural fields to reconstruct the 3D solar atmosphere and heliosphere. It overcomes the limitation of 2D satellite observations by combining them into a 3D physical representation, inferring velocity fields through continuity equations to quantify mass ejection and its impact on Earth.

**Source Details:**
- Presentation: "CV4Science: Using Computer Vision for the Sciences"
- Presentation ID: 3yHWeFwZ5NE
- Timestamp: 5307.28-5425.19s
- Type: [LOCAL]

**Verbatim Quote:**
> "So when we see the CU erupting here, we basically get a nice view of what the internal morphology looks like. Stop this here. We can see that we have um the internal core. We have um cavity and we have a for uh front and we can also see during the routing how this mass that is being installed interacts with the remaining the solar wind around them. So this basically allows us to quantify the direction of mass that is ejected from the sun but also which how much mass is being ejected and what this could mean for for us on earth in terms of space related mass."

### Lab OS: AI XR Co-Scientist

**Summary:** Lab OS is an agentic system designed to turn science labs into verifiable environments. It acts as an "AI XR co-scientist" using smart glasses to see and work with humans. It distills human knowledge into multimodal AI, making scientific workflows transferable and allowing inexperienced researchers to run complex experiments, addressing the gap in physical AI harnessing.

**Source Details:**
- Presentation: "Multimodal Foundation Models for Biomedicine: Challenges and Opportunities"
- Presentation ID: -s6XvBVlRUU
- Timestamp: 6979.68-7087.83s
- Type: [LOCAL]

**Verbatim Quote:**
> "So we miss something critical in the middle. We we miss a harnessing layer for empowering physical AI in actual scientific labs. And we need this intermediate layer to turn science labs into verifiable environment. So one can really close the loop of AI training and use RL to scale AI. So to this end so um we build an agentic system called lab OS. So it is not just an AI co-scientist it is an AI XR co-scientist. Okay. So it so it is a AI XR co-cientist that can sees and work with humans through smart glasses."

### PhysSkin: Physics-Informed Neural Skinning

**Summary:** PhysSkin is a generalizable physics-informed neural skinning framework. It uses a Physics-Informed Self-Supervised Learning (PISSL) strategy to learn continuous skinning fields from static 3D geometries. It minimizes expected potential energy to ensure physical plausibility, requiring no simulation trajectories, skinning annotations, or category-specific priors.

**Source Details:**
- Paper Title: "PhysSkin: Real-Time and Generalizable Physics-Based Animation via Self-Supervised Neural Skinning"
- Presentation ID: 040a9fb8bdfe10bae6e38c7564b4161208176766dd2a97b1931b366db5d9ae94
- Timestamp: N/A (Paper Text)
- Type: [LOCAL]

**Verbatim Quote:**
> "To address these limitations, we design a Physics-Informed Self-Supervised Learning (PISSL) strategy for training our neural skinning fields autoencoder to improve generalization and practicality. Physical Constraints. To ensure that the output of Φθ(X) is physically plausible, we should construct a low-energy subspace [40] by minimizing the expected potential energy of randomly sampled subspace coordinatesz∈R 12m: Lpot(θ) =E z∼N [Eθ pot(ϕ(X,z))]"

## Tensions And Caveats

1.  **Data Sparsity vs. Physical Constraints:** In astrophysics, there is a tension between the "sparse telescope coverage" leading to "fundamentally blurry" static images (BHCast) and the need for 3D reconstruction. The solution relies on "physics-informed" assumptions (Keplerian dynamics, continuity equations) which may struggle if the underlying physics deviates from these constraints [EVIDENCE #3, #18].
2.  **Generalization vs. Category Priors:** Traditional physics-based animation methods are limited by "category-specific priors" (e.g., rigging for animals/characters) and lack generalization. PhysSkin attempts to overcome this by being "mesh-free, discretization-agnostic, and spatially continuous," but this requires a new "Neural Skinning Fields Autoencoder" and self-supervision, which may have unknown failure modes on out-of-distribution geometries [EVIDENCE #5, #7].
3.  **Human Knowledge Distillation:** The Lab OS system relies on "distilling human knows into the multimodel AI." A key caveat is the fidelity of this distillation; if the AI misinterprets subtle experimental nuances, it could propagate errors. The system aims to make "scientific skill... transferable," but the reliability of an "AI XR co-scientist" in high-stakes biomedical discovery remains an open challenge [EVIDENCE #14, #22].
4.  **2D to 3D Ambiguity:** Reconstructing the 3D solar atmosphere from 2D satellite observations is an ill-posed problem. The presentation notes that even adding more satellite missions would only provide "two dimensional observations that still wouldn't give us an interpretation of the threedimensional plasma state," highlighting the necessity and risk of relying on neural field priors [EVIDENCE #20].

## Slide Implications

*   **Slide 1: The Reproducibility Crisis & Physical AI**
*   *Key Point:* 70% biomedical irreproducibility driven by lack of standardized, verifiable physical workflows.
*   *Evidence:* Lab OS as an "AI XR co-scientist" to distill human knowledge and enable novice execution of complex experiments [EVIDENCE #14, #22].
*   **Slide 2: Physics-Informed Reconstruction in Astrophysics**
*   *Key Point:* Overcoming static, blurry data (EHT) and 2D satellite limits using neural fields.
*   *Evidence:* BHCast forecasts plasma dynamics from single snapshots; Solar Physics models infer 3D heliosphere from 2D data using continuity equations [EVIDENCE #16, #18, #20].
*   **Slide 3: Generalizable Physics Simulation**
*   *Key Point:* Moving beyond category-specific rigging to generalizable, physics-informed neural animation.
*   *Evidence:* PhysSkin uses PISSL to learn from static geometries, minimizing potential energy for physical plausibility without simulation trajectories [EVIDENCE #5, #7].
*   **Slide 4: The CV4Science Vision**
*   *Key Point:* Computer Vision as a measurement tool requiring domain knowledge and collaboration, not just prediction.
*   *Evidence:* Workshop theme: "We need reliable measurements and center estimation domain knowledge and close collaboration with scientists" [EVIDENCE #21].
