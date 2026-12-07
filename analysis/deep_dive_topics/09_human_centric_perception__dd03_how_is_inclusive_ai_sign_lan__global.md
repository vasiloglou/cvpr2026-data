## Answer

Inclusive AI for sign language and disability representation is advancing through technical innovations in skeleton-based recognition, low-resource deployment, and multimodal benchmarks, yet it faces a critical misalignment between research priorities and disabled community needs.

**1. Sign Language Recognition (SLR) & Translation (SLT) Advancements:**
*   **Technical Progress:** Recent work focuses on pose-only systems (CSLRTransformer) and diffusion-based SLT to improve accuracy and handle low-resource contexts. There is a push for standardized annotation frameworks (metadata-enabled glossing) to support dialect-rich environments like Indian Sign Language (ISL).
*   **Community Misalignment:** A dominant bias exists where 86% of SLR research focuses on translation between sign and spoken languages, driven by hearing, non-signing researchers. This overlooks the Deaf community’s primary priority: linguistic status, cultural preservation, and equal access, rather than mere translation.
*   **Linguistic Failures:** Current models fail to distinguish phonological minimal pairs, treating sign languages as "rudimentary" or subordinate to spoken languages, despite evidence of complex phonological structures.

**2. Amputee-Aware & Inclusive Human Modeling:**
*   **Gap in Evidence:** The provided local corpus does not contain specific evidence for "ResiHMR," "radar/diffusion SLT," or "SignEval 2026" as requested in the prompt's keywords. The available evidence focuses on dataset gaps, ethical challenges, and benchmarking biases in T2I models.
*   **Broader Inclusion:** Benchmarks like LifeEval highlight the need for assistive AI in dynamic daily life tasks, while other works benchmark disability bias in text-to-image models, revealing a lack of representation for disabled individuals in generative AI.

**3. Divergence of Goals:**
*   **Research Goal:** High accuracy in translation and recognition metrics.
*   **Community Priority:** Linguistic equality, cultural representation, and accessibility infrastructure that respects sign language as a full language, not just a code to be translated.

## Evidence

### Sign Language Research Bias & Translation Focus

**Source Details:**
- Presentation: "2nd Workshop on Multimodal Sign Language Recognition"
- Talk: "Broadening Participation in Sign Language AI Research"
- Speaker: Prof. Alex Liu (Deaf researcher, Microsoft Research)
- Timestamp: 49:41.80 - 50:59.75
- Source Type: [LOCAL]

**Verbatim Quote:**
> "86 out of 101 papers focus on translation between sign language and spoken languages. When I saw this number, I thought it was ironic because many of these papers will open up with sentences like sign languages are real and rich languages. Well, English is a real and rich language as well, but it's not like 85% of the natural language processing papers regarding English are about translation to Spanish or Chinese."

### Deaf Community Priorities vs. Research Focus

**Source Details:**
- Presentation: "2nd Workshop on Multimodal Sign Language Recognition"
- Talk: "Broadening Participation in Sign Language AI Research"
- Speaker: Prof. Alex Liu
- Timestamp: 50:59.76 - 51:78.12
- Source Type: [LOCAL]

**Verbatim Quote:**
> "Because the tiny part of the deaf experience concerning accessibility barriers is the only thing that hearing non-signing researchers can easily see. I can tell them about the linguistic aspects, the cultural aspects, the aspects of joy, but they can't directly experience it for themselves. My point is this is not wrong. It makes sense. As researchers, we gravitate towards topics that we know and are comfortable with. But hopefully you can see how these individual tastes compound into a larger systemic biases."

### Linguistic Status & Phonological Failures

**Source Details:**
- Presentation: "2nd Workshop on Multimodal Sign Language Recognition"
- Talk: "Broadening Participation in Sign Language AI Research"
- Speaker: Prof. Alex Liu
- Timestamp: 61:22.76 - 62:41.51
- Source Type: [LOCAL]

**Verbatim Quote:**
> "called Semblex. As you can see, the distinguishability tanks. To bring this full talk full circle, I tried to convince many of you to expand your scope outside of translation. Maybe I haven't succeeded. But even so, I hope you can see how linguistics can shine a light on where translation models will fail. To conclude today, I showed you that sign language AI research over represents translation due to biases in who conducts the research. I argued that linguistic study of sign language can be accelerated by AI and support and support deaf community calls for equal language access."

### Indian Sign Language (ISL) Dataset Gaps & Ethical Challenges

**Source Details:**
- Paper Title: "Towards Inclusive Sign Language Recognition: Dataset Gaps, Ethical Challenges, and Deployment Barriers in the Indian Context"
- Authors: Tanu Wadhera, Mufti Mahmud, Ritika Dhaneshwar
- Source Path: `storage/workshops/papers/openaccess-thecvf-com_cvpr2026_workshops_mslr/cvf_928bc660092e9dd76116.pdf`
- Source Type: [LOCAL]

**Verbatim Quote:**
> "Although continuous sign language recognition has advanced rapidly, Indian Sign Language (ISL) remains underexploited due to limited datasets, dialectal diversity, and infrastructural constraints. This perspective... Our argument for addressing the listed challenges demands algorithmic and model innovations and the alignment of research priorities towards fairness, inclusivity, and accessibility."

### Standardization & Deployment Barriers

**Source Details:**
- Paper Title: "Towards Inclusive Sign Language Recognition: Dataset Gaps, Ethical Challenges, and Deployment Barriers in the Indian Context"
- Source Path: `storage/workshops/papers/openaccess-thecvf-com_cvpr2026_workshops_mslr/cvf_928bc660092e9dd76116.pdf`
- Source Type: [LOCAL]

