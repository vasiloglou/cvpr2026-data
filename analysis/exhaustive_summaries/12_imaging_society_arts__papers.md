# Computational Imaging, Physical Modeling, and Vision for Society & Arts - papers

## Summary

Computational imaging and low-level vision are undergoing a paradigm shift driven by hardware-software co-design and physics-informed neural networks. Recent advancements highlight the integration of novel sensors—such as event cameras, spike cameras, and metasurface optics—with deep learning to tackle extreme imaging conditions like low-light, high-speed motion, and atmospheric turbulence. Researchers are moving away from purely data-driven, black-box restoration models toward architectures that explicitly model physical phenomena, including optical aberrations, diffraction, radiative transfer, and sensor noise. This physics-guided approach enables robust inverse rendering, relighting, and artifact reduction across diverse modalities (e.g., LiDAR, X-ray, hyperspectral). Concurrently, these technologies are making profound societal impacts, particularly in cultural heritage preservation—such as the digital restoration of ancient manuscripts, inscriptions, and deformed bamboo slips—and in shaping human engagement with art. Extensive benchmarking through challenges like NTIRE and PBVS continues to drive progress in real-world, unpaired, and zero-shot image restoration.

## Narrative

The field of computational imaging is evolving from treating cameras as fixed hardware to viewing them as dynamic, programmable components within end-to-end differentiable pipelines. To overcome the physical limitations of traditional sensors, researchers are increasingly adopting event cameras, spike cameras, and metasurface optics to capture high-speed, high-dynamic-range, and hyperspectral data. A major theme across the evidence is the departure from purely data-driven restoration toward physics-informed architectures. By explicitly modeling optical aberrations, atmospheric turbulence, and illumination physics, these models achieve superior generalization in real-world, out-of-distribution scenarios. This shift is particularly evident in the surge of zero-shot and unpaired learning frameworks that eliminate the need for perfectly aligned ground-truth data, a major bottleneck in low-level vision. Beyond technical benchmarks, these innovations are being deployed for societal good. The intersection of vision, society, and arts has emerged as a robust sub-field, utilizing computational imaging to digitally restore degraded cultural heritage artifacts—such as ancient manuscripts and bamboo slips—while also exploring how AI mediation shapes human engagement with art. The proliferation of NTIRE and PBVS challenges underscores a community-wide effort to solve compound, real-world degradations efficiently, paving the way for edge-deployable, high-fidelity visual systems.

## Key Points

- Integration of neuromorphic sensors (event and spike cameras) enables high-fidelity video reconstruction and deblurring in extreme dynamic and low-light scenes.
- Physics-guided deep learning is replacing black-box models by explicitly incorporating optical tolerances, diffraction, and radiative transfer for inverse problems.
- Hardware-software co-design utilizing metasurfaces and coded apertures is miniaturizing telephoto and hyperspectral cameras while maintaining high performance.
- There is a strong push towards unsupervised, unpaired, and zero-shot restoration frameworks to overcome the domain gap inherent in synthetic paired datasets.
- Computational imaging is actively applied to cultural heritage, enabling the restoration of ancient inscriptions, shredded manuscripts, and physically deformed artifacts.
- Novel sensing modalities like speckle vibrometry are being used to recover audio and hidden physical states (e.g., liquid levels) from micro-vibrations.
- Large-scale challenges (NTIRE, PBVS) are standardizing benchmarks for complex real-world degradations, including burst HDR, ambient lighting normalization, and nighttime dehazing.

## Tensions Or Contrasts

- Data-Driven vs. Physics-Informed: The tension between relying on large-scale foundation models (e.g., diffusion priors) versus embedding explicit physical constraints (e.g., optical tolerances, Retinex models) to prevent hallucination.
- Paired vs. Unpaired/Zero-Shot Learning: The reliance on synthetic paired datasets for training versus the push for unsupervised, unpaired, or zero-shot methods that handle real-world degradations without ground truth.
- Performance vs. Efficiency: The trade-off between heavy, high-fidelity generative restoration models and the need for lightweight, parameter-efficient networks for edge deployment (e.g., mobile ISPs).
- Algorithmic Bias vs. Infrastructural Bias in Heritage: The contrast between fixing algorithmic fairness and addressing the deep-rooted epistemic biases in historical cultural heritage documentation infrastructures.

