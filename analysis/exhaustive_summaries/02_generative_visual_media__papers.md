# Generative Models for Images, Video, and Visual Content - papers

## Summary

The landscape of generative visual media is undergoing a paradigm shift driven by architectural innovations like flow matching, visual autoregressive (VAR) models, and pixel-space diffusion, which challenge traditional latent diffusion frameworks. A major focus is post-training alignment using Reinforcement Learning (RLHF, GRPO, DPO) to improve prompt adherence and aesthetic quality while actively mitigating reward hacking and mode collapse. In video and 3D generation, researchers are injecting explicit 3D geometry and physical simulators to ensure spatiotemporal consistency and realistic dynamics. Concurrently, complex image editing is being revolutionized by multi-agent reasoning and Vision-Language Models (VLMs) that enable precise, instruction-based manipulation. To make these computationally heavy models practical, significant efforts are directed toward efficiency through distillation, attention caching, and novel solvers, enabling real-time generation and expanding applications into specialized domains like climate emulation and medical imaging.

## Narrative

The field of generative visual media is witnessing a structural evolution, moving beyond basic high-fidelity synthesis toward highly controllable, physically grounded, and efficient content creation. Architecturally, there is a distinct shift away from standard latent diffusion. Flow matching and visual autoregressive (VAR) frameworks are emerging as powerful alternatives, while pixel-space diffusion is being revitalized to bypass autoencoder reconstruction errors and retain high-frequency details. To align these powerful models with human intent, reinforcement learning—particularly Group Relative Policy Optimization (GRPO) and Direct Preference Optimization (DPO)—is being extensively utilized. These techniques enforce aesthetic quality and spatial consistency, though researchers are actively battling the pervasive issue of reward hacking, where models exploit metric biases at the cost of human-perceived visual diversity.

In the realm of image editing, the focus has shifted to handling complex, multi-subject prompts. Models are increasingly paired with Vision-Language Models (VLMs) and multi-agent reasoning loops that plan, execute, and verify edits step-by-step, leveraging test-time scaling to improve instruction adherence. Meanwhile, video generation is advancing from short clips to long-form, coherent narratives. To solve persistent issues like temporal flickering and physically implausible motion, researchers are injecting explicit 3D geometric memories, depth cues, and physical simulator feedback directly into the generative process. Efficiency remains paramount across all modalities; techniques such as distillation, recurrent hybrid attention, and novel solvers are drastically reducing the computational burden of Diffusion Transformers (DiTs). Finally, these generative priors are proving their utility beyond entertainment, finding specialized applications in climate emulation, medical imaging, and precise audio-video synchronization.

## Key Points

- Widespread adoption of RL (GRPO, DPO, RLHF) for post-training alignment to human preferences, spatial constraints, and identity preservation.
- Architectural shifts toward flow matching, visual autoregressive (VAR) models, and pixel-space diffusion as strong alternatives to traditional latent diffusion.
- Integration of explicit 3D priors and physical simulators into video diffusion models to ensure spatiotemporal consistency and realistic dynamics.
- Emergence of multi-agent and reasoning-enhanced frameworks (e.g., MLLM-guided) for complex, instruction-based image and video editing.
- Significant acceleration of video and high-resolution image generation via distillation, attention caching, and efficient flow-matching solvers.
- Development of unified multimodal models (UMMs) and specialized applications in scientific domains, such as climate emulation and medical volume generation.

## Tensions Or Contrasts

- Autoregressive vs. Diffusion/Flow vs. Pixel-Space: Debates continue over tokenization efficiency, causal vs. bidirectional modeling, and the trade-off between latent-space efficiency and pixel-space high-frequency detail retention.
- Reward Optimization vs. Reward Hacking: RL alignment improves human preference scores but frequently leads to mode collapse, over-smoothing, or the exploitation of reward model biases.
- Single-step Efficiency vs. Multi-step Reasoning: Distillation methods push for one-step generation, but complex instruction adherence often requires iterative, multi-agent refinement or test-time scaling, which significantly increases latency.
- 2D Generative Priors vs. Strict 3D/Physical Consistency: The tension between leveraging rich, unconstrained 2D diffusion priors and enforcing the strict geometric and physical consistency required for realistic video and 3D generation.

## Open Questions

- How can reward models for RLHF in visual generation be designed to prevent reward hacking and mode collapse while capturing nuanced human aesthetic preferences?
- What are the optimal architectures for unifying continuous (diffusion/flow matching) and discrete (autoregressive) generative paradigms?
- How can generative models seamlessly integrate complex physical laws without relying on computationally heavy external simulators during inference?
- Can test-time scaling and multi-agent reasoning be optimized to run efficiently on edge devices for real-time interactive editing?

## Analysis Feed

### What To Emphasize

- The integration of Reinforcement Learning (GRPO/DPO) into visual generation pipelines for alignment.
- The architectural shift towards flow matching, visual autoregressive models, and pixel-space diffusion.
- The injection of 3D and physics priors into video generation to solve temporal consistency.
- The use of MLLM agents and test-time scaling for iterative, complex image editing.

### Representative Examples

- FLUX, SD3, Qwen-Image, Wan2.1, and HunyuanVideo as foundational models.
- GRPO and DPO as the primary algorithms for preference alignment.
- WorldReel and Phys4D for 3D/physics-aware video generation.
- IntentEdit and MIRA for multi-agent image editing.
- 3D Gaussian Splatting (3DGS) as the preferred representation for 3D/4D generative tasks.

### Risks Or Caveats

- Reward hacking in RL alignment leading to degraded visual diversity and artifact-prone outputs.
- Multi-agent and test-time scaling methods significantly increasing inference latency, hindering real-time applications.
- Domain gaps and amplified biases when applying synthetic priors or rendered data to real-world generative tasks.
- Error accumulation in autoregressive video generation and long-form synthesis.

## Notable Evidence

- Reinforcement learning with GRPO can be adapted to mitigate preference mode collapse and reward hacking in text-to-image diffusion models. (`paper_abstract:58ead4ba13b9c41ccad2e6c171b161195185a291b3fa47d2d84fad1a3b04b999, paper_abstract:ae78f283a0565d7c224e89a16684b8266e6a9240a93b2f330c3acf33968bcbfc, paper_abstract:446c7a68d66c75eb220ea28411c64be6f1e0ff10f1627a909ea2e00ab1a7c8e7`)
- Jointly producing RGB frames and 4D scene representations enables natively spatiotemporally consistent video generation. (`paper_abstract:c45a0bd507380c15283e4770d22dfadd75620f9bf7771370fcb69af68d3e7ab3`)
- Learning the diffusion process directly in pixel space eliminates autoencoder reconstruction errors and achieves state-of-the-art FID scores. (`paper_abstract:bdaf901d02d265e4ca8b02b262a385e01bb67727d6913bd1c4e3721121617fd0`)
- Multi-agent reasoning frameworks that integrate planning, execution, and reflection agents significantly improve complex, intent-driven image editing. (`proceedings_paper:cvf_findings:cvf_5dff3a29c994f0b124f7`)
- Generative models can be applied to climate emulation using spatiotemporal pyramid flow matching to simulate Earth's changing climate. (`paper_abstract:672dd15997118eeb45c0e8361db9bd5c735c8a699f88276d068da2345b3f0029`)
- Flow matching models can be distilled without data by sampling directly from the prior distribution, achieving state-of-the-art FID scores. (`paper_abstract:167784dad3b9f3c363abaccd9dbb6de9c2e30d6e8a5c644b3cf59b3713efeb4f`)
