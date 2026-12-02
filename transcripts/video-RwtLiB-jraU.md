# TEXTRIX: Latent Attribute Grid for Native Texture Generation and Beyond

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39959

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

We present TexTrix, a latent attribute grid framework for native texture generation and beyond, to create high-fidelity textures for 3D assets. First, we introduce a native 3D attribute grid. This sparse voxel field stores diverse properties, such as color, semantics, and PBR materials. Second, we employ a sparse attribute VAE to compress this grid into a compact latent space. Finally, our diffusion transformer generates attributes using a novel sparse latent conditioning strategy. By projecting the input image into 3D space, we ensure robust alignment and high-fidelity quality. Compared to state-of-the-art methods, TexTrix eliminates projection artifacts, achieving superior fidelity and strict alignment with the input view. Against leading commercial models, our method excels in occluded regions. Notice the clean details under the neck and inside the box, areas where fusion-based methods typically fail, demonstrating our superior global consistency. For segmentation, our attribute grid delivers sharp boundaries, preserving fine geometric details on complex meshes. Thanks for watching.
