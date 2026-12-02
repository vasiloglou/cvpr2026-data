# Layered 4D-Rotor Gaussian Splatting: A Compressed Representation for Long Dynamic Scenes

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/36256

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi everyone. This video presents layered 4d rotor Gaussian splatting, a compressed representation for long dynamic scenes. Long dynamic scenes matter for augmented reality, virtual reality, film production and interactive entertainment. They become practical only when they support compact storage and interactive novel view playback. There are three challenges.
Prior Dynamic Novel View Synthesis mainly handles short clips. Long videos increase storage and graphics memory, and compression must preserve visual fidelity and real-time rendering. For long dynamic scenes, our method organizes four d Gaussians in time and loads only frame relevant ones.
It combines layered representation, efficient training and compact compression with factorized covariance quantization, layered vector quantization and residual codebook quantization. The layered bucket structure separates four d Gaussians by temporal extent and mean time. For each time stamp, only the current buckets and their immediate neighbors are required for rendering.
The training framework uses central processor buckets and a graphics processor double buffer. It loads visible Gaussians into the graphics processor render buffer and offloads inactive Gaussians back to central processor buckets. Now we show a novel view synthesis result. Please focus on the temporal stability and view consistency.
Here is a qualitative comparison on the Neural 3D video dataset. The compressed variant stays close to the uncompressed model. Here is the self cap dataset. Even after strong compression, the long dynamic sequence remains coherent during playback.
Across the neural three d video and self cap data sets, ours large and ours small achieve more than twenty times compression while preserving visual quality and improving rendering speed. In summary, the method makes long dynamic scenes practical by connecting long duration scalability, compact storage and high fidelity real time rendering.