## Open Questions

- How can we effectively scale computational imaging models to the extreme inter-photon-limited regime for ultra-high-speed videography?
- What are the optimal strategies for decoupling complex, compound real-world degradations (e.g., simultaneous noise, blur, and haze) without exponential computational overhead?
- How can generative priors (like diffusion models) be constrained to prevent 'over-generation' or hallucination of details in critical restoration tasks?
- How do we standardize data governance and mitigate historical epistemic biases when digitizing and restoring cultural heritage artifacts?

## Analysis Feed

### What To Emphasize

- The transition to hardware-software co-design, particularly using metasurfaces and neuromorphic sensors.
- The critical role of physics-guided neural networks in solving ill-posed inverse problems.
- The impact of NTIRE and PBVS challenges on standardizing real-world restoration benchmarks.
- The growing application of computer vision in cultural heritage preservation and arts.

### Representative Examples

- MetaTele (metasurface telephoto camera achieving a 0.44 telephoto ratio).
- EpiAgent (LLM-agent system for ancient inscription restoration).
- Ghosts in the Point Clouds (algorithmic suppression of internal-multipath glare in LiDAR).
- Flickerformer (transformer-based burst flicker removal exploiting periodicity and directionality).

### Risks Or Caveats

- Generative models hallucinating details in medical, scientific, or historical imaging where fidelity is paramount.
- The difficulty of acquiring perfectly aligned real-world paired data for training restoration models.
- Ethical and infrastructural biases embedded in cultural heritage datasets due to historical documentation practices.

## Notable Evidence

- Event and spike cameras enable high-fidelity video reconstruction and deblurring in extreme dynamic and low-light scenes by providing high-temporal-resolution motion cues. (`paper_abstract:19d2c8ec417a5bf581edb567ea0ff68effbbeb920072bc25140c567007147234, paper_abstract:296a1b1d7f266423a479078f3441f18c01a5cdf36e1a38abaf7a12084efef42c, paper_abstract:4172585f84a3e8f17aaec2423bb924ca53ea65dbc76abc8d055778a3d77d86c6, paper_abstract:db34073b88e52d3ddb71ae38802ab31ffa2fdd59326e4a4a3cb1fa10a3104f26`)
- Physics-informed models that explicitly account for optical aberrations, diffraction, and scattering outperform generic data-driven restoration networks. (`paper_abstract:27b432422a7733ef65695bb1b99d8f2fd38f42e5a733673d1b42794f0c70421e, paper_abstract:4c4bbabfb33f734a11ab2079877ac46f5685cd3d1e09459631fde8678e5e49bd, paper_abstract:a09bf9fe8b50d7a360d347b3312862a950f0d2a03f88e1ad55f34c36487a1b20, proceedings_paper:cvf_findings:cvf_03e1bed472aa75f00c69`)
- Computational imaging techniques are successfully applied to cultural heritage preservation, such as restoring deformed bamboo slips and shredded manuscripts. (`paper_abstract:4c42d872cc08f959b0d8fadc526f52e8b7375f1d2488c8dc90285232020809d1, paper_abstract:819518626aa4b045afd3b8352178dc64f224bf732f23be5a70cefedc326b0093, paper_abstract:f3fb0d915ccc6b5831e1e7764dfebc82b0858dbc2187b705e6faa06f47a3c9ae, workshop_paper:openaccess.thecvf.com/CVPR2026_workshops/SINT4CH:cvf_45e9472359f24e31b4ef`)
- Metasurface optics combined with computational reconstruction can drastically reduce camera form factors while maintaining high telephoto or hyperspectral capabilities. (`paper_abstract:7e30584cd2595e7729b1cc49798c4f54348b6bea92d4b54e13de2d9e8139724f, workshop_paper:workshop-site/36052:site_b57c3d6ee990fccbce4b`)
- Speckle vibrometry and optical interferometry allow for the recovery of sound and hidden physical states (like liquid levels) from surface micro-vibrations. (`paper_abstract:6c3535dc46f45d4d46410a6994484324162659c374544d9506044a314054d6bd, paper_abstract:abf6dd73af9b8d523dd4c69b80e800caf68efb7454b5fd8c51c578a3eaf7ea12, workshop_paper:workshop-site/36052:site_1d4db140788470626244`)
