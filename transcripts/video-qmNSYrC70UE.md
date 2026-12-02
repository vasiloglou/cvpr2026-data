# Clair Obscur: an Illumination-Aware Method for Real-World Image Vectorization

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/36638

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Good morning everyone, I'm Linxin Yue from Peking University. Today I'm going to present our work, Clamp Oscillator: An Illumination-Aware Method for Real-World Image Vectorization.
Image vectorization aims to convert raster images into editable and scalable SVG representations. Existing methods work well on simple graphics such as icons or emojis. However, for real-world images, they usually face a major challenge. To reproduce complex illumination and tonal variations, previous methods often generate a large number of fragmented pieces.
with vector paths. As a result, the produced SVG becomes difficult to edit and loses semantic conciseness. Interestingly, the artists traditionally addresses this complexity in real world images using the principle of chiaroscuro. For example, both the classical painting and modern animation use tone variations within the same semantic regions, such as skin.
And higher to convey light shade structure, this observation inspired our work.
Another key observation comes from intrinsic image decompositions. An image can be separated into three components: albedo, shade, and light. The albedo layer captures the true color of surface without any lighting effects. The shade layer contains shadows and the light falloff, and the light layer captures highlights and reflections. This decomposition naturally provides semantically meaningful
meaningful layers which are suitable for vector representation and editing. Based on these ideas, we propose SILVAC, an illumination-aware vectorization framework. To our knowledge, this is the first work that introduce intrinsic decomposition into image vectorization.
Instead of mixing everything into RGB regions, we decompose the SVG into albedo, shade, and light layers. This allows us to achieve both higher visual fidelity and more semantically concise vector structures. As a result, the generated SVGs are also much easier to edit.
Here is the overall pipeline of the OVC. Actually it's quite simple. As shown in this picture, our method contains three main stages. First we initialize albedo and illumination layers. We initialize the albedo layer with an intrinsic image model and the illumination layer with symmetric parameterization. Next we jointly optimize both layers.
Using differentiable rendering, the optimization includes a structure loss for geometric consistency and a reconstruction loss for image fidelity. Finally, we refine the illumination layer and separate it into shade and light layer. Now we have three layers, albedo, shade and light. The final SVG is composited by these layers.
using native SVGA blending modes. Here are our experiment results. We compare SILVAC with previous vectorization methods.
Under the same path budget, previous methods often produce fragmented vector paths. In contrast, you can see in these pictures, Silk wipe reconstructs more complete semantic regions and preserves fine illumination details. For example, look at the child's eyes and mouth, and the vegetables, they are represented much more naturally.
Our methods also achieves better perceptual quality across different data size and past budgets. Importantly, we achieve this results using fewer vector paths.
A key advantage of our method is that the layers are easy to interpret. Silo-like first builds an intrinsic amplitude layer to capture material identity. Then it progressively adds shade and light layers to model illumination. This process closely follows the clear obscure principle.
Compared with previous methods like layer-wise, our vector organization is much cleaner and more semantically meaningful.
Our method also greatly improves editability. In this example we only modify the armature layer while keeping the shade and light layer fixed. After recoloring, you can see that the illumination structure of this car remains consistent. This means we can perform flexible appearance editing without destroying the original illumination effects. Moreover, because the representation is semantically concise,
As only a few vector paths need to be modified, this is much more efficient compared with previous methods.
To conclude, the key takeaway of our work is: instead of representing illumination using many fragmented RGB shapes, we decompose the input image into albedo, shade and light as separate vector layers. This makes SVG representation not only more visually faithful, but also much cleaner and easier to edit. More importantly, we believe illumination-aware decomposition.
can become a new career for real -world image vectorization. Thank you.
