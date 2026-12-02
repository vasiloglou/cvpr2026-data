# Order Matters: 3D Shape Generation from Sequential VR Sketches

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39828

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone. Welcome to our presentation, Order Matters: 3D Shape Generation from Sequential VR Sketches.

VR sketching is useful for 3D design because it offers a fast and intuitive way to prototype the shape designs. By drawing directly in the 3D space, it also eliminates the perspective ambiguities and occlusions. Despite its promise, VR sketch-based shape generation also faces three main challenges. First, collecting real sketch and shape pairs is costly. Therefore, the only public benchmark dataset has limited data in a single category. Second, human sketches naturally include spatial inaccuracies from perspective and depth perception errors. This leads to the geometric misalignment between the sketch and reference shapes, and this could complicate the training and evaluation. Third, most of the existing works treat sketches as unordered point clouds. However, stroke, order, and length encode important information about connectivity, structure, and design intent, and therefore should not be neglected.

Here we summarize our contributions. First, we propose an automated pipeline to synthesize 3D sequential sketches from arbitrary 3D shapes. This leads to over 20,000 paired samples for large-scale training. We additionally collect 900 real VR sketch-shape pairs across four categories. We use a custom VR sketching interface with surface snapping to reduce the drawing errors. And last, we propose VR sketch-to-shape model, a sketch-conditioned, order-aware diffusion model to generate 3D shapes from input sketches.

For sketch synthesis, we propose a heuristic, learning-free pipeline for generating 3D sequential sketches from 3D shapes. We first uniformly sample points on the surface and retain only salient points. Next, we fit Bezier splines through those points to form the candidate strokes, which are then merged and simplified. Finally, we order both points and strokes to obtain the temporally sequential 3D sketches. This method allows us to generate unlimited synthetic sketch-to-shape pairs.

For our VR sketch-to-shape model, we propose a sketch encoder that models the stroke sequences using a modified BERT architecture. It encodes 3D coordinates together with the stroke and point indices. We combine it with the pre-trained S-diffusion for diffusion-based shape generation.

Let's look at the results. Compared with the state-of-the-art model, our model is able to generate shapes that are more detailed, structurally and geometrically accurate across different categories, like airplanes, chairs, tables, and cabinets.

Pre-training on the synthetic data allows zero-shot or few-shot adaptation. For example, we only need as few as 50 real sketch-shape pairs per category to reach near-optimal results.

Also, our model can generalize well to freehand sketches without ground truth shapes. As you can see here, for the diverse contents drawn by different users, our model is able to keep the user's intent and generate geometrically accurate shapes. We also conducted a user study, and our model receives higher fidelity score compared to the other model, rated by eight participants across 50 shapes.

And due to the order awareness, our model is able to complete shapes from incomplete sketches, for example, from only 25%, 50%, or 75% of the sketches.

To summarize the key takeaways, first, we propose a learning-free pipeline for synthesizing 3D sequential sketches. This allows for zero-shot or few-shot synthetic-to-real adaptation. And then, we publish a new benchmark dataset for sketch-to-shape generation with over 20,000 synthetic data and 900 real data across four categories. And our order-aware VR sketch-to-shape model improves fidelity, real-world generalization, and partial sketch completion. Thank you for your attention.
