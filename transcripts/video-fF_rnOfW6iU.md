# Depth Peeling for High-Fidelity Gaussian-Enhanced Surfel Rendering

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38298

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

We propose d p g s, a fast and high fidelity novel view synthesis method based on Gaussian enhanced Surfel rendering with depth peeling. It combines two d opaque surfels with semi transparent boundaries for coarse geometry and three d Gaussians around surfels to enrich fine details. d p g s performs sort free rendering in two passes: first, it performs three layer depth peeling of surfels using the standard graphics pipeline to obtain Surfel colors and per layer depth and transmittance maps.
Galcieans are then splat in a sort free manner under depth testing, with their weights modulated by transmittance values queried from transmittance maps, producing the final results. Now we show our experimental results compared to state of the art methods.
Here we show our popping free rendering compared to other baselines.
Here we compare our Surfel Gaussian decomposition rendering with GES method. After that, we explore the canopies and the canopies of the trees. We see the canopies of the trees. We see the canopies of the trees.
