# Computational Imaging, Physical Modeling, and Vision for Society & Arts - transcripts

## Summary

The intersection of computational imaging, physical modeling, and vision for society and arts is defined by a paradigm shift toward hardware-software co-design and the integration of physical laws into deep learning frameworks. Researchers are moving beyond traditional image signal processing by developing differentiable acquisition systems that jointly optimize optical hardware—such as metasurfaces, programmable LED arrays, and single-bit sensors—with neural reconstruction algorithms. This enables breakthroughs in hyperspectral imaging, high-speed volumetric capture, and complex material reflectance modeling from sparse measurements. Concurrently, generative models (e.g., diffusion) are being repurposed as powerful priors for ill-posed inverse problems, tackling extreme degradations like SPAD sensor shot noise and atmospheric turbulence. However, a core tension remains between the visual plausibility of data-driven generative outputs and the strict physical accuracy required for scientific imaging and digital twins. To bridge this gap, methods are increasingly embedding physical laws—such as optical diffraction, Zernike polynomials, fluid dynamics, and FMCW radar wave propagation—directly into neural architectures. Beyond technical imaging, these advancements are profoundly impacting society and the arts, enabling the digitization and reconstruction of cultural heritage (e.g., archaeological fragments), the automated assessment of traditional art forms, the deployment of conversational AI for reflective museum experiences, and the creation of physically realizable generative art like 3D-printable mirror illusions.

## Narrative

The field of computational imaging is undergoing a fundamental transformation driven by the fusion of physical optics and deep learning. A major theme is 'differentiable acquisition,' where the entire imaging pipeline—from the physical sensor and illumination to the final digital reconstruction—is optimized end-to-end. Systems like Lumis and Metaspectral+ exploit optical phenomena like chromatic aberration and broadband metasurfaces to enable fast, light-efficient hyperspectral imaging. This co-design extends to novel sensor paradigms, such as event cameras and single-photon detectors, which enable robust video reconstruction in near-darkness and high-speed environments.

In parallel, the community is grappling with the limitations of purely data-driven generative models. While diffusion models serve as powerful priors for inverse problems like denoising and turbulence mitigation, they often produce visually pleasing but physically inaccurate results—hallucinating details that compromise scientific or archival integrity. To address this, researchers are injecting strict physical models into neural frameworks. For instance, models like Optico utilize diffraction integrals to optimize semiconductor masks, atmospheric turbulence is mitigated using Zernike polynomials, and millimeter-wave (FMCW) radar imaging adapts neural radiance fields to model wave transmittance and specular reflections for seeing through occlusions.

As these low-level vision techniques mature, their societal and artistic impact broadens significantly. In the cultural heritage sector, AI is moving beyond simple digitization. Conversational agents are mediating deep, reflective engagements with museum artifacts, while computational techniques are reconstructing irregular archaeological fragments from Pompeii and assessing the brush stroke quality of traditional Japanese calligraphy. Furthermore, generative models are being constrained by physical realizability to create tangible art, such as 3D-printed mirror illusions. However, this intersection highlights a critical need: developing evaluation metrics that capture both physical accuracy and human perceptual quality, ensuring that AI-generated media remains faithful to artistic intent and physical reality without introducing hallucinatory artifacts.

## Key Points

- Differentiable acquisition systems are jointly optimizing physical hardware (e.g., metasurfaces, coded apertures) and software decoders, drastically reducing the measurements needed for hyperspectral imaging and material reflectance capture.
- Physical laws—including optical diffraction, Zernike polynomials, and FMCW radar wave propagation—are being embedded directly into neural networks to solve complex inverse problems and prevent generative hallucinations.
- Extreme computational imaging is advancing through the use of single-photon detectors (SPADs), event cameras, and 1-bit sensors, allowing for robust reconstruction in severe photon-limited and high-speed dynamic environments.
- Generative diffusion models are being adapted as robust priors for complex inverse problems like spatially correlated sensor noise and atmospheric turbulence, though they risk producing physically inaccurate 'digital cousins'.
- Vision-language models and conversational AI are transforming cultural heritage engagement, shifting museum interactions from passive audio guides to active, reflective dialogues grounded in visual analysis.
- Generative AI is being constrained by physical realizability to produce tangible art and engineering designs, such as 3D-printable mirror illusions and aerodynamic shapes optimized for stable airflow.
- Frontier Vision-Language Models (VLMs) currently struggle with low-level computational imaging tasks (e.g., compressive sensing, lens design), highlighting a critical gap in foundation model capabilities.

## Tensions Or Contrasts

