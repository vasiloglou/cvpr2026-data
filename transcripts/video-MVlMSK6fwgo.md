# ShapeAR: Generating Editable Shape Layers via Autoregressive Diffusion

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39745

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Represent ShapeAR, generating editable shape layers via autoregressive diffusion.

Visual arts exist in two forms: raster, which is grid of pixels, jagged when zoomed in and not editable. Vector art, which is designed using mathematical paths, it is crisp when zoomed in and editable. But most of the images live in raster format. We want to convert them into editable vector arts.

Let's see how an artist create an art. First, they create the layers with complete shapes and then they stack layer in their Z order.

Now, flip it. Given the raster, can we recover those layers with complete shapes in their Z order? Prior methods only trace visible boundaries, hence the shapes are fragmented. ShapeAR recovers editable layer output with complete shape.

There are three things which make this problem hard. First, the problem is under-constrained. There exist multiple decomposition for the same image. Second, is variable shape count. One image can be explained with three shapes while another with 20. Third, is that the shapes which are generated should look like what an artist would draw.

Here is how ShapeAR is addressing each problem. We frame the problem as a diffusion-based generative task. We generate autoregressively to handle variable shape counts. We train on artist data and we predict complete shapes even when occluded.

So, how do we represent these shapes? A shape is an RGBA primitive. We group non-overlapping shapes into layers, each layer cleanly vectorizable into SVG paths. An image is the composite of all layers bottom to top. The model works in a VAE latent at 16 times compression.

Here is one inference step. The condition encoder takes two inputs: the target image and the partial composite, which is composite of layers model has generated from earlier steps. A diffusion transformer generates the next four layers as latent tokens. The VAE decoder decodes them into RGBA layers. We composite these layers on the previous composite and loop.

Now, let's see the loop running. Input is this vampire face. At step zero, we start with an empty composite. The model generates the first set of layers. At step one, it sees both the target image and the partial composite and generates the next set. Same at step two. By step three, the model generates empty layers. Its alpha channels are essentially zero and we stop. The composite matches the target.

Our training has two stages. We pre-train the VAE on layers. It encodes color and transparency together. Then, we train the diffusion transformer via pro-matching, where for each SVG in our dataset, we sample a random position in the layer sequence and predict the next K layers conditioned on the full image and the partial composite up to that point.

To measure the generation quality, we have three metric codes: standard pixel reconstruction, L1, 1 minus SSIM, and LPIPS. We introduce two shape-level quality metric: symmetry and convexity, and KID to measure the overall distribution of generated shapes.

Our model achieves state-of-the-art reconstruction across four prior baselines. Against the commercial baseline Adobe Illustrator, our model produces more convex and symmetric shapes. And as the complexity grows, Illustrator reconstruction degrades sharply, while ShapeAR stays nearly flat.

Here are some diverse input decomposed into complete shape layers. Full hair, full face, full house roof recovered even when occluded.

And these are some head-to-head comparison with the prior methods. There are two limitations to our approach. First, our model outputs RGBA layers, not SVG paths, so there is a shape-to-SVG conversion step required downstream. Second, the current formulation cannot handle self-intersecting geometries.

Three takeaways from this work. First, vectorization can be framed as a generative problem, predicting full shapes from a learned latent space. Second, autoregressive generation handles arbitrary shape counts naturally because the model simply takes more steps for more complex scenes. And third, recovering complete shapes even when they are occluded in the input is what makes the output editable for designers. Thank you.
