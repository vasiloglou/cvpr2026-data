# Voxify3D: Pixel Art Meets Volumetric Rendering

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37288

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone. We present Voxify3D, pixel art meet volumetric rendering. This work is done by Yichen Huang, Jiawen Chen, Haozheng Chen, and Yulun Liu from National Yang Ming Chiao Tung University.

Voxel art is widely used in games, animation, and digital media. However, generating high-quality voxel art from 3D objects remains challenging. Existing methods often lose important semantic structure, produce blurry geometry, or fail to preserve clean voxel aesthetics. In contrast, Voxify3D converts 3D meshes into expressive voxel art while preserving important semantic details and style abstraction.

One key advantage of our method is controllable stylization. Users can flexibly adjust voxel resolution, palette, extraction strategy, and color quantity to create diverse voxel art style.

Existing voxelization methods still suffer from several limitations. Some methods generate noisy or inconsistency voxel structure, others fail to preserve important semantic features such as facial details or object articulation. Simple procedure voxelization often lose expressive appearance information and produce overly coarse results. As shown here, prior methods frequently generate blurry geometry or unstable stylization artifacts.

Our work is motivated by the observation that pixel art is fundamentally different from traditional pixel downsampling. Compared with nearest neighbor downsampling, pixel art preserves cleaner, abstract edge, and more expressive style structure. Therefore, instead of directly simplifying geometry, we use pixel art as the supervision signal for voxel optimization.

However, directly applying pixel art supervision introduces another challenge. Traditional perspective rendering cause pixel to voxel misalignment because rays are not parallel. This leads to blurry optimization gradients and unstable voxel stylization. To address this issue, we adopt orthographic rendering. Since orthographic rays are parallel, voxel location align precisely with pixel art supervision, enabling stable style voxel optimization.

Our framework consists of two stages. In stage one, we first optimize a coarse voxel radiance field using DVGO. Unlike NeRF methods based on MLPs, DVGO directly optimize explicit voxel grid for density and color. This stage establishes the initial geometry and appearance representation of the object through multi-view rendering supervision.

In stage two, we refine the voxel representation using orthographic pixel art supervision. We first generate six canonical view pixel art images from the input object. Then, the voxel grid is optimized using multiple supervision signals, including pixel loss, depth loss, alpha loss, and clip loss.

One key component of stage two is our patch-based clip-guided optimization. Instead of computing clip loss over the entire image, we randomly sample local patches during training. This helps preserve semantic structure under extreme discretization, such as facial features and the object identity. The clip loss encourages semantic consistency while still maintaining style abstraction.

Another important component is differentiable palette quantization using Gumbel-Softmax. Instead of directly predicting RGB values, each voxel predict logits over a predefined color palette. During training, we add random Gumbel noise to the color logits to construct noisy logits. These noisy logits are then passed through a temperature-controlled Softmax to produce differentiable discrete color probabilities. This allows the model to perform discrete color selection while still remaining fully differentiable for end-to-end optimization.

By combining orthographic supervision, semantic-aware optimization, and differentiable palette quantization, Voxify3D generates expressive voxel art with both abstract aesthetic and semantic fidelity.

We compare our method with several existing approaches. Compare with differentiable editing methods and procedure voxelization approaches, our method better preserves semantic structure while generating cleaner voxel abstraction. Existing methods often produce noisy detail, blurry structure, or unstable stylization artifacts. In contrast, Voxify3D achieve more coherent abstraction with clearer voxel boundaries and stronger semantic consistency.

We further evaluate our method using the clip-IQA framework, which measures semantic consistency between voxel rendering and texture descriptions. Average over 35 examples, Voxify3D achieve the best score among all compared methods.

We also conduct a user study with 72 participants evaluating visual appear, abstraction quality, and geometry preservation. Voxify3D is consistently preferred over existing methods across all evaluation categories. Finally, we conduct an additional color quantization study with 10 participants with art-related background. The results show that Gumbel-Softmax produce cleaner voxel boundaries and more visually coherent color regions, leading to a strong user preference over continuous color optimization.

Here we demonstrate voxel art generate using different palette extraction strategies. Different palette methods produce unique color clustering behaviors and stylization aesthetics while still preserving consistent voxel structure. We also analyze the effect of different palette size. Smaller palette lead to stronger abstraction, while larger palette preserve richer feature detail and color variation. Different voxel resolution further provide flexible control over abstraction and geometry detail. Lower resolution emphasize style abstraction, while higher resolution preserve finer semantic structures.

Beyond digital stylization, our method also demonstrates strong fabrication potential. Since Voxify3D produce discrete voxel structure with compact color palettes, the generated result naturally align with physical assembling applications such as Lego-style construction. This opens up exciting possibilities for physical toy design, 3D printing, and voxel-based creative workflows.

In summary, Voxify3D bridge pixel art supervision and volumetric rendering for style voxel art generation. Build your imagination in voxels. Thank you for watching.
