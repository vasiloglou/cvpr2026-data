## Answer

Unified Multimodal Models (UMMs) currently exhibit **pseudo-unification** rather than deep cognitive synergy. While architectural trends like HBridge and TUNA aim to merge understanding and generation into a single latent space, benchmarks reveal a persistent **discriminative-generative gap**. Models often demonstrate superior visual understanding but suffer from **capability degradation** or biased feature representations when forced to generate. The "unification" is frequently surface-level, where the shared representation is dominated by semantic understanding, leaving generative fidelity compromised. True synergy remains elusive, with models exhibiting divergent internal information patterns despite unified external interfaces.

## Evidence

### Pseudo-Unification and Divergent Internal Patterns

**Summary:** Research indicates that UMMs suffer from "pseudo-unification," where internal information patterns diverge despite a unified interface. Entropy probing reveals that models fail to transfer LLM-like reasoning to image synthesis, showing asymmetric encoding and split response patterns.

**Source Details:**
- Presentation: "Pseudo-Unification: Entropy Probing Reveals Divergent Information Patterns in Unified Multimodal Models"
- Presentation ID: cvf_f0607cfc7f728e7111dc
- Timestamp: N/A (Workshop Paper)
- Slide: N/A
- File paths: `storage/workshops/papers/openaccess-thecvf-com_cvpr2026_workshops_cveu/cvf_f0607cfc7f728e7111dc.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "Unified multimodal models (UMMs) were designed to synergize the creative reasoning of large language models (LLMs) with the fidelity-driven generation of vision models. In practice, however, this synergy remains elusive: UMMs fail to transfer LLM-like reasoning to image synthesis, exhibiting divergent response behaviors. We term this phenomenon pseudo-unification."

### Capability Degradation in Retrieval and Generation

**Summary:** Adapting generative MLLMs for discriminative tasks (like Composed Image Retrieval) causes "capability degradation," where native fine-grained reasoning deteriorates. This highlights a paradigm conflict between generative and discriminative objectives within unified frameworks.

**Source Details:**
- Presentation: "ReCALL: Recalibrating Capability Degradation for MLLM-based Composed Image Retrieval"
- Presentation ID: 67bbdb6799934064b91afecbd882416449995cc6341b589a9f7d6c2b1cd6cd96
- Timestamp: 0.00-290.00
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/67bbdb6799934064b91afecbd882416449995cc6341b589a9f7d6c2b1cd6cd96.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "When you compress a generative MLLM into a discriminative single-vector retriever, a paradigm conflict appears, and the model's native fine-grained reasoning deteriorates... We identify a critical challenge in adapting MLLMs to CIR, termed Capability Degradation, where the native compositional reasoning of the model deteriorates during retrieval-oriented fine-tuning."

### Understanding-Driven Intrinsic Rewarding and Performance Asymmetry

**Summary:** UMMs typically exhibit superior visual understanding but comparatively weaker generative capabilities. This asymmetry stems from independent training of understanding and generation modules, leading to negative transfer where gains in one task hinder the other.

**Source Details:**
- Presentation: "Learning to Generate via Understanding: Understanding-Driven Intrinsic Rewarding for Unified Multimodal Models"
- Presentation ID: a0cd2b45e7b0d6cab2189dac90f0257d6780f5ba940de30640ae56bcc163b90c
- Timestamp: N/A
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/a0cd2b45e7b0d6cab2189dac90f0257d6780f5ba940de30640ae56bcc163b90c.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "Despite their theoretical promise, a persistent capability gap exists: UMMs typically exhibit superior visual understanding but comparatively weaker generative capabilities... Recent studies show that optimizing two tasks together causes negative transfer, where gains in one task hinder the other. This antagonism challenges the core goal of UMMs—mutual enhancement across multimodal tasks..."

### TUNA: Encoder-Free Unified Representations

**Summary:** TUNA proposes removing the pre-trained visual encoder, using pixel embeddings directly. It aims to learn a single shared representation optimized jointly for both understanding and generation, contrasting with late-fusion strategies that bias features toward semantic understanding.

**Source Details:**
- Presentation: "TUNA: Taming Unified Visual Representations for Native Unified Multimodal Models"
- Presentation ID: 7195b324a56988cb4a2884459764d51918c9dc13434f8cce54eb97e0fc5ccaaf
- Timestamp: 0.00-0.00 (Talk) / N/A (Paper)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/7195b324a56988cb4a2884459764d51918c9dc13434f8cce54eb97e0fc5ccaaf.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "The above findings prompt us to further investigate why Show-o2’s dual-path fusion mechanism produces biased features toward semantic understanding... Show-o2’s unified representation exhibits a strong correlation with its understanding branch... but a very weak correlation with the generation branch... In contrast, TUNA’s unified design learns a single shared representation optimized jointly for both."

### HBridge: H-Shape Bridging of Heterogeneous Experts

**Summary:** HBridge uses an H-shape architecture to bridge heterogeneous experts for unified understanding and generation. It aims to remove gradient optimization conflicts between the two objectives, showing strong performance in both understanding and generation benchmarks.

**Source Details:**
- Presentation: "HBridge: H-Shape Bridging of Heterogeneous Experts for Unified Multimodal Understanding and Generation"
- Presentation ID: c369fee27f575494b3d45de2c551947961ad7a25ab52c10e2cbdf1df2a3f48a
- Timestamp: N/A
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/c369fee27f575494b3d45de2c551947961ad7a25ab52c10e2cbdf1df2a3f48a.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "It effectively remove gradient optimization uh conflicts uh between the two objects from the generation and understanding." (Note: This quote is from Talk [13], but HBridge paper [30] provides the architectural context).
> *From Talk [13]:* "both branches are allowed to interact and instruction information in the this multimodel self attention for now represents one of the strongest open sourced uh unified models um by the coping uh understanding and generation."

### Quantifying the Gap: Understanding vs. Generation

**Summary:** Benchmarks like those in "Quantifying the Gap" explicitly measure the disparity between understanding and generation capabilities within UMMs, revealing that models often excel at one while lagging in the other, particularly in complex reasoning tasks.

**Source Details:**
- Presentation: "Quantifying the Gap between Understanding and Generation within Unified Multimodal Models"
- Presentation ID: cvf_b0ff54cffb0dcef93801
- Timestamp: N/A
- Slide: N/A
- File paths: `storage/papers/proceedings/cvf_findings/cvf_b0ff54cffb0dcef93801.pdf`
- Type: [LOCAL]

**Verbatim Quote:**
> "Question During the harvest celebration in Korea, there is a kind of sports activity where people compete in strength to celebrate the harvest. Answer: Und: What is this activity? Gen: Generate a photo of this activity. This activity is Ssireum."

## Tensions And Caveats

1.  **Surface vs. Deep Unification:** While models like TUNA and HBridge claim unified representations, entropy probing (Evidence #11) suggests "pseudo-unification" where internal patterns diverge. The unification may be architectural rather than cognitive.
2.  **Encoder-Free Trade-offs:** TUNA removes visual encoders (Evidence #2, #18), arguing pixel embeddings beat encoders. However, this raises questions about the loss of pre-trained semantic richness and whether the "unified" representation is truly balanced or just shifted.
3.  **Capability Degradation:** Compressing generative models for discriminative tasks (Evidence #3, #15) leads to performance drops. This suggests that "unified" models may not be truly unified in their optimization landscape, suffering from negative transfer.
4.  **3D Nascent Stage:** Extending unification to 3D (Evidence #1, #10) is still nascent, with challenges in multimodal interleaved data and specialized representations. Current 3D UMMs may not yet exhibit the same depth of synergy as 2D models.
5.  **World Knowledge Deficits:** AEGIS (Evidence #9, #24) reveals severe deficits in world knowledge for most UMMs, indicating that unification does not automatically confer robust reasoning or factual grounding.

## Slide Implications

*   **Slide 1: The Illusion of Synergy:** UMMs show "pseudo-unification." Internal entropy probing reveals divergent information patterns despite unified interfaces.
*   **Slide 2: The Discriminative-Generative Gap:** Benchmarks consistently show superior understanding vs. weaker generation. "Capability degradation" occurs when adapting generative models for discriminative tasks.
*   **Slide 3: Architectural Solutions:** HBridge (H-shape) and TUNA (encoder-free) aim to resolve gradient conflicts and bias. TUNA uses pixel embeddings to learn joint representations, avoiding late-fusion biases.
*   **Slide 4: Future Directions:** Need for better probing methods (entropy probing), addressing negative transfer, and extending unified paradigms to 3D and world knowledge robustly.
