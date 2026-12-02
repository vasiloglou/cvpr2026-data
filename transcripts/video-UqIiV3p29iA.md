# SketchDeco: Training-Free Latent Composition for Precise Sketch Colourisation

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/36458

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi everyone and welcome. My name is Chaitat Utintu. In this video, I'm going to walk you through SketchDeco, our CVPR paper on training-free latent composition for precise sketch colourisation. We're going to cover the problem, the methods, and some results. Let's dive in.

Region-specific colour control is the core challenge. Text prompts are spatially ambiguous, so they often produce colour bleeding and semantic errors, as the control net shown on the left. Existing methods trade off control against quality. Our goal is precise spatial and chromatic control without any fine-tuning or training, shown on the right.

Our method takes three inputs: a sketch, region masks specifying where each colour applies, and colour palettes of hex codes specifying which colour to use. A divide-and-conquer pipeline, global then local colourisation, produces the region's precise result in 15 to 20 inference steps.

The framework separates global consistency from local control. The global stage generates colourised images that preserve sketch identity and palettes. The local stage composes the masked regions and refines them through latent space composition. Both stages use frozen Stable Diffusion and ControlNet, so there's no training in the pipeline.

The global stage builds a text prompt automatically, with two visual question answering, predict the sketch class. A KD3 maps each palette hex code to its nearest CS3 colour name. Scribble ControlNet with Stable Diffusion then generates one globally colourised image per palette, plus a palette 3 auxiliary image used as a background in local stage composition.

The pipeline blends global previews in pixel space, so the interaction is interpretable. For each palette, multiple seeds give several candidates. The user inspects, regenerates, and selects the preferred foreground and background combination. This supports rapid exploration in design domains such as interior design.

The local stage applies each mask to its globally colourised image and composes them onto the background, giving the composite image I star. We invert it to a latent with DPM-Solver++ using an exceptional prompt for accurate inversion. Gaussian noise is added only on the transitional regions to smooth boundaries. Self-attention injection, controlled by scaling factor tau, balances colour fidelity against blending. We set value of scaling factor to 0.4.

We then evaluate our methods on Press 365 indoor and outdoor, Danburu, and Pascal VOC. SketchDeco achieves the best FID score and the best DCC debut on all four datasets, indicating the highest realism and colour palette fidelity. Qualitatively, it gives sharper sketch fidelity and more coherent backgrounds than our competing methods.

On in the wild sketches from free pick.com, our method generalizes across diverse categories with no per-category tuning. Colours follow the user-defined masks and palettes, rather than real-world appearance, giving the user direct chromatic control.

In summary, SketchDeco is a training-free, region control, sketch colourisation method running in under 20 steps on single GPU. The QR code below links to our project page.
