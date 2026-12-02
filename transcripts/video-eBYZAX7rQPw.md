# Splat-Based Metal Artifact Reduction in Cone-Beam CT via Compact Attenuation Modeling

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38465

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello, I'm Kisok Choi from KAIST. The title of our paper is Split-Based Metal Artifact Reduction in Cone Beam CT via Compact Attenuation Modeling. CT is a 3D imaging technique that reconstructs cross-sectional images from X-ray measurements. It is widely used in medical imaging and industrial non-destructive testing. Metal artifacts are a long-standing challenge in CT.
They appear as streak-like distortions caused by metals with energy -dependent attenuation. As shown in these examples, metal severely degrades reconstruction quality. The main cause is the mismatch between reconstruction assumptions and real X-ray physics. Conventional CT assumes attenuation follows the Beer-Lembert law and becomes a line integral after logarithmic transformation.
However, real X-rays are polychromatic and contain continuous photon energy components. This mismatch leads to severe artifacts. Existing methods can be grouped into three categories. Among them, physics-based methods are the most advanced approaches, but are computationally expensive and generate noisy output.
Our method follows the physics-based direction while achieving better quality and running much faster. Our method builds on a recent splat-based CT framework. The scene is represented with 3D Gaussians optimized to match simulated and measured projections. We extend this pipeline with a polychromatic projection model.
There are two major challenges. Neither the system response nor attenuation behavior can be represented with simple analytical functions. For system response, we adopted spec TR-based modeling from Poliner. For attenuation, we decomposed attenuation into mass density and mass attenuation coefficient or MAC.
We found that MAC can be represented using a Bézier curve controlled by a simple parameter u. This compact model accurately approximates attenuation across common materials. We assigned this attenuation parameter to each Gaussian and reformulated both projection and reconstruction accordingly. Please refer to the paper for implementation details.
We also apply total variation regularization and implementation backward gradient propagation. These are the synthetic results. We inserted iron into the lung scene and generated projection inputs. Our method effectively removes metal artifacts while preserving details.
We also evaluated our method on a real dataset with inserted metal. Compared with previous methods, ours produces cleaner reconstruction results. This video shows 3D reconstruction results. FDA suffers from severe metal artifacts because it does not model the underlying physics.
Polymer reduces artifacts but produces blurred and noisy structures. Our method consistently achieves the highest reconstruction quality. In the long scene, you can observe a similar tendency to that of the previous scene walnut.
In conclusion, we introduced a Gaussian spreading based metal artifact reduction framework with polychromatic projection and differentiable reconstruction. To make this practical, we proposed a compact attenuation representation using a Bezier curve. We additionally captured and released a real 3D dataset to encourage future research.
Thank you.
