## Answer

Computer vision is transforming cultural heritage and the arts through three distinct modalities: **active fragment reconstruction**, **conversational museum engagement**, and **physically realizable generative art**.

1.  **Active Fragment Reconstruction:** Moving beyond passive digitization, CV models now handle irregular, real-world archaeological fragments. The "Missing GAP" benchmark introduces a Variational Autoencoder (VAE) trained on real fragment shapes to solve jigsaw puzzles for irregular pieces, addressing the gap between clean synthetic benchmarks and physical reality [13].
2.  **Conversational Museum Engagement:** AI is shifting from static audio guides to inquiry-driven dialogue. Research demonstrates that conversational AI encourages "exploratory observation and reflective interpretation" compared to the "predefined visual features" directed by explanatory narration [3, 23]. However, this shift introduces biases such as "object salience bias" and "verbosity asymmetry," where users may focus on trivial details (e.g., buying lamps in a painting) rather than artistic intent [3, 17].
3.  **Physically Realizable Generative Art:** Generative models are being adapted for physical output, including 3D-printable illusions and immersive 2D-to-3D synthesis [6]. These systems must balance high fidelity with the constraints of physical realizability.

**Critical Risks:**
*   **Epistemic Bias:** Ethical challenges in spatial AI for heritage often stem not from algorithmic bias, but from the "documentation infrastructures" (ontologies, classification schemas) that structure the training data, potentially erasing cultural nuance [7, 11].
*   **Cultural Gaps:** Text-to-image models exhibit significant "cultural gaps," fading or misrepresenting specific cultural contexts, which poses fidelity risks for heritage representation [2, 4].

## Evidence

### The Missing GAP: Real-World Archaeological Fragment Reconstruction

**Summary:** A new benchmark and VAE-based approach for solving jigsaw puzzles with irregular, real-world archaeological fragments, moving away from clean square pieces.

**Source Details:**
- Presentation: "The Missing GAP: From Solving Square Jigsaw Puzzles to Handling Real World Archaeological Fragments"
- Presentation ID: zodAU0302fo
- Timestamp: 0.00-0.00s
- Type: [LOCAL]

**Verbatim Quote:**
> "Instead of assuming clean square pieces, we focus on irregular archaeological fragments, which are much closer to the kinds of objects that appear in real reconstruction tasks. This paper has three main contributions. First, we train a variational autoencoder, or VAE, on the shapes of real archaeological fragments..."

### Conversational AI in Museums: Inquiry vs. Narration

**Summary:** A study comparing LLM-based conversational AI against traditional audio guides in museums, finding that conversation drives deeper reflection but introduces specific interaction biases.

**Source Details:**
- Presentation: "Conversational Inquiry vs. Explanatory Narration: How AI Mediation Shapes Viewer Engagement with Art"
- Presentation ID: cvf_934c9edc09725dcddf16
- Timestamp: 8978-8984 (Paper text)
- Type: [LOCAL]

**Verbatim Quote:**
> "Explanatory narration tends to direct attention toward predefined visual features, whereas conversational inquiry encourages exploratory observation and reflective interpretation. Transcript analysis also reveals recurring interaction patterns, including object salience bias, verbosity asymmetry, and conversational drift."

**Source Details:**
- Presentation: "The 3rd AI for Visual Arts Workshop and Challenges" (Talk: Conversational AI for Art Engagement in Museums)
- Presentation ID: 6okpLAfBfcc
- Timestamp: 1662.16-1780.39
- Type: [LOCAL]

**Verbatim Quote:**
> "So mostly the museums use uh the audio guides uh to kind of educate you about a give a narrative about an artifact or a painting. But now that we have AI, the question is how do we kind of utilize the conversation of the AI to create a more uh engaging conversation with a piece of art."

**Source Details:**
- Presentation: "The 3rd AI for Visual Arts Workshop and Challenges" (Talk: Conversational AI for Art Engagement in Museums)
- Presentation ID: 6okpLAfBfcc
- Timestamp: 2137.44-2257.19
- Type: [LOCAL]

**Verbatim Quote:**
> "So this is very funny example where the attention goes to the gas lamps and the way uh Van Go has actually painted to create a very um dark look there but the person is actually interested in the design of the uh lamps and he says that are they available somewhere I can buy them for okay so the conclusion here is that u the final says that the conversation AI should be understood not only as informatio..."

### Ethical Challenges in Spatial AI and Documentation Infrastructure

**Summary:** Argues that ethical risks in cultural heritage AI are often rooted in the ontological structures of documentation platforms rather than just model bias.

**Source Details:**
- Presentation: "Documentation Infrastructure and Ethical Challenges in Spatial AI for Cultural Heritage"
- Presentation ID: cvf_85722c610086897346fc
- Timestamp: 0-2 (Paper text)
- Type: [LOCAL]

