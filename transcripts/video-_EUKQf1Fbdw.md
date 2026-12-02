# Self-guided Semantic Inspection for Zero-Shot Composed Image Retrieval

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38299

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone. I am Jingjing Zhang from the University of Science and Technology of China. This video presents DiffComp, a differentiate-then-compose framework for zero-shot composed image retrieval.

Composed image retrieval retrieves a target image from a reference image and a textual modification. The text is not a caption. It specifies the desired semantic change. In zero-shot CIR, no annotated reference-text-target triplets are used for training.

The core challenge is the training-test mismatch. Training pairs are semantically aligned, while inference inputs are intentionally unaligned. The model must therefore interpret cross-modal discrepancy, rather than only maximize image-text consistency.

Our key idea is to treat semantic discrepancy as the supervision signal. DiffComp first induces controlled cross-modal discrepancy from aligned image-caption pairs, and then learns to reconcile this discrepancy through composition.

DiffComp has three components. CSS forms coherent local visual units. PSM removes phrase-aligned visual regions during training to construct controlled discrepancies. DAC adaptively composes image and text features to produce the final retrieval query.

CSS builds the local semantic units for the framework. Instead of using fragmented ViT patch tokens directly, we group neighboring patches into super-patches and encode each one independently. This gives more coherent local visual semantics.

PSM first performs phrase-super-patch matching. We extract phrases from the caption, encode them, and compute their similarity with each super-patch. This estimates which phrases are salient and where their visual evidence appears.

Then PSM converts phrase-region relevance into masking probabilities. Gumbel-Softmax produces a differentiable binary mask, which is injected into visual attention. PSM is training-only. It masks text-aligned visual cues and constructs discrepancy-aware training pairs.

DAC first performs global difference-aware fusion. It uses spherical linear interpolation to combine the differentiated image feature and the text feature, preserving the geometry of the vision-language embedding space.

At the local level, DAC measures the similarity between each super-patch and the text feature. This similarity determines the interpolation weight. Text-aligned regions retain more visual content, while divergent regions receive stronger textual guidance. The local and global fused features form the compositional query.

During training, CSS builds local units, PSM induces discrepancy, and DAC learns to compose the differentiated image feature with text. During inference, PSM is removed, and the model directly composes the reference image and modification text.

The procedure is lightweight. PSM is only used during training, while inference keeps CSS and DAC. Both modules scale efficiently after super-patch construction.

On Fashion-IQ and CIRR, DiffComp achieves strong results under both CLIP and BLIP backbones. Evaluates attribute-level modifications, while CIRR evaluates natural image composition. These gains show the benefit of explicit discrepancy modeling.

We further evaluate on CIRCO and GeneCIS. CIRCO uses a large COCO gallery with multiple ground truths. GeneCIS evaluates conditional similarity reasoning. DiffComp generalizes well to these broader retrieval settings.

The ablation shows that CSS, PSM, and DAC are complementary. CSS provides coherent units, PSM creates targeted discrepancy, and DAC performs adaptive composition. The full model gives the best performance on both Fashion-IQ and CIRR.

This slide studies super-patch size. A 1x1 grid is too fragmented, while an 8x8 grid is too coarse. The 4x4 setting gives the best balance.

The parameter study shows that discrepancy strength and composition balance both matter. Too little masking gives weak discrepancy, while too much damages visual structure. DAC also needs textual guidance balanced with visual grounding.

DiffComp also has a strong effectiveness-efficiency trade-off. On CIRR, it improves average recall by 4.8 points over HIT, using only 0.3 million training pairs and about 4 hours on 1 A100.

This visualization shows how PSM constructs discrepancy. High masking probabilities appear on phrase-relevant regions, such as players, animals, objects, and scene elements. Masking these regions makes aligned training pairs closer to real zero-shot CIR queries.

This slide visualizes DAC during inference. Darker super-patches indicate stronger visual retention. Different modification texts shift the retained regions, such as emphasizing the animal or localizing garment attributes. This shows adaptive visual preservation and textual modification.

To conclude, DiffComp reformulates zero-shot composed image retrieval as semantic discrepancy modeling. CSS inspects coherent local semantics, PSM induces text-grounded discrepancy, and DAC resolves it through difference-aware composition. Semantic differences are the key supervision signal. Thank you.
