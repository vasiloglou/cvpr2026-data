# PixARMesh: Autoregressive Mesh-Native Single-View Scene Reconstruction

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/40089

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone. In this video, we introduce PixARMesh, an autoregressive mesh-native framework for single-view scene reconstruction. This work was done by Shang Zhang, Sohyun You, and Hongray Wu in collaboration with Lambda.

Let's first define the task, single-view scene reconstruction. Given a RGB image of an indoor scene, the goal is to recover the full 3D scene, including object geometry and spatial layout.

Prior work mainly follows two directions, holistic and compositional reconstruction. Holistic methods, such as Uni3D, reconstruct the entire scene as a whole. However, this can limit resolution and generalization because the full scene must be represented all at once. Compositional methods reconstruct objects separately, then place them back into the scene. Existing compositional methods make different trade-offs. Training-free methods, such as DeepPriorAssembly, rely on in-painted full observations. Methods such as DEPR generate objects in canonical object space, but need post-hoc layout optimization to place them back into the scene. Others like MIDI generate directly in scene space, but waste capacity on empty regions. Most also use SDF outputs, which require isosurface extraction before producing the final mesh.

PixARMesh is designed to combine the advantages we want. It uses partial observations, predicts object poses directly, and generates native meshes in canonical object space. This avoids post-hoc layout optimization, reduces wasted space, and eliminates SDF extraction.

At a high level, PixARMesh reconstructs an indoor scene from a single RGB image using one unified autoregressive framework. We first generate pose tokens for each object in the scene coordinate frame, determining where objects should be placed. We then generate mesh tokens in canonical object space, which are decoded directly into triangular meshes. In this way, we jointly model scene layout and object geometry as a single autoregressive sequence.

The conditioning pipeline starts from the input image. We use pre-trained models to estimate depth and segmentation, then back-project the depth map into 3D to produce point clouds for the full scene and each object instance. These point clouds are partial, and geometry alone can be ambiguous. To address this, we use a pixel-aligned point-cloud encoder that fuses 3D geometry with image features. For each 3D point, we start with a geometric feature. Since the point comes from an image pixel, we also know its image projection. This lets us sample the corresponding image feature and add it to the point embedding. As a result, the encoder uses both 3D structure and appearance cues, which helps when visible geometry is incomplete or ambiguous.

Next, we aggregate global scene context into each object representation. We use cross-attention. The object latent is the query, while the scene latent provides keys and values. This helps the model reason about layout, spatial relationships, and global scene consistency.

We represent the full output as one token sequence, a BOS token, pose tokens, a separator token, mesh tokens, and an EOS token. For object poses, we use a gravity-aligned 7-degree of freedom bounding box, covering center, scale, and rotation around the gravity axis. Instead of introducing a separate rotation vocabulary, we represent the box using its eight corner points. This lets us reuse the vocabulary from mesh generators. For geometry, we use mesh tokenization from base models such as EdgeRunner or BPT. Together, these choices allow poses and meshes to be generated in one unified autoregressive framework.

Finally, we show qualitative results from PixARMesh. The reconstruction is visualized autoregressively. Since vertices are sorted in ZYX order with Z as the gravity axis, each mesh appears to grow from bottom to top. All object instances are decoded simultaneously using batch decoding.

These results show that PixARMesh can reconstruct indoor scenes from a single image, producing object poses and native mesh geometry in a coherent compositional framework.

Thanks for watching. To learn more about PixARMesh, please visit our project page.