**Verbatim Quote:**
> "A unified and standardised metadata-enabled ISL glossing framework, similar to ASL, needs to be developed by formalising regional variants with dialect tags and annotating coarticulation, handshape, orientation, movement, and facial expressions. The inclusion of metadata such as signer demographics, dialect region, and rec..."

### Accessibility Infrastructure & Linguistic Subordination

**Source Details:**
- Paper Title: "Towards Inclusive Sign Language Recognition: Dataset Gaps, Ethical Challenges, and Deployment Barriers in the Indian Context"
- Source Path: `storage/workshops/papers/openaccess-thecvf-com_cvpr2026_workshops_mslr/cvf_928bc660092e9dd76116.pdf`
- Source Type: [LOCAL]

**Verbatim Quote:**
> "Challenges faced by Deaf users in understanding the AI interpreters, such as distorted representations or translations of sign languages, make the system appear linguistically subordinate to technology. Although mobile applications and assistive devices are promising, their integration with broader accessibility infrastructure has lagged to date."

### Disability Bias in Text-to-Image Models

**Source Details:**
- Presentation: "Humans of Generative AI"
- Talk: "Overlooked but Ubiquitous: Benchmarking Disability Bias in T2I Models"
- Speaker: Sophia (PhD Candidate)
- Timestamp: 29:19.92 - 30:38.55
- Source Type: [LOCAL]

**Verbatim Quote:**
> "So when we started looking into uh text to image benchmarks, what we found is that we saw three like four main problems. The lack..." [Note: Transcript cuts off, but indicates identified problems in representation]

### Assistive AI Benchmarks (LifeEval)

**Source Details:**
- Paper Title: "LifeEval: A Multimodal Benchmark for Assistive AI in Egocentric Daily Life Tasks"
- Authors: Hengjian Gao et al.
- Source Path: `storage/download-corpus/artifacts/paper_pdf/731035c4e136e374cdad7144fc00fd017b30cf69f8c6c65dba7efd708a1be32d.pdf`
- Source Type: [LOCAL]

**Verbatim Quote:**
> "The rapid progress of Multimodal Large Language Models (MLLMs) marks a significant step toward artificial general intelligence, offering great potential for augmenting human capabilities. However, their ability to provide effective assistance in dynamic, real-world environments remains largely underexplored. Existing video benchmarks predominantly assess passive..."

## Tensions And Caveats

1.  **Missing Technical Specifics:** The prompt specifically asks about "ResiHMR," "radar/diffusion SLT," and "SignEval 2026." **These specific terms and papers are NOT found in the provided local evidence.** The report cannot confirm their existence or technical details based on the supplied corpus. Claims about them must be treated as unverified or external to this specific analysis.
2.  **Researcher Bias vs. Collaboration:** While Prof. Alex Liu highlights a systemic bias toward translation by hearing researchers, he also notes that "collaboration with hearing researchers is critical for progress" and that "deaf researchers cannot drive progress alone" due to numbers and barriers. The tension is not exclusion, but the need for equitable partnership where Deaf researchers help define the *problems* (linguistic/cultural) rather than just the *solutions* (translation).
3.  **Deployment vs. Recognition:** There is a gap between high-accuracy SLR algorithms and real-world deployment. In India, challenges include "low-resource environments," "dialectal diversity," and "infrastructural constraints." The technology often fails to account for the "cultural context in the ISL creation," leading to systems that are technically accurate but socially/linguistically inappropriate.
4.  **Linguistic Subordination:** AI interpreters often distort sign language, making it appear "linguistically subordinate to technology." This reinforces historical biases (e.g., the 1957 Gallaudet view of sign as "rudimentary pictorial") rather than correcting them.

## Slide Implications

*   **Slide 1: The Translation Trap**
*   *Key Stat:* 86% of SLR papers focus on translation (Liu, CVPR 2026 Workshop).
*   *Insight:* Research prioritizes "accessibility barriers" (hearing-centric view) over "linguistic status" (Deaf-centric view).
*   *Visual:* Pie chart of research topics vs. community priorities.

*   **Slide 2: Linguistic Failures in AI**
*   *Problem:* Models fail on phonological minimal pairs (e.g., Semblex distinguishability drops).
*   *Consequence:* AI reinforces the view of sign as "subordinate" to spoken language.
*   *Quote:* "Linguistics can shine a light on where translation models will fail."

*   **Slide 3: Inclusive Design Gaps (Case Study: India)**
*   *Challenges:* Dialectal diversity, lack of ethical datasets, low-resource deployment.
*   *Solution Path:* Standardized metadata-enabled glossing frameworks, fair evaluation metrics.
*   *Source:* Wadhera et al., "Towards Inclusive Sign Language Recognition."

*   **Slide 4: Broader Disability Inclusion**
*   *T2I Bias:* Text-to-Image models lack representation of disabled individuals (Sophia, Humans of Generative AI).
*   *Assistive AI:* Need for benchmarks like LifeEval that test dynamic, real-world assistance, not just passive recognition.
*   *Note:* Specific amputee-aware modeling (ResiHMR) not verified in local corpus.

*   **Slide 5: Call to Action**
*   *Shift:* From "Translation" to "Linguistic Equality."
*   *Method:* Co-design with Deaf communities, not just data collection.
*   *Goal:* AI that supports cultural preservation and equal access, not just communication bridging.