**Verbatim Quote:**
> "Ethical discussions of these systems tend to focus on algorithmic behavior: bias in model outputs, fairness in classification, responsible use of generative tools. This paper argues that a significant share of the ethical challenges in spatial AI for cultural heritage originate not in algorithms but in the documentary infrastructures that produce the datasets on which those algorithms operate."

**Source Details:**
- Presentation: "Documentation Infrastructure and Ethical Challenges in Spatial AI for Cultural Heritage"
- Presentation ID: cvf_85722c610086897346fc
- Timestamp: 2 (Paper text)
- Type: [LOCAL]

**Verbatim Quote:**
> "National heritage databases, from Historic England’s National Heritage List to France’s Mérimée database, impose their own classification schemas and access protocols. These platforms are built on formal ontologies such as the CIDOC Conceptual Reference Model [9] and its ISO formalization [14], which define the categories and relationships through which heritage data is structured."

### Cultural Gaps in Text-to-Image Generation

**Summary:** Highlights the "cultural gap" in generative models, where specific cultural contexts are lost or misrepresented.

**Source Details:**
- Presentation: "Where Culture Fades: Revealing the Cultural Gap in Text-to-Image Generation"
- Presentation ID: 8ae45831e0da5be1fed3bec8c4a641cfd13edd5833cc46db3e76a7416aaa9920
- Timestamp: 13 (Citation context)
- Type: [LOCAL]

**Verbatim Quote:**
> "Where Culture Fades: Revealing the Cultural Gap in Text-to-Image Generation Isola, Alexei A Efros, Eli Shechtman, and Oliver Wang. The unreasonable effectiveness of deep features as a perceptual metric... Bias is a subspace, not a coordinate: A geometric rethinking of post hoc debiasing in vision-language models."

### Physically Realizable Generative Art

**Summary:** Techniques for synthesizing 3D structures from 2D art, relevant to physical realization and 3D printing.

**Source Details:**
- Presentation: "Beyond Geometry: Artistic Disparity Synthesis for Immersive 2D-to-3D"
- Presentation ID: 2cfe5c6b35aa5e3d4b423bef762b7ec4590af575a1d16699881dcd816b2171e2
- Timestamp: 13 (Citation context)
- Type: [LOCAL]

**Verbatim Quote:**
> "Beyond Geometry: Artistic Disparity Synthesis for Immersive 2D-to-3D... Stereocrafter: Diffusion-based generation of long and high-fidelity stereoscopic 3d from monocular videos."

## Tensions And Caveats

1.  **Algorithmic vs. Infrastructural Bias:** While much attention is paid to debiasing model outputs (e.g., "Bias is a subspace, not a coordinate" [2]), the evidence suggests that the *infrastructure* of heritage documentation (ontologies, classification schemas) is a primary source of epistemic bias [7, 11]. Changing the AI model without changing the underlying data structure may not resolve cultural erasure.
2.  **Engagement vs. Fidelity:** Conversational AI increases engagement and reflection [23], but it risks "conversational drift" and "object salience bias," where users focus on mundane details (e.g., buying lamps) rather than the artistic or historical significance [17]. The AI must be carefully designed to guide interpretation without hallucinating or misdirecting attention.
3.  **Cultural Representation Gaps:** Text-to-image models exhibit a "cultural gap," where non-dominant cultural contexts fade or are misrepresented [2, 4]. This poses a significant fidelity risk for digital heritage preservation, as generative reconstructions may inadvertently impose dominant cultural biases.
4.  **Physical Realizability:** While generative art can create 3D-printable illusions [6], the tension between "high-fidelity" generation and "physical realizability" (e.g., material constraints, structural integrity) remains a challenge. The evidence notes that reducing chunk sizes in generation can degrade long-term identity preservation [14], a relevant concern for consistent physical artifacts.

## Slide Implications

*   **Slide 1: The Shift from Passive to Active Heritage**
*   *Visual:* Split screen: Static 3D scan vs. Irregular fragment reconstruction (Missing GAP).
*   *Key Point:* CV is moving from digitizing whole objects to reconstructing fragmented, irregular physical reality [13].

*   **Slide 2: Conversational AI in Museums**
*   *Visual:* User interaction diagram: Audio Guide (One-way) vs. AI Agent (Inquiry-driven).
*   *Key Point:* Conversation drives "exploratory observation" but risks "object salience bias" (e.g., focusing on lamps instead of art) [3, 17].

*   **Slide 3: The Hidden Bias: Infrastructure**
*   *Visual:* Diagram of Heritage Data Pipeline: Ontology (CIDOC) -> Database -> AI Model.
*   *Key Point:* Ethical risks stem from documentation infrastructures and ontologies, not just algorithmic bias [7, 11].

*   **Slide 4: Generative Art & Physical Realization**
*   *Visual:* 2D Art -> 3D Print/Illusion.
*   *Key Point:* High-fidelity generation must account for "cultural gaps" and physical constraints [2, 6].