- Data-Driven Hallucination vs. Physical Accuracy: Generative models produce visually plausible images but often fail to respect physical laws (e.g., accurate shadows, epipolar geometry), necessitating physics-informed constraints for scientific or archival tasks.
- Dense Sampling vs. Computational Reconstruction: Traditional high-quality imaging relies on dense, exhaustive sampling, whereas modern computational imaging seeks to use sparse, noisy, or 1-bit measurements coupled with strong algorithmic priors to save power and bandwidth.
- End-to-End Black Boxes vs. Interpretable Physical Pipelines: There is an ongoing debate between using massive, end-to-end neural networks for tasks like relighting and using modular, physically grounded pipelines that explicitly decompose scenes into albedo, normals, and illumination.
- Human Perception vs. Machine Perception: Image restoration techniques optimized for human viewing (e.g., standard denoising) often differ significantly from those optimized for downstream machine tasks (e.g., robotic perception in adverse weather).

## Open Questions

- How can we effectively benchmark and improve the reliability of Vision-Language Models (VLMs) on low-level, physics-based computational imaging tasks where they currently hallucinate?
- How can we develop automatic, objective metrics to evaluate abstract aesthetic qualities and topological entanglement in AI-generated physical art?
- How can generative AI tools be seamlessly integrated into professional creative workflows while ensuring material feasibility and adherence to organizational design systems?
- How can the cross-modal gap between asynchronous event streams and synchronous frame-based images be fully bridged without losing the unique advantages of either modality?

## Analysis Feed

### What To Emphasize

- The shift towards hardware-software co-design (differentiable acquisition) in computational imaging.
- The critical need to embed physical laws (optics, wave propagation, light transport) into neural networks to prevent generative hallucinations.
- The repurposing of generative models (diffusion, flow matching) as priors for solving complex physical inverse problems.
- The expanding role of computer vision in society and arts, moving from passive digitization to active, conversational, and physically realizable artistic engagement.

### Representative Examples

- 'Lumis' and 'Metaspectral+' for fast hyperspectral imaging using chromatic focal stacks and metasurfaces.
- 'Optico' for embedding diffraction integrals into neural networks for lithography simulation.
- 'MM-Norm' for millimeter-wave neural radiance fields enabling non-line-of-sight 3D reconstruction.
- 'AutoMia' for generating physically realizable 3D-printable mirror illusions.
- The 'GAP Benchmark' for reconstructing irregular archaeological fragments from Pompeii.

### Risks Or Caveats

- Generative priors in restoration tasks risk hallucinating arbitrary content, producing 'digital cousins' rather than true 'digital twins' if they lack strict physical accuracy.
- Evaluating AI-generated art or CG quality using only numerical scores (like PSNR/SSIM) fails to capture the nuanced, multi-dimensional nature of human aesthetic perception.
- Sim-to-real gaps remain a significant hurdle in computational imaging, especially for complex phenomena like atmospheric turbulence or millimeter-wave radar noise.
- AI outputs in creative fields must be carefully vetted by human designers for material feasibility, as models lack real-world physical intuition.

## Notable Evidence

- Chromatic aberration can be repurposed as an optical encoding mechanism for fast, light-efficient hyperspectral imaging using off-the-shelf lenses. (`event_media_caption:7NpMzIb3nIc:segment:00025, event_media_caption:7NpMzIb3nIc:segment:00026`)
- Embedding optical diffraction theory into neural networks via complex convolution significantly improves mask optimization for semiconductor lithography. (`event_media_caption:0kkGkkQX3c0:segment:00002, event_media_caption:0kkGkkQX3c0:segment:00004`)
- Differentiable acquisition systems that jointly optimize hardware (e.g., lighting patterns) and software decoders significantly reduce the time and data required for high-quality material reflectance reconstruction. (`event_media_caption:yt-organizer-channels-20260917-caption:QsUUquWD9eY:segment:00030, event_media_caption:yt-organizer-channels-20260917-caption:QsUUquWD9eY:segment:00033`)
- Millimeter-wave radar can be combined with neural radiance fields (NeRFs) to reconstruct hidden 3D geometry by modeling physical wave propagation, transmittance, and specular reflections. (`event_media_caption:yt-organizer-channels-20260917-caption:iNh4LRrXfsc:segment:00052, event_media_caption:yt-organizer-channels-20260917-caption:iNh4LRrXfsc:segment:00058`)
- Frontier Vision-Language Models (VLMs) currently exhibit significant hallucinations and structural errors when applied to low-level computational imaging tasks like compressive sensing and lens design. (`event_media_caption:r7-caption-recovery:DJ5zUeSHqB0:segment:00045, event_media_caption:r7-caption-recovery:DJ5zUeSHqB0:segment:00058`)
- Conversational AI systems in museums shift visitor engagement from passive listening to active, reflective interpretation of artworks, improving emotional response. (`event_media_caption:6okpLAfBfcc:segment:00014, event_media_caption:6okpLAfBfcc:segment:00016`)
- Computational imaging techniques can bridge the gap between idealized puzzles and real-world cultural heritage reconstruction by modeling irregular archaeological fragments. (`event_media_caption:yt-site-backlog-20260917-gemini:zodAU0302fo:segment:00000`)
